###`getFieldValues()`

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

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-all">*</label> The value of the field

###`isFieldValid(fieldName, [skipRegisteredCheck])`

Checks whether the field is valid or not.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-boolean">Boolean</label> The field validity.

###`isFieldTouched(fieldName, [skipRegisteredCheck])`

Checks whether the field has been touched or not.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-boolean">Boolean</label> True if the field has been touched. False otherwise.

###`hasHelp(fieldName, [skipRegisteredCheck])`

Determines whether the field has contextual help attached to it or not.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-boolean">Boolean</label> True if the field has contextual help. False otherwise.

###`isFieldActive(fieldName, [skipRegisteredCheck])`

Cheks whether the field is active or not.

NOTE: A field is consider active if:

1. It got the focus.

2. No one else got the focus afterwards. 

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-boolean">Boolean</label> True if the field is active. False otherwise.

###`getFielNgModelCtrl(fieldName, [skipRegisteredCheck])`

Gets the ngModel controller of a field.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

<label class="var-type var-type-object">Object</label> The ngModel controller associated to the field.

###`forceInvalid(validationRuleCode, [skipRegisteredCheck])`

Sets a field as invalid.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>validationRuleCode</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The code of the validation rule</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-

###`forceServerFieldInvalid(fieldName, errorMessage, Index, [skipRegisteredCheck])`

Forces a field as invalid.

Opposite to the ```forceInvalid``` method, this one manages an ad-hoc error instead of a registered one.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-

###`setActiveField(fieldName, [skipRegisteredCheck])`

Marks a field as active.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-

###`releaseActiveField(fieldName, [skipRegisteredCheck])`

Releases the active state of a field.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-

###`setFieldDirtyTouched(fieldName, [skipRegisteredCheck])`

Marks a field as dirty and touched.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-

###`validateForm([skipRegisteredCheck])`

Checks the validity of the form.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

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

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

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

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>fieldName</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The name of the field</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>
</table>

_Returns_

\-

###`validationRuleCode(validationRuleCode, [skipRegisteredCheck])`

Registers a validation rule code into the form controller, so its public interface methods will be reachable from there afterwards.

_Parameters_

<table style="padding: 0; margin: 0;">
	<tr style="background-color: #eee;">
		<th>Param</th>
		<th>Type</th>
		<th>Details</th>		
	</tr>
	<tr style="background-color: #fff;">
		<td>validationRuleCode</td>
		<td><label class="var-type var-type-string">String</label></td>
		<td>The code of the validation rule</td>
	</tr>	
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

_Returns_

\-