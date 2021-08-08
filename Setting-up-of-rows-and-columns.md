* We organize the compostables in the form of `rows` and `columns`.
* **`Sample Structure`** 
```kotlin
setContent {
            Column(
                Modifier
                    .fillMaxWidth()
                    .background(color = Color.Cyan),
                verticalArrangement = Arrangement.SpaceEvenly,
                horizontalAlignment = Alignment.Start
            ) {
                Text("Hello")
                Text("World")
            }
        }
```
As seen above we set the `column/row` add the `composables` to it, in our case two text views. We define the properties of the column as described above 