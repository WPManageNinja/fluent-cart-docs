# Changelog
Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in FluentCart.

## FluentCart v2.3.5
*Released on Dec 11, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds inner blocks to the Buy Section, with new Variation Price, Variation Selector, Quantity, and Bundle Items blocks
• Adds an editor warning when a Buy Section lacks a needed block
• Adds a product and variation picker to the Product SKU, Stock, and Product Package Description blocks
• Adds Gallery Content and Gallery Controls blocks, and a Selected variation only thumbnail option
• Adds a Tabs block with Tab, Tab Header, and Tab Content blocks
• Adds status tabs, sorting, and search to the customer portal
• Adds status tabs and sorting to Licenses in the customer portal (Pro only)
• Adds automatic completion of zero-total renewals
• Adds a Get Order Receipt tool to the MCP server
• Adds the wp fluent_cart repair_variation_links command for advanced variation products
• Adds a Resend receipt to customer action to the order page
• Adds a version check that stops incompatible add-on installs and updates
```

```markdown [🚀 Improvements]
• Improves product titles, which now allow 255 characters
• Improves keyboard and screen reader access on the checkout page
• Improves security through ongoing audits and routine hardening of FluentCart and FluentCart Pro
```

```markdown [🐞 Bug fixes]
• Fixes subscription dates and renewal text in emails, receipts, and the customer portal
• Fixes canceled imported subscriptions staying active
• Fixes recurring coupons on free trials and coupon discounts in pop-up checkout
• Fixes gateway-canceled refunds, including Authorize.Net voids, still counting as refunded
• Fixes stock counts for orders with the same variation on several lines
• Fixes the empty cart drawer, the mini cart badge, and the floating cart button
• Fixes product page blocks starting on different variants or following another product
• Fixes placed review blocks hiding when Show Reviews In Single Page is off
• Fixes standalone Add to Cart and Buy Now blocks ignoring the store's button colors
• Fixes Bulk Edit loading and variants missing from the product picker
• Fixes admin, storefront, license, and order bump text staying in English on translated sites
• Fixes Generate missing licenses and the license term of bundle items (Pro only)
• Fixes Paddle and Mollie subscription status and trial dates (Pro only)
• Fixes upgrade links blocked by an unpaid upgrade order (Pro only)
```

:::::

## FluentCart v2.3.4
*Released on Dec 3, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds the Stripe Managed Payments add-on, with Stripe as Merchant of Record
• Adds S3-compatible storage providers, including DigitalOcean Spaces, Wasabi, Backblaze B2, and MinIO (Pro only)
• Adds an option to include the signup fee in prorated upgrade credit
• Adds subscription cancellation dates across the admin, customer portal, and reports
```

```markdown [🚀 Improvements]
• Improves email verification and the FluentCRM integration
• Improves payment gateway configuration and payment processing
• Improves checkout tax calculation, Tax ID handling, and shipping validation
• Improves Checkout block product selection and modal checkout
• Improves the Product module, including sorting, pagination, categories, and advanced variation selection
• Improves subscription billing, renewals, reactivations, and invoice generation
• Improves subscription email translations and renewal notifications
• Improves the admin UI, responsive layouts, accessibility, and report filters
• Improves file management and the Cloudflare R2 integration
```

```markdown [🐞 Bug fixes]
• Fixes recurring fixed-amount coupon discounts
• Fixes missing pages showing an error instead of a not-found screen
• Fixes the FluentHub download link
• Fixes issues found in regular security audits
```

:::::

## FluentCart v2.3.3
*Released on Nov 20, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds emails for subscription payment method and plan changes
• Adds the `fluent_cart/subscription_payment_method_changed` action
• Adds the `fluent_cart/product/append_reviews_to_content` filter
```

```markdown [🚀 Improvements]
• Improves the product picker in block sidebars
• Improves the Products, Related Products, and Product Card block sidebars
• Improves the Related Products editor preview
```

```markdown [🐞 Bug fixes]
• Fixes PayPal checkout failing on product text with accented letters
• Fixes a payment retry using a saved address
• Fixes Stripe showing the full price on plan upgrades
• Fixes download link expiry in purchase emails and on S3 and R2 storage
• Fixes cramped item names in order emails on phones
• Fixes outdated subscription prices in Add Items
• Fixes the file delete prompt hiding behind the upload window
• Fixes the invoice print page breaking
• Fixes Elementor filters listing empty categories
• Fixes the Product Info picker saving after Cancel
• Fixes the empty Buy Section preview inside Product Info
• Fixes e-invoice PDFs that validators rejected (Pro only)
```

:::::

## FluentCart v2.3.2
*Released on Nov 17, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds attribute filters to the shop sidebar, with filter limits
• Adds product swatches for attribute and list products, with up to 12 options, sold-out styles, and selected choice
• Adds four product card layouts (Classic, Compact, Floating, Framed) with a Masonry grid switch for every layout
• Adds card layouts to Products, Related Products, Product Carousel, and Product Card
• Adds card layouts, Masonry grid, swatches, and Quick View settings to the Products and Related Products shortcodes
• Adds Quick View on the card image or after the button
• Adds a Layout card to the new Shop page and category template, with Sort and filters
• Adds Layout settings to the Products block
• Adds manual subscription conversion to automatic charging when a renewal invoice saves a card
• Adds Customize and Reset on PDF template cards
• Adds a Bricks notice that core elements moved to the Bricks add-on
```

```markdown [🚀 Improvements]
• Improves the Shop pager, scroll paginator, and shop box sizing in content-box themes
• Improves the customer profile payment form and report dark mode
• Improves Authorize.Net subscription retries on staging copies in a different store mode
```

```markdown [🐞 Bug fixes]
• Fixes unknown shortcode categories, duplicate bundle child titles, and empty variation titles
• Fixes the coupon Apply button hover and SKU transfers in bulk edits
• Fixes Mollie and Authorize.Net subscriptions paid off by the last installment
```

:::::

## FluentCart v2.3.1
*Released on Nov 10, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds new order bump placements, six card layouts, custom cards, and optional images
• Adds a Licenses report under Reports
• Adds address field rearranging in Checkout Fields settings
• Adds shipping methods and charges to manual order creation
• Adds a Products field to categories and brands
• Adds a checkout payment loading placeholder
• Adds CNY and RUB support for PayPal
• Adds recommended add-ons and new developer hooks
```

```markdown [🚀 Improvements]
• Improves PayPal, Mollie, Authorize.Net, and Paddle subscription and payments
• Improves update payment method on the customer profile
• Improves order bump management, discount validation, and subtotal conditions
• Improves Payment Settings, add-on installation, and reorder controls
• Improves Product Compare and E-Invoice setup
• Improves admin accessibility and screen reader support
```

```markdown [🐞 Bug fixes]
• Fixes shipping tax calculations, renewal taxes, and accounting exports
• Fixes refunded order totals and missing bundle items
• Fixes coupon expiry dates, repeated variations, and grouped price formatting
• Fixes saved cards appearing on free orders and unlimited license counts
• Fixes payment method settings and shipping tier errors
• Fixes integration settings, report dialogs, and keyboard accessibility
• Fixes variation pricing, table layouts, and advanced filtering
• Fixes customer portal translations, badges, and labels
• Fixes Firefox compatibility and SEO plugin and Breakdance conflicts
```

:::::

## FluentCart v2.3.0
*Released on Nov 3, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Shippo live rates, labels, and tracking through the free Shipping For FluentCart add-on
• Adds split shipments, a shipment email, and shipment tracking in the customer portal
• Adds rebuilt reports with new Overview, Coupons, Payment Methods, Locations, and Installments pages
```

```markdown [🚀 Improvements]
• Improves refunds with item quantities, partial shipping refunds, and a check that the gateway accepted the refund
• Improves the default email layout, with separate Order # and Receipt # numbers
• Improves security through routine audits and hardening
```

```markdown [🐞 Bug fixes]
• Fixes shipping class, weight-based, and percentage shipping rates
```

:::::

## FluentCart v2.2.0
*Released on Oct 16, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds RTL (Right-to-Left) language support
• Adds Multi-currency support for admin orders
```

```markdown [🚀 Improvements]
• Enhances Tax information on PDF receipts
```

```markdown [🐞 Bug fixes]
• Fixes Regular security audits
```

:::::

## FluentCart v2.1.0
*Released on Oct 15, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds product comparison report
• Adds Checkout Field Label styles with Docked, Floating, and Placeholder-only options
```

```markdown [🚀 Improvements]
• Enhances Full Report system with multi-currency support
```

```markdown [🐞 Bug fixes]
• Fixes Stripe billing Address updates on subscription reactivation
```

:::::

## FluentCart v2.0.0
*Released on Oct 14, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Multi-Currency (Beta), sell in multiple currencies with exchange rates, rounding, charm pricing, and a currency switcher
```

:::::

## FluentCart v1.9.0
*Released on Oct 13, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds On-page checkout with custom product selection, single or multiple selection, live totals, selection limits, and separate carts via the Checkout Page block or [fluent_cart_checkout] shortcode.
```

```markdown [🐞 Bug fixes]
• Fixes Search bar clear button border and spacing above search result headings.
• Fixes Rating summary stacked issue
```

:::::

## FluentCart v1.8.0
*Released on Oct 12, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Dynamic Pricing
• Adds Named discounts in checkout summaries, original price strikethroughs at checkout, on thank-you pages, and in order emails, plus pricing permissions
• Adds Review sources for selected or all products in review blocks, combined ratings, and shortcode filtering by product or category
```

```markdown [🐞 Bug fixes]
• Fixes Missing shipping tax when saved billing addresses fill checkout
• Fixes Paddle resync treating payment method changes as renewals
• Fixes Duplicate VAT in tax-inclusive ZUGFeRD e-invoices and the Seller VAT ID in PDF receipts
• Fixes Refunded licenses reactivating after subscription updates
```

:::::

## FluentCart v1.7.1
*Released on Oct 8, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Airwallex Payment Gateway Addon
• Adds Border radius controls and automatic theme-matched corner styling across storefront elements
• Adds PayPal Brand Name setting for checkout
• Adds Product review filters by review status, rating, photos, and verified purchases. Pro filters apply where required
• Adds Taxonomy filtering to [fluent_cart_products] for categories, brands, and custom taxonomies
• Adds Minimum star rating support to the reviews shortcode with persistent filtering and pagination
```

```markdown [⚡ Improvements]
• Improves Product schema with brand, subscription billing periods, and VAT-inclusive pricing data
• Improves Rating star styling, admin heading alignment, footer alignment, and shop list view layout
```

```markdown [🐞 Bug fixes]
• Fixes Product Review layout, dropdown, drawer, helpful vote, and theme compatibility issues
• Fixes Checkout field issues including missing names, Required state, and System badge
• Fixes Stripe trial checkout with saved cards for store-managed subscriptions
• Fixes Order notes being removed, replaced, or losing line breaks during admin actions
• Fixes Storefront palette and focus styling across Thank You, product tabs, customer dashboard, buttons, and Payment Methods
• Fixes Shop filters showing empty grids and variation options becoming unavailable after import rollback
• Fixes Cart quantity controls losing styling because of theme conflicts
• Fixes PayPal subscriptions showing incorrect completed payment counts before sync
• Fixes Admin tooltip, navigation highlight, and sidebar layout issues
• Fixes Dashboard heat map totals when country names are translated
• Fixes Review settings and setup prompts showing while Product Reviews is disabled
• Fixes FluentCart MCP switch missing when no connector plugin is installed
• Fixes License status remaining active after site removal
• Fixes Authorize.net, Mollie, Paddle, and review helpful vote failures caused by conflicting scripts
```

:::::

## FluentCart v1.7.0
*Released on Sep 29, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Product Reviews with star ratings, verified purchase badges, moderation, store replies, customer review management, and configurable review settings
• Adds Product schema (JSON-LD) on the product page, with offers, aggregate rating, and reviews, for rich results in search
• Adds Compliance settings to disable customer email verification
```

:::::

## FluentCart v1.6.6
*Released on Sep 25, 2026*

::::: code-group

```markdown [⚡ Improvements]
• Improves Theme support for Astra, Blocksy, Kadence, Divi, GeneratePress, Bricks, and more
```

```markdown [🐞 Bug fixes]
• Fixes Stripe wallet checkout issue for Apple Pay
• Fixes Stripe payment-method tabs not matching the storefront button color
```

:::::

## FluentCart v1.6.5
*Released on Sep 24, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Appearance tab under Store Settings with FluentCart, theme-inherited, or custom color palettes
• Adds Theme-inherited palettes for block themes, Astra, Kadence, and GeneratePress
• Adds Storefront palette support for Stripe embedded payment forms
• Adds Editable hex color fields and live preview
• Adds Customer email verification and guest purchase recovery
• Adds Compliance setting for automatic login after account creation
• Adds Store-wide date, time, and timezone settings
• Adds Wildcard search guidance in admin
• Adds Feedback link and FluentCart version details in admin footer
• Adds First-cycle Paddle coupons as one-time discounts
• Adds Developer filter for order bumps on locked carts
```

```markdown [⚡ Improvements]
• Improves Recurring coupon handling without simulated trials
• Improves Store Setup organization for date, time, and timezone
• Improves Admin subscription payment method display
• Improves Order bump styling with storefront colors
• Improves License lookup performance
• Improves Paddle subscription discount handling
• Improves Multiple Authorize.Net, Paddle, Mollie payment, renewal, resync, card, and scheduling handling
• Improves PayPal connect authentication
```

```markdown [🐞 Bug fixes]
• Fixes Guest orders incorrectly linking to existing accounts
• Fixes Customer email changes moving purchase history without verification
• Fixes Manual fixed discounts being stored one cent short
• Fixes Stripe embedded checkout errors and disabled button issues
• Fixes Stripe live/test mode lookup issues
• Fixes Duplicate gateway transactions on resubmitted checkouts
• Fixes Order note permissions for Manager and Super Admin roles
• Fixes Product bulk-action button state
• Fixes Custom palette button background and outline issues
• Fixes Empty product archive count display
• Fixes Product video gallery styling
• Fixes State and region translations
• Fixes Checkout page detection background errors
• Fixes PDF receipt tax badge rounding
• Fixes Order bump removal affecting booking items
```

:::::

## FluentCart v1.6.4
*Released on Sep 11, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds FluentPlayer videos to product galleries with inline playback
• Adds Upgrade option for eligible one-time purchases in the customer dashboard
• Adds Test-mode protection to prevent billing, reconciliation, or emails for live subscriptions on staging sites
• Adds Sale and Sold Out badges to Bricks Products Collection with styling controls
• Adds Default filters and preset search controls to Bricks Products Collection
• Adds Stripe hosted Checkout button labels and itemised product, shipping, and tax lines
• Adds Cart block with Cart Items, Cart Total, and Checkout Button blocks
• Adds Three-stage overdue renewal reminder emails
• Adds Daily report chart grouping
• Adds Consent-based marketing attribution storage for GDPR and TDDDG compliance
• Adds Developer filters for checkout order data and outgoing emails
```

```markdown [⚡ Improvements]
• Improves Storefront product listing performance
• Improves Thank-you page messaging based on payment status
• Improves Subscription billing dates, license validity, and grace-period access
• Improves Paddle reverse-charge B2B transactions, VAT details, receipts, and emails (Pro)
• Improves Coupon Per User Limit guidance
• Improves Product price accessibility for screen readers
• Improves Cart button styling and keyboard focus states
• Improves Products admin navigation with an All Products link
• Improves Product variation-to-Simple conversion handling
• Improves Translations across Bricks, gateways, checkout, licensing, and Pro admin
• Improves Dark mode and WordPress 7.1 media modal compatibility
```

```markdown [🐞 Bug fixes]
• Fixes PayPal zero-decimal currency checkout, subscriptions, renewals, and refunds
• Fixes Stripe zero-decimal currency subscription resync totals
• Fixes Mollie one-off payment methods for store-managed subscriptions (Pro)
• Fixes PayPal renewal bill counts and failed renewal email delivery
• Fixes Duplicate charges from simultaneous admin mark-as-paid requests
• Fixes Subscription payment-state race conditions during renewals
• Fixes Transaction success updates leaving orders in invalid payment states
• Fixes Paddle reverse-charge refunds and tax-exclusive pricing (Pro)
• Fixes Refund dates missing from exports
• Fixes Card last-4 digits losing leading zeros
• Fixes Payment method names missing from non-cash gateway orders
• Fixes Renewal reminder emails mixing details between orders
• Fixes Payment-link re-pay totals with manual item discounts
• Fixes Cart status requests being rejected on some sites
• Fixes Bundle products dropping child items from cart and checkout
• Fixes Checkout errors from deleted order-bump products
• Fixes Empty checkout instructions caused by blank formatting
• Fixes Checkout block support for FluentCRM opt-in, Turnstile, and saved cards
• Fixes Tax price suffixes missing across product displays and widgets
• Fixes Show Relevant settings in block themes and quick view
• Fixes Long description preview not refreshing in the builder
• Fixes Variant SKU clearing and zero-value SKU handling
• Fixes Stripe 3D Secure loading overlay timing
• Fixes Bulk order delete permission checks
• Fixes Download link signing for unconfigured storage buckets
• Fixes Unverified PayPal notifications reaching extensions before verification
• Fixes Bricks filters, search presets, excluded products, and badge positioning
• Fixes Shop filter nested categories and parent checkbox selection
• Fixes Upgrade proration credits for quarterly and half-yearly plans
• Fixes Variation inventory controls showing when Stock Management is disabled
```

:::::

## FluentCart v1.6.3
*Released on Aug 22, 2026*

::::: code-group

```markdown [⚡ Improvements]
• Improves File storage security by making sure downloadable file paths always resolve inside your uploads folder
```

```markdown [🐞 Bug fixes]
• Fixes Advanced Variations table showing prices in the wrong format, where a $1.00 variant appeared as 100
• Fixes Prices entered in the Advanced Variations table, the group quick-set field, and the bulk Set Price field saving at the wrong amount
```

:::::

## FluentCart v1.6.2
*Released on Aug 20, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Data Export for orders, customers, subscriptions, and licenses in CSV or JSON
• Adds WooCommerce Migration support for products, orders, customers, coupons, tax rates, and subscription management in FluentCart migrator
• Adds Export permissions by user role
• Adds Transaction settlement time from payment providers
• Adds Advanced filtering to the Order Sources report
• Adds Ad click identifiers to the order UTM card
• Adds Signed release fields to product license settings
• Adds An opt-in tool to edit vendor IDs from the subscription page
• Adds Inline inventory management controls to the variant pricing drawer
• Adds Developer controls to hide product regions by surface
• Adds An option to prevent S3 file overwrites
• Adds Developer-extensible admin table sorting, including Expiry Date sorting for coupons
• Adds Filter hook to allow third party custom data on Paddle checkout
```

```markdown [⚡ Improvements]
• Improves Inventory screen performance with paged variants and Load More
• Improves Export dialog labels and filter status indicators
• Improves Product price support for comma decimal separators in the editor and CSV imports
• Improves License renewal with early renewal and customer-profile reactivation
• Improves Traffic attribution with last-touch tracking on every order
• Improves Payment success URL filtering across all gateways
• Improves Mollie checkout methods using the correct cart amount and currency
• Improves Stripe notifications for mixed test and live events
• Improves Admin translations through WordPress translation support
• Improves Report chart tooltips
• Improves The Add-ons screen for the renamed FluentCart Divi Modules
```

```markdown [🐞 Bug fixes]
• Fixes Stripe subscription checkout getting stuck after failed card or 3D Secure payments
• Fixes Stripe card changes not syncing and duplicate saved-card records
• Fixes PayPal capture fallback failures with empty requests
• Fixes Duplicate order-paid emails and integration runs
• Fixes Admin order-paid emails being sent before integrations complete
• Fixes Subscription reactivation links failing after login
• Fixes Licensed downloads being accessible for unrelated products
• Fixes Lifetime license detection and license settings save errors
• Fixes Order Sources "Equals" filtering by order hash and payer email
• Fixes Mollie payments remaining unconfirmed with custom success URLs
• Fixes Dashboard and admin screens displaying order currency instead of store currency
• Fixes The Add-on gateway Active badge in Payment Settings
• Fixes The Dashboard page-setup warning link for add-on pages
• Fixes Advanced Variation variants missing from admin product pickers
• Fixes Profit calculations and stock adjustments for unsaved variants
• Fixes Nested-folder downloads on Cloudflare R2 and S3-compatible storage
• Fixes "Includes" filters for customer email and UTM fields
• Fixes Report product filtering and fluctuation badge display
• Fixes Order bumps appearing on checkouts that cannot accept additional items
• Fixes Checkout being blocked when attribution fails to load
• Fixes Mobile settings panel heights, export dialog overflow, and report card scrollbars
• Fixes Required billing address made optional (Mollie)
```

:::::

## FluentCart v1.6.1
*Released on Aug 11, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Add-on: FluentCart Divi Modules — 18 native Divi 5 Visual Builder modules for products, cart, and checkout, plus 8 ready-made layouts
• Adds Saved Payment Methods for cards and PayPal accounts
• Adds Customer Payment Methods management
• Adds Failed subscription renewal email notifications for customers and admins
• Adds Product insertion progress to onboarding
```

```markdown [⚡ Improvements]
• Improves The customer Profile page with add-on extension support
• Improves Bulk product editing with billing interval validation
• Improves Checkout with an option to pre-select the Save Payment Method checkbox
• Improves The subscription admin view with transaction details and upgrade eligibility
• Improves Subscription search with partial customer email matching
• Improves Coupon lists with accurate usage counts
• Improves Advanced Inventory loading performance
• Improves Stripe webhook logs with unmatched event details
• Improves Admin-created orders to prevent incorrect integration attribution
• Removes The non-functional bulk capture payments action
```

```markdown [🐞 Bug fixes]
• Fixes Duplicate charges when using saved payment methods
• Fixes Saved cards removing previously saved PayPal accounts
• Fixes Saved cards not being stored in Stripe Hosted Checkout
• Fixes Refunds on saved PayPal orders being sent to the wrong provider
• Fixes Removed saved PayPal accounts remaining chargeable
• Fixes Unstyled Payment Methods pages in the customer portal
• Fixes False payment method update failures after successful updates
• Fixes Licensed download links with secure signed URLs
• Fixes Store-managed Mollie renewals remaining unpaid
• Fixes Stripe renewal retries not being recorded correctly
• Fixes Reactivation of past-due or expiring subscriptions
• Fixes Subscription cancellation reasons and concurrent settings updates
• Fixes Public product listings exposing cost prices and stock counts
• Fixes Product and order endpoints accepting unsafe relation and scope parameters
• Fixes Unsafe input handling in retention reports
• Fixes Storefront coupon stacking to preserve the first applied coupon
• Fixes Maximum discount limits not applying at checkout
• Fixes Coupon restrictions not being enforced on admin orders
• Fixes Invalid coupon schedules and limits causing server errors
• Fixes Coupons not applying correctly to admin orders with variations
• Fixes Custom line items not being saved on existing orders
• Fixes Physical custom line items not entering shipping workflows
• Fixes Manual orders using incorrect subscription types
• Fixes Transaction endpoints returning unrelated transactions
• Fixes Incomplete refund details causing errors
• Fixes Payment links using the current catalog price instead of the order price
• Fixes Shop price range sliders rounding cents incorrectly
• Fixes Parent category filtering returning unrelated categories
• Fixes Variant search not matching variation titles
• Fixes Shipping zone edits clearing assigned shipping classes
• Fixes S3 credentials being cleared when saving settings
• Fixes Settings changes not applying with persistent caching
• Fixes Shipping totals on newly created orders
```

:::::

## FluentCart v1.6.0
*Released on Jul 29, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Subscription engine with store-managed subscription support
• Adds Store-managed renewal orders with payment links for all supported gateways
• Adds Optional automatic renewal charging with saved payment methods on supported gateways (Stripe, PayPal)
• Adds Full subscription lifecycle management, including pause, resume, skip, schedule, amount, status, and billing date controls
• Adds Subscription emails for renewals, reminders, upcoming charges, payment failures, and past-due notices
• Adds Bricks Products controls for empty categories, tags, and category visibility
• Improves Onboarding with clearer step descriptions and a prominent "Generate All Pages" action
• Improves Elementor blocks availability for FluentCart Free as an add-on
• Improves Storefront styling across checkout, customer profile, shop, and product pages
• Improves Admin tables with better column layouts and loading states
• Improves The subscription admin page with richer payment history and renewal details
```

```markdown [🐞 Bug fixes]
• Fixes Advanced Variation galleries syncing correctly on single product pages
• Fixes The content editor dialog toolbar and multisite editing issues
• Fixes Email preview and background email rendering
• Fixes Onboarding redirecting to the dashboard after completion
• Fixes File storage connection errors displaying proper error messages
• Fixes Reports page layout on iPad
• Fixes Product variant lists opening without filters
• Fixes Completed subscriptions showing stale next billing dates
• Fixes Bricks Products category filter controls updating dynamically
• Fixes Paddle price/product reuse to sync product/variation custom_data instead of creating duplicate catalog entries
```

:::::

## FluentCart v1.5.5
*Released on Jul 17, 2026*

::::: code-group

```markdown [🚀 Improvements]
• Improves Security by hardening the PayPal payment and subscription confirmation flow against unverified payment states
```

```markdown [🐞 Bug fixes]
• Fixes PayPal one-time payments to capture server-side so an order is marked paid only after the payment is actually completed
```

:::::

## FluentCart v1.5.4
*Released on Jul 17, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Bricks Blocks dedicated add-on with 15 new blocks
• Adds Cross-site campaign attribution with UTM tracking across connected sites
• Adds A "Getting Started" onboarding flow with Bricks and Elementor steps
• Adds Advanced MCP search across orders, customers, products, and subscriptions
• Improves Confirmation before switching to Advanced Variations
• Improves Shipping method visibility for admins and customers
• Improves Customer dashboard with date and loading refinements
• Improves Installment billing by enforcing a minimum of two installments
• Improves Storefront support for the price suffix filter hook
• Improves Translation readiness across the plugin
• Improves Security through ongoing audits and hardening across Core and Pro
```

```markdown [🐞 Bug fixes]
• Fixes PayPal first payments activating the correct subscription
• Fixes Duplicate PayPal subscription activations from simultaneous payment notifications
• Fixes PayPal refunds syncing correctly with FluentCart
• Fixes Paddle subscription status synchronization across additional billing scenarios (Pro)
• Fixes Bricks Products Grid responsive column layouts
• Fixes Custom Product Stock labels in Bricks rendering on the storefront
• Fixes Add to Cart shortcode honoring custom button text
• Fixes Rejected URL coupons not displaying an error message
• Fixes Revenue and order reports failing with missing grouping options
• Fixes Dashboard activity counts matching the activity list
• Fixes A rare crash when loading product variations
• Fixes Nested layouts rendering correctly in receipt PDFs (Pro)
```

:::::

## FluentCart v1.5.3
*Released on Jul 9, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Configurable Tax Display Styles with customizable tax labels
• Adds MCP AI support for profitability, subscription forecasts, and payment ledger access
• Adds Advanced AI report filters, pagination, coupon usage, and margin insights
• Adds Support for report add-ons in the Reports sidebar
• Adds Inline tax class creation for Tax and EU VAT settings
• Adds An option to hide product SKUs
• Improves Duplicate order protection during checkout
• Improves AI refund and subscription cancellation safety with confirmation
• Improves EU B2B reverse charge declarations on generated documents
• Improves Authorize.Net subscription reliability and retry handling
• Improves Bricks element labels
• Improves Storefront, checkout, and cart drawer styling
• Improves Expiration filters to include past-due subscriptions
• Improves Translation coverage across the admin and storefront
• Improves Integration support with partial product price updates
• Improves Security through ongoing audits and hardening
```

```markdown [🐞 Bug fixes]
• Fixes Shipping calculation for Stripe subscriptions with physical products
• Fixes Shipping tax calculation based on the selected shipping method
• Fixes Per-item shipping allocation accuracy
• Fixes Reverse-charge tax breakdowns across all order views
• Fixes Installment counts after checkout discounts
• Fixes Authorize.Net and Mollie installment billing cycles
• Fixes PayPal amount formatting
• Fixes PayPal installment cancellation detection
• Fixes Carts remaining locked after completed checkouts
• Fixes Product creation dates being overwritten during edits
• Fixes Stock badge labels for default variations
• Fixes Bricks Products Collection loading state
• Fixes Price range labels on Bricks product pages
• Fixes Database upgrades after plugin updates
• Fixes Licensed add-on downloads, including Page History
• Fixes Capability checks for the current customer session
```

:::::

## FluentCart v1.5.2
*Released on Jun 30, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds SSLCommerz payment gateway support
• Adds Product template type support for Bricks Builder
• Adds Inline variant selector in Advanced Variations group-edit summary bar
• Adds Per-variant checkboxes to scope bulk updates to selected variants only
• Adds Card update redirect flow for customer portal (Paddle and redirect-only gateways)
• Adds Dynamic extra settings fields extension point for Email Notifications
• Adds Filter fluent_cart/transaction/max_refundable_amount for gateway-level refund cap
• Improves Admin order builder to show labeled variation attributes
• Improves Tax breakdown with per-rate VAT lines across checkout, emails, PDF, and order views
• Improves EU VAT validation to work independently of reverse charge for domestic B2B
• Improves Subscription and order item names to show resolved variation attribute labels
• Improves Paddle multi currency handling
• Improves Labeled variation attributes consistently across Cart, Checkout, Customer dashboard, Emails, Invoices, PDF receipt, and admin order
```

```markdown [🐞 Bug fixes]
• Fixes Variation attribute label leaking into Authorize.Net and Mollie gateway names
• Fixes Duplicated variation titles in cart and checkout display
• Fixes Dark mode colors for alerts, inputs, icon buttons, and popover links
• Fixes Category block select border issue
• Fixes Stripe duplicate charges issue
```

:::::

## FluentCart v1.5.1
*Released on Jun 24, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Improves Advanced variations UI/UX
• Improves Inventory managements UI/UX
```

```markdown [🐞 Bug fixes]
• Fixes Schedule plugin audit issues recommended by WP Plugin Team
```

:::::

## FluentCart v1.5.0
*Released on Jun 23, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Advanced Variations with automatic combination generation, reusable attributes, swatches, smart variation selection, and bulk editing tools
• Adds Attribute Manager with reusable option sets, inline term creation, drag-and-drop sorting, and cross-tab synchronization
• Adds 8 built-in attribute sets including Color, Size, Material, Storage, Memory, Weight, Style, and Pattern
• Adds staged-save workflow with persistent save bar, discard support, and improved editing experience for complex products
• Adds guest-accessible payment links via the new {{order.payment_link}} smart code
• Adds fluent_cart/product_card/enqueue_assets hook for extending storefront product components
• Improves variation management performance, navigation, pricing tables, mobile responsiveness, admin layouts, and internationalization support
• Improves inventory integrations with enhanced stock change event handling
```

```markdown [🐞 Bug fixes]
• Fixes Variation editing, bulk update workflows, bundle synchronization, subscription stock switching, product search links, and PDF receipt tax display
• Fixes Security and stability issues with ongoing hardening across FluentCart Core and Pro
```

:::::

## FluentCart v1.4.2
*Released on Jun 18, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds EU/German withdrawal (Widerrufsbutton) compliance with public withdrawal page and two-step confirmation flow
• Adds Full order details, invoice numbers, and line items support for Authorize.net transactions
• Adds Paddle cross-currency handling support
```

```markdown [🐞 Bug fixes]
• Fixes Customer profile page issues when avatar requests are blocked by cookie banners
• Fixes Paddle currency detection during cross-currency validation
• Fixes Paddle and Authorize.net setup instructions and documentation
• Fixes Currency formatting consistency in the withdrawal admin table
• Fixes Security issues with ongoing audits and platform hardening
```

:::::

## FluentCart v1.4.1
*Released on Jun 12, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds MCP support 
• Adds Real-time cart sync across browser tabs
```

```markdown [🐞 Bug fixes]
• Fixes Duplicate database upgrade runs after plugin updates
```

:::::

## FluentCart v1.4.0
*Released on Jun 11, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds EU B2B reverse charge support across all order surfaces
• Adds Per-item tax rate breakdowns on checkout, admin, emails, PDFs, and receipts
• Adds Mixed-cart tax handling for inclusive and exclusive tax products
• Adds Per-variation tax inclusion overrides
• Adds Tax class selector for shipping overrides
• Adds City and postcode-based tax overrides
• Adds Country-specific EU VAT collection mode
• Adds Built-in tax rates for Africa, Americas, Asia, Europe, and Oceania
• Adds Tax enable/disable controls per country
• Adds Automatic tax calculation for admin-created orders
• Adds Tax setup step to the onboarding wizard
• Adds Separate price suffix labels for inclusive and exclusive taxes
• Adds Seller Tax ID in store settings
• Adds Reverse Charge (RC) badge on the Taxes admin page
• Adds `fluentcart_eu_vat_number_validate` filter for custom VAT validation
• Adds `fluent_cart/tax_collecting` filter for runtime tax control
• Adds `reset_tax` WP-CLI command
• Adds Store Digest emails with daily, weekly, and monthly schedules
• Adds Per-item coupon discounts in line meta with strikethrough display
• Adds B2B badges on admin and customer order pages
• Adds B2B purchase and reverse charge filters in orders table
• Adds Unit price rounding tooltip for 1-cent mismatches
• Adds Hash-based deep linking for settings sections
• Adds Configurable product list columns
• Adds `fluent_cart/show_admin_top_bar` filter
• Adds Bricks BuySection support with query-based product selection
• Adds Bricks product selection controls for Gallery, Content, Short Description, Stock, and Price Range elements
• Adds Bricks iframe embed support in Product Content element
• Adds Pricing Table product-per-row layout and configurable badges
• Adds Live settings propagation without page reloads
• Adds Automatic selection of the only available shipping method at checkout
• Adds Permission-based global search result visibility
```

```markdown [🐞 Bug fixes]
• Fixes Tax calculations and display issues across reverse charge, mixed carts, shipping labels, tax breakdowns, rate badges, tooltips, and coupon calculations
• Fixes Subscription currency display in billing columns
• Fixes Zero-value renewal orders appearing after subscription reactivation
• Fixes Subscription expiry race conditions, orphaned metadata, and invalid next billing dates
• Fixes Canceled subscriptions incorrectly retaining grace periods
• Fixes Missing subscription links on renewal orders and parent order fallback handling
• Fixes Payment retries being incorrectly blocked
• Fixes Stripe refund retrieval when refund data is not included in charge objects
• Fixes Paddle renewal migrations, double submissions, cancellation overlays, receipt validation, and end-of-period cancellation emails (Pro)
• Fixes Mollie mixed-cart tax calculations before payment processing (Pro)
• Fixes Checkout address priority, state validation, B2B field preservation, and country detection
• Fixes Coupon strikethrough display in modal checkout
• Fixes Coupon null reference errors when no coupons are applied
• Fixes Order currency display using store currency instead of order currency
• Fixes Fulfillment type inheritance from product variations in admin orders
• Fixes Shipping method title display on admin order details
• Fixes PDF rendering for billing names, fee summaries, and seller identity information (Pro)
• Fixes SVG logo path warnings after ZIP installation
• Fixes Webhook failures caused by 301 redirects on subdirectory installs
• Fixes Turnstile fallback handling when auto-verification fails
• Fixes NULL value rounding issues in subscription reports
```

:::::

## FluentCart v1.3.28
*Released on May 14, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Elementor widgets: Search Bar, Store Logo, Dashboard Button, and Package Description
• Adds Draggable and reorderable summary sections in the Elementor Product Info widget
• Adds Elementor Popup support for Single Product variations, gallery, and quantity
• Adds Sort By toggle for the Bricks Products Collection element
```

```markdown [⚡ Improvements]
• Improves Elementor widget grouping under the "FluentCart Product" category
• Improves 1-column checkout layout rendering in Elementor templates
• Improves LearnDash course management support
• Improves Mollie payment list currency handling
• Improves Coupon failure messages at checkout
• Improves Bricks element grouping under the "FluentCart" category
• Improves Admin menu spacing on mobile
• Improves Decimal trimming logic for tax rate formatting
```

```markdown [🐞 Bug fixes]
• Fixes Elementor Single Product widgets syncing with active variations
• Fixes Buy button state updates for active variations
• Fixes Stock badge clearing for variations without stock data
• Fixes Stock label rendering as raw markup
• Fixes Empty Elementor product widgets leaving empty wrappers
• Fixes Product-template widget visibility outside Single Product documents
• Fixes Elementor Product Info rendering and Select2 change events
• Fixes Pricing Table shortcode and block rendering with `group_by` tabs
• Fixes Single Product shortcode rendering for variations, thumbnails, and quantity
• Fixes Product description rendering with third-party shortcodes and blocks
• Fixes FSE rendering for Customer Dashboard, Product Card, Product Search, and Pricing Table blocks
• Fixes Admin receipt access on records showing not-found pages
• Fixes Search Bar widget "Same Tab" behavior
• Fixes Enter key submitting the product title form
• Fixes Bricks Product Title rendering consistency
• Fixes French overseas territory VAT mapping issue
```

:::::

## FluentCart v1.3.27
*Released on May 8, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds List/Grid view switcher and advanced product filtering for Bricks
• Adds Copy Variation ID action for simple product pricing panel
• Adds Licensing Sites, Site pages, and advanced site filtering
• Adds SubscriptionReactivated event
```

```markdown [🐞 Bug fixes]
• Fixes Order bump free-shipping checkbox issue
• Fixes Missing shortcode variables in PDF receipt emails
• Fixes Long file names overflowing receipt page download buttons
• Fixes Cart allowing mixed or multiple subscriptions
• Fixes Offline subscriptions with 100% recurring coupons issue when Subscription Activated
• Fixes Subscription reactivation after refunds
• Fixes PayPal IPN subscription handling
• Fixes Redundant admin table search requests
• Fixes Amount formatting and customer profile display in Site Detail view (Pro)
• Fixes PHP warnings from deleted/invalid store pages
• Fixes Admin menu active state style bleeding
• Fixes Bricks Builder dynamic tag name mismatch
• Fixes Authorize.net subscription issue
```

```markdown [🚀 Improvements]
• Improves Animation experience for table filters
• Improves Bricks Builder pagination rendering and performance
• Improves Product Pricing edit UX
```

:::::

## FluentCart v1.3.26
*Released on May 5, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Square Payment gateway
• Adds Private products support in discounts, coupons, and order bumps
• Adds Subscription setup fee to receipts and emails
```

```markdown [🐞 Bug fixes]
• Fixes Order/invoice dates showing previous day in profiles
• Fixes Coupon expiration timezone mismatch
• Fixes Duplicate success toast on product update
• Fixes Email preview created_at DateTime issue
• Fixes Safari chevron icon visibility issue
• Fixes Menu button and dropdown styling issues
• Fixes LearnDash course expiry resolution for users
• Fixes Skip subscription field validation when subscription is disabled
• Fixes Auto-expand Additional display prices section when subscription is enabled
```

```markdown [🚀 Improvements]
• Improves button feedback with visual indicators only
```

:::::

## FluentCart v1.3.25
*Released on April 30, 2026*

::::: code-group

```markdown [🐞 Bug fixes]
• Fixes Sites with www and non-www counted as separate activations
• Fixes Subscription orders with coupon discounts getting stuck after checkout
• Fixes Duplicate renewal records created during payment processing
• Fixes Page freeze when clicking empty mini cart
• Fixes Max-width constraints and responsive padding on product pages
• Fixes Incorrect coupon expiration time in admin dashboard
• Fixes Shipping overcharge with multiple shipping classes in cart
• Fixes Free shipping adding class surcharges with multiple shipping classes
• Fixes Paddle subscriptions not cancelling immediately after refund
• Fixes Customer lifetime stats not updating after refund
• Fixes Double encryption when saving Stripe settings
• Fixes Raw transaction and subscription status keys shown in customer portal
```

```markdown [🚀 Improvements]
• Improves Product variation management
```

:::::

## FluentCart v1.3.23
*Released on April 28, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Subscription access end date in cancellation emails
• Adds Learndash: User specific course expiration respect to subscription/license
• Adds VAT numbers in PDF receipt address field
• Adds One click Licensed addon installer in addon page
```

```markdown [🐞 Bug fixes]
• Fixes Parse download token with ported site urls issue
• Fixes fee_total missing column issue for version upgrades
• Fixes Missing checkout info label in gateway settings
• Fixes Advance filter merge relation issue
• Fixes Timezone resolution against deprecated PHP 8.4 aliases
• Fixes Licenses package download issue for portes site urls
• Fixes Empty state rendering in dark mode for reports and dashboard
• Fixes Supports for comma decimal separator in product variant cost
• Fixes Use singular form for subscription interval units
• Fixes Close editor modal when navigating from iframe links
• Fixes Verify stock module active before inventory menu
• Fixes License status incorrectly shown as "Expired" during grace period.
• Fixes PDF custom template deletion faild issue
• Fixes Customer address update/delete permission issue
• Fixes Regular security audits and ongoing enhancements
• Fixes Activity title's route not working
```

```markdown [🚀 Improvements]
• Enhanced Paddle - allows all default emails, modifiable via filter hook
• Enhanced Adjust product-card and single-product styles
```

:::::

## FluentCart v1.3.22
*Released on April 23, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Gutenberg Package Description block
• Adds New stock management in Pro
```

```markdown [🚀 Improvements]
• Improves Package Description support for block themes & emails
• Improves Email templates with 5 new merge tags
```

```markdown [🐞 Bug fixes]
• Fixes Shipping zone list loading issue
```

:::::

## FluentCart v1.3.21
*Released on April 22, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Cloudflare R2 storage
• Adds Public access management in S3
```

```markdown [🐞 Bug fixes]
• Fixes PDF template block styling issue
• Fixes Warning for orderId null in checkout issue
• Fixes PayPal checkout security to ensure pricing integrity
• Fixes SKU duplicate issue in product variation creation
• Fixes Provider badge not displaying correctly on files
• Fixes S3 file deletion behavior
```

:::::

## FluentCart v1.3.20
*Released on April 21, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds EDD migrator
```

```markdown [🐞 Bug fixes]
• Fixes Products SKU index naming consistency issue
• Fixes Allow multiple variations without SKU issue
• Fixes Bundle product title with variation title visibility in checkout
• Fixes Block editor CSS loading inside the editor iframe issue
• Fixes Related Products block inspector layout and image overflow issues
• Fixes Invoice and Packing sub-menus issue
```

:::::

## FluentCart v1.3.19
*Released on April 20, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds New UI for variation editing
• Adds Packaging support and weight attributes for products
• Adds Search support in product list via simple filters
• Adds fluent_cart/product_url_with_front filter for post types register
```

```markdown [🐞 Bug fixes]
• Fixes Pricing format in price input fields
• Fixes Saved view conflicts with filters
```

:::::

## FluentCart v1.3.18
*Released on April 15, 2026*

::::: code-group

```markdown [✨ Newly Added]
• Adds Filter hooks to manage specific emails
• Adds Permission checks for the "Save as Views" filter
```

```markdown [🚀 Improvements]
• Improves PDF download functionality on the receipt page
• Improves Turnstile CAPTCHA handling
```

```markdown [🐞 Bug fixes]
• Fixes Loading animation issue across all pages
• Fixes License expiration handling issue
• Fixes Mollie subscription issues
• Fixes Paddle email notification compliance issue
• Fixes Deprecated timezone alias handling in OrderParser
• Fixes Issue where empty SKU string instead of null
• Fixes Modal checkout visibility toggle issue
• Fixes Typos and other issues in payment gateway settings
• Fixes PDF template preview issue
```

:::::

## FluentCart v1.3.17
*Released on April 07, 2026*

:::: code-group

```markdown [✨ Newly Added]
• Adds Fees API for custom fees in checkout
• Adds Add filterable frontend asset loading context for cart bundle
• Adds Shipping method new options Include,Exclude countries
• Adds Delete all test order action inside More option (All orders page)
• Adds Visual PDF Invoice Customizer
• Adds E-Invoice (ZUGFeRD / Factur-X) with EN 16931 profiling
```

```markdown [🚀 Improvements]
• Enhanced Development Hooks / Filter experience
```

```markdown [🐞 Bug fixes]
• Fixes Stock not updated after test order deletion
• Fixes Product duplicate not working in bulk edit page
• Fixes Downloadable file edit issue
• Fixes And Improves Turnstile
• Fixes Decimal value not allowed in shipping fee
• Fixes Handles Paddle recovery link
• Fixes Checkout Summary block consolidated into a single block
• Fixes Added restrictions to product child blocks
• Fixes Pagination showing stale page number after changing per_page
• Fixes Paddle discount issue
```

::::

## FluentCart v1.3.15
*Released on March 13, 2026*

:::: code-group

```markdown [✨ Newly Added]
• Adds Schedule reminder email for payment and subscriptions
• Adds Email preview for default template
• Adds Email editor Gutenberg
• Adds Email for Subscription cancel
• Adds Subscription activity logs in subscription page
```

```markdown [🚀 Improvements]
• Enhanced EU VAT reverse experience in checkout
```

```markdown [🐞 Bug fixes]
• Fixes CRM integration missing fields phone, postcode, state
• Fixes Custom checkout discount calculation issue
• Fixes Address validation issue
• Fixes Customer first_name and last_name change update WP user data
• Fixes Order payment calculation issue on amount updates
• Fixes Timezone issue for customer email
• Fixes Modal checkout issue with billing field
• Fixes Report product thumbnail issue
```

::::

## FluentCart v1.3.14
*Released on March 04, 2026*

:::: code-group

```markdown [✨ Newly Added]
• Adds Flutterwave for FluentCart
• Adds Early Payment for installment
• Adds Bulk product import
• Adds Customizable product shortcodes
• Adds Sale badge Gutenberg block
• Adds Out of Stock badge Gutenberg block
• Adds Product description Gutenberg block
• Adds Product image CDN support
```

```markdown [🐞 Bug fixes]
• Fixes Coupon per user limit issue
• Fixes Modal checkout cart not found issue
```

::::

## FluentCart v1.3.13
*Released on February 26, 2026*

:::: code-group

```markdown [✨ Newly Added]
• Adds SKU Gutenberg block
```

```markdown [🐞 Bug fixes]
• Fixes SKU sanitization issue
• Fixes Manual payment checkout instruction issue
• Fixes Payment method settings customization issue
• Fixes Zero decimal amount issue for Japanese currency
```

::::

## FluentCart v1.3.12
*Released on February 26, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Fixes caching issue during new version upgrades
```

:::

## FluentCart v1.3.11
*Released on February 25, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds GB Blocks: Related Products, Customer Dashboard Button, Store Logo
• Adds Media Carousel Block
• Adds Elementor Widgets: Checkout, Add to Cart, Buy Now Button, Mini Cart, Products, Product Carousel, Product Categories List
• Adds Razorpay Subscription Supports
• Adds Product SKU feature
• Adds Customer LTV recalculation action
• Adds Sync order statuses action
• Adds Test Data Cleanup Tool
• Adds First Name & Last Name Field Settings
```

```markdown [🚀 Improvements]
• Improves Inventory Manager Free (Previously Pro)
• Improves New Settings UI
• Schedules security audit for all modules
```

```markdown [🐞 Bug fixes]
• Fixes Gallery Image Overflow Issue
• Fixes Subscription validity expire events issue
• Fixes Minor issues
```

:::


## FluentCart v1.3.10
*Released on February 04, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds FSE Block Theme Support
• Adds Blocks & shortcodes: Mini cart, Product Carousel, title, image
• Adds Shortcode product categories
```

```markdown [🚀 Improvements]
• Improves Guttenberg Blocks into latest version (v3)
```

```markdown [🐞 Bug fixes]
• Fixes Missing tax breakdown on renewal email
• Fixes Missing VAT info on renewal order
• Fixes Dark-light theme conflict for addons promo
• Fixes Modal checkout responsive issue
```

:::

## FluentCart v1.3.9
*Released on January 27, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds Mercado Pago gateway (one-time payments)
• Adds Ghost product checkout
• Adds Gutenberg block: Add to Cart
• Adds Shortcode [fluent_cart_checkout_button]
• Adds Shortcode [fluent_cart_add_to_cart_button]
```

```markdown [🚀 Improvements]
• Improves security
```

```markdown [🐞 Bug fixes]
• Fixes IPN issues for some third-party gateways
• Fixes Dashboard styling issues
```

:::

## FluentCart v1.3.8
*Released on January 23, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds Instant checkout feature
• Adds Product Button block (Guttenberg)
• Adds Product duplicate feature
• Adds Copy variation ID option in variation context menu
```

```markdown [🚀 Improvements]
• Improves JS file size optimization
```

```markdown [🐞 Bug fixes]
• Fixes S3 driver directory seperator issue
```

:::

## FluentCart v1.3.7
*Released on January 20, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds Support for frontend templates
• Adds Order UUID / hash filter
• Adds Stripe metadata hook
• Adds Hook for autocomplete digital orders (default enabled)
```

```markdown [🚀 Improvements]
• Improves Translation support for receipt page
• Improves Frontend loader UI
• Improves Cart item count sync between backend and UI badge
• Improves Stripe subscription price update event handling
• Improves Validation error handling and messaging
• Improves Retention report components
• Improves Checkout, product, and loader styles
• Improves Checkout field defaults and labels
• Improves Text change: "Half year" → "Six month"
```

```markdown [🐞 Bug fixes]
• Fixes Hide consent section for stripe subscription
• Fixes Security issue in license APIs
• Fixes Product variation IDs not updating in DownloadFile
• Fixes ShopApp block list view & pagination issue
• Fixes Cart icon in body setting not working
• Fixes GroupKey bug in reports
• Fixes License rendering issue on customer profile
• Fixes Checkout empty state issue
• Fixes Address validation message and input label mismatch
• Fixes Missing required symbol for "Full Name" in checkout
```

:::

## FluentCart v1.3.6
*Released on January 8, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Fixes FSE theme support
• Fixes Checkout Agree Terms and Conditions issue
• Fixes Product Min-Max pricing issue
• Fixes Buy now section position issue
• Fixes Shortcode issue in cart and checkout page
• Fixes Subscription related order issue
• Fixes Checkout page broken on Breakdance builder
```

:::

## FluentCart v1.3.5
*Released on January 6, 2026*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Cart Model caching issue fixed
```

:::

## FluentCart v1.3.4
*Released on January 6, 2026*

::: code-group

```markdown [✨ Newly Added]
• Adds Bundle products
• Adds Stripe hosted checkout
• Adds Stripe appearance customizations support
• Adds Razorpay payment gateway addon (onetime)
• Adds 100% recurring discount
• Adds Order reference to Stripe metadata
• Adds New currency Ghanaian Cedi (GHS)
• Adds Turnstile invisible captcha
• Adds Email notification for offline payment
• Adds Items information in stripe metadata
• Adds WP user creation
• Adds Subscription retention & Cohort report
```

```markdown [🚀 Improvements]
• Enhanced Development hooks to customize checkout button text
• Enhanced Translations for different modules
• Enhanced More development related hooks and modules
```

```markdown [🐞 Bug fixes]
• Fixes Double confirmation email issue
• Fixes Order bump with subscription products
• Fixes NO_SHIPPING for paypal subscription issue
• Fixes Amount precision issue for paypal
• Fixes Update button issue for affiliate in coupon
• Fixes Checkout missing company name store issue
• Fixes Conflicts with Divi-5 Builder issue
• Fixes Customer last purchase invalid date issue
• Fix Downloads handling for object-based order
• Fixes S3 empty file validation issue
• Fixes downloadable file issue and empty file visibility
• Fixes Get paypal plan api endpoints issue
• Fixes Variation View Image & Text issue for Gutenberg
```

:::

## FluentCart v1.3.3
*Released on December 3, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Fixes Authorize.net compatibility issue with PHP versions
```

:::

## FluentCart v1.3.2
*Released on December 2, 2025*

::: code-group

```markdown [✨ Newly Added]
• Adds Private Product Status
• Adds Authorize.net payment gateway (Pro)
• Adds Recurring discount coupon
• Adds Checkout block
• Adds Product variation customization hooks
• Adds Thank You page payment instructions
```

```markdown [🚀 Improvements]
• Updates Reports graph design
• Updates Gateway customization design
• Updates Addon gateway management for future updates
```

```markdown [🐞 Bug fixes]
• Fixes handling of zero-decimal currency for Stripe
• Fixes hookable customer profile menu & icon issue
• Fixes coupon priority issue
• Fixes coupon calculation issues
• Fixes report card design issue
• Fixes group key SQL security issue
• Fixes EU VAT renderer issue on initial load
• Fixes variation title not showing for bump product
• Fixes wrong Stripe canceled_at date
```

:::

## FluentCart v1.3.1
*Released on November 19, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: License API Issues Fixed
```

:::

## FluentCart v1.3.0
*Released on November 19, 2025*

::: code-group

```markdown [✨ Newly Added]
• Introducing Paystack Payment Gateway
• Added Quarterly and Half-Yearly subscription billing intervals
• Coupons now supports email based restrictions
• Introducing REST API Doc: https://dev.fluentcart.com/restapi/
• Added new hooks and filters for developers
```

```markdown [🚀 Improvements]
• Security: Performed a paid third-party security audit (Patchstack) as part of ongoing hardening efforts
• Improved Translation support for multiple languages
• Improved Reporting performance and data accuracy
• Refreshed the checkout page design and optimized payment method re-rendering
• Better Multi-Site Support
• Improvement on Invoicing & Taxes
```

```markdown [🐞 Bug fixes]
• Bug fixes and Improvements
```

:::

## FluentCart v1.2.6
*Released on October 30, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Coupon usage database issue fixed

:::

## FluentCart v1.2.5
*Released on October 29, 2025*

::: code-group

```markdown [✨ Newly Added]
• More currency formatting options
• Multiple tax rates on checkout
• Compound tax rates calculation
• Accessibility improvements
• Payment gateway reorder for checkout page
• EU tax home country override
• Date time and number translation
• UTM reports
• Accessibility on checkout
• Gateway logo and label customization
• Order_by filter to ShopAppBlock
• SortBy Filter to ShopAppBlock
• Product Price Block support to ProductInfoBlock
• Order_paid_done hook
• More context to fluent_cart/checkout/prepare_other_data hook
• Customization Hooks in Thank You page
• Customization Hooks in checkout page
• Button style support for ShopApp Block
• Link toggle and target option to Product Title Block
• Missing translation strings
• Mollie payment gateway
```

```markdown [🐞 Bug fixes]
• Missing currency sign for new currencies
• Currency formatting issue for old thousand separator
• Subscription details for pricing type simple
• Setup fee displaying when disabled
• Tax name for AU set as “ABN”
• Buy now button style issue
• Product Excerpt style not working
• Inventory validation issue on default variation first load
• Always showing ‘in-stock’ in ShopApp and Product Single
• Quantity 10k leads to broken empty state
• JS event not calling after removing the last item
• Billing and Shipping address webhook issue
• Payment validation error message not showing
• Selected product not saving in ProductGallery and BuySection blocks
• Broken product gallery block
• Report colors issue for comparison
• Report child page navigation
• Loader not showing in product Modal
• VAT not showing in receipt
```

:::

## FluentCart v1.2.4
*Released on October 22, 2025*

::: code-group

```markdown [✨ Newly Added]
• CSS variables on cart drawer/shop page
• Product name on admin create order items
• New hooks for single product and shop page products
• New hook (fluent_cart/hide_unnecessary_decimals)
• Total on cart drawer
```

```markdown [🚀 Improvements]
• Refactor class name on frontend page
```

```markdown [🐞 Bug fixes]
• Product compare at price issue
• Variation rearrange update issue
• Console error and shipping method issue
• Validation message issue when deleting an order
• Static dollar sign appearing in price range
• Free Shipping issue that destroyed cart
• Undefined property issue on product page
• Exception property issue
• Remove force POST request validation for IPN
• Translation strings issue for all modules
• Payment method not showing issue on stripe
```

:::

## FluentCart v1.2.3
*Released on October 22, 2025*

::: code-group

```markdown [✨ Newly Added]
• Added LifterLMS integration
• Added LearnDash integration
```

```markdown [🐞 Bug fixes]
• Fixed Webhook Config Issue
```

:::

## FluentCart v1.2.2
*Released on October 16, 2025*

::: code-group

```markdown [✨ Newly Added]
• Shipping zone for whole world
• New currency support for BYN, IRR, MMK
• Shipping status to order summary (Frontend Customer Portal)
• Block icons and block preview
• Currency code and currency sign on pricing of product card
• Price format setting for product card block editor
• Clearable on tax and shipping class widget
• Pro notice on upgrade path
```

```markdown [🚀 Improvements]
• Product selection modal on product card 
  block editor instead of variation selection modal
```

```markdown [🐞 Bug fixes]
• Tax calculation issue based on store state settings
• Skip Inventory not working
• Issue with category parsing '&'
• Translation issue
• Item doesn't get deleted from the cart
• Css loading issue for blocks in template editor
• Report page navigation issue
• Single Product js issue
• Input rounded issue on store address which render under then country input
• Popover text breaking issue now it is word breaks
• Color issue on ProductInventory pro icon
```

:::

## FluentCart v1.2.1
*Released on October 5, 2025*

::: code-group

```markdown [✨ Newly Added]
• Custom Fields Plugins support for Products
• Terms & Conditions checkbox in the checkout page as settings
```

```markdown [🚀 Improvements]
• Reporting
```

```markdown [🐞 Bug fixes]
• Order Confirmation issue
• Custom Integration Renderer
```

:::

## FluentCart v1.2.0
*Released on October 14, 2025*

::: code-group

```markdown [🎉 Initial Release]
• Hello World!
• The first release of FluentCart is here!
```

:::
