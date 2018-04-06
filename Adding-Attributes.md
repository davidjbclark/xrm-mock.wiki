### Starting with 3.0.0 

There are two methodologies for defining how to add attributes to the Xrm context.  The bare basic (where only the name is required):

```javascript
const stringAttribute = XrmMockGenerator.Attribute.createString("firstname", "Joe");
const boolAttribute   = XrmMockGenerator.Attribute.createBool("havingFun", true);
const dateAttribute   = XrmMockGenerator.Attribute.createDate("birthdate", new Date(1980, 12, 25));
const numberAttribute = XrmMockGenerator.Attribute.createNumber("units", 2);
const lookupAttribute = XrmMockGenerator.Attribute.createLookup("primarycustomerid", {
  entityType: "contact",
  id: "{00000000-0000-0000-0000-000000000001}",
  name: "Joe Bloggs",
});
const optionSetAttribute = XrmMockGenerator.Attribute.createOptionSet("countries", 0, [
    { text: "Austria", value: 0 },
    { text: "France", value: 1 },
    { text: "Spain", value: 2 },
]);
```

and the component methodology, which optionally includes the control components as well:
```javascript
// This example creates an attribute with the given properties, as well as two controls for it
const stringAttribute = XrmMockGenerator.Attribute.createString({
  format: "email",           // Applies to all attributes, but potential values are attribute specific
  isDirty: true,             // Applies to all standard attributes
  maxLength: 50,             // This is specific for String Only
  name: "emailaddress1",     // Applies to all attributes
  requiredLevel: "required", // Applies to all standard attributes
  submitMode: "always",      // Applies to all standard attributes
  value: "test@test.com",    // Applies to all standard attributes, but type is attribute specific
},
// This can be a single instance of control components, or an array of control components as it is here
[{
  disabled: true,
  label: "Email",
  name: "emailaddress1",
  visible: false,
}, {
  label: "Notification Email",
  name: "header_emailaddress1",
}]);
```

If values need to be set that are not the default, use the component methodology, only populating the attributes that are needed.

### 2.4.5 and Prior:
Create a <b>string</b> attribute and add it to global.Xrm

```javascript
var stringAttribute = XrmMockGenerator.Attribute.createString("firstname", "Joe");
```    
#### Boolean Attribute
```javascript
var boolAttribute = XrmMockGenerator.Attribute.createBool("new_havingFun", true);
```
#### Date Attribute
```javascript
var dateAttribute = XrmMockGenerator.Attribute.createDate("birthdate", new Date(1980, 12, 25));
```
#### DateTime Attribute
```javascript
var dateTimeAttribute = XrmMockGenerator.Attribute.createDateTime("birthdate", new Date(1980, 12, 25));
```
#### Number Attribute
```javascript
var numberAttribute = XrmMockGenerator.Attribute.createNumber("units", 2, 0, 10, 0);
```

#### OptionSet Attribute
```javascript
var optionSetAttribute = XrmMockGenerator.Attribute.createOptionSet("countries", [
    { "Austria" : 0 },
    { "France", : 1 },
    { "Spain", 2 }
]);
```

#### Lookup Attribute
```javascript
var lookupAttribute = XrmMockGenerator.Attribute.createLookup("primarycustomerid", {
  id: "{00000000-0000-0000-0000-000000000000}",
  entityType: "contact",
  name: "Joe Bloggs"
});
```