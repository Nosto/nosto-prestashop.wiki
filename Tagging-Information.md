The module adds tagging on multiple pages across the shop which are used by the Nosto script as a context when fetching recommendation:s

| Page     | Description                      | Hook                       |
|----------|----------------------------------|----------------------------|
| All      | Customer Tagging                 | `HOOK_TOP`                 |
| All      | Cart Tagging                     | `HOOK_TOP`                 |
| All      | Current Category / Brand Tagging | `HOOK_TOP`                 |
| All      | Search Term Tagging              | `HOOK_TOP`                 |
| Product  | Product Tagging                  | `HOOK_PRODUCT_FOOTER`      |
| Order    | Order Tagging                    | `HOOK_ORDER_CONFIRMATION`  |

More information on how the tagging works can be found on our [tagging guide](http://my.nosto.com/tagging).