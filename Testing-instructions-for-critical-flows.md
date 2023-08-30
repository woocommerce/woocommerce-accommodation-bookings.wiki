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


### Can see a message when the core plugin (WooCommerce) is not active

This plugin is an extension of WooCommerce so plugin should check the active status of WooCommerce when activating.
If WooCommerce is not active, it should give Notice in the admin area to activate WooCommerce first.

**Test Steps:**

1. Go to the Plugins section of the WordPress dashboard. 
2. Deactivate WooCommerce if active.
3. Activate the WooCommerce EU VAT Number plugin. 
4. Check the header area of the dashboard. 
5. Check the error log file


**Expected Result-** 

A message should appear for the admin to activate the core plugin and there should not be any critical/fatal error in log file. 

![Screenshot 2023-07-18 at 5 37 53 PM](https://github.com/woocommerce/woocommerce-eu-vat-number/assets/6384299/6efbea61-fcda-4520-9676-09fba828e25d)

***

### Plugin Setup and Configuration Screen

 
**Test Steps:**

1. Go to WooCommerce > Settings > Tax and scroll down the page.
1. Look ‘EU VAT Number Handling’ section.
