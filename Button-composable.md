### `About button compose`

```kotlin
@Composable
private fun SetTheScreen() {
        val context = LocalContext.current
        Button(onClick = {
            Toast.makeText(
                context,
                context.resources.getString(R.string.str_button_clicked), 
                Toast.LENGTH_LONG
            ).show()
        }) {
            // --> This is the row scope
            Text(text = context.resources.getString(R.string.str_click_here))
        }
}
```  
* We can add anything in the row scope, Things like combination of texts etc..
  