# UnsubscribeLink

Welcome to the UnsubscribeLink wiki!

Originally created By Jessie Rymph, May 2024
www.unhandledsunshine.com
Currently transitioned to Salesforce Commons.

# About

Send an email to anyone from inside Salesforce and include an unsubscribe link right in the email! This app will find all contacts and leads with that email address and mark them “Email opt out.” It will also create an Unsubscribe (custom object) object so you can track unsubscribes over time. 

# Requirements

**You must enable Digital Experiences in Setup before installation.**

* Search for “Experiences” in Setup.
* Click Settings under Digital Experiences.
* Enable Experiences. 
* Save.

# Installation

The UnsubscribeLink can be installed in two methods:
 
1. [As standard package](https://github.com/SFDO-Community/UnsubscribeLink/wiki/Installation) (For end users & Admins)
2. [As a metadata source code](https://github.com/SFDO-Community/UnsubscribeLink/wiki/Developer-Documentation) (for developers)

# Known Issues

### Missing unsubscribe folder
Create a new folder named ‘unsubscribe’ in the root folder of the repository (To silence sf code deploy errors)

# Developer Documentation

If you are a developer and want to customize or test-drive this app in your own development environment (Dev or Scratch orgs)

* [Developer Documentation](https://github.com/SFDO-Community/UnsubscribeLink/wiki/Developer-Documentation)
 
## Developer Resources

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

