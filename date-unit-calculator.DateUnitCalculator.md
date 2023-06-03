# Class: DateUnitCalculator

[date-unit-calculator](../wiki/date-unit-calculator).DateUnitCalculator

Calculator for calculating date unit conversions.

## Table of contents

### Constructors

- [constructor](../wiki/date-unit-calculator.DateUnitCalculator#constructor)

### Properties

- [conversionTable](../wiki/date-unit-calculator.DateUnitCalculator#conversiontable)
- [timeUnitKeys](../wiki/date-unit-calculator.DateUnitCalculator#timeunitkeys)

### Methods

- [abbreviatedUnit](../wiki/date-unit-calculator.DateUnitCalculator#abbreviatedunit)
- [addUnits](../wiki/date-unit-calculator.DateUnitCalculator#addunits)
- [between](../wiki/date-unit-calculator.DateUnitCalculator#between)
- [millisecondsPerUnit](../wiki/date-unit-calculator.DateUnitCalculator#millisecondsperunit)
- [pluralUnit](../wiki/date-unit-calculator.DateUnitCalculator#pluralunit)
- [throwIfInvalidAdditionInput](../wiki/date-unit-calculator.DateUnitCalculator#throwifinvalidadditioninput)
- [throwIfInvalidBetweenInput](../wiki/date-unit-calculator.DateUnitCalculator#throwifinvalidbetweeninput)
- [validateDateInput](../wiki/date-unit-calculator.DateUnitCalculator#validatedateinput)
- [validateDateRange](../wiki/date-unit-calculator.DateUnitCalculator#validatedaterange)
- [validateNonNegativeUnitInput](../wiki/date-unit-calculator.DateUnitCalculator#validatenonnegativeunitinput)
- [validateUnitInput](../wiki/date-unit-calculator.DateUnitCalculator#validateunitinput)

## Constructors

### constructor

• **new DateUnitCalculator**()

Constructs a new DateUnitCalculator instance.

#### Defined in

[date-unit-calculator.ts:18](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L18)

## Properties

### conversionTable

• `Private` `Readonly` **conversionTable**: [`DateUnitConversionTable`](../wiki/date-unit-conversion-map.DateUnitConversionTable)

The conversion table containing the date unit converters.

#### Defined in

[date-unit-calculator.ts:11](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L11)

___

### timeUnitKeys

• `Private` `Readonly` **timeUnitKeys**: [`TimeUnit`](../wiki/units-of-time#timeunit)[] = `[]`

#### Defined in

[date-unit-calculator.ts:13](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L13)

## Methods

### abbreviatedUnit

▸ **abbreviatedUnit**(`unit`): `string`

Retrieves the abbreviated form of the specified unit.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to retrieve the abbreviated form for. |

#### Returns

`string`

The abbreviated form of the unit.

#### Defined in

[date-unit-calculator.ts:57](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L57)

___

### addUnits

▸ **addUnits**(`unit`, `value`, `startDate`): `Date`

Adds the specified number of units to the given date.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to add. |
| `value` | `number` | The number of units to add. |
| `startDate` | `Date` | The start date. |

#### Returns

`Date`

The new date after adding the units.

#### Defined in

[date-unit-calculator.ts:69](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L69)

___

### between

▸ **between**(`unit`, `startDate`, `endDate`): `number`

Calculates the number of units between two dates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to calculate. |
| `startDate` | `Date` | The start date. |
| `endDate` | `Date` | The end date. |

#### Returns

`number`

The number of units between the two dates.

#### Defined in

[date-unit-calculator.ts:81](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L81)

___

### millisecondsPerUnit

▸ **millisecondsPerUnit**(`unit`): `number`

Retrieves the number of milliseconds per unit for the specified unit.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to retrieve the milliseconds per unit for. |

#### Returns

`number`

The number of milliseconds per unit.

#### Defined in

[date-unit-calculator.ts:37](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L37)

___

### pluralUnit

▸ **pluralUnit**(`unit`): `string`

Retrieves the plural form of the specified unit.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) | The unit to retrieve the plural form for. |

#### Returns

`string`

The plural form of the unit.

#### Defined in

[date-unit-calculator.ts:47](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L47)

___

### throwIfInvalidAdditionInput

▸ `Private` **throwIfInvalidAdditionInput**(`unit`, `value`, `startDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) |
| `value` | `number` |
| `startDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:110](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L110)

___

### throwIfInvalidBetweenInput

▸ `Private` **throwIfInvalidBetweenInput**(`unit`, `startDate`, `endDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) |
| `startDate` | `Date` |
| `endDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:120](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L120)

___

### validateDateInput

▸ `Private` **validateDateInput**(`date`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:98](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L98)

___

### validateDateRange

▸ `Private` **validateDateRange**(`startDate`, `endDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `startDate` | `Date` |
| `endDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:86](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L86)

___

### validateNonNegativeUnitInput

▸ `Private` **validateNonNegativeUnitInput**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:92](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L92)

___

### validateUnitInput

▸ `Private` **validateUnitInput**(`unit`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `unit` | [`TimeUnit`](../wiki/units-of-time#timeunit) |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:104](https://github.com/mikejg101/timespan/blob/090c398/src/date-unit-calculator.ts#L104)
