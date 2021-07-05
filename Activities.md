BusyLight's two Windows services require a free [restdb.io](https://restdb.io) account having a database with an Activities collection:

* Collection Name: Activities
  * Fields:
    * Field Name: name
      * Field type: Text (single line)
      * Field requirements:
        * Required
        * Unique
    * Field Name: when
      * Field Type: Datetime
      * Field Properties:
        * Format: DD/MM/YYYY HH:mm:ss
      * Field Requirements:
        * Required
* Records:
  * Microphone - create a record for monitoring microphone activity
    * "name" Field Value: microphone
    * "when" Field Value: (any arbitrary value will do)

Pull requests which automate the creation of this database and/or collection are invited.