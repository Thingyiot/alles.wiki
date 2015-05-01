
## Create a Device 

URL :
 http://localhost:9000/relational/mysql/device/create

Action:
 Post

Request:

```

{ 
    "query":"create",
	"record":{
		     "deviceUID":1234,
		     "deviceType":"String",
		     "deviceName" :"String",
		     "deviceBrand" :"String",
		     "deviceIP" :"String",
		     "deviceMAC" :"String",
		     "created" :"String"
		},
        "token":"XXXXXXXX"
}


```

Response:

```
{
  inserted: {
     record: {
        deviceUID: 1234,
        deviceType: "String",
        deviceName: "String",
        deviceBrand: "String",
        deviceIP: "String",
        deviceMAC: "String",
        created: "String",
        id: 6
    }
  }
}

```

## Find a Device 

URL :
 http://localhost:9000/relational/mysql/device/findone

Action:
 Post

Request:

```
{
    "query":"findOne",
     "params":{
        "id":1
      },
     "token":"XXXXXXXX"
}

```

Response:

```
{
result: {
       deviceUID: 12231,
       deviceType: "String",
       deviceName: "String",
       deviceBrand: "String",
       deviceIP: "String",
       deviceMAC: "String",
       created: "String",
       id: 1
  }
}
```

## Find Many devices


URL :

 http://localhost:9000/relational/mysql/device/findMany

 Action:
 Post

Request:

```
{
    "query":"findMany",
     "params":{
        "id":[1,2]
      },
     "token":"XXXXXXXX"
}

```

Response:

```
{
result: {
	responseBody: [2]
		0:  {
			deviceUID: 12231
			deviceType: "String"
			deviceName: "String"
			deviceBrand: "String"
			deviceIP: "String"
			deviceMAC: "String"
			created: "String"
			id: 1
		}
		1:  {
			deviceUID: 12232
			deviceType: "String"
			deviceName: "String"
			deviceBrand: "String"
			deviceIP: "String"
			deviceMAC: "String"
			created: "String"
			id: 2
		}
	}
}

```

## Count Devices 


URL :

 http://localhost:9000/relational/mysql/device/count

 Action:
 Post

Request:

```
{
	"query":"count",
        "token":"XXXXXXXX"
}

```

Response

```
{
result: 6
}

```

## Update Device



## Delete Device

 
## Find a Device 

URL :
 http://localhost:9000/relational/mysql/device/delete

Action:
 Post

Request:

```
{
    "query":"delete",
     "params":{
        "id":1
      },
     "token":"XXXXXXXX"
}

```

Response:

```
{
result: "Delete Successful!"
}
```