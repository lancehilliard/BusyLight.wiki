BusyLight needs some information from you before you run it. You specify this information in environment variables.

Set these values before [running the software](https://github.com/lancehilliard/BusyLight/wiki/Running-the-Software).

## Variables

| Name                      | Required?   | Description                                                                                |
| ------------------------- | ----------- | ------------------------------------------------------------------------------------------ |
| BusyLight.MessageQueueUrl | Required    | Your AMQP URL (see [Messaging](https://github.com/lancehilliard/BusyLight/wiki/Messaging)).<br>Example commandline: `setx BusyLight.MessageQueueUrl <YOUR_AMQP_URL>` |
| BusyLight.ActiveColor     | Optional    | The LED color to show (default: red).<br>Relevant only to the machine connected to the BlinkStick.<br>Example commandline: `setx BusyLight.ActiveColor #FF0000` |