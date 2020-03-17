The `styled_widget` tree you build is closely related to the actual widget tree built behind the scenes. `styled_widget`\`s main goal is to make widget building much easier and more readable.

Lets start with an example:
#### styled_widget
```dart
Text('some text')
  .bold()
  .fontSize(24)
  .padding(all: 10)
  .backgroundColor(Colors.amber)
  .alignment(Alignment.center);
```
#### native flutter
```dart
Align(
  alignment: Alignment.center,
  child: DecoratedBox(
    decoration: BoxDecoration(
      color: Colors.amber,
    ),
    child: Padding(
      padding: EdgeInsets.all(10),
      child: Text(
        'some text', 
        style: TextStyle(
          fontSize: 24,
          fontWeight: FontWeight.bold,
        ),
      ),
    ),
  ),
);
```
`styled_widget` starts from the bottom of the widget tree and adds parents by the use of methods. There is nothing you have to do to your already defined widgets to get `styled_widget` to works. The methods will be available to any widgets by default!

It is important to note that the order you apply the style matters. For example:
```dart
YourWidget()
  .padding(all: 10)
  .backgroundColor(Colors.red);
```
and
```dart
YourWidget()
  .backgroundColor(Colors.red)
  .padding(all: 10);
```
will look very different. The first one will have the background color applied after the padding while the second example will apply the background color before the padding. This is just like when you build your widget trees in "native" flutter. 

You may also think this will work:
```dart
YourWidget()
  .backgroundColor(Colors.blue)
  .borderRadius(all: 5);
```
By working i mean you will see the border radius, but you don`t, and the reason is simple. (almost) every method applied will generate a new widget. This means under the hood this will look like:
```dart
DecoratedBox(
  decoration: BoxDecoration(
    color: Colors.blue,
  ),
  child: DecoratedBox(
    decoration: BoxDecoration(
      borderRadius: BorderRadius.circular(5),
    ),
    child: YourWidget(),
  )
);
```
The border radius is not applied to the same widget as the background color and the effect will not be visible. You therefore have to use the `decorated` method.
```dart
YourWidget()
  .decorated(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(5),
  );
```