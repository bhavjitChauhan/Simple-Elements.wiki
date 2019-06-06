# Element Base Class

Every element is built with the `Element` class. The `Element` class essentially does all the heavy lifting (event handling, default parameter values) making it relatively easy to create a custom element type using the library.

- [Parameters](#parameters)
  - [Subordinate system](#subordinate-system)
  - [Passing in parameters](#passing-in-parameters)
  - [Default parameters](#default-parameters)
- [Methods](#methods)

## Parameters
Since every element type inherits the `Element` class's properties and methods, they are present in every element unless altered when creating a custom element type. These are the base element parameters:

| Parameter | Type | Description |
|--|--| -- |
| label | string | Short name that describes the element's purpose.|
| shape | function | Shape of element body.
| x | number | x-coordinate of element.
| y | number | y-coordinate of element.
| x2 | number | x-coordinate at center of element.
| x3 | number | x-coordinate at end of element.
| y2 | number | y-coordinate at the center of element.
| y3 | number | y-coordinate at end of element.
| w | number | Width of element body.
| h | number | Height of element body.
| colors | object | Contains colours for element body.
| callback | function | Function to execute on mouse release.

### Subordinate system
The `x2`, `x3`, `y2` and `y3` parameters may seem ambiguous at first but can be convenient in some use cases. This diagram adequately covers their purpose:

![Diagram of the coordinate system](https://i.imgur.com/UajgG4D.png)

The "subordinates" can be used in place of the width and height parameters if two pairs of the x and y-axis are passed in.

For example, an element with the `x2` value 100, and the `x3` value 200 will have a calculated width of 200  since `(x3 - x2) * 2 = 200`.
> Note that the `x`, `y`, `w` and `h` parameters will always overwrite the subordinate values.

### Passing in parameters
Every element accepts an `options` object that holds the parameters. The parameters can be in any order the user wishes. For example:
```js
let b = new PushButton({
    shape: ellipse,
    x2: 150,
    y3: 200,
    w: 40
});
```


### Default parameters
Most parameters have default values stored in the element's `default` object if present or the [global `DEFAULTS` object](https://github.com/bhavjitChauhan/Simple-Elements/wiki/Defaults-Object).

## Methods
Elements also inherit the following methods from the `Element` class:

| Method | Definition |
|--|--|
| draw | Displays element on canvas. |
| mouseOver | Returns if mouse is over element. |
| onfocus | Callback for `onfocus` event. |
| onblur | Callback for `onblur` event. |
| onmouseover | Callback for `onmouseover` event. |
| onmouseout | Callback for `onmouseout` event. |
| onmousepress | Callback for `onmousepress` event. |
| onmousedrag | Callback for `onmousedrag` event. |
| onmouserelease | Callback for `onmouserelease` event. |
| onkeypress | Callback for `onkeypress` event. |
| onkeyrelease | Callback for `onkeyrelease` event. |
