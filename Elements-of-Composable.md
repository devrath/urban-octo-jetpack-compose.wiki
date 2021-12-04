| `Contents` |
| ---------- |
| [`Surface Composable`](https://github.com/devrath/urban-octo-jetpack-compose/wiki/Elements-of-Composable#surface-composable) |
| [`Wrapping the content of composable`]() |
| [`Aligning the Composables`]() |
| [`Row, Column, Box composables`]() |
| [`Layouts with rows and columns`]() |
| [`Extract composables for reuse`]() |
| [`Arragments for rows and columns`]() |
| [`Combine and nest rows and columns`]() |


### `Surface Composable`
```kotlin
Surface(modifier = Modifier
                   .fillMaxSize()
                   .background(color = Color.Gray)
) {
  // ----> Code for all the view
}
```
* Adding a surface to a composable is very useful, This helps in determining the size of the current screen so we can add other composables.
* It is one of the simple composable that the jetpack composable provides.
* So the surface we can consider as a root view of the screen.

