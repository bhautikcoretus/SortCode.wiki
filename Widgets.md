# Custom AppBar Widget

`class CustomAppBar extends StatelessWidget with PreferredSizeWidget {`
  `@override`
  `final Size preferredSize;`

  `CustomAppBar({Key? key})`
      `: preferredSize = Size.fromHeight(60.0),`
        `super(key: key);`

  `@override`
  `Widget build(BuildContext context) {`
    `return PreferredSize(`
      `preferredSize: Size.fromHeight(70),`
      `child: AppBar(`
        `backgroundColor: Colors.white,`
        `elevation: 0,`
        `leading: Padding(`
          `padding: const EdgeInsets.fromLTRB(12, 12, 0, 12),`
          `child: IconButton(`
              `onPressed: () => print('Menu Pressed'),`
              `icon: Icon(Icons.menu, color: myColors[PRIMARY])),`
        `),`
        `actions: [`
          `Padding(`
            `padding: const EdgeInsets.fromLTRB(0, 12, 12, 12),`
            `child: IconButton(`
              `onPressed: () => print('Menu Pressed'),`
              `icon: Icon(Icons.search, color: myColors[PRIMARY]),`
            `),`
          `),`
        `],`
      `),`
    `);`
  `}`
`}`