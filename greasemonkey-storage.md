# greasemonkey-storage.js

GreasemonkeyStorage implements Storage interface, base on GM sync API:

* `GM_getValue`
* `GM_setValue`
* `GM_deleteValue`
* `GM_listValues`

``` js
// greasemonkeyStorage is singleton instance like sessionStorage or localStorage
greasemonkeyStorage.setItem(..., ...);
```