# 1. 个人介绍
* 姓名 温绍锦
* 就职于 阿里巴巴（阿里云计算平台事业部）
* OpenJDK参与角色 [OpenJDK Committer](https://openjdk.org/census#swen)
* 其他开源项目 [开源项目DRUID作者](https://github.com/alibaba/druid), [开源项目FASTJSON作者](https://github.com/alibaba/fastjson2) [开源项目FASTJSON2作者](https://github.com/alibaba/fastjson2)
* Open状态的Pull Request列表 https://github.com/openjdk/jdk/pulls/wenshao

# 2. 被合入的Pull Request列表
详细列表 https://github.com/openjdk/jdk/pulls?q=is%3Apr+author%3Awenshao+is%3Aclosed+label%3Aintegrated

已经合入Pull Request 85个，主要贡献在Java核心库的性能优化，包括Integer/Long/String/StringBuilder等。

影响最大的是 [PR #20273](https://github.com/openjdk/jdk/pull/20273) 8336856: Efficient hidden class-based string concatenation strategy，在JVM Language Summit 2024上被Claes介绍，在JDK 22中成为字符串运算符`+`的缺省实现。

对核心库的性能优化主要包括两个方向：
1. 字符串相关的优化，各种toString和parse，作者在fastjson性能优化过程中积累了很多经验，贡献到OpenJDK中
2. ClassFile相关，在Class File API Preview阶段Release之前做了一系列性能优化，解决因为Class File API替换ASM导致的jvm启动性能问题。

## 2.1 java.lang.String/StringBuilder/Integer/Long
|  | PR Number | Title |
|-|-|-|
|1| [14699](https://github.com/openjdk/jdk/pull/14699) | 8310929: Optimization for Integer.toString |
|2| [14751](https://github.com/openjdk/jdk/pull/14751) |8311220: Optimization for StringLatin UpperLower  |
|3| [15652](https://github.com/openjdk/jdk/pull/15652) |8315970: Big-endian issues after JDK-8310929 |
|4| [19626](https://github.com/openjdk/jdk/pull/19626) | 8333893: Optimization for StringBuilder append boolean & null |
|5| [19730](https://github.com/openjdk/jdk/pull/19730) | 8334328: Reduce object allocation for FloatToDecimal and DoubleToDecimal |
|6| [20322](https://github.com/openjdk/jdk/pull/20322) | 8337167: StringSize deduplication |
|7| [20253](https://github.com/openjdk/jdk/pull/20253) | 8336831: Optimize StringConcatHelper.simpleConcat |
|8| [20675](https://github.com/openjdk/jdk/pull/20675) | 8338930: StringConcatFactory hardCoded string concatenation strategy |
|9| [20704](https://github.com/openjdk/jdk/pull/20704) | 8338936: StringConcatFactory optimize the construction of MethodType and MethodTypeDesc |
|10| [20722](https://github.com/openjdk/jdk/pull/20722) | 8339635: StringConcatFactory optimization for CompactStrings off |
|11| [20273](https://github.com/openjdk/jdk/pull/20273) | 8336856: Efficient hidden class-based string concatenation strategy |
|12| [20344](https://github.com/openjdk/jdk/pull/20344) | 8337245: Fix wrong comment of StringConcatHelper |
|13| [21593](https://github.com/openjdk/jdk/pull/21593) | 8342650: Move getChars to DecimalDigits |
|14| [21907](https://github.com/openjdk/jdk/pull/21907) | 8343650: Reuse StringLatin1::putCharsAt and StringUTF16::putCharsAt
|15| [22012](https://github.com/openjdk/jdk/pull/22012) | 8343925: [BACKOUT] JDK-8342650 Move getChars to DecimalDigits
|16| [22023](https://github.com/openjdk/jdk/pull/22023) | 8343962: [REDO] Move getChars to DecimalDigits |
|17| [23335](https://github.com/openjdk/jdk/pull/23335) | 8348870: Eliminate array bound checks in DecimalDigits |
|18| [24788](https://github.com/openjdk/jdk/pull/24788) | 8355240: Remove unused Import in StringUTF16 |
|19| [25426](https://github.com/openjdk/jdk/pull/25426) | 8357685: Change the type of Integer::digits from char[] to byte[] |
|20| [25290](https://github.com/openjdk/jdk/pull/25290) | 8357289: Break down the String constructor into smaller methods |
|21| [24773](https://github.com/openjdk/jdk/pull/24773) | 8355177: Speed up StringBuilder::append(char[]) via Unsafe::copyMemory |

## 2.2 java.io.DataInputStream/DataOutputStream
|  | PR | Title |
|-|-|-|
|1| [20886](https://github.com/openjdk/jdk/pull/20886) | 8339699: Optimize DataOutputStream writeUTF |
|2| [20903](https://github.com/openjdk/jdk/pull/20903) | 8340232: Optimize DataInputStream::readUTF |

## 2.3 java.util.Formatter 
|  | PR | Title |
|-|-|-|
|1| [15776](https://github.com/openjdk/jdk/pull/15776) | 8316704: Regex-free parsing of Formatter and FormatProcessor specifiers |
|2| [16033](https://github.com/openjdk/jdk/pull/16033) | 8317742: ISO Standard Date Format implementation consistency on DateTimeFormatter and String.format  |
|3| [19926](https://github.com/openjdk/jdk/pull/19926) | 8335252: Reduce size of j.u.Formatter.Conversion#isValid |
|4| [20018](https://github.com/openjdk/jdk/pull/20018) | 8335645: j.u.Formatter#trailingZeros improved with String repeat |
|5| [20443](https://github.com/openjdk/jdk/pull/20443) | 8338409: Use record to simplify code |

## 2.4 java.util.UUID
|  | PR | Title |
|-|-|-|
|1| [14578](https://github.com/openjdk/jdk/pull/14578) | JDK-8310502 : Optimization for j.l.Long.fastUUID() |
|2| [14745](https://github.com/openjdk/jdk/pull/14745) | 8311207: Cleanup for Optimization for UUID.toString |
|3| [19610](https://github.com/openjdk/jdk/pull/19610) | 8333833: Remove the use of ByteArrayLittleEndian from UUID::toString |
|4| [22928](https://github.com/openjdk/jdk/pull/22928) | 8353741: Eliminate table lookup in UUID.toString |

## 2.5 java.util.HexFormat
|  | PR | Title |
|-|-|-|
|1| [15768](https://github.com/openjdk/jdk/pull/15768) | 8316426: Optimization for HexFormat.formatHex |
|2| [20060](https://github.com/openjdk/jdk/pull/20060) | 8335802: Improve startup speed HexFormat uses boolean instead of enum |

## 2.6 java.time LocalDate/LocalTime/LocalDateTime/DateTimeFormatterBuilder
|  | PR | Title |
|-|-|-|
|1| [20229](https://github.com/openjdk/jdk/pull/20229) | 8336706: Optimize LocalDate.toString with StringBuilder.repeat |
|2| [20232](https://github.com/openjdk/jdk/pull/20232) | 8336741: Optimize LocalTime.toString with StringBuilder.repeat |
|3| [20245](https://github.com/openjdk/jdk/pull/20245) | 8336792: DateTimeFormatterBuilder append zeros based on StringBuilder.repeat  |
|4| [20321](https://github.com/openjdk/jdk/pull/20321) | 8337168: Optimize LocalDateTime.toString |
|5| [20353](https://github.com/openjdk/jdk/pull/20353) | 8337279: Share StringBuilder to format instant |
|6| [20368](https://github.com/openjdk/jdk/pull/20368) | 8337832: Optimize datetime toString |
|7| [23337](https://github.com/openjdk/jdk/pull/23337) | 8348880: Replace ConcurrentMap with AtomicReferenceArray for ZoneOffset.QUARTER_CACHE |


## 2.7 ClassFile API
|  | PR | Title |
|-|-|-|
|1 | [20611](https://github.com/openjdk/jdk/pull/20611) | 8338532: Speed up the ClassFile API MethodTypeDesc#ofDescriptor |
|2 | [20705](https://github.com/openjdk/jdk/pull/20705) | 8338937: Optimize the string concatenation of ClassDesc |
|3 | [20739](https://github.com/openjdk/jdk/pull/20739) | 8339401: Optimize ClassFile load and store instructions |
|4 | [20747](https://github.com/openjdk/jdk/pull/20747) | 8339168: Optimize ClassFile Util slotSize |
|5 | [20748](https://github.com/openjdk/jdk/pull/20748) | 8339196: Optimize BufWriterImpl#writeU1/U2/Int/Long |
|6 | [20756](https://github.com/openjdk/jdk/pull/20756) | 8339205: Optimize StackMapGenerator |
|7 | [20761](https://github.com/openjdk/jdk/pull/20761) | 8339217: Optimize ClassFile API loadConstant |
|8 | [20767](https://github.com/openjdk/jdk/pull/20767) | 8339320: Optimize ClassFile Utf8EntryImpl#inflate |
|9 | [20772](https://github.com/openjdk/jdk/pull/20772) | 8339290: Optimize ClassFile Utf8EntryImpl#writeTo |
|10| [20780](https://github.com/openjdk/jdk/pull/20780) | 8339317: Optimize ClassFile writeBuffer |
|11| [21106](https://github.com/openjdk/jdk/pull/21106) | 8340544: Optimize setLocalsFromArg |
|12| [21118](https://github.com/openjdk/jdk/pull/21118) | 8340710: Optimize DirectClassBuilder::build |
|13| [21121](https://github.com/openjdk/jdk/pull/21121) | 8340587: Optimize StackMapGenerator$Frame::checkAssignableTo |
|14| [21137](https://github.com/openjdk/jdk/pull/21137) | 8340708: Optimize StackMapGenerator::processMethod |
|15| [21183](https://github.com/openjdk/jdk/pull/21183) | 8341006: Optimize StackMapGenerator detect frames |
|16| [21227](https://github.com/openjdk/jdk/pull/21227) | 8341136: Optimize StackMapGenerator::trimAndCompress |
|17| [21373](https://github.com/openjdk/jdk/pull/21373) | 8341664: ReferenceClassDescImpl cache internalName |
|18| [21399](https://github.com/openjdk/jdk/pull/21399) | 8341755: Optimize argNames in InnerClassLambdaMetafactory |
|19| [21425](https://github.com/openjdk/jdk/pull/21425) | 8341859: Optimize ClassFile Benchmark Write |
|20| [21437](https://github.com/openjdk/jdk/pull/21437) | 8341906: Optimize ClassFile writing BufBuffer |
|21| [21440](https://github.com/openjdk/jdk/pull/21440) | 8341900: Optimize DirectCodeBuilder writeBody |
|22| [21482](https://github.com/openjdk/jdk/pull/21482) | 8342336: Optimize ClassFile imports |
|23| [21860](https://github.com/openjdk/jdk/pull/21860) | 8343500: Optimize ArrayClassDescImpl computeDescriptor |
|24| [21300](https://github.com/openjdk/jdk/pull/21300) | 8341415: Optimize RawBytecodeHelper::next |
|25| [21243](https://github.com/openjdk/jdk/pull/21243) | 8341141: Optimize DirectCodeBuilder |
|26| [21259](https://github.com/openjdk/jdk/pull/21259) | 8341199: Use ClassFile's new API loadConstant(int) |
|27| [21344](https://github.com/openjdk/jdk/pull/21344) | 8341512: Optimize StackMapGenerator::processInvokeInstructions |
|28| [21345](https://github.com/openjdk/jdk/pull/21345) | 8341510: Optimize StackMapGenerator::processFieldInstructions |
|29| [21355](https://github.com/openjdk/jdk/pull/21355) | 8341548: More concise use of classfile API |
|30| [21367](https://github.com/openjdk/jdk/pull/21367) | 8341581: Optimize BytecodeHelpers validate slot |

## 2.8 Other
|  | PR | Title |
|-|-|-|
|1| [15651](https://github.com/openjdk/jdk/pull/15651) | 8315968: Move java.util.Digits to jdk.internal.util and refactor to reduce duplication |
|2| [19734](https://github.com/openjdk/jdk/pull/19734) | 8334342: Add MergeStore JMH benchmarks |
|3| [20149](https://github.com/openjdk/jdk/pull/20149) | 8336278: Micro-optimize Replace String.format("%n") to System.lineSeparator |
|4| [21659](https://github.com/openjdk/jdk/pull/21659) | 8343629: More MergeStore benchmark |
|5| [22027](https://github.com/openjdk/jdk/pull/22027) | 8343984: Fix Unsafe address overflow |
|6| [22095](https://github.com/openjdk/jdk/pull/22095) | 8344168: Change Unsafe base offset from int to long |
|7| [23338](https://github.com/openjdk/jdk/pull/23338) | 8348898: Remove unused OctalDigits to clean up code |
|8| [23411](https://github.com/openjdk/jdk/pull/23411) | 8349400: Improve startup speed via eliminating nested classes |
|9| [24971](https://github.com/openjdk/jdk/pull/24971) | 8356021: Use Double::hashCode in java.util.Locale::hashCode |
|10| [24987](https://github.com/openjdk/jdk/pull/24987) | 8356036: (fs) FileKey.hashCode and UnixFileStore.hashCode implementations can use Long.hashCode |
|11| [24989](https://github.com/openjdk/jdk/pull/24989) | 8356605: JRSUIControl.hashCode and JRSUIState.hashCode can use Long.hashCode|
|12| [25246](https://github.com/openjdk/jdk/pull/25246) | 8357063: Document preconditions for DecimalDigits methods |
|13| [25258](https://github.com/openjdk/jdk/pull/25258) | 8357081: Removed unused methods of HexDigits |
|14| [25288](https://github.com/openjdk/jdk/pull/25288) | 8357681: Fixed the DigitList::toString method causing incorrect results during debugging |
|15 | [25430](https://github.com/openjdk/jdk/pull/25430) | 8357690: Add @Stable and final to java.lang.CharacterDataLatin1 and other CharacterData classes |
|16 | [24796](https://github.com/openjdk/jdk/pull/24796) | 8355300: Add final to BitSieve |
|17 | [25437](https://github.com/openjdk/jdk/pull/25437) | 8357913: Add @Stable to BigInteger and BigDecimal |

