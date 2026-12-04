# 05 · MMU, Paging and the SMMU

How an ARMv8 SoC running Linux turns the addresses a program uses into real DDR addresses: why the MMU exists, how paging and page tables work, what the TLB caches, who actually creates the page tables, and why devices need a second translator, the SMMU, with its TBUs and TCU.

## Theory

### 1. The problem without an MMU

Without an MMU every program uses real (physical) RAM addresses directly:

```
App A writes 0x1000 ─┐
                     ├─► the same RAM → they overwrite each other ✘
App B writes 0x1000 ─┘
```

| Problem | What goes wrong |
|---|---|
| No protection | A buggy app can overwrite the kernel or another app |
| No isolation | Every app has to know where the others are in RAM |
| Fragmentation | A 10 MB app needs 10 MB of free RAM in one piece |

### 2. What the MMU does

The **MMU (Memory Management Unit)** is hardware inside each CPU core. Every address the program uses is a **virtual address (VA)**, and the MMU translates it into a **physical address (PA)** in RAM on every load, store and instruction fetch.

```
             virtual address          physical address
   CPU  ─────────────────────► MMU ─────────────────────► RAM
 (app thinks 0x1000)      (uses page tables)      (really 0x8_4000_1000)
```

Each process gets its **own** page tables, so the same VA lands in different RAM:

```
App A: VA 0x1000 ──► PA 0x4000_1000
App B: VA 0x1000 ──► PA 0x7000_1000     ✔ no clash
```

### 3. Paging: memory cut into fixed blocks

```
Virtual memory (app view)        Physical RAM
┌────────┐ page 0  ────────────► ┌────────┐ frame 5
├────────┤ page 1  ──────┐       ├────────┤
├────────┤ page 2  ──┐   └─────► ├────────┤ frame 9
└────────┘           └─────────► └────────┘ frame 2
 contiguous for the app           scattered in RAM, and that is fine
```

| Term | Meaning |
|---|---|
| **Page** | A fixed-size block of virtual memory, usually **4 KB** |
| **Frame** | A block of physical RAM of the same size |
| **Page table** | The map from page to frame, plus permission bits |

### 4. Translating one address (4 KB pages)

```
Virtual address 0x0000_3_ABC
                    │   └──┴── offset (low 12 bits) = 0xABC  ← copied unchanged
                    └──────── page number = 3

Page table:  page 3 → frame 0x84000

Physical  =  frame 0x84000 + offset 0xABC  =  0x8400_0ABC
```

The offset is 12 bits because 2¹² = 4096 = 4 KB, the page size.

### 5. What a page-table entry holds

```
┌──────────────┬───┬───┬───┬───┬───────────┬─────────────┐
│ frame number │ V │ R │ W │ X │ User/Kern │ memory type │
└──────────────┴───┴───┴───┴───┴───────────┴─────────────┘
 V = valid · R/W = read/write · X = executable (XN/PXN on ARM)
 memory type: Normal (cacheable RAM) or Device (MMIO registers, never cached)
```

If an app writes to a read-only page or touches a kernel page, the MMU raises a fault and Linux sends the process **SIGSEGV** (segmentation fault).

### 6. Multi-level page tables (ARMv8, 4 KB pages, 48-bit VA)

One flat table covering 48 bits of address would be enormous, so it is split into four levels. Each level has 512 entries, indexed by 9 bits of the VA:

```
VA bits: [47:39]  [38:30]  [29:21]  [20:12]  [11:0]
            │        │        │        │       └─ offset
            ▼        ▼        ▼        ▼
TTBR ──► L0 ────► L1 ────► L2 ────► L3 ────► frame + offset = PA
        table    table    table    table
```

| Register | Holds |
|---|---|
| `TTBR0_EL1` | Base of the current **user process's** tables (changed on every context switch) |
| `TTBR1_EL1` | Base of the **kernel's** tables |
| `TCR_EL1` | Page size, VA size and table attributes |

**Block mappings** stop the walk early: one L2 entry can map a whole 2 MB block, and one L1 entry a 1 GB block. Fewer levels means faster translation, so the kernel uses them for its own big regions.

### 7. Who creates the page tables: Linux, in software

The page tables are not inside the MMU or the TLB. They live in **DDR**, and they are simply arrays of 64-bit numbers. **Linux creates and fills them with ordinary C code and normal store instructions**, the same way any program writes an array. Linux has no special hardware for this: Linux is software running on the CPU.

```
Linux kernel code (C)                         DDR
────────────────────                          ┌──────────────────────┐
pte = PA | VALID | RW | NORMAL_MEM;  ──str──► │ 0x0000_0008_4000_0F03│ ← one entry
set_pte(ptep, pte);                           │ ...                  │
write TTBR0_EL1 = table base;  ──msr──►  tells the MMU where the tables are
```

| Kernel code | What it does |
|---|---|
| `arch/arm64/mm/mmu.c` (`paging_init`) | Builds the kernel's own tables at boot |
| `mm/memory.c` (`handle_mm_fault`) | Fills a user process's entries on a page fault |
| `fork()`, `exec()`, `mmap()`, `malloc()` | Create or change a process's tables |

The **format** of an entry (its bits, the four levels, 4 KB pages) is fixed by the **ARMv8 architecture**, so the core's MMU can read it. The **contents** (which VA maps to which PA, with which permissions) are decided by **Linux**. The tables are **per process**, not per core: on every context switch Linux loads the next process's table base into `TTBR0_EL1`.

| Job | Done by | Kind |
|---|---|---|
| Create and fill the page tables | Linux kernel | **Software** |
| Read the tables and translate VA → PA on every access | MMU | **Hardware** |
| Cache recent translations | TLB | **Hardware** |

Linux writes the map; the MMU is the driver who follows it.

### 8. The TLB: a cache of recent answers

Walking four levels means four extra memory reads for every access, which is far too slow. The **TLB (Translation Lookaside Buffer)** is a small cache inside the MMU that keeps the last few hundred translations. It holds **only results** (VA → PA plus permissions), never the page tables themselves.

```
            ┌──────────── MMU (in the core) ─────────────┐
CPU ──VA──► │ TLB hit? ──yes──► PA  (about 1 cycle)       │──PA──►
            │   │no                                       │
            │   ▼                                         │
            │ Table walker ──reads L0→L1→L2→L3────────────┼──► page tables in DDR
            │   │ gets the PA                             │    (written by Linux)
            │   └─► stores the result in the TLB ──► PA   │──PA──►
            └─────────────────────────────────────────────┘
```

1. Check the TLB. A hit gives the PA at once.
2. On a miss, the **table walker** reads the four levels from DDR (the slow path).
3. The result is saved in the TLB, so the next access to that page is fast.

When Linux changes an entry it must remove the stale copy from the TLB: `TLBI`, then `DSB` and `ISB` on ARM. An **ASID** (address space ID) tags each TLB entry with its process, so a context switch does not have to flush the whole TLB.

### 9. The TLB and the caches hold different things

| Block | Holds | Answers |
|---|---|---|
| **TLB** | Address translations only | "**Where** is the data?" |
| **L1 / L2 / L3 caches** | The actual data and instructions | "**Here** is the data" |

One CPU read, `ldr x0, [VA]`:

```
CPU ──VA──► TLB / MMU ──► PA
                           │   (the TLB's job ends here)
                           ▼
                     L1 hit? ──yes──► data  (~4 cycles)
                       │no
                     L2 hit? ──yes──► data  (~10–15 cycles)
                       │no
                     L3 hit? ──yes──► data  (~30–50 cycles)
                       │no
                      DDR ──────────► data  (~100+ cycles), copied into the caches on the way back
```

In real cores the L1 lookup starts **in parallel** with the TLB lookup to save time (a VIPT cache), but the roles stay the same. Cache controllers decide what to keep and evict, coherency hardware keeps the cores' caches in step, and drivers clean or invalidate caches for non-coherent DMA.

ARMv8 is an architecture, so it does not fix the number of cache levels. A Cortex-A53 cluster has L1 per core and one shared L2, with no L3. A Cortex-A78 or Neoverse system has L1 and L2 per core plus a shared L3.

### 10. Page faults and demand paging

```
Access ─► MMU: entry not valid ─► exception ─► kernel page-fault handler
                                     ├─ legal (first touch, or swapped out)
                                     │     → allocate a frame, fill the entry,
                                     │       retry the instruction ✔
                                     └─ illegal → SIGSEGV ✘
```

This is why `malloc(1 GB)` returns at once: RAM is handed out only when each page is first touched (**demand paging**).

### 11. The MMU during boot

```
Boot ROM / early firmware   →  MMU off  (VA = PA, caches mostly off)
TF-A / U-Boot               →  MMU on with simple 1:1 tables, to enable the caches
Linux                       →  full page tables, one set per process, TLB, ASIDs
```

On ARM the **data cache cannot be enabled without the MMU**, because whether memory is cacheable (Normal) or not (Device) comes from the page tables. That is why even U-Boot turns the MMU on.

### 12. Why devices need an SMMU

The MMU sits inside the CPU core and only sees addresses that **the CPU** issues. DMA devices (Ethernet, PCIe, video codecs, GPUs) are **bus masters**: they read and write DDR by themselves, and their traffic never passes through the core's MMU.

```
CPU core ──► [ MMU ] ──► interconnect ──► DDR      ✔ CPU accesses are translated

Ethernet DMA ──────────► interconnect ──► DDR      ✘ no translation, no protection

Ethernet DMA ─► [ SMMU ] ─► interconnect ──► DDR   ✔ device accesses are translated
```

| Without an SMMU | What goes wrong |
|---|---|
| Security | A buggy or malicious device (a PCIe card, say) can DMA anywhere, including kernel or secure memory |
| Contiguous memory | The device needs physically contiguous buffers, so large CMA regions must be reserved |
| 32-bit devices | A DMA engine that drives only 32 address bits cannot reach DDR above 4 GB |
| Virtualization | A VM only knows guest-physical addresses; a device handed to it would write to the wrong real RAM |

The **SMMU (System MMU)** is ARM's IOMMU: **an MMU for devices**. It sits between the bus masters and the interconnect, works the same way as the MMU, and uses page tables in the same format. Linux creates its tables in software too, through the IOMMU driver and the DMA API.

- The device is given an **IOVA** (I/O virtual address) instead of a physical address.
- Each transaction carries a **StreamID** that says which device sent it, a bit like an ASID for devices. Each StreamID can have its own page tables, so devices are isolated from each other.
- Scattered RAM can look contiguous to the device:

```
Device sees:  IOVA 0x1000_0000 ── 3 MB contiguous ──
SMMU maps:      page 0 → PA 0x8_2000_0000
                page 1 → PA 0x9_7A00_0000      (scattered; no CMA needed)
                page 2 → PA 0x8_0400_0000
```

### 13. One buffer, two addresses: how the CPU and a device share data

The CPU never needs to know what the SMMU did. The driver sets up **two mappings to the same physical memory**: one for the CPU and one for the device.

```
                    ┌──────── the same DDR buffer ────────┐
                    │          PA 0x8_4000_0000            │
                    └──────────────────────────────────────┘
                         ▲                         ▲
     CPU page table      │                         │   SMMU page table
     (written by Linux)  │                         │   (written by Linux)
                         │                         │
CPU uses  VA 0xffff_8000_1234_0000           IOVA 0x1000_0000  the device uses
```

The driver does this with one call to the Linux DMA API:

```c
dma_addr_t iova;
void *cpu_va = dma_alloc_coherent(dev, 4096, &iova, GFP_KERNEL);
```

That call allocates a physical page, writes the **CPU** mapping (`cpu_va` → PA), writes the **SMMU** mapping for that device (`iova` → PA), and returns both addresses.

A PCIe device writing data that the CPU then reads:

```
1. Driver:  cpu_va, iova = dma_alloc_coherent()
2. Driver writes iova into the device's DMA register or descriptor
   (the device only ever gets the IOVA, never cpu_va)
3. Device DMA writes → IOVA 0x1000_0000 → SMMU → PA 0x8_4000_0000 → DDR
4. Device raises an interrupt: "done"
5. Driver reads through cpu_va → MMU → PA 0x8_4000_0000 → the same data
```

Without an SMMU, `dma_alloc_coherent()` simply returns the real PA as the device address. With `dma_map_single()` instead of coherent memory, the driver must call `dma_sync_single_for_cpu()` before reading, so the CPU does not see a stale cached copy.

The same idea for a whole pipeline (a GStreamer app sending a frame over Ethernet, one core):

```
            Linux kernel (creates and owns ALL the tables in DDR)
              │ writes                          │ writes
              ▼                                 ▼
   CPU page tables                        SMMU page tables
              │ read by                         │ read by
              ▼                                 ▼
App ─VA─► MMU (in core) ─PA─┐     Ethernet DMA ─IOVA─► SMMU ─PA─┐
                            ▼                                    ▼
                           DDR  ◄────────────────────────────────
```

### 14. Inside the SMMU: TBUs and the TCU

The SMMU is split into parts spread across the SoC:

```
                      ┌─────────────────────────── SMMU ──────────────────────────┐
PCIe   ───► [ TBU 0 ] ┼──►┐                                                       │
Codec  ───► [ TBU 1 ] ┼──►├──► interconnect ──► DDR                               │
GPU    ───► [ TBU 2 ] ┼──►┘          ▲                                            │
DMA    ───► [ TBU 3 ] │              │ page-table reads                           │
                │     │              │                                            │
                └miss─┼──── DTI ───► [   TCU   ] ◄── registers and queues ── CPU  │
                      │              (walker + configuration caches)              │
                      └───────────────────────────────────────────────────────────┘
```

| | **TBU** (Translation Buffer Unit) | **TCU** (Translation Control Unit) |
|---|---|---|
| How many | One per device or port | One for the whole SMMU |
| Holds | A TLB: recent IOVA → PA results | The table walker, walk caches and configuration caches |
| Does | Fast lookup on every transaction | Everything on a miss |
| Reads the page tables? | Never | Yes, L0 → L3 in DDR |

The **TBU does not walk L0 to L3**; it only checks its own TLB. On a miss, the TCU does the work:

1. **Choose the tables.** StreamID → Stream Table (in DDR) → this device's context and page-table base.
2. **Walk** L0 → L1 → L2 → L3 in DDR to get the PA and permissions.
3. **Reply** to the TBU over **DTI** (Distributed Translation Interface); the TBU caches the answer.
4. **Report faults.** A bad access goes into the Event Queue and raises an interrupt; Linux logs a "context fault".
5. **Take commands from Linux** through the Command Queue, such as "invalidate the TLB entries for StreamID 0x873" after a mapping changes.

**Why split it?** Devices sit all over the chip. One central TLB would put long wires and a bottleneck in every DMA path. TLB hits happen on almost every transaction, so they must be fast and local: the TBU. Page walks are rare, so one shared walker is enough: the TCU. Adding a new high-bandwidth device just means adding another TBU.

```
CPU core's MMU:   TLB          +  table walker
SMMU:             TBU (TLB)    +  TCU (walker + control)
```

A full translation:

```
1. A device writes to IOVA 0x1000_0040 with StreamID 0x873
2. TBU: TLB hit? ── yes ─► PA ─► DDR   (the fast path for most traffic)
               └─ no
3. TBU → TCU over DTI: "translate StreamID 0x873, IOVA 0x1000_0040"
4. TCU: Stream Table → context → page-table base → walk L0..L3 → PA + permissions
5. TCU → TBU: result; the TBU caches it
6. Unmapped or not allowed → Event Queue → interrupt → "Unhandled context fault"
```

### 15. Two stages, for virtualization

```
Device ─IOVA─► Stage 1 (guest OS tables) ─IPA─► Stage 2 (hypervisor tables) ─PA─► DDR
```

Stage 1 is the guest OS's own mapping. Stage 2 is the hypervisor's, so a VM's device cannot escape that VM's RAM. This is what makes device passthrough (VFIO) safe. The CPU uses the same two stages (VA → IPA → PA) under a hypervisor.

### 16. Linux and the device tree

```dts
smmu: iommu@fd800000 {
    compatible = "arm,mmu-500";
    #iommu-cells = <1>;
    /* reg, interrupts ... */
};

mydev: dma@a0000000 {
    /* ... */
    iommus = <&smmu 0x873>;     /* this device's StreamID */
};
```

- Drivers call `dma_map_single()` or `dma_alloc_coherent()`; the DMA API programs the SMMU behind the scenes.
- To bypass translation while debugging: `iommu.passthrough=1` on the kernel command line.

| Spec | Example IP | Notes |
|---|---|---|
| SMMUv2 | MMU-400, MMU-500 | Register-based context banks; MMU-500 already uses distributed TBUs and a TCU |
| SMMUv3 | MMU-600, MMU-700 | Stream Table in memory, command and event queues, TBUs and TCU over DTI, PCIe ATS and PRI |

### 17. Summary

| Term | Meaning |
|---|---|
| MMU | Hardware in each core that translates CPU addresses VA → PA and checks permissions |
| Page / frame | A 4 KB block of virtual / physical memory |
| Page table | The VA → PA map in DDR, four levels on ARMv8, **written by Linux** |
| TLB | Cache of recent translations inside the MMU |
| Page fault | Access to an unmapped page; the kernel fixes it or kills the process |
| SMMU | The MMU for devices: translates IOVA → PA for DMA |
| StreamID | Identifies which device sent a transaction |
| TBU | The SMMU's local TLB beside each device |
| TCU | The SMMU's central page-table walker and controller |

## Practice Questions
1. Two processes both use VA `0x1000`. Why don't they overwrite each other?
2. Translate VA `0x0000_5_123` with 4 KB pages, given that page 5 maps to frame `0x91000`.
3. Where do the page tables live, who writes them, and who reads them?
4. What is the difference between the TLB and the L1 data cache?
5. Why can't the CPU's MMU protect memory from a PCIe card's DMA?
6. A driver allocates a buffer with `dma_alloc_coherent()`. Which address goes to the device and which does the CPU use? How do both see the same data?
7. What does a TBU do on a TLB hit, and what happens on a miss?
8. Why does an SMMU use many TBUs but only one TCU?
9. Why does U-Boot turn the MMU on even though it runs only one program?
10. `malloc(1 GB)` returns instantly on Linux. Why?

## Interview One-liner
Linux builds per-process page tables in DDR in software (four levels on ARMv8, base in `TTBR0_EL1`), and the core's MMU walks them in hardware on a TLB miss to turn every VA into a PA with permissions, caching results in the TLB. DMA devices bypass the core, so the SMMU does the same job for them: the driver's DMA API maps one buffer twice (VA for the CPU, IOVA for the device, same PA), each device's TBU caches translations locally, and the central TCU walks the tables, picks them by StreamID, and reports faults.
