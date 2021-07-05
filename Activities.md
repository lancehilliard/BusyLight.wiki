BusyLight's two Windows services require a free [restdb.io](https://restdb.io) account having a database with an Activities collection:

* name: Activities
  * fields:
    * name
      * type: text (single line)
      * requirements:
        * required
        * unique
    * when
      * type: datetime
      * properties:
        * format: DD/MM/YYYY HH:mm:ss
      * requirements:
        * required
* records:
  * microphone
    * name: microphone
    * when: (just create it with any arbitrary value)

Pull requests which automate the creation of this database and/or collection are invited.