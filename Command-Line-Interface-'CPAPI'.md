# Getting Started
```npm install -g ericnewton76/cp-accessapi-nodejs```

# Quick Summary of Commands
- List
```
  Usage: cli-list [options] <assetPath>

  Options:

    -h, --help       output usage information
    --config <file>  a config file to use. defaults to using ./accessapi-config.json
    -i,--instance    instance (required if multiple instances defined in the config file)
    --rawJson        output as raw json
    -f,--formatter   use a specific formatter.  valid options are [rawjson|dosdir|default]
```
- Update
```
  Usage: cli-update [options] <assetPath> [inputFile]

  Options:

    -h, --help       output usage information
    --config <file>  a config file to use. defaults to using ./accessapi-config.json
    -i,--instance    instance (required if multiple instances defined in the config file)
    --stdin          read input from stdin
    --as             set type of asset to be one of: developercs (updates body field) or binary (updates binary data). others defined later. this option used with file input or --stdin
    --field <field>  update using a specific field name, use when updating from a file or stdin without json
    --runPostInput   run post input plugin for the asset's template
    --runPostSave    run post save plugin on the asset's template
```
- Route
```
 Usage: cli-route [options] <assetPath> [workflowStatus]

 Options:

   -h, --help       output usage information
   --config <file>  a config file to use. defaults to using ./accessapi-config.json
   -i,--instance    instance (required if multiple instances defined in the config file)
```
