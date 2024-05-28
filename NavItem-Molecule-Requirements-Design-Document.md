
## Problem Statement

As a developer, I need a navigation component that offers customizable features such as icon, title and optional bottom border to seamlessly integrate buttons into various application layouts.


## Design

### Default 

![image](https://github.com/jorgecarmona/ci-next-hr/assets/137831678/67dd2b2d-3efb-45be-823a-0b520980dddc)

### Selected State

![image](https://github.com/jorgecarmona/ci-next-hr/assets/137831678/80dfae73-4eda-4f91-a3cc-a07b4d473419)


## Requirements

The following are the properties to be exposed:

* icon: string;
* buttonName: string;
* selected: boolean;
* onClick: (value: string) => void;

```
<NavItem
 icon="gear"
 title="ADMIN"
 selected
/>

<Button onClick={}>
  <Card>
    ....
  </Card>
</Button>

<Card>
  <Button 
    icon= "TrendingUp" 
    buttonName= "REPORTS"
    onClick: (value: string) => void;
  />
</Card>

<Card>
  <Button 
    icon= "Person2" 
    buttonName= "ACCOUNT"
    onClick: (value: string) => void;
  />
</Card>

<Card>
  <Button 
    icon= "Settings" 
    buttonName= "ADMIN" 
    Selected
    onClick: (value: string) => void;
  />
</Card>
```

## Comments
* What do you think about using "buttonName" instead of "title"?
* Instead of buttonName, or in addition to it, I think it would be good to receive a children which is the text itself that the button would carry, what do you think?
* You're also using the props as children, they should be inside the component <Button >
* I would also suggest including the onClick property to add functionality: `onClick?: () => void`