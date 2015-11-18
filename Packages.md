# Package Information

Every package must include a `package.json` file.

## `package.json` Format

The package file should contain an assortment of items.

* Name `name`
    + _Description:_ This is the name of the website, the name entered here is the name that is shown throughout the website.
* Version `version`
    + _Description:_ The version is important for being able to have the auto-updater work.  For this to work properly is to follow [Semantic Versioning 2.0.0](http://semver.org/).  
* Menu `menu`
    + _Description:_ 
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
    + _Description:_ 

# Updates

Having an update function requires a specific naming practice.

To get the updates function to work, there must be a link provided for the update file.  This update file must be named `update` and must be a `json` file.  The file must only contain this: `{"version":""}`.  The "version" numbering system must be in a 3 number format `x.x.x`.