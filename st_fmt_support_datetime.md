# 目的
提升String Template FMT对日期类型的处理性能。当前FMT对日期类型的处理都是toString然后调用j.u.Formatter处理，因为比String.format少了parse的处理，性能是提升了，但仍然不够好，有中间String对象分配，j.u.Formatter的print性能也不如StringConcat.prepend方法好。

这个patch让String Template FMT处理Date/Instant/LocalDate/LocalTime/LocalDateTime/OffsetTime/OffsetDateTime/ZonedDateTime/Instant这些类型经过优化处理，就如同对int/long/float/double/String那样。

# 已经优化的类型和Specifier组合
* java.util.Date
```
%s
%tc (Sat Nov 04 12:02:33 EST 1999)
%tD DATE (mm/dd/yy)
%tF ISO_STANDARD_DATE (%Y-%m-%d)
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* LocalDate
```
%s
%tD DATE (mm/dd/yy)
%tF ISO_STANDARD_DATE (%Y-%m-%d)
```

* LocalDateTime
```
%s
%tD DATE (mm/dd/yy)
%tF ISO_STANDARD_DATE (%Y-%m-%d)
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* OffsetDateTime
```
%s
%tD DATE (mm/dd/yy)
%tF ISO_STANDARD_DATE (%Y-%m-%d)
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* ZonedDateTime
```
%s
%tD DATE (mm/dd/yy)
%tF ISO_STANDARD_DATE (%Y-%m-%d)
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* LocalTime
```
%s
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* OffsetTime
```
%s
%tT TIME (24 hour hh:mm:ss)
%tR TIME_24_HOUR hh:mm same as %H:%M
%tr TIME_12_HOUR (hh:mm:ss [AP]M)
```

* Instant
```
%s
```

# 性能
```diff
```

# 下一步工作
使用patch中的DateTimeUtils重构Date/Instant/LocalDate/LocalTime/LocalDateTime/OffsetTime/OffsetDateTime/ZonedDateTime/Instant这些类型的toString方法，优化性能并且保证一致性。