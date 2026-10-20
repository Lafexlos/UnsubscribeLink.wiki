# Developer Documentation

This page sets up an org from the source code, so you can change and test the package. To install the released package instead, see [Installation](https://github.com/SFDO-Community/UnsubscribeLink/wiki/Installation).

Allow about 30 minutes. Most of that is waiting for the Experience site to finish provisioning.

## Prerequisites

- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`).
- Git, or [GitHub Desktop](https://desktop.github.com/download/).
- Optional: [VS Code](https://code.visualstudio.com/) with the [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode).
- An org to work in. Use one of these:
  - **Scratch org (recommended).** You need a Dev Hub. A free Developer Edition org can act as one: Setup > Dev Hub > Enable Dev Hub.
  - **Developer Edition org, Trailhead Playground or sandbox.** Step 2 turns on Digital Experiences for you.

## 1. Clone the repository

```
git clone https://github.com/SFDO-Community/UnsubscribeLink
cd UnsubscribeLink
```

## 2. Create or connect an org

For a scratch org:

```
sf org create scratch -f config/project-scratch-def.json -a unsub-dev -v my-devhub --no-namespace -y 30 -w 15
```

Replace `my-devhub` with the alias of your Dev Hub. If the CLI isn't logged in to your Dev Hub yet, log in first:

```
sf org login web --alias my-devhub
```

- **`--no-namespace`.** `sfdx-project.json` declares the package namespace `UnsubscribeLnk`, but that namespace isn't linked to your Dev Hub, so scratch org creation fails without this flag.
- **Language.** If your Dev Hub's default language isn't English, the scratch org inherits that language, and the deploy in step 3 fails. Use a Dev Hub with English as its default language.

For a Developer Edition org, Trailhead Playground or sandbox, log in and turn on Digital Experiences:

```
sf org login web --alias unsub-dev
sf project deploy start -d config/dev-org-settings -o unsub-dev
```

For a sandbox, add `--instance-url https://test.salesforce.com` to the login command.

Once Digital Experiences is on, it can't be turned off again. Scratch orgs don't need the second command, because the scratch org definition already turns it on.

Every command on this page names the org with `-o`, so you don't need a default org. If you use the VS Code extension, make this org the default, because the extension's commands use it:

```
sf config set target-org unsub-dev
```

## 3. Deploy the source

```
sf project deploy start -o unsub-dev
sf org assign permset -n Unsubscribe_Link -o unsub-dev
```

This deploys only `force-app`. The sample email templates in `unpackaged/post` are separate, and deploying them with `sf project deploy start -d unpackaged/post` fails with "Syntax error". They contain the CumulusCI token `%%%NAMESPACE%%%`, which only CumulusCI replaces. Skip them unless you use CumulusCI.

## 4. Create the Experience site

The unsubscribe page runs on an Experience Cloud site. The source code doesn't include the site, so you create it yourself.

```
sf community create -n Unsubscribe -t "Build Your Own" -p Unsubscribe -o unsub-dev
```

The site name and the URL prefix must both be `Unsubscribe`. The links are built from that site name.

The command prints a Job Id. Provisioning takes a few minutes. Wait until this query shows `Complete`:

```
sf data query -o unsub-dev -q "SELECT Status FROM BackgroundOperation WHERE Id = '<Job Id>'"
```

## 5. Give the guest user access to the flows

The site's guest profile is called `Unsubscribe Profile`. Guest users can only run flows they are granted one by one. The guest profile doesn't appear in Setup > Profiles, so open it from the site instead:

1. Open the site in Experience Builder: Setup > Digital Experiences > All Sites > Builder (next to Unsubscribe).
2. Go to Settings (gear icon) > General, and click the `Unsubscribe Profile` link under Guest User Profile.
3. On the profile page, find Enabled Flow Access and click Edit.
4. Add these four flows and save:
   - Unsubscribe Contacts
   - Unsubscribe Leads
   - Unsubscribe Link No RecordId
   - Unsubscribe Link Quick

## 6. Build, publish and activate the page

In Experience Builder:

1. **Add the page.** Open the Pages menu at the top left, then New Page > Standard Page > New Blank Page. Pick the "1 full-width column" layout, and set both the name and the URL to `unsubscribe`. Don't use the ready-made "Flow" page, because its URL is fixed to `/flow/:flowName`.
2. **Add the flow.** Open Components (lightning bolt icon), search for "Flow", and drag the Flow component into the Content region. Choose `Unsubscribe Link Quick`. Set its `varRecId` input to `{!varRecId}`, which passes in the value from the link's URL.
3. **Allow guests.** Go to Settings > General and tick "Guest users can see and interact with the site without logging in".
4. **Publish.** Click Publish at the top right, then Publish again in the dialog.
5. **Activate.** Builder has no activate button. Go to Setup > Digital Experiences > All Sites > Workspaces (next to Unsubscribe) > Administration > Settings, and click Activate. Confirm the browser dialog with OK. A site that is published but not active still sends guests to the login page.

To check, open `https://<your site domain>/Unsubscribe/s/unsubscribe` in a private browser window. It should load without asking you to log in.

## 7. Run the setup flow

Open Setup > Flows, open `Unsubscribe Link Setup`, and click Run. Don't activate it. The flow:
- creates the Unsubscribe Link Setup record,
- can create an org-wide email address for confirmation emails,
- runs the batches that give every existing Contact and Lead a Public Id and an unsubscribe link.

If you chose confirmation emails, verify the org-wide email address by clicking the link in the email Salesforce sends.

The setup flow's last screen says two record-triggered flows will create Public Ids for new records. They don't do that until you activate them in step 8.

## 8. Turn on Public Ids for new records

Activate the flows `Contact_After_Create_Update_Set_Public_Id` and `Lead_After_Create_Update_Set_Public_Id`. Until you do, new Contacts and Leads get no unsubscribe link.

To test, create a Contact with an email address and open the link in its `Unsubscribe Url Plain Text` field in a private browser window.

On `main` as of October 2026, this page fails with "Subflow "Unsubscribe_Contacts" is invalid: In the input assignment, ErrorRecipient isn't a variable in the referenced flow". Pull request #239 fixes it.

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
