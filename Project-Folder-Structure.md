# Root
* backend _[Backend files (php)_  
    * data _[PHP classes which load or manage data]_
    * modules _[Different Modules which work indipendently]_
    * pages _[Static / Semi-Static HTML content files]_
    * model _[Classes for Database and other model objects]_
* frontend _[Frontend files (js,ts,css)]_
    * script _[js files]_
    * tscript _[typescript files]_
    * style _[css files]_
* test _[testing stuff]_
* index.php _[App startup]_

## Module Folder
A module is a folder in the _backend/modules_ folder. The module loader will include the _module.php_ file in this folder. 
A modul is loaded if you put ?view=<<modulename>> in the url.  