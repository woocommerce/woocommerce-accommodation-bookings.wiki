https://wooenterprise.wordpress.com/2015/08/31/bookings-as-a-hotel-reservation/

New WooCommerce Product Type "Accommodation Booking" `class WC_Product_Accommodation_Booking extends WC_Product_Booking`. hook on `product_type_selector`

Each room is a product (created in wp-admin) of the accommodation booking product type. So king room is a product, queen room is a product, etc.

Default check in / check out time is a site wide setting (new WooCommerce Settings > Products > Accommodation Bookings page).

Extra pricing can be done "per product" in a new tab.