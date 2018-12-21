Elements are all object-oriented and a new instance must be created for any element class to be used.
```javascript
var button1 = new Button();
```

## Parameters
Parameters are passed into the elements in a single object.
```javascript
var button1 = new Button({
    x: 100,
    y: 150
});
```
Parameters not passed to into the element will fall back to the `config` object or a hard-coded value.

Every element inherits generic parameters from the `Element` class. Although some parameters can't be changed for certain elements most of these parameters are the same in every element and do the same thing unless otherwise stated.

Parameter | Definition
--- | ---
`x` | The `x` position of the element.
`y` | The `y` position of the element.
`w` | The width of the element.
`h` | The width of the element.
`label` | The label for the element, usually shown above or inside the element.
`action` | A function that will be called if the element is pressed.
`r` | The border radius of a rectangle if the element's shape is a rectangle, if the shape of the element is an ellipse, this parameter will be the radius of the ellipse.
`fill` | The color of the element.
`toggled` | Boolean value referring to if the element will be toggled on or off. Won't necessarily result in a visual change in most elements.
`disabled` | Boolean value that will determine if the element is disabled or not. Cannot be changed after element creation, the `disable` and `enable` methods need to be used for that.

## Methods
Every element inherits some essential methods from the `Element` class.

Method | Definition
--- | ---
`init` | Initiates the element, if any values like the `x` or `w` positions were changed the changes will be updated.
`disable` | Disables the element if previously enabled.
`enable` | Enables the element if previously disabled.

## Drawing Elements
Elements will not appear on the screen until their draw method is called. It is recommended to store elements in an array and iterate over the array to draw the elements if there are several elements to be displayed as shown below.
```javascript
var elements = [button1, button2, slider1, textbox1];
elements.forEach(function (element) {
    element.draw();
});
```