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
    unknown read: addr=0x00000000, PC=0x001d38d4...
    [RUNT ASIC:RD:00:unknown] 0x00000000 => 0x00000000 (PC:0x001d38d4)
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000073f (PC:0x001d38dc)
     => CPU pausing enabled?
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000000 (PC:0x001d38f4)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0xffffbfff (PC:0x001d3900)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x0000d402 (PC:0x001d390c)
     => enable interrupts was: 0x00000000 (), now: 0x0000d402 (rtc, adc, sound, diags, cardlock, )
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x000000f0 (PC:0x001d391c)
     => power on: 0x00000000 -> 0x000000f0: sound, serial, trim, unknown-7, 
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000004 (PC:0x001d8000)
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000005 (PC:0x001d8008)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000000 (PC:0x001d3c08)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000000 (PC:0x001d3c18)
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000033d (PC:0x001cc064)
     => CPU pausing disabled?
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0xffffffff (PC:0x001cc06c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001cc074)
     => enable interrupts was: 0x0000d402 (rtc, adc, sound, diags, cardlock, ), now: 0x00004000 (diags, )
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000073d (PC:0x001cc0cc)
     => CPU pausing disabled?
    [RUNT ASIC:WR:24:get-rtc] 0x00002400 => 0xa76c5b90 (PC:0x001e0608)
    unknown read: addr=0x00000000, PC=0x001d38d4...
    [RUNT ASIC:RD:00:unknown] 0x00000000 => 0x0000073d (PC:0x001d38d4)
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000073f (PC:0x001d38dc)
     => CPU pausing enabled?
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000000 (PC:0x001d38f4)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0xffffbfff (PC:0x001d3900)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x0000d402 (PC:0x001d390c)
     => enable interrupts was: 0x00004000 (diags, ), now: 0x0000d402 (rtc, adc, sound, diags, cardlock, )
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x000000f0 (PC:0x001d391c)
     => power on: 0x000000f0 -> 0x000000f0: sound, serial, trim, unknown-7, 
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000004 (PC:0x001d8000)
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000005 (PC:0x001d8008)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000000 (PC:0x001d3c08)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000000 (PC:0x001d3c18)
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000033d (PC:0x001cc064)
     => CPU pausing disabled?
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0xffffffff (PC:0x001cc06c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001cc074)
     => enable interrupts was: 0x0000d402 (rtc, adc, sound, diags, cardlock, ), now: 0x00004000 (diags, )
    [RUNT ASIC:WR:00:unknown] 0x00000000 => 0x0000073d (PC:0x001cc0cc)
     => CPU pausing disabled?
    [RUNT ASIC:RD:24:get-rtc] 0x00002400 => 0xa76c5b93 (PC:0x001e05f8)
    void newton_log_undef(void *, uint32_t) instr=0xe6000010, PC=0x001cbe70: SystemBoot
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x00000080 (PC:0x001cc08c)
     => power on: 0x000000f0 -> 0x00000080: unknown-7, 
    [RUNT ASIC:RD:1c:adc-source] 0x00001c00 => 0x00000000 (PC:0x000dfaf0)
    [RUNT ASIC:WR:1c:adc-source] 0x00001c00 => 0x00000000 (PC:0x000dfafc)
     => ADC sample: 0x00000000 -> 0x00000000: **unknown: 0**
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000000 (PC:0x000dfb30)
    [RUNT ASIC:RD:10:power] 0x00001000 => 0x00000080 (PC:0x000dfb34)
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x000000a0 (PC:0x000dfb3c)
     => power on: 0x00000080 -> 0x000000a0: serial, unknown-7, 
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000004 (PC:0x000dfb44)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06e6f5b3 (PC:0x001e05f8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06e6f5e5 (PC:0x000dfad0)
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000005 (PC:0x000dfb54)
    [RUNT ASIC:RD:80:ir-config] 0x00008008 => 0xffffffff (PC:0x000dfb60)
    [RUNT ASIC:WR:80:ir-config] 0x00008008 => 0xffffff03 (PC:0x000dfb60)
    [RUNT ASIC:RD:80:ir-config] 0x00008008 => 0xffffff03 (PC:0x000dfb64)
    [RUNT ASIC:WR:80:ir-config] 0x00008008 => 0xffffff00 (PC:0x000dfb64)
    [RUNT ASIC:RD:80:ir-config] 0x00008008 => 0xffffffff (PC:0x000dfb70)
    [RUNT ASIC:WR:80:ir-config] 0x00008008 => 0xffffff05 (PC:0x000dfb70)
    [RUNT ASIC:RD:80:ir-config] 0x00008008 => 0xffffff05 (PC:0x000dfb74)
    [RUNT ASIC:WR:80:ir-config] 0x00008008 => 0xffffff00 (PC:0x000dfb74)
    [RUNT ASIC:WR:80:ir-unknown] 0x00008000 => 0x00000001 (PC:0x000dfb7c)
    [RUNT ASIC:RD:10:power] 0x00001000 => 0x000000a0 (PC:0x000dfb80)
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x00000080 (PC:0x000dfb88)
     => power on: 0x000000a0 -> 0x00000080: unknown-7, 
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06e6f8ba (PC:0x001e05f8)
    [RUNT ASIC:RD:10:power] 0x00001000 => 0x00000080 (PC:0x001e064c)
    [RUNT ASIC:WR:10:power] 0x00001000 => 0x00000082 (PC:0x001e0658)
     => power on: 0x00000080 -> 0x00000082: lcd, unknown-7, 
    [RUNT ASIC:RD:1c:adc-source] 0x00001c00 => 0x00000000 (PC:0x001e064c)
    [RUNT ASIC:WR:1c:adc-source] 0x00001c00 => 0x00002000 (PC:0x001e0658)
     => ADC sample: 0x00000000 -> 0x00002000: **unknown: 32**
    [RUNT ASIC:RD:60:lcd-flush] 0x000060b8 => 0x00000000 (PC:0x001e0600)
    [RUNT ASIC:WR:60:lcd-flush] 0x000060b8 => 0x80000000 (PC:0x001e0600)
    [RUNT ASIC:RD:60:lcd-not-busy] 0x00006004 => 0x00000000 (PC:0x001e05f0)
    [RUNT ASIC:RD:60:lcd-flush] 0x000060b8 => 0x80000000 (PC:0x001e0600)
    [RUNT ASIC:WR:60:lcd-flush] 0x000060b8 => 0x88000000 (PC:0x001e0600)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06e6fe7d (PC:0x001e05f8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06e6ff13 (PC:0x001e05f8)
    [RUNT ASIC:RD:60:lcd-not-busy] 0x00006004 => 0x02000002 (PC:0x001e05f0)
    [RUNT ASIC:RD:60:lcd-flush] 0x000060b8 => 0x88000000 (PC:0x001e0600)
    [RUNT ASIC:WR:60:lcd-flush] 0x000060b8 => 0x80000000 (PC:0x001e0600)
    [RUNT ASIC:RD:60:lcd-not-busy] 0x00006004 => 0x00000000 (PC:0x001e05f0)
    [RUNT ASIC:RD:60:lcd-flush] 0x000060b8 => 0x80000000 (PC:0x001e0600)
    [RUNT ASIC:WR:60:lcd-flush] 0x000060b8 => 0x00000000 (PC:0x001e0600)
    [PCMCIA:READ] PC:0x001e064c addr:0x00007400 => val:0x00000000
    [PCMCIA:WRITE] PC:0x001e0658 addr:0x00007400 => val:0x00000000
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e0658)
     => enable interrupts was: 0x00004000 (diags, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x07ffbfff (PC:0x001e0608)
    gCurrentTask changed from:0x00000000 ???? to:0x00507688  at PC 0x0009d228
    Current Task: 0x00000000
    Priority: 0
    Stack Base: 0x00000000
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=00000000  r09=00000000   SP=00000000  SPSR=00000000
    r02=00000000  r06=00000000  r10=00000000   LR=00000000    
    r03=00000000  r07=00000000  r11=00000000   PC=00000000     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [PCMCIA:READ] PC:0x001e0634 addr:0x00007400 => val:0x00000000
    [PCMCIA:WRITE] PC:0x001e0640 addr:0x00007400 => val:0x00000000
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e0640)
     => enable interrupts was: 0x00004000 (diags, )
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x07ffbfff (PC:0x001e0608)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x07ffbfff (PC:0x001e0608)
    [PCMCIA:WRITE] PC:0x001e0608 addr:0x00006400 => val:0x030f001f
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e0658)
     => enable interrupts was: 0x00004000 (diags, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x02000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x00004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0640)
     => enable interrupts was: 0x00004000 (diags, ), now: 0x02004000 (diags, unknown-25, )
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts was: 0x02004000 (diags, unknown-25, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000400 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts was: 0x02004000 (diags, unknown-25, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00040000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts was: 0x02004000 (diags, unknown-25, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000800 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts was: 0x02004000 (diags, unknown-25, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000004 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0658)
     => enable interrupts was: 0x02004000 (diags, unknown-25, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x04000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x02004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0640)
     => enable interrupts was: 0x02004000 (diags, unknown-25, ), now: 0x06004000 (diags, unknown-25, unknown-26, )
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000008 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x01000000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00002000 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    [PCMCIA:WRITE] PC:0x001e0608 addr:0x00003400 => val:0x00000001
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0634)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0640)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4168, buffer=0x0410ebe8, size=84, permissions=0
    0x0107ebe8: 00000000 00000000 00000000 00000000 |................|
    0x0107ebf8: 00000000 00000000 00000000 00000000 |................|
    0x0107ec08: 00000000 00000000 00000000 00000000 |................|
    0x0107ec18: 00000000 00000000 00000000 00000000 |................|
    0x0107ec28: 00000000 00000000 00000000 00000000 |................|
    0x0107ec38: 00000000 00000000 00000000 00060000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4168, buffer=0x0050747c, size=84, permissions=0
    0x0100747c: 00000000 00000000 00000000 00000000 |................|
    0x0100748c: 00000000 00000000 00000000 00000000 |................|
    0x0100749c: 00000000 00000000 00000000 00000000 |................|
    0x010074ac: 00000000 00000000 0410ec3c 0410e030 |...............0|
    0x010074bc: 00001033 0410d000 00000000 6f626a6d |...3........objm|
    0x010074cc: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000002 (PC:0x001e0608)
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e064c)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001e0658)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000002 (PC:0x001e0608)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0298: swi_handler 0x000000: GetPort
    PC=0x001e0298: swi_handler 0x000000: GetPort
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4232, buffer=0x0410ee9c, size=84, permissions=0
    0x0107ee9c: 00000000 00000000 00000000 00000000 |................|
    0x0107eeac: 00000000 00000000 00000000 00000000 |................|
    0x0107eebc: 00000000 00000000 00000000 00000000 |................|
    0x0107eecc: 00000000 00000000 00000000 00000000 |................|
    0x0107eedc: 00000000 00000000 00000000 00000000 |................|
    0x0107eeec: 00000000 00000000 00000000 00060000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4232, buffer=0x005074b4, size=84, permissions=0
    0x010074b4: 0410ec3c 0410e030 00001033 0410d000 |.......0...3....|
    0x010074c4: 00000000 6f626a6d 00000000 00000000 |....objm........|
    0x010074d4: 00000000 00000000 00000000 00000000 |................|
    0x010074e4: 00000000 00000000 0410eef0 0410ee9c |................|
    0x010074f4: 00001073 0410d000 00000000 69646c65 |...s........idle|
    0x01007504: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    gCurrentTask changed from:0x00507688  to:0x0410ed98 idle at PC 0x0009d3dc
    Current Task: 0x00000000
    Priority: 0
    Stack Base: 0x0410eef0
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410EEF0  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410ED98  r09=00000000   SP=0410EE9C  SPSR=00000010
    r02=00000000  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00000000  r07=00000000  r11=00000000   PC=0009D1EC     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4280, buffer=0x0410dc48, size=84, permissions=0
    0x0107fc48: 00000000 00000000 00000000 00000000 |................|
    0x0107fc58: 00000000 00000000 00000000 00000000 |................|
    0x0107fc68: 00000000 00000000 00000000 00000000 |................|
    0x0107fc78: 00000000 00000000 00000000 00000000 |................|
    0x0107fc88: 00000000 00000000 00000000 00000000 |................|
    0x0107fc98: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x005074b4, size=84, permissions=0
    0x010074b4: 0410ec3c 0410e030 00001033 0410d000 |.......0...3....|
    0x010074c4: 00000000 6f626a6d 00000000 00000000 |....objm........|
    0x010074d4: 00000000 00000000 00000000 00000000 |................|
    0x010074e4: 00000000 00000000 0410dc9c 0410d448 |...............H|
    0x010074f4: 000010a3 0410d000 00000000 75736572 |............user|
    0x01007504: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f2b619 (PC:0x001de754)
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f2dfe5 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x18d45919 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004000 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004000 (diags, unknown-25, unknown-26, ), now: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f2e1d9 (PC:0x001de7c8)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e0248)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e0254)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00040400 (PC:0x001e0258)
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f34304 (PC:0x001de754)
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f36fd7 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06f4c9a4 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f371cb (PC:0x001de7c8)
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    [RUNT ASIC:RD:24:get-rtc] 0x00002400 => 0xa76c5b93 (PC:0x001e05f8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f39cdc (PC:0x001de754)
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f40f9b (PC:0x001de754)
    gCurrentTask changed from:0x0410ed98 idle to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410EC3C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410ACB0  r09=00000000   SP=0410EBE8  SPSR=00000010
    r02=00001033  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00000000  r07=00000000  r11=00000000   PC=0009DB04     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    [RUNT:ASIC] Raising interrupt 0x04: ticks, 
    PC=0x001dfe08: irq_handler
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001df07c)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001e05f8)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e05f8)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000004 (PC:0x001e0608)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f4d895 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f4e3b7 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f4f3d4 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06f66a57 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f4f5c8 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f5040a (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06f66a57 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f505fe (PC:0x001de7c8)
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f53f6a (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f54708 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f548fc (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f55883 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410DC9C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410ADB4  r09=00000000   SP=0410DC48  SPSR=00000010
    r02=00000000  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00000000  r07=00000000  r11=00000000   PC=000089A8     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: ffffd8ea 0410adb4 0410dc20 00000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410af64, size=20, permissions=1
    0x01012f64: 00000000 00000004 00000002 00000000 |................|
    0x01012f74: 00000001 6f626a6d 00000000 00000000 |....objm........|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f62358 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000001  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000010f6 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f75502 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f7651f (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06f8dba2 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f76713 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f7c5e6 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f7cd84 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f7cf78 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f7deff (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: ffffd8ea 0410adb4 0410dc20 00000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410af98, size=16, permissions=1
    0x01012f98: 00000000 00000004 00000001 0000ffff |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06f8d6f2 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000002  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001106 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa0de2 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa1dff (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06fb9482 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa1ff3 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa7ec6 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa8664 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa8858 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fa97df (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbcc, size=12, permissions=0
    0x0107fbcc: ffffd8ea 0410adb4 0410dc1c 00000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410afd0, size=24, permissions=1
    0x01012fd0: 00000000 00000004 00000003 00000000 |................|
    0x01012fe0: 00000001 00010000 00000000 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fb91df (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000003  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001116 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 75736572 |............user|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fce828 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fcf845 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x06fe6ec8 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fcfa39 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fd590c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fd60aa (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fd629e (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fd7225 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB4C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB18  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB48   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: ffffd8ea 0410adb4 0410dc20 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410afd0, size=16, permissions=1
    0x01012fd0: 00000000 00000004 00000001 0000ffff |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06fe659a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000004  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001126 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06ffc95d (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06ffd97a (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07014ffd (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x06ffdb6e (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07003a41 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070041df (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070043d3 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0700535a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: ffffd8ea 0410adb4 0410dc20 e00007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410afd0, size=20, permissions=1
    0x01012fd0: 00000000 00000004 00000002 00000000 |................|
    0x01012fe0: 00010001 00001116 00000000 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07014ab7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000005  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001136 00000000 00000000 |.......6........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0702b1b3 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0702c1d0 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07043853 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0702c3c4 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07032297 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07032a35 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07032c29 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07033bb0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: ffffd8ea 0410adb4 0410dc20 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410afd0, size=16, permissions=1
    0x01012fd0: 00000000 00000004 00000001 0001ffff |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07042f0c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000006  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001146 00000000 00000000 |.......F........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07057c40 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07058c5d (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x070702e0 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07058e51 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0705ed24 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0705f4c2 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0705f6b6 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0706063d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dba8, size=12, permissions=0
    0x0107fba8: ffffd8ea 0410dbd8 0410dbbc 0001ffff |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbd0, size=12, permissions=1
    0x0107fbd0: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07072a86 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000007  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001157 00000000 00000000 |.......W........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07086833 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07087850 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0709eed3 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07087a44 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0708d917 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0708e0b5 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0708e2a9 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0708f230 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB28  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAF4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB24   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbac, size=12, permissions=0
    0x0107fbac: ffffd8ea 00000000 0410afd0 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbd4, size=32, permissions=1
    0x0107fbd4: 00000000 00000008 00007f6c 000007d0 |...........l....|
    0x0107fbe4: 0410be2c 00000000 0000afd0 504d4752 |............PMGR|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0709dcdb (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000008  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4488, buffer=0x0410f800, size=84, permissions=0
    0x0107d800: 00000000 00000000 00000000 00000000 |................|
    0x0107d810: 00000000 00000000 00000000 00000000 |................|
    0x0107d820: 00000000 00000000 00000000 00000000 |................|
    0x0107d830: 00000000 00000000 00000000 00000000 |................|
    0x0107d840: 00000000 00000000 00000000 00000000 |................|
    0x0107d850: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4488, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00000000 0410f854 0410f030 |...........T...0|
    0x0107e91c: 00001173 0410d000 00000000 504d4752 |...s........PMGR|
    0x0107e92c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000116a 00000000 00000000 |.......j........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 504d4752 |............PMGR|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070d6491 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070d74ae (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x070eeb31 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070d76a2 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070dd575 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070ddd13 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070ddf07 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070dee8e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB2C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAF8  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB28   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbac, size=12, permissions=0
    0x0107fbac: ffffd8ea 0000116a 00000000 a0000000 |.......j........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbd4, size=32, permissions=1
    0x0107fbd4: 00000000 00000008 00007f74 000007d0 |...........t....|
    0x0107fbe4: 0410be88 00000000 0000afd0 5054424c |............PTBL|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x070ebfbc (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000009  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4568, buffer=0x04110800, size=84, permissions=0
    0x0107c800: 00000000 00000000 00000000 00000000 |................|
    0x0107c810: 00000000 00000000 00000000 00000000 |................|
    0x0107c820: 00000000 00000000 00000000 00000000 |................|
    0x0107c830: 00000000 00000000 00000000 00000000 |................|
    0x0107c840: 00000000 00000000 00000000 00000000 |................|
    0x0107c850: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4568, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00000000 04110854 04110030 |...........T...0|
    0x0107e91c: 000011c3 0410d000 00000000 5054424c |............PTBL|
    0x0107e92c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000011ba 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 0410f030 |...............0|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07123a8e (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07124aab (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0713c12e (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07124c9f (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0712ab72 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0712b310 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0712b504 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0712c48b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB2C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAF8  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB28   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    0x0107fb68: ffffd8ea 0013fabc 0013ff34 a0000000 |...........4....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db90, size=32, permissions=1
    0x0107fb90: 00000000 00000008 0013f6f0 00000800 |................|
    0x0107fba0: 041109d8 00000000 010033d8 464d4f4e |..........3.FMON|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0714147b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000A  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4648, buffer=0x04111830, size=84, permissions=0
    0x0107b830: 00000000 00000000 00000000 00000000 |................|
    0x0107b840: 00000000 00000000 00000000 00000000 |................|
    0x0107b850: 00000000 00000000 00000000 00000000 |................|
    0x0107b860: 00000000 00000000 00000000 00000000 |................|
    0x0107b870: 00000000 00000000 00000000 00000000 |................|
    0x0107b880: 00000000 00000000 00000000 00060000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4648, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00000000 04111884 04111030 |...............0|
    0x0107e91c: 00001213 0410d000 00000000 464d4f4e |............FMON|
    0x0107e92c: 00000000 00000000 00000000 00060000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000120a 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071791a5 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0717a1c2 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07191845 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0717a3b6 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07180289 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07180a27 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07180c1b (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07181ba2 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAB4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAE4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    0x0107fb68: ffffd8ea 0000120a 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db90, size=32, permissions=1
    0x0107fb90: 00000000 00000008 0013f770 00000800 |...........p....|
    0x0107fba0: 041109d8 00000000 000033d8 504d4f4e |..........3.PMON|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0718ecd0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000B  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4728, buffer=0x04112830, size=84, permissions=0
    0x0107a830: 00000000 00000000 00000000 00000000 |................|
    0x0107a840: 00000000 00000000 00000000 00000000 |................|
    0x0107a850: 00000000 00000000 00000000 00000000 |................|
    0x0107a860: 00000000 00000000 00000000 00000000 |................|
    0x0107a870: 00000000 00000000 00000000 00000000 |................|
    0x0107a880: 00000000 00000000 00000000 00080000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4728, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00000000 04112884 04112030 |...............0|
    0x0107e91c: 00001263 0410d000 00000000 504d4f4e |...c........PMON|
    0x0107e92c: 00000000 00000000 00000000 00080000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000125a 00000000 00000000 |.......Z........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 0009f030 |...............0|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071c6c52 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071c7c6f (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x071df2f2 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071c7e63 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071cdd36 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071ce4d4 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071ce6c8 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071cf64f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAB4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAE4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db68, size=12, permissions=0
    0x0107fb68: ffffd8ea 0410db98 0410db7c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db90, size=12, permissions=1
    0x0107fb90: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071de1db (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000C  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000012a7 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071f28e8 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071f3905 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0720af88 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071f3af9 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071f99cc (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071fa16a (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071fa35e (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x071fb2e5 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAB4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAE4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07203daa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000002  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=0410DBC4  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=0410DBD8   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0720b3ed (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=041109E0  r08=00000800  r12=0410DBDC  
    r01=00000002  r05=00000000  r09=00000000   SP=0410DBC4  SPSR=60000010
    r02=0410DBC4  r06=504D4F4E  r10=00000000   LR=000B3394    
    r03=00000000  r07=00000000  r11=0410DBD8   PC=001E0474     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    0x0107fb94: ffffd8ea 00000001 04110a08 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbbc, size=32, permissions=1
    0x0107fbbc: 00000000 00000008 000fea24 000003e8 |................|
    0x0107fbcc: 041109d8 00000000 0000f614 53544b55 |............STKU|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072168e2 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000D  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4824, buffer=0x04112f94, size=84, permissions=0
    0x0107af94: 00000000 00000000 00000000 00000000 |................|
    0x0107afa4: 00000000 00000000 00000000 00000000 |................|
    0x0107afb4: 00000000 00000000 00000000 00000000 |................|
    0x0107afc4: 00000000 00000000 00000000 00000000 |................|
    0x0107afd4: 00000000 00000000 00000000 00000000 |................|
    0x0107afe4: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4824, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00000000 04112fe8 04112bac |................|
    0x0107e91c: 000012c3 0410d000 00000000 53544b55 |............STKU|
    0x0107e92c: 00000000 00000000 00000000 0008f030 |...............0|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000012ba 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07242b9f (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07243bbc (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0725b23f (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07243db0 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07249c83 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0724a421 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0724a615 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0724b59c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB14  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAE0  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB10   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    0x0107fb94: ffffd8ea 0410dbc4 0410dba8 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbbc, size=12, permissions=1
    0x0107fbbc: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0725a128 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000E  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001307 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0726efa1 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0726ffbe (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07287641 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072701b2 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07276085 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07276823 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07276a17 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0727799e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB14  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAE0  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB10   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db94, size=12, permissions=0
    0x0107fb94: ffffd8ea 0410dbc4 0410dba8 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbbc, size=12, permissions=1
    0x0107fbbc: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07287b23 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000F  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001317 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0729c99c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0729d9b9 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x072b503c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0729dbad (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072a3a80 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072a421e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072a4412 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072a5399 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB14  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAE0  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB10   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072b591f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=00000000  
    r01=00000008  r05=04112AA8  r09=00000000   SP=04112F94  SPSR=00000010
    r02=0410DBA4  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=000FEA24  r07=00000000  r11=0410DBC0   PC=00007F64     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    0x0107ae88: ffffd8ea 04112eb8 04112e9c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    0x0107aeb0: 00000000 00000003 0000120a 04200000 |................|
    0x0107aec0: 00200000 00000000 00000000 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072ca74d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000001  r08=00000000  r12=0410EAD0  
    r01=000012E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000012D8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001325 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4841
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e12c7 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e22e4 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x072f9967 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e24d8 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e83ab (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e8b49 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e8d3d (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072e9cc4 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000000  r05=00000002  r09=00000000   SP=04112DD4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=04112E04   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072f5e20 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC4  r08=0410DBAC  r12=0410DBC4  
    r01=00000008  r05=0410ADB4  r09=00000004   SP=0410DBA4  SPSR=20000010
    r02=0410DBA4  r06=04111D70  r10=6B726E6C   LR=000FF0D0    
    r03=00000000  r07=00000001  r11=0410DBC0   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x072ff09c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000002  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB54  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB80   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0730f4f6 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB8C  r08=0410DBAC  r12=0410DB84  
    r01=00000002  r05=0410DB90  r09=00000004   SP=0410DB54  SPSR=40000010
    r02=0410DB54  r06=04111D70  r10=6B726E6C   LR=000FED1C    
    r03=00000004  r07=00000000  r11=0410DB80   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07314f4b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000006  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB70  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB88   PC=00007F64     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0731f1b2 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=04112DFC  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=04112E14   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0732a0b2 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04111F18  r08=00000000  r12=04112E18  
    r01=00000000  r05=041109D8  r09=04110A08   SP=04112DFC  SPSR=60000010
    r02=04112DFC  r06=04111F18  r10=04200000   LR=0013F3D4    
    r03=04111F18  r07=00000008  r11=04112E14   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07333027 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410fa24 PTBL at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x04110854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE88  r04=00000000  r08=00000000  r12=00000000  
    r01=00000001  r05=0410FA24  r09=00000000   SP=04110800  SPSR=00000010
    r02=00000000  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F74  r07=00000000  r11=04112E2C   PC=00007F64     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410fa24 PTBL to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07338a63 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x0410fa24
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=041107B0  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=041107C8   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07343f8a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410fa24 PTBL at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x04110854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=041107CC  r08=00000000  r12=041107CC  
    r01=00000000  r05=0410FA24  r09=00000000   SP=041107B0  SPSR=60000010
    r02=041107B0  r06=00000000  r10=00000000   LR=000B37AC    
    r03=00007F74  r07=00000000  r11=041107C8   PC=001E0474     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410fa24 PTBL to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0735463c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000105B  r08=00000000  r12=00000010  
    r01=00000001  r05=00001325  r09=00000100   SP=04112E04  SPSR=60000010
    r02=00000000  r06=04200000  r10=FFFFD8ED   LR=0013F2C0    
    r03=04111F18  r07=00000001  r11=04112E2C   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07365a4f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB8C  
    r01=00000006  r05=00000400  r09=00000004   SP=0410DB70  SPSR=20000010
    r02=0410DB70  r06=00000000  r10=6B726E6C   LR=000FEE14    
    r03=00000004  r07=0410D000  r11=0410DB88   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0736b16b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0000105B  r08=00000000  r12=00000010  
    r01=00000007  r05=00001325  r09=00000100   SP=04112F94  SPSR=60000010
    r02=0410DB74  r06=04200000  r10=FFFFD8ED   LR=0013F2C0    
    r03=000FEA24  r07=00000001  r11=0410DB88   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073724d9 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB8C  
    r01=00000007  r05=00000400  r09=00000004   SP=0410DB74  SPSR=20000010
    r02=0410DB74  r06=00000000  r10=6B726E6C   LR=000FF060    
    r03=00000004  r07=0410D000  r11=0410DB88   PC=001E0474     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dafc, size=12, permissions=0
    0x0107fafc: ffffd8ea 0410db2c 0410db10 0001ffff |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db24, size=12, permissions=1
    0x0107fb24: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07386817 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000010  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001337 00000000 00000000 |.......7........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0739ba78 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0739ca95 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x073b4118 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0739cc89 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073a2b5c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073a32fa (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073a34ee (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073a4475 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA7C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA48  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA78   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073ad241 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0000105B  r08=00000000  r12=00000010  
    r01=0000000A  r05=00001325  r09=00000100   SP=04112F94  SPSR=60000010
    r02=0410DB70  r06=04200000  r10=FFFFD8ED   LR=0013F2C0    
    r03=000FEA24  r07=00000001  r11=0410DB88   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073b3d62 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB8C  
    r01=0000000A  r05=04200C10  r09=00000004   SP=0410DB70  SPSR=60000010
    r02=0410DB70  r06=00000000  r10=6B726E6C   LR=000FED8C    
    r03=00000000  r07=0410D000  r11=0410DB88   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=38
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073c38c0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0000105B  r08=00000000  r12=00000010  
    r01=00000008  r05=00001325  r09=00000100   SP=04112F94  SPSR=60000010
    r02=0410DBA4  r06=04200000  r10=FFFFD8ED   LR=0013F2C0    
    r03=000FEA24  r07=00000001  r11=0410DBC0   PC=00007F64     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    0x0107ae88: ffffd8ea 04112eb8 04112e9c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    0x0107aeb0: 00000000 00000003 0000120a 04400000 |................|
    0x0107aec0: 00400000 00000000 00000000 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073dae62 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000002  r08=00000000  r12=0410EAD0  
    r01=000012E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000012D8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001345 00000000 00000000 |.......E........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4841
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f22f1 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f330e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0740a991 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f3502 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f93d5 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f9b73 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073f9d67 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x073facee (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000000  r05=00000002  r09=00000000   SP=04112DD4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=04112E04   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074055e0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC4  r08=0410DBAC  r12=0410DBC4  
    r01=00000008  r05=0410ADB4  r09=00000004   SP=0410DBA4  SPSR=20000010
    r02=0410DBA4  r06=04111D70  r10=6B726E6C   LR=000FF0D0    
    r03=00060000  r07=00000002  r11=0410DBC0   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0740ea05 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000002  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB24  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB50   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0741f62f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB5C  r08=00000000  r12=0410DB54  
    r01=00000002  r05=0410DB60  r09=00000004   SP=0410DB24  SPSR=40000010
    r02=0410DB24  r06=0410DBC0  r10=6B726E6C   LR=000FED1C    
    r03=00000004  r07=00000000  r11=0410DB50   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07425084 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000006  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB40  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB58   PC=00007F64     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0742fda9 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=04112DFC  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=04112E14   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0743aca9 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410FD18  r08=00000000  r12=04112E18  
    r01=00000000  r05=041109D8  r09=04110A08   SP=04112DFC  SPSR=60000010
    r02=04112DFC  r06=0410FD18  r10=04400000   LR=0013F3D4    
    r03=0410FD18  r07=00000008  r11=04112E14   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0744cacb (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB88  r08=00000000  r12=0410DB5C  
    r01=00000006  r05=00000400  r09=00000004   SP=0410DB40  SPSR=20000010
    r02=0410DB40  r06=00000000  r10=6B726E6C   LR=000FEE14    
    r03=00000004  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074521e7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FD18  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB44  r06=0410FD18  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074598d9 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB88  r08=00000000  r12=0410DB5C  
    r01=00000007  r05=00000400  r09=00000004   SP=0410DB44  SPSR=20000010
    r02=0410DB44  r06=00000000  r10=6B726E6C   LR=000FF060    
    r03=00000004  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dacc, size=12, permissions=0
    0x0107facc: ffffd8ea 0410dafc 0410dae0 0001ffff |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410daf4, size=12, permissions=1
    0x0107faf4: 00000000 00000005 00000001 0001ffff |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0746dfff (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000011  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001357 00000000 00000000 |.......W........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0748383c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07484859 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0749bedc (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07484a4d (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0748a920 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0748b0be (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0748b2b2 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0748c239 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA4C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA18  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA48   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07495005 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FD18  r08=00000000  r12=04112E18  
    r01=0000000A  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB40  r06=0410FD18  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0749beaa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB88  r08=00000000  r12=0410DB5C  
    r01=0000000A  r05=04400C10  r09=00000004   SP=0410DB40  SPSR=60000010
    r02=0410DB40  r06=00000000  r10=6B726E6C   LR=000FED8C    
    r03=00000000  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074a1882 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FD18  r08=00000000  r12=04112E18  
    r01=00000002  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB24  r06=0410FD18  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB50   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074b33e8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB5C  r08=00000000  r12=0410DB54  
    r01=00000002  r05=0410DB60  r09=00000004   SP=0410DB24  SPSR=40000010
    r02=0410DB24  r06=0410DBC0  r10=6B726E6C   LR=000FED1C    
    r03=00000004  r07=00000000  r11=0410DB50   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074b8e3d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FD18  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB40  r06=0410FD18  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB58   PC=00007F64     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074c4076 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=04112DFC  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=04112E14   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074cef76 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410FF64  r08=00000000  r12=04112E18  
    r01=00000000  r05=041109D8  r09=04110A08   SP=04112DFC  SPSR=60000010
    r02=04112DFC  r06=0410FF64  r10=04463000   LR=0013F3D4    
    r03=0410FF64  r07=00000008  r11=04112E14   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074de895 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB84  r08=00000000  r12=0410DB5C  
    r01=00000006  r05=00000400  r09=00000004   SP=0410DB40  SPSR=20000010
    r02=0410DB40  r06=00000000  r10=6B726E6C   LR=000FEE14    
    r03=00000004  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074e3fb1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FF64  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB44  r06=0410FF64  r10=04463000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x074eb897 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB84  r08=00000000  r12=0410DB5C  
    r01=00000007  r05=00000400  r09=00000004   SP=0410DB44  SPSR=20000010
    r02=0410DB44  r06=00000000  r10=6B726E6C   LR=000FF060    
    r03=00000004  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dacc, size=12, permissions=0
    0x0107facc: ffffd8ea 0410dafc 0410dae0 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410daf4, size=12, permissions=1
    0x0107faf4: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07500053 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000012  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001367 00000000 00000000 |.......g........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751553e (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751655b (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0752dbde (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751674f (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751c622 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751cdc0 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751cfb4 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0751df3b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA4C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA18  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA48   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07526d07 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FF64  r08=00000000  r12=04112E18  
    r01=0000000A  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB40  r06=0410FF64  r10=04463000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0752dda0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB84  r08=00000000  r12=0410DB5C  
    r01=0000000A  r05=04463C10  r09=00000004   SP=0410DB40  SPSR=60000010
    r02=0410DB40  r06=00000000  r10=6B726E6C   LR=000FED8C    
    r03=00000000  r07=0410D000  r11=0410DB58   PC=001E0474     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410daf8, size=12, permissions=0
    0x0107faf8: 00000005 00000001 0410ff9c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db04, size=8, permissions=1
    0x0107fb04: 00000001 00001367 0410ff9c a0000000 |.......g........|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0753b0db (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000013  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0754e26c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0754f289 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0756690c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0754f47d (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07555350 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07555aee (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07555ce2 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07556c69 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA78  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA44  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA74   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=38
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0756a6dd (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=0410FF64  r08=00000000  r12=04112E18  
    r01=00000008  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DBA4  r06=0410FF64  r10=04463000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DBC0   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    0x0107ae88: ffffd8ea 04112eb8 04112e9c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    0x0107aeb0: 00000000 00000003 0000120a 04800000 |................|
    0x0107aec0: 00200000 00001367 00000000 00000000 |.......g........|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0758c2ce (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000003  r08=00000000  r12=0410EAD0  
    r01=000012E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000012D8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001375 00000000 00000000 |.......u........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4841
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075a2f74 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075a3f91 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x075bb614 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075a4185 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075aa058 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075aa7f6 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075aa9ea (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075ab971 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000000  r05=00000002  r09=00000000   SP=04112DD4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=04112E04   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075b6b78 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC4  r08=0410DBAC  r12=0410DBC4  
    r01=00000008  r05=0410ADB4  r09=00000004   SP=0410DBA4  SPSR=20000010
    r02=0410DBA4  r06=04111D70  r10=6B726E6C   LR=000FF0D0    
    r03=00000000  r07=00000003  r11=0410DBC0   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075c19b0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000002  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB2C  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075d1892 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB64  r08=0410DBAC  r12=0410DB5C  
    r01=00000002  r05=0410DB68  r09=00000004   SP=0410DB2C  SPSR=00000010
    r02=0410DB2C  r06=04111D70  r10=6B726E6C   LR=000FED1C    
    r03=00000006  r07=40000000  r11=0410DB58   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075d7396 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000006  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB48  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB60   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x075fb539 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=04112DFC  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=04112E14   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07606439 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04113328  r08=00000000  r12=04112E18  
    r01=00000000  r05=041109D8  r09=04110A08   SP=04112DFC  SPSR=60000010
    r02=04112DFC  r06=04113328  r10=04200000   LR=0013F3D4    
    r03=04113328  r07=00000008  r11=04112E14   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=9
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=18
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07624178 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=00000006  r05=00001000  r09=00000004   SP=0410DB48  SPSR=20000010
    r02=0410DB48  r06=00000000  r10=6B726E6C   LR=000FEE14    
    r03=00000006  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07629894 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=04113328  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB4C  r06=04113328  r10=04200000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB60   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076317ba (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=00000007  r05=00001000  r09=00000004   SP=0410DB4C  SPSR=20000010
    r02=0410DB4C  r06=00000000  r10=6B726E6C   LR=000FF060    
    r03=00000006  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dad4, size=12, permissions=0
    0x0107fad4: ffffd8ea 0410db04 0410dae8 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dafc, size=12, permissions=1
    0x0107fafc: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0764baac (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000014  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001387 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076603ad (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076613ca (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07678a4d (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076615be (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07667491 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07667c2f (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07667e23 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07668daa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA54  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA20  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA50   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07671b76 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=04113328  r08=00000000  r12=04112E18  
    r01=0000000A  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB48  r06=04113328  r10=04200000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB60   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07678d9f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=0000000A  r05=04801010  r09=00000004   SP=0410DB48  SPSR=60000010
    r02=0410DB48  r06=00000000  r10=6B726E6C   LR=000FED8C    
    r03=00000000  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0767e56a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=04113328  r08=00000000  r12=04112E18  
    r01=0000000B  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB68  r06=04113328  r10=04200000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB88   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0768577a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBB4  r08=0410DBAC  r12=0410DB8C  
    r01=0000000B  r05=0410DBB8  r09=00000004   SP=0410DB68  SPSR=60000010
    r02=0410DB68  r06=04111D70  r10=6B726E6C   LR=000FEDC4    
    r03=00000000  r07=00000003  r11=0410DB88   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=38
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076940c7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=04113328  r08=00000000  r12=04112E18  
    r01=00000008  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DBA4  r06=04113328  r10=04200000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DBC0   PC=00007F64     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x04112e88, size=12, permissions=0
    0x0107ae88: ffffd8ea 04112eb8 04112e9c 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x04112eb0, size=20, permissions=1
    0x0107aeb0: 00000000 00000003 0000120a 04a00000 |................|
    0x0107aec0: 00200000 00000000 000033d8 504d4f4e |..........3.PMON|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076a83d3 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000004  r08=00000000  r12=0410EAD0  
    r01=000012E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000012D8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4841
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4841
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4824, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001395 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4841
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076bf2ea (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c0307 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x076d798a (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c04fb (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c63ce (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c6b6c (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c6d60 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076c7ce7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000000  r05=00000002  r09=00000000   SP=04112DD4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=04112E04   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076d37b8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC4  r08=0410DBAC  r12=0410DBC4  
    r01=00000008  r05=0410ADB4  r09=00000004   SP=0410DBA4  SPSR=20000010
    r02=0410DBA4  r06=04111D70  r10=6B726E6C   LR=000FF0D0    
    r03=00000000  r07=00000004  r11=0410DBC0   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076de69f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000002  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB2C  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB58   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076eb129 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DB64  r08=0410DBAC  r12=0410DB5C  
    r01=00000002  r05=0410DB68  r09=00000004   SP=0410DB2C  SPSR=00000010
    r02=0410DB2C  r06=04111D70  r10=6B726E6C   LR=000FED1C    
    r03=00000006  r07=40000000  r11=0410DB58   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x076f0c2d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=00000000  r08=00000000  r12=04112E08  
    r01=00000006  r05=00000002  r09=00000000   SP=04112F94  SPSR=60000010
    r02=0410DB48  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=000FEA24  r07=00000000  r11=0410DB60   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077151d1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x04112aa8
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=04112DFC  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=04112E14   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077200d1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000000  r05=041109D8  r09=04110A08   SP=04112DFC  SPSR=60000010
    r02=04112DFC  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=041135B4  r07=00000008  r11=04112E14   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=9
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=18
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0773de42 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=00000006  r05=00001000  r09=00000004   SP=0410DB48  SPSR=20000010
    r02=0410DB48  r06=00000000  r10=6B726E6C   LR=000FEE14    
    r03=00000006  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0774355e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB4C  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB60   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0774b808 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=00000007  r05=00001000  r09=00000004   SP=0410DB4C  SPSR=20000010
    r02=0410DB4C  r06=00000000  r10=6B726E6C   LR=000FF060    
    r03=00000006  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dad4, size=12, permissions=0
    0x0107fad4: ffffd8ea 0410db04 0410dae8 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dafc, size=12, permissions=1
    0x0107fafc: 00000000 00000005 00000001 900007f8 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07765afa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000015  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013a7 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0777a3fb (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0777b418 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07792a9b (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0777b60c (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077814df (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07781c7d (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07781e71 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07782df8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DA54  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DA20  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DA50   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0778bbc4 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=0000000A  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB48  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB60   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07793171 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBC0  r08=0410DBAC  r12=0410DB64  
    r01=0000000A  r05=04A01010  r09=00000004   SP=0410DB48  SPSR=60000010
    r02=0410DB48  r06=00000000  r10=6B726E6C   LR=000FED8C    
    r03=00000000  r07=0410D000  r11=0410DB60   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0779893c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=0000000B  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410DB68  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410DB88   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0779fed0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0410DBB4  r08=0410DBAC  r12=0410DB8C  
    r01=0000000B  r05=0410DBB8  r09=00000004   SP=0410DB68  SPSR=60000010
    r02=0410DB68  r06=04111D70  r10=6B726E6C   LR=000FEDC4    
    r03=00000000  r07=00000004  r11=0410DB88   PC=001E0474     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=38
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    0x0107fb60: ffffd8ea 04a11c00 04a01010 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    0x0107fb88: 00000000 00000003 00000000 70000000 |............p...|
    0x0107fb98: 04000000 00010000 00000000 00020000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077b4835 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000016  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013b5 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d088c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d18a9 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x077e8f2c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d1a9d (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d7970 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d810e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d8302 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077d9289 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE0  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAAC  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DADC   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    0x0107fb60: ffffd8ea 000013b5 00000000 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    0x0107fb88: 00000000 00000003 00000000 80000000 |................|
    0x0107fb98: 10000000 a0000000 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x077ec47e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000017  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013c5 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07818dc6 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07819de3 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07831466 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07819fd7 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0781feaa (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07820648 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0782083c (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078217c3 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE0  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAAC  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DADC   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db60, size=12, permissions=0
    0x0107fb60: ffffd8ea 000013c5 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db88, size=20, permissions=1
    0x0107fb88: 00000000 00000003 00000000 a0000000 |................|
    0x0107fb98: 04000000 00000000 00000000 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07834bc5 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000018  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=33
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013d5 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078510fe (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0785211b (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0786979e (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0785230f (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078581e2 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07858980 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07858b74 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07859afb (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAE0  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAAC  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DADC   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 04111d70 041033d8 a0000000 |.......p..3.....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04200c10 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0788ad81 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000019  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013e4 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0789d486 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0789e4a3 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x078b5b26 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0789e697 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078a456a (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078a4d08 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078a4efc (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078a5e83 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 000013e4 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04200c10 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078cc493 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001A  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000013f4 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078deb98 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078dfbb5 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x078f7238 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078dfda9 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078e5c7c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078e641a (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078e660e (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x078e7595 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 000013f4 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04400c10 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0790e19a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001B  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001404 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0792089f (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079218bc (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07938f3f (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07921ab0 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07927983 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07928121 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07928315 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0792929c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 00001404 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04400c10 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0796f288 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001C  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001414 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0798198d (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079829aa (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0799a02d (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07982b9e (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07988a71 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0798920f (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07989403 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0798a38a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04a01010 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079bf8aa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001D  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001424 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d1faf (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d2fcc (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x079ea64f (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d31c0 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d9093 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d9831 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079d9a25 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079da9ac (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 00001424 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000002 04400c10 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x079fc96c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001E  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001434 00000000 00000000 |.......4........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a0f071 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a1008e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07a27711 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a10282 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a16155 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a168f3 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a16ae7 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a17a6e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=37
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 00001434 00000000 a0000000 |.......4........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=32, permissions=1
    0x0107fba0: 00000000 00000008 0013f6f0 00000800 |................|
    0x0107fbb0: 041137e8 00001434 0100dc00 524f4d46 |..7....4....ROMF|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a5fe7c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000001F  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5224, buffer=0x04114830, size=84, permissions=0
    0x01072830: 00000000 00000000 00000000 00000000 |................|
    0x01072840: 00000000 00000000 00000000 00000000 |................|
    0x01072850: 00000000 00000000 00000000 00000000 |................|
    0x01072860: 00000000 00000000 00000000 00000000 |................|
    0x01072870: 00000000 00000000 00000000 00000000 |................|
    0x01072880: 00000000 0410d000 00000000 53544b55 |............STKU|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5224, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00001345 04114884 04114030 |.......E..H....0|
    0x0107e91c: 00001453 04400c10 00000000 524f4d46 |...S........ROMF|
    0x0107e92c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000144a 00000000 00000000 |.......J........|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a9827c (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a99299 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07ab091c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a9948d (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a9f360 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a9fafe (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07a9fcf2 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aa0c79 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 0000144a 00000000 a0000000 |.......J........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=32, permissions=1
    0x0107fba0: 00000000 00000008 0013f770 00000800 |...........p....|
    0x0107fbb0: 041137e8 00001434 0000dc00 524f4d50 |..7....4....ROMP|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aadda7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000020  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=42
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5304, buffer=0x04115830, size=84, permissions=0
    0x01071830: 00000000 00000000 00000000 00000000 |................|
    0x01071840: 00000000 00000000 00000000 00000000 |................|
    0x01071850: 00000000 00000000 00000000 00000000 |................|
    0x01071860: 00000000 00000000 00000000 00000000 |................|
    0x01071870: 00000000 00000000 00000000 00000000 |................|
    0x01071880: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5304, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 00000000 00000000 00000000 00000000 |................|
    0x0107e8ec: 00000000 00000000 00000000 00000000 |................|
    0x0107e8fc: 00000000 00000000 00000000 00000000 |................|
    0x0107e90c: 00000000 00001345 04115884 04115030 |.......E..X...P0|
    0x0107e91c: 000014a3 04400c10 00000000 524f4d50 |............ROMP|
    0x0107e92c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000149a 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00094b55 |..............KU|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ae63ff (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ae741c (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07afea9f (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ae7610 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aed4e3 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aedc81 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aede75 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07aeedfc (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db78, size=12, permissions=0
    0x0107fb78: ffffd8ea 0410dba8 0410db8c a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dba0, size=12, permissions=1
    0x0107fba0: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07afd988 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000021  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000014e7 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b12095 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b130b2 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07b2a735 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b132a6 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b19179 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b19917 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b19b0b (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b1aa92 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAF8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAC4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAF4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b23557 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410de54 PMGR at PC 0x001deaa0
    Current Task: 0x0410adb4
    Priority: 20
    Stack Base: 0x0410f854
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0410BE2C  r04=00000000  r08=00000000  r12=00000000  
    r01=00000002  r05=0410DE54  r09=00000000   SP=0410F800  SPSR=00000010
    r02=0410DBD4  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=00007F6C  r07=00000000  r11=0410DBE8   PC=00007F64     
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x0410de54 PMGR to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b2ac62 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=041137F0  r08=00000800  r12=0410DBEC  
    r01=00000002  r05=00001434  r09=00000000   SP=0410DBD4  SPSR=60000010
    r02=0410DBD4  r06=524F4D50  r10=00000000   LR=000B3394    
    r03=00000000  r07=00000000  r11=0410DBE8   PC=001E0474     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbbc, size=12, permissions=0
    0x0107fbbc: ffffffff 00000000 0410dbe8 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbc8, size=16, permissions=1
    0x0107fbc8: 0000000a 00140878 000013d5 0000144a |.......x.......J|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b36012 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000022  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b469e4 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b47a01 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07b5f084 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b47bf5 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b4dac8 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b4e266 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b4e45a (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b4f3e1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB3C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB08  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB38   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=43
    [RUNT ASIC:RD:24:get-rtc] 0x00002400 => 0xa76c5b93 (PC:0x001e05f8)
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db58, size=12, permissions=0
    0x0107fb58: ffffd8ea 04104170 00000000 0000144a |......Ap.......J|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db80, size=8, permissions=1
    0x0107fb80: 00000000 00000006 4c9d0058 900007f8 |........L..X....|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b672b1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000023  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000014f8 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b79c27 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b7ac44 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07b922c7 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b7ae38 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b80d0b (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b814a9 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b8169d (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b82624 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAD8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAA4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAD4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5368, buffer=0x00000000, size=0, permissions=1
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db8c, size=12, permissions=0
    0x0107fb8c: ffffd8ea 0410dbb8 0410dbc8 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbbc, size=36, permissions=1
    0x0107fbbc: 00000000 00000001 00000000 00180e98 |................|
    0x0107fbcc: 00006800 000014f8 0000000a 6b737276 |..h.........ksrv|
    0x0107fbdc: 000013e4 00000000 00000000 00050000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07b907d3 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000024  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=5368
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ba252d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000001  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8D4  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E900   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07baeaee (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115B0C  r08=00001503  r12=0410E904  
    r01=00000001  r05=04115B10  r09=00000000   SP=0410E8D4  SPSR=20000010
    r02=0410E8D4  r06=041136C8  r10=04103384   LR=000FECC8    
    r03=04115B0C  r07=00006800  r11=0410E900   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bb439a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8EC  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E904   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bc5aff (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115A84  r08=00001503  r12=0410E908  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8EC  SPSR=60000010
    r02=0410E8EC  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04115B0C  r07=00006800  r11=0410E904   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bcb298 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8EC  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E904   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bd70ed (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115A84  r08=00001503  r12=0410E908  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8EC  SPSR=60000010
    r02=0410E8EC  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04115B0C  r07=00006800  r11=0410E904   PC=001E0474     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5400, buffer=0x0426b3ac, size=84, permissions=0
    0x010763ac: 00000000 00000000 00000000 00000000 |................|
    0x010763bc: 00000000 00000000 00000000 00000000 |................|
    0x010763cc: 00000000 00000000 00000000 00000000 |................|
    0x010763dc: 00000000 00000000 00000000 00000000 |................|
    0x010763ec: 00000000 00000000 00000000 00000000 |................|
    0x010763fc: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410e914, size=84, permissions=0
    0x0107e914: 04115884 04115030 000014a3 04400c10 |..X...P0........|
    0x0107e924: 00000000 524f4d50 00000000 00000000 |....ROMP........|
    0x0107e934: 00000000 00000000 00000000 00000000 |................|
    0x0107e944: 00000000 00001325 0426b400 04263c00 |................|
    0x0107e954: 00001503 04200c10 00000000 6b737276 |............ksrv|
    0x0107e964: 00000000 00000000 00000000 00074b55 |..............KU|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bea35f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8E8  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8FC   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bf185d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115A84  r08=00001503  r12=0410E900  
    r01=00000007  r05=00000000  r09=00000000   SP=0410E8E8  SPSR=00000010
    r02=0410E8E8  r06=041136C8  r10=0426B400   LR=000FF060    
    r03=0410AD6C  r07=0426B400  r11=0410E8FC   PC=001E0474     
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001503 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00034d50 |..............MP|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bfadf9 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bfbe16 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07c13499 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07bfc00a (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c01edd (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c0267b (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c0286f (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c037f6 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB0C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAD8  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB08   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410db58, size=12, permissions=0
    0x0107fb58: 00000001 00000002 0410db88 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410db64, size=8, permissions=1
    0x0107fb64: 00000001 000014f8 0410db88 900007f8 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c106b3 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000025  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00034d50 |..............MP|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c215e4 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c22601 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07c39c84 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c227f5 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c286c8 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c28e66 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c2905a (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c29fe1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DAD8  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DAA4  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DAD4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbec, size=12, permissions=0
    0x0107fbec: ffffffff 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbf8, size=8, permissions=1
    0x0107fbf8: 00000003 00001503 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c36d59 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000026  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c4759b (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c485b8 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07c5fc3b (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c487ac (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c4e0bc (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c4e85a (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c4ea4e (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c4f9d5 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB6C  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB38  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB68   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0410dbd0, size=12, permissions=0
    0x0107fbd0: 00000000 00000000 0410dbec 900007f8 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0410dbdc, size=8, permissions=1
    0x0107fbdc: 00000001 00001503 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c5c207 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000027  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: ffffd8cd 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c6ad61 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c6bd7e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07c83401 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c6bf72 (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c71882 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c72020 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c72214 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c7319b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410adb4 user at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410dc9c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410DB50  
    r01=00000000  r05=00000002  r09=00000000   SP=0410DB1C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0410DB4C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=46
    PC=0x001e017c: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x00000000, size=0, permissions=0
    PC=0x001e0198: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x00000000, size=0, permissions=0
    PC=0x001e01a8: swi_handler 0x000000: GetPort
    PC=0x001e01bc: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=1
    gCurrentTask changed from:0x0410adb4 user to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07c80ae4 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000028  r08=00000000  r12=0410EAD0  
    r01=000010C9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000010B8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=00000001  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4297
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4297
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e05a4: swi_handler 0x000016: SMemMsgCheckForDone ObjectId=4329
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=3
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ca053d (PC:0x001de754)
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParms ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ca9930 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07dd180d (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ca9b24 (PC:0x001de7c8)
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=4280, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4297
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07cb1d06 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0426B400  r04=00000000  r08=00000000  r12=00000000  
    r01=00000000  r05=04115A84  r09=00000000   SP=0426B3AC  SPSR=00000010
    r02=00001503  r06=00000000  r10=00000000   LR=000088B8    
    r03=00000000  r07=00000000  r11=00000000   PC=00180E98     
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b2e4, size=12, permissions=0
    0x010762e4: ffffd8ea 001bcb2c 00000018 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b30c, size=32, permissions=1
    0x0107630c: 00000000 00000008 001cd2e4 00000400 |................|
    0x0107631c: 04200cdc 00000000 00000cdc 6d6e7472 |............mntr|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07cc3678 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000001  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07cd7c59 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000001  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E89C  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8C8   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ce435f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115D8C  r08=00001543  r12=0410E8CC  
    r01=00000001  r05=04115D90  r09=00000000   SP=0410E89C  SPSR=20000010
    r02=0410E89C  r06=041136C8  r10=04103384   LR=000FECC8    
    r03=04115D8C  r07=00000400  r11=0410E8C8   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ce9c0b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8B4  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8CC   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07cfb370 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115D04  r08=00001543  r12=0410E8D0  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8B4  SPSR=60000010
    r02=0410E8B4  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04115D8C  r07=00000400  r11=0410E8CC   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d00b09 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8B4  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8CC   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d0c95e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115D04  r08=00001543  r12=0410E8D0  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8B4  SPSR=60000010
    r02=0410E8B4  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04115D8C  r07=00000400  r11=0410E8CC   PC=001E0474     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5464, buffer=0x042737ac, size=84, permissions=0
    0x010767ac: 00000000 00000000 00000000 00000000 |................|
    0x010767bc: 00000000 00000000 00000000 00000000 |................|
    0x010767cc: 00000000 00000000 00000000 00000000 |................|
    0x010767dc: 00000000 00000000 00000000 00000000 |................|
    0x010767ec: 00000000 00000000 00000000 00000000 |................|
    0x010767fc: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5464, buffer=0x0410e8dc, size=84, permissions=0
    0x0107e8dc: 0410e8e8 0013fbf0 0013fb38 04115af8 |...........8..Z.|
    0x0107e8ec: 00000000 0410ea98 0410e900 00139d5c |................|
    0x0107e8fc: 0013fbdc 00000000 0009e288 00000000 |................|
    0x0107e90c: 00000000 00001325 04273800 0426c000 |..........8.....|
    0x0107e91c: 00001543 04200c10 00000000 6d6e7472 |...C........mntr|
    0x0107e92c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d1fbd0 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8B0  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8C4   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d270ce (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04115D04  r08=00001543  r12=0410E8C8  
    r01=00000007  r05=00000000  r09=00000000   SP=0410E8B0  SPSR=00000010
    r02=0410E8B0  r06=041136C8  r10=04273800   LR=000FF060    
    r03=0410AD6C  r07=04273800  r11=0410E8C4   PC=001E0474     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 0000153a 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d39148 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B264  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B230  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B260   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001cd14c: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d40bbe (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115d04 mntr at PC 0x001deaa0
    Current Task: 0x04115a84
    Priority: 20
    Stack Base: 0x04273800
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=04200CDC  r04=00000000  r08=00000000  r12=00000000  
    r01=00000002  r05=04115D04  r09=00000000   SP=042737AC  SPSR=00000010
    r02=0426B388  r06=00000000  r10=00000000   LR=001DEFAC    
    r03=001CD2E4  r07=00000000  r11=0426B3A8   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04115d04 mntr to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d4e2af (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=00000002  
    r01=00000002  r05=04115A84  r09=00000000   SP=0426B388  SPSR=60000010
    r02=0426B388  r06=00000000  r10=00000000   LR=00180EA8    
    r03=00000000  r07=00000000  r11=0426B3A8   PC=001CD150     
    PC=0x001e02e8: swi_handler 0x000005: Generic inSelector=41
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b2e0, size=12, permissions=0
    0x010762e0: ffffd8ea 04103a44 00000001 a0000000 |.......D........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b308, size=12, permissions=1
    0x01076308: 00000000 00000005 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d60775 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000002  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001587 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d7a88c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B260  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B22C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B25C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=40
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: Open: name='%<stdin>', mode=write, fp=1
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: istty, fp=1
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: Open: name='%<stdin>', mode=read, fp=2
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: istty, fp=2
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: Open: name='%<stdin>', mode=write, fp=3
    void newton_log_undef(void *, uint32_t) instr=0xe6000810, PC=0x001d32b4: TapFileCntl: istty, fp=3
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b1a0, size=12, permissions=0
    0x010761a0: ffffd8ea 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b1c8, size=8, permissions=1
    0x010761c8: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07d94acf (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000003  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001592 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dabc3e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B120  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B0EC  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B11C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b128, size=12, permissions=0
    0x01076128: ffffd8ea 0426b19c 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b150, size=8, permissions=1
    0x01076150: 00000000 00000006 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07db8e66 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000004  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000015a8 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dd009d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B0A8  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B074  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B0A4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    [RUNT:ASIC] Raising interrupt 0x04: ticks, 
    PC=0x000084c0: irq_handler
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001df07c)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001e05f8)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e05f8)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000004 (PC:0x001e0608)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dd2442 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dd334c (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dd3540 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07dd9b98 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ddabb5 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07df2238 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ddada9 (PC:0x001de7c8)
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5544, buffer=0x0426b25c, size=280, permissions=1
    0x0107625c: 00000164 00001592 01000000 00000000 |...d............|
    0x0107626c: 0026b2dc 00099d84 00000000 00000000 |................|
    0x0107627c: 04200d6c 00000000 00000000 00000000 |...l............|
    0x0107628c: 00000000 00000000 00000000 0026b304 |................|
    0x0107629c: 00000000 00000000 00000000 00000000 |................|
    0x010762ac: 00000001 00000002 00000000 00000000 |................|
    0x010762bc: 00000000 00000000 00000000 00000000 |................|
    0x010762cc: 00000000 00000000 00000000 00000000 |................|
    0x010762dc: 00000000 00000000 00000000 00000000 |................|
    0x010762ec: 00000000 00000000 00000000 00000000 |................|
    0x010762fc: 00000000 00000000 00000000 00000000 |................|
    0x0107630c: 00000000 00000000 00000000 00000000 |................|
    0x0107631c: 00000000 00000000 00000000 00000000 |................|
    0x0107632c: 00000000 00000000 00000000 00000000 |................|
    0x0107633c: 00000000 00000000 00000000 00000000 |................|
    0x0107634c: 00000000 00000000 00000000 00000000 |................|
    0x0107635c: 00000000 00000000 00000000 00000000 |................|
    0x0107636c: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b15c, size=12, permissions=0
    0x0107615c: ffffd8ea 0013fabc 0013ff34 a0000000 |...........4....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b18c, size=36, permissions=1
    0x0107618c: 00000000 00000001 00000000 00140cc4 |................|
    0x0107619c: 00001770 000015a8 0000000a 6e616d65 |...p........name|
    0x010761ac: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07de53df (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07de5b7d (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07de5d71 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07de6cf8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0410EAD0  
    r01=000010E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00000000  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4329
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4329
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParms ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07df66f8 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07f02add (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07df68ec (PC:0x001de7c8)
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=0, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: ffffd8e6 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=5544
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e10265 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000001  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8D4  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E900   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e1d21c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04114C70  r08=000015B3  r12=0410E904  
    r01=00000001  r05=04114C74  r09=00000000   SP=0410E8D4  SPSR=20000010
    r02=0410E8D4  r06=041136C8  r10=04103384   LR=000FECC8    
    r03=04114C70  r07=00001770  r11=0410E900   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e22ac8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8EC  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E904   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e34822 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04114BE8  r08=000015B3  r12=0410E908  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8EC  SPSR=60000010
    r02=0410E8EC  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04114C70  r07=00001770  r11=0410E904   PC=001E0474     
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e39fbb (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000006  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8EC  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E904   PC=00007F64     
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=12
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e45e10 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04114BE8  r08=000015B3  r12=0410E908  
    r01=00000006  r05=00000000  r09=00000000   SP=0410E8EC  SPSR=60000010
    r02=0410E8EC  r06=041136C8  r10=04103384   LR=000FEE14    
    r03=04114C70  r07=00001770  r11=0410E904   PC=001E0474     
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5576, buffer=0x0427ba94, size=364, permissions=0
    0x01076a94: 00000000 00000000 00000000 00000000 |................|
    0x01076aa4: 00000000 00000000 00000000 00000000 |................|
    0x01076ab4: 00000000 00000000 00000000 00000000 |................|
    0x01076ac4: 00000000 00000000 00000000 00000000 |................|
    0x01076ad4: 00000000 00000000 00000000 00000000 |................|
    0x01076ae4: 00000000 00000000 00000000 00000000 |................|
    0x01076af4: 00000000 00000000 00000000 00000000 |................|
    0x01076b04: 00000000 00000000 00000000 00000000 |................|
    0x01076b14: 00000000 00000000 00000000 00000000 |................|
    0x01076b24: 00000000 00000000 00000000 00000000 |................|
    0x01076b34: 00000000 00000000 00000000 00000000 |................|
    0x01076b44: 00000000 00000000 00000000 00000000 |................|
    0x01076b54: 00000000 00000000 00000000 00000000 |................|
    0x01076b64: 00000000 00000000 00000000 00000000 |................|
    0x01076b74: 00000000 00000000 00000000 00000000 |................|
    0x01076b84: 00000000 00000000 00000000 00000000 |................|
    0x01076b94: 00000000 00000000 00000000 00000000 |................|
    0x01076ba4: 00000000 00000000 00000000 00000000 |................|
    0x01076bb4: 00000000 00000000 00000000 00000000 |................|
    0x01076bc4: 00000000 00000000 00000000 00000000 |................|
    0x01076bd4: 00000000 00000000 00000000 00000000 |................|
    0x01076be4: 00000000 00000000 00000000 00000000 |................|
    0x01076bf4: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5576, buffer=0x0410e914, size=84, permissions=0
    0x0107e914: 04273800 0426c000 00001543 04200c10 |..8........C....|
    0x0107e924: 00000000 6d6e7472 00000000 00000000 |....mntr........|
    0x0107e934: 00000000 00000000 00000000 00000000 |................|
    0x0107e944: 00000000 00001325 0427bc00 04274400 |..............D.|
    0x0107e954: 000015b3 04200c10 00000000 6e616d65 |............name|
    0x0107e964: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5544
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5576, buffer=0x0410e968, size=256, permissions=84
    0x0107e968: 00000164 00001592 01000000 00000000 |...d............|
    0x0107e978: 0026b2dc 00099d84 00000000 00000000 |................|
    0x0107e988: 04200d6c 00000000 00000000 00000000 |...l............|
    0x0107e998: 00000000 00000000 00000000 0026b304 |................|
    0x0107e9a8: 00000000 00000000 00000000 00000000 |................|
    0x0107e9b8: 00000001 00000002 00000000 00000000 |................|
    0x0107e9c8: 00000000 00000000 00000000 00000000 |................|
    0x0107e9d8: 00000000 00000000 00000000 00000000 |................|
    0x0107e9e8: 00000000 00000000 00000000 00000000 |................|
    0x0107e9f8: 00000000 00000000 00000000 00000000 |................|
    0x0107ea08: 00000000 00000000 00000000 00000000 |................|
    0x0107ea18: 00000000 00000000 00000000 00000000 |................|
    0x0107ea28: 00000000 00000000 00000000 00000000 |................|
    0x0107ea38: 00000000 00000000 00000000 00000000 |................|
    0x0107ea48: 00000000 00000000 00000000 00000000 |................|
    0x0107ea58: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5544
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5576, buffer=0x0410e968, size=24, permissions=340
    0x0107e968: 00000000 00000000 00000000 00000000 |................|
    0x0107e978: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0470: swi_handler 0x00001b: MonitorDispatch
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e6ba5c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04112aa8 STKU at PC 0x001deaa0
    Current Task: 0x0410acb0
    Priority: 20
    Stack Base: 0x04112fe8
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=041109D8  r04=041135B4  r08=00000000  r12=04112E18  
    r01=00000007  r05=041109D8  r09=04110A08   SP=04112F94  SPSR=60000010
    r02=0410E8E8  r06=041135B4  r10=04400000   LR=0013F3D4    
    r03=000FEA24  r07=00000008  r11=0410E8FC   PC=00007F64     
    PC=0x001e0478: swi_handler 0x00001c: MonitorExit
    gCurrentTask changed from:0x04112aa8 STKU to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e72f5a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=04114BE8  r08=00000154  r12=0410E900  
    r01=00000007  r05=00000000  r09=00000018   SP=0410E8E8  SPSR=00000010
    r02=0410E8E8  r06=041136C8  r10=0427BC00   LR=000FF060    
    r03=0410AD6C  r07=0427BCE8  r11=0410E8FC   PC=001E0474     
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000015b3 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e80a01 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B0DC  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B0A8  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B0D8   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b128, size=12, permissions=0
    0x01076128: 00000001 00000002 0426b158 a0000000 |...........X....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b134, size=8, permissions=1
    0x01076134: 00000001 000015a8 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07e8d8be (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000006  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ea2cfa (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B0A8  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B074  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B0A4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b1bc, size=12, permissions=0
    0x010761bc: ffffffff 6e616d65 00001770 a0000000 |....name...p....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b1c8, size=8, permissions=1
    0x010761c8: 00000003 000015b3 00001770 a0000000 |...........p....|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07eafa59 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000007  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8d4: swi_handler 0x000003: EnterAtomic
    PC=0x001de8dc: swi_handler 0x000004: ExitAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ec3fbd (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ec503e (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ec605b (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07edd6de (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ec624f (PC:0x001de7c8)
    gCurrentTask changed from:0x00000000 ???? to:0x04114be8 name at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0427bc00
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=0427BAE8  r04=00000000  r08=00000000  r12=00000000  
    r01=00000118  r05=04114BE8  r09=00000000   SP=0427BA94  SPSR=00000010
    r02=000015B3  r06=00000000  r10=00000000   LR=000088B8    
    r03=00000000  r07=00000000  r11=00000000   PC=00140CC4     
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=5522, msgId=1, msgFilter=8388608, flags=0
    gCurrentTask changed from:0x04114be8 name to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ecc1b8 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ecc956 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07f02add (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07eccb4a (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ecdad1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B13C  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B108  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B138   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x00000000, size=0, permissions=0
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x00000000, size=0, permissions=1
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=5522, msgId=1, msgFilter=2, flags=8388608
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07eda10f (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04114be8 name at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0427bc00
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000008  r08=00000000  r12=0427BA58  
    r01=00001529  r05=04114BE8  r09=00000000   SP=0427B9F0  SPSR=60000010
    r02=00001518  r06=0427BA70  r10=00000000   LR=0014009C    
    r03=00800000  r07=00000000  r11=0427BA44   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0427b9fc, size=12, permissions=0
    0x010769fc: ffffd8ea 00000008 0427ba08 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0427ba24, size=8, permissions=1
    0x01076a24: 00000000 00000000 00001770 a0000000 |...........p....|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04114be8 name to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ee7832 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000001  r08=00000000  r12=0410EAD0  
    r01=000015D9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=000015C8  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5593
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5593
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5576, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000015e2 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5593
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07efeb95 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04114be8 name at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0427bc00
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000008  r08=00000000  r12=0427B97C  
    r01=00001529  r05=00000002  r09=00000000   SP=0427B948  SPSR=60000010
    r02=00001518  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00800000  r07=00000000  r11=0427B978   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    [RUNT:ASIC] Raising interrupt 0x04: ticks, 
    PC=0x0009bf94: irq_handler
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001df07c)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001e05f8)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e05f8)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000004 (PC:0x001e0608)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f03712 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f0728b (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f0747f (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f08131 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f0914e (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x07f207d1 (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f09342 (PC:0x001de7c8)
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=5602, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x04114be8 name to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f14323 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f14ac1 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f14cb5 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f15c3c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000001  r08=00000000  r12=0410EAD0  
    r01=000010E9  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00000000  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4329
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4329
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParms ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f25f51 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x08033dad (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f26145 (PC:0x001de7c8)
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=0, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: ffffd8e6 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f2e5e3 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B180  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B14C  SPSR=60000010
    r02=00000000  r06=0426B260  r10=00800000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B17C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b1e8, size=12, permissions=0
    0x010761e8: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b1f4, size=8, permissions=1
    0x010761f4: 00000001 000015b3 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f3c27e (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000009  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: ffffd8cd 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f4f4d7 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B168  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B134  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B164   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b1e8, size=12, permissions=0
    0x010761e8: ffffd8cd 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b1f4, size=8, permissions=1
    0x010761f4: 00000001 00001592 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f5c330 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000A  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f7311b (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B168  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B134  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B164   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e0298: swi_handler 0x000000: GetPort
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b2fc, size=12, permissions=0
    0x010762fc: ffffd8ea 04103a44 00000001 a0000000 |.......D........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b324, size=8, permissions=1
    0x01076324: 00000000 00000006 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f83d2c (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000B  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 000015f8 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07f9af63 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B27C  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B248  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B278   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b2fc, size=12, permissions=0
    0x010762fc: ffffd8ea 04103a44 00000001 a0000000 |.......D........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b324, size=8, permissions=1
    0x01076324: 00000000 00000006 00000001 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07faaaa8 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000C  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001608 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00030000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07fc1cdf (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B27C  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B248  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B278   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5624, buffer=0x000dd4c4, size=17, permissions=1
    0x000dd4c4: 524f4d44 6f6d6169 6e4d616e 61676572 |ROMDomainManager|
    0x000dd4d4: 00000000 6d6e7472 00000000 00000000 |....mntr........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=5640, buffer=0x000dd4b8, size=10, permissions=1
    0x000dd4b8: 54554d6f 6e69746f 00000000 a0000000 |TUMonito........|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b328, size=8, permissions=0
    0x01076328: 00000006 001405d8 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b330, size=28, permissions=1
    0x01076330: 00000001 0000144a 00000000 00000000 |.......J........|
    0x01076340: 00000000 000015f8 00001608 00000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=5602, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07fd11e4 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04114be8 name at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0427bc00
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000D  r08=00000000  r12=0427B9E8  
    r01=00001529  r05=04114BE8  r09=00000000   SP=0427B980  SPSR=60000010
    r02=00001518  r06=0427BA04  r10=0427BA00   LR=0014009C    
    r03=08000000  r07=00000000  r11=0427B9D4   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=5624
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5624
    PC=0x001dfed0: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=5640
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5640
    PC=0x001dfed0: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0427ba18, size=8, permissions=0
    0x01076a18: 0009c070 001405d8 00000000 a0000000 |...p............|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ff40ae (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ff50cb (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0800c74e (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ff52bf (PC:0x001de7c8)
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=5602, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x04114be8 name to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ffab84 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ffb322 (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x08033dad (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ffb516 (PC:0x001de7c8)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x07ffc49d (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B2A8  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B274  SPSR=60000010
    r02=00000000  r06=0426B374  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B2A4   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b300, size=12, permissions=0
    0x01076300: 0426b330 0000001c 00000000 a0000000 |...0............|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b30c, size=8, permissions=1
    0x0107630c: 00000001 000015f8 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0800935a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000E  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0801e796 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B280  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B24C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B27C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b300, size=12, permissions=0
    0x01076300: 00000001 041033d8 0426b330 a0000000 |......3....0....|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b30c, size=8, permissions=1
    0x0107630c: 00000001 00001608 4c9d0058 900007f8 |........L..X....|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0802e358 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=0000000F  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    [RUNT:ASIC] Raising interrupt 0x04: ticks, 
    PC=0x001de9b4: irq_handler
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001df07c)
    [RUNT ASIC:RD:04:get-interrupt] 0x00000400 => 0x00000004 (PC:0x001e05f8)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001e05f8)
    [RUNT ASIC:WR:08:clear-interrupt] 0x00000800 => 0x00000004 (PC:0x001e0608)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08034b72 (PC:0x001de754)
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08035a7c (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0871151c (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08035c70 (PC:0x001de7c8)
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=4329
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=4329
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=4329, buffer=0x00000000, size=0, permissions=1
    PC=0x001e0560: swi_handler 0x000011: SMemMsgSetTimerParms ObjectId=4329
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=4329, msgFilter=0, flags=0
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0805750f (PC:0x001de794)
    [RUNT ASIC:WR:38:set-ticks-alarm] 0x00003800 => 0x0816507d (PC:0x001de6c4)
    [RUNT ASIC:RD:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6c8)
    [RUNT ASIC:WR:0c:enable-interrupt] 0x00000c00 => 0x06004004 (PC:0x001de6d0)
     => enable interrupts was: 0x06004004 (ticks, diags, unknown-25, unknown-26, )
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08057703 (PC:0x001de7c8)
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=0, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: ffffd8e6 00000000 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00000000 |................|
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=4329
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0805fba1 (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B280  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B24C  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B27C   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e02e0: swi_handler 0x000005: Generic inSelector=44
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b118, size=12, permissions=0
    0x01076118: ffffd8ea 00000000 00000000 a0000000 |................|
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=1, buffer=0x0426b140, size=8, permissions=1
    0x01076140: 00000000 00000000 00000000 a0000000 |................|
    PC=0x001e037c: swi_handler 0x000001: PortSend ObjectId=4130, msgId=1, msgFilter=2, flags=0
    gCurrentTask changed from:0x04115a84 ksrv to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x0807294a (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x0410acb0 objm at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 20
    Stack Base: 0x0410ec3c
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000010  r08=00000000  r12=0410EAD0  
    r01=00001529  r05=00000000  r09=00000000   SP=0410EA68  SPSR=60000010
    r02=00001518  r06=0410EB50  r10=0410EB10   LR=0014009C    
    r03=08000000  r07=00000000  r11=0410EABC   PC=001E0390     
    PC=0x001e0548: swi_handler 0x000010: SMemCopyFromShared ObjectId=5417
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e0574: swi_handler 0x000013: SMemMsgGetSenderTaskId ObjectId=5417
    PC=0x001de8e4: swi_handler 0x00001e: EnterFIQAtomic
    PC=0x001de8ec: swi_handler 0x00001f: ExitFIQAtomic
    PC=0x001e0530: swi_handler 0x00000f: SMemCopyToShared ObjectId=5400, buffer=0x0410eb64, size=44, permissions=0
    0x0107eb64: 00000000 00001612 00000000 00000000 |................|
    0x0107eb74: 00000000 00000000 00000000 00000000 |................|
    0x0107eb84: 00000000 00000000 00000000 00037472 |..............tr|
    PC=0x001dfee8: swi_handler 0x00001a: LowLevelCopyDone
    PC=0x001e05e8: swi_handler 0x000017: SMemMsgMsgDone ObjectId=5417
    PC=0x001e038c: swi_handler 0x000002: PortReceive ObjectId=4130, msgId=1, msgFilter=-1, flags=0
    gCurrentTask changed from:0x0410acb0 objm to:0x00000000 ???? at PC 0x000e7f40
    [RUNT ASIC:RD:34:get-ticks] 0x00003400 => 0x08089cad (PC:0x001de754)
    gCurrentTask changed from:0x00000000 ???? to:0x04115a84 ksrv at PC 0x001deaa0
    Current Task: 0x00000000
    Priority: 10
    Stack Base: 0x0426b400
    Fault Address: 0x00000000
    Fault Status: 0x00000000
    r00=00000000  r04=00000000  r08=00000000  r12=0426B098  
    r01=00000000  r05=00000002  r09=00000000   SP=0426B064  SPSR=60000010
    r02=00000000  r06=0410ED80  r10=00000000   LR=0013FF20    
    r03=00000000  r07=00000000  r11=0426B094   PC=001E0380     
    PC=0x001e04f8: swi_handler 0x00000e: SMemGetSize ObjectId=2
    PC=0x001e04ec: swi_handler 0x00000d: SMemSetBuffer ObjectId=2, buffer=0x0426b0a0, size=12, permissions=0
    0x010760a0: ffffd8ea 0426b114 00000000 a0000000 |................|
    *addr=0x0426aff4, addr1=0x01000108, desc1=0x01078c71, addr2=0x01078da8, desc2=0x00000000
    arm_mmu_fault(addr=0x0426aff4, status=7, domn=3)
    PC=0x0013fe5c: data_handler
