## Tips & Tricks
Some tips or tricks might help you develop smoothly or easily for some cases :D 

## Toaster
I use noty toaster and add it globally in `window`, feel free to use it if you want.

Here is a special library for noty which I re-structure for ease of use. Access via:
```javascript
// window
window.SethPhatToaster.method()

// or
SethPhatToaster.method()

// demo
SethPhatToaster.success("Hello World");
```

Available methods:
<table>
<tr>
<th>Method</th>
<th>Parameters</th>
<th>Description</th>
</tr>

<tr>
<td>SethPhatToaster.success</td>
<td>
string message <br />
function afterClose <br />
object customOptions
</td>
<td>Show success message toaster</td>
</tr>

<tr>
<td>SethPhatToaster.error</td>
<td>
string message <br />
function afterClose <br />
object customOptions
</td>
<td>Show error message toaster</td>
</tr>

<tr>
<td>SethPhatToaster.warning</td>
<td>
string message <br />
function afterClose <br />
object customOptions
</td>
<td>Show warning message toaster</td>
</tr>

<tr>
<td>SethPhatToaster.info</td>
<td>
string message <br />
function afterClose <br />
object customOptions
</td>
<td>Show info message toaster</td>
</tr>
</table>
