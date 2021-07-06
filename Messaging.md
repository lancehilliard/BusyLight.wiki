BusyLight's two Windows services use [AMQP messaging](https://www.cloudamqp.com/blog/what-is-amqp-and-why-is-it-used-in-rabbitmq.html) to inter-communicate. In the [Configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration) of both services, you must provide the AMQP URL of the message queue instance they will share.

You can get a free AMQP instance from [cloudamqp.com](https://cloudamqp.com):

* browse to [cloudamqp.com](https://cloudamqp.com) and create a free account
* once you're signed in, create a new message queue `Instance`
  * Any Name: call it whatever you like
  * Free Plan: BusyLight's needs are simple
  * Any Region: select whichever you like
* view the Details of the created instance
  * observe its AMQP URL
    * sample:
      * amqps://leuwnjrc:7r5MKuk2_IYsDLDQgUi8ZeVHOopflLPe<span></span>@canary.rmq.cloudamqp.com/leuwnjrc
    * this is the `MessageQueueUrl` you'll want to specify in the [Configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration) of both services

Throughout this entire repository: Please share any documentation improvement opportunities you see.