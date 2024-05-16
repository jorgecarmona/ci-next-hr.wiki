## Problem Statement
As a developer I need a typography component that allows me to easily create text with different styles.

## Design
![Screenshot 2024-05-15 230039](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/30309743-5f2a-4587-84e0-dacb6e606d21)

![Screenshot 2024-05-15 230101](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/b146fa55-9f41-40be-ae03-4e7b6b02e6cc)


## Requirements
Typography is a wrapper for the [Mui Typography](https://mui.com/material-ui/react-typography/)

The following are the properties to be exposed

* variant?: "body1" | "h1" | "h2" | "h3" | "h4" | "h5" | "h6";
* children: string;

```
<Typography variant="h1">
  h1. Heading
</Typography>
```