This directive is the responsible to to display contextual help of the input based on its properties.

```
<data-nemo-icon 
    data-type="{{getMessageType(field.name)}}" 
    data-field-name="{{fieldName}}"
    data-on-hover="onIconHover(fieldName)" 
    data-on-blur="onIconBlur(fieldName)">
</data-nemo-icon>
```

#### ```type``` (@)

The state to be displayed:

* ```help``` (the input has not been touched).
* ```error``` (the field has been touched, and it's invalid).
* ```valid``` (the field has been touched, and it's valid).

#### ```field-name``` (@)

The semantic reference to the input.

#### ```on-hover``` (&)

Callback function triggered when the icon is hovered.

#### ```on-blur``` (&)

Callback function triggered when the icon is blur.