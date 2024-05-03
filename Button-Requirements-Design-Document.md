## Problem Statement
As a developer I need a button component that allows me to create buttons of multiple sizes, colors, background and borders with and without icons.

## Design
[See images for Button here](https://www.figma.com/file/YTduTr1XHwfkTF67avDE4h/ZEEVER?type=design&node-id=1159-3&mode=design&t=FXNxwIErNGaWS14b-0)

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