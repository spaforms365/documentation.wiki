#$userpermissions

option 1
```javascript
var canEdit = this.$userpermissions.has(SP.PermissionKind.editListItems);

```
option 2
```javascript
var canEdit = this.$runtime.$userPermissions.has(SP.PermissionKind.editListItems);

```
