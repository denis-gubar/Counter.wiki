# Overview
Counter is a C# command line utility which provides convenient interface for .Net regular expression replacements.

## Usage

`counter <Input File> <Output File> <Pattern XML> [single|mask]`

Default values are: `input.txt`, `output.txt`, `pattern.xml`, `single`

### 1. Single mode
The 4th command line parameter can be omitted or set to `single`
`<Input File>` must refer to single input file
`<Output File>` must refer to single output file or `console`

### 2. Mask mode
The 4th command line parameter must be set to `mask`
The value of the 2nd parameter will be used as path to source files. Standard Windows file masks are supported. Example: `*.sql`
The value of the 3rd parameter will be ignored

For each input file dedicated thread will be created and replacement result will be written back to file

### 3. Pattern XML format
`<patterns>` must be the root node for the file:

     <patterns>
        <pattern>
          ...
        </pattern>
      ...
     </patterns>

Each `<pattern>` node contains either:
1. `search`/`replaceTo`/`sinlgeLine` nodes like

`<search><Search Expression></search>`
`<replaceTo><Replace Expression></replaceTo>`
`<singleLine><True|False></singleLine>`

`singleLine` element manages to stop on each end line or treat whole file as one string

2.  `filter` mode like

`<search><Search Expression></search>`
`<singleLine>filter</singleLine>`

only lines matched by `Search Expression` will be left in output file

3. Special naming group

If `replaceTo` contains capturing group with name like `${counter_<name>}` additional special step will be performed:

each occurence of specific `name` (`$counter_<name>`) in output will produce ascending sequences started from 1 (each `name` has separate sequence)