 function erstelleAuswertung() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName("Anwesenheit");
  var data = sheet.getDataRange().getValues();
  var reportSheet = ss.getSheetByName("Auswertung") || ss.insertSheet("Auswertung");
  
  reportSheet.clear();
  reportSheet.appendRow(["Schüler", "Anwesend", "Krank", "Abwesend", "Abgemeldet"]);

  var schuelerNamen = data[0].slice(1); // Namen aus der ersten Zeile
  
  for (var i = 0; i < schuelerNamen.length; i++) {
    var counts = { "Anwesend": 0, "Krank": 0, "Abwesend": 0, "Abgemeldet": 0 };
    
    for (var row = 1; row < data.length; row++) {
      var status = data[row][i + 1];
      if (counts.hasOwnProperty(status)) {
        counts[status]++;
      }
    }
    reportSheet.appendRow([schuelerNamen[i], counts["Anwesend"], counts["Krank"], counts["Abwesend"], counts["Abgemeldet"]]);
  }
}


