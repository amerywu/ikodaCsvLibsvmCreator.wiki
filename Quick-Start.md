The following `Scala `code creates a CSV Spreadsheet and saves it to disk:


      val toPrint=Seq((3,"a"),(5,"c"))
      Spreadsheet.getInstance().initCsvSpreadsheet("DataName", "path/to/dir")
      var uid = 0
      toPrint.foreach {
        e =>
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col1", e._1)
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col2", e._1 * 3)
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col3", e._2)
          uid = uid + 1
      }
      Spreadsheet.getInstance().getCsvSpreadSheet("DataName").printCsvOverwrite()

In `Java` the equivalent code is:

        Spreadsheet.getInstance().initCsvSpreadsheet("DataName", "path/to/dir");
        HashMap <Integer,String> toPrint = new HashMap<>();
        toPrint.put(3, "a");
        toPrint.put(6, "d");
        int uid = 0;
        Iterator<Integer> itr = toPrint.keySet().iterator(); 
        while (itr.hasNext())
        {
            Integer key = itr.next();
            Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col1", key);
            Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col2", key*3);
            Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col3", toPrint.get(key));
            uid = uid + 1
        }
		  
        Spreadsheet.getInstance().getCsvSpreadSheet("DataName").printCsvOverwrite();

###  Important Notes:
`Spreadsheet`is a singleton. It maintains multiple dataset instances, each specified by its user defined name. 

Hence:

`Spreadsheet.getInstance().initCsvSpreadsheet("DataOne", "path/to/dir");`
`Spreadsheet.getInstance().initCsvSpreadsheet("DataTwo", "path/to/dir");`

* The above will create two distinct datasets that can receive distinct data into two separate sets.

`addCell(uid, "col1", key)`
* The row is determined by the uid. 
* The column name will be created if it does not exist. Columns can be added on the fly. There is no limit to the number of columns that can be created.
* The cell value is stored as a String (but can be entered as a String or numeric type).

`Spreadsheet.getInstance().getCsvSpreadSheet("DataName").printCsvOverwrite();`
*  Here any pre-existing file will be overwritten. If columns have not changed it is also possible to append to an existing file.