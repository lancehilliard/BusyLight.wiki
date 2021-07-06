Both services require some configuration. The default configuration is not usable, so:

Perform these steps in your local repository before [running the services locally](https://github.com/lancehilliard/BusyLight/wiki/Running-the-Software).

## BusyLight.ActivityPublisher
Next to `BusyLight.ActivityPublisher`'s `App.config` file, create a file named `App.override.config`, with content like the following:
```
<appSettings>
  <add key="MessageQueueUrl" value="..."/>
  <add key="PublishIntervalSeconds" value="5" />
</appSettings>
```
* `MessageQueueUrl`: the [AMPQ URL](https://github.com/lancehilliard/BusyLight/wiki/Activities) used for inter-service communication.
* `PublishIntervalSeconds`: the interval at which activity will be published
  * recommended: 5
    * setting this to roughly ((`AssumeMaxSeconds` / 2)-1) leaves room for the occasional receive failure
## BusyLight.LightSubscriber
Next to `BusyLight.LightSubscriber`'s `App.config` file, create a file named `App.override.config`, with content like the following:
```
<appSettings>
  <add key="MessageQueueUrl" value="..."/>
  <add key="ActiveColor" value="red"/>
  <add key="AssumeMaxSeconds" value="10" />
</appSettings>
```
* `MessageQueueUrl`: the [AMPQ URL](https://github.com/lancehilliard/BusyLight/wiki/Activities) used for inter-service communication.
* `ActiveColor`: the color of light to show when you're busy
  * can be hex code (e.g. `#FF0000`) or color name (e.g. `red`)
* `AssumeMaxSeconds`: the duration for which to keep the light illuminated after the most recent activity
  * recommended: 12
    * setting this to roughly (roughly (`PublishIntervalSeconds` x 2)+2) leaves room for the occasional send failure

Throughout this entire repository: Please share any documentation improvement opportunities you see.