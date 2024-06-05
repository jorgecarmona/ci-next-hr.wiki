## Problem Statement
As a developer, I need to create a HeaderToolbar navigation Component that allows me to display different buttons, each button will receive a different icon and text.
and being able to show the selected button.

## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/24d651e4-b4c6-40b1-b777-04bc362c832c)

## Requirements

HeaderToolbar will be using [Mui Stack](https://mui.com/material-ui/react-stack/)

The following are the properties to be exposed:
* items: object[];
* onClick: (arg: string) => void;
* selectedItem: string

```
<HeaderToolbar 
  items={buttons}
  onClick={handleClick}
  selectedItem="button-1"
/>
```

## Comments

Ing no sería bueno en los iconos establecerlo con IconType? De esta forma se podría llamar los íconos disponibles.
Para el texto también se podría hacer tipo string. Lo que veo es que quieres diseñar cada botón y luego llamarlo, es correcto?

Si Ing. eso lo vamos a definir en el background o dentro del componente. el array que viene con los datos que se necesita tiene que estar definido de esa forma. ejemplo- `items = [{icon: IconType, text: string}]`

Super! Entonces estaría bien!
