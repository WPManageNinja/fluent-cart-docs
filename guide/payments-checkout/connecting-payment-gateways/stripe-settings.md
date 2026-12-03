# Stripe Settings

Stripe is a powerful and globally recognized payment platform that allows you to securely accept credit cards, debit cards, and various other payment methods through a single, seamless integration.

This guide will walk you through connecting your Stripe account to FluentCart to begin accepting payments.

## Step 1: Accessing Stripe Settings

1.  From your WordPress dashboard, navigate to **FluentCart > Settings** (shown as **FluentCart Pro** if you have Pro active).
2.  Click on the **Payment Settings** tab.
3.  Locate **Stripe** in the list of payment gateways and click the **Manage** button next to it.

## Step 2: Connect Your Stripe Account

The Stripe settings page allows you to connect your store in both Test and Live modes. You must select the appropriate mode before initiating the connection.

* **Test Mode Warning:** If your store is currently in Test mode, a banner will remind you to switch to Live mode for real transactions.

* **Select Credentials Mode:**
    * **Test credentials:** Select this tab if you want to connect your Stripe account in Test Mode. This is perfect for testing your checkout flow without processing real payments.
    * **Live credentials:** Select this tab when you are ready to start accepting real payments from customers.

* **Connect with Stripe:** After selecting the appropriate tab (Test or Live), click **Connect with Stripe**. This will redirect you to Stripe's website, where you will be prompted to log in and authorize the connection with FluentCart. This is a secure process that automatically syncs your account for the selected mode.

::: info
FluentCart securely stores your Stripe connection information using a salt key encryption method. This ensures your informations remain fully encrypted in the database and protected from unauthorized access.
:::

## Step 3: Choose Your Checkout Mode

FluentCart gives you two different ways for customers to pay. Under **Checkout Mode**, choose:

 * **Embedded checkout (Recommended):** Renders the payment form inside your checkout page, so the customer stays on your website.
 * **Stripe Hosted Checkout:** Redirects the customer to a payment page hosted by **Stripe**. Use it if you accept bank transfers, or if a payment method you enabled in Stripe does not appear on the embedded form. The `checkout.session.completed` webhook event is only sent in this mode.

![Screenshot of Stripe Settings Page](/images/payments-checkout/stripe-payment/stripe-settings.webp)

::: info
Embedded checkout automatically matches your storefront's [Appearance](/guide/settings-configuration/appearance) colors when you use **Inherit from the active theme** or **Customize**, both on the card fields and on the Card, Bank, Cash App Pay, and Klarna payment-method tabs. If your theme only publishes its palette as CSS variables that Stripe's payment form cannot read, the fields keep Stripe's own default look instead.
:::

### Hosted Checkout Customizations

If you pick Stripe Hosted checkout, an additional control appears to help you tailor the payment page.

* **Submit Button Label:** This sets the wording Stripe uses on the payment button and the supporting copy around it.
  - Choose Automatic (Pay / Subscribe) to let Stripe decide the best fit based on the purchase.
  - Alternatively, pick Pay, Book, Donate, or Subscribe to precisely match how you sell.

> [!Note]
> Not every label suits every purchase. A one-time order can use Pay, Book, or Donate, while a subscription uses Subscribe or Donate. If the chosen label does not apply, Stripe will intelligently fall back to its own wording to avoid misleading the customer.

#### Itemized Orders on Hosted Checkout

Hosted checkout also itemizes the order automatically. Instead of seeing one combined line named after your store, customers see each product they are buying, plus separate lines for shipping and tax. 

Subscriptions break out their parts the same way—meaning a setup fee, a one-time add-on, and the recurring plan each appear under their own name. If an order cannot be broken down exactly, FluentCart falls back to a single combined line to ensure the correct total is always charged.

>[!Note]
> The Submit Button Label setting only reaches Stripe Hosted checkout. Embedded checkout renders on your own site, so its button text comes directly from your Cart & Checkout Settings.

![Submit Button](/images/payments-checkout/stripe-payment/submit-button-label-3.webp)

## Step 4: Configure Webhooks

Webhooks are essential for the integration to function correctly. They allow Stripe to send real-time notifications to your store about payment events, such as successful charges, refunds, and subscription updates.

1.  **Copy Your Webhook URL:** On the FluentCart Stripe settings page, you will see your unique **Webhook URL**. **Copy** this **URL** to your clipboard.
2.  **Configure in Stripe:** Click the **Add endpoint** link under **How to configure?** on the FluentCart Stripe page. It opens Stripe's **Create an event destination** page with FluentCart's events already selected.

3. **Check the Important Events:** Make sure the events below are ticked, then click **Continue**.

The Events recommended by FluentCart are briefly explained below:

 * **checkout.session.completed:** The customer finished checkout, and the order is ready to process.
 * **charge.refunded:** A completed payment has been refunded to the customer.
 * **charge.refund.updated:** Details of a refund were updated (like the amount or reason).
 * **charge.succeeded:** The customer’s payment went through successfully.
 * **invoice.paid:** A subscription invoice was paid by the customer.
 * **invoice.payment_failed:** A subscription invoice payment failed (e.g., card declined).
 * **customer.subscription.deleted:** The customer canceled their subscription.
 * **customer.subscription.updated:** The customer’s subscription was changed (e.g., upgraded or downgraded).
 * **setup_intent.succeeded:** A card was saved for future payments without an immediate charge (for example, a card a customer adds from their account).

Once the suggested **Webhook Events** are selected, click the **Continue** button.

<!-- TODO(screenshots): select-events.webp is outdated: it shows the manual All events tab with 8 selected events; retake after opening the pre-filled Add endpoint link from FluentCart (Selected events tab, 14 events pre-selected). Update later. -->
   ![Screenshot of Stripe Settings Page](/images/payments-checkout/stripe-payment/select-events.webp)

Then, select the **Webhook endpoint** and again click the **Continue** button.

   ![Screenshot of Stripe Settings Page](/images/payments-checkout/stripe-payment/webhook-endpoint.webp)

Next, type a destination name, **paste** the **webhook URL** you copied earlier into the **Endpoint URL** field, and then click the “**Create Destination**” button.

   ![Screenshot of Stripe Settings Page](/images/payments-checkout/stripe-payment/create-destination.webp)

## Step 5: Activate and Save

1.  **Payment Activation:** Back on the **FluentCart Stripe settings** page, ensure the **Payment Activation** toggle at the top right is switched on.
2.  **Save Settings:** Click the **Save Settings** button at the bottom to finalize the setup.

Your store is now configured to securely accept payments through Stripe.

> [!Note]
> You can also connect your Stripe account by adding your API keys directly to your site's `wp-config.php` file for more secure setup. For detailed instructions on this advanced method, please see our guide on [**Configuring Stripe via wp-config.php**](/guide/payments-checkout/connecting-payment-gateways/configure-stripe-via-wpconfig).

## Selling Digital Products with Stripe Managed Payments

If you also enable the [Stripe Managed Payments](/guide/payments-checkout/connecting-payment-gateways/stripe-managed-payments-settings) add-on, Stripe sells your digital products as merchant of record. The two payment methods split your carts:

* **Every item is digital and the cart has no shipping:** Managed Payments shows (customers see it as **Stripe Checkout**), and the standard Stripe card form and saved cards are hidden.
* **The cart has a physical or service item, or charges shipping:** Standard Stripe shows as usual, and Managed Payments is hidden.

Managed Payments uses its own API keys and webhook, so your standard Stripe connection stays as it is.

## Switching Away from Stripe on a Retried Order

When a customer goes back to a pending order and picks a different payment method, FluentCart first cancels the earlier Stripe card payment, so it cannot be charged later. If that payment is still processing, the customer sees **Your previous payment attempt is still being processed. Please wait a moment before trying again — do not resubmit.** and can try again shortly.

If the Stripe secret key for that mode was removed, or the store is now connected to a different Stripe account, FluentCart cannot cancel the earlier payment. It lets the customer switch anyway and adds a warning to the order's activity log. If that earlier payment is ever charged, refund it in the Stripe Dashboard.

## Letting Customers Save Their Card

Stripe is one of the two gateways, with PayPal, behind the **Saved Payment Methods** feature in **FluentCart Pro**, which lets logged-in customers keep a card on file and pay with it in a single step next time.

Your store never stores the card itself. Stripe keeps it and returns a token, which is charged only for an order the customer places or a subscription they already signed up for. At checkout, customers tick **Save this card for faster checkout next time** to opt in. The box is unticked unless you turn on **Pre-select it at checkout**. Customers can remove a saved card whenever they want.

The feature is off until you tick **Enable saved payment methods** in [Cart & Checkout Settings](/guide/settings-configuration/cart-checkout-settings). Once it is on, the card a customer marks as their default is also used for their subscription renewals, so updating it in one place keeps their recurring payments running.

Saved cards are hidden on carts where [Stripe Managed Payments](/guide/payments-checkout/connecting-payment-gateways/stripe-managed-payments-settings) is offered, so digital sales go through the merchant of record.
