# Adding Coupons

This section will guide you through the process of adding a new coupon in FluentCart, allowing you to choose between different types of discounts to best suit your promotional campaigns.

## Types of Coupons Available

When creating a new coupon in FluentCart, you have the flexibility to choose between two main types of discounts:

* **Fixed Amount Coupons:** These coupons deduct a specific monetary value (e.g., $10 off) from the total order or eligible items.
* **Percentage Type Coupons:** These coupons apply a percentage-based discount (e.g., 20% off) to the total order or specific items. 

You can select the type that best suits your promotional needs.

## Steps to Add a New Coupon

In your WordPress dashboard, go to **FluentCart Pro** > **Coupons** in the left sidebar. On the **Coupons** page, click the **Add Coupon** button in the top-right corner.

   ![Screenshot of Add Coupon Button](/images/marketing-sales-tools/add-coupon-button.webp) 

This will open the **"Coupons > Add Coupon"** screen, where you can set up and customize your new coupon.

### 1. Basic Information

* **Title:** Enter an internal title for your coupon. This is for your reference and not visible to customers.
* **Code:** This is the actual discount code that customers will enter at checkout (e.g., "HOLIDAY10"). You can type a custom code or click **"Generate Random Code"** to create one automatically.
* **Coupon Priority:** (Optional) Decides the order in which stackable coupons are calculated. The **lower** the number, the higher the priority, so a coupon with priority 1 is applied before one with priority 5.

### 2. Discount Details

Here, you can decide what kind of discount you want to offer.

* **Type:** You can choose between two types:

  * **Fixed:** This takes a specific amount of money off the total, like $5 off.

  * **Percentage:** This takes a percentage off the total, like 10% off.

* **Discount Amount** (Fixed) or **Discount Percentage (%)** (Percentage): Enter the value of your discount, for example 5 for $5 off or 10 for 10% off.
* **Max Discount Amount:** (Optional) The most a customer can save with this coupon. Leave it empty or 0 for no limit. This is especially helpful for **percentage-based** coupons to make sure the discount doesn’t get too large on high-value orders.

### 3. Schedule

On the right side of the screen, a **Summary** card previews the coupon code and its main settings as you fill in the form. Below it, you’ll find the **Schedule** box. This is where you can make your coupon work only for a specific time.

* **Start Date & Time:** Set when you want the coupon to start working.
* **Set end date & time:** Check this box and pick a date and time for the coupon to automatically expire.

   ![Screenshot of Add Coupon Screen (Discount Value)](/images/marketing-sales-tools/discount-value.webp)

### 4. Usage Restrictions

Sometimes, you don’t want a coupon to be used for every single thing in your store. Usage restrictions let you set the "rules" for how and when a discount can be used. This helps you protect your profits while still offering great deals to the right people.

#### Spending Limits

 * **Min Spend Amount:** The smallest order amount the coupon works on.
 * **Max Spend Amount:** The largest order amount the coupon works on. Leave it empty for no limit.
 * **Spend Amount Based On:** Choose what these limits are measured against: **Subtotal (items only)** or **Total (includes shipping & fees)**. New coupons use **Subtotal (items only)**. This choice applies at checkout. On orders you create in the admin, the limits are always checked against the items subtotal.

#### Picking Specific Items

 * **Include Categories** and **Exclude Categories:** You can choose to make a coupon work only for certain groups of products (like "Winter Gear") or keep it from working on others.
 * **Include Products** and **Excluded Products:** Limit the coupon to specific products, or list a product you don't want to discount to exclude it from the deal.

>[!Note]
> Both **published** and **Private** products now appear in the **Include Products** and **Excluded Products** dropdowns. This means you can apply discounts to private (hidden) products too — perfect for VIP-only deals, beta-tester pricing, or invitation-only promotions where the product isn't publicly listed but still needs a working discount.

#### Restricting by User

 * **By Email Address:** You can limit a coupon so only specific people can use it by entering their email addresses here. This is perfect for sending a "thank you" discount to a single loyal customer. Separate several addresses with commas. You can use a wildcard such as `*@company.com` to allow a whole domain, or a regular expression.

### Recurring Coupons 

FluentCart supports recurring discounts (including 100% off) for subscriptions. This means a coupon can apply not just to the first payment, but to every renewal for as long as the subscription remains active.

::: info
A recurring coupon that brings a subscription's payment down to zero works only with Stripe. While such a coupon is in the cart, checkout hides payment methods that can't handle a $0 recurring payment.
:::

#### Make this coupon recurring

Under **Recurring Coupon**, tick **Make this coupon recurring**. The discount then applies automatically on every renewal as well, with no manual work required.

A recurring coupon also works on a plan with a free trial and no signup fee. Nothing is due at checkout, and the discount applies to every renewal after the trial.

#### What Happens with a One-Time Coupon on a Subscription

If you leave **Make this coupon recurring** off, the discount only applies to the first payment. Because payment gateways bill a fixed recurring price, FluentCart handles the discounted first payment differently:

* The customer pays the discounted amount right away as their first payment.
* The gateway's regular billing starts one billing cycle later, when the first full-price renewal is charged.
* During that first cycle the subscription shows as **Trialing** in your admin, even though the customer has already paid. The customer sees it as **Active** in their account.

This is expected behavior, not a free trial. Once the first renewal is charged, the status changes to **Active** in the admin as well. If you want the discount on every renewal instead, turn on **Make this coupon recurring**.

#### Why Use This

 * **Free Team Access:** Give your own staff or testers completely free access to your services.
 * **Sponsor Memberships:** Allow a sponsor to pay for a customer's membership so the customer pays $0 for every renewal.
 * **Influencer Perks:** Create special links for partners that give their followers zero-cost renewals for a set time.
 * **Lifetime Trials:** Launch plans that stay free until you decide to change them manually

>[!Note]
>This feature makes your store more flexible because it doesn't assume every subscription has to make money immediately. It also makes your reports and renewal logic much safer for the long term.

   <!-- TODO(screenshots): usage-restrictions.webp is outdated: it lacks the Spend Amount Based On option and shows the old Per User Limit label (now Per Logged in User Limit); retake the Usage Restrictions and Maximum Discount Uses cards. Update later. -->
   ![Screenshot of Usage Restrictions](/images/marketing-sales-tools/usage-restrictions.webp)

### 5. Maximum Discount Uses

Control how many times the coupon can be used.

* **Total Limit:** Enter the maximum number of times this coupon can be used across all customers. Enter "0" for unlimited usage.
* **Per Logged in User Limit:** The maximum number of times one logged-in customer can use the coupon. Enter 0 (or leave it empty) for no limit. When you set a limit, the coupon only works for logged-in shoppers, and guests see **You Need To be logged in**.

### 6. Additional Information

* **Status:** 
  * **Active:** The coupon is live and can be used right away.
  * **Disabled:** The coupon is turned off and cannot be used.
  * **Expired:** Marks the coupon as expired. FluentCart doesn't switch a coupon to **Expired** on its own when time runs out; a coupon past its end date simply stops working at checkout.
* **Internal Notes:** (Optional) You can leave a private note for yourself here, like "This coupon is for our newsletter subscribers."
* **Stackable:** If you select **Yes**, customers can use this coupon with other coupons in the same purchase. If you select **No**, it can only be used by itself.

    ![Screenshot of Add Coupon Screen (Fixed Type)](/images/marketing-sales-tools/additional-info.webp)

## Saving Your Coupon

When you're done, click **Create** in the **Unsaved Changes** bar at the top of the page (or **Update** when editing an existing coupon).

## Editing or Deleting a Coupon

After you've created coupons, you can always go back to change their settings or remove them completely.

First, find the coupon you want to manage in your coupons list. On the far right side of that coupon's row, under the **Actions** column, click the **three-dot** icon. A small menu will pop up with two options:

* **Edit:** Choose this to open the settings for that coupon. You can then make any changes you need and save them.
* **Delete:** Choose this to permanently remove the coupon. A confirmation window will likely appear to make sure you don't delete it by accident.


    ![Screenshot of Edit or Delete existing Coupons](/images/marketing-sales-tools/edit-delete-coupons.webp)

## Applying Coupons via URL

You can pre-apply a coupon by adding the `coupons` parameter to a product URL. When a customer clicks the link, the coupon is automatically applied to their cart and they land on the checkout page ready to pay — no need to manually enter a code.

This is useful for promotional links, email campaigns, or affiliate partnerships.

### Single Coupon

Add the `coupons` parameter with the coupon code as the value:

```
https://yourdomain.com/?fluent-cart=instant_checkout&item_id=209&quantity=1&coupons=SUMMER20
```

### Multiple Coupons

To apply more than one coupon, pass the codes as comma-separated values:

```
https://yourdomain.com/?fluent-cart=instant_checkout&item_id=209&quantity=1&coupons=CODE1,CODE2
```

### URL Parameters

| Parameter | Description |
|---|---|
| `fluent-cart` | Must be set to `instant_checkout` |
| `item_id` | The product variation ID |
| `quantity` | Number of items (default: 1) |
| `coupons` | One or more coupon codes, separated by commas |

>[!Note]
> This feature is not supported in the **Modal (popup) Checkout**.

### When a URL Coupon Is Rejected

A coupon in a URL can still fail the same checks as one typed in by hand. It may have expired, hit its usage limit, or not apply to the items in the cart.

When that happens, the customer lands on checkout and sees a notice explaining why the coupon did not apply, instead of a silently full-price cart. The order total stays correct, and they can still complete the purchase or enter a different code.

::: info
This makes expired campaign links much easier to spot. If customers report that a promotional link "isn't working," the notice on the checkout page tells you exactly which check the coupon failed.
:::
