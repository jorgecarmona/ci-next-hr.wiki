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
* Type: |primary|, |secondary|, |outlined|, |tertiary|, |default|( Specifies the type of chip)
* onDelete: function( () => {} function callback to be called when chip is removed.)
```
<Chip
  onDelete={() => {}}
  type="primary"
>
  Chip Text
</Chip>

```

## Comments
Bueno comienzo!
Sugiero estos cambios:
* removeable: Esto deberia ser onDelete y es una funcion no un boolean porque quieres que el que lo use pueda hacer una accion una vez que se borre el chip, como recalcular algo, o cambiar el UI, etc.

`onDelete`: () => {} function callback to be called when chip is removed.

* Cambia chipType por solo type que aqui si es valido, y los types usa los nombres que se ven en los chips. pending, open, approved, etc