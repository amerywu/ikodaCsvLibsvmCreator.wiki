The data entered into `ikodaCSvLibsvmCreator ` may be dense or sparse. Only active cells are in memory. Empty cells do not exist.

### Data Formats: CSV
All data is stored as type String. If printing to CSV, columns can be any combination of numeric, Date, and String types. 

### Data Formats: LIBSVM
If printing to LIBSVM, the _column names_ can be String type. `ikodaCSvLibsvmCreator ` will automatically assign a numeric index to the column and generate a map of String -> Integer. This map connects the String column name with its index. 

However, the _column values_ must be of type Integer, Long or Double.

### Mixing LIBSVM data with other data types
It is possible to maintain columns in a dataset that cannot be saved as LIBSVM. Exclude these columns when saving as LIBSVM. 

      String[] columnsToIgnore = {"col3", "col6"}
      Spreadsheet.getInstance().getLibSvmProcessor("DataName").printLibSvmFinal
                                                               (bywhat, columnsToIgnore);

Conversely, you can also exclude columns when saving as CSV. One data set can thus be saved as part LIBSVM and part CSV

### Target/Label for Libsvm
The target/label/category column name for a LIBSVM file can be set when `ikodaCSvLibsvmCreator ` is instantiated. 

      Spreadsheet.getInstance().initLibsvm("DataName", TALog.getLogger(), "TargetColumn", "/path");

Or it can be set subsequently:

       Spreadsheet.getInstance().getLibSvmProcessor("DataName").setTargetColumnName("TargetColumn");

Then, when adding data, the target column will be identified. Human friendly String names are allowed. `ikodaCSvLibsvmCreator ` automatically assigns a numeric value for the target and maintains a map from the String name to its numeric value.

      Spreadsheet.getInstance().getCsvSpreadSheet("DataName")
                                       .addCell(uid, "TargetColumn", "2WheeledVehicles")

In the code above, the row specified by uid is assigned the label/target "2WheeledVehicles". If this is the first entry for that category, a numeric value is generated for the label.

### Streaming
Both LIBSVM and CSV format data can be streamed to Spark. See the section on streaming for more details.