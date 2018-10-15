`ikodaCsvLibsvmCreator` streams data to Apache Spark. The stream requires that [ikodaML](https://github.com/amerywu/ikodaML) has been deployed as an app on the Spark Master.


### Streaming LIBSVM

      String[] columnsToIgnore = {"col1","col7"};
      String response = Spreadsheet.getInstance().getLibSvmProcessor("myData")
					.sparkStreamRunLibsvm("192.168.0.12", "8765", columnsToIgnore);
      if (response.equals("SUCCESS")) .....

The `sparkStreamRunLibsvm ` method is a blocking method. `ikodaCsvLibsvmCreator` will connect to Spark, pass metadata about the dataset, and then send three streams, one for the LIBSVM data and one for each map. 

The  [ikodaML](https://github.com/amerywu/ikodaML) app on Spark receives the data and saves it to Hadoop. If the data will be stored on Cassandra, add a keyspace name and keyspace UUID  to your dataset _before _streaming. [ikodaML](https://github.com/amerywu/ikodaML)  will then pick up the data from Hadoop and persist to Cassandra.

      Spreadsheet.getInstance().getLibSvmProcessor("myData").setKeyspaceName("mykeyspace");
      Spreadsheet.getInstance().getLibSvmProcessor(bywhat).setKeyspaceUUID("341fa8ca-380a-4085-8021-2d6745f3ff6b");