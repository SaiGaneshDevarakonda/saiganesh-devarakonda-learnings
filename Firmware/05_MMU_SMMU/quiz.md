# Quiz: MMU, Paging and the SMMU

[← Back to notes](README.md)

Answer every question before you check the [answer sheet](answers.md). Pass mark: **80%**.

**Q1.** Who creates and fills the page tables on an ARMv8 SoC running Linux?
- a) The MMU hardware
- b) The TLB
- c) The Linux kernel, in software
- d) The SMMU

**Q2.** With 4 KB pages, how many low bits of the VA are the offset?
- a) 9
- b) 12
- c) 16
- d) 21

**Q3.** The TLB holds:
- a) The full page tables
- b) Recent VA → PA translations
- c) Recently used data
- d) Interrupt vectors

**Q4.** On a TLB miss, the core's MMU:
- a) Raises a page fault immediately
- b) Asks the SMMU
- c) Walks the page tables in DDR and caches the result in the TLB
- d) Uses the VA as the PA

**Q5.** On ARMv8 with 4 KB pages and a 48-bit VA, a full walk reads how many table levels?
- a) 2
- b) 3
- c) 4
- d) 5

**Q6.** Which register holds the base of the current user process's page tables?
- a) `TCR_EL1`
- b) `TTBR0_EL1`
- c) `TTBR1_EL1`
- d) `SCTLR_EL1`

**Q7.** Why does a DMA device need the SMMU rather than the CPU's MMU?
- a) The MMU is too slow
- b) Device traffic never passes through the core's MMU
- c) The MMU only handles 32-bit addresses
- d) Devices use a different page size

**Q8.** After `dma_alloc_coherent()`, the device is programmed with:
- a) The CPU's virtual address
- b) The IOVA (or the PA if there is no SMMU)
- c) The page-table base
- d) The StreamID

**Q9.** Inside the SMMU, which unit walks the page tables?
- a) TBU
- b) TCU
- c) DTI
- d) GIC

**Q10.** What identifies which device sent a transaction to the SMMU?
- a) ASID
- b) VMID
- c) StreamID
- d) IOVA

**Q11.** Why does U-Boot enable the MMU?
- a) To run several processes
- b) The data cache needs memory types that come from the page tables
- c) To use the SMMU
- d) Linux requires it to be on at handover

**Q12.** A device DMAs to an IOVA that has no SMMU mapping. What happens?
- a) The write goes to PA 0
- b) The TBU walks the tables again forever
- c) The TCU reports a fault through the Event Queue and an interrupt
- d) The CPU gets SIGSEGV
