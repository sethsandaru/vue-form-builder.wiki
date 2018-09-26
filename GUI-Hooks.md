## How to define hooks for Form Builder GUI
Pass into the `options` property:
```php
<form-builder type="gui" v-model="formValues" :form="formConfigData" :options="formBuilderOptions"></form-builder>
```
With your option hooks like this:
```javascript
data() {
    return {
        formBuilderOptions: {
            hooks: {
                'Section.beforeRegister': function(sectionInfo) {
                    // action here, you can use sectionInfo object...
                }
                ... // more hooks below...
            }
        }
    }
}
```

## Available Hooks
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
<td>Section.beforeRegister</td>
<td>object sectionInfo</td>
<td>
Before a section will be render.<br/>
</td>
</tr>

<tr>
<td>Section.afterRegister</td>
<td>object sectionInfo</td>
<td>
After a section has just rendered.
</td>
</tr>

<tr>
<th colspan="3">Dynamic Section Hooks</th>
</tr>
<tr>
<td>DynamicSection.beforeInitClone</td>
<td>object/array cloneSectionData</td>
<td>
Before form builder cloning the section data for duplicating.<br/>
</td>
</tr>

<tr>
<td>DynamicSection.beforeAddInstance</td>
<td>object sectionInfo</td>
<td>
Before add new clone instance. <br />
Return false to stop adding process.
</td>
</tr>

<tr>
<td>DynamicSection.afterAddInstance</td>
<td>object sectionInfo</td>
<td>
After a new instance has just added.
</td>
</tr>

<tr>
<td>DynamicSection.beforeRemoveInstance</td>
<td>object sectionInfo</td>
<td>
Before remove a specific instance. <br />
Return false to stop removing process.
</td>
</tr>

<tr>
<td>DynamicSection.afterRemoveInstance</td>
<td>object sectionInfo</td>
<td>
After a specific instance has just removed. <br />
</td>
</tr>

<tr>
<th colspan="3">Control Hooks</th>
</tr>
<tr>
<td>Control.beforeRegister</td>
<td>object controlInfo</td>
<td>
Before a control will be rendered.
</td>
</tr>

<tr>
<td>Control.afterRegister</td>
<td>object controlInfo</td>
<td>
After a control has just rendered.
</td>
</tr>

<tr>
<td>Control.afterInit</td>
<td>object controlInfo, jQuery controlSelector</td>
<td>
After initiated a control.
</td>
</tr>

</table>

Your needed hook doesn't available? Contact me. If it's worth to create, I would gladly create a new specific hook for you :D