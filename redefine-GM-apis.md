# menu-command.js

MenuCommand provide a OOP way to use GM_MenuCommand API.

``` js
const menu = new MenuCommand();
menu.caption = 'abc';
menu.callback = () => ...;
menu.accessKey = ...;
menu.enable();
menu.disable();
```