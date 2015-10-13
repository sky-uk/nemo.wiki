This directive is the responsible to to display an input based on the given type.

```<data-nemo-input data-model="..."></data-nemo-input>```

#### ```model``` (=)

##### ```name```

The semantic reference to the input.

##### ```type```

The id of the [type of input](https://github.com/sky-uk/nowtv-web-nemo/wiki/Input-types).

##### ```properties```

###### ```validation```

The array of validation rules for the input.

**type**

The id of the [type of validation rule](https://github.com/sky-uk/nowtv-web-nemo/wiki/Validation-rules).

**rules**

The array of validation rule instances for the validation rule type.

_id_

The identifier of the validation rule instance.

_value_

The value of the input that will set the validation rule instance as valid.

_message_

The text that will be displayed by the [validation messages directive](https://github.com/sky-uk/nowtv-web-nemo/wiki/Validation-messages-directive) when the validation rule instance is set as invalid.
