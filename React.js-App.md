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
### Concepts
A few important React concepts are seen here: <i><a href="https://react.dev/learn/sharing-state-between-components">sharing states</a></i> and <i><a href="https://react.dev/reference/react/useState">useState</a></i>.  
Here, we use useState to maintain a constant, yet mutable variable that helps us maintain the device connection, even as the component or DOM is being reloaded.  
We then pass the state down where it is then used in our Connected component, or modified in our NotConnected component.  
We can also see the conditional operator in play here, which works essentially like an if statement, which returns a different value relative to whether or not the condition given is true.

