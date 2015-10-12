###`getFieldValues()`

Gets the list of values for each field of the form.

<label class="method-section">Parameters</label>

\-

<span class="method-section">Returns</span>

<label class="var-type var-type-object">Object</label> The list of values for each field of the form.

###`setFieldValue(fieldName, value, [skipRegisteredCheck])`

Sets the value of a field.

<label class="method-section">Parameters</label>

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
		<td>value</td>
		<td><label class="var-type var-type-all">*</label></td>
		<td>The value to be set</td>
	</tr>		
	<tr style="background-color: #fff;">
		<td>skipRegisteredCheck</td>
		<td><label class="var-type var-type-boolean">Boolean</label></td>
		<td>Ignore non registered field error?</td>
	</tr>	
</table>

<span class="method-section">Returns</span>

\-

###`getFieldValue(fieldName, [skipRegisteredCheck])`

Gets the value of a field.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-all">*</label> The value of the field

###`isFieldValid(fieldName, [skipRegisteredCheck])`

Checks whether the field is valid or not.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-boolean">Boolean</label> The field validity.

###`isFieldTouched(fieldName, [skipRegisteredCheck])`

Checks whether the field has been touched or not.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-boolean">Boolean</label> True if the field has been touched. False otherwise.

###`hasHelp(fieldName, [skipRegisteredCheck])`

Determines whether the field has contextual help attached to it or not.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-boolean">Boolean</label> True if the field has contextual help. False otherwise.

###`isFieldActive(fieldName, [skipRegisteredCheck])`

Cheks whether the field is active or not.

NOTE: A field is consider active if:

1. It got the focus.

2. No one else got the focus afterwards. 

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-boolean">Boolean</label> True if the field is active. False otherwise.

###`getFielNgModelCtrl(fieldName, [skipRegisteredCheck])`

Gets the ngModel controller of a field.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

<label class="var-type var-type-object">Object</label> The ngModel controller associated to the field.

###`forceInvalid(validationRuleCode, [skipRegisteredCheck])`

Sets a field as invalid.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`forceServerFieldInvalid(fieldName, errorMessage, Index, [skipRegisteredCheck])`

Forces a field as invalid.

Opposite to the ```forceInvalid``` method, this one manages an ad-hoc error instead of a registered one.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`setActiveField(fieldName, [skipRegisteredCheck])`

Marks a field as active.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`releaseActiveField(fieldName, [skipRegisteredCheck])`

Releases the active state of a field.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`setFieldDirtyTouched(fieldName, [skipRegisteredCheck])`

Marks a field as dirty and touched.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`validateForm([skipRegisteredCheck])`

Checks the validity of the form.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`validateFormAndSetDirtyTouched()`

Checks the validity of all the fields of the form, marking them as dirty and touched

<label class="method-section">Parameters</label>

\-

<span class="method-section">Returns</span>

\-

###`giveFieldFocus(fieldName, [skipRegisteredCheck])`

Sets the focus into a field.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`giveFirstFieldInvalidFocus()`

Sets the focus into the first invalid field of the form.

<label class="method-section">Parameters</label>

\-

<span class="method-section">Returns</span>

\-

###`registerField(fieldName, [skipRegisteredCheck])`

Registers a field into the form controller, so its public interface methods will be reachable from there afterwards.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-

###`validationRuleCode(validationRuleCode, [skipRegisteredCheck])`

Registers a validation rule code into the form controller, so its public interface methods will be reachable from there afterwards.

<label class="method-section">Parameters</label>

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

<span class="method-section">Returns</span>

\-