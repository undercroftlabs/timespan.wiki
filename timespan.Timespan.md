# Class: Timespan

[timespan](../wiki/timespan).Timespan

## Table of contents

### Constructors

- [constructor](../wiki/timespan.Timespan#constructor)

### Properties

- [endDate](../wiki/timespan.Timespan#enddate)
- [startDate](../wiki/timespan.Timespan#startdate)
- [stringValue](../wiki/timespan.Timespan#stringvalue)
- [timeDiff](../wiki/timespan.Timespan#timediff)
- [timeFrame](../wiki/timespan.Timespan#timeframe)
- [inputStringPattern](../wiki/timespan.Timespan#inputstringpattern)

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
- [fromString](../wiki/timespan.Timespan#fromstring)
- [isKeyOf](../wiki/timespan.Timespan#iskeyof)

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

[timespan.ts:59](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L59)

## Properties

### endDate

• `Private` `Readonly` **endDate**: `Date`

#### Defined in

[timespan.ts:8](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L8)

___

### startDate

• `Private` `Readonly` **startDate**: `Date`

#### Defined in

[timespan.ts:7](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L7)

___

### stringValue

• `Private` `Readonly` **stringValue**: `string`

#### Defined in

[timespan.ts:10](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L10)

___

### timeDiff

• `Private` `Readonly` **timeDiff**: `number`

#### Defined in

[timespan.ts:9](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L9)

___

### timeFrame

• `Private` `Readonly` **timeFrame**: [`TimeFrame`](../wiki/timeframe.TimeFrame)

#### Defined in

[timespan.ts:11](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L11)

___

### inputStringPattern

▪ `Static` `Private` `Readonly` **inputStringPattern**: `RegExp`

#### Defined in

[timespan.ts:12](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L12)

## Accessors

### end

• `get` **end**(): `Date`

Get the end date of the timespan.

#### Returns

`Date`

The end date.

#### Defined in

[timespan.ts:79](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L79)

___

### start

• `get` **start**(): `Date`

Get the start date of the timespan.

#### Returns

`Date`

The start date.

#### Defined in

[timespan.ts:71](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L71)

## Methods

### calculateString

▸ `Private` **calculateString**(): `string`

Calculate the string representation of the timespan.

#### Returns

`string`

The string representation of the timespan.

#### Defined in

[timespan.ts:200](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L200)

___

### calculateTimeFrame

▸ `Private` **calculateTimeFrame**(): [`TimeFrame`](../wiki/timeframe.TimeFrame)

Calculate the TimeFrame representation of the timespan.

#### Returns

[`TimeFrame`](../wiki/timeframe.TimeFrame)

The TimeFrame object representing the timespan.

#### Defined in

[timespan.ts:167](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L167)

___

### toDays

▸ **toDays**(): `number`

Convert the timespan to the total duration in days.

#### Returns

`number`

The duration in days.

#### Defined in

[timespan.ts:135](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L135)

___

### toHours

▸ **toHours**(): `number`

Convert the timespan to the total duration in hours.

#### Returns

`number`

The duration in hours.

#### Defined in

[timespan.ts:127](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L127)

___

### toMilliseconds

▸ **toMilliseconds**(): `number`

Convert the timespan to the total duration in milliseconds.

#### Returns

`number`

The duration in milliseconds.

#### Defined in

[timespan.ts:103](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L103)

___

### toMinutes

▸ **toMinutes**(): `number`

Convert the timespan to the total duration in minutes.

#### Returns

`number`

The duration in minutes.

#### Defined in

[timespan.ts:119](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L119)

___

### toMonths

▸ **toMonths**(): `number`

Convert the timespan to the total duration in months.

#### Returns

`number`

The duration in months.

#### Defined in

[timespan.ts:151](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L151)

___

### toSeconds

▸ **toSeconds**(): `number`

Convert the timespan to the total duration in seconds.

#### Returns

`number`

The duration in seconds.

#### Defined in

[timespan.ts:111](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L111)

___

### toString

▸ **toString**(): `string`

Convert the timespan to a string representation.

#### Returns

`string`

The string representation of the timespan.

#### Defined in

[timespan.ts:95](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L95)

___

### toTimeframe

▸ **toTimeframe**(): [`TimeFrame`](../wiki/timeframe.TimeFrame)

Convert the timespan to a TimeFrame object.

#### Returns

[`TimeFrame`](../wiki/timeframe.TimeFrame)

The TimeFrame object representing the timespan.

#### Defined in

[timespan.ts:87](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L87)

___

### toWeeks

▸ **toWeeks**(): `number`

Convert the timespan to the total duration in weeks.

#### Returns

`number`

The duration in weeks.

#### Defined in

[timespan.ts:143](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L143)

___

### toYears

▸ **toYears**(): `number`

Convert the timespan to the total duration in years.

#### Returns

`number`

The duration in years.

#### Defined in

[timespan.ts:159](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L159)

___

### fromString

▸ `Static` **fromString**(`input`): [`Timespan`](../wiki/timespan.Timespan)

Create a Timespan instance from a string input.

**`Throws`**

Error if the input is invalid or contains an invalid unit.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | `string` | The input string representing the timespan. |

#### Returns

[`Timespan`](../wiki/timespan.Timespan)

A Timespan instance representing the parsed timespan.

#### Defined in

[timespan.ts:20](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L20)

___

### isKeyOf

▸ `Static` `Private` **isKeyOf**<`T`\>(`unit`, `obj`): unit is T

Check if a unit is a key of a given object.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `string` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | `string` | The unit to check. |
| `obj` | `Record`<`T`, `unknown`\> | The object to check against. |

#### Returns

unit is T

True if the unit is a key of the object, false otherwise.

#### Defined in

[timespan.ts:226](https://github.com/mikejg101/timespan/blob/2a33d38/src/timespan.ts#L226)
