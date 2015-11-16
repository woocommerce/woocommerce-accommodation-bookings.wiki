Using the [follow up post to the accommodations hangout](https://wooenterprise.wordpress.com/2015/08/31/bookings-as-a-hotel-reservation/) as a spec, the following features exist in the Accommodations v1 (our MVP):

* A new "Accommodation" product type with its on UI (separate from a normal booking product)
* Check-in/check-out settings for times that display to the user in their bookings and on the product page
* A "night" duration. So Monday 16th - Tuesday 17th would be "1 night" instead of "2 days" and someone can book Tuesday 17th - Wednesday 18th.
* A new pricing feature: instead of just adjusting the price (minus, plus, divide, multiply), a 5th type that allows you to "override" prices has been added. So you can easily set weekend rates for a hotel room without complicated math.

You can also download a [zip file]() for this release if you don't use Git.

You also need to be running [Bookings 1.9]() (via either Git or zip file).

Please help make sure accommodations is stable by testing it. It might help to also spot check existing bookable products since there are changes in bookings core as well. Below are directions to guide you through testing each feature. Note: these are just meant to show you how to activate/try each feature -- it would be a good idea to also test other scenarios which might not be outlined below (or suggest new ones!)

## Directions

### Creating a bookable product