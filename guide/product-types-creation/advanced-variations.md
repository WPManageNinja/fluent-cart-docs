# Advanced Variations

When a single product comes in many combinations, like a hoodie sold in five colors across four sizes, listing each version by hand quickly becomes tedious. **Advanced Variations** solves this by letting you define the option dimensions once and letting FluentCart build every combination for you. You set up reusable attributes such as Color, Size, or Material, pick the values that apply to a product, and FluentCart generates the full variant matrix automatically.

This guide walks you through the complete journey: understanding how the feature works, setting up your global attributes and terms, creating a new product with Advanced Variations, and switching an existing product over to it.

<YouTubeEmbed id="J0H9UoJ4XCE" />

## Understanding Advanced Variations

It helps to know how Advanced Variations differs from Simple Variations before you start.

With **Simple Variations**, you build each variant by hand and name it yourself, such as "Red / Small" or "Blue / Large". This works well for a handful of versions. With **Advanced Variations**, you instead define the dimensions (Color, Size) and their values (Red, Blue, Small, Large), and FluentCart creates every possible combination for you.

Here is what makes Advanced Variations powerful:

* **Attributes are global and reusable.** You set up an attribute like Color once under **Products > Attributes**, then reuse it across as many products as you need. Update it in one place and it stays consistent everywhere.
* **The variant matrix builds itself.** Once you choose your options and values, FluentCart generates every combination automatically, so you never have to type "Red / Small", "Red / Large", "Blue / Small", and so on.
* **Color and image swatches are supported.** Beyond plain text options, you can present values as color swatches or image thumbnails, giving customers a richer way to choose on your storefront.

<YouTubeEmbed id="NuphNzpv75g" />

::: info
Advanced Variations shines when a product has two or more dimensions that combine, like color and size. If your product only has one dimension and a few versions, [Simple Variations](/guide/product-types-creation/creating-physical-products) is quicker to set up.
:::

## Setting Up Attributes and Terms

Before a product can use Advanced Variations, the attributes it relies on need to exist. Two building blocks are involved:

* **Attributes** are the option dimensions themselves, such as Color, Size, or Material.
* **Terms** are the individual values inside an attribute, such as Red, Blue, and Green inside Color.

You manage both from one central screen, and anything you create here becomes available to every product in your store.

### Accessing Attributes and Terms

First, open the attributes manager from your WordPress dashboard. Navigate to **FluentCart Pro > Products**, then click **Attributes** in the submenu.

![Screenshot of the FluentCart Products menu with the Attributes item highlighted](/images/product-types-creation/advanced-variations/advanced-variation-0.webp)

This opens the **Attributes & Terms** screen. The left panel lists every attribute group in your store, each showing its type, styling, and term count. Selecting a group loads its terms on the right, where you can review, add, or remove values.

### Creating an Attribute Group

To create a new attribute, click the **+** icon next to the **Attributes** heading in the left panel. The **Add new attribute group** modal opens with three fields to fill in.

![Screenshot of the Styling dropdown showing Dropdown and Button](/images/product-types-creation/advanced-variations/advanced-variation-2.webp)

Here is what each field does:

* **Group Title:** *(Required)* The name of the attribute, such as "Color" or "Size". This label appears in the product editor and on your storefront.
* **Attribute Type:** Sets how the values are represented. Open the dropdown to choose one:
  * **Options:** Plain text values, ideal for things like Size or Material.
  * **Color:** Color swatches, where each term carries a hex color value.
  * **Image:** Image thumbnails, where each term carries an image.
* **Styling:** Controls how the values appear on the product page:
  * **Button:** Values display as clickable buttons (the most common choice).
  * **Dropdown:** Values display in a dropdown select menu.

![Screenshot of the Attribute Type dropdown showing Options, Color, and Image](/images/product-types-creation/advanced-variations/advanced-variation-3.webp)


Once all three fields are set, click **Add Group** to save your new attribute.

### Adding Terms to an Attribute Group

With your attribute created, the next step is to fill it with terms, the actual values customers will pick from.

Follow these steps to add terms:

1. Click the attribute group in the left panel to select it. Its current terms load on the right.
2. Click **+ Add Terms** at the bottom of the terms list.
3. An inline input row appears. Type the term title, for example "Cotton".
4. Click **+ Add more** to keep adding terms without leaving the panel.
5. Click **Save** in the top right to apply your changes.

![Screenshot of the Material attribute with an inline term input row and the Add more and Save controls](/images/product-types-creation/advanced-variations/advanced-variation-4.webp)

You can rename a term with the pencil icon or remove it with the trash icon beside each row.

> **📝 Note:** Drag the handle on the left of any term to reorder it. The order you set here is the order customers see on your storefront.

## Creating a New Product with Advanced Variations

With your attributes and terms ready, you can build a product around them. The flow starts from the Products list, exactly like any other product type.

### Step 1: Create the Product

First, start a new product and tell FluentCart it will use Advanced Variations.

1. From your WordPress dashboard, navigate to **FluentCart Pro > Products**.
2. Click the **Add Product** button at the top right of the Products screen.

![Screenshot of the Add New Product modal with the Variation Type dropdown open and Advanced Variations selected](/images/product-types-creation/advanced-variations/advanced-variation-1.webp)

3. In the **Add New Product** modal, enter the **Product Title**.
4. Open the **Variation Type** dropdown and select **Advanced Variations**.
5. Click **Add Product**. FluentCart creates the product and opens its edit screen.

![Screenshot of the Products list with the Add Product button highlighted](/images/product-types-creation/advanced-variations/advanced-variation-5.webp)

### Step 2: Add Options in the Pricing Panel

On the product edit screen, scroll to the **Pricing** panel. Because no options have been assigned yet, it shows "No options added yet" along with a button to get started.

![Screenshot of the Pricing panel in Advanced Variations mode showing the empty state](/images/product-types-creation/advanced-variations/advanced-variation-6.webp)

Now add your first option dimension:

1. Click **+ Add options like size or color**. A new option row appears with an **Option name** and **Option values** field.
2. Click **Option name** and either select an existing attribute from the list, or click **+ Create new attribute group** to define one without leaving the page.

![Screenshot of the option row showing the Option name field and the Create new attribute group link](/images/product-types-creation/advanced-variations/advanced-variation-7.webp)

3. Click **Option values** and check the terms you want this product to offer. You do not have to include every term from the attribute, just the ones that apply to this product.
4. For a **Color** attribute, a color picker appears when you add a new value. Pick from the preset swatches or enter a hex code directly, then add it.
5. To add another dimension, such as Size alongside Color, click **+ Add more** and repeat the steps above.
6. When your options and values look right, click **Save**. FluentCart generates the full variant matrix automatically.

::: info
After saving, every generated variant appears in the variant editor, where you can set individual prices, upload variation images, manage inventory, and assign SKUs. For a full field-by-field walkthrough, see [Configuring Product Pricing](/guide/product-types-creation/configuring-product-pricing).
:::

## Switching an Existing Product to Advanced Variations

You can convert a product that currently uses **Simple** or **Simple Variations** pricing over to **Advanced Variations** at any time. Before you do, understand that this is a permanent, one-way change.

::: warning
Switching to Advanced Variations permanently deletes the product's current pricing setup, whether that is a plain **Simple** price or a set of **Simple Variations**. This cannot be undone, and you cannot switch back afterward.
:::

To switch an existing product, follow these steps:

1. Open the product on its edit screen and scroll to the **Pricing** panel.
2. Click the variation type dropdown at the top right of the panel. It currently shows your active type, such as "Simple" or "Simple Variations".
3. Select **Advanced Variations** from the dropdown.

   ![Screenshot of an existing product Pricing panel with the variation type dropdown open and Advanced Variations highlighted](/images/product-types-creation/advanced-variations/advanced-variation-8.webp)

4. A **Confirm Delete!** dialog appears. Read the warning carefully.
5. Type `proceed` exactly into the text field. The confirm button stays disabled until you do.
6. Click **Yes, Delete!** to confirm the switch.

   ![Screenshot of the Confirm Delete dialog with proceed typed in the field and the Yes, Delete button](/images/product-types-creation/advanced-variations/advanced-variation-9.webp)

Once confirmed, the old variations are removed and the Pricing panel resets to the Advanced Variations empty state. From here, follow [Step 2: Add Options in the Pricing Panel](#step-2-add-options-in-the-pricing-panel) to build out your new attribute-based options.

## Bulk Editing Variants (Group Edit)

A large variant matrix often needs the same change applied to many variants at once, like raising the price of every Red variant or restocking all Cotton ones. **Group Edit** handles this: instead of opening variants one by one, you edit a whole attribute group in a single pass and choose exactly which variants the change touches.

### Opening Group Edit

Group Edit lives inside the variant editing drawer:

1. On the product edit screen, scroll to the **Pricing** panel and click any variant to open the **Pricing** drawer.
2. At the top of the drawer, above the variant list, you'll see one group button per attribute value (for example, one per Color). Each button carries a small edit icon.
3. Click the group you want to edit. The drawer switches to group-edit mode.

<!-- TODO(screenshot): add guide/public/images/product-types-creation/advanced-variations/advanced-variation-group-edit.webp, then restore:
![Screenshot of the Pricing drawer showing the group-edit buttons above the variant list](/images/product-types-creation/advanced-variations/advanced-variation-group-edit.webp)
-->

### The Editing Group Summary Bar

In group-edit mode, a summary bar labeled **Editing group:** appears with the group's name, and it gives you everything you need to scope the update:

* **Inline variant list:** Every variant in the group is listed right in the summary bar by its attribute combination, so you always know exactly what the edit covers.
* **Per-variant checkboxes:** Each listed variant has a checkbox, and all of them start selected. Uncheck any variant to exclude it from the bulk update.
* **Live count:** The hint under the group name reads "Changes will apply to X of Y variants in this group." and updates as you check and uncheck variants.

### Applying the Bulk Update

With your variants selected, fill in only the fields you want to change. The group-edit form covers:

* **Price:** The selling price and compare-at price.
* **Inventory:** Stock management fields for the selected variants.
* **Shipping:** Shipping settings that apply per variant.
* **Tax Class:** Visible only when tax is enabled for your store.
* **Payment type and billing:** Switch the selected variants between one-time pricing and subscription pricing, along with the billing details that go with it.

When everything looks right, click **Update X variants** at the bottom of the form. The button always shows how many variants are about to change, and fields you leave untouched keep each variant's existing value.

> **📝 Note:** The update needs at least one selected variant and at least one filled-in field. If either is missing, FluentCart shows an error instead of saving, so you cannot accidentally blank out a whole group.

> **📝 Note:** Switching the selected variants to subscription pricing requires a valid billing interval in the same update. Without one, FluentCart rejects the whole operation with "A valid billing interval is required for subscription variants." and no variant in the group is changed.

Clicking **Cancel** leaves group-edit mode and returns you to the regular single-variant view without applying anything.

## Repairing Older Advanced Variation Products

If you created advanced variation products on FluentCart 1.0.3 to 1.7.0, some variations may have lost their links to their attribute options. FluentCart 2.3.5 adds a WP-CLI command that restores those links:

```bash
wp fluent_cart repair_variation_links
```

* Add `--dry-run` to see what would change before the command writes anything.
* Add `--product=<id>` to repair one product only.

## How Advanced Variations Appear to Customers

Once your product is published, all the attributes you configured turn into interactive selectors on the storefront. Each attribute renders in the style you chose, so customers can mix and match options to land on the exact variant they want.

![Screenshot of a storefront product page showing Images, Material, and Size attribute selectors for a Reglan Tshirt](/images/product-types-creation/advanced-variations/tg_image_1025992249.webp)

In this example, the **Reglan Tshirt** uses three attributes, and here is how each one behaves for the customer:

* **Images:** An image-type attribute appears as clickable photo swatches, with the selected value named beside the label (for example, "Images : Sand Olive"). Picking a swatch updates the main product image so shoppers see exactly what they are choosing.
* **Material:** An options-type attribute styled as buttons (Cotton, Polyester). The customer taps one to make their selection.
* **Size:** Another button-styled attribute (XS through XXL), letting the customer pick a size in a single click.

A few details work together to keep the experience clear:

* **Price range:** Before a full combination is selected, the product shows a range (for example, `$7.00 - $15.00`) that spans your lowest and highest variant prices.
* **Live price update:** As the customer settles on a combination, the displayed price updates to match that specific variant.
* **Add to cart:** Once a valid combination is selected, the customer can set a quantity and use **Buy Now** or **Add To Cart** to purchase that exact variant.

> **📝 Note:** The way each attribute looks on the storefront comes straight from its **Attribute Type** and **Styling** settings. Revisit [Creating an Attribute Group](#creating-an-attribute-group) if you want to switch an attribute between buttons, a dropdown, color swatches, or image swatches.

Your product is now running on Advanced Variations, ready for you to assign attributes and let FluentCart generate every combination for you.
