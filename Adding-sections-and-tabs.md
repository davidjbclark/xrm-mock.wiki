## Tabs
Tabs can be added after initialising the UI (calling `XrmMockGenerator.initialise`). The following method will add a tab to the form:

```typescript
const isTabVisible = true;
const tabParent = null;   // you practically never need to specify a parent
let sections = [];
let tab = XrmMockGenerator.Tab.createTab("tabLogicalName", "Tab Label", isTabVisible, "expanded", tabParent, sections);
```

## Sections
Sections are added to tabs, just like the typical CRM form structure. You should add sections during tab creation as follows:

```typescript
const isSectionVisible = true;
// 'null' indicates the section is going to be added to the tab below (section array as argument)
const sectionParent = null;
const controls = [];
sections =
   new ItemCollectionMock<Xrm.Controls.Section>(
      [
         XrmMockGenerator.Section.createSection("sectionLogicalName", "Section Label",
            isSectionVisible, sectionParent, controls);
      ]);
tab = XrmMockGenerator.Tab.createTab("tabLogicalName", "Tab Label", isTabVisible, "expanded", tabParent, sections);
```

> Author: [Yagasoft](https://github.com/yagasoft)