SPA FORM Runtime exposes helper API via Component prototype. SPA FORM Runtime automatically injects helper references, functions and observables into prototype of every instantiated component

## Helper References

* **this.$runtime** (this.$form) - reference on SPA Form runtime javascript object instance

```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```

* **this.$viewmodel** - reference on SPA Form's VIEWMODEL model object instance

## Helper Observables

* **this.$readonly** (this.$formReadOnly) - computed observable tracking boolean "readonly" state for current user
* **this.$designmode** (this.$formDesignMode) - computed observable tracking boolean "design mode" state of the form

## Helper Functions

**this.$column( internalName)** - helper function returning observable. Should be used to get observable linked to content of the SharePoint Item residing in a column with internal name "internalName"