# Stories <!-- omit in toc -->

> This is a 'growing' collection of day-to-day use cases where cwl-ica and ica-ica-lazy can help
> Some experience of ica-ica-lazy and cwl-ica is expected by the reader in this section.  

- [Stories](#stories)
  - [Story 1: Debugging a rogue sample by tinkering parameters](#story-1-debugging-a-rogue-sample-by-tinkering-parameters)
    - [Background:](#background)
    - [Step 1: Determining the workflow ID.](#step-1-determining-the-workflow-id)
    - [Step 2: Migrating data over to the development project](#step-2-migrating-data-over-to-the-development-project)
    - [Step 3: Replicating the workflow](#step-3-replicating-the-workflow)
    - [Step 4: Updating our inputs](#step-4-updating-our-inputs)
    - [Step 5: Updating our engine parameters](#step-5-updating-our-engine-parameters)
    - [Step 6: Check parameters are sound](#step-6-check-parameters-are-sound)
    - [Step 6: Launch the workflow](#step-6-launch-the-workflow)

## Story 1: Debugging a rogue sample by tinkering parameters

### Background: 
You've been given the task of inspecting an output vcf that just doesn't quite look right,  
and have been tasked with re-running the variant calling workflow albeit with some alternative parameters.    
The input and output data sit in the `production` project which you have read-only access to, and you would like to
re-run the workflow in the `development` project (a linked project to `development_workflows`). 
The workflow name is `dragen-somatic-pipeline` and the version is `3.9.3`.  
The output data is in:  
`gds://production/analysis_data/SBJ01051/L2101235_L2101224/tumor_normal/2021-11-06__06-30-12/SBJ01051/`

### Step 1: Determining the workflow ID.

We can use the command `gds-blame` from [ica-ica-lazy][ica_ica_lazy] to determine the workflow id that created the output directory.  

```bash
ica-context-switcher --project-name production --scope read-only
gds-blame --gds-path gds://production/analysis_data/SBJ01051/L2101235_L2101224/tumor_normal/2021-11-06__06-30-12/SBJ01051/
```

From this we can confirm that workflow run id `wfr.1a4523f298d746249187ff1b5ace7b8f` was responsible for this output.

We can see the inputs to this workflow with the following command:

```bash
ica workflows runs get --output-format=json wfr.1a4523f298d746249187ff1b5ace7b8f | \
jq --raw-output '.input | fromjson'
```

To replicate this workflow we need to copy over the fastq data into the development project.

Let's go ahead and do that now! 

### Step 2: Migrating data over to the development project

We can use the command `gds-migrate` from [ica-ica-lazy][ica_ica_lazy] to copy the data over to the development project.  
Because we need to be in two-contexts at once here, gds-migrate will handle our tokens this time 
(we don't need to be in any particular context to launch this command).

:construction:
> The command below will copy all fastqs in this directory over to the development project. 
> Currently looking into regex support so that only certain files are copied over.   

```bash
gds-migrate \
  --src-project production \
  --src-path gds://production/primary_data/211104_A00130_0181_AHWC25DSX2/WGS_TsqNano/ \
  --dest-project development \
  --dest-path gds://development/debugging/211104_A00130_0181_AHWC25DSX2/WGS_TsqNano/input-fastqs/
```

You will see a task id (starting with `trn.`).  You can use the command below to determine if your task has completed.  

```bash
ica tasks runs get trn.... --output-format=json | \
jq --raw-output '.status'
```

### Step 3: Replicating the workflow

We can use the `create-workflow-submission-template` subcommand to mimic the inputs to the workflow run we found in step 1.  

```bash
cwl-ica create-workflow-submission-template \
  --workflow-path workflows/dragen-somatic-pipeline/3.9.3/dragen-somatic-pipeline__3.9.3.cwl \
  --prefix debug-sample-SBJ01051 \
  --project development_workflows \
  --launch-project development \
  --ica-workflow-run-instance-id wfr.1a4523f298d746249187ff1b5ace7b8f \
  --ignore-workflow-id-mismatch
```

This will create the output files:
* `debug-sample-SBJ01051.template.yaml`
* `debug-sample-SBJ01051.launch.sh`

Phoa, quite a lot to unpack there, let's break down the parameters a little:

* `workflow-path`: Path to the cwl workflow used in original run
* `prefix`: The prefix for the output files, also used as the name of the workflow run.  
* `project`: The project that the workflow we wish to launch is registered in
* `launch-project`: The linked-project to the 'project' parameter that we wish to launch the workflow from.  
* `ica-workflow-run-instance-id`: The workflow run id that has the parameters we wish to copy
* `ignore-workflow-id-mismatch`: Ignore differences between workflow id in 'ica-workflow-run-instance-id' parameter and workflow id in 'project'.
  * Needed for when the project we launched from is different to the project the template run instance is from (in this case production_workflows).  

### Step 4: Updating our inputs

> I would highly recommend using an IDE for this section

Let's go through and find-and-replace our gds-path inputs in `debug-sample-SBJ01051.template.yaml`:
  * Replace `gds://production/primary_data/211104_A00130_0181_AHWC25DSX2/WGS_TsqNano/`
  * With `gds://development/debugging/211104_A00130_0181_AHWC25DSX2/WGS_TsqNano/input-fastqs/`

Replace our reference tar ball:
  * Replace: `gds://production/reference-data/dragen_hash_tables/v8/hg38/altaware-cnv-anchored/hg38-v8-altaware-cnv-anchored.tar.gz`
  * With `gds://development/reference-data/dragen_hash_tables/v8/hg38/altaware-cnv-anchored/hg38-v8-altaware-cnv-anchored.tar.gz`

Tinker with any additional parameters (you may need to 'uncomment' some lines to do this).  

### Step 5: Updating our engine parameters

Let's set the `workDirectory` and `outputDirectory` engine parameters for this workflow.  

### Step 6: Check parameters are sound  

Let's go ahead and use the `ica-check-cwl-inputs` from [ica-ica-lazy][ica_ica_lazy] to make sure all 
of our input files exist and all input names are consistent with the workflow version registered on ICA.  

You will need to enter the development context first
```bash
ica-context-switcher --project-name 'development' --scope 'admin'
```

> You can find this code snippet inside debug-sample-SBJ01051.launch.sh 

```bash
# Convert yaml into json with yq
echo 'Converting debug-sample-SBJ01051.template.yaml to json' 1>&2
json_path=$(mktemp debug-sample-SBJ01051.template.XXX.json)
yq eval --output-format=json '.' debug-sample-SBJ01051.template.yaml > "$json_path"

# Validate workflow inputs against ICA workflow version
echo 'Validating workflow inputs against ICA workflow version definition (if ica-ica-lazy is installed)' 1>&2
if type "ica-check-cwl-inputs" >/dev/null 2>&1; then
    ica-check-cwl-inputs \
      --input-json "$json_path" \
      --ica-workflow-id "wfl.32e346cdbb854f6487e7594ec17a81f9" \
      --ica-workflow-version-name "3.9.3"
fi
```

### Step 6: Launch the workflow

Run the following command to launch the workflow:

```bash
bash debug-sample-SBJ01051.launch.sh
```

[ica_ica_lazy]: https://github.com/umccr/ica-ica-lazy
