> As an end user, you must get in touch with an authorized service provider who can provide you with the necessary API Token to get started. You can start by visiting [banking.alyf.de](https://banking.alyf.de/banking-pricing)

## Contents:

- [Fetching a Bank and Bank Accounts](#fetching-a-bank-and-bank-accounts)
	- [Test Values](#test-values)
- [Fetching Bank Transactions](#fetching-bank-transactions)
	- [Manually Fetching/Syncing Transactions](#manually-fetchingsyncing-transactions)
	- [Automatic Transaction fetch/sync](#automatic-transaction-fetchsync)
- [Bank Consent (Important)](#bank-consent)

## 

Go to **Banking Settings**:

- Check _Enabled_
- Fill in the _Customer ID_ and _Portal API Token_ you have received by email.
- Click the "Save" button and you are good to go!

## Fetching a Bank and Bank Accounts

Click on the "Link Bank and Accounts" button on the settings page, and follow the prompts.

- Select the _Company_ who owns the bank account
- Set the _Start Date_ to the current date

    If you're planning to sync older transactions, please note that these will count against your transaction limit of the current billing period. If the _Start Date_ is left empty, the start of the fiscal year will be used.

- Click on "Continue"

Now you should see a screen where you can select your country and bank. Then you can enter your online banking credentials.

<img width="75%" src="https://user-images.githubusercontent.com/25857446/208404531-6a292b38-385c-4eff-984c-b288f35b7d88.gif"/>

<details>
<summary>Test values for developers</summary>

- Select the country as `Deutschland`
- Select `Demo Bank`
- Select the Online Banking method as `Demo Bank PSD2`
- Username: `embedded`, Password: `12345`
- OTP: `12345`

For more test values and scenarios visit https://docs.openbanking.klarna.com/xs2a/test-bank-psd2.html

</details>

A **Bank** and **Bank Account** will be created automatically, the first time you complete the authorization flow.

> **Note:** This entire process of authentication with the Bank will be required once every quarter. More on this below.

## Fetching Bank Transactions

Bank Transactions can be manually or automatically fetched.

### Manually fetching transactions

Manually fetching transactions is currently only supported for one account at a time.

- Open the **Banking Settings**
- Click on "Sync" > "Transactions"
- Select the _Bank Account_ whose transactions should be fetched and click on "Sync".

The transactions are enqueued to be fetched in the background. This job could be time-consuming depending on the amount of transactions. After a while (not more than a few minutes), you should see new entries in your **Bank Transaction** list.

### Automatically fetching transactions

By default, a daily scheduled job will refresh **Bank Accounts**' data and fetch their transactions. This does not require any user intervention. The transactions can be seen in the **Bank Transactions** list.

> **Note:** The first bank transaction sync will consider the start date as the start of the current fiscal year

## Bank Consent

Once you finish syncing Bank and Bank Accounts by entering your bank credentials, you have essentially given the app consent (for a limited time) to access your bank account's data.

Consent is stored in the form of a 'Bank Consent' record. The expiry of the consent is also visible in the Bank Consent record.

#### What data am I consenting to share?
You will be consenting to share:
- The list of accounts (and account data) under your bank customer ID (whose credentials you entered)
- Bank Transactions and their data (reference number, account, amount, counterparty, etc.) linked to the accounts above, from the start of the current fiscal year

#### How long is the consent active?
The consent expiry is set for 90 days from the day of creation (approximately 1 quarter). Until it expires, no user intervention is required to fetch data.

#### What do I do once the consent expires?
Once the consent expires, you will have to give explicit consent again by [resyncing bank and bank accounts](#fetching-a-bank-and-bank-accounts).

#### Is this consent token safe?
It is safely encrypted and is also refreshed after every request that uses it.