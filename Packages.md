# Package Information

Every package must include a `package.json` file.

## `package.json` Format

The package file should contain an assortment of items.

* Name `name`
    + This should be the name of the package being deployed.  The name entered here will be displayed throughout the website.
* Version `version`
    + The version number is necessary to have the package updater work properly.  It is standard practice to follow [Semantic Versioning 2.0.0](http://semver.org/).
* Menu `menu`
    + This section allows you to add items to the menu in the admin panel.
    + Top `top`
        - _Description:_ 
    + Main `main`
        - _Description:_ 
    + Tools `tools`
        - _Description:_ 
    + Options `options`
        - _Description:_ 
    + Site `site`
        - _Description:_ 
* Host Link `host-link`
    + _Description:_ 
* Update Link `update-link`
    + Here you must put the location of the update server.  Include the website and the directory, we will look for `update.json` inside of the directory.

## Updates

If you would like to have an automatic update function added to your package, you must have an `update.json` file stating the latest fully released version.  We do not allow beta packages at this time.

In the `package.json` file, provided with the package, there must be a link that points to the update file.

This update file must be named `update` and must be a `json` file.  

The file must only contain the version number and any change notes that you would like to include.  The "version" numbering system must be in a 3 number format `x.x.x`.