## How to define hooks for Form Builder Template
Pass into the `options` property:
```php
<form-builder v-if="template" type="template" v-model="formData" :options="formBuilderOptions"></form-builder>
```
With your option hooks like this:
```javascript
data() {
    return {
        formBuilderOptions: {
            hooks: {
                'Section.beforeAdd': function(sectionInfo) {
                    // action here, you can use sectionInfo object...
                }
                ... // more hooks below...
            }
        }
    }
}
```

## Available Hooks for Form Builder Template
<table>
<tr>
<th>Hook Name</th>
<th>Passed Parameters</th>
<th>Description</th>
</tr>

<tr>
<th colspan="3">Section Hooks</th>
</tr>
<tr>
<td>Section.beforeAdd</td>
<td>object sectionInfo</td>
<td>
Before a new section will be added (when you click Add Section button). <br/>
Return false to prevent adding.
</td>
</tr>

<tr>
<td>Section.afterAdd</td>
<td>object sectionInfo</td>
<td>
After a new section has just added.
</td>
</tr>

<tr>
<td>Section.beforeRemove</td>
<td>object sectionInfo</td>
<td>
Before section will be removed (when you click Remove Section). <br/>
Return false to prevent remove.
</td>
</tr>

<tr>
<td>Section.afterRemove</td>
<td>object sectionInfo</td>
<td>
After section has just removed
</td>
</tr>

<tr>
<th colspan="3">Row Hooks</th>
</tr>
<tr>
<td>Row.beforeAdd</td>
<td>object rowInfo, object sectionInfo</td>
<td>
Before a new row will be added (when you click Add Row). <br/>
Return false to prevent adding.
</td>
</tr>

<tr>
<td>Row.afterAdd</td>
<td>object rowInfo, object sectionInfo</td>
<td>
After a new row has just added.
</td>
</tr>

<tr>
<td>Row.beforeRemove</td>
<td>object rowInfo, object sectionInfo</td>
<td>
Before row will be removed (when you click X). <br/>
Return false to prevent remove.
</td>
</tr>

<tr>
<td>Row.afterRemove</td>
<td>object rowInfo, object sectionInfo</td>
<td>
After row has just removed
</td>
</tr>

<tr>
<th colspan="3">Control Hooks</th>
</tr>
<tr>
<td>Control.beforeAdd</td>
<td>object controlInfo, object rowInfo</td>
<td>
Before a new control will be added (when you has just dropped a control into a row). <br/>
Return false to prevent adding.
</td>
</tr>

<tr>
<td>Control.afterAdd</td>
<td>object controlInfo, object rowInfo</td>
<td>
After a new control has just added.
</td>
</tr>

<tr>
<td>Control.beforeRemove</td>
<td>object controlInfo</td>
<td>
Before control will be removed (when you drag control in a row and drop it into sidebar). <br/>
Return false to prevent remove.
</td>
</tr>

<tr>
<td>Control.afterRemove</td>
<td>object controlInfo</td>
<td>
After control has just removed
</td>
</tr>

<tr>
<th colspan="3">Sidebar Hooks</th>
</tr>
<tr>
<td>Sidebar.beforeOpenConfig</td>
<td>object controlInfo</td>
<td>
Before open config sidebar (settings for control).
Return false to stop opening.
</td>
</tr>
<tr>
<td>Sidebar.afterOpenConfig</td>
<td>object controlInfo</td>
<td>
After opened config sidebar (settings for control).
</td>
</tr>
<tr>
<td>Sidebar.beforeApplyConfig</td>
<td>object controlInfo</td>
<td>
Before apply new settings for control.
Return false to apply.
</td>
</tr>
<tr>
<td>Sidebar.afterApplyConfig</td>
<td>object controlInfo</td>
<td>
After applied new settings for control.
</td>
</tr>
</table>

Your needed hook doesn't available? Contact me. If it's worth to create, I would gladly create a new specific hook for you :D