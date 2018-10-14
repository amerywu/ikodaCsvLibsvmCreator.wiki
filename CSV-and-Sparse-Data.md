The data entered into `ikodaCSvLibsvmCreator ` may be dense or sparse. Only active cells are in memory. Empty cells do not exist.

#### Data Types: CSV
All data is stored as type String. If printing to CSV, columns can be any combination of numeric, Date, and String types. 

#### Data Types: LIBSVM
If printing to LIBSVM, the _column names_ can be String type. `ikodaCSvLibsvmCreator ` will automatically assign a numeric index to the column and generate a map of String -> Integer to connect the String column name with its index. 

However, the _column values_ must be of type Integer, Long or Double.

#### Mixing LIBSVM data with other data types
It is possible to maintain columns in a dataset that cannot be saved as LIBSVM.

      String[] columnsToIgnore = {"col3", "col6"}
      Spreadsheet.getInstance().getLibSvmProcessor("dataname").printLibSvmFinal
                                                               (bywhat, columnsToIgnore);

#### Target/Label for Libsvm
The target/label/category column name for a LIBSVM file can be set when `ikodaCSvLibsvmCreator ` is instantiated. 

      Spreadsheet.getInstance().initLibsvm("dataname", TALog.getLogger(), "TargetColumn", "/path");

Or it can be set subsequently:

       Spreadsheet.getInstance().getLibSvmProcessor("dataname").setTargetColumnName("TargetColumn");
