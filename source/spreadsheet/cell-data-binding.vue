<template>
  <div class="control-section">
    <div id="spreadsheet-cell-binding">
        <ejs-spreadsheet  ref="spreadsheet" :showRibbon="false" :showFormulaBar="false" :created="created">
            <e-sheets>
                <e-sheet name="Monthly Budget" selectedRange="D13">
                    <e-rows>
                        <e-row>
                            <e-cells>
                                <e-cell value="Category"></e-cell>
                                <e-cell value="Planned cost"></e-cell>
                                <e-cell value="Actual cost"></e-cell>
                                <e-cell value="Difference"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Food"></e-cell>
                                <e-cell value="7000" :format="currencyFormat"></e-cell>
                                <e-cell value="8120" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B2-C2" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Loan"></e-cell>
                                <e-cell value="1500" :format="currencyFormat"></e-cell>
                                <e-cell value="1500" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B3-C3" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Medical"></e-cell>
                                <e-cell value="300" :format="currencyFormat"></e-cell>
                                <e-cell value="0" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B4-C4" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Clothing"></e-cell>
                                <e-cell value="400" :format="currencyFormat"></e-cell>
                                <e-cell value="140" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B5-C5" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Education"></e-cell>
                                <e-cell value="900" :format="currencyFormat"></e-cell>
                                <e-cell value="750" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B6-C6" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Insurance"></e-cell>
                                <e-cell value="30" :format="currencyFormat"></e-cell>
                                <e-cell value="30" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B7-C7" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Utilities"></e-cell>
                                <e-cell value="130" :format="currencyFormat"></e-cell>
                                <e-cell value="160" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B8-C8" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Enterainment"></e-cell>
                                <e-cell value="500" :format="currencyFormat"></e-cell>
                                <e-cell value="730" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B9-C9" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Maintainance"></e-cell>
                                <e-cell value="50" :format="currencyFormat"></e-cell>
                                <e-cell value="70" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B10-C10" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Transportation"></e-cell>
                                <e-cell value="250" :format="currencyFormat"></e-cell>
                                <e-cell value="400" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B11-C11" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell value="Gifts/Donations"></e-cell>
                                <e-cell value="0" :format="currencyFormat"></e-cell>
                                <e-cell value="100" :format="currencyFormat"></e-cell>
                                <e-cell formula="=B12-C12" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                        <e-row>
                            <e-cells>
                                <e-cell :index="2" value="Total Difference:"></e-cell>
                                <e-cell formula="=D2+D12" :format="currencyFormat"></e-cell>
                            </e-cells>
                        </e-row>
                    </e-rows>
                    <e-columns>
                        <e-column :width="110"></e-column>
                        <e-column :width="115"></e-column>
                        <e-column :width="110"></e-column>
                        <e-column :width="100"></e-column>
                    </e-columns>
                </e-sheet>
            </e-sheets>
        </ejs-spreadsheet>
    </div>
    <!-- custom code start -->
     <div id="action-description">
        <p>
            This sample illustrates a monthly budget for a home using planned versus actual costs with cell data binding
            feature.
        </p>
     </div>
    <div id="description">
        <p>
            The <code>Spreadsheet</code> component supports data binding for individual cells in a sheet. You can set value,
            styles and format to a cell using following properties.
        </p>
        <p>
            <ul>
                <li><code>index</code> - Specify index for a cell.</li>
                <li><code>value</code> - Specify cell value.</li>
                <li><code>style</code> - Specify style for the cell.</li>
                <li><code>format</code> - Apply number formatting for the cell.</li>
            </ul>
        </p>
        <p><strong>Key Features</strong></p>
        <ul>
            <li>
                <strong>Cell data binding</strong> - Bind data directly to individual worksheet cells for precise spreadsheet creation and customization.
            </li>
            <li>
                <strong>Value assignment</strong> - Populate cells with text, numbers, formulas, and other spreadsheet content.
            </li>
            <li>
                <strong>Cell styling</strong> - Apply visual formatting such as fonts, colors, alignment, and borders to enhance readability.
            </li>
            <li>
                <strong>Spreadsheet customization</strong> - Configure cell appearance and content programmatically to build tailored worksheet layouts.
            </li>
        </ul>
        <p>
            Learn how to bind values, styles, and number formats to individual cells, as demonstrated in this sample.
        </p>
        <p><strong>Documentation Links</strong></p>
        <ul>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/data-binding">Data Binding</a></li>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/data-binding#cell-data-binding">Cell Data Binding</a></li>
        </ul>
        <p><strong>More Resources</strong></p>
        <ul>
            <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/databind">Data Bind API</a></li>
            <li><a target="_blank" href="https://www.syncfusion.com/spreadsheet-editor-sdk/vue-spreadsheet-editor">Vue Spreadsheet Editor Overview</a></li>
        </ul>
     </div>
     <!-- custom code end -->
  </div>
</template>
<!-- custom code start -->
<style>
    #spreadsheet-cell-binding {
        height: calc(100vh - 230px);
        min-height: 550px;
    }
    #sb-content .e-spreadsheet .e-tab .e-tab-text {
        display: inherit;
    }
</style>
<!-- custom code end -->
<script>
import { SpreadsheetComponent, SheetsDirective, SheetDirective, ColumnsDirective, RowsDirective, RowDirective, CellsDirective, CellDirective, ColumnDirective, getFormatFromType } from "@syncfusion/ej2-vue-spreadsheet";

export default {
    components: {
    'ejs-spreadsheet': SpreadsheetComponent,
    'e-sheet': SheetDirective,
    'e-sheets': SheetsDirective,
    'e-column': ColumnDirective,
    'e-columns': ColumnsDirective,
    'e-row': RowDirective,
    'e-rows': RowsDirective,
    'e-cell': CellDirective,
    'e-cells': CellsDirective
  },
   data: () => {
    return {
        currencyFormat: '$#,##0.00',
    }
  },
  methods: {
    created: function() {
        var spreadsheet = this.$refs.spreadsheet;
        spreadsheet.cellFormat({ fontWeight: 'bold', textAlign: 'center' }, 'A1:D1');
        spreadsheet.cellFormat({ fontWeight: 'bold', textAlign: 'right' }, 'C13');
        spreadsheet.cellFormat({ fontWeight: 'bold' }, 'D13');
    }
  }
}
</script>