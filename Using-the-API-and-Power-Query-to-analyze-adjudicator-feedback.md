# Connect Excel with the Tabbycat API

1. Download and open the [Excel file](https://github.com/Rokory/tabbycatdocs/blob/main/queries/Tabbycat%20Adjudicator%20Feedback%20Analysis.xlsx).
2. If prompted, **Activate content**.
3. In the dialog **Auf Webinhalt zugreifen**, on the left-hand side, click **Anonym** and **Verbinden**.

![image](https://user-images.githubusercontent.com/15704399/172245259-6016a4e1-dc83-40d7-af9d-364e904f0eb6.png)

4. In the dialog **Sicherheitsstufen**, for https://instance.herokuapp.com (or whatever is shown), select **Privat**.

![image](https://user-images.githubusercontent.com/15704399/172246505-7065d393-1bb1-422d-8699-f18f8c29bf9c.png)

You will receive two error messages regarding the retrieval of data failed. This is normal as you did not provide the correct parameters yet. Click **OK**.

5. On the ribbon, click **Daten**, **Abfragen und Verbindungen** (in the group of the same name).
6. In the pane Abfragen und Verbindungen, in the context menu of any connection, click **Bearbeiten**. The Power Query Editor opens.
7. In the ribbon, click **Start**, **Parameter verwalten**.
8. Edit **Aktueller Wert** of the three parameters hostname, tournament_slug, and token according to their descriptions, and click **OK**.
9. In the ribbon, click **Start**, **Schließen & laden**.
10. Back in Excel, in the ribbon, click **Daten**, **Alle aktualisieren**.

# Analyzing the feedback data

The workbook does not store the data retrieved from the Tabbycat API. In fact, all data is cleared when you close the workbook. However, the workbook retrieves the data automatically when you open the workbook, although this may take a few seconds.

To query the current data again, on the ribbon, click **Daten**, **Alle aktualisieren**.

The Excel workbook retrieves data in two sheets:

* On the sheet **feedback**, you see the raw feedback data for all adjudicators and rounds. The lines are randomized based on the random number column **Order**. You may use this sheet to see detailed information about an adjudicator or extract feedback comments to send them by e-mail. You may also use this sheet to build custom analysis or a pivot table.
* On the sheet **analysis**, the average of all feedback questions with type number is calculated for each adjudicator. Use this sheet for quick analysis. You may want to click into a column and sort it in descending order.