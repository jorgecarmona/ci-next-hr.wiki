## Problem Statement
As a developer, I need to create a ToolbarButton navigation Component that allows me to display different buttons, each button will receive a different icon and text.
and being able to show the selected button.

## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/24d651e4-b4c6-40b1-b777-04bc362c832c)

## Requirements

ToolbarButton will be using [Mui Stack](https://mui.com/material-ui/react-stack/)

The following are the properties to be exposed:
* items: object[];
* onClick: (arg: string) => void;
* selectedItem: string

```
<ToolbarButton 
  items={buttons}
  onClick={handleClick}
  selectedItem="button-1"
/>
```

## Comments
```

```