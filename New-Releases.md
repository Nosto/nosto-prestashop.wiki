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
In order to create a module package that can be uploaded to Prestashop installation you must zip all of the source files. The zip package must NOT contain any additional files or directories such as .git, .DS_STORE, etc. You can use following command to create the zip package

```zip -r "vX.X.X-Nosto - Personalization for PrestaShop.zip" nostotagging  -x *.DS_Store -x __MACOSX -x */\.* -x *tests/* -x *composer* -x *package.json* -x *codeception.yml* -x *Gruntfile.js* -x *.git* -x *.idea*```   

The above command assumes you have your source files under "nostotagging" folder. Replace the "X.X.X" in package name with applicable version.