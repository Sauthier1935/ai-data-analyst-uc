# Lumen Marketplace — Business Rules

## GMV (Gross Merchandise Value)
- **Definition:** GMV counts every order whose payment was confirmed (status `approved` or any later stage), excluding orders that were canceled or could not be fulfilled.
- **Included statuses:** approved, invoiced, processing, shipped, delivered
- **Excluded statuses:** created, canceled, unavailable
- **Value:** sum of `price` + `freight_value` from `order_items` (freight included)
- **Reference date:** `orders.order_purchase_timestamp` (GMV is reported by purchase date)
- **Columns used:** `orders.order_status`, `orders.order_purchase_timestamp`, `order_items.price`, `order_items.freight_value`, `order_id` (join key)
- **Rationale:** GMV reflects the checkout value of the order (items + shipping), before vouchers and installment interest.
- **Owner:** Commercial
- **Last updated:** 2026-12-17