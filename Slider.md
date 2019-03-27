A simple slider that executes a function when the thumb is dragged or when certain keys are pressed. 

## Config
Below is the slider's default config.
```javascript
config.slider = {
    w: 150,
    r: 10,
    min: 0,
    max: 100
};
```
> Note that the `r` property refers to the radius of the ellipse, and the `w` property refers to the width of the slider track.

## Parameters
The `Slider` element takes some unique parameters to set its value range and default value.

Parameter | Definition
--- | ---
`min` | The minimum number the user can set the slider's value to.
`max` | The maximum number the user can set the slider's value to.
`value` | The default value of the slider, will be constrained to the `min` and `max` values provided.
`increment` | The amount the value will increase by when using the arrow keys.
`precise` | Boolean value referring to if a decimal place is shown or not, will default to `false` unless the slider's range is less than 10.

## Interaction
Besides the obvious way to change the slider's value by dragging the thumb, the user can also use various keyboard controls to change the value while the slider is in focus.

Key |	Action
--- | ---
<kbd>←</kbd> or <kbd>-</kbd>	| Decrements the value by 1 or 0.1 based on the range of the value.
<kbd>→</kbd> or <kbd>+</kbd>	| Increments the value by 1 or 0.1 based on the range of the value.
<kbd>0</kbd> - <kbd>9</kbd>	| Sets the value to a certain percentage of the range. For example, 2 will set the value to 20% of the range.
<kbd><</kbd> or <kbd>[</kbd> | Sets the value to the minimum value
<kbd>></kbd> or <kbd>]</kbd> | Sets the value to the maximum value

## Examples
A very basic example of a slider.
```javascript
var slider = new Button({
    label: "Slider",
    x: 100,
    y: 100
});
```
The slider won't do anything since there is no `action` function being triggered. Let's add one.
```javascript
var slider = new Button({
    label: "Slider",
    x: 100,
    y: 100,
    action: function() {
        println(this.value);
    }
});
```
> Note that `this.value` isn't rounded in case precise values are needed, if you don't want unessecary decimal places you'll need to round the value manually.

Since not all values are whole numbers, the slider will display decimals if it's range is less than 10 or if the `precise` parameter is set to `true`.
```javascript
var slider = new Button({
    label: "Slider",
    x: 100,
    y: 100,
    min: 0,
    max: 5
});
```
> Note that when using the arrow keys, the value will increment or decrement by 0.1 when `precise` is set to `true`.

> Note that the value will always be set to `0` unless the `value` parameter is set.

For larger ranges, you can also increase the increment value.
```javascript
var slider = new Button({
    label: "Slider",
    x: 100,
    y: 100,
    min: -100,
    max: 100,
    increment: 10,
    precise: true
});
```
> Note that although the increment will automatically be set to 0.1 if the `precise` parameter is true, if the `increment` parameter is also provided, the `increment` value will override it. In this case, the only thing the `precise` parameter is controlling is displaying the extra decimal place.