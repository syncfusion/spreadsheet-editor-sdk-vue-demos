<template>
  <div class="control-section">
    <div id="spreadsheet-sorting-and-filtering">
        <ejs-spreadsheet ref="spreadsheet" :created="created" :openUrl="openUrl" :saveUrl="saveUrl">
            <e-sheets>
                <e-sheet :name="Employeedetails">
                <e-ranges>
                        <e-range :dataSource="dataSource"></e-range>
                </e-ranges>
                    <e-columns>
                        <e-column :width=110></e-column>
                        <e-column :width=142></e-column>
                        <e-column :width=80></e-column>
                        <e-column :width=137></e-column>
                        <e-column :width=122></e-column>
                        <e-column :width=92></e-column>
                        <e-column :width=124></e-column>
                    </e-columns>
                </e-sheet>
            </e-sheets>
        </ejs-spreadsheet>
    </div>
    <!-- custom code start -->
     <div id="action-description">
    <p>
        This sample demonstrates sorting and filtering feature using employee details.
    </p>
     </div>
    <div id="description">
        <p>
        In this demo, sorting is applied to B(Employee Name) column in ascending order using <code>sort</code> method.
        The sort order can be specified in <code>order</code> property with following values `Ascending` or `Descending` and its
        default value is `Ascending`.

        The sorted data is filtered with value 'Services' in `D` column using <code>
            <a target="_blank" href="https://ej2.syncfusion.com/documentation/api/spreadsheet/#applyfilter">applyFilter</a>
            </code> method in call back function of <code>
                <a target="_blank" href="https://ej2.syncfusion.com/documentation/api/spreadsheet/#sort">sort</a>
                </code> method.
    </p>
    <p><strong>Key Features</strong></p>
    <ul>
        <li>
            <strong>Sorting</strong> - Sort worksheet data in ascending or descending order through the user interface or programmatically using the sort method.
        </li>
        <li>
            <strong>Multi-column sorting</strong> -Sort data using multiple columns with configurable sort criteria, custom sort dialogs, and independent sort orders for each column.
        </li>
        <li>
            <strong>Custom sort</strong> - Configure header detection, case-sensitive sorting, and custom sort comparer functions to meet specialized business requirements.
        </li>
        <li>
            <strong>Filtering </strong> - Filter worksheet data using value-based criteria, multiple predicates, selected cell values, keyboard shortcuts, or programmatic APIs.iple columns with configurable sort criteria, custom sort dialogs, and independent sort orders for each column.
        </li>
        <li>
            <strong>Filter management</strong> -  Clear, reapply, and manage filters at the worksheet or individual column level through the ribbon, context menu, or API methods.
        </li>
    </ul>
    <p>
        Learn how to sort data by column and filter records by value, as demonstrated in this sample.
    </p>
    <p><strong>Documentation Links</strong></p>
    <ul>
        <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/sort">Sorting</a></li>
        <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/sort#custom-sort-dialog">Custom sort</a></li>
        <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/filter">Filtering</a></li>
    </ul>
    <p><strong>More Resources</strong></p>
    <ul>
        <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/index-default#applyfilter">Apply Filter API Reference</a></li>
        <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/index-default#sort">Sort API Reference</a></li>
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

    #spreadsheet-sorting-and-filtering {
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
import { SpreadsheetComponent, SheetDirective, SheetsDirective, RangeDirective, RangesDirective, ColumnDirective, ColumnsDirective, getFormatFromType  } from "@syncfusion/ej2-vue-spreadsheet";
import dataSource from "./sorting-and-filtering-data.json";

export default {
   components: {
    'ejs-spreadsheet': SpreadsheetComponent,
    'e-sheet': SheetDirective,
    'e-sheets': SheetsDirective,
    'e-range': RangeDirective,
    'e-ranges': RangesDirective,
    'e-column': ColumnDirective,
    'e-columns': ColumnsDirective
   },
   data: () => {
    return {
        Employeedetails:"Employee deatils",
        dataSource: dataSource.sortingAndFiltering,
        openUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/open',
        saveUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/save'
    }
  },
  methods: {
    created: function() {
        var spreadsheet = this.$refs.spreadsheet;
        /* custom code start: spreadsheet formatting (visible in non-Arabic) */
        if (spreadsheet.ej2Instances.locale === 'ar' || spreadsheet.ej2Instances.locale.startsWith('ar')) {
            setTimeout(() => {
                spreadsheet.cellFormat({ fontWeight: 'bold', textAlign: 'center' }, 'A1:G1');
                spreadsheet.sort({ sortDescriptors: { field: 'B' } }, 'A2:G51').then(() => {
                    // Filtered D(Department  field) column with value 'Services'
                    spreadsheet.applyFilter([{ field: 'D', operator: 'equal', value: 'Services' }], 'A1:G51');
                });
                spreadsheet.numberFormat('m/d/yyyy', 'E2:E51');
                spreadsheet.numberFormat('$#,##0.00', 'F2:F51');
            });
            return;
        }
        /* custom code end */        
        spreadsheet.cellFormat({ fontWeight: 'bold', textAlign: 'center' }, 'A1:G1');
        spreadsheet.sort({ sortDescriptors: { field: 'B' } }, 'A2:G51').then(() => {
                // Filtered D(Department  field) column with value 'Services'
                spreadsheet.applyFilter([{ field: 'D', operator: 'equal', value: 'Services' }], 'A1:G51');
            });
        spreadsheet.numberFormat('m/d/yyyy', 'E2:E51');
        spreadsheet.numberFormat('$#,##0.00', 'F2:F51');
            }
        }
}
</script>