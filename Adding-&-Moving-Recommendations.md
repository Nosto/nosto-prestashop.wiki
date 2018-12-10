All recommendations are added through the PrestaShop hook system, which means that they are dependent on the existence and positioning of the hooks in the theme.

The module adds a default set of recommendation elements to the shop, that can be moved/removed as you see fit. The following recommendation slots are added:

| Page     | Rec Slot               | Description                               | Hook                     | Custom Hook            |
|----------|------------------------|-------------------------------------------|--------------------------|------------------------|
| Front    | `frontpage-nosto-1`    | Personalized Recommendations              | `HOOK_HOME`              |                        |
| Front    | `frontpage-nosto-2`    | Best Sellers and Trending Products        | `HOOK_HOME`              |                        |
| Front    | `frontpage-nosto-3`    | Browsing History                          | `HOOK_HOME`              |                        |
| Front    | `frontpage-nosto-4`    | Browsing History related Recommendations  | `HOOK_HOME`              |                        |
| Category | `nosto-page-category1` | Best Sellers and Trending Products        | `HOOK_TOP`               | `HOOK_CATEGORY_TOP`    |
| Category | `nosto-page-category2` | Browsing History                          | `HOOK_TOP`               | `HOOK_CATEGORY_FOOTER` |
| Product  | `nosto-page-product1`  | Cross-Selling and Up-Selling              | `HOOK_PRODUCT_FOOTER`    |                        |
| Product  | `nosto-page-product2`  | Cross-Selling and Up-Selling              | `HOOK_PRODUCT_FOOTER`    |                        |
| Product  | `nosto-page-product3`  | Cross-Selling and Up-Selling              | `HOOK_PRODUCT_FOOTER`    |                        |
| Cart     | `nosto-page-cart1`     | Shopping Cart Recommendations             | `HOOK_SHOPPING_CART`     |                        |
| Cart     | `nosto-page-cart2`     | Personalized Recommendations              | `HOOK_SHOPPING_CART`     |                        |
| Cart     | `nosto-page-cart3`     | Best Sellers and Trending Products        | `HOOK_SHOPPING_CART`     |                        |
| Search   | `nosto-page-search1`   | Search and Visit related Recommendations  | `HOOK_TOP`               | `HOOK_SEARCH_TOP`      |
| Search   | `nosto-page-search2`   | Browsing History                          | `HOOK_TOP`               | `HOOK_SEARCH_FOOTER`   |
| Order    | `thankyou-nosto-1`     | Order Related Recommendations             | `HOOK_ORDER_CONFIRMATION`|                        |


## Change position of recommendation elements

In order to change the position of any recommendation element added by Nosto, you can either move the PrestaShop hook position in your theme or unlink the Nosto module from the hook and add the elements directly into your theme. Please refer to the PrestaShop documentation on how to re-position hooks.

During the module installation, some new hooks are also created. These are:

* `displayCategoryTop`
* `displayCategoryFooter`
* `displaySearchTop`
* `displaySearchFooter`

These can be used to position the recommendations on the product category and search result pages, as PrestaShop does not include any hooks out-of-the-box for these pages. The module will automatically add the recommendations without these hooks as well, but for more precise positioning we recommend to include them in your theme. This is as easy as adding a line like `{hook h='displayCategoryTop'}` to your theme layout file.

## Adding new recommendation elements

The easiest way to add your own recommendation elements is to simply add the placeholder "div" in your theme layout, e.g. `<div class="nosto_element" id="{id-of-your-choice}"></div>`. Note that you need to register this new element in your [Nosto account settings](https://my.nosto.com/), so that Nosto can start using it.