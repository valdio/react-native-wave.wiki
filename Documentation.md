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
This example does not run any animations since there are none applied to the HOC. It just returns the provided component as is. **The component is required.**

### Apply animations
In order to apply animations to the provided component utilize the `applyAnimation()` method. 
This method takes as parameters:
1. The property we are trying to animate. E.g. Animate.opacity, Animate.marginBottom, etc. **REQUIRED**,
2. Starting value of the animation. Default value 0.
3. Ending value of the animation. Default value 1.
4. Duration of the animation. Default animation duration 400ms.
5. Animation method. AnimationType.timing || AnimationType.decay || AnimationType.spring. Default Animated.timing.
6. Animation easing function, to convey gradual acceleration and deceleration of animataions.


