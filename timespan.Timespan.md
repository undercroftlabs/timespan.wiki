# Class: Timespan

[timespan](../wiki/timespan).Timespan

Represents a time span between two dates.

## Table of contents

### Constructors

- [constructor](../wiki/timespan.Timespan#constructor)

### Properties

- [endDate](../wiki/timespan.Timespan#enddate)
- [startDate](../wiki/timespan.Timespan#startdate)
- [stringValue](../wiki/timespan.Timespan#stringvalue)
- [timeDiff](../wiki/timespan.Timespan#timediff)
- [timeFrame](../wiki/timespan.Timespan#timeframe)
- [allowedWhitespacePattern](../wiki/timespan.Timespan#allowedwhitespacepattern)
- [dateUnitCalculator](../wiki/timespan.Timespan#dateunitcalculator)
- [daysPerWeek](../wiki/timespan.Timespan#daysperweek)
- [inputRegexUnitIndex](../wiki/timespan.Timespan#inputregexunitindex)
- [inputRegexValueIndex](../wiki/timespan.Timespan#inputregexvalueindex)
- [inputStringPattern](../wiki/timespan.Timespan#inputstringpattern)
- [maxInputStringLength](../wiki/timespan.Timespan#maxinputstringlength)

### Accessors

- [end](../wiki/timespan.Timespan#end)
- [start](../wiki/timespan.Timespan#start)

### Methods

- [calculateString](../wiki/timespan.Timespan#calculatestring)
- [calculateTimeFrame](../wiki/timespan.Timespan#calculatetimeframe)
- [toDays](../wiki/timespan.Timespan#todays)
- [toHours](../wiki/timespan.Timespan#tohours)
- [toMilliseconds](../wiki/timespan.Timespan#tomilliseconds)
- [toMinutes](../wiki/timespan.Timespan#tominutes)
- [toMonths](../wiki/timespan.Timespan#tomonths)
- [toSeconds](../wiki/timespan.Timespan#toseconds)
- [toString](../wiki/timespan.Timespan#tostring)
- [toTimeframe](../wiki/timespan.Timespan#totimeframe)
- [toWeeks](../wiki/timespan.Timespan#toweeks)
- [toYears](../wiki/timespan.Timespan#toyears)
- [fromDays](../wiki/timespan.Timespan#fromdays)
- [fromHours](../wiki/timespan.Timespan#fromhours)
- [fromMilliseconds](../wiki/timespan.Timespan#frommilliseconds)
- [fromMinutes](../wiki/timespan.Timespan#fromminutes)
- [fromMonths](../wiki/timespan.Timespan#frommonths)
- [fromSeconds](../wiki/timespan.Timespan#fromseconds)
- [fromString](../wiki/timespan.Timespan#fromstring)
- [fromWeeks](../wiki/timespan.Timespan#fromweeks)
- [fromYears](../wiki/timespan.Timespan#fromyears)
- [equals](../wiki/timespan.Timespan#equals)
- [compareTo](../wiki/timespan.Timespan#compareto)
- [equals](../wiki/timespan.Timespan#equals-1) (static)
- [compareTo](../wiki/timespan.Timespan#compareto-1) (static)

## Constructors

### constructor

• **new Timespan**(`start`, `end`)

Create a new Timespan instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `Date` | The start date of the timespan. |
| `end` | `Date` | The end date of the timespan. |

#### Defined in

[timespan.ts:322](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L322)

## Properties

### endDate

• `Private` `Readonly` **endDate**: `Date`

The end of the time span.

#### Defined in

[timespan.ts:19](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L19)

___

### startDate

• `Private` `Readonly` **startDate**: `Date`

The start of the time span.

#### Defined in

[timespan.ts:14](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L14)

___

### stringValue

• `Private` `Readonly` **stringValue**: `string`

We precalculate the string value when the Timespan
is created so you don't incur as much memory cost generating
it when you want to use it.

#### Defined in

[timespan.ts:31](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L31)

___

### timeDiff

• `Private` `Readonly` **timeDiff**: `number`

The number of milliseconds between the two dates.

#### Defined in

[timespan.ts:24](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L24)

___

### timeFrame

• `Private` `Readonly` **timeFrame**: [`TimeFrame`](../wiki/timeframe.TimeFrame)

We go ahead and generate the TimeFrame when the Timespan
is created. This way you can go ahead and get the timeframe
at only point without incurring any extra memory cost.

#### Defined in

[timespan.ts:38](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L38)

___

### allowedWhitespacePattern

▪ `Static` `Private` `Readonly` **allowedWhitespacePattern**: `RegExp`

/^[a-zA-Z0-9\s]+$/

This regex pattern ensures that the entire input string consists of
one or more uppercase or lowercase letters, digits, or whitespace
characters. It does not allow any other characters in the string.

This Regex, combined with some other strategies should
help reduce the vulnerability. It is still recommended to clean any input
you are using, especially if it originates from an uncontrolled source
such as a user typing input into an input field on the internet.

- ^:
This anchor asserts the start of the string. It specifies that the
matching pattern should start at the beginning of the string.

- [a-zA-Z0-9\s]+: This character set specifies the allowed characters
in the string. It matches one or more occurrences (+) of any uppercase
or lowercase letter ([a-zA-Z]), digit (0-9), or whitespace character (\s).

- $: This anchor asserts the end of the string. It specifies that the
matching pattern should end at the end of the string.

"Hello123": This input matches the pattern because it consists of
only letters and digits.

"Test String": This input matches the pattern because it consists of
only letters and whitespace characters.

"123-456": This input does not match the pattern because it contains
a hyphen character, which is not allowed.

"@#$": This input does not match the pattern because it contains special
characters that are not part of the allowed character set.

#### Defined in

[timespan.ts:140](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L140)

___

### dateUnitCalculator

▪ `Static` `Private` `Readonly` **dateUnitCalculator**: [`DateUnitCalculator`](../wiki/date-unit-calculator.DateUnitCalculator)

#### Defined in

[timespan.ts:10](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L10)

___

### daysPerWeek

▪ `Static` `Private` `Readonly` **daysPerWeek**: ``7``

The number of days in a week.

#### Defined in

[timespan.ts:56](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L56)

___

### inputRegexUnitIndex

▪ `Static` `Private` `Readonly` **inputRegexUnitIndex**: ``2``

This is the index of the unit in the inputString
regex match.

#### Defined in

[timespan.ts:50](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L50)

___

### inputRegexValueIndex

▪ `Static` `Private` `Readonly` **inputRegexValueIndex**: ``1``

This is the index of the value in the inputString
regex match.

#### Defined in

[timespan.ts:44](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L44)

___

### inputStringPattern

▪ `Static` `Private` `Readonly` **inputStringPattern**: `RegExp`

/(\d{0,10})([^\s\d]+)/g

This regex pattern /(\d{0,10})([^\s\d]+)/g aims to match and
a sequence of digits (0-9) of up to 10 characters, captured in the first group.
A series of one or more non-whitespace, non-digit characters, captured in
the second group.

No regex is perfect. It is recommended that you clean any input
you are using, especially if it originates from an uncontrolled source
such as a user typing input into an input field on the internet.

- (\d{0,10}):
This part captures a sequence of digits (0-9) that can occur between
0 and 10 times. The parentheses ( ) indicate a capturing group, which
means the matched digits will be stored and accessible separately.

- ([^\s\d]+): This part captures one or more characters that are not
whitespace and not digits. The square brackets [ ] define a character
class, and the ^ at the beginning of the class negates it. So [^\s\d]
matches any character that is not a whitespace character or a digit.
The + quantifier specifies that one or more characters should be matched.

- g:
The g flag stands for "global" and indicates that the regex should
search for all matches in the input string, rather than stopping after
the first match.

A few examples of acceptable inputs are:

1y 2M 3w 4d 5h 6m 7s 8ms

1yr 2mos 3wks 4dys 5hrs 6mins 7secs 8mss

2years 1month 3weeks 4days

#### Defined in

[timespan.ts:103](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L103)

___

### maxInputStringLength

▪ `Static` `Private` `Readonly` **maxInputStringLength**: ``75``

This sets the max allowable input string length to help reduce Regex
Denial of Service attacks. This combined with some other strategies should
help reduce the vulnerability. It is still recommended to clean any input
you are using, especially if it originates from an uncontrolled source
such as a user typing input into an input field on the internet.

#### Defined in

[timespan.ts:65](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L65)

## Accessors

### end

• `get` **end**(): `Date`

Get the end date of the timespan.

#### Returns

`Date`

The end date.

#### Defined in

[timespan.ts:342](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L342)

___

### start

• `get` **start**(): `Date`

Get the start date of the timespan.

#### Returns

`Date`

The start date.

#### Defined in

[timespan.ts:334](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L334)

## Methods

### calculateString

▸ `Private` **calculateString**(): `string`

Calculate the string representation of the timespan.

#### Returns

`string`

The string representation of the timespan.

#### Defined in

[timespan.ts:523](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L523)

___

### calculateTimeFrame

▸ `Private` **calculateTimeFrame**(): [`TimeFrame`](../wiki/timeframe.TimeFrame)

Calculate the TimeFrame representation of the timespan.

#### Returns

[`TimeFrame`](../wiki/timeframe.TimeFrame)

The TimeFrame object representing the timespan.

#### Defined in

[timespan.ts:458](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L458)

___

### toDays

▸ **toDays**(): `number`

Convert the timespan to the total duration in days.

#### Returns

`number`

The duration in days.

#### Defined in

[timespan.ts:410](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L410)

___

### toHours

▸ **toHours**(): `number`

Convert the timespan to the total duration in hours.

#### Returns

`number`

The duration in hours.

#### Defined in

[timespan.ts:398](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L398)

___

### toMilliseconds

▸ **toMilliseconds**(): `number`

Convert the timespan to the total duration in milliseconds.

#### Returns

`number`

The duration in milliseconds.

#### Defined in

[timespan.ts:366](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L366)

___

### toMinutes

▸ **toMinutes**(): `number`

Convert the timespan to the total duration in minutes.

#### Returns

`number`

The duration in minutes.

#### Defined in

[timespan.ts:386](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L386)

___

### toMonths

▸ **toMonths**(): `number`

Convert the timespan to the total duration in months.

#### Returns

`number`

The duration in months.

#### Defined in

[timespan.ts:434](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L434)

___

### toSeconds

▸ **toSeconds**(): `number`

Convert the timespan to the total duration in seconds.

#### Returns

`number`

The duration in seconds.

#### Defined in

[timespan.ts:374](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L374)

___

### toString

▸ **toString**(): `string`

Convert the timespan to a string representation.

#### Returns

`string`

The string representation of the timespan.

#### Defined in

[timespan.ts:358](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L358)

___

### toTimeframe

▸ **toTimeframe**(): [`TimeFrame`](../wiki/timeframe.TimeFrame)

Convert the timespan to a TimeFrame object.

#### Returns

[`TimeFrame`](../wiki/timeframe.TimeFrame)

The TimeFrame object representing the timespan.

#### Defined in

[timespan.ts:350](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L350)

___

### toWeeks

▸ **toWeeks**(): `number`

Convert the timespan to the total duration in weeks.

#### Returns

`number`

The duration in weeks.

#### Defined in

[timespan.ts:422](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L422)

___

### toYears

▸ **toYears**(): `number`

Convert the timespan to the total duration in years.

#### Returns

`number`

The duration in years.

#### Defined in

[timespan.ts:446](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L446)

___

### fromDays

▸ `Static` **fromDays**(`days`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of days.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `days` | `number` | The number of days for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of days.

#### Defined in

[timespan.ts:275](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L275)

___

### fromHours

▸ `Static` **fromHours**(`hours`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of hours.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hours` | `number` | The number of hours for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of hours.

#### Defined in

[timespan.ts:263](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L263)

___

### fromMilliseconds

▸ `Static` **fromMilliseconds**(`milliseconds`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of milliseconds.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `milliseconds` | `number` | The number of milliseconds for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of milliseconds.

#### Defined in

[timespan.ts:220](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L220)

___

### fromMinutes

▸ `Static` **fromMinutes**(`minutes`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of minutes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `minutes` | `number` | The number of minutes for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of minutes.

#### Defined in

[timespan.ts:251](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L251)

___

### fromMonths

▸ `Static` **fromMonths**(`months`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of months.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `months` | `number` | The number of months for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of months.

#### Defined in

[timespan.ts:299](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L299)

___

### fromSeconds

▸ `Static` **fromSeconds**(`seconds`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of seconds.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `seconds` | `number` | The number of seconds for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of seconds.

#### Defined in

[timespan.ts:239](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L239)

___

### fromString

▸ `Static` **fromString**(`input`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Create a Timespan instance from a string input.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | `string` | The input string representing the timespan. |
| `startDate` | `Date` | - |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan instance representing the parsed timespan.

**`Example`**

```ts
- "1y 2M 3w 4d 5h 6m 7s 8ms"
```

**`Example`**

```ts
- "1yr 2mos 3wks 4dys 5hrs 6mins 7secs 8mss"
```

**`Example`**

```ts
- "2years 1month 3weeks 4days"
```

**`Throws`**

Error if the input is invalid or contains an invalid unit.

#### Defined in

[timespan.ts:151](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L151)

___

### fromWeeks

▸ `Static` **fromWeeks**(`weeks`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of weeks.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `weeks` | `number` | The number of weeks for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of weeks.

#### Defined in

[timespan.ts:287](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L287)

___

### fromYears

▸ `Static` **fromYears**(`years`, `startDate?`): [`Timespan`](../wiki/timespan.Timespan)

Creates a Timespan object from a specified number of years.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `years` | `number` | The number of years for the timespan. |
| `startDate?` | `Date` | Optional start date for the timespan. If not provided, the current date is used. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan object representing the specified number of years.

#### Defined in

[timespan.ts:311](https://github.com/mikejg101/timespan/blob/96e8f07/src/timespan.ts#L311)

___

### equals

▸ **equals**(`other`, `compareBy?`): `boolean`

Check if two timespans are equal.

`compareBy` defaults to `'duration'` (total milliseconds). Pass `'range'` to require matching start and end dates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `other` | [`Timespan`](../wiki/timespan.Timespan) | The other Timespan to compare with. |
| `compareBy?` | `"range"` \| `"duration"` | `'range'` for start and end dates, `'duration'` for total duration. |

#### Returns

`boolean`

___

### compareTo

▸ **compareTo**(`other`): `number`

Compare this timespan to another by duration.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `other` | [`Timespan`](../wiki/timespan.Timespan) | The other Timespan to compare with. |

#### Returns

`number`

A negative number if this timespan is shorter, a positive number if it is longer, and `0` if the durations are equal.

___

### equals

▸ `Static` **equals**(`ts1`, `ts2`, `compareBy?`): `boolean`

Check if two timespans are equal. Same rules as the instance method.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ts1` | [`Timespan`](../wiki/timespan.Timespan) | The first Timespan. |
| `ts2` | [`Timespan`](../wiki/timespan.Timespan) | The second Timespan. |
| `compareBy?` | `"range"` \| `"duration"` | `'range'` for start and end dates, `'duration'` for total duration. |

#### Returns

`boolean`

___

### compareTo

▸ `Static` **compareTo**(`ts1`, `ts2`): `number`

Compare two timespans by duration. Same rules as the instance method.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `ts1` | [`Timespan`](../wiki/timespan.Timespan) | The first Timespan. |
| `ts2` | [`Timespan`](../wiki/timespan.Timespan) | The second Timespan. |

#### Returns

`number`
