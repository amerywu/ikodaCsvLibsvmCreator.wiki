The following `Scala `code creates a CSV Spreadsheet and saves it to disk:


      Spreadsheet.getInstance().initCsvSpreadsheet("DataName", outputDir)
      var uid = 0
      toPrint.foreach {
        e =>
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col1", e._1)
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col2", e._1 * 3)
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "col3", e._2)
          uid = uid + 1
      }
      Spreadsheet.getInstance().getCsvSpreadSheet(csvName).printCsvOverwrite(csvName)

