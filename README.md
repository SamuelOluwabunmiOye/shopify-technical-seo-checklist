# Shopify Technical SEO Checklist

Technical SEO checks for Shopify stores: redirects, structured data, sitemap and duplicates. Written in plain English for store owners and developers.

## Problems this fixes

Store owners usually come with one of these:

- "My traffic dropped after the redesign or migration."
- "Google shows old links that now give a 404 page."
- "My new products are not showing in Google."
- "Search Console says I have duplicate pages."
- "My product stars or prices disappeared from search results."
- "An app or a theme edit broke something and I don't know what."

Work through the sections below in order.

## Before you start

- Verify your store in Google Search Console
- Write down your starting numbers: pages indexed, clicks and impressions
- Export your current URL redirects as a backup (steps below)
- Do theme code work on a duplicate theme, not the live one

## 1. Can Google reach your store?

- Password protection is off (while it is on, search engines only see the password page)
- Your own domain is set as the primary domain
- Every other domain redirects to the primary domain, including the myshopify.com address
- Open yourstore.com/robots.txt and read it. It should not block pages you want in search
- Your key pages do not carry a noindex tag by mistake (check in the page source)

## 2. Sitemap

Shopify creates your sitemap automatically at yourstore.com/sitemap.xml. It links to separate sitemaps for products, collections, blogs and pages, and updates when you add content.

- Open yourstore.com/sitemap.xml and make sure it loads
- In Google Search Console, go to Indexing > Sitemaps, enter sitemap.xml and submit it
- If you use international domains, submit the sitemap for each domain
- Remember that the sitemap lists what exists. It does not guarantee Google indexes it. Use the Pages report in Search Console to see what was left out and why

To verify a store with Google, Shopify says password protection must be off. If you are not ready to launch, turn it off, verify, then turn it back on.

## 3. Redirects

Use redirects when a URL changes, a product is deleted or a store is rebuilt.

Where: Shopify admin > Content > Menus > URL redirects. Older guides say Online Store > Navigation. Shopify's current page uses the Content path.

Rules to know before you start:

- You can only redirect from a URL that is broken (shows "Page not found" or 404). If the old URL still loads a real page, the redirect will not work
- You cannot redirect URLs that start with /apps, /application, /cart, /carts, /orders, /services or /shop
- You cannot redirect the fixed paths /products, /collections and /collections/all
- Use a relative URL (like /collections/t-shirts) to stay on your domain and a full URL to go elsewhere
- To send people to the home page, enter / as the Redirect to
- One redirect applies to all your language and market subfolders
- 301 redirects are cached by browsers and search engines, so test in a private window and plan carefully before removing one
- Do not create a redirect from /404 to /. It stops your 404 page from showing in the theme editor

Example: a deleted product at /products/blue-t-shirt can redirect to /collections/t-shirts.

Hidden content: if you hide a collection or set a product to Draft, its URL becomes a 404, so a redirect can work. If you make it visible again, Shopify deletes that redirect automatically.

Bulk work:

1. Download Shopify's sample redirect CSV from the URL redirects page and use it as your template.
2. Click Import and upload your file.
3. Review the import summary. Shopify also emails a log of any rows that failed.
4. If a row's Redirect from matches an existing redirect, the import updates it instead of creating a new one.

Redirect test: open 5 to 10 old URLs and check each one lands on the right page.

## 4. Duplicate URLs

The same product can be reached at /products/name and at /collections/name/products/name. Shopify themes add canonical tags to handle this, but custom edits and apps can break it.

- Open a product page, view the page source and search for "canonical". It should point to one clean URL
- Check collection, page and blog URLs the same way
- In Search Console, look in the Pages report for "Duplicate" messages
- Make sure www, non-www and myshopify.com all end up on your primary domain
- Do not delete old URLs without a redirect

## 5. Structured data

Structured data helps Google show prices, availability and reviews in results.

- Shopify's structured_data Liquid filter outputs JSON-LD for products and articles. Theme Store themes use it
- Products with variants are output as a ProductGroup, products without variants as a Product
- The default product output includes name, description, image, brand, price, availability and URL
- Fields like SKU, GTIN, reviews and return policy are not in Shopify's example output. Check your own page's output, and add them with theme code or an app if you need them
- Test a product page and an article page in Google's Rich Results Test
- Look for errors and warnings
- If you use a reviews app, check that it does not add a second copy of the same markup that conflicts with the theme's
- If you edit the theme code, test again in the Rich Results Test after every change

## 6. robots.txt

Shopify's default robots.txt works for most stores. You can edit it with a robots.txt.liquid template, but only do it if you know exactly why.

- Edit on a duplicate theme first
- Changes apply instantly but crawlers do not react instantly
- "Indexed, though blocked by robots.txt" in Search Console is a normal message and usually not a problem

## Audit report template

```
Store:
Date:
Theme copy name:

Password protection off: Yes / No
Primary domain set: Yes / No
Other domains redirect: Yes / No
Sitemap submitted: Yes / No
Redirects tested: Yes / No
Canonicals checked: Yes / No
Rich Results Test passed: Yes / No

Pages indexed before:
Pages indexed after:

Problems found:
1.
2.

Fixed: Yes / No
Owner approved: Yes / No
```

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Shopify can change its admin over time. Check the Shopify Help Center for current steps.

## Want a technical SEO check?

I check and fix technical SEO issues on Shopify stores, working on a theme copy so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f

## License

MIT
