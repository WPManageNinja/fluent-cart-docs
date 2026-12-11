# Using Gutenberg Blocks

FluentCart provides a powerful set of dedicated blocks for the WordPress block editor (Gutenberg), allowing you to build and customize your e-commerce pages with ease. Instead of being limited to predefined layouts, you can use these blocks to create a fully custom shop page, display specific products, and add e-commerce functionalities anywhere on your site.

This guide will walk you through the different methods you can use to design your shop, product, and checkout pages.

## Building with FluentCart Blocks

The easiest and most flexible way to build your store is with FluentCart's dedicated blocks. These act like building bricks, allowing you to add e-commerce features to any page or post in the WordPress editor.

### Accessing FluentCart Blocks

 1. From your WordPress dashboard, open any **page** or **post**.
 2. Click the **plus icon (+)** to open the block inserter.
 3. Scroll down to find the **FluentCart** and **FluentCart Buttons** categories, or simply search for the block you need.

You will see all the blocks listed below. Here is a fast look at all the FluentCart tools you can use in Gutenberg:

 * Products
 * Product Title
 * Product Description
 * Product Search
 * Product Carousel
 * Customer Dashboard
 * Product Card
 * Product Image
 * Sale Badge
 * Product Info
 * Price Range
 * Mini Cart
 * Buy Now Button
 * Add to Cart Button
 * Buy Section
 * Checkout
 * Product Categories List
 * Excerpt
 * Product Package Description
 * Product Gallery
 * Product SKU
 * Stock
 * Tabs
 * Product Reviews
 * Rating Summary with Review
 * Review List
 * Product Rating
 * Write a Review
 * Review Form
 * Currency Switcher


### 1. Products 

This is the main tool for building your shop pages using the WordPress block editor. It displays your inventory in a professional grid layout.

  * **Paginator:** Choose your pagination style, such as Scroll (for infinite loading) or Numbers (for standard pages). You can also use the slider to set how many products show up per page.
  * **Product Grid Options:** Set the View Mode to Grid and pick a Price Format, such as "Starts From" for products with multiple prices. You can also adjust the Product Per Row to decide how many items sit side-by-side.
  * **Filter Option:** You can toggle Enable Filter to let customers sort products easily. You can also turn on Default Filter to manage the starting order of your items.
  * **Attribute Filters:** Inside the filter settings, switch on Attribute Filters, choose which attributes to offer (for example Color and Size), and decide whether to show product counts and empty values. Shoppers can then narrow the shop by those options.
  * **Card Layouts and Masonry:** The product card inside the block can use the **Classic**, **Compact**, **Floating**, or **Framed** layout, and **Masonry** staggers the cards in the grid. The same card also shows swatches for a product's options. See [Product Card Layouts, Swatches, and Attribute Filters](/guide/customization-and-themes/product-card-layouts) for what each does. The Product Carousel, Related Products, and Product Card blocks use the same layouts.
  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling to the product block.


   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/accessing-fluentcart-blocks.webp)

### 2. Product Title 

This block displays the name of your product, pulling data automatically to keep your page accurate. It is a standalone tool, allowing you to place and style the title independently in your custom designs. Here you control how your product name behaves in the editor.

  * **Settings:** Toggle Make title a link if you want customers to be able to click the product name to visit its specific page. You can also enable Open in new tab so customers don't lose the page they are currently browsing.
  * **Typography & Alignment:** Use the block toolbar or sidebar to change the text alignment, adjust the font size, and pick a color that matches your brand.
  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling or specific font effects to the product title.

### 3. Product Description 

This block is used to display the full, detailed description of your product, providing customers with all the information they need to make a purchase. It pulls data directly from your product settings to ensure your site stays up to date automatically.

**Product Settings:** Use the settings tab (gear icon) to choose which product's details to show.

 * **Select Product:** Click this button to search your inventory and pick the specific item whose full description you want to feature on the page.

**Style Tab:** Click the style tab (half-moon icon) to customize the visual look of your text.

 * **Color:** You have granular control to set individual colors for the Text, the Background of the description area, and any Links included in the content.
 * **Typography:** Adjust the Font Size (from Small to Extra Large) and Line Height to make sure your product details are easy for customers to read.
 * **Dimensions:** Use the Padding and Margin sliders to perfectly space the description within your page layout.
 * **Border & Shadow:** Add specialized borders or shadow effects to the description container to make the information pop.

**Additional CSS Class(es):** Enter custom code here if you want to add unique styling or specialized formatting to the product description block.


   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-description.webp)


### 4. Product Search 

The Product Search block helps customers quickly find specific items in your store. Instead of browsing through many products, users can simply type what they’re looking for and get instant results.

You can add this block from the editor by selecting the magnifying glass icon under the FluentCart section.

**Block Settings:** When you click on the search bar in your editor, the right-hand sidebar gives you several options to control how the search behaves:

 * **Searchbar Behavior:** Choose whether search results open in a New Tab or the Current Tab.
 * **Category Filtering:** Enable this option to allow customers to filter their search by product categories.
 * **Link With Shop App:** Turn this on to connect the search bar with your Shop App settings for a more integrated experience.
 * **Advanced Settings:** Standard block options for layout and design customization.
 * **Additional CSS Class(es):** Add custom CSS classes if you want to modify the search bar’s style, such as colors, borders, or width.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-search.webp)

### 5. Product Carousel 

The Product Carousel block is a dynamic tool for highlighting your best-selling or newest items in an interactive, sliding row. It is perfect for homepages or landing pages where you want to showcase multiple products in a limited space without overwhelming your shoppers.

  * **Product Selection:** Click the Select Product button to search for and pick the specific items you want to feature. You can easily manage your choices under the Selected products list.
  * **Layout:** Use the Slides per view slider to decide exactly how many products sit side-by-side on the screen at one time (for example, setting it to 4).
  * **Behavior:** This section gives you full control over the movement. You can toggle Autoplay for automatic sliding, enable an Infinite loop for continuous scrolling, and choose to Show arrows or Show Pagination (using styles like Fraction or Dots) to help customers navigate through your items.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, like specialized borders or shadow effects, to the carousel container.

> **Tip:** Use the Product Carousel block at the top of your homepage to highlight your best-selling items with high-quality imagery to grab attention immediately.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-carousel.webp)

### 6. Customer Dashboard 

This block is the "home base" for your customers. It acts as a personalized portal where they can manage every part of their relationship with your store, from viewing past orders to updating their own addresses.

**Settings:** Here you can place the dashboard on any page to give your users instant access to their account.

**Layout:** In the editor, you will see the dashboard organized with a clean sidebar menu that helps customers navigate between different sections like their Purchase History, Licenses, and Downloads.

> **Setup Tip:** For this block to work correctly, you must ensure you have assigned the Customer Dashboard page under **FluentCart Pro > Settings > Pages Setup**.

**Key Sections Your Customers Will See:**

  * **Purchase History:** A complete list of all past orders including unique identifiers like #INV-6, the date of purchase, and the current status (such as "Completed" or "Processing").
  * **Subscription Plans:** A dedicated area where customers can view their active or canceled recurring plans and check upcoming renewal dates.
  * **Managing Licenses:** Perfect for digital products, this section lets users see their license keys and how many sites they are currently using them on.
  * **Downloads:** A central place for customers to find every digital file they have bought, such as e-books or software updates.
  * **Profile & Address Settings:** This allows shoppers to keep their contact information and shipping addresses up-to-date without needing to contact your support team.

  * **Additional CSS Class(es):** Use this section to add custom code if you want to change the colors or spacing of the dashboard to match your theme perfectly.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/customer-dashboard.webp)

### 7. Product Card 

If you want to highlight one specific item on a special page—like a "Deal of the Day"—the Product Card block is the perfect tool. It puts a single product into a beautiful, standalone card that includes the featured image, price, and an "Add to Cart" button all in one neat package.

You can find this block in the FluentCart section of your editor, represented by a small card icon.

**Block Settings:** Here you can control exactly which product shows up and how the card is sized.

  * **Product Selection:** Use the Product dropdown to search for and pick the specific item you want to feature.
  * **Query type:** This determines how the block pulls information; leaving it on Default is usually best for a single card.
  * **Price Format:** You can set the price to show as "Starts From," which is very helpful if the product has different versions with different prices.
  * **Card Sizing:** You can fully control the size by choosing Custom Width and using the slider to make the card wider or narrower to fit your layout (e.g., setting it to 216 pixels).

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, like special shadows or borders, to your product card.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-card.webp)

### 8. Product Image 

This block allows you to showcase the visual identity of your products anywhere on your site. It renders the featured image of a specific product, making it an essential tool for building custom landing pages or highlighted product sections.

**Settings:** Here you can control which product visual appears in the block.

  * **Query type:** Choose how the block identifies which image to display, such as using a Custom selection to pick a specific item.
  * **Select Product:** Click this button to open a search and select the exact product whose image you want to feature.
  * **Product Title:** This area displays the name of the product you have currently selected (e.g., "Perfume") so you can easily verify you've picked the right one.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, like custom borders, shadows, or hover effects to your product image.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-image.webp)

### 9. Sale Badge 

The Sale Badge block is a must-have for any store looking to boost conversions by highlighting special deals. It automatically displays a label or a discount percentage over your items whenever they are on sale, making it easy for customers to spot a bargain at a glance.

**Badge Settings:** Use the settings tab (gear icon) to control how your promotional labels behave.

  * **Badge Text:** Type in your own custom message like "Sale!", "Hot Deal", or "Clearance" to display when you aren't using percentages.
  * **Show Discount Percentage:** Toggle this on to let the block do the math for you, showing customers exactly how much they save (e.g., -20%).
  * **Percentage Format:** If you use percentages, you can customize their appearance using the {percent} placeholder.
  * **Price Source:** Define which price the block should check to determine if a sale is active, such as the Default Variant.
  * **Position & Style:** Choose your preferred Badge Style and set the Position to place the badge exactly where you want it on the product image, such as the Top Left.

**Style Settings:** Switch to the style tab (half-moon icon) to make your badges pop.

  * **Color:** Manually set the Text and Background colors to match your theme or use a bright color like red to grab attention.
  * **Typography:** Adjust the Font Size (ranging from Small to Extra Large) and Line Height for perfect readability.
  * **Dimensions:** Use the Padding and Margin sliders to adjust the badge's size and its distance from the product card's edge.
  * **Border & Shadow:** Add specialized borders or shadow effects to give your badges a professional, 3D look.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, like custom shapes or pulsing animations, to your sale badges.

     ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/sale-badge.webp)

### 10. Sold Out Badge 

This block displays a clear visual alert on products that are currently out of stock, helping you manage customer expectations at a glance. It automatically triggers based on your real-time inventory levels, ensuring shoppers always know which items are unavailable before they try to purchase.

**Settings:** Here you control the primary behavior and placement of the badge.

  * **Badge Text:** Customize the message displayed when an item is unavailable, such as "Sold Out" or "Out of Stock".
  * **Position & Style:** Adjust the placement of the badge on your product image (e.g., Top Left) and choose a visual style that stands out clearly against your product photos.

**Additional CSS Class(es):** Enter custom code here if you want to apply unique styling, such as custom colors or specialized font effects, to the sold-out label.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/sold-out-badge.webp)

### 11. Product Info 

This block is used to display essential details about your product—such as the title, description, and price—in a clean and organized way. It acts as a central hub for pulling product data directly into your custom layouts or landing pages.

Here you control which product's information the block displays.

  * **Query type:** This setting allows you to choose how the block identifies the product. Setting it to **Default** will automatically pull data from the product page it is placed on, while choosing **Custom** allows you to manually search for and select a specific item from your catalog.
  * **Select Product:** If you choose a custom query, you can use the selection button in the editor to pick the exact product you want to showcase.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, such as custom borders or specific text colors, to the product information container.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-info.webp)

### 12. Price Range 

This block is designed to showcase the cost of your products with automatic currency formatting. It is especially useful for variable products, as it can dynamically display the full price range (e.g., $5.00 - $8.00) to give customers a clear idea of the cost options.

  * **Query type:** This setting determines which product's price is displayed. Using the **Default** setting will automatically pull the price from the product page it is placed on, while choosing **Custom** allows you to manually select a specific product from your inventory.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, such as specific font weights, colors, or spacing, to the price display.


### 13. Mini Cart 

This block is a compact cart widget designed to let shoppers quickly view their cart items. It allows customers to see their item count and total price at a glance without needing to leave the page they are currently browsing.

**Block Settings:** Here you control the icon style and what information is displayed to the user.

  * **Cart Icon:** Choose from three default shopping icons or provide a Custom Icon URL (SVG) to match your store’s unique branding.
  * **Display Options:** Toggle the Display total price switch to show or hide the current value of the cart next to the icon.
  * **Show Cart Item Count:** Define when the item counter bubble appears. You can set it to display Always, Only if cart has items, or Never.
  * **Style Settings:** Switch to the style tab (half-moon icon) to customize the visual look.
    * **Color:** You have granular control to set individual colors for the Icon, the Price, and the Product Count.
    * **Typography:** Adjust the Font Size (Small to Extra Large) and Line Height to ensure the text fits perfectly with your header's design.
    * **Dimensions:** Use the Padding and Margin sliders to adjust the spacing around the mini cart for perfect alignment.

**Advanced:** Standard block settings to help with your custom page design.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, such as specialized hover animations or custom border effects.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/minicart-8.webp)

### 14. Buy Now Button 

The Buy Now button is a powerful shortcut designed for landing pages to trigger an immediate purchase action. Instead of sending customers through the standard cart process, this block can be configured to take them directly to checkout or open a payment window on the same page.

**Product Settings:** Here you control the behavior and target of the button.

  * **Enable Instant Modal Checkout:** Toggle this on to open the checkout form in a popup modal instead of navigating the customer to a different page.
  * **Product Selection:** You can search for and select a specific product variation (e.g., "Teal Green") that this button will automatically assign to the customer's order.
  * **Style Settings:** Switch to the style tab (half-moon icon) to customize the button's appearance.
    * **Color:** You have full control over the Text and Background colors of the button.
    * **Typography:** Adjust the Font Size (from Small to Extra Large) and Line Height to ensure your call-to-action is clear and readable.
    * **Dimensions:** Use the Padding and Margin sliders to adjust the size of the button and its spacing within your layout.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, such as custom hover animations or specialized border effects.

Unless you pick colours on the block, the button uses your store's button colours instead of the WordPress default dark grey.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/buy-now-8.webp)

### 15. Add to Cart Button 

The Add to Cart button is a standalone tool that allows customers to add a specific product or variation to their cart while remaining on the same page. This is ideal for custom landing pages where you want to encourage multi-item shopping.

**Settings:** Use the settings tab (gear icon) to define which item the button targets.

  * **Product Selection:** Click the Select Product button to search for and assign a specific product variation to this button.
  * **Style Settings:** Switch to the style tab (half-moon icon) to customize the button's appearance.
    * **Color:** You can manually set the Text and Background colors to match your brand's palette.
    * **Typography:** Control the Font Size (ranging from Small to Extra Large) and Line Height to ensure your call-to-action is prominent.
    * **Dimensions:** Use the Padding and Margin sliders to adjust the button's internal spacing and its external position within your design.
    * **Border & Shadow:** Add depth to your button by configuring border styles or shadow effects.

  * **Additional CSS Class(es):** Enter custom code here if you want to apply unique CSS styling, such as custom hover states or specialized animations.

Unless you pick colours on the block, the button uses your store's button colours instead of the WordPress default dark grey.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/add-to-cart-9.webp)

### 16. Buy Section 

This block acts as the functional hub of your product page. It brings together all the essential purchase elements, like price, variation choices, quantity, and action buttons, into one area for your customers.

**Settings:** You can control how the block identifies which product to display.

  * **Query type:** Set this to **Default** to automatically pull details from the current product page, or choose **Custom** to manually select a specific item from your inventory.
  * **Additional CSS Class(es):** Enter custom code here if you want to apply unique styling or specialized layout adjustments to the entire buy section container.

#### Default Layout or Your Own

Left empty, the Buy Section shows its default layout: the price, the variation choices, a **Quantity** selector, and the **Buy Now** and **Add To Cart** buttons. The editor reminds you with "Add blocks to build your own layout. Leave it empty to show the default layout."

To arrange the parts yourself, add blocks inside the Buy Section. These blocks are made for it and can only be placed inside one:

  * **Variation Selector:** Lets shoppers pick a variation of the product. It has its own colours for buttons, selected buttons, tabs, and option labels. Any colour you leave empty uses your store colours. You can add more than one, and they stay in sync.
  * **Variation Price:** Shows the price of the selected variation, with separate colours and font sizes for the sale price, compare price, subscription terms, and tax label.
  * **Quantity:** Lets shoppers choose how many to buy. Set **Show Label**, **Label Text** (default "Quantity"), and **Border Radius**. It shows only for a one-time price, not for subscriptions.
  * **Bundle Items:** Lists the items in the bundle of the selected variation.

You can also add **Buy Now Button**, **Add to Cart Button**, **Product SKU**, **Stock**, **Product Package Description**, and any regular WordPress block, such as headings, columns, or images. FluentCart blocks inside a Buy Section use the section's product and follow the variation the shopper picks. Buttons inside it also use the section's button style.

![Screenshot of List View showing a Buy Section with Variation Price, Variation Selector, Quantity, Add to Cart, and Buy Now blocks inside it](/images/customization-and-themes/using-fluentcart-blocks/buy-section-inner-blocks.webp)

#### Editor Warnings

When you build your own layout, the editor shows a yellow notice if shoppers would not be able to buy from it. The notices appear only in the editor, never on your site:

  * **No buy button:** "Shoppers cannot buy here: add a Buy Now or Add to Cart button."
  * **No Variation Selector** on a product with more than one variation: shoppers can't choose a variation, so the section sells only the default one.
  * **No Buy Now button** on a subscription product: **Add to Cart** is hidden for subscriptions, so the product can't be bought without **Buy Now**.

![Screenshot of the block editor showing two yellow Buy Section warnings above a lone Add To Cart button](/images/customization-and-themes/using-fluentcart-blocks/buy-section-warnings.webp)

A Buy Section can't go inside another Buy Section. If you nest one, the editor says so and the inner section shows nothing on your site.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/buy-section-10.webp)

### 17. Checkout Page 

This is the essential block that renders the secure checkout form for completing purchases. It provides a comprehensive, professional layout where customers enter their details and review their items before finalizing their order.

  * **Customer Information:** Includes standard fields for Name and Email, plus a toggle for customers to **Create an Account?** while they check out.
  * **Address Sections:** Provides organized areas for Billing Address and Shipping Address, complete with fields for street names, apartment details, and phone numbers.
  * **Order Summary Sidebar:** Displays a clear breakdown of the purchase, including product variations, subtotals, shipping costs, and tax estimates.
  * **Coupons & Terms:** Features a **Have a Coupon?** section for applying manual discounts and a checkbox at the bottom for customers to agree to your terms and conditions.

  * **Products (FluentCart Pro):** Switch **Checkout Source** from **Default Cart** to **Custom Product** to let shoppers pick from products you choose, right on the page. See [On-Page Checkout Form](/guide/customization-and-themes/on-page-checkout-form) for the full setup.

  * **Field Labels:** Choose how each checkout field shows its name once the customer has typed in it. The same setting also applies to the add new address popup.
      * **Docked (name on the right):** The name sits inside the field at the right edge, and a long value runs underneath it. The name steps aside while the customer is typing in the field or has a dropdown open. This is the default.
      * **Floating (name above the value):** The name floats above what the customer typed.
      * **Placeholder only:** The name appears only as placeholder text inside the empty field.

      The style also applies to the Company, Legal Registration ID, and EU VAT fields, where the docked name sits beside the **Apply** button.

  * **Additional CSS Class(es):** Enter custom code here if you want to apply unique styling to the checkout form, such as custom borders or specific background colors for the form fields.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/checkout-page-11.webp)

### 18. Product Categories List

The Product Categories List block helps your customers navigate your store by displaying an organized directory of your different product departments. This is a great way to improve your site's browsing experience and help shoppers find related items quickly.

**Block Settings:** Use the settings tab (gear icon) to configure how the list is structured.

  * **Display Style:** Choose between a standard **List** format or a space-saving **Dropdown** menu.
  * **Show product count:** Toggle this on to display the number of available products next to each category name (e.g., "Menswear (10)").
  * **Show hierarchy:** When enabled, this will display child categories nested underneath their respective parent categories for better organization.
  * **Show empty categories:** You can choose whether to hide or display categories that do not currently contain any products.
  * **Style Settings:** Switch to the style tab (half-moon icon) to customize the visual appearance of the list.
    * **Color:** You have separate controls to set the color for the Text and the clickable Links.
    * **Typography:** Adjust the Font Size (ranging from Small to Extra Large) and the Line Height to ensure the list matches your website's design.

  * **Additional CSS Class(es):** Enter custom code here if you want to add unique styling, such as custom bullet points or specialized hover effects for the category links.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/product-category-list-12.webp)

### 19. Excerpt

The Excerpt block is designed to display a brief summary or snippet of your product's description. It is an ideal tool for building custom shop layouts or landing pages where you want to provide a quick preview of an item without including the full description text.

Here, you can easily control the data source for the snippet.

  * **Product Selection:** Use the Product dropdown in the settings panel to search for and pick the specific item whose summary you want to feature.
  * **Style Tab:** Here you change the visual look to match your website's design.
    * **Color:** You have granular control to set individual colors for both the Text and the Background.
    * **Typography:** Adjust the Font Size (ranging from Small to Extra Large) and the Line Height to ensure the text snippet is clear and readable.
    * **Dimensions:** Use the Margin slider to adjust the external spacing around the excerpt for perfect placement within your layout.

  * **Additional CSS Class(es):** Enter custom code here if you want to apply unique styling, such as specific font weights or text effects, to the product excerpt.

   ![Screenshot of FluentCart Blocks](/images/customization-and-themes/using-fluentcart-blocks/excerpt.webp)

### 20. Product Package Description

The **Product Package Description** block surfaces the physical details of a product — package name, dimensions, product weight, and total shipping weight — directly on the product page in a clean, theme-aware table. It reads from the package you assigned in the product's [Pricing & Shipping settings](/guide/product-types-creation/configuring-product-pricing#adding-a-new-package), so there is no duplicate data to maintain.

For stores selling furniture, books, appliances, food, or anything where size and weight meaningfully influence a buying decision, this block turns hidden shipping metadata into information customers can see *before* they check out.

![Screenshot of the Product Package Description block on a single product page showing Package, Dimensions, Weight, and Shipping Weight rows next to variant selectors](/images/customization-and-themes/using-fluentcart-blocks/product-package-description.webp)

**Inspector Settings:** Use the settings tab (gear icon) to control what the table displays.

* **Product:** Pick the product and the variation to show. You need this only when the block is used on its own, outside a product page, Product Info, or Buy Section. The block then starts on the variation you picked and still follows the shopper's choice after that.
* **Show Name:** Toggle the package label row (e.g., "Gift box"). Turn off if customers only care about dimensions and weight.
* **Show Dimensions:** Toggle the `L × W × H` row. Hides automatically if the selected package has no dimensions configured.
* **Show Product Weight:** Toggle the product's own weight (excluding the package).
* **Show Total Weight:** Toggle the combined product + package weight. This value mirrors what FluentCart uses for shipping rate calculation, so the number on the product page matches the number used at checkout.

**Variant-Aware Switching**

When the product has variations (different sizes, colors, or configurations) and each variant ships in a different package, the block rebuilds its table instantly the moment a shopper selects a different variant — no page reload, no flicker. Each variant's package, dimensions, and weight render from data embedded in the variant buttons, so the information shoppers see is always tied to the exact version they are about to buy.

**Block Theme (FSE) Support**

The block ships inside FluentCart's default single-product template, so any block theme (Twenty Twenty-Four, Twenty Twenty-Five, or custom FSE themes) picks it up automatically on product pages. You can still remove it from the template via **Appearance > Editor** if you prefer not to expose package information for a particular store.

**Styling**

The table uses CSS variables (border, text, and background) inherited from your theme, so it adapts to light and dark modes without additional CSS. In the style tab you can also set separate colours and font sizes for the **Label** and **Value** of each row. For custom tweaks, add an **Additional CSS Class** and target the `[data-fluent-cart-package-description]` wrapper.

**Where Else Package Information Appears**

Once you configure the package data, the same information flows through the customer's journey without further configuration:

* **Checkout order summary** — package name and shipping weight appear under each cart line, so shoppers confirm shipping details before they pay.

  ![Checkout order summary showing Gift box and shipping weight under an order line](/images/customization-and-themes/using-fluentcart-blocks/package-description-checkout.webp)

* **Order confirmation emails** — the default email body and customized templates can both display package details. See [Configuring Email Notifications](/guide/settings-configuration/email-configuration/configuring-email-notification) for the merge tags.

### 21. Cart

The **Cart** block builds your cart page in the block editor, so you no longer need to drop the `[fluent_cart_cart]` shortcode into a page to get one. Drop it on the page assigned as your cart in [Pages Setup](/guide/settings-configuration/pages-setup) and customers get the same cart the shortcode produces.

What makes this block different is that it is a container rather than a single fixed slab of markup. Adding it gives you three child blocks inside it, and each one is a region you can move:

* **Cart Items:** The list of products in the cart, with quantity controls and per-line totals.
* **Cart Total:** The cart's running total.
* **Cart Checkout Button:** The button that sends the customer to checkout.

Because they are ordinary blocks, you can reorder them, delete one you don't want, or slot your own blocks between them, such as a shipping notice above the total or a trust badge under the button.

**Editable Text**

Two of the children let you override their wording, either by clicking the text in the canvas or by opening the **Text** panel in the sidebar.

  ![Cart](/images/customization-and-themes/using-fluentcart-blocks/cart-20.webp)

> [!Note]
> Each FluentCart block comes with its own customization settings. After adding a block, check the settings panel on the right to adjust design, alignment, behavior, and visibility.

### 22. Product Gallery

The **Product Gallery** block shows a product's images and videos: a main image with zoom and a lightbox, plus a row of thumbnails. Left empty, it shows the standard gallery and you set its options on the gallery itself, including the new **Thumbnails** setting.

To design your own gallery, add its two parts inside it as separate blocks:

  * **Gallery Content:** The main image or video, with zoom and lightbox. Settings: **Enable image zoom** (on by default), plus **Border Radius**, **Border Width**, **Border Color**, and **Background Color** in the style tab.
  * **Gallery Controls:** The thumbnails. Settings:
    * **Orientation:** **Horizontal** (default) or **Vertical**.
    * **Scrollable thumbnails:** Off by default.
    * **Max thumbnails:** 1 to 50. Leave it empty for no limit.
    * **Thumbnails:** **All images** (default) or **Selected variation only**, which shows only the images of the variation the shopper picked.
    * In the style tab: **Thumbnail Size**, **Gap**, **Border Radius**, **Border Color**, and **Active Border Color**.

![Screenshot of the Gallery Controls settings with Thumbnails set to Selected variation only](/images/customization-and-themes/using-fluentcart-blocks/gallery-controls-settings.webp)

With **Selected variation only**, the thumbnails follow the variation the shopper picks on your site:

![Screenshot of a product page where the Orange variation is selected and the gallery shows the orange hoodie](/images/customization-and-themes/using-fluentcart-blocks/gallery-selected-variation.webp)

The first part you add copies the gallery's current layout and settings, so nothing jumps. You can mix in other blocks too, for example a **Row** or **Group** that puts the thumbnails beside the main image. Once the gallery has its own parts, its own settings panel is hidden and you style each part instead.

### 23. Product SKU

Shows the SKU of a product or of the variation the shopper picks. You can now use it anywhere, not only inside Products, Product Carousel, Product Info, or Related Products.

  * **Product:** When the block is on its own, pick the product and variation. **Selected Variation** shows the SKU it starts with.
  * **SKU Settings:** **Show Label** (on by default) and **Label Text** (default "SKU:").
  * **Style:** Separate colours and font sizes for the **Label** and the **Value**.

![Screenshot of the Product SKU block settings with the Product panel showing the selected variation and its SKU](/images/customization-and-themes/using-fluentcart-blocks/product-sku-picker.webp)

### 24. Stock

Shows whether a product is in stock, under the label "Availability:". You can now pick a variation as well as a product, and the block starts on that variation. It follows the shopper's variation pick after that.

  * **Style:** Set colours for **In stock** and **Out of stock**, and a font size for the **Stock status**.

### 25. Tabs

The **Tabs** block shows content in tabs. Each tab has a title and its own content, and it works on any page, not only product pages. Use it for product details, specifications, FAQs, or shipping information.

A new Tabs block starts with two tabs. Each **Tab** holds a **Tab Header** and a **Tab Content**:

  * **Tab Header:** Starts with a "Tab title" paragraph. You can add other blocks to it, such as an icon image.
  * **Tab Content:** Takes any blocks.

**Settings:** Select the Tabs block to open the **Tabs** panel.

  * **Tab list:** Every tab is listed by its title. Drag a row to reorder the tabs, or remove one with its **Remove** button. The last tab can't be removed.
  * **Add tab:** Adds a new tab at the end.
  * **Tab ID:** Optional. Give the open tab an ID, and a link ending in `#that-id` opens this tab. The editor warns you if another block on the page already uses the ID.
  * **Move tab left / Move tab right:** Buttons in the block toolbar that move the selected tab.
  * **Alignment:** **Wide** or **Full** width.

![Screenshot of the Tabs block in the editor with the Tabs settings panel listing Description, Specifications, and FAQ](/images/customization-and-themes/using-fluentcart-blocks/tabs-block-settings.webp)

On your site the first tab opens by default and all titles sit in one row that scrolls sideways when it doesn't fit. When the block itself is 600 px wide or less, the tabs turn into an accordion. Shoppers can also move between tabs with the keyboard. A tab with an empty title is left out.

![Screenshot of the Tabs block on a page with the Specifications tab open](/images/customization-and-themes/using-fluentcart-blocks/tabs-block-frontend.webp)

## Product Review Blocks

FluentCart adds six blocks for [product reviews](/guide/store-management/product-reviews/), so you can build your own review layout instead of relying on the default product page. They appear in the same **FluentCart** category in the block inserter, and they only render once **Enable Product Reviews** is turned on in **FluentCart > Settings > Product Reviews**.

![Screenshot of the FluentCart review blocks in the WordPress block inserter](/images/store-management/product-reviews/review-blocks-inserter.webp)

Every block that you place on its own shares the same **Product** setting, and it is the first thing to get right:

* **Query type > Default:** The block shows whichever product is currently being viewed. Use this on a single product template, where the block should adapt to each product automatically.
* **Query type > Custom:** The block always shows one specific product, chosen with the **Select Product** button. Use this on a landing page, your home page, or anywhere outside a product template.

### 26. Product Reviews

The all-in-one container, and the quickest way to add a full review section. It holds the rating summary, the review list, and the **Write a Review** button, and its **Layout** panel lets you rebuild the whole section from eleven ready-made layouts. **Classic** is free, and the rest need FluentCart Pro.

### 27. Rating Summary with Review

The rating summary card on its own: the average score out of 5, a bar for each star level, and a **Write a Review** button underneath. Use it when you want the summary and the call to action together, with the reviews themselves placed somewhere else on the page.

### 28. Review List

The customer reviews on their own, with filtering, sorting, and pagination but no summary card. Its **View Mode** offers **List**, **Grid**, **Masonry**, and **Slider**, and each part of a review card is its own block that you can reorder, remove, or restyle. **List** is free, and the other view modes need FluentCart Pro.

### 29. Product Rating

The star rating on its own, as a compact inline element, with the number of reviews in brackets beside it. Ideal next to a product title, inside a card, or anywhere a full review section would be too much. You can hide it until a product reaches a **Minimum Reviews** count or a **Minimum Average Rating**.

### 30. Write a Review

A single button that opens the review form in a drawer or a modal. Place it anywhere you want to invite feedback, and rewrite its three labels in the **Button Text** panel.

### 31. Review Form

The review form printed directly on the page, with no button. Use it on a dedicated page when you want the form always in view.

Every setting of these blocks, including the layout presets and the field-by-field controls of the review list, is covered in [Displaying Reviews on Your Store](/guide/store-management/product-reviews/displaying-reviews#the-review-blocks). If you prefer to build with a shortcode instead, the same page explains [the reviews shortcode](/guide/store-management/product-reviews/displaying-reviews#the-reviews-shortcode).

## Currency Switcher Block

### 32. Currency Switcher

A button that lets customers choose the currency they want to see prices in. It shows the current currency with its flag, code, and sign, and opens a list of your currencies when clicked. The block appears only when [Multi Currency](/guide/settings-configuration/multi-currency-settings) is on with at least two currencies, which requires FluentCart Pro. The editor preview shows the button as it will look on your site.

The **Switcher Settings** panel controls the button and the **Dropdown List** panel controls the list that opens. Each has **Display**, **Show sign**, **Show flag**, and **Flag position** settings. See [Adding a Currency Switcher](/guide/customization-and-themes/currency-switcher) for what each choice looks like, and for the menu item and shortcode versions.

> **Note:** Each FluentCart block comes with its own customization settings. After adding a block, check the settings panel on the right to adjust design, alignment, behavior, and visibility.
