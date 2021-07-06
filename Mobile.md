BusyLight can react to work on your mobile device. The trick is to teach the device to automatically detect your "BusyLight should illuminate" scenario and perform the appropriate REST PUT operation outlined below.

# iOS
Have you scripted an iOS automation similar to the Android solution that's outlined below? Did you do it with an app that is available in the App Store? Let us know!

# Android
You can use [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) to automatically signal Android work with your BusyLight.

Here's an example profile which triggers when you're on a call, with a task that will every few seconds mimic the REST PUT made by [ActivityLogger](https://github.com/lancehilliard/BusyLight/blob/main/BusyLight.Core/ActivityLogger.cs), until the call is finished. Root is not required.

## Profile
Create one or more profiles which trigger when you like. Here's one that triggers when three States combine:
* the "Phone" app shows a persistent notification
* the home wifi is connected
* the battery level is within a set threshold

( And notice the second profile, which does the same thing, but for the "Discord" app. Create as many as you like. )

![Tasker Profiles](https://user-images.githubusercontent.com/278006/124440121-e6cffa80-dd3f-11eb-89f0-22b557d08bf6.png)

## Task
This task repeats the REST PUT every 3 seconds until the calling profile is no longer active.

### Overview
Note the `iter` label assignment and usage - this repeats these actions until you end your call.

![Tasker Task - Overview](https://user-images.githubusercontent.com/278006/124442522-724a8b00-dd42-11eb-9bea-b49e0adba24b.png)

### Details: Run Shell
Note the `%now` assignment - date/time formatting is key.

![Tasker Task - Shell Details](https://user-images.githubusercontent.com/278006/124444135-eafe1700-dd43-11eb-823f-62d387554339.png)

### Details: HTTP Request
Note the `%now` usage. Two other details to note:
* The action's URL should end with the [restdb.io](https://restdb.io) ID of the "microphone" record in your [Activities](https://github.com/lancehilliard/BusyLight/wiki/Activities) collection.
  * when you're viewing that specific [restdb.io](https://restdb.io) record in your browser, find the record ID value at the end of the URL in your address bar
  * [screenshot](https://user-images.githubusercontent.com/278006/124446876-737db700-dd46-11eb-82ff-8cdabcb82421.png)
* The "x-apikey" value header should match the API key defined in the settings of the [restdb.io](https://restdb.io) database housing your Activities collection.
  * [screenshot](https://user-images.githubusercontent.com/278006/124447830-61e8df00-dd47-11eb-9a71-db6a7def218c.png)

![Tasker Task - HTTP Request Details](https://user-images.githubusercontent.com/278006/124443559-64493a00-dd43-11eb-87ac-22c4e7a2a850.png)

Throughout this entire repository: Please share any documentation improvement opportunities you see.