## Problem Statement
As a developer I need password component that allows me to create a password type text field where the characters are not visible.
## Desing

### Default

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Password%20TextField/password-default.svg)

### Error

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Password%20TextField/password-with-error.svg)

### Icon

![image](https://raw.githubusercontent.com/jorgecarmona/ci-next-hr/develop/ux-assets/atoms/Password%20TextField/passwowrd-with-icon.svg)

## Requeriments
Password is a wrapper for [MUI TextField Password](https://mui.com/toolpad/studio/components/text-field/#password)

The following are the properties to be exposed:

* children: string
* type="default" | "error" | "icon"
* label="Password"
* fullWidth = boolean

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