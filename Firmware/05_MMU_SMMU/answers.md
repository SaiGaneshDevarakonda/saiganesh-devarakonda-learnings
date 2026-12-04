# Answers: MMU, Paging and the SMMU

[← Notes](README.md) · [Quiz](quiz.md)

## Quiz answer key
1. **c)** Linux writes the tables in DDR with ordinary stores; the MMU only reads them.
2. **b)** 2¹² = 4096 = 4 KB.
3. **b)** Only results, never the tables or the data.
4. **c)** The hardware table walker reads L0 → L3, then fills the TLB.
5. **c)** L0, L1, L2, L3, each indexed by 9 bits.
6. **b)** `TTBR1_EL1` is the kernel's; `TCR_EL1` holds the settings.
7. **b)** Bus masters put addresses straight onto the interconnect.
8. **b)** The CPU keeps using `cpu_va`; both map to the same PA.
9. **b)** The TBU only caches results in its TLB.
10. **c)** ASID tags CPU processes; StreamID tags devices.
11. **b)** Normal (cacheable) vs Device memory types come from page-table entries.
12. **c)** The access is blocked and Linux logs a context fault.

## Practice question solutions
1. Each process has its own page tables, so the same VA maps to a different PA. Linux switches `TTBR0_EL1` on every context switch.
2. Page number 5, offset `0x123`. Frame `0x91000` → PA = `0x9100_0000` + `0x123` = **`0x9100_0123`**.
3. In DDR. The Linux kernel writes them in software (C code, normal store instructions). The core's MMU reads them in hardware when the TLB misses; the SMMU's TCU reads the device tables the same way.
4. The TLB caches **translations** (where the data is). The L1 data cache holds the **data** itself. A read goes TLB → PA → L1 → L2 → L3 → DDR.
5. The MMU is inside the CPU core and only sees CPU accesses. The PCIe card is a bus master whose transactions go straight to the interconnect, so only an SMMU in its path can translate and check them.
6. The device gets the IOVA (or the PA if there is no SMMU); the CPU uses `cpu_va`. Linux wrote two mappings, CPU page table and SMMU page table, that both point to the same physical page, so both see the same data.
7. On a hit, the TBU outputs the PA at once. On a miss, it asks the TCU over DTI; the TCU finds the device's tables by StreamID, walks them, and sends the result back for the TBU to cache.
8. TLB hits happen on almost every transaction, so they need to be fast and local to each device: many TBUs. Page walks are rare, so one shared walker is enough: one TCU. It also scales, since a new device just needs another TBU.
9. On ARM the data cache can only be used with the MMU on, because cacheable (Normal) vs non-cacheable (Device) memory types are set in the page-table entries. U-Boot uses simple 1:1 tables just to get the caches working.
10. Demand paging: Linux only reserves the virtual range. Physical frames are allocated in the page-fault handler when each page is first touched.
