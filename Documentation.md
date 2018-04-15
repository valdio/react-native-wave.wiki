# Documentation

### _react-native-wave documentation_

WAVE is designed to work as a higher order component (HOC) and takes a more functional approach to building animated components in React Native.

### WAVE HOC
In order to run animation with WAVE import the Wave HOC and pass a React component to it.  WAVE will wrap the component with an Animated View layer and will run animations to the component through this View.  
If the passed component contains existing props, they are passed through the animation library as if the component is used normally. 

In order to run animations call the `animate()` method.

Example:

```
import {Wave} from 'react-native-wave'
import Card from './components/Card'

//usage ...
<View style={styles.container}>
  {Wave(Card).animate()}
</View>
```
This example does not run any animations since there are none applied to the HOC. It just returns the provided component as is.

### Apply animations



