# Typescript in CWL <!-- omit in toc -->

CWL supports JavaScript expressions, so why not write them in TypeScript? 

- [Why TypeScript](#why-typescript)
- [Repo Setup](#repo-setup)
  - [Using the rabix-cwl-ts repo as a submodule.](#using-the-rabix-cwl-ts-repo-as-a-submodule)
  - [Cloning cwl-ica to your local directory](#cloning-cwl-ica-to-your-local-directory)
- [TypeScript installation](#typescript-installation)
  - [Installation verification](#installation-verification)
- [Exercise 1: Create a CWL expression 'get bam file from directory' using TypeScript](#exercise-1-create-a-cwl-expression-get-bam-file-from-directory-using-typescript)
  - [Aims](#aims)
    - [Create the CWL Expression template](#create-the-cwl-expression-template)
      - [Empty Expression Contents](#empty-expression-contents)
    - [Setting the inputs](#setting-the-inputs)
    - [Setting the outputs](#setting-the-outputs)
    - [Set the expression](#set-the-expression)
  - [Initialising the TypeScript directory](#initialising-the-typescript-directory)
  - [Creating the TypeScript file](#creating-the-typescript-file)
    - [Typescript imports](#typescript-imports)
    - [Initialise the function](#initialise-the-function)
    - [Initialise the variables and check the inputs](#initialise-the-variables-and-check-the-inputs)
    - [Find the bam file in the listing](#find-the-bam-file-in-the-listing)
    - [Finding the secondary file](#finding-the-secondary-file)
    - [Check we have found both objects](#check-we-have-found-both-objects)
    - [Assign secondary files and return](#assign-secondary-files-and-return)
    - [Final output](#final-output)
    - [Advanced - Find the bam file recursively](#advanced---find-the-bam-file-recursively)
  - [Compile the typescript](#compile-the-typescript)
  - [Setting up the tests framework for our functions](#setting-up-the-tests-framework-for-our-functions)
    - [Install the testing software](#install-the-testing-software)
    - [Initialise the ts-jest configuration file](#initialise-the-ts-jest-configuration-file)
    - [Create the package.json file](#create-the-packagejson-file)
  - [Build the test suite](#build-the-test-suite)
    - [Setting our inputs for our test file](#setting-our-inputs-for-our-test-file)
    - [Add in the expected outputs](#add-in-the-expected-outputs)
    - [Add in the tests](#add-in-the-tests)
  - [Running our tests](#running-our-tests)
    - [Checking test coverage](#checking-test-coverage)
- [Converting to CWL-compatible JavaScript (.cwljs)](#converting-to-cwl-compatible-javascript-cwljs)
- [Import our CWLJS into the CWL expression](#import-our-cwljs-into-the-cwl-expression)
- [Deep listing updates](#deep-listing-updates)
- [Test in cwl](#test-in-cwl)

## Why TypeScript

[TypeScript][typescript] is like JavaScript but with type support. 

TypeScript is well support with a large community making it an easy language to learn, and find the right answers
to your problems. 

TypeScript can "transpile" to ES5.1 which guarantees CWL compatability. 

Using an IDE such as [VSCode][vscode] or [Webstorm][webstorm] can ensure that code errors are picked up quickly at
create and compilation time, rather than at run time.

We can also use the CWL TypeScript model from the [rabix cwl-ts repo][rabix_cwl_ts_repo] to help us write expressions using CWL Objects.

## Repo Setup

### Using the rabix-cwl-ts repo as a submodule.

For [cwl-ica][cwl_ica], I have added rabix cwl-ts as a submodule with the following commands:
* *git submodule add -b master --name rabix-cwl-ts https://github.com/rabix/cwl-ts rabix-cwl-ts*
* *git add rabix-cwl-ts*
* *git commit -m "Added rabix as a submodule"*

If you would like to use the rabix-cwl-ts repo for your CWL expressions in your repo, you should run something similar.

### Cloning cwl-ica to your local directory

Make sure you use the `--recursive` parameter when running `git clone`.  

If you already have `cwl-ica` cloned locally, you may need to run the following code:  

```bash
git pull
git submodule init
git submodule update
git submodule status
```

## TypeScript installation

To install TypeScript you must first install [npm][npm_install].  

Once npm is installed use the following command to install TypeScript

To install globally you may need to use sudo permissions

```bash
npm install --global typescript --save-dev
```

### Installation verification

Verfiy npm installation

```bash
$ type npm
npm is hashed (/usr/bin/npm)
```

Check global prefix (this will indicate where TypeScript will be installed)

```bash
$ npm prefix --global
/usr
```

Check TypeScript installation (_tsc_ stands for TypeScript Compiler)

```bash
type tsc
```


## Exercise 1: Create a CWL expression 'get bam file from directory' using TypeScript

> The full output of this exercise can be seen at `expressions/get-bam-file-from-directory/1.0.1`

### Aims
* Create a CWL expression that can collect a bam file from a directory given a directory and the name of the bam file. 
* The JavaScript logic should be written in TypeScript and then transpiled into ES5 JavaScript
* The JavaScript logic will then be imported into the CWL Expression using the `$import` syntax. 

#### Create the CWL Expression template

> If you don't have the cwl-ica software simply create a file with the contents shown below 

```bash
cwl-ica create-expression-from-template \
  --expression-name get-bam-file-from-directory \
  --expression-version 1.0.2 \
  --username "${CWL_ICA_DEFAULT_USER}"
```

This should yield a file at _expressions/get-bam-file-from-directory/1.0.2_ with the following contents:

##### Empty Expression Contents
<details>

<summary>Click to expand!</summary>

```yaml
cwlVersion: v1.1
class: ExpressionTool

# Extensions
$namespaces:
    s: https://schema.org/
    ilmn-tes: http://platform.illumina.com/rdf/ica/
$schemas:
  - https://schema.org/version/latest/schemaorg-current-http.rdf

# Metadata
s:author:
    class: s:Person
    s:name: __INSERT_USER_NAME_HERE__
    s:email: __INSERT_EMAIL_ADDRESS_HERE__
    s:identifier: __INSERT_ORCID_IDENTIFIER_HERE__

# ID/Docs
id: get-bam-file-from-directory--1.0.2
label: get-bam-file-from-directory v(1.0.2)
doc: |
    Documentation for get-bam-file-from-directory v1.0.2

inputs: []

outputs: []

expression: "$\n{\n/*\nInsert Expression here\n*/\n}\n"
```

</details>

#### Setting the inputs

Let's set the inputs of the CWL Expression to the following:

```yaml
inputs:
  input_dir:
    label: input dir
    doc: |
      Input directory with the bam file present
    type: Directory
  bam_nameroot:
    label: bam nameroot
    doc: |
      nameroot of the bam file
    type: string
```

#### Setting the outputs

Let's set the outputs of the CWL Expression to the following:

```yaml
outputs:
  bam_file:
    label: bam file
    doc: |
      The bam file output with the .bai attribute
    type: File
    secondaryFiles:
      - pattern: ".bai"
        required: true
```

#### Set the expression

And let's set the expression component to the following

```yaml
expression: >-
  ${
    return {"bam_file": get_bam_file_from_directory(inputs.input_dir, inputs.bam_nameroot)};
  }
```

We will then write the function _get_bam_file_from_directory_ in the next steps in TypeScript.  

### Initialising the TypeScript directory

Head to the directory containing the CWL expression we've just added in the previous step.   
 
This step aims 

* Initialise the tsconfig file (and edit the compiler options)
* Ensure node types are installed

```bash
mkdir typescript-expressions
cd typescript-expressions
tsc --init
```

This should have created a file _tsconfig.json_ under the directory _typescript-expressions_.  

Open the file and make sure the following compiler options are :
* _target_ -> _es5_  
* _module_ -> _commonjs_  
* _strict_ -> _true_  

### Creating the TypeScript file

> Note, please don't copy / paste, please type this out in your IDE and watch the hints / magic unfold

Create a blank file in the _typescript-expressions_ subdirectory called _get-bam-file-from-directory.ts_

#### Typescript imports
 
Import File and Directory from the rabix cwl-ts git submodule

```typescript
import {
    File, Directory
} from "../../../../rabix-cwl-ts/src/mappings/v1.0"
```

#### Initialise the function

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    
}
```

#### Initialise the variables and check the inputs

We want to make sure that the input directory is actually a directory! 
The directory's listing attribute should be defined and not null

We also want to make sure that the bam nameroot is defined.  

We then collect the listing as a variable asserting that it's a list of type File and Directory

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    /*
    Initialise the output file object
    */
    let output_bam_obj: File | null = null
    let output_bam_index_obj: File | null = null
    
    /*
    Check input_dir is a directory and has a listing
    */
    if (input_dir.class === undefined || input_dir.class !== "Directory"){
        throw new Error("Could not confirm that the first argument was a directory")
    }
    if (input_dir.listing === undefined || input_dir.listing === null){
        throw new Error(`Could not collect listing from directory "${input_dir.basename}"`)
    }
    
    /*
    Check that the bam_nameroot input is defined
    */
    if (bam_nameroot === undefined || bam_nameroot === null){
        throw new Error("Did not receive a name of a bam file")
    }
    
    /*
    Collect listing as a variable
    */
    const input_listing: (Directory | File)[] = input_dir.listing
    
}
```

#### Find the bam file in the listing

Let's iterate over the listing and collect the bam file based on name matching 

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    // Initialise and checks...
    /*
    Iterate through the file listing
    */
    for (const listing_item of input_listing) {
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam"){
            /*
            Got the bam file
            */
            output_bam_obj = listing_item
            break
        }
        if (listing_item.class == "Directory" && recursive){
            try {
                // Consider that the bam file might not be in this subdirectory and that is okay
                output_bam_obj = get_bam_file_from_directory(listing_item, bam_nameroot, recursive)
            } catch (error){
                // Dont need to report an error though, just continue
            }
        }
    }
}
```

#### Finding the secondary file

Let's iterate over the listing item again and aim to find the secondary file for this bam file

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    // Initialise, checks, and first listing loops ...
    /*
    Iterate through the listing again and look for the secondary file
    */
    for (const listing_item of input_listing){
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam.bai"){
            /*
            Got the bam index file
            */
            output_bam_index_obj = listing_item
            break
        }
    }
}
```

#### Check we have found both objects

We throw errors if we couldn't find either the bam file or the bam index

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    // Initialise, checks, and both listing loops
    /*
    Ensure we found the bam object
    */
    if (output_bam_obj === null){
        throw new Error(`Could not find bam file in the directory ${input_dir.basename}`)
    }
    
    /*
    Ensure we found the bam index object
    */
    if (output_bam_index_obj === null) {
        throw new Error(`Could not find secondary file in the directory ${input_dir.basename}`)
    }
}
```

#### Assign secondary files and return

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    // Initialise, checks, and both listing loops and output checks
    /*
    Assign bam index as a secondary file of the output bam object
    */
    output_bam_obj.secondaryFiles = [
        output_bam_index_obj
    ]

    return output_bam_obj
}
```

#### Final output

<details>
<summary>Click to expand!</summary>

```typescript
import {
    File, Directory
} from "../../../../rabix-cwl-ts/src/mappings/v1.0"

export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string): File {
    /*
    Initialise the output file object
    */
    let output_bam_obj: File | null = null
    let output_bam_index_obj: File | null = null

    /*
    Check input_dir is a directory and has a listing
    */
    if (input_dir.class === undefined || input_dir.class !== "Directory"){
        throw new Error("Could not confirm that the first argument was a directory")
    }
    if (input_dir.listing === undefined || input_dir.listing === null){
        throw new Error(`Could not collect listing from directory "${input_dir.basename}"`)
    }

    /*
    Check that the bam_nameroot input is defined
    */
    if (bam_nameroot === undefined || bam_nameroot === null){
        throw new Error("Did not receive a name of a bam file")
    }

    /*
    Collect listing as a variable
    */
    const input_listing: (Directory | File)[] = input_dir.listing

    /*
    Iterate through the file listing
    */
    for (const listing_item of input_listing) {
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam"){
            /*
            Got the bam file
            */
            output_bam_obj = listing_item
            break
        }
    }

    /*
    Iterate through the listing again and look for the secondary file
    */
    for (const listing_item of input_listing){
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam.bai"){
            /*
            Got the bam index file
            */
            output_bam_index_obj = listing_item
            break
        }
    }

    /*
    Ensure we found the bam object
    */
    if (output_bam_obj === null){
        throw new Error(`Could not find bam file in the directory ${input_dir.basename}`)
    }

    /*
    Check the secondary file has been defined
    */
    if (output_bam_index_obj === null) {
        throw new Error(`Could not find secondary file in the directory ${input_dir.basename}`)
    }

    /*
    Assign bam index as a secondary file of the output bam object
    */
    output_bam_obj.secondaryFiles = [
            output_bam_index_obj
    ]
    
    return output_bam_obj
}
```

</details>


#### Advanced - Find the bam file recursively

The script we've just created will only look in the top directory of the listing, 
can we call this script recursively as to find the bam file in a subdirectory instead?

Let's add a third parameter to the function called recursive and set it to false by default

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string, recursive: boolean=false): File {
    // Logic
}
```

Then we'll add a clause to the first listing, where if the listing item is a directory, we call the function
on that directory as an input.  

```typescript
export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string, recursive: boolean=false): File {
    // Initialise, checks,
    for (const listing_item of input_listing) {
        // if condition for finding file by basename
        if (listing_item.class == "Directory" && recursive) {
            try {
                // Consider that the bam file might not be in this subdirectory and that is okay
                output_bam_obj = get_bam_file_from_directory(listing_item, bam_nameroot, recursive)
            } catch (error) {
                // Dont need to report an error though, just continue
            }
            if (output_bam_obj !== null) {
                break
            }
        }
    }
    // Output checks and return statement
}
```

The final product should look like so

<details>

<summary>Click to expand!</summary>

```typescript
import {
    File, Directory
} from "../../../../rabix-cwl-ts/src/mappings/v1.0"

export function get_bam_file_from_directory(input_dir: Directory, bam_nameroot: string, recursive: boolean=false): File {
    /*
    Initialise the output file object
    */
    let output_bam_obj: File | null = null
    let output_bam_index_obj: File | null = null

    /*
    Check input_dir is a directory and has a listing
    */
    if (input_dir.class === undefined || input_dir.class !== "Directory"){
        throw new Error("Could not confirm that the first argument was a directory")
    }
    if (input_dir.listing === undefined || input_dir.listing === null){
        throw new Error(`Could not collect listing from directory "${input_dir.basename}"`)
    }

    /*
    Check that the bam_nameroot input is defined
    */
    if (bam_nameroot === undefined || bam_nameroot === null){
        throw new Error("Did not receive a name of a bam file")
    }

    /*
    Collect listing as a variable
    */
    const input_listing: (Directory | File)[] = input_dir.listing

    /*
    Iterate through the file listing
    */
    for (const listing_item of input_listing) {
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam"){
            /*
            Got the bam file
            */
            output_bam_obj = listing_item
            break
        }
        if (listing_item.class == "Directory" && recursive){
            try {
                // Consider that the bam file might not be in this subdirectory and that is okay
                output_bam_obj = get_bam_file_from_directory(listing_item, bam_nameroot, recursive)
            } catch (error){
                // Dont need to report an error though, just continue
            }
            if (output_bam_obj !== null){
                break
            }
        }
    }

    /*
    Iterate through the listing again and look for the secondary file
    */
    for (const listing_item of input_listing){
        if (listing_item.class == "File" && listing_item.basename == bam_nameroot + ".bam.bai"){
            /*
            Got the bam index file
            */
            output_bam_index_obj = listing_item
            break
        }
    }

    /*
    Ensure we found the bam object
    */
    if (output_bam_obj === null){
        throw new Error(`Could not find bam file in the directory ${input_dir.basename}`)
    }

    /*
    Check the secondary file has been defined
    */
    if (output_bam_index_obj === null) {
        throw new Error(`Could not find secondary file in the directory ${input_dir.basename}`)
    }

    /*
    Assign bam index as a secondary file of the output bam object
    */
    output_bam_obj.secondaryFiles = [
            output_bam_index_obj
    ]

    return output_bam_obj
}
```

</details>

### Compile the typescript

We can use the tsc function to compile our code to JavaScript

```bash
tsc get_bam_file_from_directory.ts
```

This should create a file called _get_bam_file_from_directory.js_.  

Note all of our typing is gone, our _const_ and _let_ declarations have all been converted to _var_.  
The TypeScript for loops have also been converted to simpler iterables.  
Our backtick string   

### Setting up the tests framework for our functions

Before we import into CWL, let's ensure that our scripts actually do what we ask of them.  

#### Install the testing software

Create a directory called tests
```bash
mkdir tests
```

Install the [ts-jest][ts_jest] software package.

Also install the jest types package

```bash
npm install ts-jest
npm install --save-dev @types/jest
```

#### Initialise the ts-jest configuration file

Let's initalise the ts-jest configuration, this will create the file _jest.config.js_

```bash
npx ts-jest config:init
```

#### Create the package.json file

Create the file _package.json_ with the following contents

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

### Build the test suite

> Note: Please don't copy and paste, just watch the magic happen as you type!

Inside the _tests_ folder create a file called _get_bam_file_from_directory.test.ts_.   

The _.test.ts_ suffix is important for jest to know which files to read.  

Initialise the test file with the following contents

```typescript
import { Directory } from "../../../../../rabix-cwl-ts/src/mappings/v1.0"
import { File } from "../../../../../rabix-cwl-ts/src/mappings/v1.0"
import {
    get_bam_file_from_directory
} from "../get_bam_file_from_directory";
```

#### Setting our inputs for our test file

Add the following variables to our tests file.  

We are emulating the input_dir for a CWL directory here.

<details>

<summary>Click to expand!</summary>

```typescript
// imports

// Test the get bam file from directory
const INPUT_BAM_FILE_NAMEROOT = "footest"
const INPUT_BAM_FILE_NAMEEXT = ".bam"
const INPUT_BAM_FILE_BASENAME = INPUT_BAM_FILE_NAMEROOT + INPUT_BAM_FILE_NAMEEXT
const INPUT_OUTPUT_DIRECTORY_LOCATION = "outputs/output-directory"

// When in the top directory
const INPUT_SHALLOW_LISTING: Directory = {
    class: "Directory",
    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}`,
    listing: [
        {
            class: "File",
            basename: "index.html",
            nameroot: "index",
            nameext: ".html",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/index.html`
        },
        {
            class: "File",
            basename: INPUT_BAM_FILE_BASENAME,
            nameroot: INPUT_BAM_FILE_NAMEROOT,
            nameext: INPUT_BAM_FILE_NAMEEXT,
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_BAM_FILE_BASENAME}`
        },
        {
            class: "File",
            basename: `${INPUT_BAM_FILE_BASENAME}.bai`,
            nameroot: INPUT_BAM_FILE_BASENAME,
            nameext: ".bai",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_BAM_FILE_BASENAME}.bai`
        },
        {
            class: "File",
            basename: "logs.txt",
            nameroot: "logs",
            nameext: ".txt",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/logs.txt`
        }
    ]
}

// When in a nested directory directory
const INPUT_NESTED_DIRECTORY_NAME = "nested-directory";
const INPUT_DEEP_LISTING: Directory = {
    class: "Directory",
    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}`,
    listing: [
        {
            class: "File",
            basename: "index.html",
            nameroot: "index",
            nameext: ".html",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/index.html`
        },
        {
            class: "Directory",
            basename: "nested-directory",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}`,
            listing: [
                {
                    class: "File",
                    basename: INPUT_BAM_FILE_BASENAME,
                    nameroot: INPUT_BAM_FILE_NAMEROOT,
                    nameext: INPUT_BAM_FILE_NAMEEXT,
                    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}/${INPUT_BAM_FILE_BASENAME}`
                },
                {
                    class: "File",
                    basename: `${INPUT_BAM_FILE_BASENAME}.bai`,
                    nameroot: INPUT_BAM_FILE_BASENAME,
                    nameext: ".bai",
                    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}/${INPUT_BAM_FILE_BASENAME}.bai`
                },
                {
                    class: "File",
                    basename: "logs.txt",
                    nameroot: "logs",
                    nameext: ".txt",
                    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}/logs.txt`
                }
            ]
        }
    ]
}
```
</details>

#### Add in the expected outputs

We expect a CWL File object as an output.  

We define that accordingly

<details>

<summary>Click to expand!</summary>

```typescript

const EXPECTED_SHALLOW_LISTING_OUTPUT_BAM_FILE: File = {
    class: "File",
    basename: INPUT_BAM_FILE_BASENAME,
    nameroot: INPUT_BAM_FILE_NAMEROOT,
    nameext: INPUT_BAM_FILE_NAMEEXT,
    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_BAM_FILE_BASENAME}`,
    secondaryFiles: [
        {
            class: "File",
            basename: `${INPUT_BAM_FILE_BASENAME}.bai`,
            nameroot: INPUT_BAM_FILE_BASENAME,
            nameext: ".bai",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_BAM_FILE_BASENAME}.bai`
        }
    ]
}

const EXPECTED_DEEP_LISTING_OUTPUT_BAM_FILE: File = {
    class: "File",
    basename: INPUT_BAM_FILE_BASENAME,
    nameroot: INPUT_BAM_FILE_NAMEROOT,
    nameext: INPUT_BAM_FILE_NAMEEXT,
    location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}/${INPUT_BAM_FILE_BASENAME}`,
    secondaryFiles: [
        {
            class: "File",
            basename: `${INPUT_BAM_FILE_BASENAME}.bai`,
            nameroot: INPUT_BAM_FILE_BASENAME,
            nameext: ".bai",
            location: `${INPUT_OUTPUT_DIRECTORY_LOCATION}/${INPUT_NESTED_DIRECTORY_NAME}/${INPUT_BAM_FILE_BASENAME}.bai`
        }
    ]
}
```

</details>

#### Add in the tests

We use the _describe_ and tests functions here to ensure the expected output objects equal the obtained objects
after running the inputs through the get_bam_file_from_directory function.

Head to the [ts-jest][ts_jest] docs to learn what other comparisons can be done

```typescript
describe('Test Shallow Directory Listing', function () {
    // Get script path
    test("Test the get bam file from directory function non-recursively", () => {
        expect(
            get_bam_file_from_directory(INPUT_SHALLOW_LISTING, INPUT_BAM_FILE_NAMEROOT)
        ).toMatchObject(EXPECTED_SHALLOW_LISTING_OUTPUT_BAM_FILE)
    })
});

describe('Test Deep Directory Listing', function () {
    // Get script path
    test("Test the deep listing function", () => {
        expect(
            get_bam_file_from_directory(INPUT_DEEP_LISTING, INPUT_BAM_FILE_NAMEROOT, true)
        ).toMatchObject(EXPECTED_DEEP_LISTING_OUTPUT_BAM_FILE)
    })
});
```

### Running our tests

> Note that the tests run against the compiled javascript file, NOT the typescript file.
> So when debugging your function please make sure you transpile with the tsc command after making changes.

Your _typescript-expressions_ directory should now look like this:

```
[ 512]  ./
├── [ 512]  node_modules/
│   └── [5.2K] ...
├── [ 512]  tests/
│   └── [5.2K]  get_bam_file_from_directory.test.ts*
├── [3.0K]  get_bam_file_from_directory.js*
├── [2.7K]  get_bam_file_from_directory.ts*
├── [ 134]  jest.config.js*
├── [ 302]  package.json*
└── [ 11K]  tsconfig.json*
```

Run the following command to run the test suite

```bash
npm test
```

#### Checking test coverage

How much of our function did we actually test? 

We can use the `--coverage` parameter from _jest_ to learn more

```bash
npx jest --coverage
```

## Converting to CWL-compatible JavaScript (.cwljs)

The output from TypeScript cannot be imported into CWL just yet, otherwise CWL will complain.  

We have to do a couple of magical touch ups with sed before proceeding.

> MacOS users may need to use gsed for the following command

```bash
sed \
  --regexp-extended \
  --expression '
  1d;
  /^exports\.*/d;
  s%//(.*)%/* \1 */%;
  s%:\ %:%g;
  ' get_bam_file_from_directory.js > get_bam_file_from_directory.cwljs
```

Let's go through each of the components separately. 

* `1d` removes the line _use strict;_
* `/^exports\.*/d;` removes all exports lines i.e _exports.__esModule = true;_
* `s%//(.*)%/* \1 */%;` converts single line comments (that use the _//_ syntax) to _/*comment*/_ syntax
* `s%:\ %:%g;` converts ": " to ":" since CWL will otherwise interpret ": " as a yaml key  

## Import our CWLJS into the CWL expression

Under the _requirements.InlineJavascriptRequirement_ we import the JavaScript code

```yaml
requirements:
  InlineJavascriptRequirement:
    expressionLib:
      - $import: ./typescript-expressions/get_bam_file_from_directory.cwljs
```

## Deep listing updates

We add in the deep listing requirement if we wish to run our expression recursively
```yaml

requirements:
  # InlineJavaScriptRequirement...
  LoadListingRequirement:
    loadListing: deep_listing
```

We must also update the expression such that the recursive parameter is set to `true`

```yaml
expression: >-
  ${
    return {"bam_file": get_bam_file_from_directory(inputs.input_dir, inputs.bam_nameroot, true)};
  }
```

## Test in cwl

Let's create a test directory

```bash
mkdir inputs-test
touch inputs-test/foo.bam
touch inputs-test/foo.bam.bai
```

Run the cwl expression

```bash
cwltool get-bam_file-from-directory__1.0.2.cwl --input-dir inputs-test --bam_nameroot foo
```


[cwl_ica]: https://github.com/umccr/cwl-ica
[typescript]: https://www.typescriptlang.org
[vscode]: https://code.visualstudio.com
[webstorm]: https://www.jetbrains.com/webstorm
[rabix_cwl_ts_repo]: https://github.com/rabix/cwl-ts
[npm_install]: https://www.npmjs.com/package/npm
[ts_jest]: https://kulshekhar.github.io/ts-jest/docs/