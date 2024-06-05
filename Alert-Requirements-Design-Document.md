
## Problem Statement
As a developer, I need an Alert component that allows me to display alert messages clearly and effectively in my web applications. This Alert component should facilitate the integration of alerts in various situations, enhancing the user experience by providing important and timely information.


## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/124211065/047608db-1289-4a7f-91dc-5b59044a1c6a)


The following are the properties to be exposed:

* severity: string
* variant?: string 
* onClose: {() => () }
* icon: string

```
      <Alert severity="success">
        <AlertTitle>Success</AlertTitle>
      </Alert>
      <Alert severity="info">
        <AlertTitle>Info</AlertTitle>
      </Alert>
      <Alert severity="warning">
        <AlertTitle>Warning</AlertTitle>
      </Alert>
      <Alert severity="error">
        <AlertTitle>Error</AlertTitle>
      </Alert>
/>
```

## Comments
Ing. variant could be optional'
you could take care of `<AlertTitle>` base on the severity.

example...
`
<Alert variant="filled" severity="warning" onClose={handleClose} text="This is a warning Alert."/>
`