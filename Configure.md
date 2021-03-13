
## Configuration files

These files sit inside `config/`

### configuration.yml

This is the main configuration file.  

Has the following attributes:

* **catalogue_file**
  * Path to the output workflows catalogue
* **workflow dir**
  * Path to workflows
* **tool dir**
  * Path to tools
* **ica**
  * Pointer / Include loader to ica.yml. Set as `!include ica.yaml`

### tool.yaml

This contains a [key-formmater][key-format] list of each workflow. 

This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions.  Each workflow in here has the following attributes:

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
  * Created with `workflow-init`, 
  * Updated with `workflow-sync` or with `github-actions workflow-update`.  

### workflow.yaml

This contains a [key-formatted][key-format] list of each workflow.  
This file is 'ica' agnostic and provides no information on the projects / ica workflow ids or versions.  Each workflow in here has the following attributes:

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

### ica.yaml

The ica.yaml contains the following attributes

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

          * name: `name of tool version`  # Set in tool init,
          * path: `tool version path`  # Set in tool init
          * run-instances:  # Instances of this tool version run
            * `wfr.run-id-1`
            * `wfr.run-id-2`


    * workflows
      > Sub-attributes are in key-format

      * `<workflow_name>`  # Matches `workflow_name` attribute in `workflow.yaml`
        * path: `/path/to/workflow`  # Path to workflow root
        * id: `ica workflow id (wfl...)`  # ICA workflow id
        * versions:
          > Sub-attributes are in key-format

          * name: `name of workflow version`  # Set in workflow init,
          * path: `workflow version path`  # Set in workflow init
          * modification_time: `workflow modification time`  # Used by GitHub actions to determine if this workflow should be 'auto-updated'
          * run-instances:  # Instances of this workflow version run
            * `wfr.run-id-1`
            * `wfr.run-id-2`


[key-format]: Contributions#key-format
