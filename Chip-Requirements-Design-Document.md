## Problem Statement
Create a Chip component that represents a compact element for displaying information, such as tags, categories or contacts.

## Design

### Contained 
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-pending.svg)
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-opened.svg)
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-approved.svg)

### Default
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-gray.svg)

### Outlined
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-enabled.svg)
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-disabled.svg)
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Chip/chip-rejected.svg)

## Requirements 

Chip is a Wrapper component for  [MUI Chip](https://mui.com/material-ui/react-chip/)

### Properties
* children: String (The text displayed on the chip)
* chipType: |primary|, |secondary|, |outlined|, |tertiary|, |default|( Specifies the type of chip)
* removable: Boolean( value indicating whether the chip is removable)
```
<Chip
  removable
  chipType="primary"
 
>
  Chip Text
</Chip>

```

