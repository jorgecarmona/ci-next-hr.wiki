## Problem Statement
As a developer, I need to create a filter component. To filter data that will be sent to.

## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/8aaf4bf5-d06a-4a21-89cd-ac8721e8bf63)

## Requirements

* icon: string;
* onClick: () => void;
* selected: boolean;
* text: string[];


```
<ButtonsToolbar 
  icon="business"
  onClick={handleClick}
  selected
  text={['recent', 'all', 'leaves']}
/>
```