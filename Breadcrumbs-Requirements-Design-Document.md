## Problem Statement 
As a developer I need a breadcrumb component that allows me to create a list of links that help visualize a page's location within a site's hierarchical structure and allows navigation up to any of the ancestors.
## Design
### Default
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Breadcrumbs/List%20of%20Breadcrumbs.svg)
## Requirements
Breadcrumb is a wrapper for [MUI Breadcrumb](https://mui.com/material-ui/react-breadcrumbs/)

The following are the properties to be exposed:

* separator: string | JSX.Element;
* ariaLabel: string;
* breadcrumbs: JSX.Element[];
* fullWidth: boolean

```
<Breadcrumbs separator={<NavigateNextIcon fontSize="small" />}, fullWidth='true' >
     {breadcrumbs}
</ Breadcrumbs>
```