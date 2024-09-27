# UnsubscribeLink

Welcome to the UnsubscribeLink wiki!
Originally created By Jessie Rymph, May 2024
www.unhandledsunshine.com
Currently transitioned to Salesforce Commons.

# About

Send an email to anyone from inside Salesforce and include an unsubscribe link right in the email! This app will find all contacts and leads with that email address and mark them “Email opt out.” It will also create an Unsubscribe (custom object) object so you can track unsubscribes over time. 

# Known Issues

TBD

# Developer Documentation
## Create a Scratch Org

The UnsubscribeLink is a Salesforce DX project that can deploy to a target org in two methods.

Deploy as metadata using scratch or developer/playground org.

If you are a developer and want to customize or test-drive this app in a scratch org, this repo provides a helper script that allows for Quick Start. Follow bellow commands to set up a new scratch org.

```
$ git clone https://github.com/SFDO-Community/UnsubscribeLink

$ cd UnsubscribeLink

$ scripts/dx/dxorg <org alias> <OPTIONAL: days to live for scratch org 1-30. Default 30>
```
After this script executes the new scratch org will be created from your DevHub and the source code pushed to the new org. At this point you are ready to test and build. Happy blazing new trails.

Now you have new org and this app deployed, what’s next? Here are some documentation resources to get you started if you are new to source-driven development.

### Post Installation requirements

TBD

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Developer Resources

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

