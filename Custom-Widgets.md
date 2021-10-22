# Custom AppBar Widget

```
class CustomAppBar extends StatelessWidget with PreferredSizeWidget {
  @override
  final Size preferredSize;

  CustomAppBar({Key? key})
      : preferredSize = Size.fromHeight(60.0),
        super(key: key);

  @override
  Widget build(BuildContext context) {
    return PreferredSize(
      preferredSize: Size.fromHeight(70),
      child: AppBar(
        backgroundColor: Colors.white,
        elevation: 0,
        leading: Padding(
          padding: const EdgeInsets.fromLTRB(12, 12, 0, 12),
          child: IconButton(
              onPressed: () => print('Menu Pressed'),
              icon: Icon(Icons.menu, color: myColors[PRIMARY])),
        ),
        actions: [
          Padding(
            padding: const EdgeInsets.fromLTRB(0, 12, 12, 12),
            child: IconButton(
              onPressed: () => print('Menu Pressed'),
              icon: Icon(Icons.search, color: myColors[PRIMARY]),
            ),
          ),
        ],
      ),
    );
  }
}
```

# TicketCard Widget

---------------------------- TicketCard Widget ----------------------------------
```
class TicketCard extends StatelessWidget {
  Color? backgroundColor;
  Widget? child;
  double? roundSize = 30;
  TicketCard(
      {Key? key,
      @required this.backgroundColor,
      @required this.child,
      this.roundSize})
      : super(key: key);
  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        child!,
        Positioned.fill(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Container(
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.only(
                      bottomRight: Radius.circular(160),
                      topRight: Radius.circular(160)),
                  color: (backgroundColor == null)
                      ? Colors.white
                      : backgroundColor,
                  shape: BoxShape.rectangle,
                ),
                height: roundSize,
                width: (roundSize! / 2),
              ),
            ],
          ),
        ),
        Positioned.fill(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            crossAxisAlignment: CrossAxisAlignment.end,
            children: [
              Container(
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.only(
                      topLeft: Radius.circular(160),
                      bottomLeft: Radius.circular(160)),
                  color: (backgroundColor == null)
                      ? Colors.white
                      : backgroundColor,
                  shape: BoxShape.rectangle,
                ),
                height: roundSize,
                width: (roundSize! / 2),
              ),
            ],
          ),
        ),
      ],
    );
    ;
  }
}
```