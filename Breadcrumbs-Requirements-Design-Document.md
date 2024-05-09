## Problem Statement 
As a developer I need a breadcrumb component that allows me to create a list of links that help visualize a page's location within a site's hierarchical structure and allows navigation up to any of the ancestors.
## Design
### Default
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Breadcrumbs/List%20of%20Breadcrumbs.svg)
## Requirements
Breadcrumb is a wrapper for [MUI Breadcrumb](https://mui.com/material-ui/react-breadcrumbs/)

The following are the properties to be exposed:

type NavigationItems = {
 label: string;
 path: string;
}

* separator: string | JSX.Element;
* items: NavigationItems[]

```
<Breadcrumbs separator=">" items=[{
 label: 'Home',
 path: '/'
}, {
 label: 'Employers',
 path: '/employers'
}] />
```