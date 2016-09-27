When doing new releases of the module, you need to check the following:

1. The version number
    * Always change the version number when doing a new release
    * The version numbering follows the semantic versioning standard (http://semver.org/)
    * The version number is located in the main module file and the config.xml file, both in the modules root directory 
    * Always create an entry in the CHANGELOG.md file for each new version
2. Update scripts
    * If the changes to the module require database changes, new custom hooks, structural or content, then an update script must be created
    * PrestaShop uses this script to do necessary changes when updating between versions
    * Place the script in `upgrade/upgrade-x.x.x.php` where x.x.x corresponds to the new version number

In order to publish the new release to PrestaShop addons, you need to create a pull-request to the `PrestaShop/nostotagging` repository, which this repository is a fork of. Always create the pull-request from Nosto:master => PrestaShop:master. PrestaShop will then review the release and publish it within a day or two. Remember to give a good explanation of the things that have changed in the pull-request comment field. It will help PrestaShop when reviewing.

### Packaging the module
Packaging the module is done with [Phing](https://www.phing.info/). You will get Phing automatically when running composer without excluding the dev depencies. In other words, just run `composer install` in the root directory. The only parameters you must give to phing command are the version of the plug-in and the path to global composer (where PHP Code sniffer can be found). Please note that you must have [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) and [PHP Mess Detector](https://phpmd.org/) installed and available for Phing.  

After phing is installed via composer, you must run

```bash
./libs/bin/phing -verbose -Dversion=X.Y.X -DcomposerDir=/path/to/composer
```

For example for version 2.7.1 the command would be 
```bash
./libs/bin/phing -verbose -Dversion=2.7.1 -DcomposerDir=/home/nostodev/.composer
```

After successfully running the phing you will find a ready to install package from `$root_dir/build/package` 