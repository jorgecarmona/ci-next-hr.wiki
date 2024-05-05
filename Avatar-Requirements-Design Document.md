## Problem Statement
As a developer, the use of avatars can enhance the user experience, personalize interaction, and provide a visually appealing way of identification and feedback within the project.

## Design
### Letter Avatar
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Avatar/letter-avatar.svg)

### Image Avatar
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Avatar/avatar-father.svg)

![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Avatar/avatar-friends.svg)

![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Avatar/avatar-family.svg)


## Requirements
Avatar is a wrapper for [MUI Avatar](https://mui.com/material-ui/react-avatar/)

The following are the properties to be exposed:

* children: string
* alt: Alternative description for the avatar image.
* src: Avatar image URL.
* backgroundColor: Defines the background color of the avatar.


```
<Avatar alt="Remy Sharp" src="/static/images/avatar/1.jpg" />
```