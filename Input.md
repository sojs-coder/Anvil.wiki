# Input Class

Anvil.js uses it's own proprietary input monitoring system for ease of use and customization. `Input Monitors` are created and monitor all input from the user... including mouse clicks.

To create a monitor, create a new instance of the input class and pass the key code of the key you want to monitor.

```js
const keyUp = new Input(“ArrowUp”,fireRate)
```


`fireRate` is the number of milliseconds in between each event “fire”.

To handle the event, attach an “on” function to your monitor.


```js
keyUp.on = (event)=>{
   console.log(“Key press”);
}
```

Finally, activate the monitor.

```js
keyUp.activate()
```


You can also deactivate it using `monitor.deactivate()`
