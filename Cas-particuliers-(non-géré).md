# Problèmes de cas non gérés : 
## ConditionalExpression
JAVA
```
// CASE 1
public ConstraintViolationSetAssert(Set<? extends ConstraintViolation> actual) { // ------ +0.2 Complexity index (+0.2 atomic)
                    super(actual, ConstraintViolationSetAssert.class);
}
```
```
// CASE 2
 DefaultDateTypeAdapter(Class<? extends Date> dateType) { // ---------------------------------------------------------- +0.2 Complexity index (+0.2 atomic)
                this.dateType = verifyDateType(dateType); // ------------------------------------------------------------------------ +1.5 Complexity index (+0.5 atomic, +1 structural)
                dateFormats.add(DateFormat.getDateTimeInstance(DateFormat.DEFAULT, DateFormat.DEFAULT, Locale.US)); // -------------- +3.0 Complexity index (+1.0 atomic, +2 structural)
                if (!Locale.getDefault().equals(Locale.US)) { // -------------------------------------------------------------------- +3.6 Complexity index (+0.6 atomic, +3 structural)
                  dateFormats.add(DateFormat.getDateTimeInstance(DateFormat.DEFAULT, DateFormat.DEFAULT)); // ----------------------- +2.8 Complexity index (+0.8 atomic, +2 structural)
                }
                if (JavaVersion.isJava9OrLater()) { // ------------------------------------------------------------------------------ +2.3 Complexity index (+0.3 atomic, +2 structural)
                  dateFormats.add(PreJava9DateFormatProvider.getUSDateTimeFormat(DateFormat.DEFAULT, DateFormat.DEFAULT)); // ------- +2.8 Complexity index (+0.8 atomic, +2 structural)
                }
```

```
// CASE 3
if (dateType == java.sql.Date.class) {
      return new java.sql.Date(date.getTime());
    }
```


```
// CASE 4
private static Class<? extends Date> verifyDateType(Class<? extends Date> dateType) {
    if ( dateType != Date.class && dateType != java.sql.Date.class && dateType != Timestamp.class ) {
      throw new IllegalArgumentException("Date type must be one of " + Date.class + ", " + Timestamp.class + ", or " + java.sql.Date.class + " but was " + dateType);
    }
    return dateType;
  }

```