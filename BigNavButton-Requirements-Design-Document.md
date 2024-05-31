## Problem Statement
As a developer I need a BigNavButton component that allows me to create buttons with different functions.

## Design

### Default
![image](https://github.com/jorgecarmona/ci-next-hr/assets/136516495/76a1ae53-b3e9-4e63-bf0c-850a298e8d03)

## Requirements

The following are the properties to be exposed:

* bgColor?: string;
* color?: string;
* icon: iconType;
* onClick: (value: string) => void;
* subtitle?: string;
* title?: string;

```
<BigNavButton
  bgColor = 'lightBlue'
  color = 'blue'
  name = [icon]
  onClick = {handleClick}
  subtitle = 'New Request'
  title = 'Submit'


/>

```