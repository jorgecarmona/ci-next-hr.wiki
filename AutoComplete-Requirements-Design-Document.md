
## Problem Statement
As a developer, I need an AutoComplete component that enables me to create input fields with autocomplete functionality for various data sources and use cases. This AutoComplete component should allow me to easily integrate autocomplete features into my web applications, enhancing user experience and efficiency in data entry tasks.


## Design
###  Default
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Autocomplete/autocomplete%20default.svg)

### Hint text
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Autocomplete/autocomplete%20hint.svg)

### Required with errors
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Autocomplete/autocomplete%20error.svg)
 

## Requirements
AutoComplete is a wrapper for [MUI AutoComplete](https://mui.com/material-ui/react-autocomplete/)

The following are the properties to be exposed:

* id: string
* options: string
* value: value 
* label: string
* variant: standard

```
      <Autocomplete
        value={value}
        id="controllable-states-demo"
        options={options}
        sx={{ width: 300 }}
        renderInput={(params) => <TextField {...params} label="Controllable" variant: "standard" />}
      />
```

## Comments
* No veo children en la interfaz de tu componente, donde usa children?
* Las propiedades que se especifican en `properties to be exposed` no estan siendo usadas en el ejemplo. Por ejemplo: tienes options y renderInput en el ejemplo, pero arriba tienes properties como children, type, size, label, fullWidth, required que no se usan.