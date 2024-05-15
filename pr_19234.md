* aliyu.c8g
```sh
[root@iZbp1j18p7kq5xgt5cngukZ temp]# ~/git/jdk/build/linux-aarch64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.122s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x000000003b094488) by thread "main"
[0.127s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x000000003b0993a0) by thread "main"
[0.129s][info][class,init] 759 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x000000003b09d8f8'(no method) (0x000000003b09d8f8) by thread "main"
[0.132s][info][class,init] 784 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x000000003b0a3b10'(no method) (0x000000003b0a3b10) by thread "main"
[root@iZbp1j18p7kq5xgt5cngukZ temp]# 
[root@iZbp1j18p7kq5xgt5cngukZ temp]# ~/git/jdk_baseline_test/build/linux-aarch64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.122s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x0000000039094408) by thread "main"
[0.126s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x0000000039099320) by thread "main"
[0.128s][info][class,init] 758 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$1'(no method) (0x000000003909d468) by thread "main"
[0.130s][info][class,init] 783 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$2'(no method) (0x00000000390a3898) by thread "main"

```

* aliyun.c8i
```sh
[root@iZbp18i8cn9hqiwiw0woqpZ]~/git/temp# ~/git/jdk/build/linux-x86_64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.123s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x0000000012094408) by thread "main"
[0.126s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x0000000012099320) by thread "main"
[0.128s][info][class,init] 759 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x000000001209d878'(no method) (0x000000001209d878) by thread "main"
[0.130s][info][class,init] 784 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x00000000120a3a90'(no method) (0x00000000120a3a90) by thread "main"
[root@iZbp18i8cn9hqiwiw0woqpZ]~/git/temp# 
[root@iZbp18i8cn9hqiwiw0woqpZ]~/git/temp# ~/git/jdk_baseline_test/build/linux-x86_64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.142s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x0000000038094488) by thread "main"
[0.147s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x00000000380993a0) by thread "main"
[0.148s][info][class,init] 758 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$1'(no method) (0x000000003809d4e8) by thread "main"
[0.150s][info][class,init] 783 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$2'(no method) (0x00000000380a3918) by thread "main"
```

* aws.c5
```java
admin@ip-172-31-43-87:~/git/temp$ ~/git/jdk/build/linux-x86_64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.190s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x0000000044094408) by thread "main"
[0.197s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x0000000044099320) by thread "main"
[0.199s][info][class,init] 759 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x000000004409d878'(no method) (0x000000004409d878) by thread "main"
[0.204s][info][class,init] 784 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$$Lambda+0x00000000440a3a90'(no method) (0x00000000440a3a90) by thread "main"
admin@ip-172-31-43-87:~/git/temp$ ~/git/jdk_baseline_test/build/linux-x86_64-server-release/jdk/bin/java -Xlog:class+init ClassInitTest | grep StringConcatFactory
[0.194s][info][class,init] 706 Initializing 'java/lang/invoke/StringConcatFactory' (0x0000000041094408) by thread "main"
[0.201s][info][class,init] 740 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy' (0x0000000041099320) by thread "main"
[0.204s][info][class,init] 758 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$1'(no method) (0x000000004109d468) by thread "main"
[0.206s][info][class,init] 783 Initializing 'java/lang/invoke/StringConcatFactory$SimpleStringBuilderStrategy$2'(no method) (0x00000000410a3898) by thread "main"
```
