The module adds tagging on multiple pages across the shop which are used by the Nosto script as a context when fetching recommendation:s

| Page     | Description                      | Hook                       |
|----------|----------------------------------|----------------------------|
| All      | Customer Tagging                 | [`HOOK_TOP`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/header.tpl#L110)                 |
| All      | Cart Tagging                     | [`HOOK_TOP`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/header.tpl#L110)                 |
| All      | Current Category / Brand Tagging | [`HOOK_TOP`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/header.tpl#L110)                 |
| All      | Search Term Tagging              | [`HOOK_TOP`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/header.tpl#L110)                 |
| Product  | Product Tagging                  | [`HOOK_PRODUCT_FOOTER`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/product.tpl#L563)      |
| Order    | Order Tagging                    | [`HOOK_ORDER_CONFIRMATION`](https://github.com/PrestaShop/PrestaShop/blob/1.6.1.9/themes/default-bootstrap/order-confirmation.tpl#L35)  |

In the event that one of more of the tagging blocks do not render into the markup, please ensure that your theme is not missing the default hook placeholders. Examples of what hook references look like in the default Prestashop templates can be viewed by clicking the links in the "Hook" section

More information on how the tagging works can be found on our [tagging guide](http://my.nosto.com/tagging).