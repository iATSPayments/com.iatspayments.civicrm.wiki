This com.iatspayments.civicrm transaction currently supports 20 different types of transactions in CiviCRM - with 1 additional one in beta status (UK Direct Debit).

Documentation:

When installed the extension lets you create the following type of Payment Processors:

# 1.0 iATSPayments Credit Card
# 2.0 iATSPayments ACH/EFT
# 3.0 iATSPayments SWIPE
# 4.0 iATSPayments UK Direct Debit (as of 1.3.1 - soon to be released)

## ad 1.0
## ad 2.0
## ad 3.0 iATSPayments SWIPE
### SWIPE on backend:

* Create and set your Payment Processor of type iATSpayments SWIPE to default (Administer -> System Settings -> Payment Processor)
* Search for a Contact (or add a new one) and in their Contact Summary screen hit the Contributions Tab -> then hit: + Submit Credit Card Contribution
* Click in Encrypted -> SWIPE card -> add Expiration Date -> Save [transaction completed - confirmed monies are in iATSpayments.com]

### SWIPE on public contribution pages: 
* To get SWIPE working on public contribution pages disable three lines in CiviCRM Core code: CRM -> Core -> Payment -> Form.php

* in 4.5.4 lines (367 - 369)

    //elseif (!empty($values['credit_card_number'])) { 
    //$errors['credit_card_number'] = ts('Please enter a valid Card Number'); 
    //}

Working on something permanent (adding some parameter to say don't invoke credit card validation if expecting a long encrypted string) - but this will work - till then. 