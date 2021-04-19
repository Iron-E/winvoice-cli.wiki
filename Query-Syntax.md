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
YamlContactQuery =
  Tab* 'address:literal_newline'
  YamlLocationQuery 'literal_newline'
  Tab* 'email:literal_newline'
  YamlContactQueryEmail
  Tab* 'phone:literal_newline'
  YamlContactQueryPhone
```

A query for the `email` field of a `Contact`.

```ungram
YamlContactQueryEmail =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Email
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlEmailList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlEmailList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlEmailList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlEmailListItem max:YamlEmailListItem
```

A list of `Email` addresses.

```ungram
YamlEmailList =
  '[]'
| YamlEmailListItem YamlEmailListItem*
```

An item in a list of `Email` addresses.

```ungram
YamlEmailListItem = 'literal_newline' OneOrMoreTab '- ' Email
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
YamlContactQueryPhone =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Phone
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlPhoneList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlPhoneList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlPhoneList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlPhoneListItem max:YamlPhoneListItem
```

A list of `Phone` numbers.

```ungram
YamlPhoneList =
  '[]'
| YamlPhoneListItem YamlPhoneListItem*
```

An item in a list of `Phone` numbers.

```ungram
YamlPhoneListItem = 'literal_newline' OneOrMoreTab '- ' Phone
```

A standard phone number. Contains an optional country code (e.g. 1-555-627-5309 or 555-627-5309).

```ungram
Phone = '"' (Integer Integer* '-')? Integer Integer Integer '-' Integer Integer Integer '-' Integer Integer Integer Integer '"'
```

### `Employee`s

A query for an `Employee`.

```ungram
YamlEmployeeQuery =
  Tab* 'contact' '_' 'info:literal_newline'
  YamlContactQuery 'literal_newline'
  Tab* 'id:literal_newline'
  YamlUuidQuery 'literal_newline'
  Tab* 'organization:literal_newline'
  YamlOrganizationQuery 'literal_newline'
  Tab* 'person:literal_newline'
  YamlPersonQuery 'literal_newline'
  Tab* 'title:literal_newline'
  YamlStringQuery 'literal_newline'
  Tab* 'status:literal_newline'
  YamlEmployeeStatusQuery
```

A query for the `EmployeeStatus` type.

```ungram
YamlEmployeeStatusQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue EmployeeStatus
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlEmployeeStatusList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlEmployeeStatusList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlEmployeeStatusList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlEmployeeStatusListItem max:YamlEmployeeStatusListItem
```

A list of `EmployeeStatus`.

```ungram
YamlEmployeeStatusList =
  '[]'
| YamlEmployeeStatusListItem YamlEmployeeStatusListItem*
```

An item in a list of `EmployeeStatus`.

```ungram
YamlEmployeeStatusListItem = 'literal_newline' OneOrMoreTab '- ' EmployeeStatus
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
YamlExpenseQuery =
  Tab* 'category:literal_newline'
  YamlExpenseQueryCategory
  Tab* 'cost:literal_newline'
  YamlMoneyQuery
  Tab* 'description:literal_newline'
  YamlStringQuery
```

A query for the `ExpenseCategory` type.

```ungram
YamlExpenseQueryCategory =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue ExpenseCategory
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlExpenseCategoryList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlExpenseCategoryList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlExpenseCategoryList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlExpenseCategoryListItem max:YamlExpenseCategoryListItem
```

A list of `ExpenseCategory`.

```ungram
YamlExpenseCategoryList =
  '[]'
| YamlExpenseCategoryListItem YamlExpenseCategoryListItem*
```

An item in a list of `ExpenseCategory`.

```ungram
YamlExpenseCategoryListItem = 'literal_newline' OneOrMoreTab '- ' ExpenseCategory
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
YamlInvoiceQuery =
  Tab* 'date:literal_newline'
  YamlInvoiceDateQuery 'literal_newline'
  Tab* 'hourly' '_' 'rate:literal_newline'
  YamlMoneyQuery
```

#### `InvoiceDate`s

A query for the date of an `Invoice`.

```ungram
YamlInvoiceDateQuery =
  Tab* 'issued:literal_newline'
  YamlDateTimeQuery 'literal_newline'
  Tab* 'paid:literal_newline'
  YamlOptionalDateTimeQuery
```

### `Job`s

A query for a `Job`.

```ungram
YamlJobQuery =
  Tab* 'client:literal_newline'
  YamlOrganizationQuery 'literal_newline'
  Tab* 'date' '_' 'open:literal_newline'
  YamlOptionalDateTimeQuery 'literal_newline'
  Tab* 'date' '_' 'close:literal_newline'
  YamlDateTimeQuery 'literal_newline'
  Tab* 'id:literal_newline'
  YamlUuidQuery 'literal_newline'
  Tab* 'invoice:literal_newline'
  YamlInvoiceQuery 'literal_newline'
  Tab* 'notes:literal_newline'
  YamlStringQuery 'literal_newline'
  Tab* 'objectives:literal_newline'
  YamlStringQuery 'literal_newline'
  Tab* 'timesheets:literal_newline'
  YamlTimesheetQuery
```

### `Location`s

A query for a `Location`.

```ungram
YamlLocationQuery =
  Tab* 'id:literal_newline'
  YamlUuidQuery 'literal_newline'
  Tab* 'outer:literal_newline'
  YamlLocationQueryOuter 'literal_newline'
  Tab* 'name:literal_newline'
  YamlStringQuery
```

A query for the `outer` `Location` of some `Location`.

> __Example:__ _Arizona_ is the `outer` `Location` of _Phoenix_.

```ungram
YamlLocationQueryOuter =
  MatchAny
| MatchCondition 'None'
| MatchCondition 'Some' 'literal_newline'
  YamlLocationQuery
```

### `Organization`s

A query for an `Organization`.

```ungram
TomlOrganizationQuery =
  Tab* 'id:literal_newline'
  TomlUuidQuery 'literal_newline'
  Tab* 'location:literal_newline'
  TomlLocationQuery
  Tab* 'name:literal_newline'
  TomlStringQuery
```

### `Person`s

A query for a `Person`.

```ungram
YamlPersonQuery =
  Tab* 'id:literal_newline'
  YamlUuidQuery 'literal_newline'
  Tab* 'name:literal_newline'
  YamlStringQuery
```

### `Timesheet`s

A query for a `Timesheet`.

```ungram
YamlTimesheetQuery =
  Tab* 'employee:literal_newline'
  YamlEmployeeQuery
  Tab* 'expenses:literal_newline'
  YamlExpenseQuery
  Tab* 'time' '_' 'begin:literal_newline'
  YamlDateTimeQuery 'literal_newline'
  Tab* 'time' '_' 'end:literal_newline'
  YamlOptionalDateTimeQuery
  Tab* 'work' '_' 'notes:literal_newline'
  YamlStringQuery
```

## Other

Definitions for how other types of data should be composed.

### `Date`s and `Time`s

A query for the `DateTime` type.

```ungram
YamlDateTimeQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue DateTime
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlDateTimeList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlDateTimeList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlDateTimeList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlDateTimeListItem max:YamlDateTimeListItem
```

A list of `DateTime`.

```ungram
YamlDateTimeList =
  '[]'
| YamlDateTimeListItem YamlDateTimeListItem*
```

An item in a list of `DateTime`.

```ungram
YamlDateTimeListItem = 'literal_newline' OneOrMoreTab '- ' DateTime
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

```ungram
///
/// Also includes an offset to allow accounting for different timezones (e.g. -04:00 for EST)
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
YamlOptionalDateTimeQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue OptionalDateTime
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlOptionalDateTimeList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlOptionalDateTimeList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlOptionalDateTimeList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlOptionalDateTimeListItem max:YamlOptionalDateTimeListItem
```

A list of `OptionalDateTime`.

```ungram
YamlOptionalDateTimeList =
  '[]'
| YamlOptionalDateTimeListItem YamlOptionalDateTimeListItem*
```

An item in a list of `OptionalDateTime`.

```ungram
YamlOptionalDateTimeListItem = 'literal_newline' OneOrMoreTab '- ' OptionalDateTime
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
MatchCondition = OneOrMoreTab 'condition: '
```

A value for a `MatchCondition`. Not needed for `MatchAny`.

```ungram
MatchValue = OneOrMoreTab 'value: '
```

### `Money`

A query for some amount of a currency.

```ungram
YamlMoneyQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Money
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlMoneyList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlMoneyList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlMoneyList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlMoneyListItem max:YamlMoneyListItem
```

A list of `Money`

```ungram
YamlMoneyList =
  '[]'
| YamlMoneyListItem YamlMoneyListItem*
```

An item in a list of `Money`.

```ungram
YamlMoneyListItem = 'literal_newline' OneOrMoreTab '- ' Money
```

An `amount` of some `currency` according to ISO-4217 currency codes.

```ungram
Money =
  Tab* 'amount: "' Integer Integer* ('.' Integer Integer)? '"literal_newline'
  Tab* 'currency: iso_4217'
```

### `String`s

A query for the `String` type.

```ungram
YamlStringQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue String
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlStringList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlStringList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlStringList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlStringListItem max:YamlStringListItem
```

A list of `String`s.

```ungram
YamlStringList =
  '[]'
| YamlStringListItem YamlStringListItem*
```

An item in a list of `String`s.

```ungram
YamlStringListItem = 'literal_newline' OneOrMoreTab '- ' String
```

Any string literal.

```ungram
String =
  '"' 'literal_character'* '"'
| (Integer|'literal_letter') (Integer|'literal_letter')*
```

### `Tab`s

```ungram
OneOrMoreTab = Tab Tab*
```

YAML doesn't like literal tabs. Use spaces!

```ungram
Tab = '  '
```

### `Uuid`s

A query for the `Uuid` type.

```ungram
YamlUuidQuery =
  MatchAny
| MatchCondition 'EqualTo' 'literal_newline'
  MatchValue Uuid
| MatchCondition 'HasAll' 'literal_newline'
  MatchValue YamlUuidList
| MatchCondition 'HasAny' 'literal_newline'
  MatchValue YamlUuidList
| MatchCondition 'HasNone' 'literal_newline'
  MatchValue YamlUuidList
| MatchCondition 'InRange' 'literal_newline'
  MatchValue min:YamlUuidListItem max:YamlUuidListItem
```

A list of `Uuid`s.

```ungram
YamlUuidList =
  '[]'
| YamlUuidListItem YamlUuidListItem*
```

An item in a list of `Uuid`s.

```ungram
YamlUuidListItem = 'literal_newline' OneOrMoreTab '- ' Uuid
```

A universally-unique identifier.

```ungram
Uuid = '"' UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter '-' UuidCharacter UuidCharacter UuidCharacter UuidCharacter '-' UuidCharacter UuidCharacter UuidCharacter UuidCharacter '-' UuidCharacter UuidCharacter UuidCharacter UuidCharacter '-' UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter UuidCharacter '"'
```

A character which is part of some `Uuid`.

```ungram
UuidCharacter = AlphabetLowercase | Integer
```