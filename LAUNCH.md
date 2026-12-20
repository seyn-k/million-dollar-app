# Launching Paidly

Visitors land on the hero page, press **Try it free**, get 3 free invoices, then see a subscribe screen. Invoices they already made stay editable and downloadable.

The whole site is one file, `index.html`. No server, no database, no monthly hosting bill.

## 1. Put it online (free, ~10 minutes)
- **Netlify Drop**: go to app.netlify.com/drop and drag the `paidly-site` folder onto the page. You get a live link straight away.
- Or **GitHub Pages / Cloudflare Pages / Vercel**: all free for a static site like this.
- Buy a domain (about $10/year) and connect it. A name with "invoice" in it helps people find it on Google.

## 2. Turn on payments (Stripe, no code)
1. Create a Stripe account, then **Payment Links**, then a **$5/month subscription**.
2. Under "After payment", choose "Don't show confirmation page" and redirect to:
   `https://YOURDOMAIN/?pro=YOUR-SECRET-WORD`
3. In `index.html`, near the top of the script, fill in `CONFIG`:
   ```js
   stripeLink:'https://buy.stripe.com/your-link',
   proCode:'YOUR-SECRET-WORD',
   price:'$5',
   freeLimit:3   // free invoices before the subscribe screen
   ```
4. Re-upload the folder.

**Honest limit:** Pro is unlocked in the buyer's browser. Someone technical could find the secret word and unlock it free. That's fine while you're testing whether people will pay. Once real money comes in, the next step is proper accounts and license checks (that needs a small backend, and I can build it).

## 3. Get your first users
- Post it where freelancers hang out: r/freelance, r/graphic_design, Indie Hackers, Facebook freelancer groups. Lead with "I built an invoice tool for freelancers, try 3 invoices free, no signup", not with an ad.
- The "Made with Paidly" line on every free invoice is free advertising: each invoice sent puts you in front of a new business.
- Write a few helpful pages that answer what people search for, like "invoice template for photographers" or "how to write a payment reminder email". Each one links to the tool.

## Realistic expectations
Invoice tools are a proven category, and some free generators earn real money. A new site, though, usually takes **months** of steady promotion before it earns anything meaningful. Aim for your first 100 users first, then your first paying customer.
