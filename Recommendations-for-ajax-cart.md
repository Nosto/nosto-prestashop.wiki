Many modern sites show a modal (or dialog) after a product is added to a cart. Below you will find instructions how to show recommendations in a cart modal. 

We recommend using one of the default slots (_nosto-page-cart1_, _nosto-page-cart2_ or _nosto-page-cart3_) meant for displaying cart related recommendations but you can also create a new slot by logging in to Nosto admin

First thing to do is to add a div to the modal source code and give define the created slot id as an id attribute of div. After that add the Nosto JS API call to load the recommendations. See the code snippet below for a full example
```HTML
<div class="myCartModal">
    <div id="myCartModal_header" class="clearfix">
        Your cart contents
    </div>
    <div id="myCartModal_body" class="clearfix">
        <p>Items in cart</p>
        <div id="myCartModal_items"><!-- Will be populated dynamically--></div>
        <div id="myCartModal_recommendations">
           <div id="nosto-page-cart-1" class="nosto_element"></div>
            <script>
                if (typeof nostojs != 'undefined' && nostojs != null) {
                    try {
                        nostojs(function (api) {
                            api.loadRecommendations('nosto-page-cart-1')
                        });
                    } catch (err) {}
                }
            </script>
        </div>
    </div>
    <div id="myCartModal_footer" class="clearfix">
    </div>
</div>
```