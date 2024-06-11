```
/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/bin/java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -XX:CompileCommand=compileonly,*StringBuilder.appendNull -XX:-TieredCompilation -XX:TieredStopAtLevel=4 -javaagent:/Applications/IntelliJ IDEA.app/Contents/lib/idea_rt.jar=60235:/Applications/IntelliJ IDEA.app/Contents/bin -Dfile.encoding=UTF-8 -Dsun.stdout.encoding=UTF-8 -Dsun.stderr.encoding=UTF-8 -classpath /Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.base:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.compiler:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.datatransfer:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.desktop:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.instrument:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.logging:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.management:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.management.rmi:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.naming:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.net.http:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.prefs:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.rmi:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.scripting:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.se:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.security.jgss:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.security.sasl:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.smartcardio:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.sql:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.sql.rowset:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.transaction.xa:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.xml:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/java.xml.crypto:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.accessibility:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.attach:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.charsets:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.compiler:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.crypto.cryptoki:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.crypto.ec:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.dynalink:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.editpad:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.hotspot.agent:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.httpserver:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.incubator.vector:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.internal.ed:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.internal.jvmstat:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.internal.le:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.internal.opt:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.internal.vm.ci:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jartool:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.javadoc:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jcmd:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jconsole:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jdeps:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jdi:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jdwp.agent:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jfr:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jlink:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jpackage:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jshell:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jsobject:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.jstatd:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.localedata:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.management:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.management.agent:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.management.jfr:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.naming.dns:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.naming.rmi:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.net:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.nio.mapmode:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.sctp:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.security.auth:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.security.jgss:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.unsupported:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.unsupported.desktop:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.xml.dom:/Users/wenshao/Work/git/jdk/build/macosx-aarch64-server-release/jdk/modules/jdk.zipfs:/Users/wenshao/Work/git/jdk_mico_bench/target/test-classes:/Users/wenshao/Work/git/jdk_mico_bench/target/classes:/Users/wenshao/.m2/repository/org/openjdk/jmh/jmh-core/1.37/jmh-core-1.37.jar:/Users/wenshao/.m2/repository/net/sf/jopt-simple/jopt-simple/5.0.4/jopt-simple-5.0.4.jar:/Users/wenshao/.m2/repository/org/apache/commons/commons-math3/3.6.1/commons-math3-3.6.1.jar:/Users/wenshao/.m2/repository/org/openjdk/jmh/jmh-generator-annprocess/1.37/jmh-generator-annprocess-1.37.jar:/Users/wenshao/.m2/repository/com/alibaba/fastjson/1.2.83/fastjson-1.2.83.jar:/Users/wenshao/.m2/repository/com/alibaba/fastjson2/fastjson2/2.0.51-SNAPSHOT/fastjson2-2.0.51-SNAPSHOT.jar:/Users/wenshao/.m2/repository/com/alibaba/fastjson2/fastjson2-codegen/2.0.51-SNAPSHOT/fastjson2-codegen-2.0.51-SNAPSHOT.jar:/Users/wenshao/.m2/repository/commons-io/commons-io/2.16.1/commons-io-2.16.1.jar:/Users/wenshao/.m2/repository/org/junit/jupiter/junit-jupiter/5.9.3/junit-jupiter-5.9.3.jar:/Users/wenshao/.m2/repository/org/junit/jupiter/junit-jupiter-api/5.9.3/junit-jupiter-api-5.9.3.jar:/Users/wenshao/.m2/repository/org/opentest4j/opentest4j/1.2.0/opentest4j-1.2.0.jar:/Users/wenshao/.m2/repository/org/junit/platform/junit-platform-commons/1.9.3/junit-platform-commons-1.9.3.jar:/Users/wenshao/.m2/repository/org/apiguardian/apiguardian-api/1.1.2/apiguardian-api-1.1.2.jar:/Users/wenshao/.m2/repository/org/junit/jupiter/junit-jupiter-params/5.9.3/junit-jupiter-params-5.9.3.jar:/Users/wenshao/.m2/repository/org/junit/jupiter/junit-jupiter-engine/5.9.3/junit-jupiter-engine-5.9.3.jar:/Users/wenshao/.m2/repository/org/junit/platform/junit-platform-engine/1.9.3/junit-platform-engine-1.9.3.jar:/Users/wenshao/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.17.0/jackson-databind-2.17.0.jar:/Users/wenshao/.m2/repository/com/fasterxml/jackson/core/jackson-annotations/2.17.0/jackson-annotations-2.17.0.jar:/Users/wenshao/.m2/repository/com/fasterxml/jackson/core/jackson-core/2.17.0/jackson-core-2.17.0.jar:/Users/wenshao/.m2/repository/net/bytebuddy/byte-buddy/1.14.9/byte-buddy-1.14.9.jar:/Users/wenshao/.m2/repository/com/google/code/gson/gson/2.10.1/gson-2.10.1.jar jmh.StringBuilderAppendTest
OpenJDK 64-Bit Server VM warning: PrintAssembly is enabled; turning on DebugNonSafepoints to gain additional output
CompileCommand: compileonly *StringBuilder.appendNull bool compileonly = true

Compiled method (n/a) 70    1     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLLLL)L (native)
 total in heap  [0x000000010583bb88,0x000000010583bca0] = 280
 relocation     [0x000000010583bc60,0x000000010583bc68] = 8
 main code      [0x000000010583bc80,0x000000010583bca0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001503e1c38} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x000000010583bc80:   nop
  0x000000010583bc84:   ldr	w12, [x7, #36]
  0x000000010583bc88:   lsl	x12, x12, #3
  0x000000010583bc8c:   ldr	x12, [x12, #16]
  0x000000010583bc90:   cbz	x12, 0x000000010583bc9c
  0x000000010583bc94:   ldr	x8, [x12, #64]
  0x000000010583bc98:   br	x8
  0x000000010583bc9c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 76    2     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)L (native)
 total in heap  [0x0000000105841288,0x00000001058413a0] = 280
 relocation     [0x0000000105841360,0x0000000105841368] = 8
 main code      [0x0000000105841380,0x00000001058413a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150432320} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105841380:   nop
  0x0000000105841384:   ldr	w12, [x3, #36]
  0x0000000105841388:   lsl	x12, x12, #3
  0x000000010584138c:   ldr	x12, [x12, #16]
  0x0000000105841390:   cbz	x12, 0x000000010584139c
  0x0000000105841394:   ldr	x8, [x12, #64]
  0x0000000105841398:   br	x8
  0x000000010584139c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 78    3     n       java.lang.invoke.MethodHandle::invokeBasic(LLLLLL)L (native)
 total in heap  [0x0000000105841588,0x00000001058416b0] = 296
 relocation     [0x0000000105841660,0x0000000105841668] = 8
 main code      [0x0000000105841680,0x00000001058416b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015043aca0} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105841680:   nop
  0x0000000105841684:   ldr	w12, [x1, #20]
  0x0000000105841688:   lsl	x12, x12, #3
  0x000000010584168c:   ldr	w12, [x12, #40]
  0x0000000105841690:   lsl	x12, x12, #3
  0x0000000105841694:   ldr	w12, [x12, #36]
  0x0000000105841698:   lsl	x12, x12, #3
  0x000000010584169c:   ldr	x12, [x12, #16]
  0x00000001058416a0:   cbz	x12, 0x00000001058416ac
  0x00000001058416a4:   ldr	x8, [x12, #64]
  0x00000001058416a8:   br	x8
  0x00000001058416ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 78    4     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLLLLLL)L (native)
 total in heap  [0x0000000105841888,0x00000001058419a8] = 288
 relocation     [0x0000000105841960,0x0000000105841968] = 8
 main code      [0x0000000105841980,0x00000001058419a4] = 36
 stub code      [0x00000001058419a4,0x00000001058419a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015043ae18} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105841980:   nop
  0x0000000105841984:   ldr	xzr, [x1]
  0x0000000105841988:   ldr	w12, [x0, #36]
  0x000000010584198c:   lsl	x12, x12, #3
  0x0000000105841990:   ldr	x12, [x12, #16]
  0x0000000105841994:   cbz	x12, 0x00000001058419a0
  0x0000000105841998:   ldr	x8, [x12, #64]
  0x000000010584199c:   br	x8
  0x00000001058419a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x00000001058419a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 81    5     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLL)V (native)
 total in heap  [0x0000000105841f08,0x0000000105842028] = 288
 relocation     [0x0000000105841fe0,0x0000000105841fe8] = 8
 main code      [0x0000000105842000,0x0000000105842024] = 36
 stub code      [0x0000000105842024,0x0000000105842028] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015044f758} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105842000:   nop
  0x0000000105842004:   ldr	xzr, [x1]
  0x0000000105842008:   ldr	w12, [x4, #36]
  0x000000010584200c:   lsl	x12, x12, #3
  0x0000000105842010:   ldr	x12, [x12, #16]
  0x0000000105842014:   cbz	x12, 0x0000000105842020
  0x0000000105842018:   ldr	x8, [x12, #64]
  0x000000010584201c:   br	x8
  0x0000000105842020:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x0000000105842024:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 82    6     n       java.lang.invoke.MethodHandle::invokeBasic(LL)L (native)
 total in heap  [0x0000000105842588,0x00000001058426b0] = 296
 relocation     [0x0000000105842660,0x0000000105842668] = 8
 main code      [0x0000000105842680,0x00000001058426b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150450b20} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000105842680:   nop
  0x0000000105842684:   ldr	w12, [x1, #20]
  0x0000000105842688:   lsl	x12, x12, #3
  0x000000010584268c:   ldr	w12, [x12, #40]
  0x0000000105842690:   lsl	x12, x12, #3
  0x0000000105842694:   ldr	w12, [x12, #36]
  0x0000000105842698:   lsl	x12, x12, #3
  0x000000010584269c:   ldr	x12, [x12, #16]
  0x00000001058426a0:   cbz	x12, 0x00000001058426ac
  0x00000001058426a4:   ldr	x8, [x12, #64]
  0x00000001058426a8:   br	x8
  0x00000001058426ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 82    7     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLL)L (native)
 total in heap  [0x0000000105842888,0x00000001058429a8] = 288
 relocation     [0x0000000105842960,0x0000000105842968] = 8
 main code      [0x0000000105842980,0x00000001058429a4] = 36
 stub code      [0x00000001058429a4,0x00000001058429a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150450c38} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105842980:   nop
  0x0000000105842984:   ldr	xzr, [x1]
  0x0000000105842988:   ldr	w12, [x4, #36]
  0x000000010584298c:   lsl	x12, x12, #3
  0x0000000105842990:   ldr	x12, [x12, #16]
  0x0000000105842994:   cbz	x12, 0x00000001058429a0
  0x0000000105842998:   ldr	x8, [x12, #64]
  0x000000010584299c:   br	x8
  0x00000001058429a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x00000001058429a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 89    8     n       java.lang.invoke.MethodHandle::linkToSpecial(LLL)L (native)
 total in heap  [0x0000000105845208,0x0000000105845328] = 288
 relocation     [0x00000001058452e0,0x00000001058452e8] = 8
 main code      [0x0000000105845300,0x0000000105845324] = 36
 stub code      [0x0000000105845324,0x0000000105845328] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001504911b0} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105845300:   nop
  0x0000000105845304:   ldr	xzr, [x1]
  0x0000000105845308:   ldr	w12, [x3, #36]
  0x000000010584530c:   lsl	x12, x12, #3
  0x0000000105845310:   ldr	x12, [x12, #16]
  0x0000000105845314:   cbz	x12, 0x0000000105845320
  0x0000000105845318:   ldr	x8, [x12, #64]
  0x000000010584531c:   br	x8
  0x0000000105845320:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x0000000105845324:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 93    9     n       java.lang.invoke.MethodHandle::linkToStatic(LLIL)I (native)
 total in heap  [0x0000000105848d08,0x0000000105848e20] = 280
 relocation     [0x0000000105848de0,0x0000000105848de8] = 8
 main code      [0x0000000105848e00,0x0000000105848e20] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001504c2f30} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;ILjava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3   = int
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105848e00:   nop
  0x0000000105848e04:   ldr	w12, [x4, #36]
  0x0000000105848e08:   lsl	x12, x12, #3
  0x0000000105848e0c:   ldr	x12, [x12, #16]
  0x0000000105848e10:   cbz	x12, 0x0000000105848e1c
  0x0000000105848e14:   ldr	x8, [x12, #64]
  0x0000000105848e18:   br	x8
  0x0000000105848e1c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 96   10     n       java.lang.invoke.MethodHandle::linkToSpecial(LLL)V (native)
 total in heap  [0x0000000105849388,0x00000001058494a8] = 288
 relocation     [0x0000000105849460,0x0000000105849468] = 8
 main code      [0x0000000105849480,0x00000001058494a4] = 36
 stub code      [0x00000001058494a4,0x00000001058494a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001504dbbd8} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105849480:   nop
  0x0000000105849484:   ldr	xzr, [x1]
  0x0000000105849488:   ldr	w12, [x3, #36]
  0x000000010584948c:   lsl	x12, x12, #3
  0x0000000105849490:   ldr	x12, [x12, #16]
  0x0000000105849494:   cbz	x12, 0x00000001058494a0
  0x0000000105849498:   ldr	x8, [x12, #64]
  0x000000010584949c:   br	x8
  0x00000001058494a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x00000001058494a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 97   11     n       java.lang.invoke.MethodHandle::invokeBasic(L)L (native)
 total in heap  [0x0000000105849688,0x00000001058497b0] = 296
 relocation     [0x0000000105849760,0x0000000105849768] = 8
 main code      [0x0000000105849780,0x00000001058497b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001504dc300} 'invokeBasic' '(Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000105849780:   nop
  0x0000000105849784:   ldr	w12, [x1, #20]
  0x0000000105849788:   lsl	x12, x12, #3
  0x000000010584978c:   ldr	w12, [x12, #40]
  0x0000000105849790:   lsl	x12, x12, #3
  0x0000000105849794:   ldr	w12, [x12, #36]
  0x0000000105849798:   lsl	x12, x12, #3
  0x000000010584979c:   ldr	x12, [x12, #16]
  0x00000001058497a0:   cbz	x12, 0x00000001058497ac
  0x00000001058497a4:   ldr	x8, [x12, #64]
  0x00000001058497a8:   br	x8
  0x00000001058497ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 99   12     n       java.lang.invoke.MethodHandle::linkToStatic(LL)L (native)
 total in heap  [0x0000000105849988,0x0000000105849aa0] = 280
 relocation     [0x0000000105849a60,0x0000000105849a68] = 8
 main code      [0x0000000105849a80,0x0000000105849aa0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001504e4310} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105849a80:   nop
  0x0000000105849a84:   ldr	w12, [x2, #36]
  0x0000000105849a88:   lsl	x12, x12, #3
  0x0000000105849a8c:   ldr	x12, [x12, #16]
  0x0000000105849a90:   cbz	x12, 0x0000000105849a9c
  0x0000000105849a94:   ldr	x8, [x12, #64]
  0x0000000105849a98:   br	x8
  0x0000000105849a9c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 168   13     n       java.lang.invoke.MethodHandle::linkToInterface(LL)L (native)
 total in heap  [0x000000010584b888,0x000000010584b9e8] = 352
 relocation     [0x000000010584b960,0x000000010584b968] = 8
 main code      [0x000000010584b980,0x000000010584b9e4] = 100
 stub code      [0x000000010584b9e4,0x000000010584b9e8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505a1500} 'linkToInterface' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584b980:   nop
  0x000000010584b984:   ldr	w10, [x1, #8]
  0x000000010584b988:   eor	x10, x10, #0x3ffc00000000
  0x000000010584b98c:   ldr	w14, [x2, #24]
  0x000000010584b990:   lsl	x14, x14, #3
  0x000000010584b994:   ldr	x14, [x14, #16]
  0x000000010584b998:   ldr	x12, [x2, #16]
  0x000000010584b99c:   ldr	w11, [x10, #172]
  0x000000010584b9a0:   add	x11, x10, x11, uxtx #3
  0x000000010584b9a4:   add	x11, x11, #0x1d8
  0x000000010584b9a8:   add	x10, x10, x12, uxtx #3
  0x000000010584b9ac:   ldr	x12, [x11]
  0x000000010584b9b0:   cmp	x14, x12
  0x000000010584b9b4:   b.eq	0x000000010584b9c8  // b.none
  0x000000010584b9b8:   cbz	x12, 0x000000010584b9e0
  0x000000010584b9bc:   ldr	x12, [x11, #16]!
  0x000000010584b9c0:   cmp	x14, x12
  0x000000010584b9c4:   b.ne	0x000000010584b9b8  // b.any
  0x000000010584b9c8:   ldr	w11, [x11, #8]
  0x000000010584b9cc:   ldr	x12, [x10, w11, uxtw]
  0x000000010584b9d0:   cbz	x12, 0x000000010584b9dc
  0x000000010584b9d4:   ldr	x8, [x12, #64]
  0x000000010584b9d8:   br	x8
  0x000000010584b9dc:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010584b9e0:   b	0x00000001057ddd80          ;   {runtime_call IncompatibleClassChangeError throw_exception}
[Stub Code]
  0x000000010584b9e4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 172   14     n       java.lang.invoke.MethodHandle::linkToStatic(L)L (native)
 total in heap  [0x000000010584bf08,0x000000010584c020] = 280
 relocation     [0x000000010584bfe0,0x000000010584bfe8] = 8
 main code      [0x000000010584c000,0x000000010584c020] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505c9a88} 'linkToStatic' '(Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584c000:   nop
  0x000000010584c004:   ldr	w12, [x1, #36]
  0x000000010584c008:   lsl	x12, x12, #3
  0x000000010584c00c:   ldr	x12, [x12, #16]
  0x000000010584c010:   cbz	x12, 0x000000010584c01c
  0x000000010584c014:   ldr	x8, [x12, #64]
  0x000000010584c018:   br	x8
  0x000000010584c01c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 174   15     n       java.lang.invoke.MethodHandle::linkToStatic(LLLL)L (native)
 total in heap  [0x000000010584c908,0x000000010584ca20] = 280
 relocation     [0x000000010584c9e0,0x000000010584c9e8] = 8
 main code      [0x000000010584ca00,0x000000010584ca20] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505dd5a0} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584ca00:   nop
  0x000000010584ca04:   ldr	w12, [x4, #36]
  0x000000010584ca08:   lsl	x12, x12, #3
  0x000000010584ca0c:   ldr	x12, [x12, #16]
  0x000000010584ca10:   cbz	x12, 0x000000010584ca1c
  0x000000010584ca14:   ldr	x8, [x12, #64]
  0x000000010584ca18:   br	x8
  0x000000010584ca1c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 176   16     n       java.lang.invoke.MethodHandle::invokeBasic()L (native)
 total in heap  [0x000000010584d308,0x000000010584d430] = 296
 relocation     [0x000000010584d3e0,0x000000010584d3e8] = 8
 main code      [0x000000010584d400,0x000000010584d430] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505e15d8} 'invokeBasic' '()Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  #           [sp+0x0]  (sp of caller)
  0x000000010584d400:   nop
  0x000000010584d404:   ldr	w12, [x1, #20]
  0x000000010584d408:   lsl	x12, x12, #3
  0x000000010584d40c:   ldr	w12, [x12, #40]
  0x000000010584d410:   lsl	x12, x12, #3
  0x000000010584d414:   ldr	w12, [x12, #36]
  0x000000010584d418:   lsl	x12, x12, #3
  0x000000010584d41c:   ldr	x12, [x12, #16]
  0x000000010584d420:   cbz	x12, 0x000000010584d42c
  0x000000010584d424:   ldr	x8, [x12, #64]
  0x000000010584d428:   br	x8
  0x000000010584d42c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 176   17     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)L (native)
 total in heap  [0x000000010584d608,0x000000010584d728] = 288
 relocation     [0x000000010584d6e0,0x000000010584d6e8] = 8
 main code      [0x000000010584d700,0x000000010584d724] = 36
 stub code      [0x000000010584d724,0x000000010584d728] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505e16f0} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584d700:   nop
  0x000000010584d704:   ldr	xzr, [x1]
  0x000000010584d708:   ldr	w12, [x2, #36]
  0x000000010584d70c:   lsl	x12, x12, #3
  0x000000010584d710:   ldr	x12, [x12, #16]
  0x000000010584d714:   cbz	x12, 0x000000010584d720
  0x000000010584d718:   ldr	x8, [x12, #64]
  0x000000010584d71c:   br	x8
  0x000000010584d720:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010584d724:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 179   18     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)V (native)
 total in heap  [0x000000010584d908,0x000000010584da28] = 288
 relocation     [0x000000010584d9e0,0x000000010584d9e8] = 8
 main code      [0x000000010584da00,0x000000010584da24] = 36
 stub code      [0x000000010584da24,0x000000010584da28] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505463b8} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584da00:   nop
  0x000000010584da04:   ldr	xzr, [x1]
  0x000000010584da08:   ldr	w12, [x2, #36]
  0x000000010584da0c:   lsl	x12, x12, #3
  0x000000010584da10:   ldr	x12, [x12, #16]
  0x000000010584da14:   cbz	x12, 0x000000010584da20
  0x000000010584da18:   ldr	x8, [x12, #64]
  0x000000010584da1c:   br	x8
  0x000000010584da20:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010584da24:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 181   19     n       java.lang.invoke.MethodHandle::linkToInterface(LLL)I (native)
 total in heap  [0x000000010584dc08,0x000000010584dd68] = 352
 relocation     [0x000000010584dce0,0x000000010584dce8] = 8
 main code      [0x000000010584dd00,0x000000010584dd64] = 100
 stub code      [0x000000010584dd64,0x000000010584dd68] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150548970} 'linkToInterface' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584dd00:   nop
  0x000000010584dd04:   ldr	w10, [x1, #8]
  0x000000010584dd08:   eor	x10, x10, #0x3ffc00000000
  0x000000010584dd0c:   ldr	w14, [x3, #24]
  0x000000010584dd10:   lsl	x14, x14, #3
  0x000000010584dd14:   ldr	x14, [x14, #16]
  0x000000010584dd18:   ldr	x12, [x3, #16]
  0x000000010584dd1c:   ldr	w11, [x10, #172]
  0x000000010584dd20:   add	x11, x10, x11, uxtx #3
  0x000000010584dd24:   add	x11, x11, #0x1d8
  0x000000010584dd28:   add	x10, x10, x12, uxtx #3
  0x000000010584dd2c:   ldr	x12, [x11]
  0x000000010584dd30:   cmp	x14, x12
  0x000000010584dd34:   b.eq	0x000000010584dd48  // b.none
  0x000000010584dd38:   cbz	x12, 0x000000010584dd60
  0x000000010584dd3c:   ldr	x12, [x11, #16]!
  0x000000010584dd40:   cmp	x14, x12
  0x000000010584dd44:   b.ne	0x000000010584dd38  // b.any
  0x000000010584dd48:   ldr	w11, [x11, #8]
  0x000000010584dd4c:   ldr	x12, [x10, w11, uxtw]
  0x000000010584dd50:   cbz	x12, 0x000000010584dd5c
  0x000000010584dd54:   ldr	x8, [x12, #64]
  0x000000010584dd58:   br	x8
  0x000000010584dd5c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
  0x000000010584dd60:   b	0x00000001057ddd80          ;   {runtime_call IncompatibleClassChangeError throw_exception}
[Stub Code]
  0x000000010584dd64:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 185   20     n       java.lang.invoke.MethodHandle::linkToStatic(LL)I (native)
 total in heap  [0x000000010584e288,0x000000010584e3a0] = 280
 relocation     [0x000000010584e360,0x000000010584e368] = 8
 main code      [0x000000010584e380,0x000000010584e3a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001505532b8} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584e380:   nop
  0x000000010584e384:   ldr	w12, [x2, #36]
  0x000000010584e388:   lsl	x12, x12, #3
  0x000000010584e38c:   ldr	x12, [x12, #16]
  0x000000010584e390:   cbz	x12, 0x000000010584e39c
  0x000000010584e394:   ldr	x8, [x12, #64]
  0x000000010584e398:   br	x8
  0x000000010584e39c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 186   21     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)I (native)
 total in heap  [0x000000010584e588,0x000000010584e6a0] = 280
 relocation     [0x000000010584e660,0x000000010584e668] = 8
 main code      [0x000000010584e680,0x000000010584e6a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150555140} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584e680:   nop
  0x000000010584e684:   ldr	w12, [x3, #36]
  0x000000010584e688:   lsl	x12, x12, #3
  0x000000010584e68c:   ldr	x12, [x12, #16]
  0x000000010584e690:   cbz	x12, 0x000000010584e69c
  0x000000010584e694:   ldr	x8, [x12, #64]
  0x000000010584e698:   br	x8
  0x000000010584e69c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 187   22     n       java.lang.invoke.MethodHandle::linkToVirtual(LL)L (native)
 total in heap  [0x000000010584e888,0x000000010584e9a8] = 288
 relocation     [0x000000010584e960,0x000000010584e968] = 8
 main code      [0x000000010584e980,0x000000010584e9a8] = 40

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150555650} 'linkToVirtual' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584e980:   nop
  0x000000010584e984:   ldr	w10, [x1, #8]
  0x000000010584e988:   eor	x10, x10, #0x3ffc00000000
  0x000000010584e98c:   ldr	x11, [x2, #16]
  0x000000010584e990:   add	x12, x10, x11, uxtx #3
  0x000000010584e994:   ldr	x12, [x12, #472]
  0x000000010584e998:   cbz	x12, 0x000000010584e9a4
  0x000000010584e99c:   ldr	x8, [x12, #64]
  0x000000010584e9a0:   br	x8
  0x000000010584e9a4:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 188   23     n       java.lang.invoke.MethodHandle::linkToSpecial(LL)I (native)
 total in heap  [0x000000010584eb88,0x000000010584eca8] = 288
 relocation     [0x000000010584ec60,0x000000010584ec68] = 8
 main code      [0x000000010584ec80,0x000000010584eca4] = 36
 stub code      [0x000000010584eca4,0x000000010584eca8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015055ec30} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010584ec80:   nop
  0x000000010584ec84:   ldr	xzr, [x1]
  0x000000010584ec88:   ldr	w12, [x2, #36]
  0x000000010584ec8c:   lsl	x12, x12, #3
  0x000000010584ec90:   ldr	x12, [x12, #16]
  0x000000010584ec94:   cbz	x12, 0x000000010584eca0
  0x000000010584ec98:   ldr	x8, [x12, #64]
  0x000000010584ec9c:   br	x8
  0x000000010584eca0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010584eca4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 204   24     n       jdk.internal.vm.Continuation::enterSpecial (native)
 total in heap  [0x000000010584f208,0x000000010584f500] = 760
 relocation     [0x000000010584f2e0,0x000000010584f308] = 40
 main code      [0x000000010584f340,0x000000010584f4b0] = 368
 stub code      [0x000000010584f4b0,0x000000010584f4f0] = 64
 metadata       [0x000000010584f4f0,0x000000010584f500] = 16

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Entry Point]
  # {method} {0x000000015008c298} 'enterSpecial' '(Ljdk/internal/vm/Continuation;ZZ)V' in 'jdk/internal/vm/Continuation'
  # parm0:    c_rarg1:c_rarg1 
                        = 'jdk/internal/vm/Continuation'
  # parm1:    c_rarg2   = boolean
  # parm2:    c_rarg3   = boolean
  #           [sp+0x50]  (sp of caller)
  0x000000010584f340:   ldp	x2, x1, [x20, #8]
  0x000000010584f344:   ldr	x3, [x20]
  0x000000010584f348:   ldr	x8, [x28, #1344]
  0x000000010584f34c:   cmp	sp, x8
  0x000000010584f350:   b.ls	0x000000010584f35c  // b.plast
  0x000000010584f354:   mov	x8, sp
  0x000000010584f358:   str	x8, [x28, #1344]
  0x000000010584f35c:   stp	x29, x30, [sp, #-16]!
  0x000000010584f360:   mov	x29, sp
  0x000000010584f364:   sub	sp, sp, #0x40
  0x000000010584f368:   ldr	x8, [x28, #1336]
  0x000000010584f36c:   str	x8, [sp, #8]
  0x000000010584f370:   mov	x8, sp
  0x000000010584f374:   str	x8, [x28, #1336]
  0x000000010584f378:   str	x1, [sp, #16]
  0x000000010584f37c:   str	w3, [sp, #32]
  0x000000010584f380:   str	xzr, [sp, #24]
  0x000000010584f384:   str	wzr, [sp, #36]
  0x000000010584f388:   str	wzr, [sp, #56]
  0x000000010584f38c:   ldr	x8, [x28, #1344]
  0x000000010584f390:   str	x8, [sp, #40]
  0x000000010584f394:   ldr	x8, [x28, #1360]
  0x000000010584f398:   str	x8, [sp, #48]
  0x000000010584f39c:   str	xzr, [x28, #1344]
  0x000000010584f3a0:   str	xzr, [x28, #1360]
  0x000000010584f3a4:   cbnz	x2, 0x000000010584f420
  0x000000010584f3a8:   bl	0x00000001057e8580          ; ImmutableOopMap {}
                                                            ;   {static_call}
  0x000000010584f3ac:   nop                                 ;   {other}
  0x000000010584f3b0:   movk	xzr, #0x1a4
  0x000000010584f3b4:   movk	xzr, #0x0
  0x000000010584f3b8:   b	0x000000010584f430
  0x000000010584f3bc:   nop
[Verified Entry Point]
  0x000000010584f3c0:   stp	x29, x30, [sp, #-16]!
  0x000000010584f3c4:   mov	x29, sp
  0x000000010584f3c8:   sub	sp, sp, #0x40
  0x000000010584f3cc:   ldr	x8, [x28, #1336]
  0x000000010584f3d0:   str	x8, [sp, #8]
  0x000000010584f3d4:   mov	x8, sp
  0x000000010584f3d8:   str	x8, [x28, #1336]
  0x000000010584f3dc:   str	x1, [sp, #16]
  0x000000010584f3e0:   str	w3, [sp, #32]
  0x000000010584f3e4:   str	xzr, [sp, #24]
  0x000000010584f3e8:   str	wzr, [sp, #36]
  0x000000010584f3ec:   str	wzr, [sp, #56]
  0x000000010584f3f0:   ldr	x8, [x28, #1344]
  0x000000010584f3f4:   str	x8, [sp, #40]
  0x000000010584f3f8:   ldr	x8, [x28, #1360]
  0x000000010584f3fc:   str	x8, [sp, #48]
  0x000000010584f400:   str	xzr, [x28, #1344]
  0x000000010584f404:   str	xzr, [x28, #1360]
  0x000000010584f408:   cbnz	x2, 0x000000010584f420
  0x000000010584f40c:   bl	0x00000001057e8580          ; ImmutableOopMap {}
                                                            ;   {static_call}
  0x000000010584f410:   nop                                 ;   {other}
  0x000000010584f414:   movk	xzr, #0x208
  0x000000010584f418:   movk	xzr, #0x100
  0x000000010584f41c:   b	0x000000010584f430
  0x000000010584f420:   bl	Stub::Cont thaw             ; ImmutableOopMap {}
                                                            ;   {runtime_call StubRoutines (continuation stubs)}
  0x000000010584f424:   nop                                 ;   {other}
  0x000000010584f428:   movk	xzr, #0x21c
  0x000000010584f42c:   movk	xzr, #0x200
  0x000000010584f430:   ldr	x8, [sp, #40]
  0x000000010584f434:   str	x8, [x28, #1344]
  0x000000010584f438:   ldr	x8, [sp, #48]
  0x000000010584f43c:   str	x8, [x28, #1360]
  0x000000010584f440:   ldr	x9, [sp, #8]
  0x000000010584f444:   str	x9, [x28, #1336]
  0x000000010584f448:   add	x29, sp, #0x40
  0x000000010584f44c:   mov	sp, x29
  0x000000010584f450:   ldp	x29, x30, [sp], #16
  0x000000010584f454:   ret
[Exception Handler]
  0x000000010584f458:   mov	x19, x0
  0x000000010584f45c:   ldr	x8, [sp, #40]
  0x000000010584f460:   str	x8, [x28, #1344]
  0x000000010584f464:   ldr	x8, [sp, #48]
  0x000000010584f468:   str	x8, [x28, #1360]
  0x000000010584f46c:   ldr	x9, [sp, #8]
  0x000000010584f470:   str	x9, [x28, #1336]
  0x000000010584f474:   add	x29, sp, #0x40
  0x000000010584f478:   ldr	x1, [x29, #8]
  0x000000010584f47c:   mov	x0, x28
  0x000000010584f480:   stp	x8, x12, [sp, #-16]!
  0x000000010584f484:   mov	x8, #0x7460                	// #29792
  0x000000010584f488:   movk	x8, #0x4e8, lsl #16
  0x000000010584f48c:   movk	x8, #0x1, lsl #32
  0x000000010584f490:   blr	x8
  0x000000010584f494:   ldp	x8, x12, [sp], #16
  0x000000010584f498:   mov	x1, x0
  0x000000010584f49c:   mov	x0, x19
  0x000000010584f4a0:   mov	sp, x29
  0x000000010584f4a4:   ldp	x29, x30, [sp], #16
  0x000000010584f4a8:   mov	x3, x30
  0x000000010584f4ac:   br	x1
[Stub Code]
  0x000000010584f4b0:   isb                                 ;   {no_reloc}
  0x000000010584f4b4:   mov	x12, #0x0                   	// #0
                                                            ;   {metadata(nullptr)}
  0x000000010584f4b8:   movk	x12, #0x0, lsl #16
  0x000000010584f4bc:   movk	x12, #0x0, lsl #32
  0x000000010584f4c0:   mov	x8, #0x0                   	// #0
  0x000000010584f4c4:   movk	x8, #0x0, lsl #16
  0x000000010584f4c8:   movk	x8, #0x0, lsl #32
  0x000000010584f4cc:   br	x8
  0x000000010584f4d0:   isb                                 ;   {static_stub}
  0x000000010584f4d4:   mov	x12, #0x0                   	// #0
                                                            ;   {metadata(nullptr)}
  0x000000010584f4d8:   movk	x12, #0x0, lsl #16
  0x000000010584f4dc:   movk	x12, #0x0, lsl #32
  0x000000010584f4e0:   mov	x8, #0x0                   	// #0
  0x000000010584f4e4:   movk	x8, #0x0, lsl #16
  0x000000010584f4e8:   movk	x8, #0x0, lsl #32
  0x000000010584f4ec:   br	x8
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 205   25     n       jdk.internal.vm.Continuation::doYield (native)
 total in heap  [0x000000010584f508,0x000000010584f6a8] = 416
 relocation     [0x000000010584f5e0,0x000000010584f5e8] = 8
 main code      [0x000000010584f600,0x000000010584f6a8] = 168

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015008c1e0} 'doYield' '()I' in 'jdk/internal/vm/Continuation'
  #           [sp+0x10]  (sp of caller)
  0x000000010584f600:   stp	x29, x30, [sp, #-16]!
  0x000000010584f604:   mov	x29, sp
  0x000000010584f608:   mov	x1, sp
  0x000000010584f60c:   nop                                 ;   {other}
  0x000000010584f610:   movk	xzr, #0x104
  0x000000010584f614:   movk	xzr, #0x0
  0x000000010584f618:   mov	x0, x28
  0x000000010584f61c:   adr	x8, 0x000000010584f60c
  0x000000010584f620:   str	x8, [x28, #936]
  0x000000010584f624:   mov	x8, sp
  0x000000010584f628:   str	x8, [x28, #928]
  0x000000010584f62c:   str	x29, [x28, #944]
  0x000000010584f630:   stp	x8, x12, [sp, #-16]!
  0x000000010584f634:   mov	x8, #0xdb70                	// #56176
  0x000000010584f638:   movk	x8, #0x487, lsl #16
  0x000000010584f63c:   movk	x8, #0x1, lsl #32
  0x000000010584f640:   blr	x8
  0x000000010584f644:   ldp	x8, x12, [sp], #16
  0x000000010584f648:   str	xzr, [x28, #928]
  0x000000010584f64c:   str	xzr, [x28, #944]
  0x000000010584f650:   str	xzr, [x28, #936]
  0x000000010584f654:   cbnz	x0, 0x000000010584f67c
  0x000000010584f658:   ldr	x8, [x28, #1336]
  0x000000010584f65c:   mov	sp, x8
  0x000000010584f660:   ldr	x8, [sp, #40]
  0x000000010584f664:   str	x8, [x28, #1344]
  0x000000010584f668:   ldr	x8, [sp, #48]
  0x000000010584f66c:   str	x8, [x28, #1360]
  0x000000010584f670:   ldr	x9, [sp, #8]
  0x000000010584f674:   str	x9, [x28, #1336]
  0x000000010584f678:   add	x29, sp, #0x40
  0x000000010584f67c:   ldr	x8, [x28, #8]
  0x000000010584f680:   cbz	x8, 0x000000010584f69c
  0x000000010584f684:   mov	sp, x29
  0x000000010584f688:   ldp	x29, x30, [sp], #16
  0x000000010584f68c:   mov	x8, #0xc040                	// #49216
                                                            ;   {runtime_call StubRoutines (initial stubs)}
  0x000000010584f690:   movk	x8, #0x57a, lsl #16
  0x000000010584f694:   movk	x8, #0x1, lsl #32
  0x000000010584f698:   br	x8
  0x000000010584f69c:   mov	sp, x29
  0x000000010584f6a0:   ldp	x29, x30, [sp], #16
  0x000000010584f6a4:   ret
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 271   26     n       java.lang.invoke.MethodHandle::linkToStatic(LLL)V (native)
 total in heap  [0x0000000105852908,0x0000000105852a20] = 280
 relocation     [0x00000001058529e0,0x00000001058529e8] = 8
 main code      [0x0000000105852a00,0x0000000105852a20] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150679918} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105852a00:   nop
  0x0000000105852a04:   ldr	w12, [x3, #36]
  0x0000000105852a08:   lsl	x12, x12, #3
  0x0000000105852a0c:   ldr	x12, [x12, #16]
  0x0000000105852a10:   cbz	x12, 0x0000000105852a1c
  0x0000000105852a14:   ldr	x8, [x12, #64]
  0x0000000105852a18:   br	x8
  0x0000000105852a1c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 272   27     n       java.lang.invoke.MethodHandle::invokeBasic(LL)V (native)
 total in heap  [0x0000000105852c08,0x0000000105852d30] = 296
 relocation     [0x0000000105852ce0,0x0000000105852ce8] = 8
 main code      [0x0000000105852d00,0x0000000105852d30] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150679a30} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;)V' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000105852d00:   nop
  0x0000000105852d04:   ldr	w12, [x1, #20]
  0x0000000105852d08:   lsl	x12, x12, #3
  0x0000000105852d0c:   ldr	w12, [x12, #40]
  0x0000000105852d10:   lsl	x12, x12, #3
  0x0000000105852d14:   ldr	w12, [x12, #36]
  0x0000000105852d18:   lsl	x12, x12, #3
  0x0000000105852d1c:   ldr	x12, [x12, #16]
  0x0000000105852d20:   cbz	x12, 0x0000000105852d2c
  0x0000000105852d24:   ldr	x8, [x12, #64]
  0x0000000105852d28:   br	x8
  0x0000000105852d2c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 275   28     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLL)L (native)
 total in heap  [0x0000000105852f08,0x0000000105853020] = 280
 relocation     [0x0000000105852fe0,0x0000000105852fe8] = 8
 main code      [0x0000000105853000,0x0000000105853020] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067d420} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105853000:   nop
  0x0000000105853004:   ldr	w12, [x5, #36]
  0x0000000105853008:   lsl	x12, x12, #3
  0x000000010585300c:   ldr	x12, [x12, #16]
  0x0000000105853010:   cbz	x12, 0x000000010585301c
  0x0000000105853014:   ldr	x8, [x12, #64]
  0x0000000105853018:   br	x8
  0x000000010585301c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 276   29     n       java.lang.invoke.MethodHandle::invokeBasic(LLLL)L (native)
 total in heap  [0x0000000105853208,0x0000000105853330] = 296
 relocation     [0x00000001058532e0,0x00000001058532e8] = 8
 main code      [0x0000000105853300,0x0000000105853330] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067d8b0} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105853300:   nop
  0x0000000105853304:   ldr	w12, [x1, #20]
  0x0000000105853308:   lsl	x12, x12, #3
  0x000000010585330c:   ldr	w12, [x12, #40]
  0x0000000105853310:   lsl	x12, x12, #3
  0x0000000105853314:   ldr	w12, [x12, #36]
  0x0000000105853318:   lsl	x12, x12, #3
  0x000000010585331c:   ldr	x12, [x12, #16]
  0x0000000105853320:   cbz	x12, 0x000000010585332c
  0x0000000105853324:   ldr	x8, [x12, #64]
  0x0000000105853328:   br	x8
  0x000000010585332c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 279   30     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLLL)L (native)
 total in heap  [0x0000000105853508,0x0000000105853620] = 280
 relocation     [0x00000001058535e0,0x00000001058535e8] = 8
 main code      [0x0000000105853600,0x0000000105853620] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067f298} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105853600:   nop
  0x0000000105853604:   ldr	w12, [x6, #36]
  0x0000000105853608:   lsl	x12, x12, #3
  0x000000010585360c:   ldr	x12, [x12, #16]
  0x0000000105853610:   cbz	x12, 0x000000010585361c
  0x0000000105853614:   ldr	x8, [x12, #64]
  0x0000000105853618:   br	x8
  0x000000010585361c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 280   31     n       java.lang.invoke.MethodHandle::invokeBasic(LLLLL)L (native)
 total in heap  [0x0000000105853808,0x0000000105853930] = 296
 relocation     [0x00000001058538e0,0x00000001058538e8] = 8
 main code      [0x0000000105853900,0x0000000105853930] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067f560} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105853900:   nop
  0x0000000105853904:   ldr	w12, [x1, #20]
  0x0000000105853908:   lsl	x12, x12, #3
  0x000000010585390c:   ldr	w12, [x12, #40]
  0x0000000105853910:   lsl	x12, x12, #3
  0x0000000105853914:   ldr	w12, [x12, #36]
  0x0000000105853918:   lsl	x12, x12, #3
  0x000000010585391c:   ldr	x12, [x12, #16]
  0x0000000105853920:   cbz	x12, 0x000000010585392c
  0x0000000105853924:   ldr	x8, [x12, #64]
  0x0000000105853928:   br	x8
  0x000000010585392c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 281   32     n       java.lang.invoke.MethodHandle::invokeBasic(LLL)L (native)
 total in heap  [0x0000000105853b08,0x0000000105853c30] = 296
 relocation     [0x0000000105853be0,0x0000000105853be8] = 8
 main code      [0x0000000105853c00,0x0000000105853c30] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067f828} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4 
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x0000000105853c00:   nop
  0x0000000105853c04:   ldr	w12, [x1, #20]
  0x0000000105853c08:   lsl	x12, x12, #3
  0x0000000105853c0c:   ldr	w12, [x12, #40]
  0x0000000105853c10:   lsl	x12, x12, #3
  0x0000000105853c14:   ldr	w12, [x12, #36]
  0x0000000105853c18:   lsl	x12, x12, #3
  0x0000000105853c1c:   ldr	x12, [x12, #16]
  0x0000000105853c20:   cbz	x12, 0x0000000105853c2c
  0x0000000105853c24:   ldr	x8, [x12, #64]
  0x0000000105853c28:   br	x8
  0x0000000105853c2c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 281   33     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLLL)L (native)
 total in heap  [0x0000000105853e08,0x0000000105853f28] = 288
 relocation     [0x0000000105853ee0,0x0000000105853ee8] = 8
 main code      [0x0000000105853f00,0x0000000105853f24] = 36
 stub code      [0x0000000105853f24,0x0000000105853f28] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x000000015067f940} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105853f00:   nop
  0x0000000105853f04:   ldr	xzr, [x1]
  0x0000000105853f08:   ldr	w12, [x5, #36]
  0x0000000105853f0c:   lsl	x12, x12, #3
  0x0000000105853f10:   ldr	x12, [x12, #16]
  0x0000000105853f14:   cbz	x12, 0x0000000105853f20
  0x0000000105853f18:   ldr	x8, [x12, #64]
  0x0000000105853f1c:   br	x8
  0x0000000105853f20:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x0000000105853f24:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 306   34     n       java.lang.invoke.MethodHandle::linkToStatic(LL)V (native)
 total in heap  [0x0000000105856088,0x00000001058561a0] = 280
 relocation     [0x0000000105856160,0x0000000105856168] = 8
 main code      [0x0000000105856180,0x00000001058561a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001506efa88} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/invoke/MemberName;)V' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105856180:   nop
  0x0000000105856184:   ldr	w12, [x2, #36]
  0x0000000105856188:   lsl	x12, x12, #3
  0x000000010585618c:   ldr	x12, [x12, #16]
  0x0000000105856190:   cbz	x12, 0x000000010585619c
  0x0000000105856194:   ldr	x8, [x12, #64]
  0x0000000105856198:   br	x8
  0x000000010585619c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 314   35     n       java.lang.invoke.MethodHandle::linkToStatic(IL)I (native)
 total in heap  [0x0000000105856388,0x00000001058564a0] = 280
 relocation     [0x0000000105856460,0x0000000105856468] = 8
 main code      [0x0000000105856480,0x00000001058564a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x0000000150794f78} 'linkToStatic' '(ILjava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1   = int
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105856480:   nop
  0x0000000105856484:   ldr	w12, [x2, #36]
  0x0000000105856488:   lsl	x12, x12, #3
  0x000000010585648c:   ldr	x12, [x12, #16]
  0x0000000105856490:   cbz	x12, 0x000000010585649c
  0x0000000105856494:   ldr	x8, [x12, #64]
  0x0000000105856498:   br	x8
  0x000000010585649c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 321   36     n       java.lang.invoke.MethodHandle::linkToStatic(LLLLL)I (native)
 total in heap  [0x0000000105857488,0x00000001058575a0] = 280
 relocation     [0x0000000105857560,0x0000000105857568] = 8
 main code      [0x0000000105857580,0x00000001058575a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507bec90} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)I' in 'java/lang/invoke/MethodHandle'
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
  0x0000000105857580:   nop
  0x0000000105857584:   ldr	w12, [x5, #36]
  0x0000000105857588:   lsl	x12, x12, #3
  0x000000010585758c:   ldr	x12, [x12, #16]
  0x0000000105857590:   cbz	x12, 0x000000010585759c
  0x0000000105857594:   ldr	x8, [x12, #64]
  0x0000000105857598:   br	x8
  0x000000010585759c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

============================= C2-compiled nmethod ==============================
----------------------------------- Assembly -----------------------------------

Compiled method (c2) 326   37             java.lang.AbstractStringBuilder::appendNull (54 bytes)
 total in heap  [0x000000010585d188,0x000000010585d7d0] = 1608
 relocation     [0x000000010585d260,0x000000010585d2c0] = 96
 main code      [0x000000010585d2c0,0x000000010585d768] = 1192
 stub code      [0x000000010585d768,0x000000010585d798] = 48
 metadata       [0x000000010585d798,0x000000010585d7d0] = 56
 immutable data [0x0000000133056c00,0x0000000133057158] = 1368
 dependencies   [0x0000000133056c00,0x0000000133056c10] = 16
 nul chk table  [0x0000000133056c10,0x0000000133056c28] = 24
 handler table  [0x0000000133056c28,0x0000000133056c58] = 48
 scopes pcs     [0x0000000133056c58,0x0000000133056f78] = 800
 scopes data    [0x0000000133056f78,0x0000000133057158] = 480

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Instructions begin]
  0x000000010585d2c0:   nop
  0x000000010585d2c4:   nop
  0x000000010585d2c8:   nop
[Entry Point]
  # {method} {0x00000001500cefa0} 'appendNull' '()Ljava/lang/AbstractStringBuilder;' in 'java/lang/AbstractStringBuilder'
  #           [sp+0x50]  (sp of caller)
  0x000000010585d2cc:   ldr	w8, [x1, #8]
  0x000000010585d2d0:   ldr	w10, [x9, #8]
  0x000000010585d2d4:   cmp	w8, w10
  0x000000010585d2d8:   b.eq	0x000000010585d2e0  // b.none
  0x000000010585d2dc:   b	0x00000001057e7c80          ;   {runtime_call ic_miss_stub}
[Verified Entry Point]
  0x000000010585d2e0:   nop
  0x000000010585d2e4:   sub	x9, sp, #0x14, lsl #12
  0x000000010585d2e8:   str	xzr, [x9]
  0x000000010585d2ec:   sub	sp, sp, #0x50
  0x000000010585d2f0:   stp	x29, x30, [sp, #64]
  0x000000010585d2f4:   ldr	w8, 0x000000010585d764
  0x000000010585d2f8:   ldr	w9, [x28, #32]
  0x000000010585d2fc:   cmp	x8, x9
  0x000000010585d300:   b.ne	0x000000010585d750  // b.any;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::appendNull@-1 (line 711)
  0x000000010585d304:   ldr	w10, [x1, #20]
  0x000000010585d308:   mov	x19, x1
  0x000000010585d30c:   lsl	x14, x10, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@1 (line 316)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d310:   ldr	w16, [x14, #12]             ; implicit exception: dispatches to 0x000000010585d700
                                                            ;*arraylength {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 316)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d314:   ldrsb	w12, [x1, #16]              ;*getfield coder {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@6 (line 316)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d318:   ldr	w15, [x1, #12]              ;*getfield count {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@1 (line 711)
  0x000000010585d31c:   asr	w11, w16, w12
  0x000000010585d320:   sub	w13, w15, w11
  0x000000010585d324:   add	w11, w13, #0x4
  0x000000010585d328:   add	w17, w15, #0x4              ;*iadd {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@8 (line 712)
  0x000000010585d32c:   cmp	w11, #0x0
  0x000000010585d330:   b.gt	0x000000010585d390
  0x000000010585d334:   lsl	x13, x10, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 713)
  0x000000010585d338:   cbz	w12, 0x000000010585d638     ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@21 (line 714)
  0x000000010585d33c:   lsl	w14, w15, #1                ;*ishl {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@38 (line 721)
  0x000000010585d340:   ldr	w11, [x13, #12]             ; implicit exception: dispatches to 0x000000010585d714
  0x000000010585d344:   add	w10, w14, #0x7
  0x000000010585d348:   cmp	w14, w11
  0x000000010585d34c:   b.cs	0x000000010585d5ec  // b.hs, b.nlast
  0x000000010585d350:   add	x12, x13, w14, sxtw         ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@5 (line 102)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
  0x000000010585d354:   cmp	w10, w11
  0x000000010585d358:   b.cs	0x000000010585d60c  // b.hs, b.nlast
  0x000000010585d35c:   mov	x10, #0x6e                  	// #110
  0x000000010585d360:   movk	x10, #0x75, lsl #16
  0x000000010585d364:   movk	x10, #0x6c, lsl #32
  0x000000010585d368:   movk	x10, #0x6c, lsl #48
  0x000000010585d36c:   str	x10, [x12, #16]             ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@84 (line 109)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
  0x000000010585d370:   str	w17, [x19, #12]             ;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::appendNull@-1 (line 711)
  0x000000010585d374:   mov	x0, x19
  0x000000010585d378:   ldp	x29, x30, [sp, #64]
  0x000000010585d37c:   add	sp, sp, #0x50
  0x000000010585d380:   ldr	x8, [x28, #1096]            ;   {poll_return}
  0x000000010585d384:   cmp	sp, x8
  0x000000010585d388:   b.hi	0x000000010585d744  // b.pmore
  0x000000010585d38c:   ret
  0x000000010585d390:   stp	w16, w17, [sp]
  0x000000010585d394:   str	x14, [sp, #8]
  0x000000010585d398:   str	w15, [sp, #20]
  0x000000010585d39c:   mov	x29, x1
  0x000000010585d3a0:   mov	w2, w17
  0x000000010585d3a4:   bl	0x00000001057e7f80          ; ImmutableOopMap {rfp=Oop [8]=Oop }
                                                            ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 319)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
                                                            ;   {optimized virtual_call}
  0x000000010585d3a8:   nop                                 ;   {other}
  0x000000010585d3ac:   movk	xzr, #0x220
  0x000000010585d3b0:   movk	xzr, #0x0                   ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 319)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3b4:   mov	x19, x29
  0x000000010585d3b8:   ldrsb	w10, [x19, #16]
  0x000000010585d3bc:   lsl	w14, w0, w10                ;*ishl {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@31 (line 319)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3c0:   ldr	w13, [sp]
  0x000000010585d3c4:   cmp	w13, w14
  0x000000010585d3c8:   csel	w29, w13, w14, lt  // lt = tstop;*invokestatic min {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@25 (line 3542)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3cc:   cmp	w14, w13
  0x000000010585d3d0:   b.eq	0x000000010585d6e0  // b.none;*if_icmpne {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3d4:   mov	w12, w14
  0x000000010585d3d8:   mov	x10, #0x17                  	// #23
  0x000000010585d3dc:   add	x12, x10, w12, sxtw         ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3e0:   cmp	w13, w29
  0x000000010585d3e4:   b.cc	0x000000010585d694  // b.lo, b.ul, b.last
  0x000000010585d3e8:   cmp	w14, w29
  0x000000010585d3ec:   b.cc	0x000000010585d694  // b.lo, b.ul, b.last
                                                            ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@28 (line 3541)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3f0:   and	x13, x12, #0xfffffffffffffff8;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d3f4:   cmp	w14, #0x100, lsl #12
  0x000000010585d3f8:   b.hi	0x000000010585d5ac  // b.pmore
  0x000000010585d3fc:   ldr	x20, [x28, #440]
  0x000000010585d400:   ldr	x11, [x28, #456]
  0x000000010585d404:   add	x10, x20, x13
  0x000000010585d408:   cmp	x10, x11
  0x000000010585d40c:   b.cs	0x000000010585d5ac  // b.hs, b.nlast
                                                            ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d410:   orr	x11, xzr, #0x1
  0x000000010585d414:   str	x10, [x28, #440]
  0x000000010585d418:   str	x11, [x20]
  0x000000010585d41c:   mov	x11, #0x40000               	// #262144
                                                            ;   {metadata({type array byte})}
  0x000000010585d420:   movk	x11, #0xa00
  0x000000010585d424:   prfm	pstl1keep, [x10, #384]
  0x000000010585d428:   str	w11, [x20, #8]
  0x000000010585d42c:   prfm	pstl1keep, [x10, #512]
  0x000000010585d430:   str	w14, [x20, #12]
  0x000000010585d434:   prfm	pstl1keep, [x10, #640]      ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d438:   lsr	x11, x12, #3
  0x000000010585d43c:   add	x1, x20, #0x10
  0x000000010585d440:   lsr	x21, x20, #3
  0x000000010585d444:   cbz	w29, 0x000000010585d660
  0x000000010585d448:   ldr	x10, [sp, #8]
  0x000000010585d44c:   add	x0, x10, #0x10
  0x000000010585d450:   cmp	w29, w14
  0x000000010585d454:   b.lt	0x000000010585d4c8  // b.tstop
  0x000000010585d458:   sub	x10, x13, #0x10
  0x000000010585d45c:   lsr	x2, x10, #3
  0x000000010585d460:   bl	Stub::arrayof_jlong_disjoint_arraycopy
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010585d464:   nop                                 ;   {other}
  0x000000010585d468:   movk	xzr, #0x0
  0x000000010585d46c:   movk	xzr, #0x0
  0x000000010585d470:   dmb	ishst
  0x000000010585d474:   ldrsb	w10, [x28, #56]
  0x000000010585d478:   cbnz	w10, 0x000000010585d518
  0x000000010585d47c:   mov	x10, x19
  0x000000010585d480:   mov	x11, x20
  0x000000010585d484:   eor	x11, x11, x10
  0x000000010585d488:   lsr	x11, x11, #23
  0x000000010585d48c:   str	w21, [x19, #20]
  0x000000010585d490:   cbz	x11, 0x000000010585d4b4
  0x000000010585d494:   lsr	x10, x10, #9
  0x000000010585d498:   mov	x11, #0xc000                	// #49152
  0x000000010585d49c:   movk	x11, #0x87a, lsl #16
  0x000000010585d4a0:   movk	x11, #0x1, lsl #32
  0x000000010585d4a4:   add	x0, x11, x10
  0x000000010585d4a8:   ldrsb	w10, [x0]
  0x000000010585d4ac:   cmp	w10, #0x2
  0x000000010585d4b0:   b.ne	0x000000010585d544  // b.any;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 713)
  0x000000010585d4b4:   lsr	x10, x20, #3
  0x000000010585d4b8:   ldrsb	w12, [x19, #16]             ;*getfield coder {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::isLatin1@7 (line 1791)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 714)
  0x000000010585d4bc:   ldr	w17, [sp, #4]
  0x000000010585d4c0:   ldr	w15, [sp, #20]
  0x000000010585d4c4:   b	0x000000010585d334
  0x000000010585d4c8:   sxtw	x2, w29
  0x000000010585d4cc:   add	x12, x2, #0x10
  0x000000010585d4d0:   and	x10, x12, #0xfffffffffffffff8
  0x000000010585d4d4:   add	x10, x20, x10
  0x000000010585d4d8:   sub	x11, x11, x12, lsr #3
  0x000000010585d4dc:   subs	x8, x11, #0x8
  0x000000010585d4e0:   b.cc	0x000000010585d4e8  // b.lo, b.ul, b.last
  0x000000010585d4e4:   bl	Stub::zero_blocks           ;   {runtime_call StubRoutines (final stubs)}
  0x000000010585d4e8:   tbz	w11, #2, 0x000000010585d4f4
  0x000000010585d4ec:   stp	xzr, xzr, [x10], #16
  0x000000010585d4f0:   stp	xzr, xzr, [x10], #16
  0x000000010585d4f4:   tbz	w11, #1, 0x000000010585d4fc
  0x000000010585d4f8:   stp	xzr, xzr, [x10], #16
  0x000000010585d4fc:   tbz	w11, #0, 0x000000010585d504
  0x000000010585d500:   str	xzr, [x10]
  0x000000010585d504:   bl	Stub::arrayof_jbyte_disjoint_arraycopy
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010585d508:   nop                                 ;   {other}
  0x000000010585d50c:   movk	xzr, #0x0
  0x000000010585d510:   movk	xzr, #0x0
  0x000000010585d514:   b	0x000000010585d470
  0x000000010585d518:   ldr	w11, [x19, #20]
  0x000000010585d51c:   lsl	x0, x11, #3
  0x000000010585d520:   cbz	x0, 0x000000010585d47c
  0x000000010585d524:   ldr	x10, [x28, #40]
  0x000000010585d528:   cbz	x10, 0x000000010585d6b0
  0x000000010585d52c:   ldr	x11, [x28, #48]
  0x000000010585d530:   sub	x12, x10, #0x8
  0x000000010585d534:   add	x10, x11, x10
  0x000000010585d538:   stur	x0, [x10, #-8]
  0x000000010585d53c:   str	x12, [x28, #40]
  0x000000010585d540:   b	0x000000010585d47c
  0x000000010585d544:   ldp	x10, x11, [x28, #64]
  0x000000010585d548:   dmb	ish
  0x000000010585d54c:   ldrsb	w12, [x0]
  0x000000010585d550:   cbz	w12, 0x000000010585d59c
  0x000000010585d554:   strb	wzr, [x0]
  0x000000010585d558:   cbz	x10, 0x000000010585d570
  0x000000010585d55c:   sub	x12, x10, #0x8
  0x000000010585d560:   add	x10, x11, x10
  0x000000010585d564:   stur	x0, [x10, #-8]
  0x000000010585d568:   str	x12, [x28, #64]
  0x000000010585d56c:   b	0x000000010585d59c
  0x000000010585d570:   mov	x1, x28
  0x000000010585d574:   adr	x9, 0x000000010585d58c
  0x000000010585d578:   mov	x8, #0x6ae4                	// #27364
                                                            ;   {runtime_call G1BarrierSetRuntime::write_ref_field_post_entry(unsigned char volatile*, JavaThread*)}
  0x000000010585d57c:   movk	x8, #0x494, lsl #16
  0x000000010585d580:   movk	x8, #0x1, lsl #32
  0x000000010585d584:   stp	xzr, x9, [sp, #-16]!
  0x000000010585d588:   blr	x8
  0x000000010585d58c:   nop                                 ;   {other}
  0x000000010585d590:   movk	xzr, #0x0
  0x000000010585d594:   movk	xzr, #0x0
  0x000000010585d598:   add	sp, sp, #0x10               ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d59c:   ldr	w11, [x19, #20]
  0x000000010585d5a0:   lsl	x10, x11, #3                ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 713)
  0x000000010585d5a4:   mov	x20, x10
  0x000000010585d5a8:   b	0x000000010585d4b4
  0x000000010585d5ac:   str	w14, [sp]
  0x000000010585d5b0:   stp	x19, x12, [sp, #24]
  0x000000010585d5b4:   str	x13, [sp, #40]
  0x000000010585d5b8:   mov	x1, #0xa00                 	// #2560
                                                            ;   {metadata({type array byte})}
  0x000000010585d5bc:   movk	x1, #0x4, lsl #16
  0x000000010585d5c0:   movk	x1, #0x3ffc, lsl #32
  0x000000010585d5c4:   mov	w2, w14
  0x000000010585d5c8:   bl	0x000000010582cf00          ; ImmutableOopMap {[8]=Oop [24]=Oop }
                                                            ;*newarray {reexecute=0 rethrow=0 return_oop=1}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
                                                            ;   {runtime_call _new_array_nozero_Java}
  0x000000010585d5cc:   nop                                 ;   {other}
  0x000000010585d5d0:   movk	xzr, #0x444
  0x000000010585d5d4:   movk	xzr, #0x100                 ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d5d8:   ldr	w14, [sp]
  0x000000010585d5dc:   ldr	x19, [sp, #24]
  0x000000010585d5e0:   mov	x20, x0
  0x000000010585d5e4:   ldp	x12, x13, [sp, #32]
  0x000000010585d5e8:   b	0x000000010585d438
  0x000000010585d5ec:   stp	w15, w14, [sp]
  0x000000010585d5f0:   str	x13, [sp, #8]
  0x000000010585d5f4:   mov	w1, #0xffffffe4            	// #-28
  0x000000010585d5f8:   mov	x29, x19
  0x000000010585d5fc:   bl	0x00000001057eed00          ; ImmutableOopMap {rfp=Oop [8]=Oop }
                                                            ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@5 (line 102)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d600:   nop                                 ;   {other}
  0x000000010585d604:   movk	xzr, #0x478
  0x000000010585d608:   movk	xzr, #0x200
  0x000000010585d60c:   mov	w11, #0x6e                  	// #110
  0x000000010585d610:   strb	w11, [x12, #16]             ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@16 (line 103)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
  0x000000010585d614:   add	w29, w14, #0x1              ;*iadd {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@9 (line 103)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
  0x000000010585d618:   mov	w1, #0xffffffe4            	// #-28
  0x000000010585d61c:   str	x19, [sp]
  0x000000010585d620:   stp	w15, w14, [sp, #8]
  0x000000010585d624:   str	x13, [sp, #16]
  0x000000010585d628:   bl	0x00000001057eed00          ; ImmutableOopMap {[0]=Oop [16]=Oop }
                                                            ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@16 (line 103)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d62c:   nop                                 ;   {other}
  0x000000010585d630:   movk	xzr, #0x4a4
  0x000000010585d634:   movk	xzr, #0x300                 ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@16 (line 103)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
  0x000000010585d638:   cmp	w12, #0x0                   ;*invokevirtual isLatin1 {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 714)
  0x000000010585d63c:   cset	w29, eq  // eq = none       ;*ireturn {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::isLatin1@18 (line 1791)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@18 (line 714)
  0x000000010585d640:   mov	w1, #0xffffff45            	// #-187
  0x000000010585d644:   str	x19, [sp]
  0x000000010585d648:   str	w15, [sp, #8]
  0x000000010585d64c:   str	x13, [sp, #16]
  0x000000010585d650:   bl	0x00000001057eed00          ; ImmutableOopMap {[0]=Oop [16]=Oop }
                                                            ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.lang.AbstractStringBuilder::appendNull@21 (line 714)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d654:   nop                                 ;   {other}
  0x000000010585d658:   movk	xzr, #0x4cc
  0x000000010585d65c:   movk	xzr, #0x400                 ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@21 (line 714)
  0x000000010585d660:   mov	x10, x1
  0x000000010585d664:   sub	x11, x11, #0x2
  0x000000010585d668:   subs	x8, x11, #0x8
  0x000000010585d66c:   b.cc	0x000000010585d674  // b.lo, b.ul, b.last
  0x000000010585d670:   bl	Stub::zero_blocks           ;   {runtime_call StubRoutines (final stubs)}
  0x000000010585d674:   tbz	w11, #2, 0x000000010585d680
  0x000000010585d678:   stp	xzr, xzr, [x10], #16
  0x000000010585d67c:   stp	xzr, xzr, [x10], #16
  0x000000010585d680:   tbz	w11, #1, 0x000000010585d688
  0x000000010585d684:   stp	xzr, xzr, [x10], #16
  0x000000010585d688:   tbz	w11, #0, 0x000000010585d690
  0x000000010585d68c:   str	xzr, [x10]
  0x000000010585d690:   b	0x000000010585d470          ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@28 (line 3541)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d694:   mov	w1, #0xffffffcc            	// #-52
  0x000000010585d698:   str	x19, [sp]
  0x000000010585d69c:   str	w14, [sp, #16]
  0x000000010585d6a0:   bl	0x00000001057eed00          ; ImmutableOopMap {[0]=Oop [8]=Oop }
                                                            ;*newarray {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d6a4:   nop                                 ;   {other}
  0x000000010585d6a8:   movk	xzr, #0x51c
  0x000000010585d6ac:   movk	xzr, #0x500
  0x000000010585d6b0:   mov	x1, x28
  0x000000010585d6b4:   adr	x9, 0x000000010585d6cc
  0x000000010585d6b8:   mov	x8, #0x6abc                	// #27324
                                                            ;   {runtime_call G1BarrierSetRuntime::write_ref_field_pre_entry(oopDesc*, JavaThread*)}
  0x000000010585d6bc:   movk	x8, #0x494, lsl #16
  0x000000010585d6c0:   movk	x8, #0x1, lsl #32
  0x000000010585d6c4:   stp	xzr, x9, [sp, #-16]!
  0x000000010585d6c8:   blr	x8
  0x000000010585d6cc:   nop                                 ;   {other}
  0x000000010585d6d0:   movk	xzr, #0x0
  0x000000010585d6d4:   movk	xzr, #0x0
  0x000000010585d6d8:   add	sp, sp, #0x10               ;*putfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@35 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d6dc:   b	0x000000010585d47c
  0x000000010585d6e0:   mov	w1, #0xffffff45            	// #-187
  0x000000010585d6e4:   str	x19, [sp]
  0x000000010585d6e8:   str	w13, [sp, #16]
  0x000000010585d6ec:   str	w14, [sp, #24]
  0x000000010585d6f0:   bl	0x00000001057eed00          ; ImmutableOopMap {[0]=Oop [8]=Oop }
                                                            ;*if_icmpne {reexecute=1 rethrow=0 return_oop=0}
                                                            ; - (reexecute) java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d6f4:   nop                                 ;   {other}
  0x000000010585d6f8:   movk	xzr, #0x56c
  0x000000010585d6fc:   movk	xzr, #0x600                 ;*if_icmpne {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@3 (line 3537)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d700:   mov	w1, #0xfffffff6            	// #-10
  0x000000010585d704:   bl	0x00000001057eed00          ; ImmutableOopMap {}
                                                            ;*arraylength {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@4 (line 316)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d708:   nop                                 ;   {other}
  0x000000010585d70c:   movk	xzr, #0x580
  0x000000010585d710:   movk	xzr, #0x700
  0x000000010585d714:   mov	w29, w14
  0x000000010585d718:   mov	w1, #0xfffffff6            	// #-10
  0x000000010585d71c:   bl	0x00000001057eed00          ; ImmutableOopMap {}
                                                            ;*bastore {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::setLong@5 (line 102)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@42 (line 721)
                                                            ;   {runtime_call UncommonTrapBlob}
  0x000000010585d720:   nop                                 ;   {other}
  0x000000010585d724:   movk	xzr, #0x598
  0x000000010585d728:   movk	xzr, #0x800                 ;*newarray {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.util.Arrays::copyOf@15 (line 3540)
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@32 (line 318)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d72c:   mov	x1, x0
  0x000000010585d730:   b	0x000000010585d738          ;*invokevirtual newCapacity {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@24 (line 319)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d734:   mov	x1, x0                      ;*synchronization entry
                                                            ; - java.lang.AbstractStringBuilder::ensureCapacityInternal@-1 (line 316)
                                                            ; - java.lang.AbstractStringBuilder::appendNull@9 (line 712)
  0x000000010585d738:   ldp	x29, x30, [sp, #64]
  0x000000010585d73c:   add	sp, sp, #0x50
  0x000000010585d740:   b	0x0000000105833f00          ;*getfield value {reexecute=0 rethrow=0 return_oop=0}
                                                            ; - java.lang.AbstractStringBuilder::appendNull@13 (line 713)
                                                            ;   {runtime_call _rethrow_Java}
  0x000000010585d744:   adr	x8, 0x000000010585d380      ;   {internal_word}
  0x000000010585d748:   str	x8, [x28, #1120]
  0x000000010585d74c:   b	0x00000001057ee680          ;   {runtime_call SafepointBlob}
  0x000000010585d750:   mov	x8, #0x16c0                	// #5824
                                                            ;   {runtime_call StubRoutines (final stubs)}
  0x000000010585d754:   movk	x8, #0x57f, lsl #16
  0x000000010585d758:   movk	x8, #0x1, lsl #32
  0x000000010585d75c:   blr	x8
  0x000000010585d760:   b	0x000000010585d304
  0x000000010585d764:   udf	#1                          ;   {other}
[Stub Code]
  0x000000010585d768:   isb                                 ;   {no_reloc}
  0x000000010585d76c:   mov	x12, #0x0                   	// #0
                                                            ;   {metadata(nullptr)}
  0x000000010585d770:   movk	x12, #0x0, lsl #16
  0x000000010585d774:   movk	x12, #0x0, lsl #32
  0x000000010585d778:   mov	x8, #0x0                   	// #0
  0x000000010585d77c:   movk	x8, #0x0, lsl #16
  0x000000010585d780:   movk	x8, #0x0, lsl #32
  0x000000010585d784:   br	x8
[Exception Handler]
  0x000000010585d788:   b	0x000000010582d880          ;   {runtime_call ExceptionBlob}
[Deopt Handler Code]
  0x000000010585d78c:   adr	x30, 0x000000010585d78c
  0x000000010585d790:   b	0x00000001057ee980          ;   {runtime_call DeoptimizationBlob}
  0x000000010585d794:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37185   38     n       java.lang.invoke.MethodHandle::linkToSpecial(LLLLLLL)L (native)
 total in heap  [0x000000010585ce88,0x000000010585cfa8] = 288
 relocation     [0x000000010585cf60,0x000000010585cf68] = 8
 main code      [0x000000010585cf80,0x000000010585cfa4] = 36
 stub code      [0x000000010585cfa4,0x000000010585cfa8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d0320} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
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
  0x000000010585cf80:   nop
  0x000000010585cf84:   ldr	xzr, [x1]
  0x000000010585cf88:   ldr	w12, [x7, #36]
  0x000000010585cf8c:   lsl	x12, x12, #3
  0x000000010585cf90:   ldr	x12, [x12, #16]
  0x000000010585cf94:   cbz	x12, 0x000000010585cfa0
  0x000000010585cf98:   ldr	x8, [x12, #64]
  0x000000010585cf9c:   br	x8
  0x000000010585cfa0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585cfa4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37187   39     n       java.lang.invoke.MethodHandle::linkToStatic(LJL)L (native)
 total in heap  [0x000000010585cb88,0x000000010585cca0] = 280
 relocation     [0x000000010585cc60,0x000000010585cc68] = 8
 main code      [0x000000010585cc80,0x000000010585cca0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d06d8} 'linkToStatic' '(Ljava/lang/Object;JLjava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585cc80:   nop
  0x000000010585cc84:   ldr	w12, [x3, #36]
  0x000000010585cc88:   lsl	x12, x12, #3
  0x000000010585cc8c:   ldr	x12, [x12, #16]
  0x000000010585cc90:   cbz	x12, 0x000000010585cc9c
  0x000000010585cc94:   ldr	x8, [x12, #64]
  0x000000010585cc98:   br	x8
  0x000000010585cc9c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37187   40     n       java.lang.invoke.MethodHandle::invokeBasic(LJ)L (native)
 total in heap  [0x000000010585c888,0x000000010585c9b0] = 296
 relocation     [0x000000010585c960,0x000000010585c968] = 8
 main code      [0x000000010585c980,0x000000010585c9b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d07f0} 'invokeBasic' '(Ljava/lang/Object;J)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585c980:   nop
  0x000000010585c984:   ldr	w12, [x1, #20]
  0x000000010585c988:   lsl	x12, x12, #3
  0x000000010585c98c:   ldr	w12, [x12, #40]
  0x000000010585c990:   lsl	x12, x12, #3
  0x000000010585c994:   ldr	w12, [x12, #36]
  0x000000010585c998:   lsl	x12, x12, #3
  0x000000010585c99c:   ldr	x12, [x12, #16]
  0x000000010585c9a0:   cbz	x12, 0x000000010585c9ac
  0x000000010585c9a4:   ldr	x8, [x12, #64]
  0x000000010585c9a8:   br	x8
  0x000000010585c9ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37188   41     n       java.lang.invoke.MethodHandle::linkToSpecial(LLJL)L (native)
 total in heap  [0x000000010585c588,0x000000010585c6a8] = 288
 relocation     [0x000000010585c660,0x000000010585c668] = 8
 main code      [0x000000010585c680,0x000000010585c6a4] = 36
 stub code      [0x000000010585c6a4,0x000000010585c6a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d0a78} 'linkToSpecial' '(Ljava/lang/Object;Ljava/lang/Object;JLjava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = long
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585c680:   nop
  0x000000010585c684:   ldr	xzr, [x1]
  0x000000010585c688:   ldr	w12, [x4, #36]
  0x000000010585c68c:   lsl	x12, x12, #3
  0x000000010585c690:   ldr	x12, [x12, #16]
  0x000000010585c694:   cbz	x12, 0x000000010585c6a0
  0x000000010585c698:   ldr	x8, [x12, #64]
  0x000000010585c69c:   br	x8
  0x000000010585c6a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585c6a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37189   42     n       java.lang.invoke.MethodHandle::linkToStatic(JLJLL)J (native)
 total in heap  [0x000000010585bf08,0x000000010585c020] = 280
 relocation     [0x000000010585bfe0,0x000000010585bfe8] = 8
 main code      [0x000000010585c000,0x000000010585c020] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d0d10} 'linkToStatic' '(JLjava/lang/Object;JLjava/lang/Object;Ljava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = long
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = long
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/Object'
  # parm4:    c_rarg5:c_rarg5 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585c000:   nop
  0x000000010585c004:   ldr	w12, [x5, #36]
  0x000000010585c008:   lsl	x12, x12, #3
  0x000000010585c00c:   ldr	x12, [x12, #16]
  0x000000010585c010:   cbz	x12, 0x000000010585c01c
  0x000000010585c014:   ldr	x8, [x12, #64]
  0x000000010585c018:   br	x8
  0x000000010585c01c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37190   43     n       java.lang.invoke.MethodHandle::invokeBasic(JLJL)J (native)
 total in heap  [0x000000010585bc08,0x000000010585bd30] = 296
 relocation     [0x000000010585bce0,0x000000010585bce8] = 8
 main code      [0x000000010585bd00,0x000000010585bd30] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d0e28} 'invokeBasic' '(JLjava/lang/Object;JLjava/lang/Object;)J' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = long
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4 
                        = long
  # parm3:    c_rarg5:c_rarg5 
                        = 'java/lang/Object'
  #           [sp+0x0]  (sp of caller)
  0x000000010585bd00:   nop
  0x000000010585bd04:   ldr	w12, [x1, #20]
  0x000000010585bd08:   lsl	x12, x12, #3
  0x000000010585bd0c:   ldr	w12, [x12, #40]
  0x000000010585bd10:   lsl	x12, x12, #3
  0x000000010585bd14:   ldr	w12, [x12, #36]
  0x000000010585bd18:   lsl	x12, x12, #3
  0x000000010585bd1c:   ldr	x12, [x12, #16]
  0x000000010585bd20:   cbz	x12, 0x000000010585bd2c
  0x000000010585bd24:   ldr	x8, [x12, #64]
  0x000000010585bd28:   br	x8
  0x000000010585bd2c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37190   44     n       java.lang.invoke.MethodHandle::linkToSpecial(LJLJLL)J (native)
 total in heap  [0x000000010585b588,0x000000010585b6a8] = 288
 relocation     [0x000000010585b660,0x000000010585b668] = 8
 main code      [0x000000010585b680,0x000000010585b6a4] = 36
 stub code      [0x000000010585b6a4,0x000000010585b6a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1110} 'linkToSpecial' '(Ljava/lang/Object;JLjava/lang/Object;JLjava/lang/Object;Ljava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = long
  # parm4:    c_rarg5:c_rarg5 
                        = 'java/lang/Object'
  # parm5:    c_rarg6:c_rarg6 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585b680:   nop
  0x000000010585b684:   ldr	xzr, [x1]
  0x000000010585b688:   ldr	w12, [x6, #36]
  0x000000010585b68c:   lsl	x12, x12, #3
  0x000000010585b690:   ldr	x12, [x12, #16]
  0x000000010585b694:   cbz	x12, 0x000000010585b6a0
  0x000000010585b698:   ldr	x8, [x12, #64]
  0x000000010585b69c:   br	x8
  0x000000010585b6a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585b6a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37194   45     n       java.lang.invoke.MethodHandle::invokeBasic(JLJ)J (native)
 total in heap  [0x000000010585ab88,0x000000010585acb0] = 296
 relocation     [0x000000010585ac60,0x000000010585ac68] = 8
 main code      [0x000000010585ac80,0x000000010585acb0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1438} 'invokeBasic' '(JLjava/lang/Object;J)J' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = long
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585ac80:   nop
  0x000000010585ac84:   ldr	w12, [x1, #20]
  0x000000010585ac88:   lsl	x12, x12, #3
  0x000000010585ac8c:   ldr	w12, [x12, #40]
  0x000000010585ac90:   lsl	x12, x12, #3
  0x000000010585ac94:   ldr	w12, [x12, #36]
  0x000000010585ac98:   lsl	x12, x12, #3
  0x000000010585ac9c:   ldr	x12, [x12, #16]
  0x000000010585aca0:   cbz	x12, 0x000000010585acac
  0x000000010585aca4:   ldr	x8, [x12, #64]
  0x000000010585aca8:   br	x8
  0x000000010585acac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37195   46     n       java.lang.invoke.MethodHandle::linkToSpecial(LJLJL)J (native)
 total in heap  [0x000000010585a888,0x000000010585a9a8] = 288
 relocation     [0x000000010585a960,0x000000010585a968] = 8
 main code      [0x000000010585a980,0x000000010585a9a4] = 36
 stub code      [0x000000010585a9a4,0x000000010585a9a8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1550} 'linkToSpecial' '(Ljava/lang/Object;JLjava/lang/Object;JLjava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = long
  # parm4:    c_rarg5:c_rarg5 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585a980:   nop
  0x000000010585a984:   ldr	xzr, [x1]
  0x000000010585a988:   ldr	w12, [x5, #36]
  0x000000010585a98c:   lsl	x12, x12, #3
  0x000000010585a990:   ldr	x12, [x12, #16]
  0x000000010585a994:   cbz	x12, 0x000000010585a9a0
  0x000000010585a998:   ldr	x8, [x12, #64]
  0x000000010585a99c:   br	x8
  0x000000010585a9a0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585a9a4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37196   47     n       java.lang.invoke.MethodHandle::linkToStatic(JL)L (native)
 total in heap  [0x000000010585a208,0x000000010585a320] = 280
 relocation     [0x000000010585a2e0,0x000000010585a2e8] = 8
 main code      [0x000000010585a300,0x000000010585a320] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1880} 'linkToStatic' '(JLjava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = long
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585a300:   nop
  0x000000010585a304:   ldr	w12, [x2, #36]
  0x000000010585a308:   lsl	x12, x12, #3
  0x000000010585a30c:   ldr	x12, [x12, #16]
  0x000000010585a310:   cbz	x12, 0x000000010585a31c
  0x000000010585a314:   ldr	x8, [x12, #64]
  0x000000010585a318:   br	x8
  0x000000010585a31c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37196   48     n       java.lang.invoke.MethodHandle::invokeBasic(J)L (native)
 total in heap  [0x0000000105859f08,0x000000010585a030] = 296
 relocation     [0x0000000105859fe0,0x0000000105859fe8] = 8
 main code      [0x000000010585a000,0x000000010585a030] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1a88} 'invokeBasic' '(J)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585a000:   nop
  0x000000010585a004:   ldr	w12, [x1, #20]
  0x000000010585a008:   lsl	x12, x12, #3
  0x000000010585a00c:   ldr	w12, [x12, #40]
  0x000000010585a010:   lsl	x12, x12, #3
  0x000000010585a014:   ldr	w12, [x12, #36]
  0x000000010585a018:   lsl	x12, x12, #3
  0x000000010585a01c:   ldr	x12, [x12, #16]
  0x000000010585a020:   cbz	x12, 0x000000010585a02c
  0x000000010585a024:   ldr	x8, [x12, #64]
  0x000000010585a028:   br	x8
  0x000000010585a02c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37197   49     n       java.lang.invoke.MethodHandle::linkToSpecial(LJL)L (native)
 total in heap  [0x0000000105859c08,0x0000000105859d28] = 288
 relocation     [0x0000000105859ce0,0x0000000105859ce8] = 8
 main code      [0x0000000105859d00,0x0000000105859d24] = 36
 stub code      [0x0000000105859d24,0x0000000105859d28] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1ba0} 'linkToSpecial' '(Ljava/lang/Object;JLjava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105859d00:   nop
  0x0000000105859d04:   ldr	xzr, [x1]
  0x0000000105859d08:   ldr	w12, [x3, #36]
  0x0000000105859d0c:   lsl	x12, x12, #3
  0x0000000105859d10:   ldr	x12, [x12, #16]
  0x0000000105859d14:   cbz	x12, 0x0000000105859d20
  0x0000000105859d18:   ldr	x8, [x12, #64]
  0x0000000105859d1c:   br	x8
  0x0000000105859d20:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x0000000105859d24:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37198   50     n       java.lang.invoke.MethodHandle::linkToStatic(JJL)J (native)
 total in heap  [0x0000000105859708,0x0000000105859820] = 280
 relocation     [0x00000001058597e0,0x00000001058597e8] = 8
 main code      [0x0000000105859800,0x0000000105859820] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1d48} 'linkToStatic' '(JJLjava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = long
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x0000000105859800:   nop
  0x0000000105859804:   ldr	w12, [x3, #36]
  0x0000000105859808:   lsl	x12, x12, #3
  0x000000010585980c:   ldr	x12, [x12, #16]
  0x0000000105859810:   cbz	x12, 0x000000010585981c
  0x0000000105859814:   ldr	x8, [x12, #64]
  0x0000000105859818:   br	x8
  0x000000010585981c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37198   51     n       java.lang.invoke.MethodHandle::invokeBasic(JJ)J (native)
 total in heap  [0x000000010585d808,0x000000010585d930] = 296
 relocation     [0x000000010585d8e0,0x000000010585d8e8] = 8
 main code      [0x000000010585d900,0x000000010585d930] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1e60} 'invokeBasic' '(JJ)J' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = long
  # parm1:    c_rarg3:c_rarg3 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585d900:   nop
  0x000000010585d904:   ldr	w12, [x1, #20]
  0x000000010585d908:   lsl	x12, x12, #3
  0x000000010585d90c:   ldr	w12, [x12, #40]
  0x000000010585d910:   lsl	x12, x12, #3
  0x000000010585d914:   ldr	w12, [x12, #36]
  0x000000010585d918:   lsl	x12, x12, #3
  0x000000010585d91c:   ldr	x12, [x12, #16]
  0x000000010585d920:   cbz	x12, 0x000000010585d92c
  0x000000010585d924:   ldr	x8, [x12, #64]
  0x000000010585d928:   br	x8
  0x000000010585d92c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37199   52     n       java.lang.invoke.MethodHandle::linkToSpecial(LJJL)J (native)
 total in heap  [0x000000010585db08,0x000000010585dc28] = 288
 relocation     [0x000000010585dbe0,0x000000010585dbe8] = 8
 main code      [0x000000010585dc00,0x000000010585dc24] = 36
 stub code      [0x000000010585dc24,0x000000010585dc28] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d1f78} 'linkToSpecial' '(Ljava/lang/Object;JJLjava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = long
  # parm3:    c_rarg4:c_rarg4 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585dc00:   nop
  0x000000010585dc04:   ldr	xzr, [x1]
  0x000000010585dc08:   ldr	w12, [x4, #36]
  0x000000010585dc0c:   lsl	x12, x12, #3
  0x000000010585dc10:   ldr	x12, [x12, #16]
  0x000000010585dc14:   cbz	x12, 0x000000010585dc20
  0x000000010585dc18:   ldr	x8, [x12, #64]
  0x000000010585dc1c:   br	x8
  0x000000010585dc20:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585dc24:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37201   53     n       java.lang.invoke.MethodHandle::linkToStatic(LLLJL)L (native)
 total in heap  [0x000000010585e188,0x000000010585e2a0] = 280
 relocation     [0x000000010585e260,0x000000010585e268] = 8
 main code      [0x000000010585e280,0x000000010585e2a0] = 32

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d39f0} 'linkToStatic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;JLjava/lang/invoke/MemberName;)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm3:    c_rarg4:c_rarg4 
                        = long
  # parm4:    c_rarg5:c_rarg5 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585e280:   nop
  0x000000010585e284:   ldr	w12, [x5, #36]
  0x000000010585e288:   lsl	x12, x12, #3
  0x000000010585e28c:   ldr	x12, [x12, #16]
  0x000000010585e290:   cbz	x12, 0x000000010585e29c
  0x000000010585e294:   ldr	x8, [x12, #64]
  0x000000010585e298:   br	x8
  0x000000010585e29c:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37202   54     n       java.lang.invoke.MethodHandle::invokeBasic(LLLJ)L (native)
 total in heap  [0x000000010585e488,0x000000010585e5b0] = 296
 relocation     [0x000000010585e560,0x000000010585e568] = 8
 main code      [0x000000010585e580,0x000000010585e5b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d3b38} 'invokeBasic' '(Ljava/lang/Object;Ljava/lang/Object;Ljava/lang/Object;J)Ljava/lang/Object;' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = 'java/lang/Object'
  # parm1:    c_rarg3:c_rarg3 
                        = 'java/lang/Object'
  # parm2:    c_rarg4:c_rarg4 
                        = 'java/lang/Object'
  # parm3:    c_rarg5:c_rarg5 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585e580:   nop
  0x000000010585e584:   ldr	w12, [x1, #20]
  0x000000010585e588:   lsl	x12, x12, #3
  0x000000010585e58c:   ldr	w12, [x12, #40]
  0x000000010585e590:   lsl	x12, x12, #3
  0x000000010585e594:   ldr	w12, [x12, #36]
  0x000000010585e598:   lsl	x12, x12, #3
  0x000000010585e59c:   ldr	x12, [x12, #16]
  0x000000010585e5a0:   cbz	x12, 0x000000010585e5ac
  0x000000010585e5a4:   ldr	x8, [x12, #64]
  0x000000010585e5a8:   br	x8
  0x000000010585e5ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37205   55     n       java.lang.invoke.MethodHandle::invokeBasic(J)J (native)
 total in heap  [0x000000010585e788,0x000000010585e8b0] = 296
 relocation     [0x000000010585e860,0x000000010585e868] = 8
 main code      [0x000000010585e880,0x000000010585e8b0] = 48

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d4ab8} 'invokeBasic' '(J)J' in 'java/lang/invoke/MethodHandle'
  # this:     c_rarg1:c_rarg1 
                        = 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg2:c_rarg2 
                        = long
  #           [sp+0x0]  (sp of caller)
  0x000000010585e880:   nop
  0x000000010585e884:   ldr	w12, [x1, #20]
  0x000000010585e888:   lsl	x12, x12, #3
  0x000000010585e88c:   ldr	w12, [x12, #40]
  0x000000010585e890:   lsl	x12, x12, #3
  0x000000010585e894:   ldr	w12, [x12, #36]
  0x000000010585e898:   lsl	x12, x12, #3
  0x000000010585e89c:   ldr	x12, [x12, #16]
  0x000000010585e8a0:   cbz	x12, 0x000000010585e8ac
  0x000000010585e8a4:   ldr	x8, [x12, #64]
  0x000000010585e8a8:   br	x8
  0x000000010585e8ac:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
--------------------------------------------------------------------------------
[/Disassembly]

Compiled method (n/a) 37205   56     n       java.lang.invoke.MethodHandle::linkToSpecial(LJL)J (native)
 total in heap  [0x000000010585ea88,0x000000010585eba8] = 288
 relocation     [0x000000010585eb60,0x000000010585eb68] = 8
 main code      [0x000000010585eb80,0x000000010585eba4] = 36
 stub code      [0x000000010585eba4,0x000000010585eba8] = 4

[Disassembly]
--------------------------------------------------------------------------------
[Constant Pool (empty)]

--------------------------------------------------------------------------------

[Verified Entry Point]
  # {method} {0x00000001507d4f80} 'linkToSpecial' '(Ljava/lang/Object;JLjava/lang/invoke/MemberName;)J' in 'java/lang/invoke/MethodHandle'
  # parm0:    c_rarg1:c_rarg1 
                        = 'java/lang/Object'
  # parm1:    c_rarg2:c_rarg2 
                        = long
  # parm2:    c_rarg3:c_rarg3 
                        = 'java/lang/invoke/MemberName'
  #           [sp+0x0]  (sp of caller)
  0x000000010585eb80:   nop
  0x000000010585eb84:   ldr	xzr, [x1]
  0x000000010585eb88:   ldr	w12, [x3, #36]
  0x000000010585eb8c:   lsl	x12, x12, #3
  0x000000010585eb90:   ldr	x12, [x12, #16]
  0x000000010585eb94:   cbz	x12, 0x000000010585eba0
  0x000000010585eb98:   ldr	x8, [x12, #64]
  0x000000010585eb9c:   br	x8
  0x000000010585eba0:   b	0x00000001057de080          ;   {runtime_call AbstractMethodError throw_exception}
[Stub Code]
  0x000000010585eba4:   udf	#0
--------------------------------------------------------------------------------
[/Disassembly]
StringBuilderAppend-appendNullUTF16 millis : 36862

```