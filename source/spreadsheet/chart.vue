<template>
  <div class="control-section">
    <div id="spreadsheet-chart">
        <ejs-spreadsheet ref="spreadsheet" :openUrl="openUrl" :saveUrl="saveUrl" :created="created">
            <e-sheets>
                <e-sheet :name="GDP">
                    <e-rows>
                        <e-row :height="height" :cells="cells1"></e-row>
                        <e-row :height="height" :cells="cells2"></e-row>
                    </e-rows>
                <e-ranges>
                        <e-range :dataSource="dataSource" startCell="A3" ></e-range>
                </e-ranges>
                    <e-columns>
                        <e-column :width=80></e-column>
                        <e-column :width=75></e-column>
                        <e-column :width=75></e-column>
                        <e-column :width=75></e-column>
                        <e-column :width=75></e-column>
                    </e-columns>
                </e-sheet>
            </e-sheets>
        </ejs-spreadsheet>
    </div>
    <!-- custom code start -->
<div id="action-description">
    <p>
        This sample visualizes the data using chart feature by comparing the GDP of different countries with various years.
    </p>
</div>
<div id="description">
    <p>
        In this demo, the chart has been inserted in the specific cell position by using the <code>chart</code> property in the cell object. You can also insert a chart by using the <a target="_blank" href="https://ej2.syncfusion.com/javascript/documentation/api/spreadsheet#insertchart">insertChart</a> method.
        To enable or disable this feature use the <a target="_blank" href="https://ej2.syncfusion.com/javascript/documentation/api/spreadsheet#allowchart">allowChart</a> property in Spreadsheet.
    </p>
    <p>
        This sample is configured with import and export options. Use <b>Ctrl + O</b> to open an excel file and <b>Ctrl + S</b> to save an excel file with chart.
    </p>
    <p><strong>Key Features</strong></p>
    <ul>
        <li>
            <strong>Chart visualization</strong> - Transform worksheet data into interactive visual representations for easier analysis and reporting.
        </li>
        <li>
            <strong>Multiple chart types</strong> - Create column, bar, line, area, pie, and scatter charts to represent data in different ways.
        </li>
        <li>
            <strong>Dynamic data synchronization</strong> - Keep charts automatically synchronized with the underlying worksheet data source.
        </li>
        <li>
            <strong>Chart customization</strong> - Customize chart titles, legends, axes, data labels, styles, and layouts to match business requirements.
        </li>
        <li>
            <strong>Interactive chart management</strong> - Insert, move, resize, and manage charts directly within the worksheet.
        </li>
    </ul>
    <p>
        Learn how to insert charts into cells and configure visualization options, as demonstrated in this sample.
    </p>
    <p><strong>Documentation Links</strong></p>
    <ul>
        <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/illustrations#insert-chart">Insert Chart</a></li>
        <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/illustrations#chart-customization">Chart appearance customization</a></li>
    </ul>
    <p><strong>More Resources</strong></p>
    <ul>
        <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/index-default#insertchart">Insert Chart API Reference</a></li>
        <li><a target="_blank" href="https://www.syncfusion.com/spreadsheet-editor-sdk/vue-spreadsheet-editor">Vue Spreadsheet Editor Overview</a></li>
    </ul>
</div>
<!-- custom code end -->
  </div>
</template>
<!-- custom code start -->
<style>

    #sb-content .e-spreadsheet .e-tab .e-tab-text {
        display: inherit;
    }

    #spreadsheet-chart {
      height: calc(100vh - 230px);
        min-height: 550px;
    }

    .ej2-new .control-section {
        height: 550px;
    }
    .e-spreadsheet .e-main-panel .e-main-content{
        margin-left: 0 !important;
    }
</style>
<!-- custom code end -->
<script>
import { SpreadsheetComponent, RowDirective, RowsDirective, SheetDirective, SheetsDirective, RangeDirective, RangesDirective, ColumnDirective, ColumnsDirective, getFormatFromType } from "@syncfusion/ej2-vue-spreadsheet";
import  dataSource from "./chart-data.json";

export default {
   components: {
    'ejs-spreadsheet': SpreadsheetComponent,
    'e-row': RowDirective,
    'e-rows': RowsDirective,
    'e-sheet': SheetDirective,
    'e-sheets': SheetsDirective,
    'e-range': RangeDirective,
    'e-ranges': RangesDirective,
    'e-column': ColumnDirective,
    'e-columns': ColumnsDirective
   },  
   data: () => {
    return {
        height: 30,
        GDP:"GDP",
        dataSource: dataSource.GDPData,
        cells1: [
        { value: 'Gross Domestic Product (in trillions)', style: { backgroundColor: '#e56590', color: '#fff',
            fontWeight: 'bold', textAlign: 'center', verticalAlign: 'middle' }}
        ],
        cells2: [
        { index: 6, chart: [{ type: 'Column', range: 'A3:E10' }] }
        ],
         openUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/open',
         saveUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/save'
    }
  },
  methods: {
    created: function() {
        var spreadsheet = this.$refs.spreadsheet;
           // Formatting cells dynamically using cellFormat method
             spreadsheet.cellFormat({ backgroundColor: '#e56590', color: '#fff', fontWeight: 'bold', textAlign: 'center' }, 'A3:E3');
             // Applying currency format to the specified range.
             spreadsheet.numberFormat('$#,##0.00', 'B4:E10');
             // Merging the cells from A1 to E1
             spreadsheet.merge('A1:E1');
            }
        }
}
</script>
