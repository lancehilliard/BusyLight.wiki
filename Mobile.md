BusyLight can react to work on your mobile device. The trick is to automatically detect your "BusyLight should illuminate" scenario and periodically publish an activity message to the shared [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging) queue, which will cause BusyLight to illuminate your BlinkStick.

# iOS
Have you authored an iOS automation similar to the Android solution that's outlined below? Did you do it with an automation app that is generally available in the App Store? Let us know!

# Android
You can use [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) to automatically signal Android work to your BusyLight.

Here's an example Tasker Profile which triggers when you're on a call, with a task that will every few seconds use the [cloudamqp.com](https://github.com/lancehilliard/BusyLight/wiki/Messaging) REST API to publish an activity message to the shared message queue. Root is not required.

## Profile
Create a Profile which triggers when you like. Here's one that triggers when three States combine:
* you're in a phone call (the "Phone" app is showing a _persistent_ notification)
* you're at home (your home wifi is connected)
* the battery level is within a set threshold (perhaps you will omit this State from your Profile)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Tasker Profile - Overview](https://user-images.githubusercontent.com/278006/124713356-0d1fa280-dec6-11eb-8b13-d5e6ca9bb42e.png)

## Task
This task publishes an activity message every few seconds until the calling profile is no longer active.

### Overview
Note the `Goto` action at the end - the task repeats all of its actions until you end your call.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Tasker Task - Overview](https://user-images.githubusercontent.com/278006/124713162-cf227e80-dec5-11eb-8d0d-5f0082a9b971.png)

### Details: HTTP Request

* `URL` takes the format (no line break):
  * `https://<username>:<password>@<host>/api/exchanges/<vhost>/amq.default/publish`
    * these values are provided by your AMQP provider (see [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging))
    * adapting the sample AMQP URL from [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging), our Tasker task's `URL` would look like:
      * `https://leuwnjrc:7r5MKuk2_IYsDLDQgUi8ZeVHOopflLPe@canary.rmq.cloudamqp.com/api/exchanges/leuwnjrc/amq.default/publish`
* `Body` takes the format (no line break):
  * `{"vhost":"<vhost>","name":"amq.default","properties":{"delivery_mode":2,"type":"microphone","headers":{}},"routing_key":"BusyLight","delivery_mode":"2","payload":"","payload_encoding":"string"}`
    * adapting the sample, our Tasker task's `Body` would look like:
      * `{"vhost":"leuwnjrc","name":"amq.default","properties":{"delivery_mode":2,"type":"microphone","headers":{}},"routing_key":"BusyLight","delivery_mode":"2","payload":"","payload_encoding":"string"}`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Tasker Task - HTTP Request Details](https://user-images.githubusercontent.com/278006/124713281-f7aa7880-dec5-11eb-8110-2eb428f4a8bc.png)