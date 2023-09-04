## Please follow the below instructions to execute/run cases mentioned in the critical flow.
------

### Plugin Activation Without Errors

To verify that the plugin can be installed and activated without encountering any errors or issues.

**Test Steps:**

1. Navigate to the Woo account or GitHub and download the plugin zip file.
2. Log in to the WordPress Admin Dashboard.
3. Install the plugin.
4. After successful installation, click the "Activate" button to activate the plugin.
5. Observe the activation process for any error messages or issues.
6. Check the "Plugins" page to ensure that the newly installed plugin appears in the list of active plugins.


**Expected Result:** 

The plugin should install and activate without any errors or difficulties. There should be no error messages displayed during installation or activation. The plugin should appear in the list of active plugins, and its functionality should work as intended in the store.



***


### Can see a message when the core plugins WooCommerce & WooCommerce Booking are not active

This plugin is an extension of WooCommerce and Booking so plugin should check the active status of WooCommerce and WooCommerce Booking when activating.
If WooCommerce / WooCommerce Booking is not active, it should give notice in the admin area to activate WooCommerce / WooCommerce Booking first.

**Test Steps:**

1. Go to the Plugins section of the WordPress dashboard. 
2. Deactivate WooCommerce if active.
3. Activate the Accommodation plugin. 
4. Check the header area of the dashboard. 
5. Check the error log file


**Expected Result-** 

A message should appear for the admin to activate the core plugin and there should not be any critical/fatal error in log file. 


***

### Plugin Setup and Configuration Screen

 
**Test Steps:**

1. Go to WordPress Admin > Bookings > Settings > Accommodation
2. Enter the check-in and check-out times. 
3. Save Settings.

**Expected Result-** 

1. Check-in and check-out time fields should appear
2. Admin should able to select time and save settings.

![Screenshot 2023-08-31 at 6 16 52 PM](https://github.com/woocommerce/woocommerce-accommodation-bookings/assets/6384299/2bc7837a-0c33-48b9-a708-6387c3cfe990)

***

### Can create an Accommodation product

Admin/Marchant can create an Accommodation Booking product. 



**Steps:**

1. Go to Dashboard > Products.
1. Click Add New.
1. Under Product Data, select Accommodation Product from the dropdown menu.
1. Add the product title, description, and other required details.
1. Add room rates.
1. Publish the product.


**Expected Results:**

The product should be published successfully.
The Check-in and Check-out labels should appear on the product page.

***

Verify Accommodation Time Setting -  Check-in and Check-out.


 **Test Steps:**

1. Go to WordPress Admin > Bookings > Settings > Accommodation
2. Enter the check-in and check-out times. 
3. Save Settings.
4. Create an accommodation product 


**Expected result-**

1. Open the product in frontend and verify the Check-in and Check-out.
1. Check-in and Check-out time should be same as set in plugin setting. 


| BE Setting | FE |
|--------|--------|
| ![Screenshot 2023-08-31 at 7 33 50 PM](https://github.com/woocommerce/woocommerce-accommodation-bookings/assets/6384299/c199bb25-8271-4662-aba1-75decc06d142)  | ![Screenshot 2023-08-31 at 7 36 11 PM](https://github.com/woocommerce/woocommerce-accommodation-bookings/assets/6384299/3716c2e0-c52a-478d-bf2b-7de42d8ab679) |


***



### Verify labels 'Select check-in' and 'Select check-out' works expected. 

**Test Steps -** 

1. Create an accommodation booking product [follow](https://github.com/woocommerce/woocommerce-accommodation-bookings/wiki/Testing-instructions-for-critical-flows/_edit#can-create-an-accommodation-product)
2. Open product 


**Expected Result -** 

1. Customer can see the 'Select check-in' label before selecting the check-in date. 
2. After selecting the date for check-in, the customer sees label 'Select-out' label. 

![Screenshot 2023-08-31 at 8 35 23 PM](https://github.com/woocommerce/woocommerce-accommodation-bookings/assets/6384299/f2bf3282-d141-436a-a731-989b18e20411)

![Screenshot 2023-08-31 at 8 35 01 PM](https://github.com/woocommerce/woocommerce-accommodation-bookings/assets/6384299/fd902075-c638-44c1-81db-9367af02c62f)


***

### Verify Setting Minimum Nights Restriction - "Minimum number of nights allowed in a booking"

**Test Steps:**

1. Log in to the Booking Accommodation Product Setting.
2. Navigate to "Minimum number of nights allowed in a booking."
3. Set the "Minimum number of nights allowed in a booking" to a specific value, e.g., 2 nights.
4. Save the changes.
5. Attempt to make a booking for 1 night.
6. Record the system's response.
7. Attempt to make a booking for the configured minimum number of nights, e.g., 2 nights.
8. Record the system's response.



**Expected Results:**

**For Step 5:**

1. The system should display an error message indicating that the booking cannot be made for 1 night due to the minimum night restriction.
2. The booking should not be allowed to proceed for 1 night.
3. Message should appear like 'The minimum duration is 2 nights 

**For Step 7:**

1. The system should allow the booking to proceed for the configured minimum number of nights (2 nights).
2. No error message related to minimum nights should be displayed.
 
***

### Verify Setting Maximum Nights Restriction "Maximum number of nights allowed in a booking" 

**Test Steps:**

1. Log in to the Booking Accommodation Product Setting 
2. Navigate to  "Maximum number of nights allowed in a booking."
3. Set the "Maximum number of nights allowed in a booking" to a specific value, e.g., 7 nights.
4. Save the changes 
5. Attempt to make a booking for this property for 10 nights.
6. Record the system's response. 
7. Attempt to make a booking configured a maximum number of nights, e.g., 7 nights.
8. Record the system's response. 

**Expected Results:**

**For Step 5:**

1. The system should display an error message indicating that the booking cannot be made for 10 nights due to the maximum nights restriction. E.g. The maximum duration is 7 nights
2. The booking should not be allowed to proceed for 10 nights. 

**For Step 7:**

1. The system should allow the booking to proceed for the configured maximum number of nights (7 nights).
2. No error message related to maximum nights should be displayed.

***






