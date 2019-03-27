> Note that this element is still under development

<br>
A simple textbox element that executes a function.

## Config
Below is the textbox's default config.
```javascript
config.textbox = {
    w: 200,
    h: 30,
    r: 5,
    max: 20,
    live: true,
    obfuscation: "•",
    placeholder: "Placeholder"
};
```
Property | Definition
--- | ---
`max` | The default maximum number for characters that can be in the text field. Can be overridden by the parameter.
`live` | Default boolean value that refers to if the action will be executed when the `onkeypress` event is triggered or when the "enter" key is pressed.
`obfuscation` | The character used if the text box is obfuscated.
`placeholder` | The text to be defaulted to if no `placeholder` parameter is set.

## Parameters

Parameter | Definition
--- | ---
`max` | The maximum number of characters that can be in the text field.
`placeholder` | The text to be displayed if no text is in the text field, typically contains what would be the label for the textbox.
`live` | Boolean value that refers to if the action will be executed when the `onkeydown` event is triggered or when the "enter" key is pressed.
`text` | The default text that will already be in the text field.
`obfusticated` | Boolean value that refers to if the text will be shown as is or as another character. Typically for password textboxes.
`inline` | Boolean value that refers to if the textbox will be inline; have no borders when not focused and be more discrete. Typically used for textboxes next to the text.

## Interaction
The user can move the cursor using various keys and with the mouse.

By hovering over the textbox, the user can move the cursor simply by clicking where they wish. A faint cursor will appear in the text indicating where the cursor will be if the user clicks.

The user can also use various arrow keys to move the cursor.

Key | Action
--- | ---
<kbd>←</kbd> | Moves the cursor one to the left.
<kbd>→</kbd> | Moves the cursor one to the right.
<kbd>End</kbd> or <kbd>PgDn</kbd> | Moves the cursor to the begining of the text.
<kbd>Home</kbd> or <kbd>PgUp</kbd> | Moves the cursor to the end of the text.

## Examples
A very basic example of a textbox.
```javascript
var textbox = new Textbox({
    x: 100,
    y: 100
});
```
To add some functionality, you can add an `action` function. This function will be called when the `onkeypress` event is triggered (but can be changed).
```javascript
var textbox = new Textbox ({
    x: 100,
    y: 100,
    action: function() {
        println(this.text);
    }
});
```
### Tips and tricks
Let's say you needed to create a sign in page, you would probably not want the password to be checked constantly but rather when the user presses the "enter" key. To do this with the textbox element, we can utilize the `live` parameter.
```javascript
var textbox = new Textbox ({
    placeholder: "Password",
    x: 100,
    y: 100,
    obfusticated: true,
    live: false,
    action: function() {
        //check the password
    }
});
```