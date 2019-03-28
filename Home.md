# Notification

## Overview
This page enumerates the details to send email notification to the user.
## Sample Data

```
      { 
         "deviceId": <String>, 
         "timestamp": <String>, 
         "temperature": <Double> 
      }
```


## Response
Email

## Notification Flow Diagram

![](resources/Hd.png)

<img src="resources/Hd.png" width="350" title="hover text">

## Error Response(to be logged)
**Status 422**: Returned if empty JSON is consumed.<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Returned if  JSON format is not correct. <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Returned if temperature is negative or zero. <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Returned if format of timestamp is not correct. <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Returned if timestamp is greater than current time. <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; Returned if device id doesn't match with the regular expression.


## Validation

| Variable       | Requirement                             |
| ------------------ |:---------------------------------------:|
|_timestamp_|Must be valid only if _timestamp_ is smaller than current time and must be in valid format.      |
|_deviceId_          | Must be valid only if matches with the regular expression. |
|_temperature_          | Invalid when _temperature_ is negative or zero . |

