<template>
  <div class="control-section">
    <div id="spreadsheet-remote-data">
        <ejs-spreadsheet ref="spreadsheet" :openUrl ="openUrl" :saveUrl="saveUrl" :created="created">
            <e-sheets>
                <e-sheet name="Shipment Details" :columns="columns">
                    <e-ranges>
                        <e-range :dataSource="dataSource" :showFieldAsHeader="false" startCell="A2"></e-range>
                    </e-ranges>
                    <e-rows>
                        <e-row>
                            <e-cells>
                                <e-cell value="Order ID"></e-cell>
                                <e-cell value="Customer Name"></e-cell>
                                <e-cell value="Freight"></e-cell>
                                <e-cell value="Ship Name"></e-cell>
                                <e-cell value="Ship City"></e-cell>
                                <e-cell value="Ship Country"></e-cell>
                            </e-cells>
                        </e-row>
                    </e-rows>
                </e-sheet>
            </e-sheets>
        </ejs-spreadsheet>
    </div>
    <!-- custom code start -->
    <div id="action-description">
     <p>
        This sample demonstrates data binding to the <code>Spreadsheet</code> component with remote service using
        DataManager.
    </p>       
    </div>
    <div id="description">
        <p>
            The <code>Spreadsheet</code> supports data binding. The <code>dataSource</code> property can be assigned with
            the instance of <code>DataManager</code> to bind remote data.
        </p>
        <p>
            DataManager, which will act as an interface between the service endpoint and the Spreadsheet, requires the
            following minimum configuration to interact with the service endpoint properly:
            <ul>
            <li><code>DataManager > url</code> : Defines the service endpoint to fetch data.</li>
            <li><code>DataManager > adaptor</code> : Defines the adaptor option. By default, <code>ODataAdaptor</code>
                is used for remote binding.</li>
            </ul>
        </p>
        <p>
            Adaptor is responsible for processing the response from the service endpoint and the request to it. The
            <code>@syncfusion/ej2-data</code> package provides some predefined adaptors that are designed to interact
            with service endpoints. They are:
        </p>
        <ul>
            <li><code>UrlAdaptor</code> : Use this to interact with any remote services. This is the base adaptor for
                all remote-based adaptors. </li>
            <li><code>ODataAdaptor</code> : Use this to interact with OData endpoints.</li>
            <li><code>ODataV4Adaptor</code> : Use this to interact with OData V4 endpoints.</li>
            <li><code>WebApiAdaptor</code> : Use this to interact with Web API created under OData standards.</li>
            <li><code>WebMethodAdaptor</code> : Use this to interact with web methods.</li>
        </ul>
        <p>
            In this demo, remote data is bound by assigning service data as an instance of <code>DataManager</code> to the
            <code>dataSource</code> property under the <code>ranges</code> of sheet.
        </p>
        <p><strong>Key Features</strong></p>
        <ul>
            <li><strong>Remote data binding</strong> : Bind spreadsheet ranges directly to remote data sources using the DataManager and dataSource properties. </li>
            <li><strong>Multiple adaptor support</strong> : Connect to various backend services using built-in adaptors such as UrlAdaptor, ODataAdaptor, ODataV4Adaptor, WebApiAdaptor, and WebMethodAdaptor.</li>
            <li><strong>Query-based data retrieval</strong> : Retrieve and shape remote data using Query operations such as column selection, filtering, sorting, and record limits.</li>
            <li><strong>Dynamic data updates</strong> :  Refresh or replace datasource content dynamically using datasource assignment and the updateRange method for efficient bulk updates.</li>
            <li><strong>Datasource synchronization</strong> : Track data modifications through the dataSourceChanged event, enabling integration with backend CRUD operations and business workflows.</li>
        </ul>
        <p>
            Learn how to bind remote service data to the Spreadsheet using DataManager and configurable adaptors, as demonstrated in this sample.
        </p>
        <p><strong>Documentation Links</strong></p>
        <ul>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/data-binding">Data Binding</a></li>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/data-binding#remote-data">Remote Data Binding</a></li>
        </ul>
        <p><strong>More Resources</strong></p>
        <ul>
            <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/databind">Data Binding API Reference</a></li>
            <li><a target="_blank" href="https://www.syncfusion.com/spreadsheet-editor-sdk/vue-spreadsheet-editor">Vue Spreadsheet Editor Overview</a></li>
        </ul>
    </div>
    <!-- custom code end -->
  </div>
</template>
<!-- custom code start -->
<style>
    #spreadsheet-remote-data {
        height: calc(100vh - 230px);
        min-height: 550px;
    }
    #sb-content .e-spreadsheet .e-tab .e-tab-text {
        display: inherit;
    }
</style>
<!-- custom code end -->
<script>
import { SpreadsheetComponent, SheetDirective, SheetsDirective, RowDirective, RowsDirective, RangeDirective, RangesDirective, CellDirective, CellsDirective } from "@syncfusion/ej2-vue-spreadsheet";
import { DataManager, ODataAdaptor } from "@syncfusion/ej2-data";

class CustomAdaptor extends ODataAdaptor {
    processResponse() {
        var result = [];
        var original = super.processResponse.apply(this, arguments);
        original.result.forEach(function (item, idx) {
            result[idx] = {};
            Object.keys(item).forEach(function (key) {
                if (["OrderID", "CustomerID", "Freight", "ShipName", "ShipCity", "ShipCountry"].indexOf(key) > -1) {
                    result[idx][key] = item[key];
                }
            });
        });
        return { result: result, count: original.count };
    }
}

export default {
   components: {
    'ejs-spreadsheet': SpreadsheetComponent,
    'e-sheet': SheetDirective,
    'e-sheets': SheetsDirective,
    'e-row': RowDirective,
    'e-rows': RowsDirective,
    'e-range': RangeDirective,
    'e-ranges': RangesDirective,
    'e-cell': CellDirective,
    'e-cells': CellsDirective
   },
   data: () => {
    return {
        dataSource: new DataManager({
                    // Remote service url
                    url: "https://services.syncfusion.com/vue/production/api/Orders",
                    adaptor: new CustomAdaptor(),
                    crossDomain: true,
                }),
        columns: [{ width: 100 }, { width: 130 }, { width: 100 }, { width: 220 }, { width: 150 }, { width: 180 }],
        openUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/open',
        saveUrl: 'https://document.syncfusion.com/web-services/spreadsheet-editor/api/spreadsheet/save',
    }
  },
  methods: {
    created: function() {
        this.$refs.spreadsheet.cellFormat({ fontWeight: 'bold', textAlign: 'center' }, 'A1:F1');
    }
  }
}
</script>