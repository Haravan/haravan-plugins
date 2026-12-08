# Recipes for common Haravan jobs

Each recipe is a default plan. Skip steps the merchant's question does not need.

## Sales report with comparison

"Báo cáo tuần này", "tháng này so với tháng trước thế nào?"

1. Resolve both periods with the defaults in SKILL.md (same days of the
   previous period when the current one is not over).
2. `analyze_sales` once per period, no dimensions, metrics `NetSaleAmount`,
   `Profit`, `Quantity`, `ReturnsAmount`.
3. If the change is larger than about 10%, find out why: call `analyze_sales`
   for both periods again with dimension `SourceName` (or `Location` for a
   chain of stores) and name the two biggest movers.
4. Answer: headline change, a table of both periods with difference and %,
   the main drivers, then one suggestion.

## What is selling, what is not

"Sản phẩm nào bán chạy?", "Hàng nào bán chậm?"

1. `analyze_sales` with dimension `ProductId` (or `VariantId` when the merchant
   asks about sizes or colours), metrics `Quantity`, `NetSaleAmount`, `Profit`,
   sorted DESC by `Quantity` for best sellers.
2. For slow sellers, sort ASC instead, and call `get_inventory_balances` grouped
   by `ProductId` with `QtyOnHand` and `TotalCostAmount` to show how much money
   is tied up in stock that does not sell. Products with stock but no sales do
   not appear in sales rows: compare the two lists.
3. Answer with a table, and point out products with high sales but low
   `Profit` or `ProfitMargin`.

## Restock between branches

"Chi nhánh Hà Nội sắp hết hàng", "Nên chuyển hàng gì giữa các kho?"

1. `list_locations` for branch names and ids.
2. `list_low_stock` grouped by `VariantId` and `LocId`: variants at 7 days of
   stock or less, and at which branch.
3. `get_inventory_balances` grouped by `VariantId` and `LocId` with
   `QtyAvailable` to find other branches holding the same variant.
4. Suggest a quantity: enough for about 14 days at the receiving branch
   (`QtySoldPerDay` × 14 − `QtyOnHand`), without leaving the sending branch
   under 14 days itself. Show the calculation.
5. When the merchant agrees, call `preview_create_inventory_transfer` once per
   sending and receiving branch pair, with every variant for that pair.
6. If nothing can be moved, say the shop needs to reorder from the supplier;
   the plugin cannot create purchase orders.

## Late or stuck orders

"Đơn nào chưa giao?", "Đơn tồn lâu chưa xử lý"

1. `search_orders` with `status` `open`, `fulfillment_status` `unshipped` and
   `created_at_max` set to 2 days ago (the default for "late"), reading every
   page.
2. Group them for the merchant: unpaid (`financial_status` `pending`) and paid
   but not shipped. Use `get_order` only for orders the merchant wants to look
   at.
3. Offer one action that fits: tag them (`preview_add_order_tags`, for example
   "giao-tre"), assign them to a staff member (`list_staff` then
   `preview_assign_orders`), or add a note. Call one `preview_*` tool with all
   the orders, at most 20 per call.

## Campaign audience

"Đề xuất nhóm khách cho chiến dịch Tết", "Tìm khách lâu không quay lại để gửi khuyến mãi"

1. `analyze_customer_rfm` for the last 365 days, dimension `SegmentName`,
   metrics `CustomerCount`, `AverageOrderValue`, `AverageDaysSinceLastOrder`,
   `NetSaleAmount`, to see how big each RFM group is.
2. Pick the RFM group that fits the goal: bring back lapsing customers →
   `AtRisk`, `CannotLose`; reward the best → `Champions`, `Loyal`; turn new
   buyers into regulars → `RecentCustomers`, `Promising`.
3. RFM groups are not segment conditions. Translate the group into conditions
   from `get_segment_condition_options` using the report's numbers, for example
   `AtRisk` → `last_order_before` around the group's average days since last
   order and `order_count_min` 2. Say which numbers came from the report and
   which thresholds you chose.
4. `count_segment_matches` for two or three candidate conditions; prefer one
   that matches a usable number of customers (not 0, not the whole shop).
5. When the merchant picks one, call `preview_create_customer_segment` with a
   clear Vietnamese name and the reason. If the merchant changes a condition,
   call it again for a new card.
