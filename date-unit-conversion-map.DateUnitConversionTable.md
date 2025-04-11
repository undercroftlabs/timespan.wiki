# Class: DateUnitConversionTable

[date-unit-conversion-map](../wiki/date-unit-conversion-map).DateUnitConversionTable

A table of date unit converters for different time units.

## Table of contents

### Constructors

- [constructor](../wiki/date-unit-conversion-map.DateUnitConversionTable#constructor)

### Properties

- [conversionTable](../wiki/date-unit-conversion-map.DateUnitConversionTable#conversiontable)
- [dayConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#dayconverter)
- [hourConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#hourconverter)
- [millisecondConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#millisecondconverter)
- [minuteConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#minuteconverter)
- [monthConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#monthconverter)
- [secondConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#secondconverter)
- [weekConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#weekconverter)
- [yearConverter](../wiki/date-unit-conversion-map.DateUnitConversionTable#yearconverter)

### Methods

- [get](../wiki/date-unit-conversion-map.DateUnitConversionTable#get)
- [getTimeUnits](../wiki/date-unit-conversion-map.DateUnitConversionTable#gettimeunits)

## Constructors

### constructor

• **new DateUnitConversionTable**()

## Properties

### conversionTable

• `Private` `Readonly` **conversionTable**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `M` | `DateUnitConverter` |
| `d` | `DateUnitConverter` |
| `day` | `DateUnitConverter` |
| `days` | `DateUnitConverter` |
| `dy` | `DateUnitConverter` |
| `dys` | `DateUnitConverter` |
| `h` | `DateUnitConverter` |
| `hour` | `DateUnitConverter` |
| `hours` | `DateUnitConverter` |
| `hr` | `DateUnitConverter` |
| `hrs` | `DateUnitConverter` |
| `m` | `DateUnitConverter` |
| `millisecond` | `DateUnitConverter` |
| `milliseconds` | `DateUnitConverter` |
| `min` | `DateUnitConverter` |
| `mins` | `DateUnitConverter` |
| `minute` | `DateUnitConverter` |
| `minutes` | `DateUnitConverter` |
| `mo` | `DateUnitConverter` |
| `month` | `DateUnitConverter` |
| `months` | `DateUnitConverter` |
| `mos` | `DateUnitConverter` |
| `ms` | `DateUnitConverter` |
| `msec` | `DateUnitConverter` |
| `mss` | `DateUnitConverter` |
| `s` | `DateUnitConverter` |
| `sec` | `DateUnitConverter` |
| `second` | `DateUnitConverter` |
| `seconds` | `DateUnitConverter` |
| `secs` | `DateUnitConverter` |
| `w` | `DateUnitConverter` |
| `week` | `DateUnitConverter` |
| `weeks` | `DateUnitConverter` |
| `wk` | `DateUnitConverter` |
| `wks` | `DateUnitConverter` |
| `y` | `DateUnitConverter` |
| `year` | `DateUnitConverter` |
| `years` | `DateUnitConverter` |
| `yr` | `DateUnitConverter` |
| `yrs` | `DateUnitConverter` |

#### Defined in

[date-unit-conversion-map.ts:25](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L25)

___

### dayConverter

• `Private` `Readonly` **dayConverter**: `DayConverter`

#### Defined in

[date-unit-conversion-map.ts:19](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L19)

___

### hourConverter

• `Private` `Readonly` **hourConverter**: `HourConverter`

#### Defined in

[date-unit-conversion-map.ts:20](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L20)

___

### millisecondConverter

• `Private` `Readonly` **millisecondConverter**: `MillisecondConverter`

#### Defined in

[date-unit-conversion-map.ts:23](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L23)

___

### minuteConverter

• `Private` `Readonly` **minuteConverter**: `MinuteConverter`

#### Defined in

[date-unit-conversion-map.ts:21](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L21)

___

### monthConverter

• `Private` `Readonly` **monthConverter**: `MonthConverter`

#### Defined in

[date-unit-conversion-map.ts:17](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L17)

___

### secondConverter

• `Private` `Readonly` **secondConverter**: `SecondConverter`

#### Defined in

[date-unit-conversion-map.ts:22](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L22)

___

### weekConverter

• `Private` `Readonly` **weekConverter**: `WeekConverter`

#### Defined in

[date-unit-conversion-map.ts:18](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L18)

___

### yearConverter

• `Private` `Readonly` **yearConverter**: `YearConverter`

#### Defined in

[date-unit-conversion-map.ts:16](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L16)

## Methods

### get

▸ **get**(`unit`): `DateUnitConverter`

Retrieves the date unit converter for the specified unit.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to retrieve the converter for. |

#### Returns

`DateUnitConverter`

The date unit converter.

**`Throws`**

If an invalid date unit is specified.

#### Defined in

[date-unit-conversion-map.ts:90](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L90)

___

### getTimeUnits

▸ **getTimeUnits**(): `string`[]

Get the time unit available in the conversion table.

#### Returns

`string`[]

The available time units.

#### Defined in

[date-unit-conversion-map.ts:74](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-conversion-map.ts#L74)
