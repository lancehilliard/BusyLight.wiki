BusyLight can react to work on your mobile device. The trick is to teach the device to automatically detect your "BusyLight should illuminate" scenario and periodically publish an activity message to the shared [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging) queue.

# iOS
Have you scripted an iOS automation similar to the Android solution that's outlined below? Did you do it with an automation app that is generally available in the App Store? Let us know!

# Android
You can use [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) to automatically signal Android work to your BusyLight.

Here's an example Tasker Profile which triggers when you're on a call, with a task that will every few seconds use the [cloudamqp.com](https://github.com/lancehilliard/BusyLight/wiki/Messaging) REST API to publish an activity message to the shared message queue. Root is not required.

## Profile
Create a profiles which trigger when you like. Here's one that triggers when three States combine:
* the "Phone" app shows a persistent notification
* the home wifi is connected
* the battery level is within a set threshold

![Tasker Profile](https://user-images.githubusercontent.com/278006/124673300-3a486280-de7e-11eb-90d9-d01cd4dd6a7b.png)

## Task
This task publishes an activity message every 3 seconds until the calling profile is no longer active.

### Overview
Note the `Goto` action at the end - the task repeats all of its actions until you end your call.

![Tasker Task - Overview](https://user-images.githubusercontent.com/278006/124673429-6fed4b80-de7e-11eb-810c-4ac7907d4daa.png)

### Details: Run Shell
This action stores the number of seconds since 1/1/1970 into the `%now` variable. This is the message payload expected by [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging).

### Details: HTTP Request
This action publishes `%now` - the moment of activity.

Two details to note:

* `URL` takes the format (no line break):
  * `https://<username>:<password>@<host>/api/exchanges/<vhost>/amq.default/publish`
    * these values are provided by your AMQP provider (see [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging))
    * adapting the sample AMQP URL from [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging), our Tasker task's `URL` would look like:
      * `https://leuwnjrc:7r5MKuk2_IYsDLDQgUi8ZeVHOopflLPe@canary.rmq.cloudamqp.com/api/exchanges/leuwnjrc/amq.default/publish`
* `Body` takes the format (no line break):
  * `{"vhost":"<vhost>","name":"amq.default","properties":{"delivery_mode":2,"type":"microphone","headers":{}},"routing_key":"BusyLight","delivery_mode":"2","payload":"%now","payload_encoding":"string"}`
    * adapting the sample, our Tasker task's `Body` would look like:
      * `{"vhost":"leuwnjrc","name":"amq.default","properties":{"delivery_mode":2,"type":"microphone","headers":{}},"routing_key":"BusyLight","delivery_mode":"2","payload":"%now","payload_encoding":"string"}`

![Tasker Task - HTTP Request Details](https://user-images.githubusercontent.com/278006/124673613-ca86a780-de7e-11eb-96c8-9746d76afa0b.png)

Throughout this entire repository: Please share any documentation improvement opportunities you see.