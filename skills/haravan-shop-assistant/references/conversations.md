# Customer conversation insights

`list_customer_conversations` returns cleaned chats; the analysis is yours.
Work in three passes: **collect**, **code**, **report**.

## What the data can and cannot say

- The range filters when a conversation was last updated, and each
  conversation carries at most its 20 latest messages. Older messages of a
  long chat are missing.
- At most 10 pages (300 conversations) per range. Past that, the result is a
  sample: say so with the count.
- `products_shown` and `added_to_cart` come from product cards and carts the
  bot or staff sent. Products the customer only named in text are found by
  reading the text.
- `has_order` means this chat contact has ordered at some time, not that this
  chat produced an order. Chats cannot be linked to an order, a customer
  record or a segment, so every revenue or conversion claim comes from
  `analyze_sales`, never from chat.
- Message text may still contain names or addresses typed by customers.
  Quote excerpts with those parts replaced by "…", and cite the
  `conversation_id`.

## Collect

1. Pick the range: the merchant's, else the last 7 days. For "so với tuần
   trước" collect each range separately.
2. Call with `next_cursor` until it is null or 10 pages. For a quick
   "tóm tắt hội thoại hôm nay" one page is enough; for any count or ranking
   read every page.
3. Map `page_id` + `channel_id` to the page name from `pages`.

Done when every page is read or the 10-page cap is hit, and you know N, the
number of conversations analysed.

## Code

Code each conversation once, by reading the customer messages in order. The
unit is the conversation: a customer asking three times about one product
counts once.

| Field | Values |
| --- | --- |
| products | product names the customer asked about, normalised to the names in `products_shown` when they match; keep `product_id` when a card gives it |
| intents | hỏi giá · còn hàng/size/màu · tư vấn chọn · khuyến mãi/mã giảm giá · phí ship/thời gian giao · đặt hàng · tình trạng đơn · đổi trả/bảo hành · khiếu nại · khác |
| promotion | the promotion, code or event the customer named, if any |
| objection | giá cao · phí ship · hết hàng/size · giao lâu · chưa tin chất lượng · none |
| bot gap | the bot answered off-topic, said it had no information, or the customer repeated the question or asked for a person |
| unanswered | the last message is the customer's, or `handled_by` is `no_reply` |
| outcome signal | `added_to_cart`, the customer confirmed an order in text, or the customer went silent after a price or shipping answer |

Add an intent when several conversations share one the list lacks. Done when
every conversation has every field filled.

## Report

Pick the views the question needs; for an open "phân tích hội thoại" or a
weekly overview, give all of them in this order.

1. **Most asked products and promotions**: count of conversations, share of N,
   main intent. Then `analyze_sales` with dimension `ProductId` over the same
   range: a product asked about often but selling little is a conversion gap;
   one asked about with "hết hàng/size" goes to `list_low_stock` or
   `get_inventory_balances`, and from there to the restock recipe.
2. **Questions customers repeat**: the top intents with one quoted example
   each. These are FAQ and bot-training material.
3. **Objections and lost sales**: objections ranked, and how many chats ended
   in silence after a price or shipping answer, or had a cart with no order
   confirmed in text.
4. **Bot and staff**: `handled_by` split, bot gaps ranked by topic, unanswered
   chats and how long they have waited. Reply time is the gap between a
   customer message and the next reply; give the median, measured only
   within the returned messages.
5. **When customers write**: customer messages by hour and by `DayOfWeek`,
   to staff the busy hours.
6. **Ads**: for `is_from_ad` chats, what they ask and how many reach a cart,
   against the other chats.
7. **Complaints**: each one with its `conversation_id`; for delivery ones offer
   the late orders recipe.

Write each figure as "x/N hội thoại (y%)" and state the range, N, and whether
the set is partial. End with two or three actions ranked by impact: the ones
the plugin can take (restock transfer, late-order tagging) and the ones the
merchant takes in Haravan (add a FAQ to the bot, fix a price or shipping
message, run a promotion on a high-interest product).
