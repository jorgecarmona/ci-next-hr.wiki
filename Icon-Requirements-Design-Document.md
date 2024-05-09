## Problem Statement
As a developer, I need the MUI icon component to be able to integrate icons into the buttons I create in my projects. It's an essential tool that helps me create attractive and functional user interfaces.

## Design
### Default
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-default.svg)

### Icon button
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-button.svg)

### Icon with badge
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Icon/icon-with-badge.svg)

### Icon Briefcase
![](https://github.com/jorgecarmona/ci-next-hr/raw/icons/ux-assets/atoms/Icon/icon-briefcase.svg)

### Icon Document
![](https://github.com/jorgecarmona/ci-next-hr/raw/icons/ux-assets/atoms/Icon/icon-document.svg)

### Icon Help
![](https://github.com/jorgecarmona/ci-next-hr/raw/icons/ux-assets/atoms/Icon/icon-help.svg)

### Icon Reading
![](https://github.com/jorgecarmona/ci-next-hr/raw/icons/ux-assets/atoms/Icon/icon-reading.svg)


## Requirements
Icon is a wrapper for [MUI Icon](https://mui.com/material-ui/icons/)

The following are the properties to be exposed:
* name: string;
* hasNotifications: boolean;
* color: string;
* shape: circle | square


```
// Help icon
<Icon name="help" />

// Bell icon
<Icon name="notification" hasNotifications/>

// Delete icon
<Icon name="delete" color="#FF0000" shape={circle | square} />

<Icon name="business" color="blue" shape="circle" />

```