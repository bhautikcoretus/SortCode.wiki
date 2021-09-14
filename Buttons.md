# Icon Button With Custom Corner Radius ( without text )

```
InkWell(
	onTap: () => print("Inkwell button"),
	child: Container(
	  decoration: BoxDecoration(
		color: Colors.pink[100],
		borderRadius: BorderRadius.only(
			topLeft: Radius.circular(14),
			topRight: Radius.circular(14),
			bottomLeft: Radius.circular(14),
			bottomRight: Radius.circular(24)),
	  ),
	  child: Padding(
		padding: const EdgeInsets.all(4.0),
		child: Icon(
		  Icons.add,
		  color: Colors.pink[600],
		  size: 20,
		),
	  ),
	),
  )
```
# Container With Custom Corner Radius
```
Container(
  decoration: BoxDecoration(
	  color: Colors.white,
	  borderRadius: BorderRadius.only(
		  topLeft: Radius.circular(60),
		  topRight: Radius.circular(20),
		  bottomLeft: Radius.circular(20),
		  bottomRight: Radius.circular(20))),
)
````
