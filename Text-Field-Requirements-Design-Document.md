
## Problem Statement

As a developer, I need a text field component offering customizable features like size, color, placeholder text, borders, and optional icons to seamlessly integrate text input fields into various application designs.

## Design

### Primary


## Requirements

Text Field is a wrapper for [MUI TextField](https://mui.com/material-ui/react-text-field/)

The following are the properties to be exposed:

* children: string
* type: Default TextField | TextField with icon | Read-only TextField | TextField with Errors 
* fullWidth: boolean
* label: TextField

```
<TextField
  size="small"
  type="TextField with icon"
  label="TextField"
  required={true}
  fullWidth
>
  Email Text
</TextField>```