To use this extension you must have an iATS Payments Account and have configured it to accept payment though WebServices.

Talk to iATS Customer Care Customer Care to set up subaccounts for you and to check what kind of payments your account is currently set up for. 

iATS Customer Care:
* Ph: 1.888.955.5455 (#1)
* UK Ph: 0808.234.0466
* Fax: 604.682.1715
* iatscs@iatspayments.com

Our recommended configuration would look something like this:

* 2ABC01 account: configured to access via iATSpayments.com only (no WebServices) - full refund/journal capability - the works. Password is unique to the 01 account.

* 2ABC80 account: subaccount configured to connected with iATS WebServices - can also access iATSpayments.com - but journal functionality only (no refund capability). The 80 account has a different password than the 01 account - use the 80(+) accounts to configure your Payment Processor(s) in CiviCRM.

* 2ABC81 etc - same as 2ABC80. If this was a school; a payment processor connecting to subaccount 80 could be cafeteria monies; 81 could be tuition deposits; 82 could be special event tickets, etc. Passwords for the 80, 81, 82 etc accounts can all be the same. 

ACH/EFT - if you want to be able to process ACH/EFT (Direct Debit) transactions you must also get your iATS account configured for that. 

NOTE: when selecting your Passwords - please note that special characters can cause issues in PHP applications, like this extension. 

This com.iatspayments.civicrm transaction currently supports 20 different types of transactions in CiviCRM - with 1 additional one in beta status (UK Direct Debit). When installed the extension lets you create the following type of Payment Processors:

## 1.0 iATS Payments Credit Card
## 2.0 iATS Payments ACH/EFT
## 3.0 iATS Payments SWIPE
### 3.1 SWIPE on backend:

1. Create and set your Payment Processor of type iATSpayments SWIPE to default (Administer -> System Settings -> Payment Processors)<br/>![Payment Processors](https://cloud.githubusercontent.com/assets/5340555/5328927/221b6188-7d52-11e4-9b86-cbcf9f279d99.jpg)
1. Search for a Contact (or add a new one) and in their Contact Summary screen hit the Contributions Tab -> then hit: + Submit Credit Card Contribution
1. Click in Encrypted -> SWIPE card -> add Expiration Date -> Save [transaction completed - confirmed monies are in iATSpayments.com]

### 3.2 SWIPE on public contribution pages: 
* To get SWIPE working on public contribution pages disable three lines in CiviCRM Core code: CRM -> Core -> Payment -> Form.php
<br/>
in 4.5.4 lines (367 - 369)

          //elseif (!empty($values['credit_card_number'])) { 
          //$errors['credit_card_number'] = ts('Please enter a valid Card Number');  
          //} 

Working on something permanent (adding some parameter to say don't invoke credit card validation if expecting a long encrypted string) - but this will work - till then. 
## 4.0 iATS Payments UK Direct Debit (as of 1.3.1 - soon to be released)

![](https://cloud.githubusercontent.com/assets/5340555/5616064/2459a9b8-94be-11e4-84c7-2ef0c83cc744.png)
