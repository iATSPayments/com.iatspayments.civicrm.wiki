Currently doing recurring payments with another payment processor? Want to migrate to iATS using this com.iatspayments.civicrm extension? Here's how you can do this. Every migration is going to be a bit different - as all data will arrive in different formats/columns - but here's how we did this for one client. I've written this up for Credit Cards - but this also works for ACHEFT account numbers [in which case expiry date = '0000'].

Assumptions:
a) com.iatspayments.civicrm is already installed and enabled

1. Export your data
Import into EXCEL - to manipulate the columns -> mold your data into the iATS template for import into iATSpayments.com (XLS attached). 
Open a new worksheet in Excel
Data -> Get External Data -> Import Text File
Mark the columns that have leading 0s and the credit card numbers as Text
Save your file as CSV

2. Import your CSV into iATSpayments.com - iATS recommends in batches of 100. 
If your uploading credit card data iATS will automatically check for you if these cards are valid - and/or if their expiry dates have been hit.

3. Export your Customers

4. Install Fuzion's: git clone https://github.com/eileenmcnaughton/nz.co.fuzion.csvimport.git
Best to clone directly from GitHub (has a menu bug fix). After you've installed this extension - your CiviCRM menu has a new button on the right:
![CSV import button](https://cloud.githubusercontent.com/assets/5340555/8704339/9337254c-2adf-11e5-8620-2b1abbc8f8dd.png )

Hit this button to see this:
![CSV import GUI](https://cloud.githubusercontent.com/assets/5340555/8704451/3f431238-2ae0-11e5-8acc-06ff866c4fc9.png)
If you're using this on 4.4 - you can expose the ContributionRecur table by adding this to the code:

Before you import: backup your civicrm_contribution_recur table - and while you're at it your civicrm_iats_customer_code table.

5. Once imported into the civicrm_contribution_recur table - move your tokens to the civicrm_iats_customer_code table 

INSERT INTO civicrm_iats_customer_codes (customer_code, expiry, cid, recur_id)
SELECT processor_id, cycle_day, contact_id, id
FROM civicrm_contribution_recur
WHERE cycle_day!=1

Finally: reset your cycle_day to 1 in the civicrm_contribution_recur
