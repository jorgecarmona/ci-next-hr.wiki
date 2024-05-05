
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

* children: string
* type: default | error | icon 
* size: large | medium | small
* label: string
* fullWidth: boolean
* required: boolean
```
    <Autocomplete
      freeSolo
      options={opciones}
      renderInput={(params) => (
        <input
          {...params}
          size="small"
          placeholder="TextField"
          required={true}
          fullWidth
        />
```