![](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/wiki/kpi.png)

## Step 1: Get the list of alerts

Get the total count of open or acknoledged alerts, without actually fetching the alerts data, i.e. use `totalcount=y` and `limit=0`.

### Request

```
GET {Device Telemetry endpoint}/alerts?status=!closed&limit=0&totalcount=y
```

### Response

```
Content-Type: application/json; charset=utf-8

{
    Count: 0
    TotalCount: ...
    Items: []
    "$metadata": {
        $type: AlertsList;1
        $uri: ...
    }
}
```

## Step 1: Render the KPI in the UI

Use the TotalCount property from the response to show the KPI.