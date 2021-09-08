# Extension's settings

## SourcemodHome

This is the path to the SourceMod include's folder. It is empty by default and should be set properly for the extension to work correctly.

It can be automatically completed for you when you start the extension for the first time, but it is recommended that you download the latest SourceMod includes from [here](https://www.sourcemod.net/downloads.php?branch=stable) and configure this setting accordingly.

A working example would be `C:\Users\Sarrus\Dev\sourcemod\scripting\include`

### Source

```json
"sourcepawn.SourcemodHome": {
    "type": "string",
    "description": "The location of the SourceMod API include files found in addons/sourcemod/scripting/include"
}
```

## AuthorName

This is the plugin's author's name. When set, it will be inserted automatically when you generate a new project.

### Source

```json
"sourcepawn.AuthorName": {
    "type": "string",
    "description": "The name of the plugin's author (you)."
}
```

## GithubName

This is the plugin's author's GitHub username. When set, it will be inserted automatically in the Readme of your project.

### Source

```json
"sourcepawn.GithubName": {
    "type": "string",
    "description": "The GitHub username of the plugin's author (you)."
}
```

## SpcompPath

This is the plugin's author's GitHub username. When set, it will be inserted automatically in the Readme of your project.

### Source

```json
"sourcepawn.SpcompPath": {
   "type": "string",
   "description": "The location of the SourceMod compiler"
}
```

"properties": {


        "sourcepawn.MainPath": {
          "type": "string",
          "description": "The location of the main.sp file for projects with sub-scripting files, which allows the linter and the compiler to work correctly. You should use this setting per workspace."
        },
        "sourcepawn.MainPathCompilation": {
          "type": "boolean",
          "default": true,
          "description": "Whether the compile button always compiles the MainPath file (true) or the currently opened file (false)."
        },
        "sourcepawn.showCompileIconInEditorTitleMenu": {
          "type": "boolean",
          "default": true,
          "description": "Whether to show the 'Compile Code' icon in editor title menu."
        },
        "sourcepawn.refreshAfterSuccessfulUpload": {
          "type": "boolean",
          "default": false,
          "description": "Should the plugins list on the server be refreshed with `sm plugins refresh` when the upload command executed successfully."
        },
        "sourcepawn.uploadAfterSuccessfulCompile": {
          "type": "boolean",
          "default": false,
          "description": "Should the upload command be executed on a successful compile."
        },
        "sourcepawn.enableLinter": {
          "type": "boolean",
          "default": true,
          "description": "Toggle the linter on or off."
        },
        "sourcepawn.optionalIncludeDirsPaths": {
          "type": "array",
          "default": [],
          "description": "Optional additional include folders paths for the compiler and the linter. Use this if you know what you are doing. Leave blank to disable."
        },
        "sourcepawn.compilerOptions": {
          "type": "array",
          "default": [
            "-O2",
            "-v2"
          ],
          "description": "SourcePawn compiler options. Don't add paths here."
        },
        "sourcepawn.linterCompilerOptions": {
          "type": "array",
          "default": [],
          "description": "SourcePawn linter compiler options. Don't add paths here."
        },
        "sourcepawn.outputDirectoryPath": {
          "type": "string",
          "default": "",
          "description": "The path to the output directory for the compiled .smx file. Ends with a `/`."
        },
        "sourcepawn.UploadOptions": {
          "type": "object",
          "default": {
            "user": "",
            "password": "",
            "host": "",
            "port": 21,
            "localRoot": "",
            "remoteRoot": "/public_html/remote-folder/",
            "include": [
              "**"
            ],
            "exclude": [
              "scripting/**/",
              ".vscode/**/",
              ".github/**/",
              ".gitignore",
              "*.md",
              ".git"
            ],
            "deleteRemote": false,
            "forcePasv": true,
            "sftp": false
          },
          "description": "Upload options for the FTP/SFTP client."
        },
        "sourcepawn.SourceServerOptions": {
          "type": "object",
          "default": {
            "host": "",
            "port": 27015,
            "encoding": "ascii",
            "timeout": 1000,
            "password": ""
          },
          "description": "Options for the Source server to refresh the plugins on."
        },
        "sourcepawn.formatterSettings": {
          "type": "array",
          "default": [
            "AlignOperands: 'true'",
            "AlignTrailingComments: 'true'",
            "AllowAllArgumentsOnNextLine: 'false'",
            "AllowAllConstructorInitializersOnNextLine: 'false'",
            "AllowAllParametersOfDeclarationOnNextLine: 'false'",
            "AllowShortBlocksOnASingleLine: 'true'",
            "AllowShortCaseLabelsOnASingleLine: 'true'",
            "AlwaysBreakAfterDefinitionReturnType: None",
            "AlwaysBreakAfterReturnType: None",
            "AlwaysBreakBeforeMultilineStrings: 'false'",
            "BinPackArguments: 'false'",
            "BinPackParameters: 'false'",
            "BreakBeforeBraces: Allman",
            "BreakBeforeTernaryOperators: 'false'",
            "BreakStringLiterals: 'false'",
            "ColumnLimit: '0'",
            "ContinuationIndentWidth: '2'",
            "IndentWidth: '${TabSize}'",
            "MaxEmptyLinesToKeep: '2'",
            "MaxEmptyLinesToKeep: '2'",
            "SpaceAfterLogicalNot: 'false'",
            "SpaceBeforeParens: Never",
            "SpaceBeforeRangeBasedForLoopColon: 'false'",
            "SpaceInEmptyParentheses: 'false'",
            "TabWidth: '2'",
            "UseTab: '${UseTab}'"
          ],
          "description": "Optional additional include folders paths for the compiler and the linter. Use this if you know what you are doing. Leave blank to disable."
        },
        "sourcepawn.trace.server": {
          "type": "string",
          "enum": [
            "off",
            "messages",
            "verbose"
          ],
          "default": "off",
          "description": "Traces the communication between VSCode and the language server service."
        }