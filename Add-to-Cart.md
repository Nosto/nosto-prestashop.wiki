## Adding variations to cart ![3.0.0](https://img.shields.io/badge/nosto-3.0.0.svg)

As of version 2.0.0-RC1, it's possible to add variations (SKUs) directly to cart from recommendations. 

_The function definition is a part of the extension and is automatically added to all pages. You do not need to define the function or include any additional scripts._

In order to do this, you must pass the product id of the actual variation `Nosto.addSkuToCart` method.

The first argument is the id of variation, and the second one being the element where the product was added to the cart. If configurable product's id is 123 and the id of the variation is 124 the method call in recommendations template would look like this

```javascript
Nosto.addProductToCart('124', this);
```

A common way to implement the functionality of adding variation directly to cart is to implement drop down of available variations for recommended products. The selected variation id is then picked up from the drop down and passed to the `Nosto.addSkuToCart` method. An example implementation can be found below.

```html
#if($product.skus.size() > 0)
  <div class="nosto-sku-select-wrapper">
    <label class="nosto-sku-select">
      <select onChange="document.getElementById('selected_sku').value = this.value">
        <option value="">Choose</option>
          #foreach($sku in $product.skus)
            <option value="$!sku.id">
              #foreach($attr in $sku.customFields)
                $!attr.key: $!attr.value
              #end
            </option>
          #end
      </select>
    </label>
  </div>
  <button onclick="Nosto.addProductToCart(document.getElementById('selected_sku').value, this);return false;" class="nosto-btn">
    <img src="$!props.display.buyButtonIcon.url" width="15" height="15">
  </button>
#end
```