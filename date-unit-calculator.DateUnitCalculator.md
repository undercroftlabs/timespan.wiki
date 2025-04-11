# Class: DateUnitCalculator

[date-unit-calculator](../wiki/date-unit-calculator).DateUnitCalculator

Calculator for calculating date unit conversions.

## Table of contents

### Constructors

- [constructor](../wiki/date-unit-calculator.DateUnitCalculator#constructor)

### Properties

- [conversionTable](../wiki/date-unit-calculator.DateUnitCalculator#conversiontable)

### Methods

- [abbreviatedUnit](../wiki/date-unit-calculator.DateUnitCalculator#abbreviatedunit)
- [addUnits](../wiki/date-unit-calculator.DateUnitCalculator#addunits)
- [between](../wiki/date-unit-calculator.DateUnitCalculator#between)
- [millisecondsPerUnit](../wiki/date-unit-calculator.DateUnitCalculator#millisecondsperunit)
- [pluralUnit](../wiki/date-unit-calculator.DateUnitCalculator#pluralunit)
- [validateUnitInput](../wiki/date-unit-calculator.DateUnitCalculator#validateunitinput)
- [throwIfInvalidAdditionInput](../wiki/date-unit-calculator.DateUnitCalculator#throwifinvalidadditioninput)
- [throwIfInvalidBetweenInput](../wiki/date-unit-calculator.DateUnitCalculator#throwifinvalidbetweeninput)
- [validateDateInput](../wiki/date-unit-calculator.DateUnitCalculator#validatedateinput)
- [validateDateRange](../wiki/date-unit-calculator.DateUnitCalculator#validatedaterange)
- [validateNonNegativeUnitInput](../wiki/date-unit-calculator.DateUnitCalculator#validatenonnegativeunitinput)

## Constructors

### constructor

• **new DateUnitCalculator**()

Constructs a new DateUnitCalculator instance.

#### Defined in

[date-unit-calculator.ts:16](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L16)

## Properties

### conversionTable

• `Private` `Readonly` **conversionTable**: [`DateUnitConversionTable`](../wiki/date-unit-conversion-map.DateUnitConversionTable)

The conversion table containing the date unit converters.

#### Defined in

[date-unit-calculator.ts:11](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L11)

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

[date-unit-calculator.ts:45](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L45)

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

[date-unit-calculator.ts:57](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L57)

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

[date-unit-calculator.ts:70](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L70)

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

[date-unit-calculator.ts:25](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L25)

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

[date-unit-calculator.ts:35](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L35)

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

[date-unit-calculator.ts:95](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L95)

___

### throwIfInvalidAdditionInput

▸ `Static` `Private` **throwIfInvalidAdditionInput**(`value`, `startDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |
| `startDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:101](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L101)

___

### throwIfInvalidBetweenInput

▸ `Static` `Private` **throwIfInvalidBetweenInput**(`startDate`, `endDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `startDate` | `Date` |
| `endDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:106](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L106)

___

### validateDateInput

▸ `Static` `Private` **validateDateInput**(`date`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `date` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:88](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L88)

___

### validateDateRange

▸ `Static` `Private` **validateDateRange**(`startDate`, `endDate`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `startDate` | `Date` |
| `endDate` | `Date` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:76](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L76)

___

### validateNonNegativeUnitInput

▸ `Static` `Private` **validateNonNegativeUnitInput**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `number` |

#### Returns

`void`

#### Defined in

[date-unit-calculator.ts:82](https://github.com/mikejg101/timespan/blob/96e8f07/src/date-unit-calculator.ts#L82)
