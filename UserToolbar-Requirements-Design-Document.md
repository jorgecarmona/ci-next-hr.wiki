# Problem Statement
Include representative icons that function as interactive buttons for navigation, display a user avatar with profile or menu options, adapt to different screen sizes, and allow customization of icons and avatar according to preferences or requirements.

## Design
![image](https://github.com/jorgecarmona/ci-next-hr/assets/137963398/7c94cddb-02e7-42e3-88f2-463237abbbd4)

## Requirements

icon: IconType

onClickCallback: (value: string) => void

children: React.ReactNode

type: 'profile'

```
<UserToolBar icon=IconType onClick={handleClick} type="profile">
  MR
<UserToolBar/>

<UserToolbar />
```

## Comments