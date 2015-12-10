###`getFieldsValues()`

Gets the list of values for each field of the form.

_Parameters_

\-

_Returns_

`Object` The list of values for each field of the form.

###`setFieldValue(fieldName, value, [skipRegisteredCheck])`

Sets the value of a field.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `value` | `*` | The value to be set |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`getFieldValue(fieldName, [skipRegisteredCheck])`

Gets the value of a field.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`*` The value of the field

###`isFieldValid(fieldName, [skipRegisteredCheck])`

Checks whether the field is valid or not.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`Boolean` The field validity.

###`isFieldTouched(fieldName, [skipRegisteredCheck])`

Checks whether the field has been touched or not.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`Boolean` True if the field has been touched. False otherwise.

###`hasHelp(fieldName, [skipRegisteredCheck])`

Determines whether the field has contextual help attached to it or not.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`Boolean` True if the field has contextual help. False otherwise.

###`isFieldActive(fieldName, [skipRegisteredCheck])`

Cheks whether the field is active or not.

NOTE: A field is consider active if:

1. It got the focus.
2. No one else got the focus afterwards. 

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`Boolean` True if the field is active. False otherwise.

###`getFielNgModelCtrl(fieldName, [skipRegisteredCheck])`

Gets the ngModel controller of a field.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

`Object` The ngModel controller associated to the field.

###`forceInvalid(validationRuleCode, [skipRegisteredCheck])`

Sets a field as invalid.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `validationRuleCode` | `String` | The code of the validation rule |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`forceServerFieldInvalid(fieldName, errorMessage, Index, [skipRegisteredCheck])`

Forces a field as invalid.

Opposite to the ```forceInvalid``` method, this one manages an ad-hoc error instead of a registered one.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`setActiveField(fieldName, [skipRegisteredCheck])`

Marks a field as active.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`releaseActiveField(fieldName, [skipRegisteredCheck])`

Releases the active state of a field.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |
_Returns_

\-

###`setFieldDirtyTouched(fieldName, [skipRegisteredCheck])`

Marks a field as dirty and touched.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`validateForm([skipRegisteredCheck])`

Checks the validity of the form.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`validateFormAndSetDirtyTouched()`

Checks the validity of all the fields of the form, marking them as dirty and touched

_Parameters_

\-

_Returns_

\-

###`giveFieldFocus(fieldName, [skipRegisteredCheck])`

Sets the focus into a field.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`giveFirstFieldInvalidFocus()`

Sets the focus into the first invalid field of the form.

_Parameters_

\-

_Returns_

\-

###`registerField(fieldName, [skipRegisteredCheck])`

Registers a field into the form controller, so its public interface methods will be reachable from there afterwards.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `fieldName` | `String` | The name of the field |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-

###`validationRuleCode(validationRuleCode, [skipRegisteredCheck])`

Registers a validation rule code into the form controller, so its public interface methods will be reachable from there afterwards.

_Parameters_

| Param | Type | Details |
|---|---|---|
| `validationRuleCode` | `String` | The code of the validation rule |
| `skipRegisteredCheck` | `Boolean` | Ignore non registered field error? |

_Returns_

\-