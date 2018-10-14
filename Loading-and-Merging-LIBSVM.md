`ikodaCsvLibsvmCreator` loads, saves, and merges LIBSVM files. however, it is expecting to work with data that has mappings for text label/target names and text column names as well as the numeric indices and labels of the LIBSVM file (See [[Mappings for LIBSVM]])

### Loading

      Spreadsheet.getInstance().initLibsvm2("myDataName", "targetName",  "\path");
      Spreadsheet.getInstance().getLibSvmProcessor("myDataName").loadLibsvm("fileName");

The above code loads the LIBSVM data and also the maps that assign human friendly text values to the numeric column and label indices (see [[Mappings for LIBSVM]]).

### Merging two LIBSVM files

To merge two LIBSVM files, load both and then merge one into the other.

      Spreadsheet.getInstance().initLibsvm2("myDataName", "targetName",  "\path");
      Spreadsheet.getInstance().getLibSvmProcessor("myDataName").loadLibsvm("filename");
			
      Spreadsheet.getInstance().initLibsvm2("myOtherData", "targetName",  "\path");
      Spreadsheet.getInstance().getLibSvmProcessor("_part1").loadLibsvm("_part1");
			 
      Spreadsheet.getInstance().getLibSvmProcessor("myDataName").mergeIntoLibsvm
                                           (Spreadsheet.getInstance().getLibSvmProcessor("myOtherData"));

