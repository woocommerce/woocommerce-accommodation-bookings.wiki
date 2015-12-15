Using the [follow up post to the accommodations hangout](https://wooenterprise.wordpress.com/2015/08/31/bookings-as-a-hotel-reservation/) as a spec, the following features exist in the Accommodations v1 (our MVP):

* A new "Accommodation" product type with its on UI (separate from a normal booking product)
* Check-in/check-out settings for times that display to the user in their bookings and on the product page
* A "night" duration. So Monday 16th - Tuesday 17th would be "1 night" instead of "2 days" and someone can book Tuesday 17th - Wednesday 18th.
* A new pricing feature: instead of just adjusting the price (minus, plus, divide, multiply), a 5th type that allows you to "override" prices has been added. So you can easily set weekend rates for a hotel room without complicated math.

An important notice about the accommodations extension:
Most data is stored in the normal bookings data (so the data is not "trapped" inside accommodations). The plugin is mostly UI on top of the bookings structure/logic.

You can also download a [zip file](https://github.com/woothemes/woocommerce-accommodation-bookings/releases/tag/1.0.0-beta2) for this release if you don't use Git.
You also need to be running [Bookings 1.9](https://github.com/woothemes/woocommerce-bookings/releases/tag/1.9.0-beta3) (via either Git or zip file).

Please help make sure accommodations is stable by testing it. It might help to also spot check existing bookable products since there are changes in bookings core as well. Below are directions to guide you through testing each major feature. Note: these are just meant to show you how to activate/try each feature -- it would be a good idea to also test other scenarios which might not be outlined below (or suggest new ones!)

## Preview Video
https://cloudup.com/cnhSHQezlim

## Directions

### Creating an accommodations bookable product
* Go to "Add Product" under "Products".
* Title the product something like "Standard Room, 1 King Bed".
* Select "Accommodation product" from the product type drop down.
* The "general" tab's settings should update.
* Please customize and test the various settings (like requires confirmation, cancelation up to ___ before checkin) which all use booking core code.
* Click under the availability tab. The UI here is mostly like the normal bookings UI. You can set when this room type is available and also set how many rooms are available in general. 
* Click under the rates tab. This tab is different for accommodations, and allows you to easily set different room rates for different nights. Notice that you set prices per night instead of per day.
* Set $89 for the price.
* Create your product.

### Setting check-in/check-out times
* v1 check-in/check-out settings are "property" wide.
* Go to "Settings" under "WooCommerce".
* Select the "Products" tab.
* Select the "Accommodations" section.
* Set your check-in/check-out times.
* If you go to the product you created in the previous section, you should see a new info tab with the check-in/check-out information on it (like other hotel/accommodations sites do).
* If you go through the purchase process, you should see the time information as part of your booking (right under the product title/price in both the order screen and your order email).

### Night Duration
* Go to the product page for the product you created in the first section.
* Select a check-in date of December 2nd.
* Select a check-out date of December 3rd.
* Note that the booking cost should be x1 (NOT x2 like a booking product with days duration).
* Click "book now".
* View Cart.
* Notice "Duration: 1 night" in the cart information.

### Room Pricing
* Edit the product you created in the first section.
* Go to the "rates" tab.
* Select "range of nights during the week".
* We want to set special weekend rates so select Friday & Saturday
* Set the rate to $109. This is your weekend rate.
* Save the product.
* View your product on the front end.
* Select a Thursday as your check-in and a Friday as your check-out. Note that the price is the standard $89.
* Select a Friday as your check-in and a Saturday as your check-out. Note that the price is the weekend rate of $109.If you do a Friday to Sunday you will get $218. If you do Saturday to Monday however, you will get one weekend rate and one normal rate (total of $198).
* You can also set pricing for months, custom date ranges, etc. Feel free to play with it.