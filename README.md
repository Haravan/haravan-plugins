# Haravan Plugins - AI Agent Plugin

Connect your AI tools to your Haravan shop.

The plugin turns Haravan shop data into sales and profit reports, channel and product breakdowns, order lists, low-stock and inventory summaries, and customer RFM groups and segments, and what customers ask about in chat. It can also confirm, close or re-open orders, add or remove order tags, assign the staff member who handles orders, add to an order's note, create or receive stock transfers between branches, and create automatic customer segments; every change is shown on a confirmation card and runs only after you press Confirm. It does not create or cancel orders, issue refunds or edit products or customers, and never returns customer phone numbers, emails or addresses.

## Install

- **For Claude Code**:

  ```
  claude plugin marketplace add Haravan/haravan-plugins
  claude plugin install haravan@haravan-plugins
  ```

- **For OpenAI Codex**:

  ```
  codex plugin marketplace add Haravan/haravan-plugins
  ```

- **For Cursor**: In Cursor Chat, add the plugin from `https://github.com/Haravan/haravan-plugins`.

- **For Gemini CLI**:

  ```
  gemini extensions install https://github.com/Haravan/haravan-plugins
  ```

- **For VS Code**: Enable the [Agent plugins](https://code.visualstudio.com/docs/copilot/customization/agent-plugins) preview, run `Chat: Install Plugin From Source`, and enter `https://github.com/Haravan/haravan-plugins`.

## What you get

- **Haravan MCP server** (`https://mcp-plugins.haravan.app/mcp`): read tools `search_orders`, `get_order`, `analyze_sales`, `analyze_customer_rfm`, `list_low_stock`, `get_inventory_balances`, `list_inventory_transfers`, `get_inventory_transfer`, `list_locations`, `list_staff`, `list_customer_segments`, `get_customer_segment`, `list_segment_customers`, `get_segment_condition_options`, `list_districts`, `count_segment_matches`, `list_customer_conversations`, and actions `preview_confirm_orders`, `preview_close_orders`, `preview_reopen_orders`, `preview_add_order_tags`, `preview_remove_order_tags`, `preview_assign_orders`, `preview_add_order_note`, `preview_create_inventory_transfer`, `preview_receive_inventory_transfer`, `preview_create_customer_segment` (each shows a confirmation card; the change is applied only from the card)
- **`haravan-shop-assistant` skill**: maps merchant wording (doanh thu, hàng sắp hết, khách quen…) to the right tools, fills in defaults for vague questions, shapes the answer, and gives recipes for sales reports, restocking between branches, late orders, campaign audiences and customer chat insights

## Repository layout

| Path | Used by |
| --- | --- |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) manifest (incl. OpenAI review metadata) |
| `.claude-plugin/` | Claude Code plugin + marketplace |
| `.codex-plugin/`, `.agents/plugins/` | OpenAI Codex plugin + marketplace |
| `.cursor-plugin/` | Cursor plugin + marketplace |
| `.mcp.json` | MCP config for Claude Code, Codex, Cursor, Copilot |
| `gemini-extension.json` | Gemini CLI extension |
| `skills/` | Agent skills shared by all clients |
| `assets/` | Logos |

When releasing, bump `version` in every manifest and add an entry to `CHANGELOG.md`.
