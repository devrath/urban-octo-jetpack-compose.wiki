| **`Contents`** |
| -------------- |
| [Modifiers](https://github.com/devrath/urban-octo-jetpack-compose/wiki/Properties-used-in-composables#modifiers) |


### Modifiers
* `Modifiers` are ordered collections of immutable elements used to add the `behavior`, `decorate` elements.
* Some examples of what we can do with modifiers include
  * Add background to them composable.
  * Adding padding to the composable element.
  * Adding the click listeners for composable elements thus making them intractable.
  * We can make it scrollable.
  * We can make the composable draggable.
  * Increasing the size of the composable like `fullSize`,`matchWidth`,`matchHeight`,`also the fraction of size`.
  * Modify and tweak the composable's `arrangement` and `alignment` params.
  * We can add information using modifiers like accessibility labels.
* Modifiers properties can be applied to any composable in the library, Like `text`,`column`,`row`,`images`,`etc..`

| `Modifier Parameters` | `Description` |
| --------------------- | --------------------- |
| `Modifier.background(Color.Green)` | `Setting the background of the composable` |
| `Modifier.fillMaxHeight(0.5F)` | `Setting the height of the container to 50% of its parent` |
| `Modifier.fillMaxWidth(1F)` | `Setting the width of the container to 100% of its parent` |
| `Modifier.width(300.dp)` | `Setting the width of the composable to 300dp` |
| `Modifier.width(300.dp).fillMaxWidth(1F)` | `Setting the width of the composable to 300dp and later within that 300dp fill to maz width` |
| `Modifier.width(300.dp)` | `Setting the width of the composable to 300dp` |




