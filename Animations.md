# Animations
Styled_widget has built in animations for your widget, which means you dont have to deal with `controllers` and such in most cases. Your entry point for animations with styled_widget is the `animation` method provided for all widgets.
```dart
YourWidget()
  ...
  .animation(Duration duration, Curve curve)
```
All ancestors of this method will inherit the animation. To enable the animation for a ancestor, all you have to do is enable it within it`s method, given it supports it.
```dart
YourWidget()
  .padding(
    all: onTapState ? 10 : 20,
    animate: true,
  )
  .animation(
    duration: Duration(milliseconds: 300),
    curve: Curves.easeOut,
  )
```
It is important that the `animation` method is placed **after** the widget you want to animate. If not you will get an assertion since there is no widget to inherit the animation from.

An animated widget will inherit the animation from the closest ancestor, which means you can have multiple animations for different widgets.
```dart
YourWidget()
  .padding(all: onTapState ? 10 : 20, animate: true)
  .animation(
    duration: Duration(milliseconds: 300),
    curve: Curves.easeOut,
  )
  .elevation(onTapState ? 0 : 10, animate: true)
  .animation(
    duration: Duration(milliseconds: 1000),
    curve: Curves.linear,
  )
```
The `padding` and `elevation` will have different animations.

## Limitations
At the moment there are some widget methods which dont hace the `animate` property. In most cases, for example `backgroundColor` and `boxShadow` it is simply because they do not corespond to a specific widget by it self. In this example the `backgroundColor` and `boxShadow` is both part of `DecoratedBox`. If you want to animate them you shoudl use the `decoration` method, which has the `animate` property.

This may change in the future.