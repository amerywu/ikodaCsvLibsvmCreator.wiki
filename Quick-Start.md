The following code creates a CSV Spreadsheet and saves it to disk:


      Spreadsheet.getInstance().initCsvSpreadsheet(csvName, outputDir)
      var uid = 0
      toPrint.foreach {
        e =>
          Spreadsheet.getInstance().getCsvSpreadSheet(csvName).addCell(uid, "Target", e._1)
          Spreadsheet.getInstance().getCsvSpreadSheet(csvName).addCell(uid, "Target Name", sparse0.getTargetName(e._1))
          Spreadsheet.getInstance().getCsvSpreadSheet(csvName).addCell(uid, "Entry Count", e._2)
          uid = uid + 1

      }
      addLine(s"See $csvName for current row per target count.")
      Spreadsheet.getInstance().getCsvSpreadSheet(csvName).printCsvOverwrite(csvName)