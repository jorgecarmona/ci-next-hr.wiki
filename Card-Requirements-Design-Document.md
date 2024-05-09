## Problem Statement
As a developer I need a card component that allows me to display content and actions on a single topic. The component should include several complementary utility components to handle various use cases.

Design
### default
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-1.svg)

### outlined
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-2.svg)

### dark
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-3.svg)

### light
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-4.svg)

# Requirements

Card is a wrapper for the [MUI Card](https://mui.com/material-ui/react-card/) 

The following are the properties to be exposed:
* bgColor?: string;
* borderColor: string;
* header?: React.ReactNode | string;
* content: React.ReactNode;
* footer?: React.ReactNode;


```
<Card
  bgColor= "#FCFCFD"
  borderColor= "#D4DFEF"
  header={}
  content={}
  footer={}
/>
```

## Comments
* En el header, solo vas a permitir que se envie un string como titulo? Lo cual quiere decir que los cards no soportan un header mas complejo?
* CardContent y CardFooter no veo que reciban children
* En el ejemplo del uso difiere de los properties que especificaste arriba