# Visual Charter

A desktop app that turns a table into a chart. Type the data in, or open an Excel or CSV file, then pick a chart type and save the result as an image.

![Entering a table and the bar chart made from it](ChartMaker/src/main/resources/barTutorial.jpg)

## Features

- Bar, line, pie and scatter charts
- Import from `.xlsx`, `.xls` and `.csv`
- Editable table and column headers
- JPEG export at the width and height you choose
- A built-in tutorial for each chart type

## Run it

You need Java 21 or newer.

```bash
java -jar VisualCharter.jar
```

To work on the code, open the `ChartMaker` folder in IntelliJ IDEA as a Maven project and run `org.chart.Main`.

CSV files must use semicolons (`;`) between columns, with headers in the first row. For Excel files, the app reads the first sheet.

## Built with

Java 21, Swing, JFreeChart, Apache POI, Maven

## Team

Kerem Yılmaz, Salih Kerim Aslan, Semih Bekdaş and Ahmet Emin Çakır, 2024
