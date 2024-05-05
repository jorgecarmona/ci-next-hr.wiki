## Problem Statement
As a developer, I need a grid component that allows me to create responsive layouts with flexible sizing, alignment, and spacing options. This grid component should enable me to easily organize and arrange elements within a web page or application interface, adapting seamlessly to different screen sizes and device types.

## Design
###  Default

![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Grid/grid-default.svg)

### Auto layout

![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Grid/grid-auto-layout.svg)

### Variable width

![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Grid/grid-variable-width.svg)

## Requirements
Grid is a wrapper for [MUI Grid](https://mui.com/material-ui/react-grid2/)

The following are the properties to be exposed:

* children: string
* type = "default" | "error" | "icon"
* size = "large" | "medium" | "small"
* fullWidth = boolean
* required = boolean