# Happy flow: visitor to confirmed order

## Homepage and browsing

- Step 1: Visitor opens the site; country/region routing selects a storefront path such as /in.
- Step 2: Homepage loads Sanity sections and latest journal cards.
- Step 3: Contentful category handles select products; Medusa supplies live commerce information.
- Step 4: Customer opens a product page.
- Step 5: Product data comes from Medusa; editorial sections come from Contentful; page SEO can come from Sanity.
- Step 6: Browser receives interactive controls and optional tracking scripts.

## Product to checkout

- Step 1: Customer chooses an available variant and quantity.
- Step 2: A server action retrieves or creates the Medusa cart for the region.
- Step 3: Medusa adds the item and returns updated totals.
- Step 4: Storefront refreshes cart data and emits AddToCart only after a successful supported mutation.
- Step 5: Customer supplies email, shipping address and phone.
- Step 6: Storefront checks delivery options and selects the shipping method.
- Step 7: Customer selects Razorpay prepaid payment or COD.
- Step 8: For COD, customer completes checkout phone verification.
- Step 9: placeOrder completes the cart through Medusa.
- Step 10: On order success, storefront clears the cart cookie and redirects to /{countryCode}/order/{id}/confirmed.
- Step 11: Confirmation shows order details and uses canonical purchase data for tracking.

```mermaid
flowchart TD
    Home[Homepage] --> Product[Product and variant]
    Product --> Cart[Medusa cart]
    Cart --> Address[Address and shipping]
    Address --> Method{Payment method}
    Method -->|Prepaid| Razorpay[Razorpay checkout]
    Method -->|COD| OTP[Checkout phone OTP]
    Razorpay --> Complete[Complete cart]
    OTP --> Complete
    Complete --> Confirm[Order confirmation]
    Confirm --> Backend[Backend fulfillment and email]
```

## Session and data boundaries

- _medusa_cart_id stores the cart reference, not the cart contents.
- _medusa_jwt stores the customer auth token as an HttpOnly cookie.
- Cookie helpers configure seven-day lifetime, SameSite=Lax and Secure in production.
- Server actions use the token to obtain authorized data from Medusa.
- Browser form state is temporary; Medusa remains authoritative for the order.
- Region changes refresh relevant data and affect available prices/currency.
- A displayed CMS product card is not proof that the product has a valid price, stock or region availability.

## Other common journeys

- **Account:** use email/password, Google or phone OTP; inspect customer.ts and phone-otp.ts for the matching frontend action.
- **Gift bundle:** fetch backend bundle configuration, resolve variants, choose allowed options and submit to the bundle endpoint.
- **Journal:** query Sanity blog/blogTemplate1, build category-based URL, resolve featured-product handles through Medusa.
- **Newsletter:** form invokes the Brevo server action; email is normalized and added/updated in the configured list.
- **Early access:** current Brevo action targets list 7.
- **Gifting contact:** content can configure a contact email and subject; check the rendered CTA's action.

## Success checks for a developer

- Homepage, category and product pages render with working media on mobile and desktop.
- Variant selection changes the intended item and price.
- Cart quantity, removal and promotions produce consistent totals.
- COD is blocked until the checkout phone is verified.
- Prepaid confirmation corresponds to a real completed Medusa order.
- Order appears in Admin and the expected fulfillment/email flow runs.
- Failed payment or blocked checkout does not show a false order confirmation.

## Code references

- [Cart actions](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/cart.ts)
- [Cookies](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/cookies.ts)
- [Checkout modules](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/modules/checkout)
- [Bundle access](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/bundles.ts)
- [Brevo integration](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/brevo.ts)
