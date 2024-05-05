## Problem Statement
As a developer I need a button component that allows me to create buttons of multiple sizes, colors, background and borders with and without icons.

## Design
### Primary
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-with-icon.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-primary-with-icon.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-fullwidth.svg)

### Secondary
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-secondary.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-secondary-with-icon.svg)

### Outlined
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-outlined.svg)

### Tertiary
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-tertiary.svg)

### Default
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/button-default.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Button/default-selected-button.svg)

## Requirements
Button is a wrapper for [MUI Button](https://mui.com/material-ui/react-button/)

The following are the properties to be exposed:

* children: string
* buttonType: primary | secondary | outlined | tertiary | default (no border, no background)
* fullWidth: boolean
* disabled: boolean
* icono: string;


```
<Button
  fullWidth
  disabled
  buttonType="primary"
  icon="add"
>
  Button Text
</Button>
```