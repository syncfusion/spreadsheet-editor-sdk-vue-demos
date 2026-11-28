<template>
    <div class="control-pane collab-control-pane">
        <div class="control-section collaborative-spreadsheet-control">
            <div class="collaboration-share-bar">
                <div class="collaboration-share-message">
                    Copy and share this demo URL with others to collaborate in real time. The link contains a unique session ID that connects all participants to the same workbook.
                </div>
                <div class="collaboration-share-action">
                    <ejs-button
                        id="collaboration-share-button"
                        ref="shareButton"
                        content="Share"
                        cssClass="e-primary"
                        @click="toggleShareTooltip"
                    ></ejs-button>
                </div>
            </div>

            <div
                id="collaboration-share-content"
                class="collaboration-share-popup"
            >
                <div class="collaboration-share-popup-text">
                    Copy this URL and share it with others to join the same Spreadsheet session.
                </div>
                <div class="collaboration-share-popup-controls">
                    <input
                        id="collaboration-share-url"
                        class="e-input collaboration-share-url"
                        type="text"
                        :value="shareUrl"
                        readonly
                        aria-label="Collaboration URL"
                        @focus="selectShareUrl"
                    />
                    <button
                        id="collaboration-copy-url"
                        class="e-btn e-primary"
                        type="button"
                        @click="handleCopyUrl"
                    >
                        {{ copyButtonText }}
                    </button>
                </div>
            </div>
            <ejs-spreadsheet
                id="spreadsheet"
                ref="spreadsheet"
                :sheets="sheets"
                :enableCollaborativeEditing="true"
                :created="onCreated"
                :actionComplete="onActionComplete"
            ></ejs-spreadsheet>
        </div>

        <div id="action-description">
            <p>
                This sample demonstrates real-time collaborative editing in the
                <a target="_blank" href="https://ej2.syncfusion.com/documentation/api/spreadsheet">Spreadsheet</a>,
                allowing multiple users to edit the same workbook and view each other's changes and selections.
            </p>
        </div>

        <div id="description">
            <p>
                This sample demonstrates the real-time collaborative editing capability of the Syncfusion Vue Spreadsheet. To enable collaborative editing, set the <code>enableCollaborativeEditing</code> property to <code>true</code> and inject the <code>CollaborativeEditingHandler</code> module into the Spreadsheet. The sample integrates with the <code>@syncfusion/ej2-collaborator</code> package to enable multi-user editing through a WebSocket/SignalR-based collaboration service. The <code>SpreadsheetEditorAdapter</code> provided with this sample acts as a bridge between the Spreadsheet, the collaboration client, and the backend collaboration service.
            </p>
            <p><strong>Key Features</strong></p>
            <ul>
                <li><strong>Real-time workbook updates</strong> - Reflects supported changes across users connected to the same room.</li>
                <li><strong>Action synchronization</strong> - Synchronizes supported workbook actions across connected users.</li>
                <li><strong>User presence and selection</strong> - Displays connected users and their active cells or selected ranges.</li>
                <li><strong>Conflict resolution</strong> - Applies concurrent changes consistently to maintain workbook integrity.</li>
            </ul>
            <p><strong>Documentation Links</strong></p>
            <ul>
                <li><a target='_blank' href='https://help.syncfusion.com/document-processing/excel/spreadsheet/vue/collaborative-editing/overview'>Collaborative Editing</a></li>
            </ul>
            <p><strong>More Resources</strong></p>
            <ul>
                <li><a target="_blank" href="https://ej2.syncfusion.com/vue/documentation/api/spreadsheet/enableCollaborativeEditing"> Enable Collaborative Editing API</a></li>
                <li><a target="_blank" href="https://www.syncfusion.com/spreadsheet-editor-sdk/vue-spreadsheet-editor">Vue Spreadsheet Editor Overview</a></li>
            </ul>
        </div>
    </div>
</template>

<script>
import { defineComponent } from 'vue';
import {
    SpreadsheetComponent,
    CollaborativeEditingHandler
} from '@syncfusion/ej2-vue-spreadsheet';
import { ButtonComponent } from '@syncfusion/ej2-vue-buttons';
import { CollaborationClient } from '@syncfusion/ej2-collaborator';
import { Tooltip } from '@syncfusion/ej2-popups';
import { SpreadsheetEditorAdapter } from './spreadsheetEditorAdapter';
import { grossPay } from './data-source';

const SERVICE_URL =
    'https://appservice-267100-e9c8cxaab6a2dfeu.centralindia-01.azurewebsites.net/';

const collaboratorNames = [
    'Alex Morgan', 'Avery Brooks', 'Blake Turner', 'Cameron Reed',
    'Casey Parker', 'Charlie Evans', 'Dakota Hayes', 'Drew Bennett',
    'Elliot Cooper', 'Emerson Clark', 'Finley Adams', 'Frankie Collins',
    'Harper Lewis', 'Hayden Scott', 'Jamie Carter', 'Jordan Mitchell',
    'Jules Anderson', 'Kai Roberts', 'Kelly Morgan', 'Kendall Bailey',
    'Lane Foster', 'Logan Murphy', 'Marley Hughes', 'Morgan Bell',
    'Noel Richardson', 'Oakley Ward', 'Parker James', 'Payton Brooks',
    'Quinn Stewart', 'Reese Phillips', 'Remy Watson', 'Riley Turner',
    'Robin Coleman', 'Rowan Jenkins', 'Sage Perry', 'Sam Taylor',
    'Shawn Baker', 'Skyler Price', 'Spencer Russell', 'Sydney Griffin',
    'Taylor Foster', 'Terry Howard', 'Toby Simmons', 'Tracy Patterson',
    'Val Carter', 'Wesley Morris', 'Winter Bennett', 'Zion Parker',
    'Arden Wells', 'Bailey Ross'
];

export default defineComponent({
    name: 'CollaborativeEditing',
    components: {
        'ejs-spreadsheet': SpreadsheetComponent,
        'ejs-button': ButtonComponent,
    },
    provide: {
        spreadsheet: [CollaborativeEditingHandler]
    },
    data() {
        return {
            sheets: [
                {
                    name: 'Gross Pay',
                    ranges: [
                        {
                            dataSource: grossPay,
                            startCell: 'A1'
                        }
                    ]
                }
            ],
            copyButtonText: 'Copy URL',
            shareUrl: '',
            roomName: '',
            currentUserName: '',
            collaborationAdapter: null,
            collaborationClient: null,
            collaborationInitialized: false,
            collaborationReady: false,
            shareTooltipInstance: null,
            tooltipOpen: false,
            copiedStateTimer: null
        };
    },
    mounted() {
        this.$nextTick(() => {
            this.initializeShareTooltip();
        });

        document.addEventListener(
            'mousedown',
            this.handleDocumentMouseDown
        );
        document.addEventListener(
            'scroll',
            this.closeShareTooltip,
            true
        );
        window.addEventListener(
            'resize',
            this.closeShareTooltip
        );
    },
    beforeUnmount() {
        document.removeEventListener(
            'mousedown',
            this.handleDocumentMouseDown
        );
        document.removeEventListener(
            'scroll',
            this.closeShareTooltip,
            true
        );
        window.removeEventListener(
            'resize',
            this.closeShareTooltip
        );

        if (this.shareTooltipInstance) {
            this.shareTooltipInstance.destroy();
            this.shareTooltipInstance = null;
        }

        if (this.copiedStateTimer) {
            window.clearTimeout(this.copiedStateTimer);
        }
    },
    methods: {
        getSpreadsheetInstance() {
            const spreadsheet = this.$refs.spreadsheet;
            return spreadsheet && spreadsheet.ej2Instances
                ? spreadsheet.ej2Instances
                : null;
        },
        resolveRoomName() {
            const currentUrl = new URL(window.location.href);
            let roomName = (
                currentUrl.searchParams.get('id') || ''
            ).trim();

            if (!roomName) {
                roomName = Math.random()
                    .toString(32)
                    .slice(2);
                currentUrl.searchParams.set('id', roomName);
                window.history.replaceState(
                    window.history.state,
                    '',
                    currentUrl.toString()
                );
            }

            return roomName;
        },
        initializeShareTooltip() {
            if (this.shareTooltipInstance) {
                return;
            }

            const shareButton = document.getElementById(
                'collaboration-share-button'
            );
            const tooltipContent = document.getElementById(
                'collaboration-share-content'
            );

            if (!shareButton || !tooltipContent) {
                return;
            }

            this.shareTooltipInstance = new Tooltip({
                content: tooltipContent,
                opensOn: 'Custom',
                position: 'BottomCenter',
                cssClass: 'collaboration-share-tooltip',
                showTipPointer: true,
                isSticky: false,
                afterOpen: () => {
                    this.tooltipOpen = true;
                },
                afterClose: () => {
                    this.tooltipOpen = false;
                }
            });

            this.shareTooltipInstance.appendTo(shareButton);
        },
        generateCollaboratorName() {
            return collaboratorNames[
                Math.floor(
                    Math.random() * collaboratorNames.length
                )
            ];
        },
        getCurrentUserName() {
            const currentUrl = new URL(window.location.href);
            const userName = (
                currentUrl.searchParams.get('name') || ''
            ).trim();

            return userName || this.generateCollaboratorName();
        },
        getShareUrl() {
            const currentUrl = new URL(window.location.href);
            currentUrl.searchParams.set(
                'id',
                this.roomName
            );
            currentUrl.searchParams.delete('name');
            return currentUrl.toString();
        },
        selectShareUrl(event) {
            event.target.select();
        },
        showCopiedState() {
            this.copyButtonText = 'Copied!';

            if (this.copiedStateTimer) {
                window.clearTimeout(this.copiedStateTimer);
            }

            this.copiedStateTimer = window.setTimeout(
                () => {
                    this.copyButtonText = 'Copy URL';
                },
                3000
            );
        },
        async handleCopyUrl(event) {
            if (event) {
                event.preventDefault();
                event.stopPropagation();
            }

            const url = this.getShareUrl();
            this.shareUrl = url;

            try {
                await navigator.clipboard.writeText(url);
                this.showCopiedState();
            } catch (error) {
                const input = document.getElementById(
                    'collaboration-share-url'
                );
                if (input) {
                    input.select();
                    document.execCommand('copy');
                    this.showCopiedState();
                }
            }
        },
        toggleShareTooltip(event) {
            if (event) {
                event.preventDefault();
                event.stopPropagation();
            }

            const shareButton = document.getElementById(
                'collaboration-share-button'
            );

            if (!this.shareTooltipInstance ||
                !shareButton) {
                this.initializeShareTooltip();
            }

            if (!this.shareTooltipInstance ||
                !shareButton) {
                return;
            }

            this.shareUrl = this.getShareUrl();

            if (this.tooltipOpen) {
                this.shareTooltipInstance.close();
            } else {
                this.shareTooltipInstance.open(shareButton);
            }
        },
        closeShareTooltip() {
            if (this.shareTooltipInstance &&
                this.tooltipOpen) {
                this.shareTooltipInstance.close();
            }
        },
        handleDocumentMouseDown(event) {
            if (!this.tooltipOpen) {
                return;
            }

            const target = event.target;
            const shareButton = document.getElementById(
                'collaboration-share-button'
            );
            const tooltipElement = document.querySelector(
                '.collaboration-share-tooltip' +
                '.e-tooltip-wrap.e-popup-open'
            );

            if ((shareButton &&
                shareButton.contains(target)) ||
                (tooltipElement &&
                tooltipElement.contains(target))) {
                return;
            }

            this.closeShareTooltip();
        },
        async initializeCollaboration() {
            if (this.collaborationInitialized) {
                return;
            }

            const spreadsheet =
                this.getSpreadsheetInstance();

            if (!spreadsheet) {
                return;
            }

            this.collaborationInitialized = true;
            this.collaborationReady = false;
            this.roomName = this.resolveRoomName();
            this.currentUserName =
                this.getCurrentUserName();
            this.shareUrl = this.getShareUrl();
            this.collaborationAdapter =
                new SpreadsheetEditorAdapter(
                    spreadsheet,
                    SERVICE_URL,
                    this.currentUserName,
                    this.roomName
                );

            try {
                await this.collaborationAdapter
                    .loadFromServer('Sample');

                this.collaborationClient =
                    new CollaborationClient(
                        this.collaborationAdapter,
                        {
                            serviceUrl: SERVICE_URL,
                            currentUser:
                                this.currentUserName
                        }
                    );

                await this.collaborationClient
                    .joinRoomAsync(this.roomName);

                this.collaborationReady = true;
            } catch (error) {
                this.collaborationInitialized = false;
                this.collaborationReady = false;
                this.collaborationAdapter = null;
                this.collaborationClient = null;
                console.error(
                    '[Collaborative Editing] Failed to join the room.',
                    error
                );
            }
        },
        onCreated() {
            this.initializeCollaboration();
        },
        onActionComplete(args) {
            if (!this.collaborationReady ||
                !this.collaborationClient ||
                !this.collaborationAdapter) {
                return;
            }

            this.collaborationAdapter
                .sendActionToServer(args);
        }
    }
});
</script>

<style>
.control-pane.collab-control-pane {
    display: flex;
    flex-direction: column;
    height: 100%;
}

.control-section.collaborative-spreadsheet-control {
    display: flex;
    flex: 1;
    flex-direction: column;
}

.control-section.collaborative-spreadsheet-control .e-spreadsheet {
	height: calc(100vh - 230px) !important;
    min-height: 550px !important;
}

.collaboration-share-bar {
    align-items: center;
    background-color: rgb(243, 243, 243);
    border: 1px solid var(--color-sf-border-light);
    display: flex;
    gap: 16px;
    justify-content: space-between;
    margin-bottom: 12px;
    padding: 12px 16px;
}

.collaboration-share-message {
    flex: 1;
    font-size: 14px;
    line-height: 22px;
}

.collaboration-share-action {
    flex-shrink: 0;
}

.collaboration-share-popup {
    display: none;
}

.collaboration-share-tooltip.e-tooltip-wrap {
    max-width: min(520px, calc(100vw - 32px));
    width: min(520px, calc(100vw - 32px));
}

.collaboration-share-tooltip .e-tip-content {
    box-sizing: border-box;
    overflow: visible;
    padding: 20px;
    white-space: normal;
    width: 100%;
}

.collaboration-share-tooltip
.collaboration-share-popup {
    box-sizing: border-box;
    display: block;
    width: 100%;
}

.collaboration-share-popup-text {
    font-size: 13px;
    line-height: 22px;
    margin-bottom: 16px;
    text-align: center;
    white-space: normal;
}

.collaboration-share-popup-controls {
    align-items: center;
    display: flex;
    gap: 12px;
    width: 100%;
}

.collaboration-share-tooltip
.collaboration-share-url.e-input {
    background-color: #fff !important;
    border: 1px solid #c8c8c8 !important;
    border-radius: 4px;
    box-sizing: border-box;
    color: #242424 !important;
    flex: 1 1 auto;
    height: 38px;
    min-width: 0;
    opacity: 1;
    padding: 8px 12px;
    width: 100%;
    -webkit-text-fill-color: #242424;
}

.collaboration-share-tooltip
.collaboration-share-url.e-input:focus {
    border-color: #6750a4 !important;
    box-shadow: 0 0 0 1px #6750a4;
    outline: none;
}

.collaboration-share-tooltip
.collaboration-share-url.e-input[readonly] {
    background-color: #fff !important;
    color: #242424 !important;
    cursor: text;
    opacity: 1;
    -webkit-text-fill-color: #242424;
}

.collaboration-share-popup-controls .e-btn {
    flex: 0 0 auto;
    white-space: nowrap;
}

#action-description,
#description {
    margin-top: 16px;
    padding: 0 16px;
}

@media (max-width: 600px) {
    .collaboration-share-bar {
        align-items: flex-start;
        flex-direction: column;
    }

    .collaboration-share-action {
        align-self: flex-end;
    }

    .collaboration-share-tooltip.e-tooltip-wrap {
        max-width: calc(100vw - 32px);
        width: calc(100vw - 32px);
    }

    .collaboration-share-popup-controls {
        align-items: stretch;
        flex-direction: column;
    }

    .collaboration-share-tooltip
    .collaboration-share-url.e-input {
        width: 100%;
    }

    .collaboration-share-popup-controls .e-btn {
        width: 100%;
    }
}
</style>
