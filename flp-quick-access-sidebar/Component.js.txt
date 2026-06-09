sap.ui.define([
    "sap/ui/core/UIComponent",
    "sap/m/VBox",
    "sap/m/List",
    "sap/m/StandardListItem",
    "sap/m/ListType",
    "sap/ushell/ui/shell/ShellHeadItem"
], function (UIComponent, VBox, List, StandardListItem, ListType, ShellHeadItem) {
    "use strict";

    var PLUGIN_ID = "quick-access-sidebar";

    return UIComponent.extend("com.example.quickAccessSidebar.Component", {

        metadata: {
            manifest: "json"
        },

        init: function () {
            UIComponent.prototype.init.apply(this, arguments);
            this._bSidePaneOpen = false;
            this._sSidePaneId   = PLUGIN_ID + "-sidepane";

            // Wait until the renderer is fully ready before touching the shell.
            sap.ushell.Container.getRendererAsync("fiori2")
                .then(this._onRendererReady.bind(this))
                .catch(function (oError) {
                    // Fallback: renderer not available (e.g. running outside FLP).
                    console.warn("[QuickAccessSidebar] Renderer not available:", oError);
                });
        },

        // -----------------------------------------------------------------
        // Private helpers
        // -----------------------------------------------------------------

        _onRendererReady: function (oRenderer) {
            this._oRenderer = oRenderer;
            this._createSidebarContent();
            this._addHeaderButton();
        },

        _createSidebarContent: function () {
            var aItems = [
                { title: "Company News",  url: "https://example.com/company-news" },
                { title: "Service Desk",  url: "https://example.com/service-desk" },
                { title: "HR Portal",     url: "https://example.com/hr-portal"    }
            ];

            var oList = new List({
                items: aItems.map(function (oItem) {
                    return new StandardListItem({
                        title: oItem.title,
                        type: ListType.Active,
                        press: function () {
                            window.open(oItem.url, "_blank", "noopener,noreferrer");
                        }
                    });
                })
            });

            this._oSidebarContent = new VBox(PLUGIN_ID + "-vbox", {
                width: "100%",
                items: [oList]
            }).addStyleClass("sapUiSmallMargin");

            // Register the content with the shell side pane.
            // The id must be unique so the shell can route show/hide calls.
            this._oRenderer.addSidePaneContent(
                this._sSidePaneId,
                this._oSidebarContent
            );
        },

        _addHeaderButton: function () {
            var oButton = new ShellHeadItem(PLUGIN_ID + "-btn", {
                icon:    "sap-icon://menu2",
                tooltip: "Quick Access",
                press:   this._onToggleSidePane.bind(this)
            });

            // "true" = visible on all states, false = not in overflow
            this._oRenderer.addHeaderEndItem(
                oButton,
                true,
                false
            );
        },

        _onToggleSidePane: function () {
            if (!this._oRenderer) {
                return;
            }

            if (this._bSidePaneOpen) {
                this._oRenderer.hideSidePaneContent(this._sSidePaneId);
                this._bSidePaneOpen = false;
            } else {
                this._oRenderer.showSidePaneContent(this._sSidePaneId);
                this._bSidePaneOpen = true;
            }
        },

        // -----------------------------------------------------------------
        // Lifecycle
        // -----------------------------------------------------------------

        exit: function () {
            if (this._oSidebarContent) {
                this._oSidebarContent.destroy();
            }
        }
    });
});
