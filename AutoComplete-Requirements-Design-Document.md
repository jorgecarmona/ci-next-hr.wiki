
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

* value: string
* id: string
* options: []
* triggerLabel: string
* label: string
* helperText: string
* required: boolean
* error: boolean

```
<Autocomplete
 value="English"
 id="my-id"
 options={[{label: 'English', value: 'english'}]}
 triggerLabel="Select"
/>
```

```
<Autocomplete
 label="Rule"
 required
 value="City of Residence"
 id="my-id"
 options={[{label: 'City of Residence', value: 'cityOfResidence'}]}
 helperText="This is a hint to help user."
/>
```

```
<Autocomplete
 error
 label="Rule"
 required
 value=""
 id="my-id"
 options={[{label: 'City of Residence', value: 'cityOfResidence'}]}
 helperText="This is required."
/>
```

## Comments
