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

The above represents the ```App``` component, which presents two React components to the user, hidden relative to the connection status of their device. If a device is not connected, the ```NotConnected```component will be shown, else the ```Connected``` component will be shown.  
  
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
This function uses the built in Chrome navigator to prompt the user to choose any available serial device, where it then tries to open up a serial port  with the baud rate 38400 for communication. If any of this is unsuccessful, the function returns null. If this is able to successfully execute, the device is sent "RESET" using my ```write()``` function, and then then returns the device chosen by the user.  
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

The above function writes to the given device parameter, a given string ```data```, where it is converted to a uint byte array and then written to the serial input stream of the device.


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
This component is a custom ReactJS component which returns a slider that can be used to change the position of a servo motor.  
  
This component takes the properties:
<ul>
  <li>```className```, to assign a class name to the component,</li>
  <li>```changePos```, a function used to change the position of the motor,</li>
  <li>```posArray```, an array containing the current positions of all motors,</li>
  <li>```idx```, an integer representing the index (or current motor) that is selected,</li>
  <li>```label```, a string representing the label for the slider,</li>
  <li>```min```, an integer representing the minimum value of the slider,</li>
  <li>and ```max```, an integer representing the maximum value of the slider.</li>
</ul>
  
All of these properties are used to return a new ```div``` object that includes a ```input range``` slider, with the label and current value of the range input denoted.  
Everytime the slider is dragged, the ```handleChange()``` function is called and updates the ```posArray``` using the ```changePos``` function passed in.

### handleChange(event)
```js
function handleChange(event) {
  let newArr = [...posArray];
  newArr[idx] = Math.min(Math.max(event.target.value, min), max);
  changePos(newArr);
};
```
Whenever this function is called, the ```posArray``` is duplicated and changed to fit the new value given by the slider. This new value is parsed through the ```Math.min``` and ```Math.max``` functions which ensures that the value stays within the range of ```min``` and ```max```.
After this, the changePos function is called which writes ```newArr``` as the new ```posArray```. 

# pages/Connected/Connected.jsx
```js
import './Connected.scss';

import { useState, useEffect } from 'react';

import { write } from '../../hooks/SerialController';

import Slider from '../../components/Slider/Slider';

export default function Connected({device, className}) {

  const [posArray, changePos] = useState([90,120,180,0,0,170]);

  useEffect(() => {
    if (device == null) {
      return;
    }
    const timeout = setTimeout(() => {
      write(device, 'WRITE'+posArray.toString());
    }, 600);
    return () => {
      clearTimeout(timeout);
    };
  }, [posArray]);

  function handleReset() {
    console.log("Resetting..");
    changePos([90,120,180,0,0,170])
  }

  return (
    <div className={'connected-container ' + className}>
      <div className='controls pane'>
          <h2>Controls</h2>
          <Slider changePos={changePos} posArray={posArray} label={"Waist"} idx={0}/>
          <Slider changePos={changePos} posArray={posArray} label={"Shoulder"} idx={1}/>
          <Slider changePos={changePos} posArray={posArray} label={"Elbow"} idx={2}/>
          <Slider changePos={changePos} posArray={posArray} label={"Wrist Roll"} idx={3}/>
          <Slider changePos={changePos} posArray={posArray} label={"Wrist Pitch"} idx={4}/>
          <Slider changePos={changePos} posArray={posArray} label={"Claw"} min={90} max={180} idx={5}/>
          <p className='reset' onClick={handleReset}>RESET</p>
      </div>
    </div>
  );
}
```

