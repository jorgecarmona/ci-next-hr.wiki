
## Problem Statement

As a developer, I need a text field component offering customizable features like size, color, placeholder text, borders, and optional icons to seamlessly integrate text input fields into various application designs.

## Design

### Primary


## Requirements

Button is a wrapper for [MUI Button](https://mui.com/material-ui/react-button/)

The following are the properties to be exposed:

* children: string
* type: primary | secondary | outlined | tertiary | default (no border, no background)
* fullWidth: boolean
* disabled: boolean


```
<Button
  fullWidth
  disabled
  type="primary"
  icon="add"
>
  Button Text
</Button>
```