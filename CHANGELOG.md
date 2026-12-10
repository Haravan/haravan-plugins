# haravan

## 1.1.6

- New read tool `list_customer_conversations`: cleaned customer chats from every connected chat page (Facebook, Zalo, website), at most 31 days per call. Customer names, phone numbers and emails are never returned.
- The `haravan-shop-assistant` skill gains `references/conversations.md`: how to collect, code and report chat insights (most asked products and promotions, repeated questions, objections, bot gaps, busy hours, ads) and cross-check them with sales and stock.
- The app also requests `social_api`; existing connections must reconnect.

## 1.1.5

- New stock transfer tools: `get_inventory_transfer` (one transfer with its line items and the staff who created and received it), and actions `preview_create_inventory_transfer` (move up to 50 variants from one branch to another) and `preview_receive_inventory_transfer` (mark a transfer as received; cannot be undone).
- New customer tools: `analyze_customer_rfm` (customers grouped by RFM segment, optionally by gender or location), `list_customer_segments`, `get_customer_segment`, `list_segment_customers`, `get_segment_condition_options`, `list_districts`, `count_segment_matches`, and the action `preview_create_customer_segment` (create an automatic customer segment).
- Each action shows a confirmation card; the change is applied only when the user presses Confirm on the card, never by the model.
- Customer results carry only ids and names: phone numbers, emails and addresses are never returned.
- The app also requests `com.write_inventories` and `com_api`; existing connections must reconnect.
- Renamed the `haravan-api-workflow` skill to `haravan-shop-assistant` and rewrote it: instead of repeating the tool descriptions it now maps merchant wording to metrics and filters, sets defaults for vague periods, says how to present answers, and adds step-by-step recipes in `references/recipes.md`.
- Updated the README, manifest descriptions and OpenAI review test cases.

## 1.1.4

- New order actions: `preview_confirm_orders`, `preview_close_orders`, `preview_reopen_orders`, `preview_add_order_tags`, `preview_remove_order_tags`, `preview_assign_orders`, `preview_add_order_note`, up to 20 orders per call. Cancelling orders is not offered.
- Each action shows a confirmation card; the change is applied only when the user presses Confirm on the card, never by the model. Adding a note appends to the existing note instead of replacing it.
- New read tools `list_inventory_transfers` (stock transfers between branches, filterable by source or destination branch) `list_locations` (branches and warehouses, to map names to ids) and `list_staff` (staff accounts for assigning orders; Haravan Plus shops only).
- The app also requests `com.write_orders`, `com.read_inventories` and `com.read_shop`; existing connections must reconnect.
- Updated the `haravan-api-workflow` skill, README, manifest descriptions and OpenAI review test cases.

## 1.1.3

- Sales figures now come from Haravan Reports: `analyze_sales` (net sales, profit, quantity, returns, grouped by up to 3 dimensions) replaces `summarize_sales`.
- New `list_low_stock` and `get_inventory_balances` tools for products about to run out and stock on hand.
- The app also requests `report_api`; existing connections must reconnect.
- Updated the `haravan-api-workflow` skill, README, manifest descriptions and OpenAI review test cases.

## 1.1.0

- Each order operation is now its own read-only tool: `search_orders`, `get_order` and `summarize_sales` replace the generic discover/inspect/execute API tools.
- The app now requests only order read permission.
- Updated the `haravan-api-workflow` skill, README and OpenAI review test cases to match the new tools.

## 1.0.0

- First stable release.
- Cursor now reads the shared `.mcp.json`; removed the duplicate `.cursor-plugin/mcp.json`.
- Added `description` to `gemini-extension.json` and a CI check that keeps manifest versions in sync.

## 0.1.11

- Shortened the first conversation starter to meet the 128-character limit, corrected the privacy policy and terms of service URLs, and set the category to Business & Operations.
- Added per-client manifests (Claude Code, Codex, Cursor, Gemini) following the Shopify AI Toolkit layout.
