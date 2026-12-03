# Tax & Duties Overview

FluentCart’s **Tax & Duties** section is a powerful tool designed to help you manage your store’s taxes with ease and accuracy. Staying compliant with tax laws is essential for any business, and these settings give you the flexibility to handle everything from simple sales tax to complex international VAT rules.

Setting up your taxes is a straightforward, two-part process:

1.  **First, you set the global rules.** On the **Configuration** page, you decide how taxes work across your store: whether tax is on, whether prices include tax, which address is used, and how tax is displayed.
2.  **Next, you set the specific rates.** On the **Rates** page, you define the tax percentages for each country, state, or province you sell to, and add tax classes (for example Reduced or Zero) with the **+** button next to the class tabs.

There are two ways to set up tax in FluentCart:

* **During install** — the **Tax** step of the onboarding wizard walks you through the basics (enable tax, choose inclusive/exclusive pricing, pick your EU strategy if applicable, enter your VAT/Tax ID). It's a fast way to get to a working baseline before you open the store.
* **From Tax Settings at any time** — open **FluentCart → Settings → Tax Settings** to configure or change everything afterwards. This is where you'll spend most of your time as your tax obligations evolve.

This section contains the full set of guides for working from Tax Settings:

* [**Configuring Tax:**](/guide/tax-&-duties/configuration-and-classes) Set your store’s main tax rules, and configure VAT reverse-charge behaviour.
* [**Setting Up Tax Rates:**](/guide/tax-&-duties/tax-rates) Enable the regions you collect in, manage tax classes, set per-class rates, and add product or shipping overrides at the country, state, city, or postcode level.
* [**Tax Filing Feature:**](/guide/tax-&-duties/tax-filing) Review the taxes you've collected and mark filings as complete.

::: info Selling to EU Customers?
If your store sells to customers in the European Union, VAT compliance requires additional setup beyond the standard tax rates. FluentCart provides a dedicated EU VAT configuration with three collection strategies — **OSS (One-Stop Shop)**, **Home Country**, and **Specific Country** — so you can match your exact registration obligations.

[**European Union (EU) VAT →**](/guide/tax-&-duties/european-union-vat)
:::

## When a Payment Method Collects the Tax

Some payment methods sell as **merchant of record** and calculate the tax themselves, such as [Stripe Managed Payments](/guide/payments-checkout/connecting-payment-gateways/stripe-managed-payments-settings). When the customer picks one of these at checkout, FluentCart changes the checkout:

* FluentCart adds no tax from your rates. The order summary shows **Tax is calculated at payment.** instead.
* The VAT number field is hidden and not required.
* The summary updates when the customer switches payment method, and FluentCart's tax returns for a method that does not collect tax.

If the tax changes because the customer switched method after the page was priced, checkout stops and asks them to review the order and place it again. Their entered details and order note are kept.

Carts where no offered payment method collects tax, or stores with tax turned off, are not affected.

By following these guides, you can create a flexible and automated tax system that keeps your store compliant and your checkout process seamless for customers.