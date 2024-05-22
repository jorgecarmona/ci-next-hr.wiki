## Problem Statement
As a developer I need a toolbarButton component that allows me to create buttons with defferent states.

## Design

### Default
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/a819cc8d-71b6-4608-92c2-124d4c10164c)

### Selected
![Screenshot 2024-05-22 130240](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/28718e8f-124e-4452-a86a-40885fd850af)

## Requirements

The following are the properties to be exposed:

* buttonState: 'selected' | 'default';
* children: React.ReactNode;
* icon: string;

```
<ToolbarButton
  buttonState= 'default'
  icon= 'add'
>
  <Button />
</ToolbarButton>
```