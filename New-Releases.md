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

When these things are done, follow the instructions in [[Package Extensions]]