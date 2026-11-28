<template>
  <div class="control-section">
    <div id="spreadsheet-cell-format">
      <ejs-spreadsheet ref="spreadsheet" :sheets="sheets" :showRibbon="false" :showFormulaBar="false" :created="createdHandler" :beforeCellRender="beforeCellRender"></ejs-spreadsheet>
    </div>
    <!-- custom code start -->
    <div id="action-description">
      <p>
        This sample demonstrates the <a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/overview">Spreadsheet</a> cell formatting feature by applying different styles to a
          range of cells.
      </p>
    </div>
    <div id="description">
        <p>
            Cell formatting allows you to highlight cell data that appears in the Spreadsheet. It can be enabled
            or disabled using the <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/#allowcellformatting">allowCellFormatting</a> property.
        </p>
        <p>
            In this sample, gridlines are hidden using the showGridLines property and the styles are
            applied using the <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/cellmodel#style">style</a>
            property and <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/#cellformat">cellFormat</a> method.
        </p>
        <p>
            Additionally, <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/#richtext">rich text</a> formatting
            like subscript and superscript are applied to emphasize parts of the data, improving readability and presentation.
        </p>
        <p>
            To improve performance, <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/index-default#suspendrefresh">suspendRefresh</a> method
            is invoked before applying formatting, which temporarily pauses UI rendering while updates are made.
            After all formatting is completed, <a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/index-default#resumerefresh">resumeRefresh</a> method
            is invoked to render all changes at once, ensuring smoother performance.
        </p>
        <p><strong>Key Features</strong></p>
        <ul>
            <li>
                <strong>Cell formatting</strong> - Apply visual styles to cells and ranges to improve data presentation and
                readability.
            </li>
            <li>
                <strong>Text formatting</strong> - Customize fonts, colors, alignment, indentation, and text decorations for worksheet content.
            </li>
            <li>
                <strong>Border customization</strong> - Add and customize cell borders to organize and highlight worksheet data.
            </li>
            <li>
                <strong>Rich text support</strong> - Apply different font properties like bold, italic, underline, subscript and superscript rich text formatting within cell content.
            </li>
            <li>
                <strong>Range formatting</strong> - Apply consistent formatting across multiple cells and ranges efficiently.
            </li>
        </ul>
        <p>
            Learn how to apply styles, borders, and rich text formatting to cells, as demonstrated in this sample.
        </p>
        <p><strong>Documentation Links</strong></p>
        <ul>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/formatting#text-and-cell-formatting">Cell Formatting</a></li>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/formatting#rich-text-formatting">Rich Text Formatting</a></li>
            <li><a target="_blank" href="https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/suspend-resume">Suspend and Resume UI Refresh</a></li>
        </ul>
        <p><strong>More Resources</strong></p>
        <ul>
            <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/cellformat">Cell Format API Reference</a></li>
            <li><a target="_blank" href="https://www.syncfusion.com/spreadsheet-editor-sdk/vue-spreadsheet-editor">Vue Spreadsheet Editor Overview</a></li>
        </ul>
    </div>
    <!-- custom code end -->
  </div>
</template>
<!-- custom code start -->
<style>
    #spreadsheet-cell-format {
      height: calc(100vh - 230px);
        min-height: 550px;
    }
    #sb-content .e-spreadsheet .e-tab .e-tab-text {
      display: inherit;
    }
</style>
<!-- custom code end -->
<script>
import { SpreadsheetComponent, getFormatFromType } from "@syncfusion/ej2-vue-spreadsheet";
import * as dataSource from "./cell-format-data.json";

export default {
   components: {
    'ejs-spreadsheet': SpreadsheetComponent
   }, 
   data: () => {
      return {
          sheets: [{
              name: 'Order Details',
              ranges: [{ dataSource: dataSource.orderDetails }],
              columns:  [{ width: 70 }, { width: 126 }, { width: 172 }, { width: 90 }, { width: 238 }, { width: 82 },
                  { width: 80 }, { width: 249 }],
              rows: [{
                  height: 36,
                  //Applying cell formatting through cell binding
                  cells: [{ style: { textAlign: 'right' } }, { style: { textIndent: '2pt' } }, { style: { textAlign: 'center' }}, { style: { textAlign: 'right' } },
                      { style: { textIndent: '2pt' } }, { index: 6, style: { textAlign: 'center' } }, { index: 7, style: { textAlign: 'center' } },
                      { index: 8, style: { textAlign: 'right' } }]
              }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 },
                  { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 }, { height: 42 },
                  { height: 42 }, { height: 42 }],
                  showGridLines: false
              }]
      }
  },
  methods: {
    createdHandler: function() {
        // Temporarily suspends UI rendering to batch model updates for better performance.
        this.$refs.spreadsheet.suspendRefresh();
        //Applying cell formatting dynamically using cellFormat method.
        this.$refs.spreadsheet.cellFormat({ fontWeight: 'bold', backgroundColor: '#4b5366', color: '#ffffff', fontSize: '12pt' }, 'A1:I1');
        this.$refs.spreadsheet.cellFormat({ fontWeight: 'bold', textIndent: '2pt' }, 'B2:B16');
        this.$refs.spreadsheet.cellFormat({ fontStyle: 'italic', textIndent: '2pt' }, 'E2:E16');
        this.$refs.spreadsheet.cellFormat({ textAlign: 'center', fontWeight: 'bold' }, 'G2:G16');
        this.$refs.spreadsheet.cellFormat({ textAlign: 'center'}, 'H2:H16');
        this.$refs.spreadsheet.cellFormat({ fontFamily: 'Helvetica New', verticalAlign: 'middle' }, 'A1:I16');
        //Applying border to a range
        this.$refs.spreadsheet.setBorder({ border: '1px solid #e0e0e0' }, 'A1:I16', 'Outer');
        this.$refs.spreadsheet.setBorder({ border: '1px solid #e0e0e0' }, 'A2:I15', 'Horizontal');
        // Applying a short date format to a range.
        this.$refs.spreadsheet.numberFormat('m/d/yyyy', 'D2:D16');
        // Applying currency format to a range.
        this.$refs.spreadsheet.numberFormat('$#,##0.00', 'I2:I16');
        // Applying subscript and superscript format.
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Mineral Water H' },
                { text: '2', style: { verticalAlign: 'sub' } },
                { text: 'O' }
            ] }, 'C2');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Energy Supplement C' },
                { text: '6', style: { verticalAlign: 'sub' } },
                { text: 'H' },
                { text: '12', style: { verticalAlign: 'sub' } },
                { text: 'O' },
                { text: '6', style: { verticalAlign: 'sub' } }
            ] }, 'C4');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Refrigerant Gas CO' },
                { text: '2', style: { verticalAlign: 'sub' } }
            ] }, 'C6');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Water Purifier H' },
                { text: '2', style: { verticalAlign: 'sub' } },
                { text: 'O System' }
            ] }, 'C10');
        // Address formatting with maintained superscript for ordinals
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'n' },
                { text: 'o', style: { verticalAlign: 'super' } },
                { text: ' 59 rue de l Abbaye' },
                { text: ', Reims 51100' }
            ] }, 'E2');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: '2' },
                { text: 'e', style: { verticalAlign: 'super' } },
                { text: ' rue du Commerce' },
                { text: ', Lyon 69004'}
            ] }, 'E5');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: '6' },
                { text: 'th', style: { verticalAlign: 'super' } },
                { text: ' street, Kirchgasse' },
                { text: ', Graz 8010'}
            ] }, 'E7');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: '22' },
                { text: 'nd', style: { verticalAlign: 'super' } },
                { text: ' Carrera con Ave. Carlos Soublette' },
                { text: ', San Cristóbal 5022'}
            ] }, 'E11');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: '101 4' },
                { text: 'th', style: { verticalAlign: 'super' } },
                { text: ' Street, San Francisco' },
                { text: ', Albuquerque 87110'}
            ] }, 'E16');
        // Order Notes rich text formatting with styled pipe separator
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Quality Checked', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Signed by Customer', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H2');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Packed Securely', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Customer Confirmed', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H3');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Tracking Active', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Express Delivery', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H4');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Delivery Verified', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Received On Time', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H5');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Shipment Processed', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Route Confirmed', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H6');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Return Requested', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Refund Approved', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H7');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Awaiting Dispatch', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Inventory Reserved', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H8');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Quality Checked', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Signature Required', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H9');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Tracking Active', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Scheduled Delivery', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H10');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Package Delivered', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Customer Verified', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H11');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Refund Initiated', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Case Closed', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H12');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Awaiting Processing', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Stock Allocation', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H13');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Inspection Passed', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Customer Approved', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H14');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Order Packed', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Carrier Assigned', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H15');
        this.$refs.spreadsheet.updateCell({ richText: [
                { text: 'Delivered Successfully', style: { fontWeight: 'bold', color: '#1F4E79' } },
                { text: ' | ', style: { color: '#808080' } },
                { text: 'Signature Captured', style: { fontStyle: 'italic', color: '#2E8B57' } }
            ] }, 'H16');
        // Resumes rendering and applies all queued UI updates at once.
        this.$refs.spreadsheet.resumeRefresh();
    },
    beforeCellRender: function(args) {
       if (this.applyCellFormat()) {
            if (args.cell && args.cell.value) {
                //Applying cell formatting before rendering the particular cell
                switch (args.cell.value) {
                    case 'Delivered':
                        this.$refs.spreadsheet.cellFormat({ color: '#10c469', textDecoration: 'line-through' }, args.address);
                        break;
                    case 'Shipped':
                        this.$refs.spreadsheet.cellFormat({ color: '#62c9e8' }, args.address);
                        break;
                    case 'Pending':
                        this.$refs.spreadsheet.cellFormat({ color: '#FFC107', textDecoration: 'underline' }, args.address);
                        break;
                    case 'Cancelled':
                        this.$refs.spreadsheet.cellFormat({ color: '#ff5b5b' }, args.address);
                        break;
                }
            }
      }
    },
    applyCellFormat: function() {
      return !this.$refs.spreadsheet.ej2Instances.isOpen && this.$refs.spreadsheet.ej2Instances.sheets[this.$refs.spreadsheet.ej2Instances.activeSheetIndex].name === 'Order Details';
    }
  }
}
</script>