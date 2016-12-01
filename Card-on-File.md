This page describes functionality specific to the iATS extension, i.e. administrative updating of credit card details for recurring contributions. For the implementation of a similar, CiviCRM functionality called 'Update recurring billing information', which applies to both administrators as well as a self-service function for card-holders, see this <https://github.com/iATSPayments/com.iatspayments.civicrm/wiki/Update-Recurring-Billing>.

Credit card data is not stored in CiviCRM. But the iATS extension instead keeps track of the corresponding iATS "Client Code", a unique identifier for the card data stored on the iATS server. The generic name for this "client code" is 'token', which will sometimes be used interchangeably.

The "Card on File" functions are things you can do within CiviCRM with that card data, accessed using the client code.

All these functions are accessed on the corresponding recurring contribution "view" page, which you can get to from a link beside the recurring contribution record showing at the bottom of the Contributions tab of the contact's summary page.

>Jan 21 2016: Note that these functions are all new in the 1.5 release and were not available in previous releases. If you are using a previous version, these functions are all available on the iATS Payments site. Your feedback is encouraged.

The Card on File functions are:

## View

This provides a simple view of the card information. It comes in two sections: the card holder information that includes things like address, phone and email if provided, and the information on the card itself. This view labels the fields with the internal labels used by iATS payments, so are a little obscure, but generally you can figure them out.

You can use this, for example, to verify that a contributor is using the card they think they are.

## Edit

This function gives you a form with the editable card data. 

The actual card number field is a bit special: the full number not shown for security reasons. Most of the numbers are obscured with '\*'. If any of those '\*' are in your submission, it won't change the card number, so if you just need to edit the expiry date for example without knowing or caring about the number, you can.

Most of the time, you'll just want to edit the expiry date and/or the card number, but technically, you could also change to a new card type with a different name on it. These changes won't change anything in CiviCRM, so you may want to consider instead cancelling the recurring contribution sequence and starting a new one.

Specifically - these changes won't change what CiviCRM has saved as the expiry or last four digits [yet].

## Process

This function provides you a form that allows you to generate a one-time contribution or payment within the existing sequence. This is useful for example for a 'catch up' payment if a monthly donor's card failed and/or they want to top up their regular monthly contribution. Submitting the form will generate the charge and also create a connected contribution in CiviCRM within the same recurring sequence (i.e. similarly to how an automatic recurring contribution is generated).