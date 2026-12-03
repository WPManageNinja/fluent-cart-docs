# Stripe Managed Payments Settings

<!-- Checked against the 2.3.4 release builds (core, Pro) and add-on 1.0.0 (develop @ 46d9df1), Dec 3 2026: settings, install card, eligibility, emails, limits, refunds, Pro table. Not yet seen live (needs a Stripe account with Managed Payments active): Stripe-hosted checkout, order/subscription screens, customer portal card update. -->

**Stripe Managed Payments** lets you sell digital products and subscriptions with Stripe as the **merchant of record**. Stripe collects the payment, calculates and pays the sales tax, VAT or GST, and handles payment support and disputes. You keep selling physical products through your other payment methods.

Stripe Managed Payments is a separate payment method in FluentCart. It does not replace the standard [Stripe](/guide/payments-checkout/connecting-payment-gateways/stripe-settings) payment method, and it uses its own API keys.

::: info
Stripe Managed Payments is a free add-on. It needs FluentCart 2.3.4 or newer and WordPress 6.7 or newer. With an older FluentCart version, the add-on shows a notice and does not activate. FluentCart Pro is not required.
:::

## Which Payment Method Sells What

FluentCart decides at checkout which payment methods to show. Managed Payments shows only when every product in the cart is digital.

| Your store | Digital products (one-time or subscription) | Physical or mixed carts |
|---|---|---|
| Managed Payments and standard Stripe both enabled | Managed Payments, PayPal and your other methods. Standard Stripe and saved cards are hidden. | Standard Stripe, PayPal and your other methods. Managed Payments is hidden. |
| Managed Payments enabled, standard Stripe not used | Managed Payments, PayPal and your other methods. | PayPal and your other methods. |

A cart counts as digital when every item's product type is digital. A cart with one physical or service item counts as physical. A cart that charges shipping cannot use Managed Payments either.

## Step 1: Get Your Stripe Account Ready

Stripe decides whether your account can use Managed Payments. FluentCart can take payments only after Stripe shows Managed Payments as ready on your account, so do these steps in Stripe first.

::: warning
FluentCart does not check this for you. **Test Connection** only checks that your key works. If Managed Payments is not ready in Stripe, the payment fails when a customer clicks **Pay**.
:::

### Check That You Are Eligible

* **Your business location:** Your business must be in a country Stripe supports: the US, Canada, the UK, most EU countries, Switzerland, Norway, Liechtenstein, Australia, Hong Kong, Japan or Singapore. See the full list on Stripe's eligibility page.
* **Your products:** Digital products only, such as software, SaaS, downloads, e-books, digital media, online courses and web services. Physical goods, professional services, live events, and services that need a person (such as one-to-one coaching) are not eligible.
* **Your account:** A standard Stripe account. Stripe Connect accounts cannot use Managed Payments. Stripe also looks at your dispute rate and risk history.
* **Existing subscriptions:** Subscriptions you already have in Stripe cannot move to Managed Payments. Only new purchases use it.

Stripe reviews each account, considering factors such as business type and geography.

### Activate Managed Payments in Stripe

1. In your Stripe Dashboard, go to **Settings → Managed Payments** ([dashboard.stripe.com/settings/managed-payments](https://dashboard.stripe.com/settings/managed-payments)) and activate it.
2. Check that your **support email** in Stripe is correct. Stripe sends customer support questions to this address.
3. Go to **Product catalog** ([dashboard.stripe.com/products](https://dashboard.stripe.com/products)) and create one product. Choose a **Tax code** marked **Eligible for Managed Payments**.
4. Wait until Stripe shows Managed Payments as ready to use, then continue with Step 2.

One product is enough. You do not need to add your whole catalog to Stripe. FluentCart creates each of your products in Stripe the first time a customer buys it, using the tax code you choose in FluentCart.

### Your Products in Stripe

* FluentCart creates its own Stripe product for each FluentCart product. The product ID starts with `fct_`. FluentCart does not use the product you created by hand.
* Every product sold through Managed Payments needs an eligible tax code. FluentCart uses the tax code from its settings for new products.
* To use a different tax code for one product, edit that product's tax code in Stripe. FluentCart keeps your change while **Tax settings from** is set to **Stripe account settings**. With **FluentCart settings**, FluentCart replaces it with its own tax code at the next checkout.

::: info
Stripe does not say whether test mode needs its own activation. Make a test purchase in test mode before you go live.
:::

## Step 2: Install the Add-on and Open Its Settings

1. From your WordPress dashboard, navigate to **FluentCart > Settings** (shown as **FluentCart Pro** if you have Pro active).
2. Click on the **Payment Settings** tab.
3. Locate **Stripe Managed Payments** in the list and click **Manage**.
4. If the add-on is not active yet, the page shows an install card instead of the settings. Its status line tells you what to do:
    * **Not Installed** with FluentCart Pro: click **Install & Activate**. FluentCart downloads the add-on, activates it and reloads the page. If it can't, you see **Failed to install addon**, and the button changes to **Install Addon** so you can try again.
    * **Not Installed** without Pro: click **Download**. It opens the [FluentCart add-ons page](https://fluentcart.com/fluentcart-addons/). Download the zip there, then upload it under **Plugins > Add New > Upload Plugin** and activate it.
    * **Installed - Not Active:** click **Activate Addon**.

![Screenshot of the Stripe Managed Payments install card with the Not Installed status and the Install & Activate button](/images/payments-checkout/stripe-managed-payments/managed-payments-install-card.webp)

Once the add-on is active, **Stripe Managed Payments** shows in the payment list with a **MOR** badge and its own **Manage** button.

![Screenshot of Stripe Managed Payments in the FluentCart payment methods list with its Manage button](/images/payments-checkout/stripe-managed-payments/managed-payments-in-payment-list.webp)

At the top of the settings page, two notices show your store mode and remind you that the method shows at checkout only for digital products, and only when **Renewal Billing** is set to **Gateway Billing**.

## Step 3: Enter Your Stripe Secret Keys

1. Open the **Test credentials** tab and paste your test secret key (it starts with `sk_test_`).
2. Open the **Live credentials** tab and paste your live secret key (it starts with `sk_live_`).
3. Click **Save Settings**. **Test Connection** checks the saved key, so save first.
4. Open each tab and click **Test Connection**. It confirms that Stripe accepts the key and that the key matches the tab, for example that the test field does not hold a live key.

The tabs only choose which keys you are editing. FluentCart's store mode decides which keys checkout uses: test mode uses the test keys, live mode uses the live keys. Keys are masked after you save.

Below the button, the **Activate Managed Payments in Stripe Dashboard** link opens the Stripe page from Step 1.

![Screenshot of the Stripe Managed Payments test credentials with the Test Connection button](/images/payments-checkout/stripe-managed-payments/managed-payments-credentials.webp)

## Step 4: Choose a Stripe Tax Code

Stripe needs an eligible tax code on every product it sells for you. In **Stripe tax code**, pick the code that best describes what you sell. The list holds only codes that Stripe accepts for Managed Payments.

* One code applies to every product sold through this payment method.
* If you sell both one-time products and subscriptions, pick a code marked "both".
* A changed code reaches Stripe at each product's next checkout.

Managed Payments does not show at checkout until you pick a code.

![Screenshot of the Stripe tax code dropdown listing eligible tax codes with their Stripe IDs](/images/payments-checkout/stripe-managed-payments/managed-payments-tax-code-list.webp)

## Step 5: Choose Where Stripe Reads Your Tax Settings

Stripe always calculates and collects the tax. **Tax settings from** decides which settings it uses:

* **Stripe account settings** *(default)*:
    * A product that already exists in Stripe keeps the tax code you set on it in Stripe.
    * Your Stripe account decides whether prices include tax. By default Stripe adds tax on top of the price. To include tax in prices, change **Include tax in prices** in your Stripe tax settings ([dashboard.stripe.com/settings/tax](https://dashboard.stripe.com/settings/tax)).
* **FluentCart settings:**
    * The tax code you picked in Step 4 applies to every product, and replaces any code edited in Stripe.
    * FluentCart's tax-inclusive setting decides whether prices include tax. Turn on [FluentCart tax](/guide/tax-&-duties/tax-&-duties-overview) before you choose this option. While FluentCart tax is off, Stripe account settings apply.

![Screenshot of the Stripe tax code and Tax settings from fields](/images/payments-checkout/stripe-managed-payments/managed-payments-tax-settings-from.webp)

## Step 6: Add the Webhook in Stripe

Stripe sends payment, refund and subscription updates to your store through a webhook, so your site must use HTTPS and be reachable from the internet.

1. Copy the **Webhook URL** from the FluentCart settings page.
2. Under **How to configure?**, click **Add endpoint**. It opens Stripe's create-endpoint page for the mode of the credentials tab you have open, with the events below already selected. Paste the webhook URL as the endpoint URL. Do this for each mode you use (test and live).
3. Check that these events are selected (click an event name in FluentCart to copy it):
    * `checkout.session.completed`
    * `checkout.session.async_payment_succeeded`
    * `checkout.session.async_payment_failed`
    * `charge.refunded`
    * `refund.updated`
    * `customer.subscription.updated`
    * `customer.subscription.deleted`
    * `invoice.paid`
    * `invoice.payment_failed`

![Screenshot of the Webhook URL, setup steps and the events to select](/images/payments-checkout/stripe-managed-payments/managed-payments-webhook.webp)

4. After you create the endpoint, reveal its signing secret (it starts with `whsec_`) and paste it into the matching **Test** or **Live** webhook signing secret field. Test and live endpoints have different secrets.

## Step 7: Turn On Stripe's Customer Portal

Customers change the card for a subscription in Stripe's customer portal. Activate the portal in Stripe under **Settings → Billing → Customer portal** ([dashboard.stripe.com/settings/billing/portal](https://dashboard.stripe.com/settings/billing/portal)) so the **Update Payment Method** link in your FluentCart customer portal works.

## Step 8: Save, Enable and Test

1. Click **Save Settings** and switch on **Payment Activation**.
2. Put FluentCart in test mode and buy a digital product with Stripe's test card `4242 4242 4242 4242`.
3. Check that the order turns paid in FluentCart, then switch the store to live mode.

::: warning Subscriptions need Gateway Billing
Managed Payments shows at checkout only when [Renewal Billing](/guide/product-types-creation/store-managed-subscriptions) is set to **Gateway Billing**. With Store Billing it is hidden for every cart, one-time carts included.
:::

## What Customers See at Checkout

For a digital cart, the payment list shows the method as **Stripe Checkout**. When the customer selects it, a note reads **Pay securely on Stripe. Tax is added on the next page.** They then complete the payment on a Stripe-hosted page. The page shows Link as the merchant of record. After paying, the customer returns to your receipt page.

The order summary shows **Tax is calculated at payment.** instead of a tax line, and the VAT number field is hidden, because Stripe works out the tax on its own page.

Managed Payments is also hidden when:

* The billing country is one Stripe does not sell to: Ascension Island, China, Cuba, Iran, Kosovo, North Korea, Russia, Syria or Tristan da Cunha.
* The cart charges shipping.
* The cart total is zero.
* The customer is renewing, upgrading or paying early for a subscription that another payment method started.
* The customer is paying an existing order that was started with another payment method.

The reverse also applies. When a customer renews, upgrades or pays early for a subscription that Managed Payments started, or pays an order that was started with it, **Stripe Checkout** is the only payment method shown.

## Orders and Tax

Stripe calculates the tax on its checkout page. When the payment arrives, FluentCart records Stripe's tax on the order, so the order total matches what the customer paid. FluentCart's own tax rates do not apply to Managed Payments orders.

For example, if Stripe adds $7.00 tax on top of a $100 product, the order shows a $107 total. The transaction links to the payment in your Stripe Dashboard.

## Refunds

Refund from the order in FluentCart, in full or in part. Stripe processes the refund. FluentCart records it as refunded as soon as Stripe accepts it, even while Stripe still shows it as pending.

* Refunds you or Stripe make in the Stripe Dashboard reach FluentCart through the webhook. They are recorded once Stripe completes them.
* A refund amount must be a whole number of the currency's smallest unit, such as whole cents.
* Customers can also ask Link for a refund. Stripe can approve eligible requests without asking you. Change this in your Managed Payments settings in Stripe.

## Subscriptions

Stripe bills subscriptions automatically. Renewals, failed payments, cancellations and status changes reach FluentCart through the webhook. Each renewal records its own tax.

* **Sync from gateway** in the subscription's actions menu reloads the subscription from Stripe.
* **Cancel Subscription** stops the subscription at the end of the paid period, or at once if you choose to cancel immediately. A period-end cancel keeps the subscription **Active** and shows **Cancels on** with the end date until then. The cancellation email is sent when it ends.
* Pause, resume, and moving the subscription to another payment method are not available.
* Free trials and signup fees from FluentCart are sent to Stripe.

### Updating the Card from the Customer Portal

A customer changes the card for a Managed Payments subscription in Stripe's customer portal. They start from your FluentCart customer portal and must be signed in.

1. In the FluentCart customer portal, the customer opens the subscription and clicks **Update Payment Method**.
2. The dialog shows **Stripe Managed Payments**. They click **Continue**, and Stripe's customer portal opens in the same tab.
3. They click the pencil next to the subscription's card and choose or add a card. The portal lists every subscription and saved card this customer has on your Stripe account, and customers can also cancel there.
4. They click **Return to** your store name. FluentCart reads the new card from Stripe and shows it on the subscription page.

If the customer closes the tab instead, FluentCart updates the card when Stripe sends the `customer.subscription.updated` webhook.

If the page shows an error:

* **Log in to update your card:** The customer is signed out. They sign in and try again.
* **This link has expired:** They go back to the subscription and click **Update Payment Method** again.
* **Stripe could not open the card update page:** Check that Stripe's customer portal is active and the store mode has a secret key. FluentCart logs the cause on the subscription.

Customers can also manage their purchases at [link.com](https://link.com).

## With and Without FluentCart Pro

The add-on needs only FluentCart. One-time payments, subscriptions, refunds, tax and the customer portal link all work without Pro. Pro adds the features below, and each one works with Managed Payments.

| Feature | Needs | With Managed Payments |
|---|---|---|
| One-time digital products | FluentCart | Works. |
| Subscriptions (Gateway Billing) | FluentCart | Works. Stripe bills each renewal. |
| Full and partial refunds | FluentCart | Works. |
| Update Payment Method | FluentCart | Opens Stripe's customer portal. |
| Installments and signup fees | Pro | Works. Sent to Stripe at checkout. |
| Reactivate a canceled subscription | Pro | Customer pays a new Managed Payments checkout. Not available with Store Billing. |
| Pay remaining installments early | Pro | Customer pays the rest through Managed Payments; the Stripe subscription then ends. |
| Plan upgrades | Pro | An upgrade of a Managed Payments subscription pays through Managed Payments. A Stripe or PayPal subscription cannot upgrade into it. |
| Saved cards | Pro | Hidden when Managed Payments is offered. |
| [Multi-Currency](/guide/store-management/multi-currency-storefront) | Pro | Works. Stripe charges in the currency the customer checks out in. |

## Receipts and Support

**Stripe handles:**

* Payment receipts and invoices, sent from Link. Your Stripe receipt settings do not change them.
* Payment and subscription questions, through Link support.
* Disputes and chargebacks.

**You handle:**

* Questions about your products.
* The FluentCart emails you have turned on: order paid, renewal, renewal reminder, cancellation, plan change, refund and renewal failed.

FluentCart does not send its order-placed, trial-ending, past-due, payment-method-changed or shipping emails for Managed Payments orders. In Stripe's sandbox, Stripe does not send receipt emails.

## Limits

* Digital products only. No shipping.
* Store Billing subscriptions are not supported.
* One Stripe tax code for all products sold through this payment method.
* Up to 90 line items per order.
* The Iranian rial is not supported, so Managed Payments is hidden in that currency. Currencies with three decimal places are refused when the customer tries to pay.
* Stripe Connect accounts are not supported.
* No pause, no resume, and no switching a subscription to another payment method.
* Disputes are handled in Stripe; FluentCart does not record them on the order.

## Troubleshooting

* **Managed Payments is missing at checkout:** Check that the payment method is enabled, a tax code is selected, **Renewal Billing** is **Gateway Billing**, the store mode has keys saved, and every product in the cart is digital with no shipping. Also check the billing country.
* **Standard Stripe disappeared for digital products:** This is intended. When Managed Payments is offered, FluentCart hides the standard Stripe card and saved cards so digital sales go through the merchant of record. Physical carts still use standard Stripe.
* **Orders stay pending after payment:** The webhook is not reaching your store. Check the endpoint URL, the selected events, and that the signing secret is in the field for the current store mode.
* **The order tax looks different from my FluentCart tax rates:** Stripe calculates the tax for Managed Payments orders, so the order shows Stripe's amount.
* **"Your previous payment attempt is still being processed."** The customer started a Stripe payment for this order that has not finished yet. They wait a moment and try again. Starting a second payment for the same order is blocked so the customer is not charged twice.
* **"… is a three-decimal currency and is not supported for payment processing."** The order is in a currency such as KWD or BHD. Use another payment method for that currency.
* **Install & Activate fails with "Failed to install addon":** Your server could not download the add-on. Try again later, or download the zip from the [FluentCart add-ons page](https://fluentcart.com/fluentcart-addons/) and upload it under **Plugins > Add New > Upload Plugin**.
