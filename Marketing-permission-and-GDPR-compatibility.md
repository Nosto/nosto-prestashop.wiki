![3.3.0](https://img.shields.io/badge/nosto-3.3.0-green.svg)

As of version [3.3.0](https://github.com/Nosto/nosto-prestashop/releases/tag/3.3.0) Nosto's prestashop extension will be automatically adding `marketing_permission` field to the customer tagging and to the buyer ("customer") object in order confirmation. The marketing permission field tells Nosto whether the customer has given [GDPR](https://www.eugdpr.org/) compliant consent of receiving marketing via email or not.

By default Nosto's prestashop extension uses prestashop newsletter subscription as a source of information for populating this field. In other words if a customer is also a newsletter subscriber `marketing_permission` field will be set to `true` and Nosto considers that the customer has given GDPR compliant marketing permission consent. If a customer is not a newsletter subscriber `marketing_permission` field will be left empty and Nosto considers that the customer has not given GDPR compliant marketing permission.

[[/images/createaccount.png|ALT create_new_customer_account]]

If your store has a custom process for gathering marketing permissions or the default logic explained above doesn't fit for your store, you can extend Nosto's prestashop extension and amend your logic to the extension. Please read more detailed instructions below.

# Adding custom marketing permission detection
In order to modify marketing permission detection you must create a small prestashop module. Start by following the steps described in the wiki page [Overriding Product Data](https://github.com/Nosto/nosto-prestashop/wiki/Overriding-Product-Data). But instead of overriding product data, it overrides customer data and order data.


## Required files and configurations

##### 1. The config file `config.xml`

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<module>
    <name>mynosto</name>
    <displayName><![CDATA[My Nosto]]></displayName>
    <version><![CDATA[0.1.0]]></version>
    <description><![CDATA[Module for overriding Nosto default behavior]]></description>
    <author><![CDATA[Nosto]]></author>
    <tab><![CDATA[advertising_marketing]]></tab>
    <is_configurable>0</is_configurable>
    <need_instance>1</need_instance>
    <limited_countries></limited_countries>
</module>
```

##### 2. The main file of the plugin `mynosto.php`

```php
<?php
if (!defined('_PS_VERSION_')) exit;

/**
 * Module for overriding Nosto default behavior.
 *
 * Depends on the "Personalization for PrestaShop" module by Nosto.
 */
class MyNosto extends Module
{
    /**
     * Constructor.
     *
     * Defines the module.
     */
    public

    function __construct()
    {
        $this->name = 'mynosto';
        $this->tab = 'advertising_marketing';
        $this->version = '0.1.0';
        $this->author = 'YourName';
        $this->need_instance = 1;
        $this->bootstrap = true;
        $this->ps_versions_compliancy = array(
            'min' => '1.4',
            'max' => _PS_VERSION_
        );
        parent::__construct();
        $this->displayName = $this->l('My mini nosto plugin');
        $this->description = $this->l('Module for overriding Nosto default behavior');
    }

    /**
     * Module installer.
     *
     * Registers the `actionNostoProductLoadAfter` in order to modify the product data that is sent to Nosto.
     *
     * @return bool
     */
    public

    function install()
    {
        return (
            parent::install()
            && $this->registerHook('actionNostoCustomerLoadAfter')
            && $this->registerHook('actionNostoOrderLoadAfter')
        );
    }

    public function hookActionNostoCustomerLoadAfter(array $params)
    {
        /** @var NostoCustomer $nostoCustomer */
        $nostoCustomer = $params['nosto_customer'];

        //Set marketing permission for the customer, '1' or 'true' means the customer accepts newsletters
        $nostoCustomer->setMarketingPermission('1');
    }

    public function hookactionNostoOrderLoadAfter(array $params)
    {
        /** @var NostoOrder $nostoOrder */
        $nostoOrder = $params['nosto_order'];

        //Set marketing permission for the customer, '1' or 'true' means the customer accepts newsletters
        if ($nostoOrder->getCustomer() instanceof NostoOrderBuyer) {
            $nostoOrder->getCustomer()->setMarketingPermission('1');
        }

    }
}
```