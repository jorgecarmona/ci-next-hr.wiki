## Problem Statement
As a developer, I need to create a filter component. To filter data that will be sent to.

## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137454549/8aaf4bf5-d06a-4a21-89cd-ac8721e8bf63)

## Requirements

const [selectedFilter, setSelectedFilter] = React.useState('')

* onClick: () => void;
* selectedItem: {
* items: [{icon: 'library', text: 'Accommodations', id: ''}]

const myFunction = (item) => {
  setSelectedFilter(item);
}


```
<ButtonsToolbar 
  onClick={() => myFunction('Accomodations')}
  items=[]
  selectedItem={selectedFilter}
/>
```