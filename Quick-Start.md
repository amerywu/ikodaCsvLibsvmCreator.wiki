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