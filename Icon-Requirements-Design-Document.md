## Problem Statement
As a developer, I need the MUI icon component to be able to integrate icons into the buttons I create in my projects. It's an essential tool that helps me create attractive and functional user interfaces.

## Design
### Default
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-default.svg)

### Icon button
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-button.svg)

### Icon with badge
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-with-badge.svg)


## Requirements
Icon is a wrapper for [MUI Icon](https://mui.com/material-ui/icons/)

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