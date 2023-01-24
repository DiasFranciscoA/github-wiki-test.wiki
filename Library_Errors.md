<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Library_Errors">Library Errors

  Functions in this library may sometimes throw errors if they come across something problematic, all of which are described below:

|Error|Description|
|----|----|
|`required query params not found`|A function was trying to retrieve a query parameter (such as `"game"` or `"challenge"`) which was not found in the game's current URL|
|`param 'callback' must be of type method`|A value of the wrong type was passed into a function's `callback` argument, which only accepts methods; please look at the function's reference page for an example|
|`function is deprecated`|A function you are calling has been deprecated and you must call a newer function instead|


<br><br>

---