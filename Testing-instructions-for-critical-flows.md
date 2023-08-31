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



