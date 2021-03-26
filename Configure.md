
# Configuration files <!-- omit in toc -->

These files sit inside `config/`

- [configuration.yml](#configurationyml)
- [tool.yaml](#toolyaml)
- [workflow.yaml](#workflowyaml)
- [expression.yaml](#expressionyaml)
- [schema.yaml](#schemayaml)
- [category.yaml](#categoryyaml)
- [ica.yaml](#icayaml)

## configuration.yml

This is the main configuration file.  

Has the following attributes:

* **catalogue_file_name**
  * Path to the output workflows catalogue
* **workflow dir**
  * Path to workflows
* **workflows**
  * Set as `!include workflow.yaml`
* **tool dir**
  * Path to tools
* **tools**
  * Set as `!include tool.yaml`
* **expression dir**
  * Path to expressions
* **expressions**
  * Set as `!include expression.yaml`
* **schema dir**
  * Path to schemas
  * Set as `!include schema.yaml`
* **ica**
  * Pointer / Include loader to ica.yml. Set as `!include ica.yaml`
* **user**
  * Set as `!include user.yaml`  # This file is ignored by .git and set with 'configure.yaml'
* **categories**
  * Set as `!include category.yaml`
  

## tool.yaml

This contains a [key-formatted][key-format] list of each workflow. 

This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions.  
Each workflow in here has the following attributes:

* tool id (this is the key)
* tool path
  * Path to cwl tool
  * Created with tool-init
* tool name
  * Name of the tool
  * Created with tool-init
* tool version name
  * Name of the tool version
  * Created with tool init
* md5sum
  * Created with `tool-init`, 
  * Updated with `tool-sync` or with `github-actions workflow-update`.
* categories
  - catogory list 
  

## workflow.yaml

This contains a [key-formatted][key-format] list of each workflow.  
This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions.  
Each workflow in here has the following attributes:

* workflow id (this is the key)
* workflow path
  * Path to cwl workflow
  * Created with workflow-init
* workflow name
  * Name of the workflow
  * Created with workflow-init
* workflow version name
  * Name of the workflow version
  * Created with workflow init
* md5sum
  * Created with `workflow-init`, updated with `workflow-sync` or with `github-actions workflow-update`.  
* categories
  - category list 

## expression.yaml

This contains a [key-formatted][key-format] list of each expression

This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions. 
Each workflow in here has the following attributes:

* expression id (this is the key)
* expression path
  * Path to cwl expression
  * Created with expression-init
* expression name
  * Name of the expression
  * Created with expression-init
* expression version name
  * Name of the expression
  * Created with expression-init
* md5sum
  * Created with `expression-init`, updated with `expression-sync` or with `github-actions expression-update`.  
  

## schema.yaml

This contains a [key-formatted][key-format] list of each schema

This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions. 
Each workflow in here has the following attributes:

* schema id (this is the key)
* schema path
  * Path to cwl schema
  * Created with schema-init
* schema name
  * Name of the schema
  * Created with schema-init
* schema version name
  * Name of the schema
  * Created with schema-init
* md5sum
  * Created with `schema-init`, updated with `schema-sync` or with `github-actions schema-update`.  
  

## category.yaml

Registered categories

* category name
  * Category description
  * image / emoji path


## ica.yaml

The ica.yaml contains the following attributes

> Note that each project does not have expressions or schemas as attributes.   
> This is as these cannot be registered or used on ICA.  

* projects
  > Sub-attributes are in key-format

  * `<project_name>`:
    * abbrev: `project abbreviaion` # Set in project-init
    * production: `<boolean>`  # Set in project-init
    * image_path: `/path/to/image`  # Set manually here
    * tools
      > Sub-attributes are in key-format

      * `<tool_name>`  # Matches `tool_name` attribute in `tool.yaml`
      * path: `/path/to/tool`  # Path to tool root
      * id: `ica workflow id (wfl...)`  # ICA workflow id
      * versions:
        > Sub-attributes are in key-format  
        > If this is a production project,  
        > this component is only created at GitHub actions time.   
        
        * name: `name of tool version`  # Set in tool init,
        * path: `tool version path`  # Set in tool init
        * run_instances:  # Instances of this tool version run
          * `wfr.run-id-1`
          * `wfr.run-id-2`
  
    * workflows
      > Sub-attributes are in key-format
      * `<workflow_name>`  # Matches `workflow_name` attribute in `workflow.yaml`
        * path: `/path/to/workflow`  # Path to workflow root
        * id: `ica workflow id (wfl...)`  # ICA workflow id
        * versions:
          > Sub-attributes are in key-format  
          > If this is a production project,    
          > this component is only created at GitHub actions time.
          
          * name: `name of workflow version`  # Set in workflow init,
          * path: `workflow version path`  # Set in workflow init
          * modification_time: `workflow modification time`  # Used by GitHub actions to determine if this workflow should be 'auto-updated'\
          * run_instances:  # Instances of this workflow version run
            * `wfr.run-id-1`
            * `wfr.run-id-2`


[key-format]: Contributions#key-format
