# Basics
Applications are made using JSON and can be used to define both background processes and windows.

# Processes
Let's use an example process:
```javascript
const process = {
    name: "BackgroundProcess",
    onLoad: function(fs, display) {
        console.log("Background Process loaded!")
    }
}

```
 - `name` is the name of the process seen across the system.
 - `onLoad` is a function that runs when the process is started.

# Apps
Again, let's use an example: 

```javascript
const app = {
    width: 100,
    height: 100,
    title: "Example App", // Name shown in the titlebar
    children: [ // All elements are located in here
        {
            type: "button", // Type, based off of the HTML tag
            text: "Hello World", // Inner text of the element
            geometry: { // Contains positional and size data
                x: 50,
                y: 0,
                width: 100,
                height: 100,
            },
            onLoad: function() { // Run JS function when the element is added to the DOM
                console.log("Button Loaded")
            },
            onClick: function() { // Run JS function on click
                console.log("Hello world button pressed");
            },
        },
    ],
};
```
This object would go inside of a process under the key "window".

Some pointers:
 - `title` is the name seen on the window itself
 - Each element is a JSON object inside of the `children` array
 - The `type` key for each element is the HTML tag that is used
 - `geometry` contains positional & size data for the element
 - `onLoad` runs when the element is added to the window, just like a process
 - `onClick` is self explanatory

# Complete app example
```javascript
const process = {
    name: "BackgroundProcess",
    onLoad: function(fs, display) {
        console.log("Background Process loaded!")
    },
    window: {
        width: 100,
        height: 100,
        title: "Example App", // Name shown in the titlebar
        children: [ // All elements are located in here
            {
                type: "button", // Type, based off of the HTML tag
                text: "Hello World", // Inner text of the element
                geometry: { // Contains positional and size data
                    x: 50,
                    y: 0,
                    width: 100,
                    height: 100,
                },
                onLoad: function() { // Run JS function when the element is added to the DOM
                    console.log("Button Loaded")
                },
                onClick: function() { // Run JS function on click
                    console.log("Hello world button pressed");
                },
            },
        ],
    }
}
```
