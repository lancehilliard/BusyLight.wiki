Both services require some configuration.

## BusyLight.ActivityLoggingService
Create an `App.override.config`, like so, next to `BusyLight.ActivityLoggingService`'s `App.config` file:
```
<appSettings>
  <add key="RestDatabaseApiKey" value="..."/>
  <add key="RestBaseUrl" value="..."/>
  <add key="MicrophoneActivityRecordId" value="..."/>
</appSettings>
```
* `RestDatabaseApiKey`: as shown on [the "API keys" tab of your database's settings](https://user-images.githubusercontent.com/278006/124447830-61e8df00-dd47-11eb-9a71-db6a7def218c.png)
* `RestBaseUrl`: `https://xyz.restdb.io/rest`, where xyz is the name of your [restdb.io](https://restdb.io) database
* `MicrophoneActivityRecordId`: the [restdb.io](https://restdb.io) ID of the "microphone" record in your [Activities](https://github.com/lancehilliard/BusyLight/wiki/Activities) collection
  * when you're viewing that specific [restdb.io](https://restdb.io) record in your browser, find the record ID value at the end of the URL in your address bar
  * [screenshot](https://user-images.githubusercontent.com/278006/124446876-737db700-dd46-11eb-82ff-8cdabcb82421.png)

## BusyLight.LightService
Create an `App.override.config`, like so, next to `BusyLight.LightService`'s `App.config` file:
```
<appSettings>
  <add key="RestDatabaseApiKey" value="..."/>
  <add key="RestBaseUrl" value="..."/>
  <add key="MicrophoneActivityRecordId" value="..."/>
  <add key="MicrophoneActiveColor" value="..."/>
</appSettings>
```
* `RestDatabaseApiKey`: same as `BusyLight.ActivityLoggingService`'s
* `RestBaseUrl`: same as `BusyLight.ActivityLoggingService`'s
* `MicrophoneActivityRecordId`: same as `BusyLight.ActivityLoggingService`'s
* `MicrophoneActiveColor`: preferred illumination color
  * can be hex code (e.g. `#FF0000`) or color name (e.g. `red`)


