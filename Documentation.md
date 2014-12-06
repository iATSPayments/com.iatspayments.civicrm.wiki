This com.iatspayments.civicrm transaction currently supports 20 different types of transactions in CiviCRM - with 1 additional one in beta status (UK Direct Debit).

Documentation:

When installed the extension lets you create the following type of Payment Processors:

## 1.0 iATS Payments Credit Card
## 2.0 iATS Payments ACH/EFT
## 3.0 iATS Payments SWIPE
### 3.1 SWIPE on backend:

1. Create and set your Payment Processor of type iATSpayments SWIPE to default (Administer -> System Settings -> Payment Processor)<br/>![Payment Processors](https://cloud.githubusercontent.com/assets/5340555/5328927/221b6188-7d52-11e4-9b86-cbcf9f279d99.jpg)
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


