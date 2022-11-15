<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Performance_Monitoring_Overview">Performance Monitoring Overview

  ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/overviewPerformanceMonitoring.png)
Firebase Performance Monitoring is a service that helps you to gain insight into the performance characteristics of your Apple, Android, and web apps.
  You use the Performance Monitoring SDK to collect performance data from your app, then review and analyze that data in the Firebase console. Performance Monitoring helps you to understand in real time where the performance of your app can be improved so that you can use that information to fix performance issues.

## General Functions

  These functions are provided for general interaction with the extension:

* [FirebasePerformance_isPerformanceCollectionEnabled](Functions_Performance#FirebasePerformance_isPerformanceCollectionEnabled)
* [FirebasePerformance_setPerformanceCollectionEnabled](Functions_Performance#FirebasePerformance_setPerformanceCollectionEnabled)

## HTTP Metric Functions

  Metric is used to collect data for network requests/responses. A new object must be used for every request/response.

* [FirebasePerformance_HttpMetric_Attribute_Get](Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Get)
* [FirebasePerformance_HttpMetric_Attribute_GetAll](Functions_Performance#FirebasePerformance_HttpMetric_Attribute_GetAll)
* [FirebasePerformance_HttpMetric_Attribute_Put](Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Put)
* [FirebasePerformance_HttpMetric_Attribute_Remove](Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Remove)
* [FirebasePerformance_HttpMetric_Create](Functions_Performance#FirebasePerformance_HttpMetric_Create)
* [FirebasePerformance_HttpMetric_SetHttpResponseCode](Functions_Performance#FirebasePerformance_HttpMetric_SetHttpResponseCode)
* [FirebasePerformance_HttpMetric_SetRequestPayloadSize](Functions_Performance#FirebasePerformance_HttpMetric_SetRequestPayloadSize)
* [FirebasePerformance_HttpMetric_SetResponseContentType](Functions_Performance#FirebasePerformance_HttpMetric_SetResponseContentType)
* [FirebasePerformance_HttpMetric_SetResponsePayloadSize](Functions_Performance#FirebasePerformance_HttpMetric_SetResponsePayloadSize)
* [FirebasePerformance_HttpMetric_Start](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Start(.htm)
* [FirebasePerformance_HttpMetric_Stop](Functions_Performance#FirebasePerformance_HttpMetric_Stop)

## Trace Functions

  Trace allows you to set beginning and end of a certain action in your app. This this will allow you to measure performance of tasks.

* [FirebasePerformance_Trace_Attribute_GetAll](Functions_Performance#FirebasePerformance_Trace_Attribute_GetAll)
* [FirebasePerformance_Trace_Attribute_Put](Functions_Performance#FirebasePerformance_Trace_Attribute_Put)
* [FirebasePerformance_Trace_Attribute_Remove](Functions_Performance#FirebasePerformance_Trace_Attribute_Remove)
* [FirebasePerformance_Trace_Create](Functions_Performance#FirebasePerformance_Trace_Create)
* [FirebasePerformance_Trace_Metric_GetLong](Functions_Performance#FirebasePerformance_Trace_Metric_GetLong)
* [FirebasePerformance_Trace_Metric_Increment](Functions_Performance#FirebasePerformance_Trace_Metric_Increment)
* [FirebasePerformance_Trace_Metric_Put](Functions_Performance#FirebasePerformance_Trace_Metric_Put)
* [FirebasePerformance_Trace_Start](Functions_Performance#FirebasePerformance_Trace_Start)
* [FirebasePerformance_Trace_Stop](Functions_Performance#FirebasePerformance_Trace_Stop)

  <section id="xml-attributes">
    <section id="constants"> </section>
  </section>


<br><br>

---