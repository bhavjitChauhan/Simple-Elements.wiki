A simple button element with a symbol that executes a function when clicked. Similar to the button element, but more discrete and simplistic.

## Config
Below is the button's default config.
```javascript
config.button = {
    r: 15
};
```
> Note that since the symbol button is a circle, the `r` property represents the radius of the button.

## Parameters
The symbol button element has some parameters that are new or do something different than their primary use.

Parameter | Definition
--- | ---
`symbol` | The symbol that will be displayed in the button, utilizes the `symbols` object. Can also be a string although it's recommended that only abbreviations be used. Will default to `?` if not set.
`label` | The text that will be shown as a tooltip when the mouse is over the button.

## Examples
A very basic example of a symbol button.
```javascript
var button = new SymbolButton({
    symbol: symbols.info,
    label: "Button",
    x: 100,
    y: 100
});
```
To add some functionality, you can add an `action` function. This function will be called when the `onmouserelease` event is triggered.
```javascript
var button = new SymbolButton({
    symbol: symbols.info,
    label: "Button",
    x: 100,
    y: 100,
    action: function() {
        println("Hello world!");
    }
});
```