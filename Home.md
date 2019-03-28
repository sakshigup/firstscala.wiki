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
{
"deviceId" : <String>,
"timestamp"​ : <String>,
"temperature"​ : <Double>
}

## Response
Email

## Notification Flow Diagram

## Error Response(to be logged)
Status 422: Returned if empty JSON is consumed.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;          Returned if  JSON format is not correct.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Returned id temperature is negative or zero.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;            Returned if format of timestamp is not correct.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;            Returned if timestamp is greater than current time.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;            Returned if device id doesn't match with the regular expression.


## Validation

| Variable       | Requirement                             |
| ------------------ |:---------------------------------------:|
|_timestamp_|Must be valid only if _timestamp_ is smaller than current time and must be in valid format.      |
|_deviceId_          | Must be valid only if matches with the regular expression. |
|_temperature_          | Invalid when _temperature_ is negative or zero . |

