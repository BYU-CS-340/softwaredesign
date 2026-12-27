# Standalone TypeScript Project Setup Instructions

For a standalone TypeScript project (one that will simply be executed from the command-line) you can simplify the project setup steps and run your TypeScript code using ts-node (instead of node) without transpiling your code to JavaScript.

## Assumptions

npm is already installed on your computer.

## Setup

1. Create a directory for your project
1. CD into the new directory
1. Run `npm init -y`
1. Run `npm install typescript --save-dev`
1. Run `npm install @types/node --save`
1. Run `npm install ts-node --save-dev`
1. Create an src directory
1. Create a typescript file in your src directory and write your typescript code
1. Run `npx tsc --init`
1. Edit compilerOptions in tsconfig.json to contain the following settings:
    ```
    "target": "ESNext",
    "module": "commonjs",
    "sourceMap": true,
    "outDir": "dist",
    ```
1. Add other compilerOptions settings as desired
   - For example, if you want to use process.argv for arguments, you will want to make sure you have "types": ["node"] as well in tsconfig.json
   - Also, if you have a red squiggly around outDir, that means you need to add a rootDir as well. If your code is in a package called src, then you can put "rootDir": "src"
   - If you are getting the error: `fs has no default export` when trying to import fs from "fs", then make sure you have Esmoduleinterop uncommented and set to true
   - If when you try to run your code and you get other errors such as stating something about strict or verbatumModuleSyntax, go ahead and comment out all the other default configuraitons in tsconfig (leaving target, module, sourceMap, outDir, rootDir, types, and esmoduleinterop) and it should resolve those issues

**Note:** If you do not include these steps, ts-node will use reasonable defaults when running your code.

## Running Your TypeScript Code

`npx ts-node src/<Your TypeScript File.ts>`

## Debugging in VS Code

You can set up a standalone TypeScript program for debugging in VS Code by following these steps:

1. Select Run -> Start Debugging
1. Under "Run and Debug", click "create a launch.json file"
1. Replace the contents of the launch.json file with the following:
    ```
    {
        "version": "0.2.0",
        "configurations": [
            {
                "type": "node",
                "request": "launch",
                "name": "Debug <Name of Program>",
                "runtimeArgs": ["-r", "ts-node/register"],
                "args": ["${workspaceFolder}/src/<File to Execute>.ts"],
                "sourceMaps": true
            }
        ]
    } 
    ```    
      
**Note:** Change the name attribute value to a name that describes your program and change <File to Execute> inside the "args" attribute value with the name of the file you want to debug.

**Note:** You can have multiple configurations inside the configurations attribute array value. This is useful if your project contains multiple TypeScript programs.
