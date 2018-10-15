`ikodaCsvLibsvmCreator` streams data to Apache Spark. The stream requires that [ikodaML](https://github.com/amerywu/ikodaML) has been deployed as an app on the Spark Master.


### Streaming LIBSVM

      String[] columnsToIgnore = {"col1","col7"};
      String response = Spreadsheet.getInstance().getLibSvmProcessor("myData")
					.sparkStreamRunLibsvm("192.168.0.12", "8765", columnsToIgnore);
      if (response.equals("SUCCESS")) .....

