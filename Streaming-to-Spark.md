`ikodaCsvLibsvmCreator` streams data to Apache Spark. The stream requires that [ikodaML](https://github.com/amerywu/ikodaML) has been deployed as an app on the Spark Master.

### Setup

Before streaming set the port and IP address of the local machine.

      Spreadsheet.getInstance().getLibSvmProcessor("myData").setLocalPorts("8081");
      Spreadsheet.getInstance().getLibSvmProcessor("myData").setLocalUrl("192.168.0.98");

The  [ikodaML](https://github.com/amerywu/ikodaML) app on Spark receives the data and saves it to Hadoop. If the data will be stored on Cassandra, add a keyspace name and keyspace UUID  to your dataset <i>before</i> streaming. [ikodaML](https://github.com/amerywu/ikodaML)  will then pick up the data from Hadoop and persist to Cassandra.

      Spreadsheet.getInstance().getLibSvmProcessor("myData").setKeyspaceName("mykeyspace");
      Spreadsheet.getInstance().getLibSvmProcessor("myData").setKeyspaceUUID("341fa8ca-380a-4085-8021-2d6745f3ff6b");

Finally, notify Spark of your existence:
     
      Spreadsheet.getInstance().getLibSvmProcessor("myData").sparkStreamInit("212,12,56,87",8081);

Setup is performed once per instance of `ikodaCsvLibsvmCreator`. Multiple instances can stream to Spark from the same JVM. However, it is recommended that the Streaming is coordinated so that multiple instances are not streaming synchronously. Unless they are streaming to different instances of [ikodaML](https://github.com/amerywu/ikodaML). The purpose of `ikodaCsvLibsvmCreator` is to accumulate data and then stream the data in intermittent batches. 

### Streaming LIBSVM

      String[] columnsToIgnore = {"col1","col7"};
      String response = Spreadsheet.getInstance().getLibSvmProcessor("myData")
					.sparkStreamRunLibsvm("192.168.0.12", "8765", columnsToIgnore);
      if (response.equals("SUCCESS")) .....

The `sparkStreamRunLibsvm ` method is a blocking method. `ikodaCsvLibsvmCreator` will connect to Spark, pass metadata about the dataset, and then send three streams, one for the LIBSVM data and one for each map. 



### Streaming CSV
This streams data in dense, CSV format.

      String includedCols = {"col3", "col9"}
      response = Spreadsheet.getInstance().getLibSvmProcessor("myData").sparkStreamRun(
						"dataNameExpectedBySpark", "192.168.0.12", "8765", includedCols);
