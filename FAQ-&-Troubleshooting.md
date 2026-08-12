# Frequently Asked Questions

Welcome to the UnsubscribeLink FAQ! If you can't find the answer you're looking for, please feel free to [open an issue](https://github.com/SFDO-Community/UnsubscribeLink/issues)

---

## General Questions

<details>
  <summary><b>What is Unsubscribe Link?</b></summary>
  <br>
  Formerly a Salesforce Labs app, Unsubscribe Link is a community-driven solution designed to include an Opt-Out link in emails sent from Salesforce.
  <br><br>
</details>

<details>
  <summary><b>Who maintains this project?</b></summary>
  <br>
  This project is maintained by the SFDO (Salesforce.org) Community. We welcome contributions from developers and admins alike!
  <br><br>
</details>

---

## Installation & Setup

<details>
  <summary><b>How do I install the package in my Salesforce org?</b></summary>
  <br>
  You can install the package using the [deployment links provided](https://github.com/SFDO-Community/UnsubscribeLink/wiki#installation) from the homepage wiki
  <br><br>
</details>

<details>
  <summary><b>Do I need any special permissions to configure this?</b></summary>
  <br>
  Yes, you will need System Administrator permissions to assign the necessary permission sets and configure the application.
  <br><br>
</details>

---

# Troubleshooting

<details>
  <summary><b>The unsubscribe link is generating an error. What should I check?</b></summary>
  <br>
  First, ensure that your Site Guest User has the correct permissions assigned. You can verify this by going to:
  
  `Setup` > `Sites` > `[Your Site]` > `Public Access Settings`
  
  Make sure they have read/write access to the necessary fields.
  <br><br>
</details>

<details>
  <summary><b>Why is there a blank space where the unsubscribe link should be in my email?</b></summary>
  <br>
  If the recipient email shows no unsubscribe link, the incorrect merge field may have been used. Please ensure you are using the object-specific merge field:
  <ul>
    <li><b>For Contacts:</b> <code>{{{Recipient.UnsubscribeLnk__Unsubscribe_Link_Contact__c}}}</code></li>
    <li><b>For Leads:</b> <code>{{{Recipient.UnsubscribeLnk__Unsubscribe_Link_Lead__c}}}</code></li>
  </ul>
  If the wrong merge field is used for the object, a blank space will render in the email.
  <br><br>
</details>

<details>
  <summary><b>Why does the email show a full URL that doesn't actually unsubscribe the recipient?</b></summary>
  <br>
  If the recipient email shows a full URL that links to the Unsubscribe Link Quick page, the incorrect merge field was likely used. 
  <br><br>
  Using the <b>'Part1 Unsubscribe Link'</b> merge field (<code>{{{Recipient.UnsubscribeLnk__Part1_Unsubscribe_Link__c}}}</code>) will be unsuccessful at actually unsubscribing the recipient, even though it may appear successful to them when clicked. Always use the designated Contact or Lead merge fields mentioned above.
  <br><br>
</details>

<details>
  <summary><b>What happens if more than one record matches the unsubscribed email address?</b></summary>
  <br>
  If multiple emails match the unsubscribed address, <b>ALL</b> matching records will be unsubscribed after the link is clicked. 
  <br><br>
  <b>Important notes to keep in mind:</b>
  <ul>
    <li><b>Point-in-time update:</b> This action only affects existing records. If a new Contact or Lead is created <i>after</i> the unsubscribe event, it will not default to unsubscribed.</li>
    <li><b>Unsubscribe records:</b> Currently, only the triggering record will get a related Unsubscribe record.
  </ul>
  <br><br>
</details>

<details>
  <summary><b>The Unsubscribe links lands on a page with "Invalid Page" message.</b></summary>
  <br>
  <ul>
    <li> Check the Experience Cloud Site was created in Aura framework instead of Lightning (Aura adds an /s/ to the URL which is used in the link)</li>
    <li> Check there is page in your site with the url "/unsubscribe". </li>
  </ul>
  <br><br>
</details>

<details>
  <summary><b>The Unsubscribe links always opens the page "Enter your email to unsubscribe."</b></summary>
  <br>
  <ul>
    <li> Check the flow embedded in the Experience Site page has the input variable varRecId populated with {!varRecId} as this is what passes the URL query parameter into the flow to find the correct Contact/Lead</li>
    <li> Check Test record has Public Id (Public_Id__c) populated. </li>
    <li> Check your org is not using Person Accounts, if enabled, then change the Public_Id__c value with the Id from the Unsubscribe Link **without the C at the beginning** eg. from "https://outlookcomnonprofitcloud-dev-ed.develop.my.site.com/Unsubscribe/s/unsubscribe?varRecId=C4b3bf932-8b90-438f-bfb2-6ea53e535454" take "4b3bf932-8b90-438f-bfb2-6ea53e535454" to populate Public_Id__c as Person Accounts Org takes the Account Id instead of the Contact Id </li>
  </ul>
  <br><br>
</details>

## Contributions

<details>
  <summary><b>How can I contribute to this project?</b></summary>
  <br>
  We love contributions! Please check out our <a href="https://github.com/SFDO-Community/UnsubscribeLink/blob/main/CONTRIBUTING.md">Contributing Guidelines</a> to get started. You can help by submitting bug reports, feature requests, or pull requests.
  <br><br>
</details>

---