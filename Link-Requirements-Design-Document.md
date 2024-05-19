## Problem Statement
As a developer I need a link component that allows me to create links of different styles.

## Design 
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/eeb0e771-42a2-48d5-95bb-06e3670b609e)


## Requirements
Link is a wrapper for [Mui Link](https://mui.com/material-ui/react-link/)

The following are the properties to be exposed.
* children: string;
* linkType: 'primary' | 'secondary' | 'default';
* underline: 'none' | 'hover' | 'always';

```
<Link
  linkType='primary'
  underline='hover'
>
  Link text
</Link>
```

