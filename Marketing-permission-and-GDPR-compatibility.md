![3.3.0](https://img.shields.io/badge/nosto-3.3.0-green.svg)

As of version [3.3.0](https://github.com/Nosto/nosto-prestashop/releases/tag/3.3.0) Nosto's prestashop extension will be automatically adding `marketing_permission` field to the customer tagging and to the buyer ("customer") object in order confirmation. The marketing permission field tells Nosto whether the customer has given [GDPR](https://www.eugdpr.org/) compliant consent of receiving marketing via email or not.

By default Nosto's prestashop extension uses prestashop newsletter subscription as a source of information for populating this field. In other words if a customer is also a newsletter subscriber `marketing_permission` field will be set to `true` and Nosto considers that the customer has given GDPR compliant marketing permission consent. If a customer is not a newsletter subscriber `marketing_permission` field will be left empty and Nosto considers that the customer has not given GDPR compliant marketing permission.

[[/images/createaccount.png|ALT create_new_customer_account]]