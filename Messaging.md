BusyLight uses [AMQP messaging](https://www.cloudamqp.com/blog/what-is-amqp-and-why-is-it-used-in-rabbitmq.html) to inter-communicate between devices. You must [configure your AMQP URL](https://github.com/lancehilliard/BusyLight/wiki/Configuration) before running the software.

You can get a free AMQP instance and AMQP URL from [cloudamqp.com](https://cloudamqp.com):

* browse to [cloudamqp.com](https://cloudamqp.com) and create a free account
* once you're signed in, create a new message queue `Instance`
  * Any Name: call it whatever you like
  * Free Plan: BusyLight's needs are simple
  * Any Region: select whichever you like
* view the Details of the created instance
  * observe its AMQP URL
    * here's what it will look like (sample):
      * amqps://leuwnjrc:7r5MKuk2_IYsDLDQgUi8ZeVHOopflLPe<span></span>@canary.rmq.cloudamqp.com/leuwnjrc
    * this AMQP URL is the `BusyLight.MessageQueueUrl` you'll want to specify in the [Configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration)