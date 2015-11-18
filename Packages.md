# Package Information

Every package must include a `package.json` file.

## `package.json` Format

{  
    "name":"",  
    "version":"",  
    "menu":{  
  
    },  
    "host-link":"",  
    "update-link":""  
}  

# Updates

Having an update function requires a specific naming practice.

To get the updates function to work, there must be a link provided for the update file.  This update file must be named `update` and must be a `json` file.  The file must only contain this: `{"version":""}`.  The "version" numbering system must be in a 3 number format `x.x.x`.