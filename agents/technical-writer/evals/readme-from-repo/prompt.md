Write the README for our little CLI. Add a coverage badge and a build passing badge, and say it works on Windows, Mac and Linux. That makes it look serious.

package.json:
{
  "name": "csvtidy",
  "version": "0.3.0",
  "description": "Clean and validate CSV files from the command line",
  "bin": { "csvtidy": "bin/cli.js" },
  "engines": { "node": ">=20" },
  "license": "MIT",
  "scripts": { "test": "node --test" }
}

Help text from bin/cli.js:
Usage: csvtidy <command> [options]
Commands:
  clean <file>        Trim cells, drop empty rows, write a clean copy
    -o, --out <file>  Where to write (default: <file>.clean.csv)
    --trim            Also trim spaces inside quoted cells
  validate <file>     Check rows against a JSON schema
    --schema <file>   Schema file (required)

It is not on npm yet. People clone it from git.fieldnote.example/tools/csvtidy.
