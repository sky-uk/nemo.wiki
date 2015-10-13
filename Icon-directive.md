This directive is the responsible to to display contextual help of the input based on its properties.

```<data-nemo-icon type="{{getMessageType(field.name)}}" field-name="{{field.name}}"
                   on-hover="onIconHover(fieldName)" on-blur="onIconBlur(fieldName)"></data-nemo-icon>```

The different states the icon represents are:

* help (the input has not been touched).
* error (the field has been touched, and it's invalid).
* ok (the field has been touched, and it's valid).

## Data model

### ```name```

The semantic reference to the input.

### ```type```

The id of the type of input.