The regular OS won't boot yet. It goes into an endless loop of data faults, when some function tries to push to the stack and ends up in unmapped memory.

    *addr=0x0426aff4, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426aff4, status=7, domn=3)
    PC=0x0013fe5c: data_handler
    CLK=0  OP=553daa  DLY=554367  CPI=1.0003
    r00=0410ED80  r04=00000002  r08=00000000  r12=0426B020  CPSR=60000097
    r01=00000001  r05=00000000  r09=00000008   SP=00505000  SPSR=60000010
    r02=00000002  r06=00000000  r10=0426B0C8   LR=0013FE64    CC=[-ZC-]
    r03=0426B0C8  r07=00000000  r11=0426B064   PC=00000010     M=17 (abt)
    ---------------------------------------------------------------------
    00000010  EA001D24  b        0x000074a8
    00000014  EA072FA0  b        0x001cbe9c
    00000018  EA001ED9  b        0x00007b84
    ---------------------------------------------------------------------
    newton> mmu
    page table: 0x01000000
    virtual        physical        type  perm  domain  flags
    --------------------------------------------------------
    0x00000000     0x0000c000      page  0     0        0
    | 0x00000000   0x00000000     small  0	(entry: 0x0000c000)
    | 0x00001000   0x00001000     small  2	(entry: 0x0000c004)
    <snip snip snip>
    0x04200000     0x01078c00      page  0     3        0
    | 0x04200000   0x01074000     small  0	(entry: 0x01078c00)
    | 0x0426b000   0x01076000     small  3	(entry: 0x01078dac)
    <snip snip snip>
    newton> 
    
    addr(0x0426aff4) = 0x0426b000 - 12

The DataAbortHandler is then invoked.  It does a mysterious read from RUNT addr:0x01405000, and stores that value into RUNT addr:0x01405400.  Cursory glance at a disassembly of the ROM shows this is the only time those two addresses are used (Address 0x001df50c in the Notepad 1.0b1 ROM). 

It'll spew some: "MonitorThrowSWI: evt.ex.abt.bus"

According to Hammer User's Guide (page 44):

> The message “evt.ex.abt.bus” is a data or prefetch abort caused by trying to do a load/store from/to unmapped (non-existent) memory.

And then it'll effectively loop, constantly trying to write to unmapped memory addresses similar to 0x0426aff4. 

    PC=0x0013fe5c: data_handler
    [RUNT ASIC:RD:50:unknown!] 0x01405000 => 0x00000000 (PC:0x001df518)
    [RUNT ASIC:WR:54:unknown!] 0x01405400 => 0x00000000 (PC:0x001df51c)
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=3
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    Read access: gNewtConfig, PC=0x00065770
    PC=0x001e04b8: swi_handler 0x00001d: MonitorThrowSWI: evt.ex.abt.bus
    Read access: gNewtConfig, PC=0x00065770
    *addr=0x0426aef4, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426aef4, status=7, domn=3)
    PC=0x000658c0: data_handler
    [RUNT ASIC:RD:50:unknown!] 0x01405000 => 0x00000000 (PC:0x001df518)
    [RUNT ASIC:WR:54:unknown!] 0x01405400 => 0x00000000 (PC:0x001df51c)
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=3
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    Read access: gNewtConfig, PC=0x00065770
    PC=0x001e04b8: swi_handler 0x00001d: MonitorThrowSWI: evt.ex.abt.bus
    *addr=0x0426af00, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426af00, status=7, domn=3)
    PC=0x00065758: data_handler

The production ROMs (OMP 1.0, OMP 1.3, ExpertPad 1.1) also try to read/write from the PCMCIA card:

    [RUNT ASIC:RD:50:unknown!] 0x01405000 => 0x00000000 (PC:0x00225da0)
    [RUNT ASIC:WR:54:unknown!] 0x01405400 => 0x00000000 (PC:0x00225da4)
    [CARD:READ] 0x70006800, PC=0x0022612c
    [CARD:WRITE] 0x70006000 => 0x00000000, PC=0x00226134

(Perhaps checking for a "debug card" ?)


With additionally logging around "gCurrentTask", after the data abort handler is invoked, the task gets switched to 'FMON' (presumably fault monitor).  This does it's magic, switches back to the faulting task ('ksrv').  That goes into exception handlers, and then appears to blow the stack again right before it would print "Unhandled exception %s, warm reboot!".

    Mode changed. Old:13 svc, New:10 usr at PC 0x001e04f0
    *addr=0x0426aff4, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426aff4, status=7, domn=3)
    void newton_log_exception(void *, uint32_t) PC=0x0013fe5c: data_handler
    Mode changed. Old:10 usr, New:17 abt at PC 0x00000010

    [RUNT ASIC:RD:50:unknown] 0x00005000 => 0x00000000 (PC:0x001df518)
    [RUNT ASIC:WR:54:unknown] 0x00005400 => 0x00000000 (PC:0x001df51c)

    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    Mode changed. Old:17 abt, New:13 svc at PC 0x001dfa1c
    Mode changed. Old:13 svc, New:17 abt at PC 0x001dfa40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08094059 (PC:0x001de754)


    gCurrentTask changed from:0x00000000 ???? to:0x04110b18 FMON at PC 0x001dfa70
    Current Task: 0x04115a84
    Priority: 20
    Stack Base: 0x04111884
    Stack Top: 0x04111030
    Mode changed. Old:17 abt, New:10 usr at PC 0x00007f64
    void newton_log_exception(void *, uint32_t) PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=3
    Mode changed. Old:10 usr, New:13 svc at PC 0x00000008
    Mode changed. Old:13 svc, New:10 usr at PC 0x001dfee4
    void newton_log_exception(void *, uint32_t) PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    Mode changed. Old:10 usr, New:13 svc at PC 0x00000008
    Mode changed. Old:13 svc, New:10 usr at PC 0x001e054c
    void newton_log_exception(void *, uint32_t) PC=0x001e04b8: swi_handler 0x00001d: MonitorThrow: evt.ex.abt.bus
    Mode changed. Old:10 usr, New:13 svc at PC 0x00000008


    gCurrentTask changed from:0x04110b18 FMON to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x080a0151 (PC:0x001de754)


    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Stack Top: 0x04263c00
    Mode changed. Old:13 svc, New:10 usr at PC 0x0000b3b4
    *addr=0x0426aef4, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426aef4, status=7, domn=3)
    void newton_log_exception(void *, uint32_t) PC=0x000658c0: data_handler

This fault is inside sub_658bc, called from this UnhandledException routine. 

    000659a8         sub        sp, sp, #0x100                                      ; CODE XREF=UnhandledException+36
    000659ac         ldr        r0, exMsgException                                  ; 0x65a14
    000659b0         ldr        r1, [r0, #0x14]!                                    ; argument #2 for method sub_658bc
    000659b4         mov        r0, r5                                              ; argument #1 for method sub_658bc
    000659b8         bl         sub_658bc
    000659bc         cmp        r0, #0x0
    000659c0         moveq      r2, r5
    000659c4         movne      r2, r4                                              ; argument #3 for method j_fprintf
    000659c8         mov        r0, sp                                              ; argument #1 for method j_fprintf
    000659cc         addeq      r1, pc, #0x11, #0x1e                                ; "Unhandled exception %s, warm reboot!"
    000659d0         addne      r1, pc, #0x1a, #0x1e                                ; "Unhandled exception: %s--warm reboot!", argument #2 for method j_fprintf
    000659d4         bl         j_fprintf
    000659d8         cmp        r4, #0x0
    000659dc         cmpne      r6, #0x0
    000659e0         beq        UnhandledException+132


Task switching appears to be working. The listed number is the number of times gCurrentTask is switched over to the given task.  

     72 0x0410acb0 objm
     68 0x0410adb4 user
     48 0x04112aa8 STKU
     18 0x04115a84 ksrv
      8 0x0410de54 PMGR
      4 0x04114be8 name
      2 0x0410fa24 PTBL
      1 0x04115d04 mntr

Full boot output:

    newton> run
    unknown read: addr=0x01400000, PC=0x001d38d4...
    [RUNT ASIC:RD:00:unknown] 0x01400000 => 0x00000000 (PC:0x001d38d4)
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000073f (PC:0x001d38dc)
     => CPU pausing enabled?
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000000 (PC:0x001d38f4)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0xffffbfff (PC:0x001d3900)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x0000d402 (PC:0x001d390c)
     => enable interrupts: 0x00000000 -> 0x0000d402: rtc, adc, sound, diags, cardlock, 
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x000000f0 (PC:0x001d391c)
     => power on: 0x00000000 -> 0x000000f0: vpp1, sound, serial, trim, 
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000004 (PC:0x001d8000)
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000005 (PC:0x001d8008)
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000000 (PC:0x001d3c08)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000000 (PC:0x001d3c18)
    Read access: gNewtConfig, PC=0x001cbdd8
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000033d (PC:0x001cc064)
     => CPU pausing disabled?
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0xffffffff (PC:0x001cc06c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001cc074)
     => enable interrupts: 0x000000f0 -> 0x00004000: diags, 
    Read access: gNewtConfig, PC=0x0002b39c
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000073d (PC:0x001cc0cc)
     => CPU pausing disabled?
    [RUNT ASIC:WR:24:get-rtc] 0x01402400 => 0xa76c5b90 (PC:0x001e0608)
    Read access: gNewtConfig, PC=0x001cbdd8
    unknown read: addr=0x01400000, PC=0x001d38d4...
    [RUNT ASIC:RD:00:unknown] 0x01400000 => 0x0000073d (PC:0x001d38d4)
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000073f (PC:0x001d38dc)
     => CPU pausing enabled?
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000000 (PC:0x001d38f4)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0xffffbfff (PC:0x001d3900)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x0000d402 (PC:0x001d390c)
     => enable interrupts: 0x000000f0 -> 0x0000d402: rtc, adc, sound, diags, cardlock, 
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x000000f0 (PC:0x001d391c)
     => power on: 0x000000f0 -> 0x000000f0: vpp1, sound, serial, trim, 
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000004 (PC:0x001d8000)
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000005 (PC:0x001d8008)
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000000 (PC:0x001d3c08)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000000 (PC:0x001d3c18)
    Read access: gNewtConfig, PC=0x001cbdd8
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000033d (PC:0x001cc064)
     => CPU pausing disabled?
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0xffffffff (PC:0x001cc06c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001cc074)
     => enable interrupts: 0x000000f0 -> 0x00004000: diags, 
    Read access: gNewtConfig, PC=0x0002b39c
    [RUNT ASIC:WR:00:unknown] 0x01400000 => 0x0000073d (PC:0x001cc0cc)
     => CPU pausing disabled?
    [RUNT ASIC:RD:24:get-rtc] 0x01402400 => 0x00000002 (PC:0x001e05f8)
    [RUNT ASIC:WR:24:get-rtc] 0x01402400 => 0x00000000 (PC:0x001e0608)
    Read access: gNewtConfig, PC=0x001cbdd8
    void newton_log_undef(void *, uint32_t) instr=0xe6000010, PC=0x001cbe70: SystemBoot
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x00000080 (PC:0x001cc08c)
     => power on: 0x000000f0 -> 0x00000080: trim, 
    [RUNT ASIC:RD:1c:adc-source] 0x01401c00 => 0x00000000 (PC:0x000dfaf0)
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00000000 (PC:0x000dfafc)
     => ADC sample: 0x00000080 -> 0x00000000: **unknown: 0**
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000000 (PC:0x000dfb30)
    [RUNT ASIC:RD:10:power] 0x01401000 => 0x00000080 (PC:0x000dfb34)
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x000000a0 (PC:0x000dfb3c)
     => power on: 0x00000080 -> 0x000000a0: sound, trim, 
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000004 (PC:0x000dfb44)
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000005 (PC:0x000dfb54)
    [RUNT ASIC:RD:80:ir-config] 0x01408008 => 0xffffffff (PC:0x000dfb60)
    [RUNT ASIC:WR:80:ir-config] 0x01408008 => 0xffffff03 (PC:0x000dfb60)
    [RUNT ASIC:RD:80:ir-config] 0x01408008 => 0xffffff03 (PC:0x000dfb64)
    [RUNT ASIC:WR:80:ir-config] 0x01408008 => 0xffffff00 (PC:0x000dfb64)
    [RUNT ASIC:RD:80:ir-config] 0x01408008 => 0xffffffff (PC:0x000dfb70)
    [RUNT ASIC:WR:80:ir-config] 0x01408008 => 0xffffff05 (PC:0x000dfb70)
    [RUNT ASIC:RD:80:ir-config] 0x01408008 => 0xffffff05 (PC:0x000dfb74)
    [RUNT ASIC:WR:80:ir-config] 0x01408008 => 0xffffff00 (PC:0x000dfb74)
    [RUNT ASIC:WR:80:ir-unknown] 0x01408000 => 0x00000001 (PC:0x000dfb7c)
    [RUNT ASIC:RD:10:power] 0x01401000 => 0x000000a0 (PC:0x000dfb80)
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x00000080 (PC:0x000dfb88)
     => power on: 0x000000a0 -> 0x00000080: trim, 
    [RUNT ASIC:RD:10:power] 0x01401000 => 0x00000080 (PC:0x001e064c)
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x00000082 (PC:0x001e0658)
     => power on: 0x00000080 -> 0x00000082: adc, trim, 
    [RUNT ASIC:RD:1c:adc-source] 0x01401c00 => 0x00000000 (PC:0x001e064c)
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00002000 (PC:0x001e0658)
     => ADC sample: 0x00000082 -> 0x00002000: **unknown: 32**
    [CARD:READ] 0x70007400, PC=0x001e064c
    [CARD:WRITE] 0x70007400 => 0x00000000, PC=0x001e0658
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x00004000: diags, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x07ffbfff (PC:0x001e0608)
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [CARD:READ] 0x70007400, PC=0x001e0634
    [CARD:WRITE] 0x70007400 => 0x00000000, PC=0x001e0640
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e0640)
     => enable interrupts: 0x00000082 -> 0x00004000: diags, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x07ffbfff (PC:0x001e0608)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x07ffbfff (PC:0x001e0608)
    [CARD:WRITE] 0x70006400 => 0x030f001f, PC=0x001e0608
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x00004000: diags, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x02000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x00004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0640)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000400 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00040000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000800 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000004 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x02004000: diags, unknown-25, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x04000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x02004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0640)
     => enable interrupts: 0x00000082 -> 0x06004000: diags, unknown-25, unknown-26, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x06004000: diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000008 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x06004000: diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x01000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts: 0x00000082 -> 0x06004000: diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00002000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    [CARD:WRITE] 0x70003400 => 0x00000001, PC=0x001e0608
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0640)
     => enable interrupts: 0x00000082 -> 0x06004000: diags, unknown-25, unknown-26, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:10:power] 0x01401000 => 0x00000082 (PC:0x001d45f4)
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x00000082 (PC:0x001d45fc)
     => power on: 0x00000082 -> 0x00000082: adc, trim, 
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00003002 (PC:0x001d4618)
     => ADC sample: 0x00000082 -> 0x00003002: TabletA
    [RUNT ASIC:WR:10:power] 0x01401000 => 0x00000083 (PC:0x001d467c)
     => power on: 0x00000082 -> 0x00000083: adc, trim, 
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00001002 (PC:0x001d4758)
     => ADC sample: 0x00000083 -> 0x00001002: **unknown: 16**
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00003002 (PC:0x001d48c0)
     => ADC sample: 0x00000083 -> 0x00003002: TabletA
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00001002 (PC:0x001d4980)
     => ADC sample: 0x00000083 -> 0x00001002: **unknown: 16**
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00003002 (PC:0x001d48c0)
     => ADC sample: 0x00000083 -> 0x00003002: TabletA
    [RUNT ASIC:WR:1c:adc-source] 0x01401c00 => 0x00001002 (PC:0x001d4980)
     => ADC sample: 0x00000083 -> 0x00001002: **unknown: 16**
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4168, buffer=0x0410ebe8, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4168, buffer=0x0050747c, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts: 0x00000083 -> 0x06004000: diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000002 (PC:0x001e0608)
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts: 0x00000083 -> 0x06004000: diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000002 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0298: swi_handler 0x000000: _GetPortSWI
    PC=0x001e0298: swi_handler 0x000000: _GetPortSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4232, buffer=0x0410ee9c, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4232, buffer=0x005074b4, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4280, buffer=0x0410dc48, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x005074b4, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004000 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001e0248)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001e0254)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00040400 (PC:0x001e0258)
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    [RUNT ASIC:RD:24:get-rtc] 0x01402400 => 0x00000002 (PC:0x001e05f8)
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410af64, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410af98, size=16, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbcc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410afd0, size=24, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410afd0, size=16, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410afd0, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410afd0, size=16, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dba8, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbd0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbac, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbd4, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4488, buffer=0x0410f800, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4488, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbac, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbd4, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4568, buffer=0x04110800, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4568, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db90, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4648, buffer=0x04111830, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4648, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db90, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4728, buffer=0x04112830, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4728, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db90, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbbc, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4824, buffer=0x04112f94, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4824, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbbc, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbbc, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4841
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dafc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db24, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4841
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dacc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410daf4, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dacc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410daf4, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410daf8, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db04, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4841
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dad4, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dafc, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4841
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dad4, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dafc, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5224, buffer=0x04114830, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5224, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5304, buffer=0x04115830, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5304, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbbc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbc8, size=16, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    [RUNT ASIC:RD:24:get-rtc] 0x01402400 => 0x00000002 (PC:0x001e05f8)
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db58, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db80, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5368, buffer=0x00000000, size=0, permissions=1
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db8c, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbbc, size=36, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=5368
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5400, buffer=0x0426b3ac, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410e914, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410db58, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410db64, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbec, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbf8, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0410dbdc, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e017c: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x00000000, size=0, permissions=0
    PC=0x001e0198: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x00000000, size=0, permissions=0
    PC=0x001e01a8: swi_handler 0x000000: _GetPortSWI
    PC=0x001e01bc: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=1
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4297
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e05a4: swi_handler 0x000016: SMemMsgCheckForDoneSWI ObjectId=4329
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParmsSWI ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4297
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b2e4, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b30c, size=32, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5464, buffer=0x042737ac, size=84, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5464, buffer=0x0410e8dc, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001cd14c: swi_handler 0x00001b: _MonitorDispatchSWI
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e02e8: swi_handler 0x000005: _GenericWithReturnSWI
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b2e0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b308, size=12, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    Read access: gNewtConfig, PC=0x0018c0a8
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b1a0, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b1c8, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b128, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b150, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5544, buffer=0x0426b25c, size=280, permissions=1
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b15c, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b18c, size=36, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=5544
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5576, buffer=0x0427ba94, size=364, permissions=0
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5576, buffer=0x0410e914, size=84, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5544
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5576, buffer=0x0410e968, size=256, permissions=84
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5544
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5576, buffer=0x0410e968, size=24, permissions=340
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0470: swi_handler 0x00001b: _MonitorDispatchSWI
    PC=0x001e0478: swi_handler 0x00001c: _MonitorExitSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b128, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b134, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b1bc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b1c8, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8d4: swi_handler 0x000003: _EnterAtomicSWI
    PC=0x001de8dc: swi_handler 0x000004: _ExitAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x000ccde8: irq_handler
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000004 (PC:0x001df07c)
    [RUNT ASIC:RD:04:get-interrupt] 0x01400400 => 0x00000004 (PC:0x001e05f8)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001e05f8)
    [RUNT ASIC:WR:08:clear-interrupt] 0x01400800 => 0x00000004 (PC:0x001e0608)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=4329
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4329
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=4329
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParmsSWI ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=0, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=4329
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=5522, msgId=1, msgFilter=8388608, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x00000000, size=0, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x00000000, size=0, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=5522, msgId=1, msgFilter=2, flags=8388608
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0427b9fc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0427ba24, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5593
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5593
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5576, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5593
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=5602, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b1e8, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b1f4, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b1e8, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b1f4, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e0298: swi_handler 0x000000: _GetPortSWI
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b2fc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b324, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b2fc, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b324, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5624, buffer=0x000dd4c4, size=17, permissions=1
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=5640, buffer=0x000dd4b8, size=10, permissions=1
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b328, size=8, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b330, size=28, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=5602, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=5624
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5624
    PC=0x001dfed0: swi_handler 0x00001a: unknown
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=5640
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5640
    PC=0x001dfed0: swi_handler 0x00001a: unknown
    Read access: gNewtConfig, PC=0x0009bf9c
    Read access: gNewtConfig, PC=0x0009c02c
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0427ba18, size=8, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=5602, msgId=1, msgFilter=-1, flags=0
    [RUNT ASIC:RD:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x01400c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts: 0x00000083 -> 0x06004004: ticks, diags, unknown-25, unknown-26, 
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b300, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b30c, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    Read access: gNewtConfig, PC=0x0009c288
    Read access: gNewtConfig, PC=0x0009c304
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b300, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b30c, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    Read access: gNewtConfig, PC=0x0009c288
    Read access: gNewtConfig, PC=0x0009c304
    PC=0x001e02e0: swi_handler 0x000005: _GenericWithReturnSWI
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b118, size=12, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=1, buffer=0x0426b140, size=8, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSendSWI ObjectId=4130, msgId=1, msgFilter=2, flags=0
    PC=0x001e0548: swi_handler 0x000010: _SMemCopyFromSharedSWI ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskIdSWI ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: _EnterFIQAtomicSWI
    PC=0x001de8ec: swi_handler 0x00001f: _ExitFIQAtomicSWI
    PC=0x001e0530: swi_handler 0x00000f: _SMemCopyToSharedSWI ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    PC=0x001dfee8: swi_handler 0x00001a: unknown
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDoneSWI ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceiveSWI ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSizeSWI ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBufferSWI ObjectId=2, buffer=0x0426b0a0, size=12, permissions=0