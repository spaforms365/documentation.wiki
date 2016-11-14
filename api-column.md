#SharePoint ListItem column binding

option 1
```javascript
var mytitle = ko.observable().extend({ listItem: "Title" });

```
option 2
```javascript
var mytitle2 = this.Title;

```
option 3
```javascript
var mytitle3 = this.$column("Title");

```
