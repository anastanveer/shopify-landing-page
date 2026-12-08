# PackSlip marketing website

Live: https://packslip.arsdeveloper.co.uk/
Published app: https://apps.shopify.com/packslip-dev

## Verified plan terms — 8 December 2026
Free Core includes packing slips, invoices, exports, packing queue, SKU pick lists and core verification/tracking. Optional AI Pro is US$9.99/month with a 14-day trial for eligible first subscriptions and 100 AI credits per UTC calendar month. AI requests/briefs use 1 credit; statement uploads use 20. No automatic overages. Third-party service fees can apply. Shopify presents subscription terms before approval.

## Source and assets
Static index.html retains the existing Tailwind/GSAP design. dispatch-sample.webp and queue-review-sample.webp are actual product captures with fictional test-store orders, not merchant performance. Metadata, FAQ JSON-LD and llms.txt use the same plan terms. Existing root URL, canonical and section anchors are retained. Historical media URLs are not deleted, but old all-free demo media is no longer promoted.

## Deployment
Hosted at /home/arsdojcg/packslip.arsdeveloper.co.uk on existing Namecheap hosting. Before the 8 December release, both marketing sites were archived privately in /home/arsdojcg/packslip-marketing-backups/20261208. Stage files, verify hashes, publish images first, then llms/sitemap, and index.html last. Do not overwrite .htaccess, certificate validation, unrelated sites or private files.

## Verify
Check the root, both image URLs, llms.txt and sitemap.xml return200; test install/legal links, FAQ interaction, mobile overflow, metadata and JSON-LD. Do not claim live carrier/warehouse connectivity without valid merchant credentials. Exchanges and unsupported monetary settlements stay in Shopify Admin.
