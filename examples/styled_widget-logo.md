<img src="https://github.com/ReinBentdal/styled_widget/blob/master/example/assets/styled_widget.jpg?raw=true" />

```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/svg.dart';
import 'package:styled_widget/styled_widget.dart';
import 'package:google_fonts/google_fonts.dart';

void main() => runApp(app);

final Widget app = MaterialApp(home: Scaffold(body: Logo()));

class Logo extends StatelessWidget {
  final TextStyle _textStyle = TextStyle(
    fontWeight: FontWeight.bold,
    fontSize: 40,
    color: Colors.white,
  );

  final _widgetStyle = ({@required Widget child}) => child
      .padding(all: 15)
      .decorated(
        borderRadius: BorderRadius.circular(20),
        gradient: LinearGradient(
          begin: Alignment.topLeft,
          end: Alignment.bottomRight,
          colors: [
            Colors.pink[200],
            Colors.amber[200],
          ],
        ),
      )
      .constrained(width: 400)
      .alignment(Alignment.center);

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      mainAxisSize: MainAxisSize.min,
      children: <Widget>[
        Text('styled_widget', style: GoogleFonts.satisfy(textStyle: _textStyle)),
        SvgPicture.asset('assets/ballet.svg')
            .constrained(width: 50, height: 50)
            .padding(left: 20),
      ],
    ).parent(_widgetStyle);
  }
}

```