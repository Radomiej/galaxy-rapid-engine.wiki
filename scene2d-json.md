jsonScene2d is additional module, that allow create fast UI based on VisUi and scene2d system.
Rapid-Engine has JsonScene2dScreen to rapid loading and usage this features.

Basic json *.scene file example:

```javascript 
{
nodes: [
	{
		type: TABLE
		name: table
		childrens: [
			label
		]
	}
	{
		type: LABEL
		name: label
		text: Test labela
	}
]
parentTable: table
}
```

If you want add own .scene file, must create scene2d folder in asset root directory. And put them all json scenes.
Next, create own screen extends JsonScene2dScreen and override all abstract methods.

Examples scenes:
* [[ConnectToServer|scene-0]]