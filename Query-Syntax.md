# Query Syntax

CLInvoice supports querying through [YAML](https://yaml.org/). Each query draws upon the same consistent "matching" syntax in order for users to describe what they are searching for.

> __Technical note:__
>
> The query is a structure which is serialized into YAML for users to edit. The syntax below merely describes a condition for valid deserialization.

If you are looking for other definitions on this page, use `Ctrl+F` (or `Command+F` on Mac) and search for `<definition>  =` to find it.

## Queries

Definitions for how high-level queries should be composed.

### `Contact` Information

A query for a `Contact`.

```ungram
ContactQuery =
  'address:literal_newline'
  LocationQuery 'literal_newline'
  'email:literal_newline'
  ContactQueryEmail
  'phone:literal_newline'
  ContactQueryPhone
```

A query for the `email` field of a `Contact`.

```ungram
ContactQueryEmail =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ContactQueryEmail)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Email
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue Email
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue EmailList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue EmailList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue EmailList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:EmailListItem max:EmailListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue Email
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  ContactQueryEmail
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ContactQueryEmail)*
```

A list of `Email` addresses.

```ungram
EmailList =
  '[]'
| EmailListItem EmailListItem*
```

An item in a list of `Email` addresses.

```ungram
EmailListItem = 'literal_newline' '- ' Email
```

A valid email address.

> __NOTE:__ definition may not comprise all valid email addresses, only most.

* __Example:__ `foo@bar.io`

```ungram
Email = '"' EmailPrefix '@' EmailDomain '.top_level_domain' '"'
```

The part of an email before the `@`.

```ungram
EmailPrefix =
  AlphabetLowercase EmailPrefix*
| Integer EmailPrefix*
| (AlphabetLowercase|Integer) ('-'|'_'|'.') (AlphabetLowercase|Integer) EmailPrefix*
```

The part of an email after the `@`.

```ungram
EmailDomain = (AlphabetLowercase|Integer) (AlphabetLowercase|Integer|'-')* (AlphabetLowercase|Integer)
```

A query for the `phone` field of a `Contact`.

```ungram
ContactQueryPhone =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ContactQueryPhone)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Phone
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue Phone
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue PhoneList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue PhoneList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue PhoneList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:PhoneListItem max:PhoneListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue Phone
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  ContactQueryPhone
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ContactQueryPhone)*
```

A list of `Phone` numbers.

```ungram
PhoneList =
  '[]'
| PhoneListItem PhoneListItem*
```

An item in a list of `Phone` numbers.

```ungram
PhoneListItem = 'literal_newline' '- ' Phone
```

A standard phone number. Contains an optional country code (e.g. 1-555-627-5309 or 555-627-5309).

```ungram
Phone = '"' (Integer Integer* '-')? Integer Integer Integer '-' Integer Integer Integer '-' Integer Integer Integer Integer '"'
```

### `Employee`s

A query for an `Employee`.

```ungram
EmployeeQuery =
  'contact' '_' 'info:literal_newline'
  ContactQuery 'literal_newline'
  'id:literal_newline'
  UuidQuery 'literal_newline'
  'organization:literal_newline'
  OrganizationQuery 'literal_newline'
  'person:literal_newline'
  PersonQuery 'literal_newline'
  'title:literal_newline'
  StringQuery 'literal_newline'
  'status:literal_newline'
  EmployeeStatusQuery
```

A query for the `EmployeeStatus` type.

```ungram
EmployeeStatusQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' EmployeeStatusQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue EmployeeStatus
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue EmployeeStatus
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue EmployeeStatusList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue EmployeeStatusList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue EmployeeStatusList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:EmployeeStatusListItem max:EmployeeStatusListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue EmployeeStatus
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  EmployeeStatusQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' EmployeeStatusQuery)*
```

A list of `EmployeeStatus`.

```ungram
EmployeeStatusList =
  '[]'
| EmployeeStatusListItem EmployeeStatusListItem*
```

An item in a list of `EmployeeStatus`.

```ungram
EmployeeStatusListItem = 'literal_newline' '- ' EmployeeStatus
```

The status of an `Employee`.

```ungram
EmployeeStatus =
  'Employed',
| 'NotEmployed'
| 'Representative'
```

### `Expense`s

A query for an `Expense`.

```ungram
ExpenseQuery =
  'category:literal_newline'
  ExpenseQueryCategory
  'cost:literal_newline'
  MoneyQuery
  'description:literal_newline'
  StringQuery
```

A query for the `ExpenseCategory` type.

```ungram
ExpenseQueryCategory =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ExpenseCategoryQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue ExpenseCategory
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue ExpenseCategory
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue ExpenseCategoryList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue ExpenseCategoryList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue ExpenseCategoryList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:ExpenseCategoryListItem max:ExpenseCategoryListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue ExpenseCategory
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  ExpenseCategoryQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' ExpenseCategoryQuery)*
```

A list of `ExpenseCategory`.

```ungram
ExpenseCategoryList =
  '[]'
| ExpenseCategoryListItem ExpenseCategoryListItem*
```

An item in a list of `ExpenseCategory`.

```ungram
ExpenseCategoryListItem = 'literal_newline' '- ' ExpenseCategory
```

The category of an `Expense`.

```ungram
ExpenseCategory =
  'Food'
| 'Item'
| 'Other'
| 'Service'
| 'Software'
| 'Travel'
```

### `Invoice`s

A query for an `Invoice`.

```ungram
InvoiceQuery =
  'date:literal_newline'
  InvoiceDateQuery 'literal_newline'
  'hourly' '_' 'rate:literal_newline'
  MoneyQuery
```

#### `InvoiceDate`s

A query for the date of an `Invoice`.

```ungram
InvoiceDateQuery =
  'issued:literal_newline'
  DateTimeQuery 'literal_newline'
  'paid:literal_newline'
  OptionalDateTimeQuery
```

### `Job`s

A query for a `Job`.

```ungram
JobQuery =
  'client:literal_newline'
  OrganizationQuery 'literal_newline'
  'date' '_' 'open:literal_newline'
  OptionalDateTimeQuery 'literal_newline'
  'date' '_' 'close:literal_newline'
  DateTimeQuery 'literal_newline'
  'id:literal_newline'
  UuidQuery 'literal_newline'
  'invoice:literal_newline'
  InvoiceQuery 'literal_newline'
  'notes:literal_newline'
  StringQuery 'literal_newline'
  'objectives:literal_newline'
  StringQuery 'literal_newline'
  'timesheets:literal_newline'
  TimesheetQuery
```

### `Location`s

A query for a `Location`.

```ungram
LocationQuery =
  'id:literal_newline'
  UuidQuery 'literal_newline'
  'outer:literal_newline'
  LocationQueryOuter 'literal_newline'
  'name:literal_newline'
  StringQuery
```

A query for the `outer` `Location` of some `Location`.

> __Example:__ _Arizona_ is the `outer` `Location` of _Phoenix_.

```ungram
LocationQueryOuter =
  MatchAny
| MatchCondition 'None'
| MatchCondition 'Some' 'literal_newline'
  LocationQuery
```

### `Organization`s

A query for an `Organization`.

```ungram
TomlOrganizationQuery =
  'id:literal_newline'
  TomlUuidQuery 'literal_newline'
  'location:literal_newline'
  TomlLocationQuery
  'name:literal_newline'
  TomlStringQuery
```

### `Person`s

A query for a `Person`.

```ungram
PersonQuery =
  'id:literal_newline'
  UuidQuery 'literal_newline'
  'name:literal_newline'
  StringQuery
```

### `Timesheet`s

A query for a `Timesheet`.

```ungram
TimesheetQuery =
  'employee:literal_newline'
  EmployeeQuery
  'expenses:literal_newline'
  ExpenseQuery
  'time' '_' 'begin:literal_newline'
  DateTimeQuery 'literal_newline'
  'time' '_' 'end:literal_newline'
  OptionalDateTimeQuery
  'work' '_' 'notes:literal_newline'
  StringQuery
```

## Other

Definitions for how other types of data should be composed.

### `Date`s and `Time`s

A query for the `DateTime` type.

```ungram
DateTimeQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' DateTimeQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue DateTime
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue DateTime
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue DateTimeList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue DateTimeList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue DateTimeList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:DateTimeListItem max:DateTimeListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue DateTime
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  DateTimeQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' DateTimeQuery)*
```

A list of `DateTime`.

```ungram
DateTimeList =
  '[]'
| DateTimeListItem DateTimeListItem*
```

An item in a list of `DateTime`.

```ungram
DateTimeListItem = 'literal_newline' '- ' DateTime
```

A combination of `Date` and `Time`. The fields are separated by a literal 'T'.

```ungram
DateTime = '"' Date 'T' Time '"'
```

A combination of `Year`, `Month`, and `Day` (e.g. 2000-01-01 for January 1st, 2000)

```ungram
Date = Year '-' Month '-' Day
```

A combination of `Hour`, `Minute`, and `Second` (e.g. 21:30:00 for 9:30PM).

Also includes an offset to allow accounting for different timezones (e.g. -04:00 for EST)

```ungram
Time = Hour ':' Minute ':' Second '-' offset_hour:Hour ':' offset_minute:Minute
```

A year (e.g. 2000)

```ungram
Year = Integer Integer*
```

A month of the `Year`, where the number equates to which month it is (e.g. 12 for 'December')

```ungram
Month =
  '0' Integer
| '1' ('0'|'1'|'2')
```

A day of the `Month`. Valid number of days depend on which `Month` it is.

```ungram
Day =
  ('0'|'1'|'2') Integer
| '3' ('0'|'1')
```

An hour of the `Day`. AM/PM is encoded in 24-hour time (e.g. 14 for 2PM)

```ungram
Hour =
  ('0'|'1') Integer
| '2' ('0'|'1'|'2'|'3')
```

A minute of the `Hour`. Cannot go over 60— that would be the next `Hour`.

```ungram
Minute = ('0'|'1'|'2'|'3'|'4'|'5') Integer
```

Seconds of a `Minute`. Has the same formatting as `Minute`.

```ungram
Second = Minute
```

A query for the `OptionalDateTime` type.

```ungram
OptionalDateTimeQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' OptionalDateTimeQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue OptionalDateTime
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue OptionalDateTime
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue OptionalDateTimeList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue OptionalDateTimeList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue OptionalDateTimeList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:OptionalDateTimeListItem max:OptionalDateTimeListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue OptionalDateTime
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  OptionalDateTimeQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' OptionalDateTimeQuery)*
```

A list of `OptionalDateTime`.

```ungram
OptionalDateTimeList =
  '[]'
| OptionalDateTimeListItem OptionalDateTimeListItem*
```

An item in a list of `OptionalDateTime`.

```ungram
OptionalDateTimeListItem = 'literal_newline' '- ' OptionalDateTime
```

A `DateTime` which can either be null (`~`) or a value.

```ungram
OptionalDateTime =
  '~'
| DateTime
```

### `Match`ing

A `Match` for anything.

```ungram
MatchAny = MatchCondition 'Any'
```

A condition for a `Match`

```ungram
MatchCondition = 'condition: '
```

A value for a `MatchCondition`. Not needed for `MatchAny`.

```ungram
MatchValue = 'value: '
```

### `Money`

A query for some amount of a currency.

```ungram
MoneyQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' MoneyQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Money
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue Money
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue MoneyList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue MoneyList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue MoneyList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:MoneyListItem max:MoneyListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue Money
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  MoneyQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' MoneyQuery)*
```

A list of `Money`

```ungram
MoneyList =
  '[]'
| MoneyListItem MoneyListItem*
```

An item in a list of `Money`.

```ungram
MoneyListItem = 'literal_newline' '- ' Money
```

An `amount` of some `currency` according to ISO-4217 currency codes.

```ungram
Money =
  'amount: "' Integer Integer* ('.' Integer Integer)? '"literal_newline'
  'currency: iso_4217'
```

### `String`s

A query for the `String` type. For `literal_regex`, see [this documentation](https://docs.rs/regex#syntax).

> __Note:__ the argument for `Contains` is case insensitive.

```ungram
StringQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' StringQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue String
| MatchCondition 'Contains' 'literal_newline'
  MatchValue String
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  StringQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' StringQuery)*
| MatchCondition 'Regex' 'literal_newline'
  MatchValue '"literal_regex"'
```


Any string literal.

```ungram
String =
  '"' 'literal_char'* '"'
| (Integer|'literal_letter') (Integer|'literal_letter')*
```

### `Tab`s

YAML doesn't like literal tabs. Use spaces!

### `Uuid`s

A query for the `Uuid` type.

```ungram
UuidQuery =
| MatchCondition 'And' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' UuidQuery)*
| MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Uuid
| MatchCondition 'GreaterThan' 'literal_newline'
  MatchValue Uuid
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue UuidList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue UuidList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue UuidList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:UuidListItem max:UuidListItem
| MatchCondition 'LessThan' 'literal_newline'
  MatchValue Uuid
| MatchCondition 'Not' 'literal_newline'
  MatchValue 'literal_newline'
  UuidQuery
| MatchCondition 'Or' 'literal_newline'
  MatchValue 'literal_newline'
  ('- ' UuidQuery)*
```

A list of `Uuid`s.

```ungram
UuidList =
  '[]'
| UuidListItem UuidListItem*
```

An item in a list of `Uuid`s.

```ungram
UuidListItem = 'literal_newline' '- ' Uuid
```

A universally-unique identifier.

```ungram
Uuid = '"' UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar '-' UuidChar UuidChar UuidChar UuidChar '-' UuidChar UuidChar UuidChar UuidChar '-' UuidChar UuidChar UuidChar UuidChar '-' UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar UuidChar '"'
```

A character which is part of some `Uuid`.

```ungram
UuidChar = AlphabetLowercase | Integer
```