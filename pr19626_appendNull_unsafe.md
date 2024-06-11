# Java Code
```java
class AbstractStringBuilder {
    static final Unsafe UNSAFE = Unsafe.getUnsafe();
    static final int NULL_LATIN1;
    static final long NULL_UTF16;

    private AbstractStringBuilder appendNull() {
        int count = this.count;
        ensureCapacityInternal(count + 4);
        byte[] val = this.value;
        if (isLatin1()) {
            val[count    ] = 'n';
            val[count + 1] = 'u';
            val[count + 2] = 'l';
            val[count + 3] = 'l';
        } else {
            UNSAFE.putLong(val, Unsafe.ARRAY_BYTE_BASE_OFFSET + (count << 1), NULL_UTF16);
        }
        this.count = count + 4;
        return this;
    }
}
```

# ASM
```
CompileCommand: compileonly *StringBuilder.appendNull bool compileonly = true

Compiled method (n/a) 186    1     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLLLL)L (native)
 total in heap  [0x00000001042f9408,0x00000001042f95b0] = 424
 relocation     [0x00000001042f94f0,0x00000001042f9508] = 24
 main code      [0x00000001042f9540,0x00000001042f95b0] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001134368d8} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  # parm5:    c_rarg6:c_rarg6
                        = 'java/lang/Object'
  # parm6:    c_rarg7:c_rarg7
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001042f9540:   nop
 ;; verify_klass {
  0x00000001042f9544:   cbz x7, 0x00000001042f957c
  0x00000001042f9548:   stp x8, x9, [sp, #-16]!
  0x00000001042f954c:   ldr w9, [x7, #8]
  0x00000001042f9550:   eor x9, x9, #0x3ff00000000
  0x00000001042f9554:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042f9558:   ldr x8, [x8, #1528]
  0x00000001042f955c:   cmp x9, x8
  0x00000001042f9560:   b.eq  0x00000001042f9588  // b.none
  0x00000001042f9564:   ldr x9, [x9, #64]
  0x00000001042f9568:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042f956c:   ldr x8, [x8, #1528]
  0x00000001042f9570:   cmp x9, x8
  0x00000001042f9574:   b.eq  0x00000001042f9588  // b.none
  0x00000001042f9578:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001042f957c:   dcps1 #0xdeae
  0x00000001042f9580:   .inst 0x039e865f ; undefined
  0x00000001042f9584:   udf #1
 ;; L_ok:
  0x00000001042f9588:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042f958c:   ldr w12, [x7, #36]
  0x00000001042f9590:   lsl x12, x12, #3
  0x00000001042f9594:   ldr x12, [x12, #16]
  0x00000001042f9598:   cbz x12, 0x00000001042f95a4
  0x00000001042f959c:   ldr x8, [x12, #88]
  0x00000001042f95a0:   br  x8
  0x00000001042f95a4:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001042f95a8:   add x8, x8, #0x900
  0x00000001042f95ac:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 196    2     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)L (native)
 total in heap  [0x00000001042feb88,0x00000001042fed30] = 424
 relocation     [0x00000001042fec70,0x00000001042fec88] = 24
 main code      [0x00000001042fecc0,0x00000001042fed30] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000011348d408} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001042fecc0:   nop
 ;; verify_klass {
  0x00000001042fecc4:   cbz x3, 0x00000001042fecfc
  0x00000001042fecc8:   stp x8, x9, [sp, #-16]!
  0x00000001042feccc:   ldr w9, [x3, #8]
  0x00000001042fecd0:   eor x9, x9, #0x3ff00000000
  0x00000001042fecd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042fecd8:   ldr x8, [x8, #1528]
  0x00000001042fecdc:   cmp x9, x8
  0x00000001042fece0:   b.eq  0x00000001042fed08  // b.none
  0x00000001042fece4:   ldr x9, [x9, #64]
  0x00000001042fece8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042fecec:   ldr x8, [x8, #1528]
  0x00000001042fecf0:   cmp x9, x8
  0x00000001042fecf4:   b.eq  0x00000001042fed08  // b.none
  0x00000001042fecf8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001042fecfc:   dcps1 #0xdeae
  0x00000001042fed00:   .inst 0x039e865f ; undefined
  0x00000001042fed04:   udf #1
 ;; L_ok:
  0x00000001042fed08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042fed0c:   ldr w12, [x3, #36]
  0x00000001042fed10:   lsl x12, x12, #3
  0x00000001042fed14:   ldr x12, [x12, #16]
  0x00000001042fed18:   cbz x12, 0x00000001042fed24
  0x00000001042fed1c:   ldr x8, [x12, #88]
  0x00000001042fed20:   br  x8
  0x00000001042fed24:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001042fed28:   add x8, x8, #0x900
  0x00000001042fed2c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 199    3     n       java.lang.invoke.MethodHandle::invokeBasic(LLLLLL)L (native)
 total in heap  [0x00000001042fee88,0x00000001042fefb8] = 304
 relocation     [0x00000001042fef70,0x00000001042fef78] = 8
 main code      [0x00000001042fef80,0x00000001042fefb8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113496ae8} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm3:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  # parm4:    c_rarg6:c_rarg6
                        = 'java/lang/Object'
  # parm5:    c_rarg7:c_rarg7
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x00000001042fef80:   nop
 ;; jump_to_lambda_form {
  0x00000001042fef84:   ldr w12, [x1, #20]
  0x00000001042fef88:   lsl x12, x12, #3
  0x00000001042fef8c:   ldr w12, [x12, #40]
  0x00000001042fef90:   lsl x12, x12, #3
  0x00000001042fef94:   ldr w12, [x12, #36]
  0x00000001042fef98:   lsl x12, x12, #3
  0x00000001042fef9c:   ldr x12, [x12, #16]
  0x00000001042fefa0:   cbz x12, 0x00000001042fefac
  0x00000001042fefa4:   ldr x8, [x12, #88]
  0x00000001042fefa8:   br  x8
  0x00000001042fefac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001042fefb0:   add x8, x8, #0x900
  0x00000001042fefb4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 200    4     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLLLLLL)L (native)
 total in heap  [0x00000001042ff188,0x00000001042ff418] = 656
 relocation     [0x00000001042ff270,0x00000001042ff2a8] = 56
 main code      [0x00000001042ff2c0,0x00000001042ff414] = 340
 stub code      [0x00000001042ff414,0x00000001042ff418] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113496c90} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  # parm5:    c_rarg6:c_rarg6
                        = 'java/lang/Object'
  # parm6:    c_rarg7:c_rarg7
                        = 'java/lang/Object'
  # parm7:    c_rarg0:c_rarg0
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001042ff2c0:   nop
 ;; verify_klass {
  0x00000001042ff2c4:   cbz x0, 0x00000001042ff2fc
  0x00000001042ff2c8:   stp x8, x9, [sp, #-16]!
  0x00000001042ff2cc:   ldr w9, [x0, #8]
  0x00000001042ff2d0:   eor x9, x9, #0x3ff00000000
  0x00000001042ff2d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ff2d8:   ldr x8, [x8, #1528]
  0x00000001042ff2dc:   cmp x9, x8
  0x00000001042ff2e0:   b.eq  0x00000001042ff308  // b.none
  0x00000001042ff2e4:   ldr x9, [x9, #64]
  0x00000001042ff2e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ff2ec:   ldr x8, [x8, #1528]
  0x00000001042ff2f0:   cmp x9, x8
  0x00000001042ff2f4:   b.eq  0x00000001042ff308  // b.none
  0x00000001042ff2f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001042ff2fc:   dcps1 #0xdeae
  0x00000001042ff300:   .inst 0x039e865f ; undefined
  0x00000001042ff304:   udf #1
 ;; L_ok:
  0x00000001042ff308:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042ff30c:   ldr xzr, [x1]
 ;; check_receiver {
  0x00000001042ff310:   ldr w10, [x1, #8]
  0x00000001042ff314:   eor x10, x10, #0x3ff00000000
  0x00000001042ff318:   ldr w11, [x0, #24]
  0x00000001042ff31c:   lsl x11, x11, #3
 ;; verify_klass {
  0x00000001042ff320:   cbz x11, 0x00000001042ff358
  0x00000001042ff324:   stp x8, x9, [sp, #-16]!
  0x00000001042ff328:   ldr w9, [x11, #8]
  0x00000001042ff32c:   eor x9, x9, #0x3ff00000000
  0x00000001042ff330:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ff334:   ldr x8, [x8, #1064]
  0x00000001042ff338:   cmp x9, x8
  0x00000001042ff33c:   b.eq  0x00000001042ff364  // b.none
  0x00000001042ff340:   ldr x9, [x9, #64]
  0x00000001042ff344:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ff348:   ldr x8, [x8, #1064]
  0x00000001042ff34c:   cmp x9, x8
  0x00000001042ff350:   b.eq  0x00000001042ff364  // b.none
  0x00000001042ff354:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x00000001042ff358:   dcps1 #0xdeae
  0x00000001042ff35c:   .inst 0x039e81bf ; undefined
  0x00000001042ff360:   udf #1
 ;; L_ok:
  0x00000001042ff364:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042ff368:   ldr x11, [x11, #16]
  0x00000001042ff36c:   cmp x10, x11
  0x00000001042ff370:   b.eq  0x00000001042ff3f0  // b.none
  0x00000001042ff374:   ldr w14, [x11, #24]
  0x00000001042ff378:   ldr x8, [x10, x14]
  0x00000001042ff37c:   cmp x11, x8
  0x00000001042ff380:   b.eq  0x00000001042ff3f0  // b.none
  0x00000001042ff384:   cmp x14, #0x28
  0x00000001042ff388:   b.ne  0x00000001042ff3ec  // b.any
 ;; check_klass_subtype_slow_path
  0x00000001042ff38c:   stp x0, x2, [sp, #-32]!
  0x00000001042ff390:   stp x5, xzr, [sp, #16]
  0x00000001042ff394:   mov x0, x11
 ;; 0x103C41C40
  0x00000001042ff398:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x00000001042ff39c:   movk  x9, #0x3c4, lsl #16
  0x00000001042ff3a0:   movk  x9, #0x1, lsl #32
  0x00000001042ff3a4:   ldr w8, [x9]
  0x00000001042ff3a8:   add w8, w8, #0x1
  0x00000001042ff3ac:   str w8, [x9]
  0x00000001042ff3b0:   ldr x5, [x10, #48]
  0x00000001042ff3b4:   ldr w2, [x5]
  0x00000001042ff3b8:   add x5, x5, #0x8
  0x00000001042ff3bc:   cmp sp, xzr
  0x00000001042ff3c0:   cbz x2, 0x00000001042ff3d8
  0x00000001042ff3c4:   ldr x8, [x5], #8
  0x00000001042ff3c8:   cmp x0, x8
  0x00000001042ff3cc:   b.eq  0x00000001042ff3d8  // b.none
  0x00000001042ff3d0:   sub x2, x2, #0x1
  0x00000001042ff3d4:   cbnz  x2, 0x00000001042ff3c4
  0x00000001042ff3d8:   ldp x5, xzr, [sp, #16]
  0x00000001042ff3dc:   ldp x0, x2, [sp], #32
  0x00000001042ff3e0:   b.ne  0x00000001042ff3ec  // b.any
  0x00000001042ff3e4:   str x11, [x10, #40]
  0x00000001042ff3e8:   b 0x00000001042ff3f0
  0x00000001042ff3ec:   hlt #0x0
 ;; } check_receiver
  0x00000001042ff3f0:   ldr w12, [x0, #36]
  0x00000001042ff3f4:   lsl x12, x12, #3
  0x00000001042ff3f8:   ldr x12, [x12, #16]
  0x00000001042ff3fc:   cbz x12, 0x00000001042ff408
  0x00000001042ff400:   ldr x8, [x12, #88]
  0x00000001042ff404:   br  x8
  0x00000001042ff408:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001042ff40c:   add x8, x8, #0x900
  0x00000001042ff410:   br  x8
[Stub Code]
  0x00000001042ff414:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 205    5     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLL)V (native)
 total in heap  [0x00000001042ffc08,0x00000001042ffe98] = 656
 relocation     [0x00000001042ffcf0,0x00000001042ffd28] = 56
 main code      [0x00000001042ffd40,0x00000001042ffe94] = 340
 stub code      [0x00000001042ffe94,0x00000001042ffe98] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001134ad648} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001042ffd40:   nop
 ;; verify_klass {
  0x00000001042ffd44:   cbz x4, 0x00000001042ffd7c
  0x00000001042ffd48:   stp x8, x9, [sp, #-16]!
  0x00000001042ffd4c:   ldr w9, [x4, #8]
  0x00000001042ffd50:   eor x9, x9, #0x3ff00000000
  0x00000001042ffd54:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ffd58:   ldr x8, [x8, #1528]
  0x00000001042ffd5c:   cmp x9, x8
  0x00000001042ffd60:   b.eq  0x00000001042ffd88  // b.none
  0x00000001042ffd64:   ldr x9, [x9, #64]
  0x00000001042ffd68:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ffd6c:   ldr x8, [x8, #1528]
  0x00000001042ffd70:   cmp x9, x8
  0x00000001042ffd74:   b.eq  0x00000001042ffd88  // b.none
  0x00000001042ffd78:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001042ffd7c:   dcps1 #0xdeae
  0x00000001042ffd80:   .inst 0x039e865f ; undefined
  0x00000001042ffd84:   udf #1
 ;; L_ok:
  0x00000001042ffd88:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042ffd8c:   ldr xzr, [x1]
 ;; check_receiver {
  0x00000001042ffd90:   ldr w10, [x1, #8]
  0x00000001042ffd94:   eor x10, x10, #0x3ff00000000
  0x00000001042ffd98:   ldr w11, [x4, #24]
  0x00000001042ffd9c:   lsl x11, x11, #3
 ;; verify_klass {
  0x00000001042ffda0:   cbz x11, 0x00000001042ffdd8
  0x00000001042ffda4:   stp x8, x9, [sp, #-16]!
  0x00000001042ffda8:   ldr w9, [x11, #8]
  0x00000001042ffdac:   eor x9, x9, #0x3ff00000000
  0x00000001042ffdb0:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ffdb4:   ldr x8, [x8, #1064]
  0x00000001042ffdb8:   cmp x9, x8
  0x00000001042ffdbc:   b.eq  0x00000001042ffde4  // b.none
  0x00000001042ffdc0:   ldr x9, [x9, #64]
  0x00000001042ffdc4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001042ffdc8:   ldr x8, [x8, #1064]
  0x00000001042ffdcc:   cmp x9, x8
  0x00000001042ffdd0:   b.eq  0x00000001042ffde4  // b.none
  0x00000001042ffdd4:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x00000001042ffdd8:   dcps1 #0xdeae
  0x00000001042ffddc:   .inst 0x039e81bf ; undefined
  0x00000001042ffde0:   udf #1
 ;; L_ok:
  0x00000001042ffde4:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001042ffde8:   ldr x11, [x11, #16]
  0x00000001042ffdec:   cmp x10, x11
  0x00000001042ffdf0:   b.eq  0x00000001042ffe70  // b.none
  0x00000001042ffdf4:   ldr w14, [x11, #24]
  0x00000001042ffdf8:   ldr x8, [x10, x14]
  0x00000001042ffdfc:   cmp x11, x8
  0x00000001042ffe00:   b.eq  0x00000001042ffe70  // b.none
  0x00000001042ffe04:   cmp x14, #0x28
  0x00000001042ffe08:   b.ne  0x00000001042ffe6c  // b.any
 ;; check_klass_subtype_slow_path
  0x00000001042ffe0c:   stp x0, x2, [sp, #-32]!
  0x00000001042ffe10:   stp x5, xzr, [sp, #16]
  0x00000001042ffe14:   mov x0, x11
 ;; 0x103C41C40
  0x00000001042ffe18:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x00000001042ffe1c:   movk  x9, #0x3c4, lsl #16
  0x00000001042ffe20:   movk  x9, #0x1, lsl #32
  0x00000001042ffe24:   ldr w8, [x9]
  0x00000001042ffe28:   add w8, w8, #0x1
  0x00000001042ffe2c:   str w8, [x9]
  0x00000001042ffe30:   ldr x5, [x10, #48]
  0x00000001042ffe34:   ldr w2, [x5]
  0x00000001042ffe38:   add x5, x5, #0x8
  0x00000001042ffe3c:   cmp sp, xzr
  0x00000001042ffe40:   cbz x2, 0x00000001042ffe58
  0x00000001042ffe44:   ldr x8, [x5], #8
  0x00000001042ffe48:   cmp x0, x8
  0x00000001042ffe4c:   b.eq  0x00000001042ffe58  // b.none
  0x00000001042ffe50:   sub x2, x2, #0x1
  0x00000001042ffe54:   cbnz  x2, 0x00000001042ffe44
  0x00000001042ffe58:   ldp x5, xzr, [sp, #16]
  0x00000001042ffe5c:   ldp x0, x2, [sp], #32
  0x00000001042ffe60:   b.ne  0x00000001042ffe6c  // b.any
  0x00000001042ffe64:   str x11, [x10, #40]
  0x00000001042ffe68:   b 0x00000001042ffe70
  0x00000001042ffe6c:   hlt #0x0
 ;; } check_receiver
  0x00000001042ffe70:   ldr w12, [x4, #36]
  0x00000001042ffe74:   lsl x12, x12, #3
  0x00000001042ffe78:   ldr x12, [x12, #16]
  0x00000001042ffe7c:   cbz x12, 0x00000001042ffe88
  0x00000001042ffe80:   ldr x8, [x12, #88]
  0x00000001042ffe84:   br  x8
  0x00000001042ffe88:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001042ffe8c:   add x8, x8, #0x900
  0x00000001042ffe90:   br  x8
[Stub Code]
  0x00000001042ffe94:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 208    6     n       java.lang.invoke.MethodHandle::invokeBasic(LL)L (native)
 total in heap  [0x0000000104300288,0x00000001043003b8] = 304
 relocation     [0x0000000104300370,0x0000000104300378] = 8
 main code      [0x0000000104300380,0x00000001043003b8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001134aec58} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104300380:   nop
 ;; jump_to_lambda_form {
  0x0000000104300384:   ldr w12, [x1, #20]
  0x0000000104300388:   lsl x12, x12, #3
  0x000000010430038c:   ldr w12, [x12, #40]
  0x0000000104300390:   lsl x12, x12, #3
  0x0000000104300394:   ldr w12, [x12, #36]
  0x0000000104300398:   lsl x12, x12, #3
  0x000000010430039c:   ldr x12, [x12, #16]
  0x00000001043003a0:   cbz x12, 0x00000001043003ac
  0x00000001043003a4:   ldr x8, [x12, #88]
  0x00000001043003a8:   br  x8
  0x00000001043003ac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001043003b0:   add x8, x8, #0x900
  0x00000001043003b4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 209    7     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLL)L (native)
 total in heap  [0x0000000104300588,0x0000000104300818] = 656
 relocation     [0x0000000104300670,0x00000001043006a8] = 56
 main code      [0x00000001043006c0,0x0000000104300814] = 340
 stub code      [0x0000000104300814,0x0000000104300818] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001134aed90} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043006c0:   nop
 ;; verify_klass {
  0x00000001043006c4:   cbz x4, 0x00000001043006fc
  0x00000001043006c8:   stp x8, x9, [sp, #-16]!
  0x00000001043006cc:   ldr w9, [x4, #8]
  0x00000001043006d0:   eor x9, x9, #0x3ff00000000
  0x00000001043006d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043006d8:   ldr x8, [x8, #1528]
  0x00000001043006dc:   cmp x9, x8
  0x00000001043006e0:   b.eq  0x0000000104300708  // b.none
  0x00000001043006e4:   ldr x9, [x9, #64]
  0x00000001043006e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043006ec:   ldr x8, [x8, #1528]
  0x00000001043006f0:   cmp x9, x8
  0x00000001043006f4:   b.eq  0x0000000104300708  // b.none
  0x00000001043006f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043006fc:   dcps1 #0xdeae
  0x0000000104300700:   .inst 0x039e865f ; undefined
  0x0000000104300704:   udf #1
 ;; L_ok:
  0x0000000104300708:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430070c:   ldr xzr, [x1]
 ;; check_receiver {
  0x0000000104300710:   ldr w10, [x1, #8]
  0x0000000104300714:   eor x10, x10, #0x3ff00000000
  0x0000000104300718:   ldr w11, [x4, #24]
  0x000000010430071c:   lsl x11, x11, #3
 ;; verify_klass {
  0x0000000104300720:   cbz x11, 0x0000000104300758
  0x0000000104300724:   stp x8, x9, [sp, #-16]!
  0x0000000104300728:   ldr w9, [x11, #8]
  0x000000010430072c:   eor x9, x9, #0x3ff00000000
  0x0000000104300730:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104300734:   ldr x8, [x8, #1064]
  0x0000000104300738:   cmp x9, x8
  0x000000010430073c:   b.eq  0x0000000104300764  // b.none
  0x0000000104300740:   ldr x9, [x9, #64]
  0x0000000104300744:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104300748:   ldr x8, [x8, #1064]
  0x000000010430074c:   cmp x9, x8
  0x0000000104300750:   b.eq  0x0000000104300764  // b.none
  0x0000000104300754:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x0000000104300758:   dcps1 #0xdeae
  0x000000010430075c:   .inst 0x039e81bf ; undefined
  0x0000000104300760:   udf #1
 ;; L_ok:
  0x0000000104300764:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104300768:   ldr x11, [x11, #16]
  0x000000010430076c:   cmp x10, x11
  0x0000000104300770:   b.eq  0x00000001043007f0  // b.none
  0x0000000104300774:   ldr w14, [x11, #24]
  0x0000000104300778:   ldr x8, [x10, x14]
  0x000000010430077c:   cmp x11, x8
  0x0000000104300780:   b.eq  0x00000001043007f0  // b.none
  0x0000000104300784:   cmp x14, #0x28
  0x0000000104300788:   b.ne  0x00000001043007ec  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430078c:   stp x0, x2, [sp, #-32]!
  0x0000000104300790:   stp x5, xzr, [sp, #16]
  0x0000000104300794:   mov x0, x11
 ;; 0x103C41C40
  0x0000000104300798:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430079c:   movk  x9, #0x3c4, lsl #16
  0x00000001043007a0:   movk  x9, #0x1, lsl #32
  0x00000001043007a4:   ldr w8, [x9]
  0x00000001043007a8:   add w8, w8, #0x1
  0x00000001043007ac:   str w8, [x9]
  0x00000001043007b0:   ldr x5, [x10, #48]
  0x00000001043007b4:   ldr w2, [x5]
  0x00000001043007b8:   add x5, x5, #0x8
  0x00000001043007bc:   cmp sp, xzr
  0x00000001043007c0:   cbz x2, 0x00000001043007d8
  0x00000001043007c4:   ldr x8, [x5], #8
  0x00000001043007c8:   cmp x0, x8
  0x00000001043007cc:   b.eq  0x00000001043007d8  // b.none
  0x00000001043007d0:   sub x2, x2, #0x1
  0x00000001043007d4:   cbnz  x2, 0x00000001043007c4
  0x00000001043007d8:   ldp x5, xzr, [sp, #16]
  0x00000001043007dc:   ldp x0, x2, [sp], #32
  0x00000001043007e0:   b.ne  0x00000001043007ec  // b.any
  0x00000001043007e4:   str x11, [x10, #40]
  0x00000001043007e8:   b 0x00000001043007f0
  0x00000001043007ec:   hlt #0x0
 ;; } check_receiver
  0x00000001043007f0:   ldr w12, [x4, #36]
  0x00000001043007f4:   lsl x12, x12, #3
  0x00000001043007f8:   ldr x12, [x12, #16]
  0x00000001043007fc:   cbz x12, 0x0000000104300808
  0x0000000104300800:   ldr x8, [x12, #88]
  0x0000000104300804:   br  x8
  0x0000000104300808:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430080c:   add x8, x8, #0x900
  0x0000000104300810:   br  x8
[Stub Code]
  0x0000000104300814:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 224    8     n       java.lang.invoke.MethodHandle::linkToSpecial(LLL)L (native)
 total in heap  [0x0000000104303608,0x0000000104303898] = 656
 relocation     [0x00000001043036f0,0x0000000104303728] = 56
 main code      [0x0000000104303740,0x0000000104303894] = 340
 stub code      [0x0000000104303894,0x0000000104303898] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001134f4390} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104303740:   nop
 ;; verify_klass {
  0x0000000104303744:   cbz x3, 0x000000010430377c
  0x0000000104303748:   stp x8, x9, [sp, #-16]!
  0x000000010430374c:   ldr w9, [x3, #8]
  0x0000000104303750:   eor x9, x9, #0x3ff00000000
  0x0000000104303754:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104303758:   ldr x8, [x8, #1528]
  0x000000010430375c:   cmp x9, x8
  0x0000000104303760:   b.eq  0x0000000104303788  // b.none
  0x0000000104303764:   ldr x9, [x9, #64]
  0x0000000104303768:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430376c:   ldr x8, [x8, #1528]
  0x0000000104303770:   cmp x9, x8
  0x0000000104303774:   b.eq  0x0000000104303788  // b.none
  0x0000000104303778:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430377c:   dcps1 #0xdeae
  0x0000000104303780:   .inst 0x039e865f ; undefined
  0x0000000104303784:   udf #1
 ;; L_ok:
  0x0000000104303788:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430378c:   ldr xzr, [x1]
 ;; check_receiver {
  0x0000000104303790:   ldr w10, [x1, #8]
  0x0000000104303794:   eor x10, x10, #0x3ff00000000
  0x0000000104303798:   ldr w11, [x3, #24]
  0x000000010430379c:   lsl x11, x11, #3
 ;; verify_klass {
  0x00000001043037a0:   cbz x11, 0x00000001043037d8
  0x00000001043037a4:   stp x8, x9, [sp, #-16]!
  0x00000001043037a8:   ldr w9, [x11, #8]
  0x00000001043037ac:   eor x9, x9, #0x3ff00000000
  0x00000001043037b0:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043037b4:   ldr x8, [x8, #1064]
  0x00000001043037b8:   cmp x9, x8
  0x00000001043037bc:   b.eq  0x00000001043037e4  // b.none
  0x00000001043037c0:   ldr x9, [x9, #64]
  0x00000001043037c4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043037c8:   ldr x8, [x8, #1064]
  0x00000001043037cc:   cmp x9, x8
  0x00000001043037d0:   b.eq  0x00000001043037e4  // b.none
  0x00000001043037d4:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x00000001043037d8:   dcps1 #0xdeae
  0x00000001043037dc:   .inst 0x039e81bf ; undefined
  0x00000001043037e0:   udf #1
 ;; L_ok:
  0x00000001043037e4:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x00000001043037e8:   ldr x11, [x11, #16]
  0x00000001043037ec:   cmp x10, x11
  0x00000001043037f0:   b.eq  0x0000000104303870  // b.none
  0x00000001043037f4:   ldr w14, [x11, #24]
  0x00000001043037f8:   ldr x8, [x10, x14]
  0x00000001043037fc:   cmp x11, x8
  0x0000000104303800:   b.eq  0x0000000104303870  // b.none
  0x0000000104303804:   cmp x14, #0x28
  0x0000000104303808:   b.ne  0x000000010430386c  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430380c:   stp x0, x2, [sp, #-32]!
  0x0000000104303810:   stp x5, xzr, [sp, #16]
  0x0000000104303814:   mov x0, x11
 ;; 0x103C41C40
  0x0000000104303818:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430381c:   movk  x9, #0x3c4, lsl #16
  0x0000000104303820:   movk  x9, #0x1, lsl #32
  0x0000000104303824:   ldr w8, [x9]
  0x0000000104303828:   add w8, w8, #0x1
  0x000000010430382c:   str w8, [x9]
  0x0000000104303830:   ldr x5, [x10, #48]
  0x0000000104303834:   ldr w2, [x5]
  0x0000000104303838:   add x5, x5, #0x8
  0x000000010430383c:   cmp sp, xzr
  0x0000000104303840:   cbz x2, 0x0000000104303858
  0x0000000104303844:   ldr x8, [x5], #8
  0x0000000104303848:   cmp x0, x8
  0x000000010430384c:   b.eq  0x0000000104303858  // b.none
  0x0000000104303850:   sub x2, x2, #0x1
  0x0000000104303854:   cbnz  x2, 0x0000000104303844
  0x0000000104303858:   ldp x5, xzr, [sp, #16]
  0x000000010430385c:   ldp x0, x2, [sp], #32
  0x0000000104303860:   b.ne  0x000000010430386c  // b.any
  0x0000000104303864:   str x11, [x10, #40]
  0x0000000104303868:   b 0x0000000104303870
  0x000000010430386c:   hlt #0x0
 ;; } check_receiver
  0x0000000104303870:   ldr w12, [x3, #36]
  0x0000000104303874:   lsl x12, x12, #3
  0x0000000104303878:   ldr x12, [x12, #16]
  0x000000010430387c:   cbz x12, 0x0000000104303888
  0x0000000104303880:   ldr x8, [x12, #88]
  0x0000000104303884:   br  x8
  0x0000000104303888:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430388c:   add x8, x8, #0x900
  0x0000000104303890:   br  x8
[Stub Code]
  0x0000000104303894:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 236    9     n       java.lang.invoke.MethodHandle::linkToStatic(LLIL)I (native)
 total in heap  [0x0000000104307208,0x00000001043073b0] = 424
 relocation     [0x00000001043072f0,0x0000000104307308] = 24
 main code      [0x0000000104307340,0x00000001043073b0] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001135aa408} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;ILjava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3   = int
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104307340:   nop
 ;; verify_klass {
  0x0000000104307344:   cbz x4, 0x000000010430737c
  0x0000000104307348:   stp x8, x9, [sp, #-16]!
  0x000000010430734c:   ldr w9, [x4, #8]
  0x0000000104307350:   eor x9, x9, #0x3ff00000000
  0x0000000104307354:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104307358:   ldr x8, [x8, #1528]
  0x000000010430735c:   cmp x9, x8
  0x0000000104307360:   b.eq  0x0000000104307388  // b.none
  0x0000000104307364:   ldr x9, [x9, #64]
  0x0000000104307368:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430736c:   ldr x8, [x8, #1528]
  0x0000000104307370:   cmp x9, x8
  0x0000000104307374:   b.eq  0x0000000104307388  // b.none
  0x0000000104307378:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430737c:   dcps1 #0xdeae
  0x0000000104307380:   .inst 0x039e865f ; undefined
  0x0000000104307384:   udf #1
 ;; L_ok:
  0x0000000104307388:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430738c:   ldr w12, [x4, #36]
  0x0000000104307390:   lsl x12, x12, #3
  0x0000000104307394:   ldr x12, [x12, #16]
  0x0000000104307398:   cbz x12, 0x00000001043073a4
  0x000000010430739c:   ldr x8, [x12, #88]
  0x00000001043073a0:   br  x8
  0x00000001043073a4:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001043073a8:   add x8, x8, #0x900
  0x00000001043073ac:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 245   10     n       java.lang.invoke.MethodHandle::linkToSpecial(LLL)V (native)
 total in heap  [0x0000000104307888,0x0000000104307b18] = 656
 relocation     [0x0000000104307970,0x00000001043079a8] = 56
 main code      [0x00000001043079c0,0x0000000104307b14] = 340
 stub code      [0x0000000104307b14,0x0000000104307b18] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001135c4ed0} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043079c0:   nop
 ;; verify_klass {
  0x00000001043079c4:   cbz x3, 0x00000001043079fc
  0x00000001043079c8:   stp x8, x9, [sp, #-16]!
  0x00000001043079cc:   ldr w9, [x3, #8]
  0x00000001043079d0:   eor x9, x9, #0x3ff00000000
  0x00000001043079d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043079d8:   ldr x8, [x8, #1528]
  0x00000001043079dc:   cmp x9, x8
  0x00000001043079e0:   b.eq  0x0000000104307a08  // b.none
  0x00000001043079e4:   ldr x9, [x9, #64]
  0x00000001043079e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043079ec:   ldr x8, [x8, #1528]
  0x00000001043079f0:   cmp x9, x8
  0x00000001043079f4:   b.eq  0x0000000104307a08  // b.none
  0x00000001043079f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043079fc:   dcps1 #0xdeae
  0x0000000104307a00:   .inst 0x039e865f ; undefined
  0x0000000104307a04:   udf #1
 ;; L_ok:
  0x0000000104307a08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104307a0c:   ldr xzr, [x1]
 ;; check_receiver {
  0x0000000104307a10:   ldr w10, [x1, #8]
  0x0000000104307a14:   eor x10, x10, #0x3ff00000000
  0x0000000104307a18:   ldr w11, [x3, #24]
  0x0000000104307a1c:   lsl x11, x11, #3
 ;; verify_klass {
  0x0000000104307a20:   cbz x11, 0x0000000104307a58
  0x0000000104307a24:   stp x8, x9, [sp, #-16]!
  0x0000000104307a28:   ldr w9, [x11, #8]
  0x0000000104307a2c:   eor x9, x9, #0x3ff00000000
  0x0000000104307a30:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104307a34:   ldr x8, [x8, #1064]
  0x0000000104307a38:   cmp x9, x8
  0x0000000104307a3c:   b.eq  0x0000000104307a64  // b.none
  0x0000000104307a40:   ldr x9, [x9, #64]
  0x0000000104307a44:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104307a48:   ldr x8, [x8, #1064]
  0x0000000104307a4c:   cmp x9, x8
  0x0000000104307a50:   b.eq  0x0000000104307a64  // b.none
  0x0000000104307a54:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x0000000104307a58:   dcps1 #0xdeae
  0x0000000104307a5c:   .inst 0x039e81bf ; undefined
  0x0000000104307a60:   udf #1
 ;; L_ok:
  0x0000000104307a64:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104307a68:   ldr x11, [x11, #16]
  0x0000000104307a6c:   cmp x10, x11
  0x0000000104307a70:   b.eq  0x0000000104307af0  // b.none
  0x0000000104307a74:   ldr w14, [x11, #24]
  0x0000000104307a78:   ldr x8, [x10, x14]
  0x0000000104307a7c:   cmp x11, x8
  0x0000000104307a80:   b.eq  0x0000000104307af0  // b.none
  0x0000000104307a84:   cmp x14, #0x28
  0x0000000104307a88:   b.ne  0x0000000104307aec  // b.any
 ;; check_klass_subtype_slow_path
  0x0000000104307a8c:   stp x0, x2, [sp, #-32]!
  0x0000000104307a90:   stp x5, xzr, [sp, #16]
  0x0000000104307a94:   mov x0, x11
 ;; 0x103C41C40
  0x0000000104307a98:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x0000000104307a9c:   movk  x9, #0x3c4, lsl #16
  0x0000000104307aa0:   movk  x9, #0x1, lsl #32
  0x0000000104307aa4:   ldr w8, [x9]
  0x0000000104307aa8:   add w8, w8, #0x1
  0x0000000104307aac:   str w8, [x9]
  0x0000000104307ab0:   ldr x5, [x10, #48]
  0x0000000104307ab4:   ldr w2, [x5]
  0x0000000104307ab8:   add x5, x5, #0x8
  0x0000000104307abc:   cmp sp, xzr
  0x0000000104307ac0:   cbz x2, 0x0000000104307ad8
  0x0000000104307ac4:   ldr x8, [x5], #8
  0x0000000104307ac8:   cmp x0, x8
  0x0000000104307acc:   b.eq  0x0000000104307ad8  // b.none
  0x0000000104307ad0:   sub x2, x2, #0x1
  0x0000000104307ad4:   cbnz  x2, 0x0000000104307ac4
  0x0000000104307ad8:   ldp x5, xzr, [sp, #16]
  0x0000000104307adc:   ldp x0, x2, [sp], #32
  0x0000000104307ae0:   b.ne  0x0000000104307aec  // b.any
  0x0000000104307ae4:   str x11, [x10, #40]
  0x0000000104307ae8:   b 0x0000000104307af0
  0x0000000104307aec:   hlt #0x0
 ;; } check_receiver
  0x0000000104307af0:   ldr w12, [x3, #36]
  0x0000000104307af4:   lsl x12, x12, #3
  0x0000000104307af8:   ldr x12, [x12, #16]
  0x0000000104307afc:   cbz x12, 0x0000000104307b08
  0x0000000104307b00:   ldr x8, [x12, #88]
  0x0000000104307b04:   br  x8
  0x0000000104307b08:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104307b0c:   add x8, x8, #0x900
  0x0000000104307b10:   br  x8
[Stub Code]
  0x0000000104307b14:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 248   11     n       java.lang.invoke.MethodHandle::invokeBasic(L)L (native)
 total in heap  [0x0000000104307b88,0x0000000104307cb8] = 304
 relocation     [0x0000000104307c70,0x0000000104307c78] = 8
 main code      [0x0000000104307c80,0x0000000104307cb8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001135c56b0} 'invokeBasic' '(Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104307c80:   nop
 ;; jump_to_lambda_form {
  0x0000000104307c84:   ldr w12, [x1, #20]
  0x0000000104307c88:   lsl x12, x12, #3
  0x0000000104307c8c:   ldr w12, [x12, #40]
  0x0000000104307c90:   lsl x12, x12, #3
  0x0000000104307c94:   ldr w12, [x12, #36]
  0x0000000104307c98:   lsl x12, x12, #3
  0x0000000104307c9c:   ldr x12, [x12, #16]
  0x0000000104307ca0:   cbz x12, 0x0000000104307cac
  0x0000000104307ca4:   ldr x8, [x12, #88]
  0x0000000104307ca8:   br  x8
  0x0000000104307cac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104307cb0:   add x8, x8, #0x900
  0x0000000104307cb4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 253   12     n       java.lang.invoke.MethodHandle::linkToStatic(LL)L (native)
 total in heap  [0x0000000104307e88,0x0000000104308030] = 424
 relocation     [0x0000000104307f70,0x0000000104307f88] = 24
 main code      [0x0000000104307fc0,0x0000000104308030] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001135ce270} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104307fc0:   nop
 ;; verify_klass {
  0x0000000104307fc4:   cbz x2, 0x0000000104307ffc
  0x0000000104307fc8:   stp x8, x9, [sp, #-16]!
  0x0000000104307fcc:   ldr w9, [x2, #8]
  0x0000000104307fd0:   eor x9, x9, #0x3ff00000000
  0x0000000104307fd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104307fd8:   ldr x8, [x8, #1528]
  0x0000000104307fdc:   cmp x9, x8
  0x0000000104307fe0:   b.eq  0x0000000104308008  // b.none
  0x0000000104307fe4:   ldr x9, [x9, #64]
  0x0000000104307fe8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104307fec:   ldr x8, [x8, #1528]
  0x0000000104307ff0:   cmp x9, x8
  0x0000000104307ff4:   b.eq  0x0000000104308008  // b.none
  0x0000000104307ff8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x0000000104307ffc:   dcps1 #0xdeae
  0x0000000104308000:   .inst 0x039e865f ; undefined
  0x0000000104308004:   udf #1
 ;; L_ok:
  0x0000000104308008:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430800c:   ldr w12, [x2, #36]
  0x0000000104308010:   lsl x12, x12, #3
  0x0000000104308014:   ldr x12, [x12, #16]
  0x0000000104308018:   cbz x12, 0x0000000104308024
  0x000000010430801c:   ldr x8, [x12, #88]
  0x0000000104308020:   br  x8
  0x0000000104308024:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104308028:   add x8, x8, #0x900
  0x000000010430802c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 360   13     n       java.lang.invoke.MethodHandle::linkToInterface(LL)L (native)
 total in heap  [0x000000010430a188,0x000000010430a3d0] = 584
 relocation     [0x000000010430a270,0x000000010430a2a0] = 48
 main code      [0x000000010430a2c0,0x000000010430a3d0] = 272

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113550e08} 'linkToInterface' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430a2c0:   nop
 ;; verify_klass {
  0x000000010430a2c4:   cbz x2, 0x000000010430a2fc
  0x000000010430a2c8:   stp x8, x9, [sp, #-16]!
  0x000000010430a2cc:   ldr w9, [x2, #8]
  0x000000010430a2d0:   eor x9, x9, #0x3ff00000000
  0x000000010430a2d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a2d8:   ldr x8, [x8, #1528]
  0x000000010430a2dc:   cmp x9, x8
  0x000000010430a2e0:   b.eq  0x000000010430a308  // b.none
  0x000000010430a2e4:   ldr x9, [x9, #64]
  0x000000010430a2e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a2ec:   ldr x8, [x8, #1528]
  0x000000010430a2f0:   cmp x9, x8
  0x000000010430a2f4:   b.eq  0x000000010430a308  // b.none
  0x000000010430a2f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430a2fc:   dcps1 #0xdeae
  0x000000010430a300:   .inst 0x039e865f ; undefined
  0x000000010430a304:   udf #1
 ;; L_ok:
  0x000000010430a308:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430a30c:   ldr w10, [x1, #8]
  0x000000010430a310:   eor x10, x10, #0x3ff00000000
 ;; check_receiver {
 ;; } check_receiver
  0x000000010430a314:   ldr w14, [x2, #24]
  0x000000010430a318:   lsl x14, x14, #3
 ;; verify_klass {
  0x000000010430a31c:   cbz x14, 0x000000010430a354
  0x000000010430a320:   stp x8, x9, [sp, #-16]!
  0x000000010430a324:   ldr w9, [x14, #8]
  0x000000010430a328:   eor x9, x9, #0x3ff00000000
  0x000000010430a32c:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a330:   ldr x8, [x8, #1064]
  0x000000010430a334:   cmp x9, x8
  0x000000010430a338:   b.eq  0x000000010430a360  // b.none
  0x000000010430a33c:   ldr x9, [x9, #64]
  0x000000010430a340:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a344:   ldr x8, [x8, #1064]
  0x000000010430a348:   cmp x9, x8
  0x000000010430a34c:   b.eq  0x000000010430a360  // b.none
  0x000000010430a350:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430a354:   dcps1 #0xdeae
  0x000000010430a358:   .inst 0x039e81bf ; undefined
  0x000000010430a35c:   udf #1
 ;; L_ok:
  0x000000010430a360:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430a364:   ldr x14, [x14, #16]
  0x000000010430a368:   ldr x12, [x2, #16]
  0x000000010430a36c:   cmp w12, #0x0
  0x000000010430a370:   b.ge  0x000000010430a378  // b.tcont
  0x000000010430a374:   hlt #0x0
  0x000000010430a378:   ldr w11, [x10, #180]
  0x000000010430a37c:   add x11, x10, x11, uxtx #3
  0x000000010430a380:   add x11, x11, #0x1e8
  0x000000010430a384:   add x10, x10, x12, uxtx #3
  0x000000010430a388:   ldr x12, [x11]
  0x000000010430a38c:   cmp x14, x12
  0x000000010430a390:   b.eq  0x000000010430a3a4  // b.none
  0x000000010430a394:   cbz x12, 0x000000010430a3c4
  0x000000010430a398:   ldr x12, [x11, #16]!
  0x000000010430a39c:   cmp x14, x12
  0x000000010430a3a0:   b.ne  0x000000010430a394  // b.any
  0x000000010430a3a4:   ldr w11, [x11, #8]
  0x000000010430a3a8:   ldr x12, [x10, w11, uxtw]
  0x000000010430a3ac:   cbz x12, 0x000000010430a3b8
  0x000000010430a3b0:   ldr x8, [x12, #88]
  0x000000010430a3b4:   br  x8
  0x000000010430a3b8:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430a3bc:   add x8, x8, #0x900
  0x000000010430a3c0:   br  x8
  0x000000010430a3c4:   adrp  x8, 0x0000000104255000      ;   {runtime_call IncompatibleClassChangeError throw_exception}
  0x000000010430a3c8:   add x8, x8, #0x880
  0x000000010430a3cc:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 367   14     n       java.lang.invoke.MethodHandle::linkToStatic(L)L (native)
 total in heap  [0x000000010430a808,0x000000010430a9b0] = 424
 relocation     [0x000000010430a8f0,0x000000010430a908] = 24
 main code      [0x000000010430a940,0x000000010430a9b0] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000011357caf0} 'linkToStatic' '(Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430a940:   nop
 ;; verify_klass {
  0x000000010430a944:   cbz x1, 0x000000010430a97c
  0x000000010430a948:   stp x8, x9, [sp, #-16]!
  0x000000010430a94c:   ldr w9, [x1, #8]
  0x000000010430a950:   eor x9, x9, #0x3ff00000000
  0x000000010430a954:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a958:   ldr x8, [x8, #1528]
  0x000000010430a95c:   cmp x9, x8
  0x000000010430a960:   b.eq  0x000000010430a988  // b.none
  0x000000010430a964:   ldr x9, [x9, #64]
  0x000000010430a968:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430a96c:   ldr x8, [x8, #1528]
  0x000000010430a970:   cmp x9, x8
  0x000000010430a974:   b.eq  0x000000010430a988  // b.none
  0x000000010430a978:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430a97c:   dcps1 #0xdeae
  0x000000010430a980:   .inst 0x039e865f ; undefined
  0x000000010430a984:   udf #1
 ;; L_ok:
  0x000000010430a988:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430a98c:   ldr w12, [x1, #36]
  0x000000010430a990:   lsl x12, x12, #3
  0x000000010430a994:   ldr x12, [x12, #16]
  0x000000010430a998:   cbz x12, 0x000000010430a9a4
  0x000000010430a99c:   ldr x8, [x12, #88]
  0x000000010430a9a0:   br  x8
  0x000000010430a9a4:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430a9a8:   add x8, x8, #0x900
  0x000000010430a9ac:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 372   15     n       java.lang.invoke.MethodHandle::linkToStatic(LLLL)L (native)
 total in heap  [0x000000010430b208,0x000000010430b3b0] = 424
 relocation     [0x000000010430b2f0,0x000000010430b308] = 24
 main code      [0x000000010430b340,0x000000010430b3b0] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113532138} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430b340:   nop
 ;; verify_klass {
  0x000000010430b344:   cbz x4, 0x000000010430b37c
  0x000000010430b348:   stp x8, x9, [sp, #-16]!
  0x000000010430b34c:   ldr w9, [x4, #8]
  0x000000010430b350:   eor x9, x9, #0x3ff00000000
  0x000000010430b354:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430b358:   ldr x8, [x8, #1528]
  0x000000010430b35c:   cmp x9, x8
  0x000000010430b360:   b.eq  0x000000010430b388  // b.none
  0x000000010430b364:   ldr x9, [x9, #64]
  0x000000010430b368:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430b36c:   ldr x8, [x8, #1528]
  0x000000010430b370:   cmp x9, x8
  0x000000010430b374:   b.eq  0x000000010430b388  // b.none
  0x000000010430b378:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430b37c:   dcps1 #0xdeae
  0x000000010430b380:   .inst 0x039e865f ; undefined
  0x000000010430b384:   udf #1
 ;; L_ok:
  0x000000010430b388:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430b38c:   ldr w12, [x4, #36]
  0x000000010430b390:   lsl x12, x12, #3
  0x000000010430b394:   ldr x12, [x12, #16]
  0x000000010430b398:   cbz x12, 0x000000010430b3a4
  0x000000010430b39c:   ldr x8, [x12, #88]
  0x000000010430b3a0:   br  x8
  0x000000010430b3a4:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430b3a8:   add x8, x8, #0x900
  0x000000010430b3ac:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 376   16     n       java.lang.invoke.MethodHandle::invokeBasic()L (native)
 total in heap  [0x000000010430bc08,0x000000010430bd38] = 304
 relocation     [0x000000010430bcf0,0x000000010430bcf8] = 8
 main code      [0x000000010430bd00,0x000000010430bd38] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113536730} 'invokeBasic' '()Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  #           [sp+0x0]  (sp of caller)
  0x000000010430bd00:   nop
 ;; jump_to_lambda_form {
  0x000000010430bd04:   ldr w12, [x1, #20]
  0x000000010430bd08:   lsl x12, x12, #3
  0x000000010430bd0c:   ldr w12, [x12, #40]
  0x000000010430bd10:   lsl x12, x12, #3
  0x000000010430bd14:   ldr w12, [x12, #36]
  0x000000010430bd18:   lsl x12, x12, #3
  0x000000010430bd1c:   ldr x12, [x12, #16]
  0x000000010430bd20:   cbz x12, 0x000000010430bd2c
  0x000000010430bd24:   ldr x8, [x12, #88]
  0x000000010430bd28:   br  x8
  0x000000010430bd2c:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430bd30:   add x8, x8, #0x900
  0x000000010430bd34:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 377   17     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)L (native)
 total in heap  [0x000000010430bf08,0x000000010430c198] = 656
 relocation     [0x000000010430bff0,0x000000010430c028] = 56
 main code      [0x000000010430c040,0x000000010430c194] = 340
 stub code      [0x000000010430c194,0x000000010430c198] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113536868} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430c040:   nop
 ;; verify_klass {
  0x000000010430c044:   cbz x2, 0x000000010430c07c
  0x000000010430c048:   stp x8, x9, [sp, #-16]!
  0x000000010430c04c:   ldr w9, [x2, #8]
  0x000000010430c050:   eor x9, x9, #0x3ff00000000
  0x000000010430c054:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c058:   ldr x8, [x8, #1528]
  0x000000010430c05c:   cmp x9, x8
  0x000000010430c060:   b.eq  0x000000010430c088  // b.none
  0x000000010430c064:   ldr x9, [x9, #64]
  0x000000010430c068:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c06c:   ldr x8, [x8, #1528]
  0x000000010430c070:   cmp x9, x8
  0x000000010430c074:   b.eq  0x000000010430c088  // b.none
  0x000000010430c078:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430c07c:   dcps1 #0xdeae
  0x000000010430c080:   .inst 0x039e865f ; undefined
  0x000000010430c084:   udf #1
 ;; L_ok:
  0x000000010430c088:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c08c:   ldr xzr, [x1]
 ;; check_receiver {
  0x000000010430c090:   ldr w10, [x1, #8]
  0x000000010430c094:   eor x10, x10, #0x3ff00000000
  0x000000010430c098:   ldr w11, [x2, #24]
  0x000000010430c09c:   lsl x11, x11, #3
 ;; verify_klass {
  0x000000010430c0a0:   cbz x11, 0x000000010430c0d8
  0x000000010430c0a4:   stp x8, x9, [sp, #-16]!
  0x000000010430c0a8:   ldr w9, [x11, #8]
  0x000000010430c0ac:   eor x9, x9, #0x3ff00000000
  0x000000010430c0b0:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c0b4:   ldr x8, [x8, #1064]
  0x000000010430c0b8:   cmp x9, x8
  0x000000010430c0bc:   b.eq  0x000000010430c0e4  // b.none
  0x000000010430c0c0:   ldr x9, [x9, #64]
  0x000000010430c0c4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c0c8:   ldr x8, [x8, #1064]
  0x000000010430c0cc:   cmp x9, x8
  0x000000010430c0d0:   b.eq  0x000000010430c0e4  // b.none
  0x000000010430c0d4:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430c0d8:   dcps1 #0xdeae
  0x000000010430c0dc:   .inst 0x039e81bf ; undefined
  0x000000010430c0e0:   udf #1
 ;; L_ok:
  0x000000010430c0e4:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c0e8:   ldr x11, [x11, #16]
  0x000000010430c0ec:   cmp x10, x11
  0x000000010430c0f0:   b.eq  0x000000010430c170  // b.none
  0x000000010430c0f4:   ldr w14, [x11, #24]
  0x000000010430c0f8:   ldr x8, [x10, x14]
  0x000000010430c0fc:   cmp x11, x8
  0x000000010430c100:   b.eq  0x000000010430c170  // b.none
  0x000000010430c104:   cmp x14, #0x28
  0x000000010430c108:   b.ne  0x000000010430c16c  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430c10c:   stp x0, x2, [sp, #-32]!
  0x000000010430c110:   stp x5, xzr, [sp, #16]
  0x000000010430c114:   mov x0, x11
 ;; 0x103C41C40
  0x000000010430c118:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430c11c:   movk  x9, #0x3c4, lsl #16
  0x000000010430c120:   movk  x9, #0x1, lsl #32
  0x000000010430c124:   ldr w8, [x9]
  0x000000010430c128:   add w8, w8, #0x1
  0x000000010430c12c:   str w8, [x9]
  0x000000010430c130:   ldr x5, [x10, #48]
  0x000000010430c134:   ldr w2, [x5]
  0x000000010430c138:   add x5, x5, #0x8
  0x000000010430c13c:   cmp sp, xzr
  0x000000010430c140:   cbz x2, 0x000000010430c158
  0x000000010430c144:   ldr x8, [x5], #8
  0x000000010430c148:   cmp x0, x8
  0x000000010430c14c:   b.eq  0x000000010430c158  // b.none
  0x000000010430c150:   sub x2, x2, #0x1
  0x000000010430c154:   cbnz  x2, 0x000000010430c144
  0x000000010430c158:   ldp x5, xzr, [sp, #16]
  0x000000010430c15c:   ldp x0, x2, [sp], #32
  0x000000010430c160:   b.ne  0x000000010430c16c  // b.any
  0x000000010430c164:   str x11, [x10, #40]
  0x000000010430c168:   b 0x000000010430c170
  0x000000010430c16c:   hlt #0x0
 ;; } check_receiver
  0x000000010430c170:   ldr w12, [x2, #36]
  0x000000010430c174:   lsl x12, x12, #3
  0x000000010430c178:   ldr x12, [x12, #16]
  0x000000010430c17c:   cbz x12, 0x000000010430c188
  0x000000010430c180:   ldr x8, [x12, #88]
  0x000000010430c184:   br  x8
  0x000000010430c188:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430c18c:   add x8, x8, #0x900
  0x000000010430c190:   br  x8
[Stub Code]
  0x000000010430c194:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 383   18     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)V (native)
 total in heap  [0x000000010430c208,0x000000010430c498] = 656
 relocation     [0x000000010430c2f0,0x000000010430c328] = 56
 main code      [0x000000010430c340,0x000000010430c494] = 340
 stub code      [0x000000010430c494,0x000000010430c498] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001136085a0} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430c340:   nop
 ;; verify_klass {
  0x000000010430c344:   cbz x2, 0x000000010430c37c
  0x000000010430c348:   stp x8, x9, [sp, #-16]!
  0x000000010430c34c:   ldr w9, [x2, #8]
  0x000000010430c350:   eor x9, x9, #0x3ff00000000
  0x000000010430c354:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c358:   ldr x8, [x8, #1528]
  0x000000010430c35c:   cmp x9, x8
  0x000000010430c360:   b.eq  0x000000010430c388  // b.none
  0x000000010430c364:   ldr x9, [x9, #64]
  0x000000010430c368:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c36c:   ldr x8, [x8, #1528]
  0x000000010430c370:   cmp x9, x8
  0x000000010430c374:   b.eq  0x000000010430c388  // b.none
  0x000000010430c378:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430c37c:   dcps1 #0xdeae
  0x000000010430c380:   .inst 0x039e865f ; undefined
  0x000000010430c384:   udf #1
 ;; L_ok:
  0x000000010430c388:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c38c:   ldr xzr, [x1]
 ;; check_receiver {
  0x000000010430c390:   ldr w10, [x1, #8]
  0x000000010430c394:   eor x10, x10, #0x3ff00000000
  0x000000010430c398:   ldr w11, [x2, #24]
  0x000000010430c39c:   lsl x11, x11, #3
 ;; verify_klass {
  0x000000010430c3a0:   cbz x11, 0x000000010430c3d8
  0x000000010430c3a4:   stp x8, x9, [sp, #-16]!
  0x000000010430c3a8:   ldr w9, [x11, #8]
  0x000000010430c3ac:   eor x9, x9, #0x3ff00000000
  0x000000010430c3b0:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c3b4:   ldr x8, [x8, #1064]
  0x000000010430c3b8:   cmp x9, x8
  0x000000010430c3bc:   b.eq  0x000000010430c3e4  // b.none
  0x000000010430c3c0:   ldr x9, [x9, #64]
  0x000000010430c3c4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c3c8:   ldr x8, [x8, #1064]
  0x000000010430c3cc:   cmp x9, x8
  0x000000010430c3d0:   b.eq  0x000000010430c3e4  // b.none
  0x000000010430c3d4:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430c3d8:   dcps1 #0xdeae
  0x000000010430c3dc:   .inst 0x039e81bf ; undefined
  0x000000010430c3e0:   udf #1
 ;; L_ok:
  0x000000010430c3e4:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c3e8:   ldr x11, [x11, #16]
  0x000000010430c3ec:   cmp x10, x11
  0x000000010430c3f0:   b.eq  0x000000010430c470  // b.none
  0x000000010430c3f4:   ldr w14, [x11, #24]
  0x000000010430c3f8:   ldr x8, [x10, x14]
  0x000000010430c3fc:   cmp x11, x8
  0x000000010430c400:   b.eq  0x000000010430c470  // b.none
  0x000000010430c404:   cmp x14, #0x28
  0x000000010430c408:   b.ne  0x000000010430c46c  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430c40c:   stp x0, x2, [sp, #-32]!
  0x000000010430c410:   stp x5, xzr, [sp, #16]
  0x000000010430c414:   mov x0, x11
 ;; 0x103C41C40
  0x000000010430c418:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430c41c:   movk  x9, #0x3c4, lsl #16
  0x000000010430c420:   movk  x9, #0x1, lsl #32
  0x000000010430c424:   ldr w8, [x9]
  0x000000010430c428:   add w8, w8, #0x1
  0x000000010430c42c:   str w8, [x9]
  0x000000010430c430:   ldr x5, [x10, #48]
  0x000000010430c434:   ldr w2, [x5]
  0x000000010430c438:   add x5, x5, #0x8
  0x000000010430c43c:   cmp sp, xzr
  0x000000010430c440:   cbz x2, 0x000000010430c458
  0x000000010430c444:   ldr x8, [x5], #8
  0x000000010430c448:   cmp x0, x8
  0x000000010430c44c:   b.eq  0x000000010430c458  // b.none
  0x000000010430c450:   sub x2, x2, #0x1
  0x000000010430c454:   cbnz  x2, 0x000000010430c444
  0x000000010430c458:   ldp x5, xzr, [sp, #16]
  0x000000010430c45c:   ldp x0, x2, [sp], #32
  0x000000010430c460:   b.ne  0x000000010430c46c  // b.any
  0x000000010430c464:   str x11, [x10, #40]
  0x000000010430c468:   b 0x000000010430c470
  0x000000010430c46c:   hlt #0x0
 ;; } check_receiver
  0x000000010430c470:   ldr w12, [x2, #36]
  0x000000010430c474:   lsl x12, x12, #3
  0x000000010430c478:   ldr x12, [x12, #16]
  0x000000010430c47c:   cbz x12, 0x000000010430c488
  0x000000010430c480:   ldr x8, [x12, #88]
  0x000000010430c484:   br  x8
  0x000000010430c488:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430c48c:   add x8, x8, #0x900
  0x000000010430c490:   br  x8
[Stub Code]
  0x000000010430c494:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 391   19     n       java.lang.invoke.MethodHandle::linkToInterface(LLL)I (native)
 total in heap  [0x000000010430c508,0x000000010430c750] = 584
 relocation     [0x000000010430c5f0,0x000000010430c620] = 48
 main code      [0x000000010430c640,0x000000010430c750] = 272

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000011360af58} 'linkToInterface' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430c640:   nop
 ;; verify_klass {
  0x000000010430c644:   cbz x3, 0x000000010430c67c
  0x000000010430c648:   stp x8, x9, [sp, #-16]!
  0x000000010430c64c:   ldr w9, [x3, #8]
  0x000000010430c650:   eor x9, x9, #0x3ff00000000
  0x000000010430c654:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c658:   ldr x8, [x8, #1528]
  0x000000010430c65c:   cmp x9, x8
  0x000000010430c660:   b.eq  0x000000010430c688  // b.none
  0x000000010430c664:   ldr x9, [x9, #64]
  0x000000010430c668:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c66c:   ldr x8, [x8, #1528]
  0x000000010430c670:   cmp x9, x8
  0x000000010430c674:   b.eq  0x000000010430c688  // b.none
  0x000000010430c678:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430c67c:   dcps1 #0xdeae
  0x000000010430c680:   .inst 0x039e865f ; undefined
  0x000000010430c684:   udf #1
 ;; L_ok:
  0x000000010430c688:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c68c:   ldr w10, [x1, #8]
  0x000000010430c690:   eor x10, x10, #0x3ff00000000
 ;; check_receiver {
 ;; } check_receiver
  0x000000010430c694:   ldr w14, [x3, #24]
  0x000000010430c698:   lsl x14, x14, #3
 ;; verify_klass {
  0x000000010430c69c:   cbz x14, 0x000000010430c6d4
  0x000000010430c6a0:   stp x8, x9, [sp, #-16]!
  0x000000010430c6a4:   ldr w9, [x14, #8]
  0x000000010430c6a8:   eor x9, x9, #0x3ff00000000
  0x000000010430c6ac:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c6b0:   ldr x8, [x8, #1064]
  0x000000010430c6b4:   cmp x9, x8
  0x000000010430c6b8:   b.eq  0x000000010430c6e0  // b.none
  0x000000010430c6bc:   ldr x9, [x9, #64]
  0x000000010430c6c0:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430c6c4:   ldr x8, [x8, #1064]
  0x000000010430c6c8:   cmp x9, x8
  0x000000010430c6cc:   b.eq  0x000000010430c6e0  // b.none
  0x000000010430c6d0:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430c6d4:   dcps1 #0xdeae
  0x000000010430c6d8:   .inst 0x039e81bf ; undefined
  0x000000010430c6dc:   udf #1
 ;; L_ok:
  0x000000010430c6e0:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430c6e4:   ldr x14, [x14, #16]
  0x000000010430c6e8:   ldr x12, [x3, #16]
  0x000000010430c6ec:   cmp w12, #0x0
  0x000000010430c6f0:   b.ge  0x000000010430c6f8  // b.tcont
  0x000000010430c6f4:   hlt #0x0
  0x000000010430c6f8:   ldr w11, [x10, #180]
  0x000000010430c6fc:   add x11, x10, x11, uxtx #3
  0x000000010430c700:   add x11, x11, #0x1e8
  0x000000010430c704:   add x10, x10, x12, uxtx #3
  0x000000010430c708:   ldr x12, [x11]
  0x000000010430c70c:   cmp x14, x12
  0x000000010430c710:   b.eq  0x000000010430c724  // b.none
  0x000000010430c714:   cbz x12, 0x000000010430c744
  0x000000010430c718:   ldr x12, [x11, #16]!
  0x000000010430c71c:   cmp x14, x12
  0x000000010430c720:   b.ne  0x000000010430c714  // b.any
  0x000000010430c724:   ldr w11, [x11, #8]
  0x000000010430c728:   ldr x12, [x10, w11, uxtw]
  0x000000010430c72c:   cbz x12, 0x000000010430c738
  0x000000010430c730:   ldr x8, [x12, #88]
  0x000000010430c734:   br  x8
  0x000000010430c738:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430c73c:   add x8, x8, #0x900
  0x000000010430c740:   br  x8
  0x000000010430c744:   adrp  x8, 0x0000000104255000      ;   {runtime_call IncompatibleClassChangeError throw_exception}
  0x000000010430c748:   add x8, x8, #0x880
  0x000000010430c74c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 402   20     n       java.lang.invoke.MethodHandle::linkToStatic(LL)I (native)
 total in heap  [0x000000010430cb88,0x000000010430cd30] = 424
 relocation     [0x000000010430cc70,0x000000010430cc88] = 24
 main code      [0x000000010430ccc0,0x000000010430cd30] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001136165e0} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430ccc0:   nop
 ;; verify_klass {
  0x000000010430ccc4:   cbz x2, 0x000000010430ccfc
  0x000000010430ccc8:   stp x8, x9, [sp, #-16]!
  0x000000010430cccc:   ldr w9, [x2, #8]
  0x000000010430ccd0:   eor x9, x9, #0x3ff00000000
  0x000000010430ccd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430ccd8:   ldr x8, [x8, #1528]
  0x000000010430ccdc:   cmp x9, x8
  0x000000010430cce0:   b.eq  0x000000010430cd08  // b.none
  0x000000010430cce4:   ldr x9, [x9, #64]
  0x000000010430cce8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430ccec:   ldr x8, [x8, #1528]
  0x000000010430ccf0:   cmp x9, x8
  0x000000010430ccf4:   b.eq  0x000000010430cd08  // b.none
  0x000000010430ccf8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430ccfc:   dcps1 #0xdeae
  0x000000010430cd00:   .inst 0x039e865f ; undefined
  0x000000010430cd04:   udf #1
 ;; L_ok:
  0x000000010430cd08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430cd0c:   ldr w12, [x2, #36]
  0x000000010430cd10:   lsl x12, x12, #3
  0x000000010430cd14:   ldr x12, [x12, #16]
  0x000000010430cd18:   cbz x12, 0x000000010430cd24
  0x000000010430cd1c:   ldr x8, [x12, #88]
  0x000000010430cd20:   br  x8
  0x000000010430cd24:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430cd28:   add x8, x8, #0x900
  0x000000010430cd2c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 405   21     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)I (native)
 total in heap  [0x000000010430ce88,0x000000010430d030] = 424
 relocation     [0x000000010430cf70,0x000000010430cf88] = 24
 main code      [0x000000010430cfc0,0x000000010430d030] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113618708} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430cfc0:   nop
 ;; verify_klass {
  0x000000010430cfc4:   cbz x3, 0x000000010430cffc
  0x000000010430cfc8:   stp x8, x9, [sp, #-16]!
  0x000000010430cfcc:   ldr w9, [x3, #8]
  0x000000010430cfd0:   eor x9, x9, #0x3ff00000000
  0x000000010430cfd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430cfd8:   ldr x8, [x8, #1528]
  0x000000010430cfdc:   cmp x9, x8
  0x000000010430cfe0:   b.eq  0x000000010430d008  // b.none
  0x000000010430cfe4:   ldr x9, [x9, #64]
  0x000000010430cfe8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430cfec:   ldr x8, [x8, #1528]
  0x000000010430cff0:   cmp x9, x8
  0x000000010430cff4:   b.eq  0x000000010430d008  // b.none
  0x000000010430cff8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430cffc:   dcps1 #0xdeae
  0x000000010430d000:   .inst 0x039e865f ; undefined
  0x000000010430d004:   udf #1
 ;; L_ok:
  0x000000010430d008:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430d00c:   ldr w12, [x3, #36]
  0x000000010430d010:   lsl x12, x12, #3
  0x000000010430d014:   ldr x12, [x12, #16]
  0x000000010430d018:   cbz x12, 0x000000010430d024
  0x000000010430d01c:   ldr x8, [x12, #88]
  0x000000010430d020:   br  x8
  0x000000010430d024:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430d028:   add x8, x8, #0x900
  0x000000010430d02c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 406   22     n       java.lang.invoke.MethodHandle::linkToVirtual(LL)L (native)
 total in heap  [0x000000010430d188,0x000000010430d420] = 664
 relocation     [0x000000010430d270,0x000000010430d2a8] = 56
 main code      [0x000000010430d2c0,0x000000010430d41c] = 348
 stub code      [0x000000010430d41c,0x000000010430d420] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113618c88} 'linkToVirtual' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430d2c0:   nop
 ;; verify_klass {
  0x000000010430d2c4:   cbz x2, 0x000000010430d2fc
  0x000000010430d2c8:   stp x8, x9, [sp, #-16]!
  0x000000010430d2cc:   ldr w9, [x2, #8]
  0x000000010430d2d0:   eor x9, x9, #0x3ff00000000
  0x000000010430d2d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d2d8:   ldr x8, [x8, #1528]
  0x000000010430d2dc:   cmp x9, x8
  0x000000010430d2e0:   b.eq  0x000000010430d308  // b.none
  0x000000010430d2e4:   ldr x9, [x9, #64]
  0x000000010430d2e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d2ec:   ldr x8, [x8, #1528]
  0x000000010430d2f0:   cmp x9, x8
  0x000000010430d2f4:   b.eq  0x000000010430d308  // b.none
  0x000000010430d2f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430d2fc:   dcps1 #0xdeae
  0x000000010430d300:   .inst 0x039e865f ; undefined
  0x000000010430d304:   udf #1
 ;; L_ok:
  0x000000010430d308:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430d30c:   ldr w10, [x1, #8]
  0x000000010430d310:   eor x10, x10, #0x3ff00000000
 ;; check_receiver {
  0x000000010430d314:   ldr w11, [x2, #24]
  0x000000010430d318:   lsl x11, x11, #3
 ;; verify_klass {
  0x000000010430d31c:   cbz x11, 0x000000010430d354
  0x000000010430d320:   stp x8, x9, [sp, #-16]!
  0x000000010430d324:   ldr w9, [x11, #8]
  0x000000010430d328:   eor x9, x9, #0x3ff00000000
  0x000000010430d32c:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d330:   ldr x8, [x8, #1064]
  0x000000010430d334:   cmp x9, x8
  0x000000010430d338:   b.eq  0x000000010430d360  // b.none
  0x000000010430d33c:   ldr x9, [x9, #64]
  0x000000010430d340:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d344:   ldr x8, [x8, #1064]
  0x000000010430d348:   cmp x9, x8
  0x000000010430d34c:   b.eq  0x000000010430d360  // b.none
  0x000000010430d350:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430d354:   dcps1 #0xdeae
  0x000000010430d358:   .inst 0x039e81bf ; undefined
  0x000000010430d35c:   udf #1
 ;; L_ok:
  0x000000010430d360:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430d364:   ldr x11, [x11, #16]
  0x000000010430d368:   cmp x10, x11
  0x000000010430d36c:   b.eq  0x000000010430d3ec  // b.none
  0x000000010430d370:   ldr w14, [x11, #24]
  0x000000010430d374:   ldr x8, [x10, x14]
  0x000000010430d378:   cmp x11, x8
  0x000000010430d37c:   b.eq  0x000000010430d3ec  // b.none
  0x000000010430d380:   cmp x14, #0x28
  0x000000010430d384:   b.ne  0x000000010430d3e8  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430d388:   stp x0, x2, [sp, #-32]!
  0x000000010430d38c:   stp x5, xzr, [sp, #16]
  0x000000010430d390:   mov x0, x11
 ;; 0x103C41C40
  0x000000010430d394:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430d398:   movk  x9, #0x3c4, lsl #16
  0x000000010430d39c:   movk  x9, #0x1, lsl #32
  0x000000010430d3a0:   ldr w8, [x9]
  0x000000010430d3a4:   add w8, w8, #0x1
  0x000000010430d3a8:   str w8, [x9]
  0x000000010430d3ac:   ldr x5, [x10, #48]
  0x000000010430d3b0:   ldr w2, [x5]
  0x000000010430d3b4:   add x5, x5, #0x8
  0x000000010430d3b8:   cmp sp, xzr
  0x000000010430d3bc:   cbz x2, 0x000000010430d3d4
  0x000000010430d3c0:   ldr x8, [x5], #8
  0x000000010430d3c4:   cmp x0, x8
  0x000000010430d3c8:   b.eq  0x000000010430d3d4  // b.none
  0x000000010430d3cc:   sub x2, x2, #0x1
  0x000000010430d3d0:   cbnz  x2, 0x000000010430d3c0
  0x000000010430d3d4:   ldp x5, xzr, [sp, #16]
  0x000000010430d3d8:   ldp x0, x2, [sp], #32
  0x000000010430d3dc:   b.ne  0x000000010430d3e8  // b.any
  0x000000010430d3e0:   str x11, [x10, #40]
  0x000000010430d3e4:   b 0x000000010430d3ec
  0x000000010430d3e8:   hlt #0x0
 ;; } check_receiver
  0x000000010430d3ec:   ldr x11, [x2, #16]
  0x000000010430d3f0:   cmp w11, #0x0
  0x000000010430d3f4:   b.ge  0x000000010430d3fc  // b.tcont
  0x000000010430d3f8:   hlt #0x0
 ;; L_index_ok:
  0x000000010430d3fc:   add x12, x10, x11, uxtx #3
  0x000000010430d400:   ldr x12, [x12, #488]
  0x000000010430d404:   cbz x12, 0x000000010430d410
  0x000000010430d408:   ldr x8, [x12, #88]
  0x000000010430d40c:   br  x8
  0x000000010430d410:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430d414:   add x8, x8, #0x900
  0x000000010430d418:   br  x8
[Stub Code]
  0x000000010430d41c:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 412   23     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)I (native)
 total in heap  [0x000000010430d488,0x000000010430d718] = 656
 relocation     [0x000000010430d570,0x000000010430d5a8] = 56
 main code      [0x000000010430d5c0,0x000000010430d714] = 340
 stub code      [0x000000010430d714,0x000000010430d718] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113622f60} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010430d5c0:   nop
 ;; verify_klass {
  0x000000010430d5c4:   cbz x2, 0x000000010430d5fc
  0x000000010430d5c8:   stp x8, x9, [sp, #-16]!
  0x000000010430d5cc:   ldr w9, [x2, #8]
  0x000000010430d5d0:   eor x9, x9, #0x3ff00000000
  0x000000010430d5d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d5d8:   ldr x8, [x8, #1528]
  0x000000010430d5dc:   cmp x9, x8
  0x000000010430d5e0:   b.eq  0x000000010430d608  // b.none
  0x000000010430d5e4:   ldr x9, [x9, #64]
  0x000000010430d5e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d5ec:   ldr x8, [x8, #1528]
  0x000000010430d5f0:   cmp x9, x8
  0x000000010430d5f4:   b.eq  0x000000010430d608  // b.none
  0x000000010430d5f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x000000010430d5fc:   dcps1 #0xdeae
  0x000000010430d600:   .inst 0x039e865f ; undefined
  0x000000010430d604:   udf #1
 ;; L_ok:
  0x000000010430d608:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430d60c:   ldr xzr, [x1]
 ;; check_receiver {
  0x000000010430d610:   ldr w10, [x1, #8]
  0x000000010430d614:   eor x10, x10, #0x3ff00000000
  0x000000010430d618:   ldr w11, [x2, #24]
  0x000000010430d61c:   lsl x11, x11, #3
 ;; verify_klass {
  0x000000010430d620:   cbz x11, 0x000000010430d658
  0x000000010430d624:   stp x8, x9, [sp, #-16]!
  0x000000010430d628:   ldr w9, [x11, #8]
  0x000000010430d62c:   eor x9, x9, #0x3ff00000000
  0x000000010430d630:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d634:   ldr x8, [x8, #1064]
  0x000000010430d638:   cmp x9, x8
  0x000000010430d63c:   b.eq  0x000000010430d664  // b.none
  0x000000010430d640:   ldr x9, [x9, #64]
  0x000000010430d644:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x000000010430d648:   ldr x8, [x8, #1064]
  0x000000010430d64c:   cmp x9, x8
  0x000000010430d650:   b.eq  0x000000010430d664  // b.none
  0x000000010430d654:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x000000010430d658:   dcps1 #0xdeae
  0x000000010430d65c:   .inst 0x039e81bf ; undefined
  0x000000010430d660:   udf #1
 ;; L_ok:
  0x000000010430d664:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010430d668:   ldr x11, [x11, #16]
  0x000000010430d66c:   cmp x10, x11
  0x000000010430d670:   b.eq  0x000000010430d6f0  // b.none
  0x000000010430d674:   ldr w14, [x11, #24]
  0x000000010430d678:   ldr x8, [x10, x14]
  0x000000010430d67c:   cmp x11, x8
  0x000000010430d680:   b.eq  0x000000010430d6f0  // b.none
  0x000000010430d684:   cmp x14, #0x28
  0x000000010430d688:   b.ne  0x000000010430d6ec  // b.any
 ;; check_klass_subtype_slow_path
  0x000000010430d68c:   stp x0, x2, [sp, #-32]!
  0x000000010430d690:   stp x5, xzr, [sp, #16]
  0x000000010430d694:   mov x0, x11
 ;; 0x103C41C40
  0x000000010430d698:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x000000010430d69c:   movk  x9, #0x3c4, lsl #16
  0x000000010430d6a0:   movk  x9, #0x1, lsl #32
  0x000000010430d6a4:   ldr w8, [x9]
  0x000000010430d6a8:   add w8, w8, #0x1
  0x000000010430d6ac:   str w8, [x9]
  0x000000010430d6b0:   ldr x5, [x10, #48]
  0x000000010430d6b4:   ldr w2, [x5]
  0x000000010430d6b8:   add x5, x5, #0x8
  0x000000010430d6bc:   cmp sp, xzr
  0x000000010430d6c0:   cbz x2, 0x000000010430d6d8
  0x000000010430d6c4:   ldr x8, [x5], #8
  0x000000010430d6c8:   cmp x0, x8
  0x000000010430d6cc:   b.eq  0x000000010430d6d8  // b.none
  0x000000010430d6d0:   sub x2, x2, #0x1
  0x000000010430d6d4:   cbnz  x2, 0x000000010430d6c4
  0x000000010430d6d8:   ldp x5, xzr, [sp, #16]
  0x000000010430d6dc:   ldp x0, x2, [sp], #32
  0x000000010430d6e0:   b.ne  0x000000010430d6ec  // b.any
  0x000000010430d6e4:   str x11, [x10, #40]
  0x000000010430d6e8:   b 0x000000010430d6f0
  0x000000010430d6ec:   hlt #0x0
 ;; } check_receiver
  0x000000010430d6f0:   ldr w12, [x2, #36]
  0x000000010430d6f4:   lsl x12, x12, #3
  0x000000010430d6f8:   ldr x12, [x12, #16]
  0x000000010430d6fc:   cbz x12, 0x000000010430d708
  0x000000010430d700:   ldr x8, [x12, #88]
  0x000000010430d704:   br  x8
  0x000000010430d708:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010430d70c:   add x8, x8, #0x900
  0x000000010430d710:   br  x8
[Stub Code]
  0x000000010430d714:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 437   24     n       jdk.internal.vm.Continuation::enterSpecial (native)
 total in heap  [0x000000010430db08,0x000000010430deb8] = 944
 relocation     [0x000000010430dbf0,0x000000010430dc20] = 48
 main code      [0x000000010430dc40,0x000000010430de48] = 520
 stub code      [0x000000010430de48,0x000000010430dea8] = 96
 metadata       [0x000000010430dea8,0x000000010430deb8] = 16

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Entry Point]
  # {method} {0x0000000113095258} 'enterSpecial' '(Ljdk/internal/vm/Continuation;ZZ)V' in 'jdk/internal/vm/Continuation'
  # parm0:    c_rarg1:c_rarg1
                        = 'jdk/internal/vm/Continuation'
  # parm1:    c_rarg2   = boolean
  # parm2:    c_rarg3   = boolean
  #           [sp+0x50]  (sp of caller)
  0x000000010430dc40:   ldr w8, [x28, #1592]
  0x000000010430dc44:   cbnz  w8, 0x000000010430dc54
 ;; enterSpecial interpreter entry called when not in interp_only_mode
  0x000000010430dc48:   dcps1 #0xdeae
  0x000000010430dc4c:   .inst 0x03a1b77e ; undefined
  0x000000010430dc50:   udf #1
 ;; merged ldr pair
  0x000000010430dc54:   ldp x2, x1, [x20, #8]
  0x000000010430dc58:   ldr x3, [x20]
  0x000000010430dc5c:   ldr x8, [x28, #1432]
  0x000000010430dc60:   cmp sp, x8
  0x000000010430dc64:   b.ls  0x000000010430dc70  // b.plast
  0x000000010430dc68:   mov x8, sp
  0x000000010430dc6c:   str x8, [x28, #1432]
  0x000000010430dc70:   stp x29, x30, [sp, #-16]!
  0x000000010430dc74:   mov x29, sp
  0x000000010430dc78:   sub sp, sp, #0x40
  0x000000010430dc7c:   ldr x8, [x28, #1424]
  0x000000010430dc80:   str x8, [sp, #8]
  0x000000010430dc84:   mov x8, sp
  0x000000010430dc88:   str x8, [x28, #1424]
 ;; 0x1234
  0x000000010430dc8c:   mov w8, #0x1234                 // #4660
  0x000000010430dc90:   str w8, [sp, #4]
  0x000000010430dc94:   str x1, [sp, #16]
  0x000000010430dc98:   str w3, [sp, #32]
  0x000000010430dc9c:   str xzr, [sp, #24]
  0x000000010430dca0:   str wzr, [sp, #36]
  0x000000010430dca4:   str wzr, [sp, #56]
  0x000000010430dca8:   ldr x8, [x28, #1432]
  0x000000010430dcac:   str x8, [sp, #40]
  0x000000010430dcb0:   ldr x8, [x28, #1448]
  0x000000010430dcb4:   str x8, [sp, #48]
  0x000000010430dcb8:   str xzr, [x28, #1432]
  0x000000010430dcbc:   str xzr, [x28, #1448]
  0x000000010430dcc0:   cbnz  x2, 0x000000010430dd68
  0x000000010430dcc4:   bl  0x00000001042ca780          ; ImmutableOopMap {}
                                                            ;   {static_call}
  0x000000010430dcc8:   nop                                 ;   {other}
  0x000000010430dccc:   movk  xzr, #0x1c0
  0x000000010430dcd0:   movk  xzr, #0x0
  0x000000010430dcd4:   b 0x000000010430dd80
  0x000000010430dcd8:   nop
  0x000000010430dcdc:   nop
  0x000000010430dce0:   nop
  0x000000010430dce4:   nop
  0x000000010430dce8:   nop
  0x000000010430dcec:   nop
  0x000000010430dcf0:   nop
  0x000000010430dcf4:   nop
  0x000000010430dcf8:   nop
  0x000000010430dcfc:   nop
[Verified Entry Point]
  0x000000010430dd00:   stp x29, x30, [sp, #-16]!
  0x000000010430dd04:   mov x29, sp
  0x000000010430dd08:   sub sp, sp, #0x40
  0x000000010430dd0c:   ldr x8, [x28, #1424]
  0x000000010430dd10:   str x8, [sp, #8]
  0x000000010430dd14:   mov x8, sp
  0x000000010430dd18:   str x8, [x28, #1424]
 ;; 0x1234
  0x000000010430dd1c:   mov w8, #0x1234                 // #4660
  0x000000010430dd20:   str w8, [sp, #4]
  0x000000010430dd24:   str x1, [sp, #16]
  0x000000010430dd28:   str w3, [sp, #32]
  0x000000010430dd2c:   str xzr, [sp, #24]
  0x000000010430dd30:   str wzr, [sp, #36]
  0x000000010430dd34:   str wzr, [sp, #56]
  0x000000010430dd38:   ldr x8, [x28, #1432]
  0x000000010430dd3c:   str x8, [sp, #40]
  0x000000010430dd40:   ldr x8, [x28, #1448]
  0x000000010430dd44:   str x8, [sp, #48]
  0x000000010430dd48:   str xzr, [x28, #1432]
  0x000000010430dd4c:   str xzr, [x28, #1448]
  0x000000010430dd50:   cbnz  x2, 0x000000010430dd68
  0x000000010430dd54:   bl  0x00000001042ca780          ; ImmutableOopMap {}
                                                            ;   {static_call}
  0x000000010430dd58:   nop                                 ;   {other}
  0x000000010430dd5c:   movk  xzr, #0x250
  0x000000010430dd60:   movk  xzr, #0x100
  0x000000010430dd64:   b 0x000000010430dd80
  0x000000010430dd68:   adrp  x8, 0x00000001041fb000      ;   {runtime_call StubRoutines (continuation stubs)}
  0x000000010430dd6c:   add x8, x8, #0x500
  0x000000010430dd70:   blr x8
  0x000000010430dd74:   nop                                 ;   {other}
  0x000000010430dd78:   movk  xzr, #0x26c
  0x000000010430dd7c:   movk  xzr, #0x200
  0x000000010430dd80:   ldr x8, [x28, #1424]
  0x000000010430dd84:   cmp sp, x8
  0x000000010430dd88:   b.eq  0x000000010430dd98  // b.none
 ;; incorrect sp1
  0x000000010430dd8c:   dcps1 #0xdeae
  0x000000010430dd90:   .inst 0x03a1b8f1 ; undefined
  0x000000010430dd94:   udf #1
  0x000000010430dd98:   ldr x8, [sp, #40]
  0x000000010430dd9c:   str x8, [x28, #1432]
  0x000000010430dda0:   ldr w8, [sp, #32]
  0x000000010430dda4:   cbz w8, 0x000000010430ddac
  0x000000010430dda8:   str xzr, [x28, #1456]
  0x000000010430ddac:   ldr x8, [sp, #48]
  0x000000010430ddb0:   str x8, [x28, #1448]
  0x000000010430ddb4:   ldr x9, [sp, #8]
  0x000000010430ddb8:   str x9, [x28, #1424]
  0x000000010430ddbc:   add x29, sp, #0x40
  0x000000010430ddc0:   mov sp, x29
  0x000000010430ddc4:   ldp x29, x30, [sp], #16
  0x000000010430ddc8:   ret
[Exception Handler]
  0x000000010430ddcc:   mov x19, x0
  0x000000010430ddd0:   ldr x8, [x28, #1424]
  0x000000010430ddd4:   cmp sp, x8
  0x000000010430ddd8:   b.eq  0x000000010430dde8  // b.none
 ;; incorrect sp1
  0x000000010430dddc:   dcps1 #0xdeae
  0x000000010430dde0:   .inst 0x03a1b8f1 ; undefined
  0x000000010430dde4:   udf #1
  0x000000010430dde8:   ldr x8, [sp, #40]
  0x000000010430ddec:   str x8, [x28, #1432]
  0x000000010430ddf0:   ldr w8, [sp, #32]
  0x000000010430ddf4:   cbz w8, 0x000000010430ddfc
  0x000000010430ddf8:   str xzr, [x28, #1456]
  0x000000010430ddfc:   ldr x8, [sp, #48]
  0x000000010430de00:   str x8, [x28, #1448]
  0x000000010430de04:   ldr x9, [sp, #8]
  0x000000010430de08:   str x9, [x28, #1424]
  0x000000010430de0c:   add x29, sp, #0x40
  0x000000010430de10:   ldr x1, [x29, #8]
  0x000000010430de14:   mov x0, x28
  0x000000010430de18:   stp x8, x12, [sp, #-16]!
 ;; 0x103461148
  0x000000010430de1c:   mov x8, #0x1148                 // #4424
  0x000000010430de20:   movk  x8, #0x346, lsl #16
  0x000000010430de24:   movk  x8, #0x1, lsl #32
  0x000000010430de28:   blr x8
  0x000000010430de2c:   ldp x8, x12, [sp], #16
  0x000000010430de30:   mov x1, x0
  0x000000010430de34:   mov x0, x19
  0x000000010430de38:   mov sp, x29
  0x000000010430de3c:   ldp x29, x30, [sp], #16
  0x000000010430de40:   mov x3, x30
  0x000000010430de44:   br  x1
[Stub Code]
  0x000000010430de48:   ldr x8, 0x000000010430de50      ;   {no_reloc}
  0x000000010430de4c:   br  x8
  0x000000010430de50:   adr z0.d, [z28.d, z12.d, sxtw #1]
  0x000000010430de54:   udf #1
  0x000000010430de58:   isb                                 ;   {static_stub}
  0x000000010430de5c:   mov x12, #0x0                     // #0
                                                            ;   {metadata(nullptr)}
  0x000000010430de60:   movk  x12, #0x0, lsl #16
  0x000000010430de64:   movk  x12, #0x0, lsl #32
  0x000000010430de68:   mov x8, #0x0                    // #0
  0x000000010430de6c:   movk  x8, #0x0, lsl #16
  0x000000010430de70:   movk  x8, #0x0, lsl #32
  0x000000010430de74:   br  x8
  0x000000010430de78:   ldr x8, 0x000000010430de80      ;   {trampoline_stub}
  0x000000010430de7c:   br  x8
  0x000000010430de80:   adr z0.d, [z28.d, z12.d, sxtw #1]
  0x000000010430de84:   udf #1
  0x000000010430de88:   isb                                 ;   {static_stub}
  0x000000010430de8c:   mov x12, #0x0                     // #0
                                                            ;   {metadata(nullptr)}
  0x000000010430de90:   movk  x12, #0x0, lsl #16
  0x000000010430de94:   movk  x12, #0x0, lsl #32
  0x000000010430de98:   mov x8, #0x0                    // #0
  0x000000010430de9c:   movk  x8, #0x0, lsl #16
  0x000000010430dea0:   movk  x8, #0x0, lsl #32
  0x000000010430dea4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 439   25     n       jdk.internal.vm.Continuation::doYield (native)
 total in heap  [0x000000010430df08,0x000000010430e0d0] = 456
 relocation     [0x000000010430dff0,0x000000010430dff8] = 8
 main code      [0x000000010430e000,0x000000010430e0cc] = 204
 stub code      [0x000000010430e0cc,0x000000010430e0d0] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113095188} 'doYield' '()I' in 'jdk/internal/vm/Continuation'
  #           [sp+0x10]  (sp of caller)
  0x000000010430e000:   stp x29, x30, [sp, #-16]!
  0x000000010430e004:   mov x29, sp
  0x000000010430e008:   mov x1, sp
  0x000000010430e00c:   nop                                 ;   {other}
  0x000000010430e010:   movk  xzr, #0x104
  0x000000010430e014:   movk  xzr, #0x0
  0x000000010430e018:   mov x0, x28
  0x000000010430e01c:   adr x8, 0x000000010430e00c
  0x000000010430e020:   str x8, [x28, #1008]
  0x000000010430e024:   mov x8, sp
  0x000000010430e028:   str x8, [x28, #1000]
  0x000000010430e02c:   str x29, [x28, #1016]
  0x000000010430e030:   stp x8, x12, [sp, #-16]!
 ;; 0x102A284D8
  0x000000010430e034:   mov x8, #0x84d8                 // #34008
  0x000000010430e038:   movk  x8, #0x2a2, lsl #16
  0x000000010430e03c:   movk  x8, #0x1, lsl #32
  0x000000010430e040:   blr x8
  0x000000010430e044:   ldp x8, x12, [sp], #16
  0x000000010430e048:   str xzr, [x28, #1000]
  0x000000010430e04c:   str xzr, [x28, #1016]
  0x000000010430e050:   str xzr, [x28, #1008]
  0x000000010430e054:   cbnz  x0, 0x000000010430e0a0
  0x000000010430e058:   ldr x8, [x28, #1424]
  0x000000010430e05c:   mov sp, x8
  0x000000010430e060:   ldr x8, [x28, #1424]
  0x000000010430e064:   cmp sp, x8
  0x000000010430e068:   b.eq  0x000000010430e078  // b.none
 ;; incorrect sp1
  0x000000010430e06c:   dcps1 #0xdeae
  0x000000010430e070:   .inst 0x03a1b8f1 ; undefined
  0x000000010430e074:   udf #1
  0x000000010430e078:   ldr x8, [sp, #40]
  0x000000010430e07c:   str x8, [x28, #1432]
  0x000000010430e080:   ldr w8, [sp, #32]
  0x000000010430e084:   cbz w8, 0x000000010430e08c
  0x000000010430e088:   str xzr, [x28, #1456]
  0x000000010430e08c:   ldr x8, [sp, #48]
  0x000000010430e090:   str x8, [x28, #1448]
  0x000000010430e094:   ldr x9, [sp, #8]
  0x000000010430e098:   str x9, [x28, #1424]
  0x000000010430e09c:   add x29, sp, #0x40
  0x000000010430e0a0:   ldr x8, [x28, #8]
  0x000000010430e0a4:   cbz x8, 0x000000010430e0c0
  0x000000010430e0a8:   mov sp, x29
  0x000000010430e0ac:   ldp x29, x30, [sp], #16
 ;; 0x1041F8080
  0x000000010430e0b0:   mov x8, #0x8080                 // #32896
                                                            ;   {runtime_call StubRoutines (initial stubs)}
  0x000000010430e0b4:   movk  x8, #0x41f, lsl #16
  0x000000010430e0b8:   movk  x8, #0x1, lsl #32
  0x000000010430e0bc:   br  x8
  0x000000010430e0c0:   mov sp, x29
  0x000000010430e0c4:   ldp x29, x30, [sp], #16
  0x000000010430e0c8:   ret
[Stub Code]
  0x000000010430e0cc:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 537   26     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)V (native)
 total in heap  [0x0000000104311588,0x0000000104311730] = 424
 relocation     [0x0000000104311670,0x0000000104311688] = 24
 main code      [0x00000001043116c0,0x0000000104311730] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001137801a0} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043116c0:   nop
 ;; verify_klass {
  0x00000001043116c4:   cbz x3, 0x00000001043116fc
  0x00000001043116c8:   stp x8, x9, [sp, #-16]!
  0x00000001043116cc:   ldr w9, [x3, #8]
  0x00000001043116d0:   eor x9, x9, #0x3ff00000000
  0x00000001043116d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043116d8:   ldr x8, [x8, #1528]
  0x00000001043116dc:   cmp x9, x8
  0x00000001043116e0:   b.eq  0x0000000104311708  // b.none
  0x00000001043116e4:   ldr x9, [x9, #64]
  0x00000001043116e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043116ec:   ldr x8, [x8, #1528]
  0x00000001043116f0:   cmp x9, x8
  0x00000001043116f4:   b.eq  0x0000000104311708  // b.none
  0x00000001043116f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043116fc:   dcps1 #0xdeae
  0x0000000104311700:   .inst 0x039e865f ; undefined
  0x0000000104311704:   udf #1
 ;; L_ok:
  0x0000000104311708:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010431170c:   ldr w12, [x3, #36]
  0x0000000104311710:   lsl x12, x12, #3
  0x0000000104311714:   ldr x12, [x12, #16]
  0x0000000104311718:   cbz x12, 0x0000000104311724
  0x000000010431171c:   ldr x8, [x12, #88]
  0x0000000104311720:   br  x8
  0x0000000104311724:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104311728:   add x8, x8, #0x900
  0x000000010431172c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 538   27     n       java.lang.invoke.MethodHandle::invokeBasic(LL)V (native)
 total in heap  [0x0000000104311888,0x00000001043119b8] = 304
 relocation     [0x0000000104311970,0x0000000104311978] = 8
 main code      [0x0000000104311980,0x00000001043119b8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001137802c8} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;)V' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104311980:   nop
 ;; jump_to_lambda_form {
  0x0000000104311984:   ldr w12, [x1, #20]
  0x0000000104311988:   lsl x12, x12, #3
  0x000000010431198c:   ldr w12, [x12, #40]
  0x0000000104311990:   lsl x12, x12, #3
  0x0000000104311994:   ldr w12, [x12, #36]
  0x0000000104311998:   lsl x12, x12, #3
  0x000000010431199c:   ldr x12, [x12, #16]
  0x00000001043119a0:   cbz x12, 0x00000001043119ac
  0x00000001043119a4:   ldr x8, [x12, #88]
  0x00000001043119a8:   br  x8
  0x00000001043119ac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001043119b0:   add x8, x8, #0x900
  0x00000001043119b4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 543   28     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLL)L (native)
 total in heap  [0x0000000104311b88,0x0000000104311d30] = 424
 relocation     [0x0000000104311c70,0x0000000104311c88] = 24
 main code      [0x0000000104311cc0,0x0000000104311d30] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001137843c0} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104311cc0:   nop
 ;; verify_klass {
  0x0000000104311cc4:   cbz x5, 0x0000000104311cfc
  0x0000000104311cc8:   stp x8, x9, [sp, #-16]!
  0x0000000104311ccc:   ldr w9, [x5, #8]
  0x0000000104311cd0:   eor x9, x9, #0x3ff00000000
  0x0000000104311cd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104311cd8:   ldr x8, [x8, #1528]
  0x0000000104311cdc:   cmp x9, x8
  0x0000000104311ce0:   b.eq  0x0000000104311d08  // b.none
  0x0000000104311ce4:   ldr x9, [x9, #64]
  0x0000000104311ce8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104311cec:   ldr x8, [x8, #1528]
  0x0000000104311cf0:   cmp x9, x8
  0x0000000104311cf4:   b.eq  0x0000000104311d08  // b.none
  0x0000000104311cf8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x0000000104311cfc:   dcps1 #0xdeae
  0x0000000104311d00:   .inst 0x039e865f ; undefined
  0x0000000104311d04:   udf #1
 ;; L_ok:
  0x0000000104311d08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104311d0c:   ldr w12, [x5, #36]
  0x0000000104311d10:   lsl x12, x12, #3
  0x0000000104311d14:   ldr x12, [x12, #16]
  0x0000000104311d18:   cbz x12, 0x0000000104311d24
  0x0000000104311d1c:   ldr x8, [x12, #88]
  0x0000000104311d20:   br  x8
  0x0000000104311d24:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104311d28:   add x8, x8, #0x900
  0x0000000104311d2c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 544   29     n       java.lang.invoke.MethodHandle::invokeBasic(LLLL)L (native)
 total in heap  [0x0000000104311e88,0x0000000104311fb8] = 304
 relocation     [0x0000000104311f70,0x0000000104311f78] = 8
 main code      [0x0000000104311f80,0x0000000104311fb8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001137848b0} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm3:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104311f80:   nop
 ;; jump_to_lambda_form {
  0x0000000104311f84:   ldr w12, [x1, #20]
  0x0000000104311f88:   lsl x12, x12, #3
  0x0000000104311f8c:   ldr w12, [x12, #40]
  0x0000000104311f90:   lsl x12, x12, #3
  0x0000000104311f94:   ldr w12, [x12, #36]
  0x0000000104311f98:   lsl x12, x12, #3
  0x0000000104311f9c:   ldr x12, [x12, #16]
  0x0000000104311fa0:   cbz x12, 0x0000000104311fac
  0x0000000104311fa4:   ldr x8, [x12, #88]
  0x0000000104311fa8:   br  x8
  0x0000000104311fac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104311fb0:   add x8, x8, #0x900
  0x0000000104311fb4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 548   30     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLLL)L (native)
 total in heap  [0x0000000104312188,0x0000000104312330] = 424
 relocation     [0x0000000104312270,0x0000000104312288] = 24
 main code      [0x00000001043122c0,0x0000000104312330] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113786538} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  # parm5:    c_rarg6:c_rarg6
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043122c0:   nop
 ;; verify_klass {
  0x00000001043122c4:   cbz x6, 0x00000001043122fc
  0x00000001043122c8:   stp x8, x9, [sp, #-16]!
  0x00000001043122cc:   ldr w9, [x6, #8]
  0x00000001043122d0:   eor x9, x9, #0x3ff00000000
  0x00000001043122d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043122d8:   ldr x8, [x8, #1528]
  0x00000001043122dc:   cmp x9, x8
  0x00000001043122e0:   b.eq  0x0000000104312308  // b.none
  0x00000001043122e4:   ldr x9, [x9, #64]
  0x00000001043122e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043122ec:   ldr x8, [x8, #1528]
  0x00000001043122f0:   cmp x9, x8
  0x00000001043122f4:   b.eq  0x0000000104312308  // b.none
  0x00000001043122f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043122fc:   dcps1 #0xdeae
  0x0000000104312300:   .inst 0x039e865f ; undefined
  0x0000000104312304:   udf #1
 ;; L_ok:
  0x0000000104312308:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010431230c:   ldr w12, [x6, #36]
  0x0000000104312310:   lsl x12, x12, #3
  0x0000000104312314:   ldr x12, [x12, #16]
  0x0000000104312318:   cbz x12, 0x0000000104312324
  0x000000010431231c:   ldr x8, [x12, #88]
  0x0000000104312320:   br  x8
  0x0000000104312324:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104312328:   add x8, x8, #0x900
  0x000000010431232c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 550   31     n       java.lang.invoke.MethodHandle::invokeBasic(LLLLL)L (native)
 total in heap  [0x0000000104312488,0x00000001043125b8] = 304
 relocation     [0x0000000104312570,0x0000000104312578] = 8
 main code      [0x0000000104312580,0x00000001043125b8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113786868} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm3:    c_rarg5:c_rarg5
                        = 'java/lang/Object'
  # parm4:    c_rarg6:c_rarg6
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104312580:   nop
 ;; jump_to_lambda_form {
  0x0000000104312584:   ldr w12, [x1, #20]
  0x0000000104312588:   lsl x12, x12, #3
  0x000000010431258c:   ldr w12, [x12, #40]
  0x0000000104312590:   lsl x12, x12, #3
  0x0000000104312594:   ldr w12, [x12, #36]
  0x0000000104312598:   lsl x12, x12, #3
  0x000000010431259c:   ldr x12, [x12, #16]
  0x00000001043125a0:   cbz x12, 0x00000001043125ac
  0x00000001043125a4:   ldr x8, [x12, #88]
  0x00000001043125a8:   br  x8
  0x00000001043125ac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001043125b0:   add x8, x8, #0x900
  0x00000001043125b4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 551   32     n       java.lang.invoke.MethodHandle::invokeBasic(LLL)L (native)
 total in heap  [0x0000000104312788,0x00000001043128b8] = 304
 relocation     [0x0000000104312870,0x0000000104312878] = 8
 main code      [0x0000000104312880,0x00000001043128b8] = 56

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113786b98} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000104312880:   nop
 ;; jump_to_lambda_form {
  0x0000000104312884:   ldr w12, [x1, #20]
  0x0000000104312888:   lsl x12, x12, #3
  0x000000010431288c:   ldr w12, [x12, #40]
  0x0000000104312890:   lsl x12, x12, #3
  0x0000000104312894:   ldr w12, [x12, #36]
  0x0000000104312898:   lsl x12, x12, #3
  0x000000010431289c:   ldr x12, [x12, #16]
  0x00000001043128a0:   cbz x12, 0x00000001043128ac
  0x00000001043128a4:   ldr x8, [x12, #88]
  0x00000001043128a8:   br  x8
  0x00000001043128ac:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x00000001043128b0:   add x8, x8, #0x900
  0x00000001043128b4:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 551   33     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLLL)L (native)
 total in heap  [0x0000000104312a88,0x0000000104312d18] = 656
 relocation     [0x0000000104312b70,0x0000000104312ba8] = 56
 main code      [0x0000000104312bc0,0x0000000104312d14] = 340
 stub code      [0x0000000104312d14,0x0000000104312d18] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113786cd0} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104312bc0:   nop
 ;; verify_klass {
  0x0000000104312bc4:   cbz x5, 0x0000000104312bfc
  0x0000000104312bc8:   stp x8, x9, [sp, #-16]!
  0x0000000104312bcc:   ldr w9, [x5, #8]
  0x0000000104312bd0:   eor x9, x9, #0x3ff00000000
  0x0000000104312bd4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104312bd8:   ldr x8, [x8, #1528]
  0x0000000104312bdc:   cmp x9, x8
  0x0000000104312be0:   b.eq  0x0000000104312c08  // b.none
  0x0000000104312be4:   ldr x9, [x9, #64]
  0x0000000104312be8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104312bec:   ldr x8, [x8, #1528]
  0x0000000104312bf0:   cmp x9, x8
  0x0000000104312bf4:   b.eq  0x0000000104312c08  // b.none
  0x0000000104312bf8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x0000000104312bfc:   dcps1 #0xdeae
  0x0000000104312c00:   .inst 0x039e865f ; undefined
  0x0000000104312c04:   udf #1
 ;; L_ok:
  0x0000000104312c08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104312c0c:   ldr xzr, [x1]
 ;; check_receiver {
  0x0000000104312c10:   ldr w10, [x1, #8]
  0x0000000104312c14:   eor x10, x10, #0x3ff00000000
  0x0000000104312c18:   ldr w11, [x5, #24]
  0x0000000104312c1c:   lsl x11, x11, #3
 ;; verify_klass {
  0x0000000104312c20:   cbz x11, 0x0000000104312c58
  0x0000000104312c24:   stp x8, x9, [sp, #-16]!
  0x0000000104312c28:   ldr w9, [x11, #8]
  0x0000000104312c2c:   eor x9, x9, #0x3ff00000000
  0x0000000104312c30:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104312c34:   ldr x8, [x8, #1064]
  0x0000000104312c38:   cmp x9, x8
  0x0000000104312c3c:   b.eq  0x0000000104312c64  // b.none
  0x0000000104312c40:   ldr x9, [x9, #64]
  0x0000000104312c44:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104312c48:   ldr x8, [x8, #1064]
  0x0000000104312c4c:   cmp x9, x8
  0x0000000104312c50:   b.eq  0x0000000104312c64  // b.none
  0x0000000104312c54:   ldp x8, x9, [sp], #16
 ;; MH argument is a Class
  0x0000000104312c58:   dcps1 #0xdeae
  0x0000000104312c5c:   .inst 0x039e81bf ; undefined
  0x0000000104312c60:   udf #1
 ;; L_ok:
  0x0000000104312c64:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104312c68:   ldr x11, [x11, #16]
  0x0000000104312c6c:   cmp x10, x11
  0x0000000104312c70:   b.eq  0x0000000104312cf0  // b.none
  0x0000000104312c74:   ldr w14, [x11, #24]
  0x0000000104312c78:   ldr x8, [x10, x14]
  0x0000000104312c7c:   cmp x11, x8
  0x0000000104312c80:   b.eq  0x0000000104312cf0  // b.none
  0x0000000104312c84:   cmp x14, #0x28
  0x0000000104312c88:   b.ne  0x0000000104312cec  // b.any
 ;; check_klass_subtype_slow_path
  0x0000000104312c8c:   stp x0, x2, [sp, #-32]!
  0x0000000104312c90:   stp x5, xzr, [sp, #16]
  0x0000000104312c94:   mov x0, x11
 ;; 0x103C41C40
  0x0000000104312c98:   mov x9, #0x1c40                 // #7232
                                                            ;   {external_word}
  0x0000000104312c9c:   movk  x9, #0x3c4, lsl #16
  0x0000000104312ca0:   movk  x9, #0x1, lsl #32
  0x0000000104312ca4:   ldr w8, [x9]
  0x0000000104312ca8:   add w8, w8, #0x1
  0x0000000104312cac:   str w8, [x9]
  0x0000000104312cb0:   ldr x5, [x10, #48]
  0x0000000104312cb4:   ldr w2, [x5]
  0x0000000104312cb8:   add x5, x5, #0x8
  0x0000000104312cbc:   cmp sp, xzr
  0x0000000104312cc0:   cbz x2, 0x0000000104312cd8
  0x0000000104312cc4:   ldr x8, [x5], #8
  0x0000000104312cc8:   cmp x0, x8
  0x0000000104312ccc:   b.eq  0x0000000104312cd8  // b.none
  0x0000000104312cd0:   sub x2, x2, #0x1
  0x0000000104312cd4:   cbnz  x2, 0x0000000104312cc4
  0x0000000104312cd8:   ldp x5, xzr, [sp, #16]
  0x0000000104312cdc:   ldp x0, x2, [sp], #32
  0x0000000104312ce0:   b.ne  0x0000000104312cec  // b.any
  0x0000000104312ce4:   str x11, [x10, #40]
  0x0000000104312ce8:   b 0x0000000104312cf0
  0x0000000104312cec:   hlt #0x0
 ;; } check_receiver
  0x0000000104312cf0:   ldr w12, [x5, #36]
  0x0000000104312cf4:   lsl x12, x12, #3
  0x0000000104312cf8:   ldr x12, [x12, #16]
  0x0000000104312cfc:   cbz x12, 0x0000000104312d08
  0x0000000104312d00:   ldr x8, [x12, #88]
  0x0000000104312d04:   br  x8
  0x0000000104312d08:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104312d0c:   add x8, x8, #0x900
  0x0000000104312d10:   br  x8
[Stub Code]
  0x0000000104312d14:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 590   34     n       java.lang.invoke.MethodHandle::linkToStatic(LL)V (native)
 total in heap  [0x0000000104314d88,0x0000000104314f30] = 424
 relocation     [0x0000000104314e70,0x0000000104314e88] = 24
 main code      [0x0000000104314ec0,0x0000000104314f30] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113740720} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000104314ec0:   nop
 ;; verify_klass {
  0x0000000104314ec4:   cbz x2, 0x0000000104314efc
  0x0000000104314ec8:   stp x8, x9, [sp, #-16]!
  0x0000000104314ecc:   ldr w9, [x2, #8]
  0x0000000104314ed0:   eor x9, x9, #0x3ff00000000
  0x0000000104314ed4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104314ed8:   ldr x8, [x8, #1528]
  0x0000000104314edc:   cmp x9, x8
  0x0000000104314ee0:   b.eq  0x0000000104314f08  // b.none
  0x0000000104314ee4:   ldr x9, [x9, #64]
  0x0000000104314ee8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x0000000104314eec:   ldr x8, [x8, #1528]
  0x0000000104314ef0:   cmp x9, x8
  0x0000000104314ef4:   b.eq  0x0000000104314f08  // b.none
  0x0000000104314ef8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x0000000104314efc:   dcps1 #0xdeae
  0x0000000104314f00:   .inst 0x039e865f ; undefined
  0x0000000104314f04:   udf #1
 ;; L_ok:
  0x0000000104314f08:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x0000000104314f0c:   ldr w12, [x2, #36]
  0x0000000104314f10:   lsl x12, x12, #3
  0x0000000104314f14:   ldr x12, [x12, #16]
  0x0000000104314f18:   cbz x12, 0x0000000104314f24
  0x0000000104314f1c:   ldr x8, [x12, #88]
  0x0000000104314f20:   br  x8
  0x0000000104314f24:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104314f28:   add x8, x8, #0x900
  0x0000000104314f2c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 600   35     n       java.lang.invoke.MethodHandle::linkToStatic(IL)I (native)
 total in heap  [0x0000000104315088,0x0000000104315230] = 424
 relocation     [0x0000000104315170,0x0000000104315188] = 24
 main code      [0x00000001043151c0,0x0000000104315230] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000113767400} 'linkToStatic' '(ILjava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1   = int
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043151c0:   nop
 ;; verify_klass {
  0x00000001043151c4:   cbz x2, 0x00000001043151fc
  0x00000001043151c8:   stp x8, x9, [sp, #-16]!
  0x00000001043151cc:   ldr w9, [x2, #8]
  0x00000001043151d0:   eor x9, x9, #0x3ff00000000
  0x00000001043151d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043151d8:   ldr x8, [x8, #1528]
  0x00000001043151dc:   cmp x9, x8
  0x00000001043151e0:   b.eq  0x0000000104315208  // b.none
  0x00000001043151e4:   ldr x9, [x9, #64]
  0x00000001043151e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043151ec:   ldr x8, [x8, #1528]
  0x00000001043151f0:   cmp x9, x8
  0x00000001043151f4:   b.eq  0x0000000104315208  // b.none
  0x00000001043151f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043151fc:   dcps1 #0xdeae
  0x0000000104315200:   .inst 0x039e865f ; undefined
  0x0000000104315204:   udf #1
 ;; L_ok:
  0x0000000104315208:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010431520c:   ldr w12, [x2, #36]
  0x0000000104315210:   lsl x12, x12, #3
  0x0000000104315214:   ldr x12, [x12, #16]
  0x0000000104315218:   cbz x12, 0x0000000104315224
  0x000000010431521c:   ldr x8, [x12, #88]
  0x0000000104315220:   br  x8
  0x0000000104315224:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104315228:   add x8, x8, #0x900
  0x000000010431522c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 608   36     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLL)I (native)
 total in heap  [0x0000000104315388,0x0000000104315530] = 424
 relocation     [0x0000000104315470,0x0000000104315488] = 24
 main code      [0x00000001043154c0,0x0000000104315530] = 112

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000011377e3a8} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x00000001043154c0:   nop
 ;; verify_klass {
  0x00000001043154c4:   cbz x5, 0x00000001043154fc
  0x00000001043154c8:   stp x8, x9, [sp, #-16]!
  0x00000001043154cc:   ldr w9, [x5, #8]
  0x00000001043154d0:   eor x9, x9, #0x3ff00000000
  0x00000001043154d4:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043154d8:   ldr x8, [x8, #1528]
  0x00000001043154dc:   cmp x9, x8
  0x00000001043154e0:   b.eq  0x0000000104315508  // b.none
  0x00000001043154e4:   ldr x9, [x9, #64]
  0x00000001043154e8:   adrp  x8, 0x0000000103c5b000      ;   {external_word}
  0x00000001043154ec:   ldr x8, [x8, #1528]
  0x00000001043154f0:   cmp x9, x8
  0x00000001043154f4:   b.eq  0x0000000104315508  // b.none
  0x00000001043154f8:   ldp x8, x9, [sp], #16
 ;; MemberName required for invokeVirtual etc.
  0x00000001043154fc:   dcps1 #0xdeae
  0x0000000104315500:   .inst 0x039e865f ; undefined
  0x0000000104315504:   udf #1
 ;; L_ok:
  0x0000000104315508:   ldp x8, x9, [sp], #16
 ;; } verify_klass
  0x000000010431550c:   ldr w12, [x5, #36]
  0x0000000104315510:   lsl x12, x12, #3
  0x0000000104315514:   ldr x12, [x12, #16]
  0x0000000104315518:   cbz x12, 0x0000000104315524
  0x000000010431551c:   ldr x8, [x12, #88]
  0x0000000104315520:   br  x8
  0x0000000104315524:   adrp  x8, 0x00000001042cf000      ;   {runtime_call AbstractMethodError throw_exception}
  0x0000000104315528:   add x8, x8, #0x900
  0x000000010431552c:   br  x8
--------------------------------------------------------------------------------
[/Disassembly]

============================= C2-compiled nmethod ==============================
#r020 c_rarg1:c_rarg1   : parm 0: java/lang/AbstractStringBuilder (java/lang/CharSequence,java/lang/Appendable):NotNull *
# -- Old r31_sp -- Framesize: 80 --
#r223 r31_sp+76: in_preserve
#r222 r31_sp+72: return address
#r221 r31_sp+68: in_preserve
#r220 r31_sp+64: saved fp register
#r219 r31_sp+60: pad2, stack alignment
#r218 r31_sp+56: pad2, stack alignment
#r217 r31_sp+52: Fixed slot 1
#r216 r31_sp+48: Fixed slot 0
#r235 r31_sp+44: spill
#r234 r31_sp+40: spill
#r233 r31_sp+36: spill
#r232 r31_sp+32: spill
#r231 r31_sp+28: spill
#r230 r31_sp+24: spill
#r229 r31_sp+20: spill
#r228 r31_sp+16: spill
#r227 r31_sp+12: spill
#r226 r31_sp+ 8: spill
#r225 r31_sp+ 4: spill
#r224 r31_sp+ 0: spill
#
----------------------- MetaData before Compile_id = 37 ------------------------
{method}
 - this oop:          0x00000001130dc938
 - method holder:     'java/lang/AbstractStringBuilder'
 - constants:         0x00000001130d8ef0 constant pool [661]/operands[14] {0x00000001130d8ef0} for 'java/lang/AbstractStringBuilder' cache=0x000000011330dd98
 - access:            0x2  private
 - flags:             0x4080  queued_for_compilation has_loops_flag_init
 - name:              'appendNull'
 - signature:         '()Ljava/lang/AbstractStringBuilder;'
 - max stack:         7
 - max locals:        3
 - size of params:    1
 - method size:       14
 - vtable index:      -2
 - i2i entry:         0x0000000104200980
 - adapters:          AHE@0x00006000018ef670: 0xb i2c: 0x00000001042ceb00 c2i: 0x00000001042ceb60 c2iUV: 0x00000001042ceb2c c2iNCI: 0x00000001042ceb9c
 - compiled entry     0x00000001042ceb60
 - code size:         80
 - code start:        0x00000001130dc8b0
 - code end (excl):   0x00000001130dc900
 - method data:       0x000000011373fba0
 - checked ex length: 0
 - linenumber start:  0x00000001130dc900
 - localvar length:   3
 - localvar start:    0x00000001130dc912

------------------------ OptoAssembly for Compile_id = 37 -----------------------
#
#  java/lang/AbstractStringBuilder (java/lang/CharSequence,java/lang/Appendable) * ( java/lang/AbstractStringBuilder (java/lang/CharSequence,java/lang/Appendable):NotNull * )
#
000     N462: # out( B1 ) <- BLOCK HEAD IS JUNK  Freq: 1
000     # MachUEPNode
  ldrw rscratch1, [j_rarg0 + oopDesc::klass_offset_in_bytes()]  # compressed klass
  ldrw r10, [rscratch2 + CompiledICData::speculated_klass_offset()] # compressed klass
  cmpw rscratch1, r10
  bne, SharedRuntime::_ic_miss_stub


020     B1: # out( B37 B2 ) <- BLOCK HEAD IS JUNK  Freq: 1
020     # stack bang size=80
  sub  sp, sp, #80
  stp  rfp, lr, [sp, #64]
  ldr  rscratch1, [guard]
  dmb ishld
  ldr  rscratch2, [rthread, #thread_disarmed_guard_value_offset]
  cmp  rscratch1, rscratch2
  b.eq skip
  blr #nmethod_entry_barrier_stub
  b skip
  guard: int

  skip:

060     ldrw  R10, [R1, #20]  # compressed ptr ! Field: java/lang/AbstractStringBuilder.value
064 +   spill R1 -> R19 # spill size = 64
068 +   decode_heap_oop R14, R10
06c     ldrw  R15, [R14, #12] # range
070     NullCheck R14

070     B2: # out( B6 B3 ) <- in( B1 )  Freq: 0.999999
070 +   ldrsbw  R12, [R1, #16]  # byte ! Field: java/lang/AbstractStringBuilder.coder
074 +   ldrw  R17, [R1, #12]  # int ! Field: java/lang/AbstractStringBuilder.count
078 +   asrvw  R11, R15, R12
07c     subw  R13, R17, R11
080 +   addw R11, R13, #4
084     addw R16, R17, #4
088 +   cmpw  R11, #0
08c     bgt  B6  P=0.152106 C=19756.000000

090     B3: # out( B32 B4 ) <- in( B19 B2 )  Freq: 0.999996
090 +   lslw R13, R17, (#1 & 0x1f)
094 +   addw R11, R13, #16
098 +   decode_heap_oop R13, R10
09c     cbweq   R12, B32  P=0.000000 C=6884.000000

0a0     B4: # out( B31 B5 ) <- in( B3 )  Freq: 0.999995
0a0 +   sxtw  R29, R11  # i2l
0a4     cbeq   R13, B31  P=0.000001 C=-1.000000

0a8     B5: # out( N462 ) <- in( B4 )  Freq: 0.999994
0a8 +   mov R10, #30399761348886638 # long
0b8 +   str  R10, R13, R29  # int
0bc +   strw  R16, [R19, #12] # int ! Field: java/lang/AbstractStringBuilder.count
0c0     spill R19 -> R0 # spill size = 64
0c4 +   # pop frame 80
  ldp  lr, rfp, [sp,#64]
  add  sp, sp, #80
  # test polling word
  ldr  rscratch1, [rthread],#1168
  cmp  sp, rscratch1
  bhi #slow_path
0d8 +   ret // return register

0dc     B6: # out( B39 B7 ) <- in( B2 )  Freq: 0.152106
0dc +   spill R15 -> [sp, #0] # spill size = 32
0e0 +   spill R16 -> [sp, #4] # spill size = 32
0e0 +   spill R14 -> [sp, #8] # spill size = 64
0e4 +   spill R17 -> [sp, #20]  # spill size = 32
0e8 +   spill R1 -> R29 # spill size = 64
0ec +   spill R16 -> R2 # spill size = 32
0f0     call,static 0x00000001042ca180  // ==>  java.lang.AbstractStringBuilder::newCapacity
        # java.lang.AbstractStringBuilder::ensureCapacityInternal @ bci:24 (line 323) L[0]=R29 L[1]=_ L[2]=_ STK[0]=R29 STK[1]=r31_sp + #8
        # java.lang.AbstractStringBuilder::appendNull @ bci:9 (line 716) L[0]=R29 L[1]=r31_sp + #20 L[2]=_
        # OopMap {rfp=Oop [8]=Oop off=244/0xf4}

100     B7: # out( B36 B8 ) <- in( B6 )  Freq: 0.152102
        # Block is sole successor of call
100 +   spill R29 -> R19  # spill size = 64
104 +   ldrsbw  R10, [R19, #16] # byte ! Field: java/lang/AbstractStringBuilder.coder
108 +   lslvw  R14, R0, R10
10c     spill [sp, #0] -> R11 # spill size = 32
110 +   cmpw  R11, R14
114 +   cselw R29, R11, R14 lt
118 +   cmpw  R14, R11
11c     beq  B36  P=0.000000 C=3020.000000

120     B8: # out( B34 B9 ) <- in( B7 )  Freq: 0.152102
120 +   spill R14 -> R12  # spill size = 32
124 +   mov R10, #23  # long
128     # castII of R12
128     add  R12, R10, R12, sxtw
12c +   cmpw  R11, R29  # unsigned
130     blo  B34  # unsigned  P=0.000001 C=-1.000000

134     B9: # out( B34 B10 ) <- in( B8 )  Freq: 0.152102
134 +   cmpw  R14, R29  # unsigned
138     blo  B34  # unsigned  P=0.000001 C=-1.000000

13c     B10: #  out( B29 B11 ) <- in( B9 )  Freq: 0.152102
13c +   and  R13, R12, #-8  # int
140 +   cmpw  R14, #1048576 # unsigned
144     bhi  B29  # unsigned  P=0.000001 C=-1.000000

148     B11: #  out( B29 B12 ) <- in( B10 )  Freq: 0.152102
148 +    --   // R28=Thread::current(), empty
148     ldr  R20, [R28, #456] # ptr
14c +    --   // R28=Thread::current(), empty
14c     ldr  R11, [R28, #472] # ptr
150 +   add R10, R20, R13 # ptr
154 +   cmp  R10, R11  // ptr
158     bhs  B29  # unsigned  P=0.000100 C=-1.000000

15c     B12: #  out( B13 ) <- in( B11 )  Freq: 0.152087
15c +    --   // R28=Thread::current(), empty
15c     mov R11, #1 # long
160     str  R10, [R28, #456] # ptr
164 +   str  R11, [R20] # int
168 +   mov  R11, narrowklass: precise [byte (java/lang/Cloneable,java/io/Serializable): :Constant:exact *  # compressed klass ptr
170     prfm [R10, #384], PSTL1KEEP # Prefetch into level 1 cache write keep
174 +   strw  R11, [R20, #8]  # compressed klass ptr
178 +   prfm [R10, #512], PSTL1KEEP # Prefetch into level 1 cache write keep
17c +   strw  R14, [R20, #12] # int
180 +   prfm [R10, #640], PSTL1KEEP # Prefetch into level 1 cache write keep

184     B13: #  out( B33 B14 ) <- in( B30 B12 )  Freq: 0.152102
184
184 +   # checkcastPP of R20
184     lsr R11, R12, (#3 & 0x3f)
188     add R1, R20, #16  # ptr
18c +   encode_heap_oop_not_null R21, R20
1a0     cbweq   R29, B33  P=0.000001 C=-1.000000

1a4     B14: #  out( B20 B15 ) <- in( B13 )  Freq: 0.152102
1a4 +   spill [sp, #8] -> R10 # spill size = 64
1a8 +   add R0, R10, #16  # ptr
1ac +   cmpw  R29, R14
1b0     blt  B20  P=0.001000 C=-1.000000

1b4     B15: #  out( B16 ) <- in( B14 )  Freq: 0.15195
1b4 +   add R10, R13, #-16
1b8 +   lsr R2, R10, (#3 & 0x3f)
1bc     CALL, runtime leaf nofp 0x0000000104257480 jlong_disjoint_arraycopy
        No JVM State Info
        #

1cc     B16: #  out( B21 B17 ) <- in( B20 B15 B33 )  Freq: 0.152102
1cc     MEMBAR-store-store
1d0 +    --   // R28=Thread::current(), empty
1d0     ldrsbw  R10, [R28, #56] # byte
1d4     cbwne   R10, B21  P=0.001000 C=-1.000000

1d8     B17: #  out( B19 B18 ) <- in( B35 B23 B21 B16 )  Freq: 0.152102
1d8 +   mov R10, R19  # ptr -> long
1dc     mov R11, R20  # ptr -> long
1e0 +   eor  R11, R11, R10  # int
1e4 +   lsr R11, R11, (#23 & 0x3f)
1e8 +   strw  R21, [R19, #20] # compressed ptr ! Field: java/lang/AbstractStringBuilder.value
1ec     cbeq   R11, B19  P=0.001000 C=-1.000000

1f0     B18: #  out( B24 B19 ) <- in( B17 )  Freq: 0.15195
1f0 +   lsr R10, R10, (#9 & 0x3f)
1f4 +   adr  R11, 0x00000001071f8000  # Byte Map Base
200     add R0, R11, R10  # ptr
204 +   ldrsbw  R10, [R0] # byte
208 +   cmpw  R10, #2
20c     bne  B24  P=0.001000 C=-1.000000

210     B19: #  out( B3 ) <- in( B28 B18 B17 )  Freq: 0.152102
210 +   ldrsbw  R12, [R19, #16] # byte ! Field: java/lang/AbstractStringBuilder.coder
214     encode_heap_oop R10, R20
218     spill [sp, #4] -> R16 # spill size = 32
21c +   spill [sp, #20] -> R17  # spill size = 32
220 +   b  B3

224     B20: #  out( B16 ) <- in( B14 )  Freq: 0.000152102
224 +   sxtw  R2, R29 # i2l
228 +   add R12, R2, #16
22c +   and  R10, R12, #-8  # int
230 +   add R10, R20, R10 # ptr
234     sub  R11, R11, R12, LSR #3
238     ClearArray R11, R10
260 +   CALL, runtime leaf nofp 0x00000001042567c0 arrayof_jbyte_disjoint_arraycopy
        No JVM State Info
        #
270 +   b  B16

274     B21: #  out( B17 B22 ) <- in( B16 )  Freq: 0.0001521
274 +   ldrw  R11, [R19, #20] # compressed ptr ! Field: java/lang/AbstractStringBuilder.value
278 +   decode_heap_oop R0, R11
27c     cbeq   R0, B17  P=0.500000 C=-1.000000

280     B22: #  out( B35 B23 ) <- in( B21 )  Freq: 7.60501e-05
280 +    --   // R28=Thread::current(), empty
280     ldr  R10, [R28, #40]  # int
284     cbeq   R10, B35  P=0.001000 C=-1.000000

288     B23: #  out( B17 ) <- in( B22 )  Freq: 7.5974e-05
288 +    --   // R28=Thread::current(), empty
288     ldr  R11, [R28, #48]  # ptr
28c +   add R12, R10, #-8
290 +   add R10, R11, R10 # ptr
294     str  R0, [R10, #-8] # ptr
298 +    --   // R28=Thread::current(), empty
298     str  R12, [R28, #40]  # int
29c     b  B17

2a0     B24: #  out( B28 B25 ) <- in( B18 )  Freq: 0.00015195
2a0 +    --   // R28=Thread::current(), empty
2a0     ldr  R10, [R28, #64]  # int
2a4 +    --   // R28=Thread::current(), empty
2a4     ldr  R11, [R28, #72]  # ptr
2a4 +   membar_volatile
  dmb ish
2a8 +   ldrsbw  R12, [R0] # byte
2ac     cbweq   R12, B28  P=0.500000 C=-1.000000

2b0     B25: #  out( B27 B26 ) <- in( B24 )  Freq: 7.5975e-05
2b0 +   storestore (elided)
  strb zr, [R0] # byte
2b4     cbeq   R10, B27  P=0.500000 C=-1.000000

2b8     B26: #  out( B28 ) <- in( B25 )  Freq: 3.79875e-05
2b8 +   add R12, R10, #-8
2bc +   add R10, R11, R10 # ptr
2c0     str  R0, [R10, #-8] # ptr
2c4 +    --   // R28=Thread::current(), empty
2c4     str  R12, [R28, #64]  # int
2c8     b  B28

2cc     B27: #  out( B28 ) <- in( B25 )  Freq: 3.79875e-05
2cc +    --   // R28=Thread::current(), empty
2cc     spill R28 -> R1 # spill size = 64
2d0 +   CALL, runtime leaf 0x0000000102b76b34 write_ref_field_post_entry
        No JVM State Info
        #

2f8     B28: #  out( B19 ) <- in( B27 B26 B24 )  Freq: 0.00015195
2f8     ldrw  R11, [R19, #20] # compressed ptr ! Field: java/lang/AbstractStringBuilder.value
2fc +   decode_heap_oop R10, R11
300     spill R10 -> R20  # spill size = 64
304 +   b  B19

308     B29: #  out( B38 B30 ) <- in( B10 B11 )  Freq: 1.53668e-05
308 +   spill R14 -> [sp, #0] # spill size = 32
30c +   spill R19 -> [sp, #24]  # spill size = 64
310 +   spill R12 -> [sp, #32]  # spill size = 64
310 +   spill R13 -> [sp, #40]  # spill size = 64
314 +   mov  R1, precise [byte (java/lang/Cloneable,java/io/Serializable): :Constant:exact *  # ptr

320     spill R14 -> R2 # spill size = 32
324     call,static 0x00000001042ea000  // ==>  wrapper for: _new_array_nozero_Java
        # java.util.Arrays::copyOf @ bci:15 (line 3540) L[0]=r31_sp + #8 L[1]=r31_sp + #0 L[2]=_
        # java.lang.AbstractStringBuilder::ensureCapacityInternal @ bci:32 (line 322) L[0]=_ L[1]=_ L[2]=_ STK[0]=r31_sp + #24
        # java.lang.AbstractStringBuilder::appendNull @ bci:9 (line 716) L[0]=r31_sp + #24 L[1]=r31_sp + #20 L[2]=_
        # OopMap {[8]=Oop [24]=Oop off=808/0x328}

334     B30: #  out( B13 ) <- in( B29 )  Freq: 1.53665e-05
        # Block is sole successor of call
334 +   spill [sp, #0] -> R14 # spill size = 32
338 +   spill [sp, #24] -> R19  # spill size = 64
33c +   spill R0 -> R20 # spill size = 64
340 +   spill [sp, #32] -> R12  # spill size = 64
344 +   spill [sp, #40] -> R13  # spill size = 64
344 +   b  B13

348     B31: #  out( N462 ) <- in( B4 )  Freq: 1.01327e-06
348 +   mov R1, #-164 # int
34c     spill R19 -> [sp, #0] # spill size = 64
350 +   spill R17 -> [sp, #8] # spill size = 32
354     call,static 0x00000001042d0f80  // ==>  wrapper for: uncommon_trap(reason='speculate_null_check' action='make_not_entrant' debug_id='0')
        # java.lang.AbstractStringBuilder::appendNull @ bci:68 (line 724) L[0]=r31_sp + #0 L[1]=r31_sp + #8 L[2]=_ STK[0]=#Ptr0x00000001221c4140 STK[1]=#null STK[2]=R29 STK[3]=_ STK[4]=#30399761348886638 STK[5]=_
        # OopMap {[0]=Oop off=856/0x358}
364     ShouldNotReachHere

370     B32: #  out( N462 ) <- in( B3 )  Freq: 4.76835e-07
370 +   cmpw  R12, #0
374 +   csincw R29, zr, zr ne # signed, int
378     mov R1, #-187 # int
37c     spill R19 -> [sp, #0] # spill size = 64
380 +   spill R17 -> [sp, #8] # spill size = 32
384 +   spill R13 -> [sp, #16]  # spill size = 64
388     call,static 0x00000001042d0f80  // ==>  wrapper for: uncommon_trap(reason='unstable_if' action='reinterpret' debug_id='0')
        # java.lang.AbstractStringBuilder::appendNull @ bci:21 (line 718) L[0]=r31_sp + #0 L[1]=r31_sp + #8 L[2]=r31_sp + #16 STK[0]=R29
        # OopMap {[0]=Oop [16]=Oop off=908/0x38c}
398     ShouldNotReachHere

3a4     B33: #  out( B16 ) <- in( B13 )  Freq: 1.54122e-07
3a4 +   spill R1 -> R10 # spill size = 64
3a8 +   add R11, R11, #-2
3ac     ClearArray R11, R10
3d4
3d4 +   b  B16

3d8     B34: #  out( N462 ) <- in( B8 B9 )  Freq: 3.04205e-07
3d8 +   mov R1, #-52  # int
3dc     spill R19 -> [sp, #0] # spill size = 64
3e0 +   spill R14 -> [sp, #16]  # spill size = 32
3e4     call,static 0x00000001042d0f80  // ==>  wrapper for: uncommon_trap(reason='intrinsic_or_type_checked_inlining' action='make_not_entrant' debug_id='0')
        # java.util.Arrays::copyOf @ bci:15 (line 3540) L[0]=r31_sp + #8 L[1]=r31_sp + #16 L[2]=_ STK[0]=r31_sp + #16
        # java.lang.AbstractStringBuilder::ensureCapacityInternal @ bci:32 (line 322) L[0]=_ L[1]=_ L[2]=_ STK[0]=r31_sp + #0
        # java.lang.AbstractStringBuilder::appendNull @ bci:9 (line 716) L[0]=r31_sp + #0 L[1]=r31_sp + #20 L[2]=_
        # OopMap {[0]=Oop [8]=Oop off=1000/0x3e8}
3f4     ShouldNotReachHere

400     B35: #  out( B17 ) <- in( B22 )  Freq: 7.60491e-08
400 +    --   // R28=Thread::current(), empty
400     spill R28 -> R1 # spill size = 64
404 +   CALL, runtime leaf 0x0000000102b768a8 write_ref_field_pre_entry
        No JVM State Info
        #
42c +   b  B17

430     B36: #  out( N462 ) <- in( B7 )  Freq: 7.25281e-08
430 +   mov R1, #-187 # int
434     spill R19 -> [sp, #0] # spill size = 64
438 +   spill R11 -> [sp, #16]  # spill size = 32
43c +   spill R14 -> [sp, #24]  # spill size = 32
440     call,static 0x00000001042d0f80  // ==>  wrapper for: uncommon_trap(reason='unstable_if' action='reinterpret' debug_id='0')
        # java.util.Arrays::copyOf @ bci:3 (line 3537) L[0]=r31_sp + #8 L[1]=_ L[2]=_ STK[0]=r31_sp + #24 STK[1]=r31_sp + #16
        # java.lang.AbstractStringBuilder::ensureCapacityInternal @ bci:32 (line 322) L[0]=_ L[1]=_ L[2]=_ STK[0]=r31_sp + #0
        # java.lang.AbstractStringBuilder::appendNull @ bci:9 (line 716) L[0]=r31_sp + #0 L[1]=r31_sp + #20 L[2]=_
        # OopMap {[0]=Oop [8]=Oop off=1092/0x444}
450     ShouldNotReachHere

45c     B37: #  out( N462 ) <- in( B1 )  Freq: 1.01328e-06
45c +   mov R1, #-10  # int
460     call,static 0x00000001042d0f80  // ==>  wrapper for: uncommon_trap(reason='null_check' action='maybe_recompile' debug_id='0')
        # java.lang.AbstractStringBuilder::ensureCapacityInternal @ bci:4 (line 320) L[0]=_ L[1]=_ L[2]=_ STK[0]=#null
        # java.lang.AbstractStringBuilder::appendNull @ bci:9 (line 716) L[0]=_ L[1]=_ L[2]=_
        # OopMap {off=1124/0x464}
470     ShouldNotReachHere

47c     B38: #  out( B40 ) <- in( B29 )  Freq: 1.53668e-10
47c      --   // exception oop; no code emitted
47c +   spill R0 -> R1  # spill size = 64
480 +   b  B40

484     B39: #  out( B40 ) <- in( B6 )  Freq: 1.52106e-06
484      --   // exception oop; no code emitted
484 +   spill R0 -> R1  # spill size = 64

488     B40: #  out( N462 ) <- in( B39 B38 )  Freq: 1.52121e-06
488     # pop frame 80
  ldp  lr, rfp, [sp,#64]
  add  sp, sp, #80

490 +   b rethrow_stub

--------------------------------------------------------------------------------
----------------------------------- Assembly -----------------------------------

Compiled method (c2) 628   37             java.lang.AbstractStringBuilder::appendNull (80 bytes)
 total in heap  [0x000000010431da08,0x000000010431e160] = 1880
 relocation     [0x000000010431daf0,0x000000010431db98] = 168
 main code      [0x000000010431dbc0,0x000000010431e088] = 1224
 stub code      [0x000000010431e088,0x000000010431e128] = 160
 oops           [0x000000010431e128,0x000000010431e130] = 8
 metadata       [0x000000010431e130,0x000000010431e160] = 48
 immutable data [0x000000014204f610,0x000000014204fa98] = 1160
 dependencies   [0x000000014204f610,0x000000014204f620] = 16
 nul chk table  [0x000000014204f620,0x000000014204f630] = 16
 handler table  [0x000000014204f630,0x000000014204f660] = 48
 scopes pcs     [0x000000014204f660,0x000000014204f930] = 720
 scopes data    [0x000000014204f930,0x000000014204fa98] = 360

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Instructions begin]
 ;; N462: # out( B1 ) <- BLOCK HEAD IS JUNK  Freq: 1
  0x000000010431dbc0:   nop
[Entry Point]
  # {method} {0x00000001130dc938} 'appendNull' '()Ljava/lang/AbstractStringBuilder;' in 'java/lang/AbstractStringBuilder'
  #           [sp+0x50]  (sp of caller)
  0x000000010431dbc4:   ldr w8, [x1, #8]
  0x000000010431dbc8:   ldr w10, [x9, #8]
  0x000000010431dbcc:   cmp w8, w10
  0x000000010431dbd0:   b.eq  0x000000010431dbe0  // b.none
  0x000000010431dbd4:   adrp  x8, 0x00000001042c9000      ;   {runtime_call ic_miss_stub}
  0x000000010431dbd8:   add x8, x8, #0xe80
  0x000000010431dbdc:   br  x8
[Verified Entry Point]
 ;; B1: # out( B37 B2 ) <- BLOCK HEAD IS JUNK  Freq: 1
  0x000000010431dbe0:   nop
  0x000000010431dbe4:   sub x9, sp, #0x1c, lsl #12
  0x000000010431dbe8:   str xzr, [x9]
  0x000000010431dbec:   sub sp, sp, #0x50
  0x000000010431dbf0:   stp x29, x30, [sp, #64]
  0x000000010431dbf4:   ldrb  w8, [x28, #1200]
  0x000000010431dbf8:   cbz x8, 0x000000010431dc10
 ;; 0x102DAB164
  0x000000010431dbfc:   mov x8, #0xb164                 // #45412
                                                            ;   {external_word}
  0x000000010431dc00:   movk  x8, #0x2da, lsl #16
  0x000000010431dc04:   movk  x8, #0x1, lsl #32
  0x000000010431dc08:   mov x0, x28
  0x000000010431dc0c:   blr x8
  0x000000010431dc10:   ldr w8, 0x000000010431e084
  0x000000010431dc14:   ldr w9, [x28, #32]
  0x000000010431dc18:   cmp x8, x9
  0x000000010431dc1c:   b.ne  0x000000010431e070  // b.any;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
  0x000000010431dc20:   ldr w10, [x1, #20]
  0x000000010431dc24:   mov x19, x1
  0x000000010431dc28:   lsl x14, x10, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@1 (line 320)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dc2c:   ldr w15, [x14, #12]             ; implicit exception: dispatches to 0x000000010431e01c
                                                            ;*arraylength {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B2: # out( B6 B3 ) <- in( B1 )  Freq: 0.999999
  0x000000010431dc30:   ldrsb w12, [x1, #16]              ;*getfield coder {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@6 (line 320)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dc34:   ldr w17, [x1, #12]              ;*getfield count {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@1 (line 715)
  0x000000010431dc38:   asr w11, w15, w12
  0x000000010431dc3c:   sub w13, w17, w11
  0x000000010431dc40:   add w11, w13, #0x4
  0x000000010431dc44:   add w16, w17, #0x4              ;*iadd {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@8 (line 716)
  0x000000010431dc48:   cmp w11, #0x0
  0x000000010431dc4c:   b.gt  0x000000010431dc9c
 ;; B3: # out( B32 B4 ) <- in( B19 B2 )  Freq: 0.999996
  0x000000010431dc50:   lsl w13, w17, #1
  0x000000010431dc54:   add w11, w13, #0x10
  0x000000010431dc58:   lsl x13, x10, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 717)
  0x000000010431dc5c:   cbz w12, 0x000000010431df30     ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@21 (line 718)
 ;; B4: # out( B31 B5 ) <- in( B3 )  Freq: 0.999995
  0x000000010431dc60:   sxtw  x29, w11                    ;*i2l {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@64 (line 724)
  0x000000010431dc64:   cbz x13, 0x000000010431df08
 ;; B5: # out( N462 ) <- in( B4 )  Freq: 0.999994
 ;; 0x6C006C0075006E
  0x000000010431dc68:   mov x10, #0x6e                    // #110
  0x000000010431dc6c:   movk  x10, #0x75, lsl #16
  0x000000010431dc70:   movk  x10, #0x6c, lsl #32
  0x000000010431dc74:   movk  x10, #0x6c, lsl #48
  0x000000010431dc78:   str x10, [x13, x29]             ;*invokevirtual putLong {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@68 (line 724)
  0x000000010431dc7c:   str w16, [x19, #12]             ;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
  0x000000010431dc80:   mov x0, x19
  0x000000010431dc84:   ldp x29, x30, [sp, #64]
  0x000000010431dc88:   add sp, sp, #0x50
  0x000000010431dc8c:   ldr x8, [x28, #1168]            ;   {poll_return}
  0x000000010431dc90:   cmp sp, x8
  0x000000010431dc94:   b.hi  0x000000010431e05c  // b.pmore
  0x000000010431dc98:   ret
 ;; B6: # out( B39 B7 ) <- in( B2 )  Freq: 0.152106
 ;; merged str pair
  0x000000010431dc9c:   stp w15, w16, [sp]
  0x000000010431dca0:   str x14, [sp, #8]
  0x000000010431dca4:   str w17, [sp, #20]
  0x000000010431dca8:   mov x29, x1
  0x000000010431dcac:   mov w2, w16
  0x000000010431dcb0:   bl  0x00000001042ca180          ; ImmutableOopMap {rfp=Oop [8]=Oop }
                                                            ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
                                                            ;   {optimized virtual_call}
  0x000000010431dcb4:   nop                                 ;   {other}
  0x000000010431dcb8:   movk  xzr, #0x2ac
  0x000000010431dcbc:   movk  xzr, #0x0                   ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B7: # out( B36 B8 ) <- in( B6 )  Freq: 0.152102
  0x000000010431dcc0:   mov x19, x29
  0x000000010431dcc4:   ldrsb w10, [x19, #16]
  0x000000010431dcc8:   lsl w14, w0, w10                ;*ishl {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@31 (line 323)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dccc:   ldr w11, [sp]
  0x000000010431dcd0:   cmp w11, w14
  0x000000010431dcd4:   csel  w29, w11, w14, lt  // lt = tstop;*invokestatic min {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@25 (line 3542)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dcd8:   cmp w14, w11
  0x000000010431dcdc:   b.eq  0x000000010431dff0  // b.none;*if_icmpne {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B8: # out( B34 B9 ) <- in( B7 )  Freq: 0.152102
  0x000000010431dce0:   mov w12, w14
 ;; 0x17
  0x000000010431dce4:   mov x10, #0x17                    // #23
  0x000000010431dce8:   add x12, x10, w12, sxtw         ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dcec:   cmp w11, w29
  0x000000010431dcf0:   b.cc  0x000000010431df98  // b.lo, b.ul, b.last
 ;; B9: # out( B34 B10 ) <- in( B8 )  Freq: 0.152102
  0x000000010431dcf4:   cmp w14, w29
  0x000000010431dcf8:   b.cc  0x000000010431df98  // b.lo, b.ul, b.last
                                                            ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@28 (line 3541)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B10: #  out( B29 B11 ) <- in( B9 )  Freq: 0.152102
  0x000000010431dcfc:   and x13, x12, #0xfffffffffffffff8;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dd00:   cmp w14, #0x100, lsl #12
  0x000000010431dd04:   b.hi  0x000000010431dec8  // b.pmore
 ;; B11: #  out( B29 B12 ) <- in( B10 )  Freq: 0.152102
  0x000000010431dd08:   ldr x20, [x28, #456]
  0x000000010431dd0c:   ldr x11, [x28, #472]
  0x000000010431dd10:   add x10, x20, x13
  0x000000010431dd14:   cmp x10, x11
  0x000000010431dd18:   b.cs  0x000000010431dec8  // b.hs, b.nlast
                                                            ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B12: #  out( B13 ) <- in( B11 )  Freq: 0.152087
 ;; 0x1
  0x000000010431dd1c:   orr x11, xzr, #0x1
  0x000000010431dd20:   str x10, [x28, #456]
  0x000000010431dd24:   str x11, [x20]
  0x000000010431dd28:   mov x11, #0x40000                 // #262144
                                                            ;   {metadata({type array byte})}
  0x000000010431dd2c:   movk  x11, #0xa50
  0x000000010431dd30:   prfm  pstl1keep, [x10, #384]
  0x000000010431dd34:   str w11, [x20, #8]
  0x000000010431dd38:   prfm  pstl1keep, [x10, #512]
  0x000000010431dd3c:   str w14, [x20, #12]
  0x000000010431dd40:   prfm  pstl1keep, [x10, #640]      ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B13: #  out( B33 B14 ) <- in( B30 B12 )  Freq: 0.152102
  0x000000010431dd44:   lsr x11, x12, #3
  0x000000010431dd48:   add x1, x20, #0x10
  0x000000010431dd4c:   cbnz  x20, 0x000000010431dd5c
 ;; null oop passed to encode_heap_oop_not_null2
  0x000000010431dd50:   dcps1 #0xdeae
  0x000000010431dd54:   .inst 0x039d6f55 ; undefined
  0x000000010431dd58:   udf #1
  0x000000010431dd5c:   lsr x21, x20, #3
  0x000000010431dd60:   cbz w29, 0x000000010431df64
 ;; B14: #  out( B20 B15 ) <- in( B13 )  Freq: 0.152102
  0x000000010431dd64:   ldr x10, [sp, #8]
  0x000000010431dd68:   add x0, x10, #0x10
  0x000000010431dd6c:   cmp w29, w14
  0x000000010431dd70:   b.lt  0x000000010431dde4  // b.tstop
 ;; B15: #  out( B16 ) <- in( B14 )  Freq: 0.15195
  0x000000010431dd74:   sub x10, x13, #0x10
  0x000000010431dd78:   lsr x2, x10, #3
  0x000000010431dd7c:   bl  Stub::arrayof_jlong_disjoint_arraycopy
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010431dd80:   nop                                 ;   {other}
  0x000000010431dd84:   movk  xzr, #0x0
  0x000000010431dd88:   movk  xzr, #0x0
 ;; B16: #  out( B21 B17 ) <- in( B20 B15 B33 )  Freq: 0.152102
  0x000000010431dd8c:   dmb ishst
  0x000000010431dd90:   ldrsb w10, [x28, #56]
  0x000000010431dd94:   cbnz  w10, 0x000000010431de34
 ;; B17: #  out( B19 B18 ) <- in( B35 B23 B21 B16 )  Freq: 0.152102
  0x000000010431dd98:   mov x10, x19
  0x000000010431dd9c:   mov x11, x20
  0x000000010431dda0:   eor x11, x11, x10
  0x000000010431dda4:   lsr x11, x11, #23
  0x000000010431dda8:   str w21, [x19, #20]
  0x000000010431ddac:   cbz x11, 0x000000010431ddd0
 ;; B18: #  out( B24 B19 ) <- in( B17 )  Freq: 0.15195
  0x000000010431ddb0:   lsr x10, x10, #9
 ;; 0x1071F8000
  0x000000010431ddb4:   mov x11, #0x8000                  // #32768
  0x000000010431ddb8:   movk  x11, #0x71f, lsl #16
  0x000000010431ddbc:   movk  x11, #0x1, lsl #32
  0x000000010431ddc0:   add x0, x11, x10
  0x000000010431ddc4:   ldrsb w10, [x0]
  0x000000010431ddc8:   cmp w10, #0x2
  0x000000010431ddcc:   b.ne  0x000000010431de60  // b.any;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 717)
 ;; B19: #  out( B3 ) <- in( B28 B18 B17 )  Freq: 0.152102
  0x000000010431ddd0:   ldrsb w12, [x19, #16]             ;*getfield coder {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::isLatin1@7 (line 1795)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 718)
  0x000000010431ddd4:   lsr x10, x20, #3
  0x000000010431ddd8:   ldr w16, [sp, #4]
  0x000000010431dddc:   ldr w17, [sp, #20]
  0x000000010431dde0:   b 0x000000010431dc50
 ;; B20: #  out( B16 ) <- in( B14 )  Freq: 0.000152102
  0x000000010431dde4:   sxtw  x2, w29
  0x000000010431dde8:   add x12, x2, #0x10
  0x000000010431ddec:   and x10, x12, #0xfffffffffffffff8
  0x000000010431ddf0:   add x10, x20, x10
  0x000000010431ddf4:   sub x11, x11, x12, lsr #3
 ;; zero_words {
  0x000000010431ddf8:   subs  x8, x11, #0x8
  0x000000010431ddfc:   b.cc  0x000000010431de04  // b.lo, b.ul, b.last
  0x000000010431de00:   bl  Stub::zero_blocks           ;   {runtime_call StubRoutines (final stubs)}
  0x000000010431de04:   tbz w11, #2, 0x000000010431de10
  0x000000010431de08:   stp xzr, xzr, [x10], #16
  0x000000010431de0c:   stp xzr, xzr, [x10], #16
  0x000000010431de10:   tbz w11, #1, 0x000000010431de18
  0x000000010431de14:   stp xzr, xzr, [x10], #16
  0x000000010431de18:   tbz w11, #0, 0x000000010431de20
  0x000000010431de1c:   str xzr, [x10]
 ;; } zero_words
  0x000000010431de20:   bl  Stub::arrayof_jbyte_disjoint_arraycopy
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010431de24:   nop                                 ;   {other}
  0x000000010431de28:   movk  xzr, #0x0
  0x000000010431de2c:   movk  xzr, #0x0
  0x000000010431de30:   b 0x000000010431dd8c
 ;; B21: #  out( B17 B22 ) <- in( B16 )  Freq: 0.0001521
  0x000000010431de34:   ldr w11, [x19, #20]
  0x000000010431de38:   lsl x0, x11, #3
  0x000000010431de3c:   cbz x0, 0x000000010431dd98
 ;; B22: #  out( B35 B23 ) <- in( B21 )  Freq: 7.60501e-05
  0x000000010431de40:   ldr x10, [x28, #40]
  0x000000010431de44:   cbz x10, 0x000000010431dfc0
 ;; B23: #  out( B17 ) <- in( B22 )  Freq: 7.5974e-05
  0x000000010431de48:   ldr x11, [x28, #48]
  0x000000010431de4c:   sub x12, x10, #0x8
  0x000000010431de50:   add x10, x11, x10
  0x000000010431de54:   stur  x0, [x10, #-8]
  0x000000010431de58:   str x12, [x28, #40]
  0x000000010431de5c:   b 0x000000010431dd98
 ;; B24: #  out( B28 B25 ) <- in( B18 )  Freq: 0.00015195
 ;; merged ldr pair
  0x000000010431de60:   ldp x10, x11, [x28, #64]
 ;; membar_volatile
  0x000000010431de64:   dmb ish
  0x000000010431de68:   ldrsb w12, [x0]
  0x000000010431de6c:   cbz w12, 0x000000010431deb8
 ;; B25: #  out( B27 B26 ) <- in( B24 )  Freq: 7.5975e-05
  0x000000010431de70:   strb  wzr, [x0]
  0x000000010431de74:   cbz x10, 0x000000010431de8c
 ;; B26: #  out( B28 ) <- in( B25 )  Freq: 3.79875e-05
  0x000000010431de78:   sub x12, x10, #0x8
  0x000000010431de7c:   add x10, x11, x10
  0x000000010431de80:   stur  x0, [x10, #-8]
  0x000000010431de84:   str x12, [x28, #64]
  0x000000010431de88:   b 0x000000010431deb8
 ;; B27: #  out( B28 ) <- in( B25 )  Freq: 3.79875e-05
  0x000000010431de8c:   mov x1, x28
  0x000000010431de90:   adr x9, 0x000000010431dea8
 ;; 0x102B76B34
  0x000000010431de94:   mov x8, #0x6b34                 // #27444
                                                            ;   {runtime_call G1BarrierSetRuntime::write_ref_field_post_entry(unsigned char volatile*, JavaThread*)}
  0x000000010431de98:   movk  x8, #0x2b7, lsl #16
  0x000000010431de9c:   movk  x8, #0x1, lsl #32
  0x000000010431dea0:   stp xzr, x9, [sp, #-16]!
  0x000000010431dea4:   blr x8
  0x000000010431dea8:   nop                                 ;   {other}
  0x000000010431deac:   movk  xzr, #0x0
  0x000000010431deb0:   movk  xzr, #0x0
  0x000000010431deb4:   add sp, sp, #0x10               ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B28: #  out( B19 ) <- in( B27 B26 B24 )  Freq: 0.00015195
  0x000000010431deb8:   ldr w11, [x19, #20]
  0x000000010431debc:   lsl x10, x11, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 717)
  0x000000010431dec0:   mov x20, x10
  0x000000010431dec4:   b 0x000000010431ddd0
 ;; B29: #  out( B38 B30 ) <- in( B10 B11 )  Freq: 1.53668e-05
  0x000000010431dec8:   str w14, [sp]
 ;; merged str pair
  0x000000010431decc:   stp x19, x12, [sp, #24]
  0x000000010431ded0:   str x13, [sp, #40]
 ;; 0x3FF00040A50
  0x000000010431ded4:   mov x1, #0xa50                  // #2640
                                                            ;   {metadata({type array byte})}
  0x000000010431ded8:   movk  x1, #0x4, lsl #16
  0x000000010431dedc:   movk  x1, #0x3ff, lsl #32
  0x000000010431dee0:   mov w2, w14
  0x000000010431dee4:   bl  0x00000001042ea000          ; ImmutableOopMap {[8]=Oop [24]=Oop }
                                                            ;*newarray {reexecute=0 rethrow=0 return_oop=1}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
                                                            ;   {runtime_call _new_array_nozero_Java}
  0x000000010431dee8:   nop                                 ;   {other}
  0x000000010431deec:   movk  xzr, #0x4e0
  0x000000010431def0:   movk  xzr, #0x100                 ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B30: #  out( B13 ) <- in( B29 )  Freq: 1.53665e-05
  0x000000010431def4:   ldr w14, [sp]
  0x000000010431def8:   ldr x19, [sp, #24]
  0x000000010431defc:   mov x20, x0
 ;; merged ldr pair
  0x000000010431df00:   ldp x12, x13, [sp, #32]
  0x000000010431df04:   b 0x000000010431dd44
 ;; B31: #  out( N462 ) <- in( B4 )  Freq: 1.01327e-06
 ;; 0xFFFFFF5C
  0x000000010431df08:   mov w1, #0xffffff5c             // #-164
  0x000000010431df0c:   str x19, [sp]
  0x000000010431df10:   str w17, [sp, #8]
  0x000000010431df14:   bl  0x00000001042d0f80          ; ImmutableOopMap {[0]=Oop }
                                                            ;*invokevirtual putLong {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@68 (line 724)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010431df18:   nop                                 ;   {other}
  0x000000010431df1c:   movk  xzr, #0x510
  0x000000010431df20:   movk  xzr, #0x200
 ;; uncommon trap returned which should never happen
  0x000000010431df24:   dcps1 #0xdeae
  0x000000010431df28:   .inst 0x0395ffc2 ; undefined
  0x000000010431df2c:   udf #1                          ;*invokevirtual putLong {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@68 (line 724)
 ;; B32: #  out( N462 ) <- in( B3 )  Freq: 4.76835e-07
  0x000000010431df30:   cmp w12, #0x0                   ;*invokevirtual isLatin1 {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 718)
  0x000000010431df34:   cset  w29, eq  // eq = none       ;*ireturn {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::isLatin1@18 (line 1795)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 718)
 ;; 0xFFFFFF45
  0x000000010431df38:   mov w1, #0xffffff45             // #-187
  0x000000010431df3c:   str x19, [sp]
  0x000000010431df40:   str w17, [sp, #8]
  0x000000010431df44:   str x13, [sp, #16]
  0x000000010431df48:   bl  0x00000001042d0f80          ; ImmutableOopMap {[0]=Oop [16]=Oop }
                                                            ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.lang.AbstractStringBuilder::appendNull@21 (line 718)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010431df4c:   nop                                 ;   {other}
  0x000000010431df50:   movk  xzr, #0x544
  0x000000010431df54:   movk  xzr, #0x300
 ;; uncommon trap returned which should never happen
  0x000000010431df58:   dcps1 #0xdeae
  0x000000010431df5c:   .inst 0x0395ffc2 ; undefined
  0x000000010431df60:   udf #1                          ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@21 (line 718)
 ;; B33: #  out( B16 ) <- in( B13 )  Freq: 1.54122e-07
  0x000000010431df64:   mov x10, x1
  0x000000010431df68:   sub x11, x11, #0x2
 ;; zero_words {
  0x000000010431df6c:   subs  x8, x11, #0x8
  0x000000010431df70:   b.cc  0x000000010431df78  // b.lo, b.ul, b.last
  0x000000010431df74:   bl  Stub::zero_blocks           ;   {runtime_call StubRoutines (final stubs)}
  0x000000010431df78:   tbz w11, #2, 0x000000010431df84
  0x000000010431df7c:   stp xzr, xzr, [x10], #16
  0x000000010431df80:   stp xzr, xzr, [x10], #16
  0x000000010431df84:   tbz w11, #1, 0x000000010431df8c
  0x000000010431df88:   stp xzr, xzr, [x10], #16
  0x000000010431df8c:   tbz w11, #0, 0x000000010431df94
  0x000000010431df90:   str xzr, [x10]
 ;; } zero_words
  0x000000010431df94:   b 0x000000010431dd8c          ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@28 (line 3541)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B34: #  out( N462 ) <- in( B8 B9 )  Freq: 3.04205e-07
 ;; 0xFFFFFFCC
  0x000000010431df98:   mov w1, #0xffffffcc             // #-52
  0x000000010431df9c:   str x19, [sp]
  0x000000010431dfa0:   str w14, [sp, #16]
  0x000000010431dfa4:   bl  0x00000001042d0f80          ; ImmutableOopMap {[0]=Oop [8]=Oop }
                                                            ;*newarray {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010431dfa8:   nop                                 ;   {other}
  0x000000010431dfac:   movk  xzr, #0x5a0
  0x000000010431dfb0:   movk  xzr, #0x400
 ;; uncommon trap returned which should never happen
  0x000000010431dfb4:   dcps1 #0xdeae
  0x000000010431dfb8:   .inst 0x0395ffc2 ; undefined
  0x000000010431dfbc:   udf #1
 ;; B35: #  out( B17 ) <- in( B22 )  Freq: 7.60491e-08
  0x000000010431dfc0:   mov x1, x28
  0x000000010431dfc4:   adr x9, 0x000000010431dfdc
 ;; 0x102B768A8
  0x000000010431dfc8:   mov x8, #0x68a8                 // #26792
                                                            ;   {runtime_call G1BarrierSetRuntime::write_ref_field_pre_entry(oopDesc*, JavaThread*)}
  0x000000010431dfcc:   movk  x8, #0x2b7, lsl #16
  0x000000010431dfd0:   movk  x8, #0x1, lsl #32
  0x000000010431dfd4:   stp xzr, x9, [sp, #-16]!
  0x000000010431dfd8:   blr x8
  0x000000010431dfdc:   nop                                 ;   {other}
  0x000000010431dfe0:   movk  xzr, #0x0
  0x000000010431dfe4:   movk  xzr, #0x0
  0x000000010431dfe8:   add sp, sp, #0x10               ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
  0x000000010431dfec:   b 0x000000010431dd98
 ;; B36: #  out( N462 ) <- in( B7 )  Freq: 7.25281e-08
 ;; 0xFFFFFF45
  0x000000010431dff0:   mov w1, #0xffffff45             // #-187
  0x000000010431dff4:   str x19, [sp]
  0x000000010431dff8:   str w11, [sp, #16]
  0x000000010431dffc:   str w14, [sp, #24]
  0x000000010431e000:   bl  0x00000001042d0f80          ; ImmutableOopMap {[0]=Oop [8]=Oop }
                                                            ;*if_icmpne {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010431e004:   nop                                 ;   {other}
  0x000000010431e008:   movk  xzr, #0x5fc
  0x000000010431e00c:   movk  xzr, #0x500
 ;; uncommon trap returned which should never happen
  0x000000010431e010:   dcps1 #0xdeae
  0x000000010431e014:   .inst 0x0395ffc2 ; undefined
  0x000000010431e018:   udf #1                          ;*if_icmpne {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B37: #  out( N462 ) <- in( B1 )  Freq: 1.01328e-06
 ;; 0xFFFFFFF6
  0x000000010431e01c:   mov w1, #0xfffffff6             // #-10
  0x000000010431e020:   bl  0x00000001042d0f80          ; ImmutableOopMap {}
                                                            ;*arraylength {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010431e024:   nop                                 ;   {other}
  0x000000010431e028:   movk  xzr, #0x61c
  0x000000010431e02c:   movk  xzr, #0x600
 ;; uncommon trap returned which should never happen
  0x000000010431e030:   dcps1 #0xdeae
  0x000000010431e034:   .inst 0x0395ffc2 ; undefined
  0x000000010431e038:   udf #1                          ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B38: #  out( B40 ) <- in( B29 )  Freq: 1.53668e-10
  0x000000010431e03c:   mov x1, x0
  0x000000010431e040:   b 0x000000010431e048          ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B39: #  out( B40 ) <- in( B6 )  Freq: 1.52106e-06
  0x000000010431e044:   mov x1, x0                      ;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@-1 (line 320)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 716)
 ;; B40: #  out( N462 ) <- in( B39 B38 )  Freq: 1.52121e-06
  0x000000010431e048:   ldp x29, x30, [sp, #64]
  0x000000010431e04c:   add sp, sp, #0x50
  0x000000010431e050:   adrp  x8, 0x00000001042f0000      ;   {runtime_call _rethrow_Java}
  0x000000010431e054:   add x8, x8, #0xb80
  0x000000010431e058:   br  x8                          ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 717)
  0x000000010431e05c:   adr x8, 0x000000010431dc8c      ;   {internal_word}
  0x000000010431e060:   str x8, [x28, #1192]
  0x000000010431e064:   adrp  x8, 0x00000001042d0000      ;   {runtime_call SafepointBlob}
  0x000000010431e068:   add x8, x8, #0x900
  0x000000010431e06c:   br  x8
 ;; 0x104258940
  0x000000010431e070:   mov x8, #0x8940                 // #35136
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010431e074:   movk  x8, #0x425, lsl #16
  0x000000010431e078:   movk  x8, #0x1, lsl #32
  0x000000010431e07c:   blr x8
  0x000000010431e080:   b 0x000000010431dc20
  0x000000010431e084:   udf #1                          ;   {other}
[Stub Code]
  0x000000010431e088:   ldr x8, 0x000000010431e090      ;   {no_reloc}
  0x000000010431e08c:   br  x8
  0x000000010431e090:   adr z0.d, [z12.d, z12.d, sxtw]
  0x000000010431e094:   udf #1
  0x000000010431e098:   isb                                 ;   {static_stub}
  0x000000010431e09c:   mov x12, #0x0                     // #0
                                                            ;   {metadata(nullptr)}
  0x000000010431e0a0:   movk  x12, #0x0, lsl #16
  0x000000010431e0a4:   movk  x12, #0x0, lsl #32
  0x000000010431e0a8:   mov x8, #0x0                    // #0
  0x000000010431e0ac:   movk  x8, #0x0, lsl #16
  0x000000010431e0b0:   movk  x8, #0x0, lsl #32
  0x000000010431e0b4:   br  x8
  0x000000010431e0b8:   ldr x8, 0x000000010431e0c0      ;   {trampoline_stub}
  0x000000010431e0bc:   br  x8
  0x000000010431e0c0:   sqrdmulh  z0.b, z4.b, z5.b
  0x000000010431e0c4:   udf #1
  0x000000010431e0c8:   ldr x8, 0x000000010431e0d0      ;   {trampoline_stub}
  0x000000010431e0cc:   br  x8
  0x000000010431e0d0:   pmul  z0.b, z0.b, z5.b
  0x000000010431e0d4:   udf #1
  0x000000010431e0d8:   ldr x8, 0x000000010431e0e0      ;   {trampoline_stub}
  0x000000010431e0dc:   br  x8
  0x000000010431e0e0:   pmul  z0.b, z30.b, z5.b
  0x000000010431e0e4:   udf #1
  0x000000010431e0e8:   ldr x8, 0x000000010431e0f0      ;   {trampoline_stub}
  0x000000010431e0ec:   br  x8
  0x000000010431e0f0:   adr z0.d, [z0.d, z14.d, sxtw]
  0x000000010431e0f4:   udf #1
  0x000000010431e0f8:   ldr x8, 0x000000010431e100      ;   {trampoline_stub}
  0x000000010431e0fc:   br  x8
  0x000000010431e100:   .inst 0x042d0f80 ; undefined
  0x000000010431e104:   udf #1
[Exception Handler]
  0x000000010431e108:   adrp  x8, 0x0000000104215000      ;   {runtime_call ExceptionBlob}
  0x000000010431e10c:   add x8, x8, #0x200
  0x000000010431e110:   br  x8
[Deopt Handler Code]
  0x000000010431e114:   adr x30, 0x000000010431e114
  0x000000010431e118:   adrp  x8, 0x00000001042d0000      ;   {runtime_call DeoptimizationBlob}
  0x000000010431e11c:   add x8, x8, #0xc00
  0x000000010431e120:   br  x8
  0x000000010431e124:   udf #0
--------------------------------------------------------------------------------
[/Disassembly]
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Oops:
  0x000000010431e128:   0x000000043f80fbe0 a 'jdk/internal/misc/Unsafe'{0x000000043f80fbe0}
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Metadata:
  0x000000010431e130:   0x00000001130dc938 {method} {0x00000001130dc938} 'appendNull' '()Ljava/lang/AbstractStringBuilder;' in 'java/lang/AbstractStringBuilder'
  0x000000010431e138:   0x00000001130db6a8 {method} {0x00000001130db6a8} 'ensureCapacityInternal' '(I)V' in 'java/lang/AbstractStringBuilder'
  0x000000010431e140:   0x0000000113212af0 {method} {0x0000000113212af0} 'copyOf' '([BI)[B' in 'java/util/Arrays'
  0x000000010431e148:   0x000003ff00040a50 {type array byte}
  0x000000010431e150:   0x00000001130df510 {method} {0x00000001130df510} 'isLatin1' '()Z' in 'java/lang/AbstractStringBuilder'
  0x000000010431e158:   0x0000000000000000
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
pc-bytecode offsets:
PcDesc(pc=0x000000010431dbbf offset=ffffffff bits=0):
PcDesc(pc=0x000000010431dc20 offset=60 bits=0):
   java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
PcDesc(pc=0x000000010431dc2c offset=6c bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@1 (line 320)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dc30 offset=70 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dc34 offset=74 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@6 (line 320)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dc38 offset=78 bits=0):
   java.lang.AbstractStringBuilder::appendNull@1 (line 715)
PcDesc(pc=0x000000010431dc48 offset=88 bits=0):
   java.lang.AbstractStringBuilder::appendNull@8 (line 716)
PcDesc(pc=0x000000010431dc5c offset=9c bits=0):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
PcDesc(pc=0x000000010431dc60 offset=a0 bits=0):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)
PcDesc(pc=0x000000010431dc64 offset=a4 bits=0):
   java.lang.AbstractStringBuilder::appendNull@64 (line 724)
PcDesc(pc=0x000000010431dc7c offset=bc bits=0):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
PcDesc(pc=0x000000010431dc80 offset=c0 bits=0):
   java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
PcDesc(pc=0x000000010431dcb4 offset=f4 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
   Locals
    - l0: reg rfp [58],oop
    - l1: empty
    - l2: empty
   Expression stack
    - @0: reg rfp [58],oop
    - @1: stack[8],oop
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: reg rfp [58],oop
    - l1: stack[20]
    - l2: empty
PcDesc(pc=0x000000010431dcc0 offset=100 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dccc offset=10c bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@31 (line 323)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dcd8 offset=118 bits=0):
   java.util.Arrays::copyOf@25 (line 3542)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dce0 offset=120 bits=0):
   java.util.Arrays::copyOf@3 (line 3537)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dcec offset=12c bits=0):
   java.util.Arrays::copyOf@15 (line 3540)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dcfc offset=13c bits=0):
   java.util.Arrays::copyOf@28 (line 3541)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dd00 offset=140 bits=0):
   java.util.Arrays::copyOf@15 (line 3540)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dd1c offset=15c bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dd44 offset=184 bits=0):
   java.util.Arrays::copyOf@15 (line 3540)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431ddd0 offset=210 bits=0):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
PcDesc(pc=0x000000010431ddd4 offset=214 bits=0):
   java.lang.AbstractStringBuilder::isLatin1@7 (line 1795)
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
PcDesc(pc=0x000000010431deb8 offset=2f8 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dec0 offset=300 bits=0):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
PcDesc(pc=0x000000010431dee8 offset=328 bits=4):
   java.util.Arrays::copyOf@15 (line 3540)
   Locals
    - l0: stack[8],oop
    - l1: stack[0]
    - l2: empty
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[24],oop
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[24],oop
    - l1: stack[20]
    - l2: empty
PcDesc(pc=0x000000010431def4 offset=334 bits=0):
   java.util.Arrays::copyOf@15 (line 3540)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431df18 offset=358 bits=0):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
   Locals
    - l0: stack[0],oop
    - l1: stack[8]
    - l2: empty
   Expression stack
    - @0: a 'jdk/internal/misc/Unsafe'{0x000000043f80fbe0}
    - @1: nullptr
    - @2: 0
    - @3: reg rfp [58],long
    - @4: 0
    - @5: 30399761348886638
PcDesc(pc=0x000000010431df30 offset=370 bits=0):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
PcDesc(pc=0x000000010431df34 offset=374 bits=0):
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
PcDesc(pc=0x000000010431df38 offset=378 bits=0):
   java.lang.AbstractStringBuilder::isLatin1@18 (line 1795)
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
PcDesc(pc=0x000000010431df4c offset=38c bits=1):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)  reexecute=true
   Locals
    - l0: stack[0],oop
    - l1: stack[8]
    - l2: stack[16],oop
   Expression stack
    - @0: reg rfp [58],int
PcDesc(pc=0x000000010431df64 offset=3a4 bits=0):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)
PcDesc(pc=0x000000010431df98 offset=3d8 bits=0):
   java.util.Arrays::copyOf@28 (line 3541)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431dfa8 offset=3e8 bits=1):
   java.util.Arrays::copyOf@15 (line 3540)  reexecute=true
   Locals
    - l0: stack[8],oop
    - l1: stack[16]
    - l2: empty
   Expression stack
    - @0: stack[16]
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[0],oop
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[0],oop
    - l1: stack[20]
    - l2: empty
PcDesc(pc=0x000000010431dfec offset=42c bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431e004 offset=444 bits=1):
   java.util.Arrays::copyOf@3 (line 3537)  reexecute=true
   Locals
    - l0: stack[8],oop
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[24]
    - @1: stack[16]
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[0],oop
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[0],oop
    - l1: stack[20]
    - l2: empty
PcDesc(pc=0x000000010431e01c offset=45c bits=0):
   java.util.Arrays::copyOf@3 (line 3537)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431e024 offset=464 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: nullptr
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
PcDesc(pc=0x000000010431e03c offset=47c bits=0):
   java.util.Arrays::copyOf@15 (line 3540)
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431e044 offset=484 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431e048 offset=488 bits=0):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@-1 (line 320)
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
PcDesc(pc=0x000000010431e05c offset=49c bits=0):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
PcDesc(pc=0x000000010431e129 offset=569 bits=0):
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
oop maps:ImmutableOopMapSet contains 7 OopMaps

ImmutableOopMap {rfp=Oop [8]=Oop } pc offsets: 244
ImmutableOopMap {[8]=Oop [24]=Oop } pc offsets: 808
ImmutableOopMap {[0]=Oop } pc offsets: 856
ImmutableOopMap {[0]=Oop [16]=Oop } pc offsets: 908
ImmutableOopMap {[0]=Oop [8]=Oop } pc offsets: 1000 1092
ImmutableOopMap {} pc offsets: 1124
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
scopes:
ScopeDesc(pc=0x000000010431dc20 offset=60):
   java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
ScopeDesc(pc=0x000000010431dc2c offset=6c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@1 (line 320)
ScopeDesc(pc=0x000000010431dc2c offset=6c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dc30 offset=70):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
ScopeDesc(pc=0x000000010431dc30 offset=70):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dc34 offset=74):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@6 (line 320)
ScopeDesc(pc=0x000000010431dc34 offset=74):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dc38 offset=78):
   java.lang.AbstractStringBuilder::appendNull@1 (line 715)
ScopeDesc(pc=0x000000010431dc48 offset=88):
   java.lang.AbstractStringBuilder::appendNull@8 (line 716)
ScopeDesc(pc=0x000000010431dc5c offset=9c):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
ScopeDesc(pc=0x000000010431dc60 offset=a0):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)
ScopeDesc(pc=0x000000010431dc64 offset=a4):
   java.lang.AbstractStringBuilder::appendNull@64 (line 724)
ScopeDesc(pc=0x000000010431dc7c offset=bc):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
ScopeDesc(pc=0x000000010431dc80 offset=c0):
   java.lang.AbstractStringBuilder::appendNull@-1 (line 715)
ScopeDesc(pc=0x000000010431dcb4 offset=f4):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
   Locals
    - l0: reg rfp [58],oop
    - l1: empty
    - l2: empty
   Expression stack
    - @0: reg rfp [58],oop
    - @1: stack[8],oop
ScopeDesc(pc=0x000000010431dcb4 offset=f4):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: reg rfp [58],oop
    - l1: stack[20]
    - l2: empty
ScopeDesc(pc=0x000000010431dcc0 offset=100):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
ScopeDesc(pc=0x000000010431dcc0 offset=100):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dccc offset=10c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@31 (line 323)
ScopeDesc(pc=0x000000010431dccc offset=10c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dcd8 offset=118):
   java.util.Arrays::copyOf@25 (line 3542)
ScopeDesc(pc=0x000000010431dcd8 offset=118):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dcd8 offset=118):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dce0 offset=120):
   java.util.Arrays::copyOf@3 (line 3537)
ScopeDesc(pc=0x000000010431dce0 offset=120):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dce0 offset=120):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dcec offset=12c):
   java.util.Arrays::copyOf@15 (line 3540)
ScopeDesc(pc=0x000000010431dcec offset=12c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dcec offset=12c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dcfc offset=13c):
   java.util.Arrays::copyOf@28 (line 3541)
ScopeDesc(pc=0x000000010431dcfc offset=13c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dcfc offset=13c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dd00 offset=140):
   java.util.Arrays::copyOf@15 (line 3540)
ScopeDesc(pc=0x000000010431dd00 offset=140):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dd00 offset=140):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dd1c offset=15c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
ScopeDesc(pc=0x000000010431dd1c offset=15c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dd44 offset=184):
   java.util.Arrays::copyOf@15 (line 3540)
ScopeDesc(pc=0x000000010431dd44 offset=184):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431dd44 offset=184):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431ddd0 offset=210):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
ScopeDesc(pc=0x000000010431ddd4 offset=214):
   java.lang.AbstractStringBuilder::isLatin1@7 (line 1795)
ScopeDesc(pc=0x000000010431ddd4 offset=214):
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
ScopeDesc(pc=0x000000010431deb8 offset=2f8):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
ScopeDesc(pc=0x000000010431deb8 offset=2f8):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dec0 offset=300):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
ScopeDesc(pc=0x000000010431dee8 offset=328):
   java.util.Arrays::copyOf@15 (line 3540)
   Locals
    - l0: stack[8],oop
    - l1: stack[0]
    - l2: empty
ScopeDesc(pc=0x000000010431dee8 offset=328):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[24],oop
ScopeDesc(pc=0x000000010431dee8 offset=328):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[24],oop
    - l1: stack[20]
    - l2: empty
ScopeDesc(pc=0x000000010431def4 offset=334):
   java.util.Arrays::copyOf@15 (line 3540)
ScopeDesc(pc=0x000000010431def4 offset=334):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431def4 offset=334):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431df18 offset=358):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
   Locals
    - l0: stack[0],oop
    - l1: stack[8]
    - l2: empty
   Expression stack
    - @0: a 'jdk/internal/misc/Unsafe'{0x000000043f80fbe0}
    - @1: nullptr
    - @2: 0
    - @3: reg rfp [58],long
    - @4: 0
    - @5: 30399761348886638
ScopeDesc(pc=0x000000010431df30 offset=370):
   java.lang.AbstractStringBuilder::appendNull@68 (line 724)
ScopeDesc(pc=0x000000010431df34 offset=374):
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
ScopeDesc(pc=0x000000010431df38 offset=378):
   java.lang.AbstractStringBuilder::isLatin1@18 (line 1795)
ScopeDesc(pc=0x000000010431df38 offset=378):
   java.lang.AbstractStringBuilder::appendNull@18 (line 718)
ScopeDesc(pc=0x000000010431df4c offset=38c):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)  reexecute=true
   Locals
    - l0: stack[0],oop
    - l1: stack[8]
    - l2: stack[16],oop
   Expression stack
    - @0: reg rfp [58],int
ScopeDesc(pc=0x000000010431df64 offset=3a4):
   java.lang.AbstractStringBuilder::appendNull@21 (line 718)
ScopeDesc(pc=0x000000010431df98 offset=3d8):
   java.util.Arrays::copyOf@28 (line 3541)
ScopeDesc(pc=0x000000010431df98 offset=3d8):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431df98 offset=3d8):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431dfa8 offset=3e8):
   java.util.Arrays::copyOf@15 (line 3540)  reexecute=true
   Locals
    - l0: stack[8],oop
    - l1: stack[16]
    - l2: empty
   Expression stack
    - @0: stack[16]
ScopeDesc(pc=0x000000010431dfa8 offset=3e8):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[0],oop
ScopeDesc(pc=0x000000010431dfa8 offset=3e8):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[0],oop
    - l1: stack[20]
    - l2: empty
ScopeDesc(pc=0x000000010431dfec offset=42c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 322)
ScopeDesc(pc=0x000000010431dfec offset=42c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431e004 offset=444):
   java.util.Arrays::copyOf@3 (line 3537)  reexecute=true
   Locals
    - l0: stack[8],oop
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[24]
    - @1: stack[16]
ScopeDesc(pc=0x000000010431e004 offset=444):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: stack[0],oop
ScopeDesc(pc=0x000000010431e004 offset=444):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: stack[0],oop
    - l1: stack[20]
    - l2: empty
ScopeDesc(pc=0x000000010431e01c offset=45c):
   java.util.Arrays::copyOf@3 (line 3537)
ScopeDesc(pc=0x000000010431e01c offset=45c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431e01c offset=45c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431e024 offset=464):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 320)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
   Expression stack
    - @0: nullptr
ScopeDesc(pc=0x000000010431e024 offset=464):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
   Locals
    - l0: empty
    - l1: empty
    - l2: empty
ScopeDesc(pc=0x000000010431e03c offset=47c):
   java.util.Arrays::copyOf@15 (line 3540)
ScopeDesc(pc=0x000000010431e03c offset=47c):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 322)
ScopeDesc(pc=0x000000010431e03c offset=47c):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431e044 offset=484):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 323)
ScopeDesc(pc=0x000000010431e044 offset=484):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431e048 offset=488):
   java.lang.AbstractStringBuilder::ensureCapacityInternal@-1 (line 320)
ScopeDesc(pc=0x000000010431e048 offset=488):
   java.lang.AbstractStringBuilder::appendNull@9 (line 716)
ScopeDesc(pc=0x000000010431e05c offset=49c):
   java.lang.AbstractStringBuilder::appendNull@13 (line 717)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
relocations:
         @0x000000010431daf0: 3005
relocInfo@0x000000010431daf0 [type=6(runtime_call) addr=0x000000010431dbd4 offset=20] | [destination=0x00000001042c9e80]
         @0x000000010431daf2: 7c0302dab1640001380a
relocInfo@0x000000010431dafa [type=7(external_word) addr=0x000000010431dbfc offset=40 data={02dab1640001}] | [target=0x0000000102dab164]
         @0x000000010431dafc: 5824
relocInfo@0x000000010431dafc [type=11(poll_return) addr=0x000000010431dc8c offset=144]
         @0x000000010431dafe: 1809
relocInfo@0x000000010431dafe [type=3(opt_virtual_call) addr=0x000000010431dcb0 offset=36] | [destination=0x00000001042ca180 metadata=0x0000000000000000]
         @0x000000010431db00: 8001
relocInfo@0x000000010431db00 [type=16(post_call_nop) addr=0x000000010431dcb4 offset=4]
         @0x000000010431db02: 7804601d
relocInfo@0x000000010431db04 [type=12(metadata) addr=0x000000010431dd28 offset=116 data=4] | [metadata_addr=0x000000010431e148 *=0x000003ff00040a50]metadata_value=0x000003ff00040a50: {type array byte}
         @0x000000010431db06: 3015
relocInfo@0x000000010431db06 [type=6(runtime_call) addr=0x000000010431dd7c offset=84] | [destination=0x0000000104257480]
         @0x000000010431db08: 8001
relocInfo@0x000000010431db08 [type=16(post_call_nop) addr=0x000000010431dd80 offset=4]
         @0x000000010431db0a: 3020
relocInfo@0x000000010431db0a [type=6(runtime_call) addr=0x000000010431de00 offset=128] | [destination=0x0000000104256400]
         @0x000000010431db0c: 3008
relocInfo@0x000000010431db0c [type=6(runtime_call) addr=0x000000010431de20 offset=32] | [destination=0x00000001042567c0]
         @0x000000010431db0e: 8001
relocInfo@0x000000010431db0e [type=16(post_call_nop) addr=0x000000010431de24 offset=4]
         @0x000000010431db10: 301c
relocInfo@0x000000010431db10 [type=6(runtime_call) addr=0x000000010431de94 offset=112] | [destination=0x0000000102b76b34]
         @0x000000010431db12: 8005
relocInfo@0x000000010431db12 [type=16(post_call_nop) addr=0x000000010431dea8 offset=20]
         @0x000000010431db14: 7804600b
relocInfo@0x000000010431db16 [type=12(metadata) addr=0x000000010431ded4 offset=44 data=4] | [metadata_addr=0x000000010431e148 *=0x000003ff00040a50]metadata_value=0x000003ff00040a50: {type array byte}
         @0x000000010431db18: 3004
relocInfo@0x000000010431db18 [type=6(runtime_call) addr=0x000000010431dee4 offset=16] | [destination=0x00000001042ea000]
         @0x000000010431db1a: 8001
relocInfo@0x000000010431db1a [type=16(post_call_nop) addr=0x000000010431dee8 offset=4]
         @0x000000010431db1c: 300b
relocInfo@0x000000010431db1c [type=6(runtime_call) addr=0x000000010431df14 offset=44] | [destination=0x00000001042d0f80]
         @0x000000010431db1e: 8001
relocInfo@0x000000010431db1e [type=16(post_call_nop) addr=0x000000010431df18 offset=4]
         @0x000000010431db20: 300c
relocInfo@0x000000010431db20 [type=6(runtime_call) addr=0x000000010431df48 offset=48] | [destination=0x00000001042d0f80]
         @0x000000010431db22: 8001
relocInfo@0x000000010431db22 [type=16(post_call_nop) addr=0x000000010431df4c offset=4]
         @0x000000010431db24: 300a
relocInfo@0x000000010431db24 [type=6(runtime_call) addr=0x000000010431df74 offset=40] | [destination=0x0000000104256400]
         @0x000000010431db26: 300c
relocInfo@0x000000010431db26 [type=6(runtime_call) addr=0x000000010431dfa4 offset=48] | [destination=0x00000001042d0f80]
         @0x000000010431db28: 8001
relocInfo@0x000000010431db28 [type=16(post_call_nop) addr=0x000000010431dfa8 offset=4]
         @0x000000010431db2a: 3008
relocInfo@0x000000010431db2a [type=6(runtime_call) addr=0x000000010431dfc8 offset=32] | [destination=0x0000000102b768a8]
         @0x000000010431db2c: 8005
relocInfo@0x000000010431db2c [type=16(post_call_nop) addr=0x000000010431dfdc offset=20]
         @0x000000010431db2e: 3009
relocInfo@0x000000010431db2e [type=6(runtime_call) addr=0x000000010431e000 offset=36] | [destination=0x00000001042d0f80]
         @0x000000010431db30: 8001
relocInfo@0x000000010431db30 [type=16(post_call_nop) addr=0x000000010431e004 offset=4]
         @0x000000010431db32: 3007
relocInfo@0x000000010431db32 [type=6(runtime_call) addr=0x000000010431e020 offset=28] | [destination=0x00000001042d0f80]
         @0x000000010431db34: 8001
relocInfo@0x000000010431db34 [type=16(post_call_nop) addr=0x000000010431e024 offset=4]
         @0x000000010431db36: 300b
relocInfo@0x000000010431db36 [type=6(runtime_call) addr=0x000000010431e050 offset=44] | [destination=0x00000001042f0b80]
         @0x000000010431db38: 78f44003
relocInfo@0x000000010431db3a [type=8(internal_word) addr=0x000000010431e05c offset=12 data=244] | [target=0x000000010431dc8c]
         @0x000000010431db3c: 3002
relocInfo@0x000000010431db3c [type=6(runtime_call) addr=0x000000010431e064 offset=8] | [destination=0x00000001042d0900]
         @0x000000010431db3e: 3003
relocInfo@0x000000010431db3e [type=6(runtime_call) addr=0x000000010431e070 offset=12] | [destination=0x0000000104258940]
         @0x000000010431db40: 8805
relocInfo@0x000000010431db40 [type=17(entry_guard) addr=0x000000010431e084 offset=20]
         @0x000000010431db42: 0001
relocInfo@0x000000010431db42 [type=0(none) addr=0x000000010431e088 offset=4]
         @0x000000010431db44: 7c01ffc46800
relocInfo@0x000000010431db48 [type=13(trampoline_stub) addr=0x000000010431e088 offset=0 data=-60] | [trampoline owner=0x000000010431dcb0]
         @0x000000010431db4a: 7c01ffc42804
relocInfo@0x000000010431db4e [type=5(static_stub) addr=0x000000010431e098 offset=16 data=-60] | [static_call=0x000000010431dcb0]
         @0x000000010431db50: 78066001
relocInfo@0x000000010431db52 [type=12(metadata) addr=0x000000010431e09c offset=4 data=6] | [metadata_addr=0x000000010431e158 *=0x0000000000000000]
         @0x000000010431db54: 7c01ff916807
relocInfo@0x000000010431db58 [type=13(trampoline_stub) addr=0x000000010431e0b8 offset=28 data=-111] | [trampoline owner=0x000000010431dd7c]
         @0x000000010431db5a: 7c01ff136804
relocInfo@0x000000010431db5e [type=13(trampoline_stub) addr=0x000000010431e0c8 offset=16 data=-237] | [trampoline owner=0x000000010431df74]
         @0x000000010431db60: 7c01ff706800
relocInfo@0x000000010431db64 [type=13(trampoline_stub) addr=0x000000010431e0c8 offset=0 data=-144] | [trampoline owner=0x000000010431de00]
         @0x000000010431db66: 7c01ff686804
relocInfo@0x000000010431db6a [type=13(trampoline_stub) addr=0x000000010431e0d8 offset=16 data=-152] | [trampoline owner=0x000000010431de20]
         @0x000000010431db6c: 7c01ff376804
relocInfo@0x000000010431db70 [type=13(trampoline_stub) addr=0x000000010431e0e8 offset=16 data=-201] | [trampoline owner=0x000000010431dee4]
         @0x000000010431db72: 7c01fee86804
relocInfo@0x000000010431db76 [type=13(trampoline_stub) addr=0x000000010431e0f8 offset=16 data=-280] | [trampoline owner=0x000000010431e020]
         @0x000000010431db78: 7c01fef06800
relocInfo@0x000000010431db7c [type=13(trampoline_stub) addr=0x000000010431e0f8 offset=0 data=-272] | [trampoline owner=0x000000010431e000]
         @0x000000010431db7e: 7c01ff076800
relocInfo@0x000000010431db82 [type=13(trampoline_stub) addr=0x000000010431e0f8 offset=0 data=-249] | [trampoline owner=0x000000010431dfa4]
         @0x000000010431db84: 7c01ff1e6800
relocInfo@0x000000010431db88 [type=13(trampoline_stub) addr=0x000000010431e0f8 offset=0 data=-226] | [trampoline owner=0x000000010431df48]
         @0x000000010431db8a: 7c01ff2b6800
relocInfo@0x000000010431db8e [type=13(trampoline_stub) addr=0x000000010431e0f8 offset=0 data=-213] | [trampoline owner=0x000000010431df14]
         @0x000000010431db90: 3004
relocInfo@0x000000010431db90 [type=6(runtime_call) addr=0x000000010431e108 offset=16] | [destination=0x0000000104215200]
         @0x000000010431db92: 3004
relocInfo@0x000000010431db92 [type=6(runtime_call) addr=0x000000010431e118 offset=16] | [destination=0x00000001042d0c00]
         @0x000000010431db94: 0000
relocInfo@0x000000010431db94 [type=0(none) addr=0x000000010431e118 offset=0]
         @0x000000010431db96: 0000
relocInfo@0x000000010431db96 [type=0(none) addr=0x000000010431e118 offset=0]
         @0x000000010431db98:
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Dependencies:
Dependency of type evol_method
  method  = {method} {0x00000001130dc938} 'appendNull' '()Ljava/lang/AbstractStringBuilder;' in 'java/lang/AbstractStringBuilder'
Dependency of type evol_method
  method  = {method} {0x00000001130db6a8} 'ensureCapacityInternal' '(I)V' in 'java/lang/AbstractStringBuilder'
Dependency of type evol_method
  method  = {method} {0x00000001130df510} 'isLatin1' '()Z' in 'java/lang/AbstractStringBuilder'
Dependency of type evol_method
  method  = *{method} {0x0000000113212af0} 'copyOf' '([BI)[B' in 'java/util/Arrays'
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
ExceptionHandlerTable (size = 48 bytes)
catch_pco = 244 (pc=0x000000010431dcb4, 1 entries)
  bci -1 at scope depth 0 -> pco 1156 (pc=0x000000010431e044)
catch_pco = 808 (pc=0x000000010431dee8, 1 entries)
  bci -1 at scope depth 0 -> pco 1148 (pc=0x000000010431e03c)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
ImplicitExceptionTable (size = 1 entries, 12 bytes):
{
   < 0x000000010431dc2c, 0x000000010431e01c >
}
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Recorded oops:
#0: 0x0000000000000000 nullptr-oop
#1: 0x000000043f80fbe0 a 'jdk/internal/misc/Unsafe'{0x000000043f80fbe0}
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Recorded metadata:
#0: 0x0000000000000000 nullptr-oop
#1: 0x00000001130dc938 {method} {0x00000001130dc938} 'appendNull' '()Ljava/lang/AbstractStringBuilder;' in 'java/lang/AbstractStringBuilder'
#2: 0x00000001130db6a8 {method} {0x00000001130db6a8} 'ensureCapacityInternal' '(I)V' in 'java/lang/AbstractStringBuilder'
#3: 0x0000000113212af0 {method} {0x0000000113212af0} 'copyOf' '([BI)[B' in 'java/util/Arrays'
#4: 0x000003ff00040a50 {type array byte}
#5: 0x00000001130df510 {method} {0x00000001130df510} 'isLatin1' '()Z' in 'java/lang/AbstractStringBuilder'
#6: 0x0000000000000000 nullptr-oop
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```