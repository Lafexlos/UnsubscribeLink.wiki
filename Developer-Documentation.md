# Developer Documentation

This page sets up an org from the source code, so you can change and test the package. To install the released package instead, see [Installation](https://github.com/SFDO-Community/UnsubscribeLink/wiki/Installation).

Allow about 30 minutes. Most of that is waiting for the Experience site to finish provisioning.

## Prerequisites

- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`).
- Git, or [GitHub Desktop](https://desktop.github.com/download/).
- Optional: [VS Code](https://code.visualstudio.com/) with the [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode).
- An org to work in. Use one of these:
  - **Scratch org (recommended).** You need a Dev Hub. A free Developer Edition org can act as one: Setup > Dev Hub > Enable Dev Hub.
  - **Developer Edition org or Trailhead Playground.** Step 2 turns on Digital Experiences for you.

## 1. Clone the repository

```
git clone https://github.com/SFDO-Community/UnsubscribeLink
cd UnsubscribeLink
```

## 2. Create the org

For a scratch org:

```
sf org create scratch -f config/project-scratch-def.json -a unsub-dev -v my-devhub --no-namespace -y 30 -w 15 --set-default
```

Replace `my-devhub` with the alias of your Dev Hub. If the CLI isn't logged in to your Dev Hub yet, log in first:

```
sf org login web --set-default-dev-hub --alias my-devhub
```

- **`--no-namespace`.** `sfdx-project.json` declares the package namespace `UnsubscribeLnk`, but that namespace isn't linked to your Dev Hub, so scratch org creation fails without this flag.
- **Language.** If your Dev Hub's default language isn't English, the scratch org inherits that language, and the deploy in step 3 fails. Use a Dev Hub with English as its default language.

For a Developer Edition org or Playground, log in and turn on Digital Experiences:

```
sf org login web --alias unsub-dev --set-default
sf project deploy start -d config/dev-org-settings -o unsub-dev
```

Once Digital Experiences is on, it can't be turned off again. Scratch orgs don't need the second command, because the scratch org definition already turns it on.

## 3. Deploy the source

```
sf project deploy start -o unsub-dev
sf org assign permset -n Unsubscribe_Link -o unsub-dev
```

To also get the sample email templates:

```
sf project deploy start -d unpackaged/post -o unsub-dev
```

## 4. Create the Experience site

The unsubscribe page runs on an Experience Cloud site. The source code doesn't include the site, so you create it yourself.

```
sf community create -n Unsubscribe -t "Build Your Own" -p Unsubscribe -o unsub-dev
```

The site name and the URL prefix must both be `Unsubscribe`. The links are built from that site name.

Provisioning takes 5 minutes or more. Wait until this query shows `Complete`, or until the site appears under Setup > Digital Experiences > All Sites.

```
sf data query -o unsub-dev -q "SELECT Status FROM BackgroundOperation ORDER BY CreatedDate DESC LIMIT 1"
```

## 5. Give the guest user access to the flows

The site's guest profile is called `Unsubscribe Profile`. Guest users can only run flows they are granted one by one.

In Setup, open Profiles > Unsubscribe Profile > Flow Access. Add these flows:
- `Unsubscribe_Link_Quick`
- `recordIdBlankFlow`
- `Unsubscribe_Contacts`
- `Unsubscribe_Leads`

Don't do this before provisioning in step 4 has finished. If you deploy a profile with this flow access too early, it fails with "duplicate value found".

## 6. Build, publish and activate the page

Open the site in Experience Builder: Setup > Digital Experiences > All Sites > Unsubscribe > Builder.

1. **Add the page.** Create a standard page named `unsubscribe`, so its URL is `/unsubscribe`.
2. **Add the flow.** Put a Flow component on the page and choose `Unsubscribe_Link_Quick`. Set its `varRecId` input to `{!varRecId}`, which passes in the value from the link's URL.
3. **Allow guests.** Go to Settings > General and turn on "Guest users can see and interact with the site without logging in".
4. **Publish.**
5. **Activate.** Go to Settings > Administration and click Activate. A site that is published but not active still sends guests to the login page.

To check, open `https://<your site domain>/Unsubscribe/s/unsubscribe` in a private browser window. It should load without asking you to log in.

## 7. Run the setup flow

Open Setup > Flows, open `Unsubscribe Link Setup`, and click Run. Don't activate it. The flow:
- creates the Unsubscribe Link Setup record,
- can create an org-wide email address for confirmation emails,
- runs the batches that give every existing Contact and Lead a Public Id and an unsubscribe link.

If you chose confirmation emails, verify the org-wide email address by clicking the link in the email Salesforce sends.

## 8. Turn on Public Ids for new records

Activate the flows `Contact_After_Create_Update_Set_Public_Id` and `Lead_After_Create_Update_Set_Public_Id`. Until you do, new Contacts and Leads get no unsubscribe link.

To test, create a Contact with an email address and open the link in its `Unsubscribe Link Contact` field.

## Run the tests

```
sf apex run test -o unsub-dev --test-level RunLocalTests --wait 20 --result-format human
```

The Robot Framework tests live in `robot/Unsubscribe-Link/tests` and run through CumulusCI (`cumulusci.yml`). Pull requests run the SFDO Community standard feature test workflow (`.github/workflows/feature.yml`).

## Developer resources

- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
- [Quick Start: Visual Studio Code for Salesforce Development](https://trailhead.salesforce.com/content/learn/projects/quickstart-vscode-salesforce)
- [Development considerations for the guest user](https://github.com/SFDO-Community/UnsubscribeLink/wiki/DEVELOPMENT-CONSIDERATIONS-FOR-GUEST-USER)
