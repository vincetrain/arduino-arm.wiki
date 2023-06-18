## selectDevice()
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

### Concepts
<a href="https://www.w3docs.com/learn-javascript/async-await.html"><i>Async functions</i></a> and the <a href="https://www.w3docs.com/learn-javascript/async-await.html"><i>await</i></a> keyword is seen in this function.  
An asynchronous function is a function that returns a promise, and await is a keyword tells the program to wait until the line is complete before performing any other operations.  
We use this to ensure a promise is made that can return the device to the webapp for use.