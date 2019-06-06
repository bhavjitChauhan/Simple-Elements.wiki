### Defaults object
Most parameters have default values stored in the element's `default` object if present or global `DEFAULTS` object.

Some values in the `DEFAULTS` object cannot be customized when creating new elements types or elements.


<table>
<tr>
<th>Property</th>
<th>Definition</th>
</tr>
<tr>
<td>strokeWeight</td>
<td>Stroke weight of element body.</td>
</tr>
<tr>
<td>roundedCorners</td>
<td>Radius value of rectangles.</td>
</tr>
<tr>
<td>shapes</td>
<td>Shapes supported by library.</td>
</tr>
<tr>
<td>shape</td>
<td>Default shape for element types.</td>
</tr>
<tr>
<td>minPadding</td>
<td>Spacing between element border and content.</td>
</tr>
<tr>
<td>colors</td>
<td>
<p>Functions that return colours based off primary color, except primary colour itself.</p>
<table>
<tr>
<td>primary</td>
<td>Default main colour of elements.</td>
</tr>
<tr>
<td>text</td>
<td>Default colour for text based on element background.</td>
</tr>
<tr>
<td>onfocus</td>
<td>Default colour based on primary colour when <code>onfocus</code> event is triggered.</td>
</tr>
<tr>
<td>onmouseover</td>
<td>Default colour based on primary colour when <code>onmouseover</code> event is triggered.</td>
</tr><tr>
<td>onmousepress</td>
<td>Default colour based on primary colour when <code>onmousepress</code> event is triggered.</td>
</tr>
</table>
</tr>
<tr>
<td>font</td>
<td>Font for elements.</td>
</tr>
<tr>
<td>animationStep</td>
<td>Amount to increase transition by per frame for animations.</td>
</tr>
<tr>
<td>animations</td>
<td>
<p>Animations to be displayed when particular events are triggered.</p>
<table>
<tr>
<td>onfocus</td>
<td>Animation to display when <code>onfocus</code> event is triggered.</td>
</tr>
<tr>
<td>onblur</td>
<td>Animation to display when <code>onblur</code> event is triggered.</td>
</tr>
<tr>
<td>onmouseover</td>
<td>Animation to display when <code>onmouseover</code> event is triggered.</td>
</tr>
<tr>
<td>onmouseout</td>
<td>Animation to display when <code>onmouseout</code> event is triggered.</td>
</tr>
<tr>
<td>onmousepress</td>
<td>Animation to display when <code>onmousepress</code> event is triggered.</td>
</tr>
<tr>
<td>onmouserelease</td>
<td>Animation to display when <code>onmouserelease</code> event is triggered.</td>
</tr>
</table>
</td>
</tr>
<tr>
<td>flags</td>
<td>
<p>Options related to accessiblity and/or efficiency.</p>
<table>
<tr>
<td>ANIMATIONS</td>
<td>Wether animation should be displayed.</td>
</tr>
<tr>
<td>CURSOR_CHANGE</td>
<td>Wether cursor should be changed.</td>
</tr>
</table>
</td>
</tr>
</table>