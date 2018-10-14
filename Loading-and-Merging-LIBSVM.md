`ikodaCsvLibsvmCreator` loads, saves, and merges LIBSVM files. however, it is expecting to work with data that has mappings for text label/target names and text column names as well as the numeric indices and labels of the LIBSVM file (See [[Mappings for LIBSVM]])


      Spreadsheet.getInstance().initLibsvm2("myDataName", "targetName",  "\path");
      Spreadsheet.getInstance().getLibSvmProcessor("myDataName").loadLibsvm("fileName");