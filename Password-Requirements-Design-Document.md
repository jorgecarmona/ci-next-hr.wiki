## Problem Statement
As a developer I need password component that allows me to create a password type text field where the characters are not visible.
## Desing

### Primary

![image](https://github.com/jorgecarmona/ci-next-hr/assets/136516495/977d05c0-fe9b-4235-ad00-cf42bf8b08ce)


## Requeriments
Password is a wrapper for [MUI TextField Password](https://mui.com/toolpad/studio/components/text-field/#password)

The following are the properties to be exposed:

* children: string
* size="small"
* type="primary"
* label="Password"
* value={password}
* onChange={handlePassword}
* required={true}
* fullWidth

```
<TextField
  size="small"
  type="password"
  label="Password"
  value={password}
  onChange={handlePassword}
  required={true}
  fullWidth
>
  Password Text
</TextField>
```