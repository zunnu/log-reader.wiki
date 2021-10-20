  Returns json data about available log types.

* **URL**

  /log-reader/api/v1/types.json

* **Method:**
  
  `GET`

* **Response:**
```
{
    "types": {
        "info": "Info",
        "emergency": "Emergency",
        "critical": "Critical",
        "alert": "Alert",
        "error": "Error",
        "warning": "Warning",
        "notice": "Notice",
        "debug": "Debug"
    }
}
```