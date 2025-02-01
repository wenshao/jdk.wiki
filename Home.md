# 1. 个人介绍
* 姓名 温绍锦
* 公司 阿里巴巴（阿里云计算平台事业部）
* 参与角色 [OpenJDK Committer](https://openjdk.org/census#swen)
* 其他开源项目 [开源项目DRUID作者](https://github.com/alibaba/druid), [开源项目FASTJSON作者](https://github.com/alibaba/fastjson2) [开源项目FASTJSON2作者](https://github.com/alibaba/fastjson2)
* Open状态的Pull Request列表 https://github.com/openjdk/jdk/pulls/wenshao

# 2. 被合入的Pull Request列表
详细列表 https://github.com/openjdk/jdk/pulls?q=is%3Apr+author%3Awenshao+is%3Aclosed+label%3Aintegrated

已经合入Pull Request 72个，主要贡献在Java核心库的性能优化，包括Integer/Long/String/StringBuilder等。

影响比较大的是 [PR #20273](https://github.com/openjdk/jdk/pull/20273) 8336856: Efficient hidden class-based string concatenation strategy，在JVM Language Summit 2024上被Claes介绍，在JDK 22中成为字符串运算符`+`的缺省实现。

对核心库的性能优化主要包括两个方向：
1. 字符串相关的优化，各种toString和parse，作者在fastjson性能优化过程中积累了很多经验，贡献到OpenJDK中
2. ClassFile相关，受[Claes Redestad](https://openjdk.org/census#redestad)和[Chen Liang](https://openjdk.org/census#liach) 邀请，在Class File API Preview阶段Release之前做了一系列性能优化。

## 2.1 java.lang.String/StringBuilder/Integer/Long
1. Optimization for Integer.toString https://github.com/openjdk/jdk/pull/14699
2. 8311220: Optimization for StringLatin UpperLower https://github.com/openjdk/jdk/pull/14751
3. 8315970: Big-endian issues after JDK-8310929 https://github.com/openjdk/jdk/pull/15652
4. 8333893: Optimization for StringBuilder append boolean & null https://github.com/openjdk/jdk/pull/19626
5. 8334328: Reduce object allocation for FloatToDecimal and DoubleToDecimal https://github.com/openjdk/jdk/pull/19730
6. 8337167: StringSize deduplication https://github.com/openjdk/jdk/pull/20322
7. 8336831: Optimize StringConcatHelper.simpleConcat https://github.com/openjdk/jdk/pull/20253
8. 8338930: StringConcatFactory hardCoded string concatenation strategy https://github.com/openjdk/jdk/pull/20675
9. 8338936: StringConcatFactory optimize the construction of MethodType and MethodTypeDesc https://github.com/openjdk/jdk/pull/20704
10. 8339635: StringConcatFactory optimization for CompactStrings off https://github.com/openjdk/jdk/pull/20722
11. 8336856: Efficient hidden class-based string concatenation strategy https://github.com/openjdk/jdk/pull/20273
12. 8337245: Fix wrong comment of StringConcatHelper https://github.com/openjdk/jdk/pull/20344
13. 8342650: Move getChars to DecimalDigits https://github.com/openjdk/jdk/pull/21593
14. 8343650: Reuse StringLatin1::putCharsAt and StringUTF16::putCharsAt https://github.com/openjdk/jdk/pull/21907
15. 8343925: [BACKOUT] JDK-8342650 Move getChars to DecimalDigits https://github.com/openjdk/jdk/pull/22012
16. 8343962: [REDO] Move getChars to DecimalDigits https://github.com/openjdk/jdk/pull/22023
17. 8348870: Eliminate array bound checks in DecimalDigits https://github.com/openjdk/jdk/pull/23335

## 2.2 java.io.DataInputStream/DataOutputStream
1. 8339699: Optimize DataOutputStream writeUTF https://github.com/openjdk/jdk/pull/20886
2. 8340232: Optimize DataInputStream::readUTF https://github.com/openjdk/jdk/pull/20903

## 2.3 java.util.Formatter 
1. 8316704: Regex-free parsing of Formatter and FormatProcessor specifiers https://github.com/openjdk/jdk/pull/15776
2. 8317742: ISO Standard Date Format implementation consistency on DateTimeFormatter and String.format 
 https://github.com/openjdk/jdk/pull/16033
3. 8335252: Reduce size of j.u.Formatter.Conversion#isValid https://github.com/openjdk/jdk/pull/19926
4. 8335645: j.u.Formatter#trailingZeros improved with String repeat https://github.com/openjdk/jdk/pull/20018
5. 8338409: Use record to simplify code https://github.com/openjdk/jdk/pull/20443

## 2.4 java.util.UUID
1. JDK-8310502 : Optimization for j.l.Long.fastUUID() https://github.com/openjdk/jdk/pull/14578
2. 8311207: Cleanup for Optimization for UUID.toString https://github.com/openjdk/jdk/pull/14745
3. 8333833: Remove the use of ByteArrayLittleEndian from UUID::toString https://github.com/openjdk/jdk/pull/19610

## 2.5 java.util.HexFormat
1. 8316426: Optimization for HexFormat.formatHex https://github.com/openjdk/jdk/pull/15768
2. 8335802: Improve startup speed HexFormat uses boolean instead of enum https://github.com/openjdk/jdk/pull/20060

## 2.6 java.time LocalDate/LocalTime/LocalDateTime/DateTimeFormatterBuilder
1. 8336706: Optimize LocalDate.toString with StringBuilder.repeat https://github.com/openjdk/jdk/pull/20229
2. 8336741: Optimize LocalTime.toString with StringBuilder.repeat https://github.com/openjdk/jdk/pull/20232
3. 8336792: DateTimeFormatterBuilder append zeros based on StringBuilder.repeat  https://github.com/openjdk/jdk/pull/20245
4. 8337168: Optimize LocalDateTime.toString https://github.com/openjdk/jdk/pull/20321
5. 8337832: Optimize datetime toString https://github.com/openjdk/jdk/pull/20368
6. 8348880: Replace ConcurrentMap with AtomicReferenceArray for ZoneOffset.QUARTER_CACHE https://github.com/openjdk/jdk/pull/23337

## 2.7 ClassFile API
1. 8338532: Speed up the ClassFile API MethodTypeDesc#ofDescriptor https://github.com/openjdk/jdk/pull/20611
2. 8338937: Optimize the string concatenation of ClassDesc https://github.com/openjdk/jdk/pull/20705
3. 8341006: Optimize StackMapGenerator detect frames https://github.com/openjdk/jdk/pull/21183
4. 8340708: Optimize StackMapGenerator::processMethod https://github.com/openjdk/jdk/pull/21137
5. 8340587: Optimize StackMapGenerator$Frame::checkAssignableTo https://github.com/openjdk/jdk/pull/21121
6. 8340710: Optimize DirectClassBuilder::build https://github.com/openjdk/jdk/pull/21118
7. 8340544: Optimize setLocalsFromArg https://github.com/openjdk/jdk/pull/21106
8. 8339317: Optimize ClassFile writeBuffer https://github.com/openjdk/jdk/pull/20780
9. 8339290: Optimize ClassFile Utf8EntryImpl#writeTo https://github.com/openjdk/jdk/pull/20772
10. 8339320: Optimize ClassFile Utf8EntryImpl#inflate https://github.com/openjdk/jdk/pull/20767
11. 8339217: Optimize ClassFile API loadConstant https://github.com/openjdk/jdk/pull/20761
12. 8339205: Optimize StackMapGenerator https://github.com/openjdk/jdk/pull/20756
13. 8339196: Optimize BufWriterImpl#writeU1/U2/Int/Long https://github.com/openjdk/jdk/pull/20748
14. 8339168: Optimize ClassFile Util slotSize https://github.com/openjdk/jdk/pull/20747
15. 8339401: Optimize ClassFile load and store instructions https://github.com/openjdk/jdk/pull/20739
16. 8343500: Optimize ArrayClassDescImpl computeDescriptor https://github.com/openjdk/jdk/pull/21860
17. 8342336: Optimize ClassFile imports https://github.com/openjdk/jdk/pull/21482
18. 8341900: Optimize DirectCodeBuilder writeBody https://github.com/openjdk/jdk/pull/21440
19. 8341906: Optimize ClassFile writing BufBuffer https://github.com/openjdk/jdk/pull/21437
20. 8341859: Optimize ClassFile Benchmark Write https://github.com/openjdk/jdk/pull/21425
21. 8341755: Optimize argNames in InnerClassLambdaMetafactory https://github.com/openjdk/jdk/pull/21399
22. 8341664: ReferenceClassDescImpl cache internalName https://github.com/openjdk/jdk/pull/21373
23. 8341581: Optimize BytecodeHelpers validate slot https://github.com/openjdk/jdk/pull/21367
24. 8341548: More concise use of classfile API https://github.com/openjdk/jdk/pull/21355
25. 8341510: Optimize StackMapGenerator::processFieldInstructions https://github.com/openjdk/jdk/pull/21345
26. 8341512: Optimize StackMapGenerator::processInvokeInstructions https://github.com/openjdk/jdk/pull/21344
27. 8341415: Optimize RawBytecodeHelper::next https://github.com/openjdk/jdk/pull/21300
28. 8341199: Use ClassFile's new API loadConstant(int) https://github.com/openjdk/jdk/pull/21259
29. 8341141: Optimize DirectCodeBuilder https://github.com/openjdk/jdk/pull/21243
30. 8341136: Optimize StackMapGenerator::trimAndCompress https://github.com/openjdk/jdk/pull/21227

## 2.8 Other
1. 8315968: Move java.util.Digits to jdk.internal.util and refactor to reduce duplication https://github.com/openjdk/jdk/pull/15651
2. 8334342: Add MergeStore JMH benchmarks https://github.com/openjdk/jdk/pull/19734
3. 8336278: Micro-optimize Replace String.format("%n") to System.lineSeparator https://github.com/openjdk/jdk/pull/20149
4. 8343629: More MergeStore benchmark https://github.com/openjdk/jdk/pull/21659
5. 8343984: Fix Unsafe address overflow https://github.com/openjdk/jdk/pull/22027
6. 8344168: Change Unsafe base offset from int to long https://github.com/openjdk/jdk/pull/22095
7. 8348898: Remove unused OctalDigits to clean up code https://github.com/openjdk/jdk/pull/23338