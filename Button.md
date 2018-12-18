A simple button element that executes a function when clicked. 

## Config
Below is the button's default config.
```javascript
config.button = {
    w: 75,
    h: 30,
    r: 5
};
```

## Parameters
The button element doesn't have any unique parameters or methods.

## Examples
A very basic example of a button.
```javascript
var button = new Button({
    label: "Button",
    x: 100,
    y: 100
});
```
To add some functionality, you can add an `action` function. This function will be called when the `onmouserelease` event is triggered.
```javascript
var button = new Button({
    label: "Button",
    x: 100,
    y: 100,
    action: function() {
        println("Hello world!");
    }
});
```
Since this a pretty generic element, you can also change the width and height.
```javascript
var button = new Button({
    label: "Button",
    x: 100,
    y: 100,
    w: 50,
    h: 50
});
```
> Note that the width of the button will not be `50` since the label width exceeds it. The width parameter is used as the minimum value for the width of the actual button, but the label's width is what really determines it's true width. If the label were to be shorter the buttons width won't decrease below `50`.