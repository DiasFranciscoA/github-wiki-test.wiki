<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_isPerformanceCollectionEnabled">FirebasePerformance_isPerformanceCollectionEnabled

  Returns whether performance monitoring is enabled or disabled. This respects the Firebase Performance specific values first, and if these aren&#39;t set, uses the Firebase wide data collection switch.

<br>

**Syntax:**

```gml
FirebasePerformance_isPerformanceCollectionEnabled()
```

<br>

**Returns:**

```gml
bool
```

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled())
```
  The above code will show a code example.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebasePerformance_setPerformanceCollectionEnabled">FirebasePerformance_setPerformanceCollectionEnabled

  Enables or disables performance monitoring. This setting is persisted and applied on future invocations of your application. By default, performance monitoring is enabled.
  To disable performance monitoring before of start the app in the extension injection change ***firebase_performance_collection_enabled*** to ***false*** 

<br>

**Syntax:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(bool)
```

|Argument|Description|
|----|----|
|bool|Should performance monitoring be enabled|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebasePerformance_setPerformanceCollectionEnabled(!FirebasePerformance_isPerformanceCollectionEnabled())
```
  The above code will show a code example.


<br><br>

---