When doing new releases of the module, you need to check the following:

1. The version number
    * Always change the version number when doing a new release
    * The version numbering follows the semantic versioning standard (http://semver.org/)
    * The version number is located in the main module file and the config.xml file, both in the modules root directory 
    * Always create an entry in the CHANGELOG.md file for each new version
2. Update scripts
    * If the changes to the module require database changes, structural or content, then an update script must be created
    * PrestaShop uses this script to do necessary changes when updating between versions
    * Place the script in `upgrade/upgrade-x.x.x.php` where x.x.x corresponds to the new version number
3. Double check the Nosto SDK
    * If you updated the SDK submodule, then you need to make sure it is pointing to the latest commit on the master branch. PrestaShop's release procedure does not work if it point's to any other commit, it **HAS TO BE** the latest master commit.

In order to publish the new release to PrestaShop addons, you need to create a pull-request to the `PrestaShop/nostotagging` repository, which this repository is a fork of. Always create the pull-request from Nosto:master => PrestaShop:master. PrestaShop will then review the release and publish it within a day or two. Remember to give a good explanation of the things that have changed in the pull-request comment field. It will help PrestaShop when reviewing.