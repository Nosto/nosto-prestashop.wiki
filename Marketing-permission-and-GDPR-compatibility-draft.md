![3.3.0](https://img.shields.io/badge/nosto-3.3.0-green.svg)

As of version [3.3.0](https://github.com/Nosto/nosto-prestashop/releases/tag/3.3.0) Nosto's prestashop extension will be automatically adding `marketing_permission` field to the customer tagging and to the buyer ("customer") object in order confirmation. The marketing permission field tells Nosto whether the customer has given [GDPR](https://www.eugdpr.org/) compliant consent of receiving marketing via email or not.

By default Nosto's prestashop extension uses prestashop newsletter subscription as a source of information for populating this field. In other words if a customer is also a newsletter subscriber `marketing_permission` field will be set to `true` and Nosto considers that the customer has given GDPR compliant marketing permission consent. If a customer is not a newsletter subscriber `marketing_permission` field will be left empty and Nosto considers that the customer has not given GDPR compliant marketing permission.

<img width="758" alt="create_new_customer_account" src="https://user-images.githubusercontent.com/15191701/38088088-49ef30fc-3363-11e8-9287-d5b4911e23b0.png">
[[/images/createaccount.png|ALT create_new_customer_account]]

If your store has a custom process for gathering marketing permissions or the default logic explained above doesn't fit for your store, you can extend Nosto's prestashop extension and amend your logic to the extension. Please read more detailed instructions below.

# Adding custom marketing permission detection
In order to modify marketing permission detection you must create a small prestashop module. Start by following the steps described in the wiki page [Overriding Product Data](https://github.com/Nosto/nosto-prestashop/wiki/Overriding-Product-Data). But instead of overriding product data, it overrides customer data and order data.