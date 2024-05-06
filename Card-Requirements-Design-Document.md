## Problem statement
As a developer I need a card component that allows me to display content and actions on a single topic. The component should include several complementary utility components to handle various use cases.

Design
### primary
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-1.svg)

### secondary
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-2.svg)

### tertiary
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-3.svg)

### default
![](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Card/card-4.svg)

# Requirements

card is a wrapper for the MUI Card 

The following are the properties to be exposed:

* children: React.ReactNode

```
<Card>
  {children}
<Card/>
```