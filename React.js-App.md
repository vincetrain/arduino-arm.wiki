# App.js
```js
import './App.scss';

import NotConnected from './pages/NotConnected/NotConnected';

import { useState } from 'react';
import Connected from './pages/Connected/Connected';


export default function App() {
  const [device, changeDevice] = useState();

  return (
    <div className="App">
      <NotConnected className={device == null ? 'visible' : 'hidden'} changeDevice={changeDevice}/>
      <Connected className={device == null ? 'hidden' : 'visible'} device={device}/>
    </div>
  );
}

```

The above represents the App component, which presents two React components to the user, hidden relative to the connection status of their device. If a device is not connected, the NotConnected component will be shown, else the Connected component will be shown.  
  
**Concepts**
  
A few important React concepts are seen here: <i><a href="https://react.dev/learn/sharing-state-between-components">sharing states</a></i> and <i><a href="https://react.dev/reference/react/useState">useState</a></i>.  
Here, we use useState to maintain a constant, yet mutable variable that helps us maintain the device connection, even as the component or DOM is being reloaded.  
We then pass the state down where it is then used in our Connected component, or modified in our NotConnected component.  
  
We can also see the conditional operator in play here, which works essentially like an if statement, which returns a different value relative to whether or not the condition given is true.

# /hooks/SerialController.js

### selectDevice()
```js
export async function selectDevice() {
  let device = await navigator.serial.requestPort()
    .catch(err => { console.error(err) });
  try {
    await device.open({ baudRate: 38400 });
  } 
  catch(e) {
    console.error(e);
    return null;
  }

  write(device, 'RESET');

  return device;
}
```
This function uses the built in Chrome navigator to prompt the user to choose any available serial device, where it then tries to open up a serial port  with the baud rate 38400 for communication. If any of this is unsuccessful, the function returns null. If this is able to successfully execute, the device is sent "RESET" using my write() function, and then then returns the device chosen by the user.  
This function is then exported so that it can be used in files outside of the current one.
  
### write(device, data)
```js
export async function write(device, data) {
  const encoder = new TextEncoder();
  const writer = device.writable.getWriter();
  await writer.write(encoder.encode(data));
  writer.releaseLock();
}
```

The above function writes to the given device parameter, a given string 'data', where it is converted to a uint byte array and then written to the serial input stream of the device.

**Concepts**

<a href="https://www.w3docs.com/learn-javascript/async-await.html"><i>Async functions</i></a> and the <a href="https://www.w3docs.com/learn-javascript/async-await.html"><i>await</i></a> keyword is seen throughout the above few functions.  
An asynchronous function is a function that returns a promise, and await is a keyword tells the program to wait until the line is complete before performing any other operations.  
We use this to ensure a promise is made that can return the device to the webapp for use.


# /components/Slider/Slider.jsx
```js
import './Slider.scss'

import { useCallback } from 'react';

export default function Slider({className, changePos, posArray, idx, label, min, max}) {

  function handleChange(event) {
    let newArr = [...posArray];
    newArr[idx] = Math.min(Math.max(event.target.value, 0), 180);
    changePos(newArr);
  };

  return (
    <div className={'slider-container ' + className}>
      <label><i>{label}</i></label><span>{posArray[idx]}</span>
      
      <div className='slider'>
        <input
          type='range'
          min={min || 0}
          max={max || 180}
          value={posArray[idx]}
          onInput={handleChange}
        />
      </div>
    </div>
  )
}
```
