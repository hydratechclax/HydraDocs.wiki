Best Profiles is an upgrade to our existing Better Profiles plugin, allowing clean and simple integration of both legacy accounts and Jagex launcher accounts. Alongside this, we've also added support for proxies to be added within the client at the character level, alongside the existing global level. Full guidance and additional details can be found below.

## Adding Legacy Accounts

1. [Enable Best Profiles](https://imgur.com/a/zK3zIjv)
2. [Navigate to the Best Profiles tab](https://imgur.com/a/voRWam9)
3. [Click 'Add New Legacy'](https://imgur.com/a/mABa5QH)
4. Populate the relevant fields with your account credentials. See image below for guidance
*(Proxies are optional)*
5. [Click 'OK', the account will now be listed under your Legacy Characters and you can use this to log in](https://i.imgur.com/ppFI0Nr.png)
6. You can edit the character credentials or assigned proxy at any point by clicking the pencil icon next to the character within the character list

![alt](https://i.imgur.com/M30T888.png)

## Adding Jagex Accounts
1. [Enable Best Profiles](https://imgur.com/a/zK3zIjv)
2. [Navigate to the Best Profiles tab](https://imgur.com/a/voRWam9)
3. [Click 'Add New Jagex'](https://i.imgur.com/rGZunuj.png)
4. [Log into your Jagex Account in the window that opened](https://i.imgur.com/u4fR7uG.png)
5. [Once logged in, you will see a list of accounts being imported to Best Profiles](https://i.imgur.com/TbfW8fD.png)
6. [All characters tied to your Jagex Account will now be listed in your Best Profiles](https://i.imgur.com/ceuvjyC.png)
7. [You can apply a proxy to these Characters within your Jagex Account by clicking the pencil next to the character](https://i.imgur.com/I4JDIeQ.png)

## Automatic In-Client Proxies Per-Character And Global

**Global Proxy**

You can apply a global proxy to the client by selecting ['Apply Proxy' at the top of Best Profiles](https://i.imgur.com/ZATnSr6.png), this can subsequently be cleared by clicking the 'Clear Proxy' button.

**Character Proxies**

These can be set by editing the character details against each character record (pencil icon). Please see the information above on Adding Legacy/Jagex Accounts, which touches upon proxies in the later steps.

Looking for proxies? Visit our [recommended proxies](https://github.com/hydratechclax/HydraDocs/wiki/Recommended-Proxies) page.

## Break Handler Integration
[Best Profiles is fully integrated into Break Handler, meaning that you can select from any of the accounts that you've added (Legacy and Jagex Accounts).](https://i.imgur.com/gEYxeVf.png)

## Fully Encrypted On Disk
Best Profiles remains fully encrypted on your disk. As a result, if you forget your password, the data is not recoverable. You will need to reset Best Profiles and start from scratch.

## Better Profiles Importer
Import existing Better Profiles Accounts
1. [Click 'Import from Better Profiles'](https://i.imgur.com/9P9IUL4.png)
2. [Enter your Better Profiles Password and Click 'OK'](https://i.imgur.com/K7T2EYs.png)
3. [Your characters have been imported](https://i.imgur.com/o8Syxy2.png)

## CSV Importer
If you have bulk legacy logins, you may prefer importing the credentials using a csv format.

Format: `nickname,login,password,bankpin,proxy` (1 account per line)

Empty values are allowed, and each line must have at least nickname,login,password specified (nickname can be empty)

**Examples:**

Empty nickname:
`,hello@gmail.com,password123,0586,12.34.56.78:12345:goodusername:myproxypassword`

No proxy:
`nickname,abc@def.ghk,133typ4ssw0rd,3719,`

Just login:
`,login@email.com,supersecurepassword,,`

Everything:
`mycoolaccount,blueiscool@gmail.com,heforcedmetowritethat,7264,98.76.54.32:6666:username2:password2`

## Saving & Reloading data
**WARNING:** You can overwrite your stored Best Profiles Data in an undesired way, causing data loss if you're not careful.

'Save Data' - This will allow you to 1) Save any adjustments to characters you made and 2) Change your Best profiles plugin password.

'Reload Data' - This will allow you to reload/refresh an existing client to reflect changes you've made on another client.
This feature is only relevant if you're playing on multiple clients.


