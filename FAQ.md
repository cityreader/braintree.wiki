## Weather these module exposes UIs (i.e., forms) to handle subscriptions, payment method management on a per user basis

this module does provide some forms:
- braintree_payment: payment method form, this can be used in both integration with Drupal Commerce and payment method
- braintree_vault: payment method list
  - add a new payment method
  - edit an existing payment method
  - change a primary payment method
  - delete a payment method

This payment form integrates with braintree.js ver 2.x. It's a replacement for Braintree Drop-in UI when you want to have a customized payment form.

Beyond that, it provides API functions in Drupal to get subscriptions, vault, payment method.

There is a config in the settings page to allow you to define the root path of the payment method. In that case, you can use user path as the root path for payment method list page.

## How does the subscription module work?

Regarding the subscription list page, it was fully customized with its business logic and integrates with a third API in my previous project. That's why I did not include the subscription list page into the bundle of this module. Also, it is a good question to discuss whether to include it in this module or custom module, as every project has its own business logic to manage the subscription.