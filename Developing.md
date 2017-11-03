It's recommended to install the module from the repository when developing, please read the [install section](https://github.com/Nosto/nostotagging/wiki/Installing#repository).

When developing or testing the module it may be useful to connect it to your local Nosto environment  or the the staging environment instead of the live one. This can be done by modying a "Dot Env" (.env) file in the Nosto SDK that the module uses. After having installed the module in PrestaShop, copy `PRESTASHOP/modules/nostotagging/libs/nosto/php-sdk/.env.example` to `PRESTASHOP/modules/nostotagging/libs/nosto/php-sdk/.env` and modify the parameters.

* `NOSTO_SERVER_URL` is the Nosto url used in the store front 
* `NOSTO_API_BASE_URL` is the base url for all API calls to Nosto
* `NOSTO_OAUTH_BASE_URL` is the base url for connecting Nosto accounts through OAuth
* `NOSTO_WEB_HOOK_BASE_URL` is the base url for Nosto web hooks
* `NOSTO_IFRAME_ORIGIN_REGEXP` is a regexp for validating window.postMessage() event origin dispatched by the account configuration iframe (not in use in this module)

The sample `.env` file can viewed at https://github.com/Nosto/php-sdk/blob/master/.env.example

Note that you can only have one .env file at a time, and if you wish to switch between environments you can copy them into `.env.[environment]` files. This way you can switch the environment by replacing the .env with the correct .env.[environment] file.

## Running PHP Code Sniffer
In order to meet Prestashop's module validation rules, you must run the PHP Code Sniffer and no errors or warnings can be found. The repo has a custom rules defined in `ruleset.xml`. You must define the `ruleset.xml`as the standard when running phpcs. In case you don't have phpcs installed, you can get it from here: https://github.com/squizlabs/PHP_CodeSniffer    

Once installed go to the root directory and run 
```bash
phpcs --standard=ruleset.xml -v .
```   

## Development on prestashop 1.7
Run "composer install --no-dev" to install dependencies excluding development required dependencies