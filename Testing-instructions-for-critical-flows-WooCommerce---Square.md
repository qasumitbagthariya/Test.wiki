# Can activate the plugin without any error
The plugin should be installed and activated without any error or trouble.

### Test Steps
1. Download the Plugin zip from Woo account or [Github](https://github.com/woocommerce/woocommerce-square/releases) 
1. Install the plugin zip in the Plugin Uploader screen of the store

---

# Verify WooCommerce Square Integration for SSL Compliance
### Test Steps
1. Download the Plugin zip from Woo account or GitHub
2. Install the plugin zip in Plugin Uploader screen
3. Access the website without using SSL by entering the URL starting with ""http://"" instead of ""https://""."

### Expected Result
Without SSL should give notice in the admin area.
WooCommerce Square: WooCommerce is not being forced over SSL; your customers' payment data may be at risk. Verify your site URLs here

---
# Check Square extension related tabs and settings should appear in wp-admin > Woocommerce > Setting dashboard

After activating the Square extension, the "Square" tabs should appear in Dashboard.

### Test Steps
1. Goto wp-admin dashboard
2. Goto Woocommerce > Setting
3. Click on Square tab
4. Goto Woocommerce > Setting > Payments
5. Square Credit Card

### Expected Result
Square setting tabs and square credit cards should appear as expected. 
<details>
  <summary>Screenshot</summary>

![image](https://github.com/qasumitbagthariya/Test/assets/67687255/92808e99-73e0-4f0b-b375-9f73985ac6ce)
![image](https://github.com/qasumitbagthariya/Test/assets/67687255/858a8a3c-5812-454f-980d-0454ce5e3258)

</details>