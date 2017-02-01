To Allow your package to update, add in these prototypes:

Extension:
```js
OSjs.Extension.YourExtensionName.onUpdate = function(event) {
 switch(event) {
  case OSjs.Extension.updater.Events.CHECK:
   var r = false;
   // Pull update and check version
   return r;
  case OSjs.Extension.updater.Events.UPDATE:
   var r = false;
   // Pull update and install
   return r;
 }
};
```

Application:
```js
OSjs.Application.YourApplicationName.onUpdate = function(event) {
 switch(event) {
  case OSjs.Extension.updater.Events.CHECK:
   var r = false;
   // Pull update and check version
   return r;
  case OSjs.Extension.updater.Events.UPDATE:
   var r = false;
   // Pull update and install
   return r;
 }
};
```