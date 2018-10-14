The following `Scala `code creates a CSV Spreadsheet and saves it to disk:


      Spreadsheet.getInstance().initCsvSpreadsheet("DataName", outputDir)
      var uid = 0
      toPrint.foreach {
        e =>
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "Target", e._1)
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "Target Name", sparse0.getTargetName(e._1))
          Spreadsheet.getInstance().getCsvSpreadSheet("DataName").addCell(uid, "Entry Count", e._2)
          uid = uid + 1
      }
      Spreadsheet.getInstance().getCsvSpreadSheet(csvName).printCsvOverwrite(csvName)

