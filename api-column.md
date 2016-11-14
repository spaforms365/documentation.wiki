#SharePoint ListItem column binding

option 1
```javascript
var mytitle = ko.observable().extend({ listItem: "Title" });

```
option2
```javascript
var mytitle2 = this.Title;

```
option3
```javascript
var mytitle3 = this.$column("Title");

```
