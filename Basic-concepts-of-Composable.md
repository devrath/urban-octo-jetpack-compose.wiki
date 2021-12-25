### `Declarative paradigm shift`
* _**Imperative approach**_
  * The existing Android UI uses the imperative approach: Say there is an activity, It has getter and setter methods in it, It calls the UI which here in the case is the XML and the XML updates it.
* _**Declarative approach**_
  * Here in the jetpack compose, It uses more of what we call a declarative approach.
    * Say if you are populating the data, The data arrives from the parent which is the root of the screen -> Then to its child -> so on -> finally to the leaf node of the composable it needs to populate.
    * Similarly, Say you trigger an event at the left node of a hierarchy of a view tree, The click event is propagated up the chain to the parent and so on until it reaches the top composable. Now by reaching to the top most composable the parent can decide how the entire screen needs to be drawn or a part of the UI needs to be drawn.


### `Dynamic Content`


### `Recomposition`
