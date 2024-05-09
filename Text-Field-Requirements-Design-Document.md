
## Problem Statement

As a developer, I need a text field component offering customizable features like size, color, placeholder text, borders, and optional icons to seamlessly integrate text input fields into various application designs.

## Design

### Default TextField

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/TextField/textfield-default.svg)

### TextField with icon

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/TextField/TextField%20with%20Icon.svg)

### Read-only TextField

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/TextField/textfield-read-only.svg)


### TextField with Errors 

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/TextField/texfield-with-error.svg)

## Requirements

Text Field is a wrapper for [MUI TextField](https://mui.com/material-ui/react-text-field/)

The following are the properties to be exposed:

* label: string;
* required: boolean;
* placeholder: string;
* icon: string;
* error: boolean;
* helperText: string;
* value: string;

```
<TextField
 label="Name"
 value="Massachusetts Paid Family & Medical Leave"
 helperText="Some help text"
/>

<TextField
 label="Email"
 value=""
 placeholder="Enter your email here"
 icon="mail"
/>

<TextField
 label="Code"
 value="PF-ML"
 readonly
/>

<TextField
 error
 label="Name"
 required
 value="Massachusetts Paid Family & Medical Leave"
 helperText="This field is required"
/>
```


```
<TextField
  size="small"
  type="TextField with icon"
  label="TextField"
  required
  fullWidth
>
  Email Text
</TextField>```

## Comments
* En el ejemplo, usas label mas children, cual se mostraria en el UI? Textfield or Email Text?
* Falta tambien el error y el texto que se muestra como ayuda o como error