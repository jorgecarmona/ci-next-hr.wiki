## Problem Statement
As a developer, the use of avatars can enhance the user experience, personalize interaction, and provide a visually appealing way of identification and feedback within the project.

## Design
### Letter Avatar
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/atoms/Avatar/letter-avatar.svg)

### Image Avatar
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/pages/landing-page/friends.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/pages/login/family.svg)
![](https://github.com/jorgecarmona/ci-next-hr/raw/develop/ux-assets/pages/login/father.svg)


## Requirements
Avatar is a wrapper for [MUI Avatar](https://mui.com/material-ui/react-avatar/)

The following are the properties to be exposed:

* children: React.ReactNode;
* alt: string;
* src: string;
* type: profile | undefined
* with: number;
* height: number;


```
<Avatar type="profile">MR</Avatar>
<Avatar alt="Remy Sharp" src="/static/images/avatar/1.jpg" width="100" height="100" />
```