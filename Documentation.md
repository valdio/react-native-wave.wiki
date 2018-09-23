# Documentation

### _react-native-wave documentation_

WAVE is designed to work as a higher order component (HOC) and takes a more functional approach to build animated components in React Native.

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
1. The property you are trying to animate. E.g. Animate.opacity, Animate.marginBottom, etc. **REQUIRED**,
2. Starting value of the animation, `fromValue`. **Default value 0**. 
3. Ending value of the animation, `toValue`. **Default value 1**. 
4. Duration of the animation. **Default animation duration 400ms**.
5. Animation method. AnimationType.timing || AnimationType.decay || AnimationType.spring. **Default Animated.timing**. If you are not sure what animation type to use check out the [documentation](https://facebook.github.io/react-native/docs/animated#configuring-animations) for more info.
6. Animation easing function, to convey gradual acceleration and deceleration of animations. Check the [react-native docs](https://facebook.github.io/react-native/docs/easing) for more info.

Example:
Simple fadeIn animation:

```
import {Wave, Animate} from 'react-native-wave'
import Card from './components/Card'

//usage ...
<View style={styles.container}>
  {
    Wave(Card)
      .applyAnimation(Animate.opacity)
      .animate()
  }
</View>
```
Since the corresponding default values for the start and end value of the animations are 0 and 1, this example will animate the opacity of the card from 0 to 1 for 400ms, making a simple fadeIn animation.

![Fade in animation](https://github.com/valdio/react-native-wave/blob/master/images/fade-in.gif)

**Need a more complex example?**

Lest make a more complex example. How about a bounce up animation for the card? Let's do it!

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(Animate.marginBottom, 0, 60, 500, AnimationType.timing, Easing.elastic(5)))
     .animate()
  }
</View>
```
In this example, we are animating the bottom margin of the component and applying an elastic animation for 500 ms.  During this time, the components bottom margin is animated from 0  to 60. 

![Bounce animation](https://github.com/valdio/react-native-wave/blob/master/images/bounce.gif)

**RECAP!**
In other words, the idea behind WAVE is simple. Set the **component** you want to apply animation too, specify what **style property** of this component you want animated (margin, padding, opacity, etc. **any style properties available in react-native**), set the `fromValue` & `toValue` of the animation, the **duration** of the animation, optional animation method/type and any **Easing function** that suits you. Then trigger `.animate()` to initialize the animation. 

## Combine animations

With WAVE is easy to apply multiple animations. WAVE is built on the idea of applying multiple animations to your components. This is done through `method changing`. Therefore you can apply multiple animations to the same component.  Here is a combination of both the previous examples. 

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(Animate.marginBottom, 0, 60, 500, AnimationType.timing, Easing.elastic(5)))
     .applyAnimation(Animate.opacity, 0, 1, 500, AnimationType.spring)
     .animate()
  }
</View>
```

![Combine animations](https://github.com/valdio/react-native-wave/blob/master/images/fadein-bounce.gif)

### Applying default Animation type
To apply a default animation type to all applied animations of your component you can utilize the `applyAnimationType()` method that takes as a parameter one of the three types of supported animations. Each type of animation has its own animation curve. To learn more about check the [animation types documentation](https://facebook.github.io/react-native/docs/animated#configuring-animations).
Let's see an example:

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(/*Some animation 1*/)
     .applyAnimation(/*Some animation 2*/)
     .applyAnimation(/*Some animation 3*/)
     .applyAnimationType(AnimationType.spring)
     .animate()
  }
</View>
```
This example applies a spring physics model to all the applied animations that **have not** been specified a type too. _If you want to apply a custom type to a specific animation you can apply it in the `applyAnimation()` method._ 


### Applying default Easing 

If you are looking to apply a default Easing function to all your "applied animations" to your component you can do so through the `.applyEasing()` method. This is fairly simple as follows:

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(/*Some animation 1*/)
     .applyAnimation(/*Some animation 2*/)
     .applyAnimation(/*Some animation 3*/)
     .applyEasing(Easing.bounce())
     .animate()
  }
</View>
```

In this example we are applying an `Easing.bounce()` easing curve to all your applied animations. 
**Caution!**
The `applyEasing()` is applied to all animations which **do not** have an Easing function applied in the  `applyAnimation()` method. _So if you want to set a custom easing to specific animations include your easing function in the `applyAnimation()` method._
 
### Composing Animations
In simple words composing animation is the order in which the applied animations are executed. For example, animations can be executed at the same time, **in parallel** or one after another, **sequential** order. 
**The default compositions used in this library is, parallel composition.**
Check out the [reac-naive docs](https://facebook.github.io/react-native/docs/animated#composing-animations) for more info.

To apply the composition to the animations you can do so as follows:

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(/*Some animation 1*/)
     .applyAnimation(/*Some animation 2*/)
     .applyAnimation(/*Some animation 3*/)
     .applyComposition(Composing.sequence)
     .animate()
  }
</View>
```

### In case of using a `decay` animation type. **DecayVelocity**

In case of using an `AnimationType.decaty` animation curve, you need to specify a decay velocity for your animation. The decay curve animates a value from an initial velocity to zero based on a decay velocity, **[decay docs](https://facebook.github.io/react-native/docs/animated#decay)**. **The default decay velocity is set to 0.1**. 
The following example shows how to apply a custom velocity.

```
import {Wave, Animate, Composing, AnimationType} from 'react-native-wave'

<View style={styles.container}>
  {
    Wave(Card)
     .applyAnimation(/*Some animation 1*/)
     .applyAnimation(/*Some animation 2*/)
     .applyAnimation(/*Some animation 3*/)
     .applyDecayVelocity(0.07)
     .animate()
  }
</View>
```
By using the `applyDecayVelocity()` method you can set the decay velocity of your animation to match your needs. 
**CAUTION! The decay velocity is applied to all animations with the type of `decay` animation curve. At this point, this library does not support a custom decay velocity for different decay animations.**
