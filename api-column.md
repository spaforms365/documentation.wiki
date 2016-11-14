#SharePoint ListItem column binding

option 1
```javascript
this.mytitle = ko.observable().extend({ listItem: "Title" });

```
option2
```javascript
this.mytitle2 = this.Title;

```
option3
```javascript
this.mytitle3 = this.$column("Title");

```
