* There is no layout in the resource directory. 

* Our activity class extends `ComponentActivity`.

```kotlin
class MainActivity : ComponentActivity() {
  // -- > Source code
}
```
* `setContentView` is replaced by `setContent`.
* The `setContent` returns a composable.
* To define a UI in android, we write functions in kotlin, these functions are annotated with `@composable`
* It is a common web development concept where we separate the UI into components that can be reused
* `setContent` has all the components of the composable for the current screen 