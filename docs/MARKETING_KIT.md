# Marketing kit

Free ways to get *Vendtier: Wholesale by Brand* its first installs and reviews:
listing tweaks to test, ready-to-send outreach messages, and post drafts.
Written November 2026, right after the app went live
(<https://apps.shopify.com/vendtier-wholesale-by-brand>).

Everything in `[brackets]` is a placeholder. Personalize every message:
generic messages are the ones that get no replies.

Emails and partner pitches are written as the team ("we") and signed
**The Vendtier team**, never with a personal name. Community posts
(section 4) stay first person, since they're posted from your own accounts.

See also: [APP_STORE_LISTING.md](APP_STORE_LISTING.md) (the approved listing
copy these tweaks would change).

---

## Rules that apply to everything below

- **Reviews (Shopify policy, in force since 7 July 2026):** never offer
  anything for a review (no free month, no feature unlocks, no "thank you"
  gift), never ask for a *positive* or five-star review, never send review
  requests by email to merchants who didn't agree to email, never ask during
  onboarding, never pressure anyone to change a review. Breaking this can get
  a large share of the app's reviews removed. Ask only merchants who use the
  app, in neutral words, after it worked for them.
- **Cold email:** one store at a time, written for that store. Say who you
  are, include a postal address and a one-line opt-out, and stop at one
  follow-up. Only email addresses a store publishes for business contact.
  (CAN-SPAM in the US and CASL in Canada apply to the recipient's country; this
  isn't legal advice.)
- **Listing copy** keeps the App Store rules already followed in
  APP_STORE_LISTING.md: no superlatives, statistics, testimonials or Shopify
  trademarks, and no prices outside the Pricing section. Outreach messages
  aren't the listing, so they can mention the price and trial.

---

## 1. Listing tweaks to test

Change one thing at a time and give it 2–3 weeks, noting the app's position
for each search term before and after (search logged out, or in a private
window).

### Title (30 characters max)

The title appears to carry the most search weight, and "Vendtier" spends a
third of it on a word nobody searches. Candidates:

| Title | Chars | Covers |
|---|---|---|
| `Vendtier: Wholesale by Brand` (current) | 28 | wholesale, brand |
| `Vendtier: Wholesale Discounts` | 29 | wholesale, discount(s) |
| `Vendtier: B2B Brand Discounts` | 29 | B2B, brand, discount(s) |

Recommended first test: **`Vendtier: Wholesale Discounts`**. It matches the
most common phrase in this category, and the subtitle still carries the
per-brand idea.

To change it: rule 4.1.1 requires the app name in `shopify.app.toml` to match
the listing, so update `name` there and deploy along with the listing edit.
Check in the listing editor whether a name change sends the listing back to
review before submitting it.

### Subtitle

Current (keep unless testing): *Give each customer their own discount on each
brand you sell*

Alternative that adds the search words:
*Wholesale discounts per customer, set separately for each brand*

### Search terms

Current: `wholesale discount`, `customer pricing`, `brand discount`,
`B2B discount`, `automatic discount`.

Before changing them, search each candidate below and see which apps rank on
page one. Prefer terms where page one has apps with few reviews:

`wholesale pricing`, `customer specific discount`, `vendor discount`,
`trade discount`, `B2B pricing`, `tiered wholesale`, `customer discount`.

If the editor allows more than five, add the best of these instead of
replacing the current ones.

### Free plan (done 23 November 2026)

Paid-only apps with zero reviews are the most common reason new apps report
for installs that don't stick, so there's now a **Free plan for up to 2
brands**, with `premium-plan` for unlimited brands. Merchants can use the
app, see a real result and leave an honest review. Setup and behavior:
[SETUP.md §9](SETUP.md#9-billing-public-app-only). Outreach should lead with
it: "free for up to two brands" lowers the bar to trying it.

---

## 2. Finding stores to contact

Target: Shopify stores that **sell wholesale and carry several brands**
(distributors, multi-brand retailers in beauty, outdoor, pet, auto parts,
supplements, salon and spa supply).

Google searches that surface them:

- `"wholesale" "apply" inurl:collections/vendors` (Shopify stores expose a
  vendors page when they list brands)
- `"wholesale account" "brands we carry"`
- `"trade account" "our brands" "powered by shopify"`
- `inurl:pages/wholesale "brands"`

Other sources:

- **Competitor reviews:** read the 1- to 3-star reviews of the large
  wholesale apps for complaints about not being able to set discounts per
  vendor, brand or collection. Those merchants already have the problem.
- **Shopify Community and Facebook groups:** questions like "different
  discount per customer per vendor".

Track every contact in a simple sheet:

| Store | URL | Contact | Brands seen | Date sent | Follow-up | Reply | Installed | Set up | Review asked |
|---|---|---|---|---|---|---|---|---|---|

Pace: 3–5 a day in the first week, then about 10, each one personalized
(see "Sending tips" below).

---

## 3. Outreach messages

### 3a. First email to a multi-brand wholesale store

**Subject:** Different wholesale discount per brand for [Store name]?

> Hi [first name or "[Store name] team"],
>
> We were looking at [Store name] and saw you carry [Brand A], [Brand B] and
> [Brand C] and offer wholesale accounts. Stores like yours often need a
> retailer to get, say, [20%] on [Brand A] but only [10%] on [Brand B],
> because the margins differ by brand. In Shopify that usually means
> discount codes per customer or manual draft orders.
>
> We built a small app, Vendtier, that does exactly that: you set each
> customer's discount for each brand on their customer page, and it applies
> automatically at checkout, with no codes.
>
> It takes about 5 minutes to set up and is free for up to two brands.
> Premium ($19.99 a month) adds unlimited brands and discounts by customer
> tag, so every [dealer/salon/stockist] you tag, say, [gold-dealer] gets the
> same brand discounts at once. You'll find it by searching "Vendtier" on
> the Shopify App Store. If you'd like a hand, just reply and we'll walk you
> through it by email, or on a quick call if you prefer.
>
> The Vendtier team
> Chaftari Development · [postal address]
> If this isn't relevant, reply "no" and we won't write again.

No link in outreach emails (changed 4 December 2026). Drafts made through the
Gmail connector have every link rewritten into a `google.com/url?…` redirect
that expires after a day; after that, recipients who click see a Google
"redirect notice" page instead of the App Store. Naming the listing avoids it,
and a link-free first email is also gentler on spam filters. If you write an
email by hand in Gmail, a normal link is fine.

### 3b. One follow-up (5–7 days later, same thread)

Three wordings; rotate them so no two follow-ups in a day read the same.
Greet the store by name ("Hi [Store name] team,", never "Hi there"), and use
the same word for their customers as the first email did (wholesale
customers, trade customers, dealers, stockists...). No links, and no "free"
(the first email already said it).

> **A.** Hi [Store name] team,
>
> Following up once on the note below. If per-brand discounts for your
> [customers] would save you time, just reply and we'll help you set it up
> by email.

> **B.** Hi [Store name] team,
>
> Just checking this reached the right person. If your [customers] get
> different discounts on different brands, Vendtier can apply them at
> checkout for you. Reply and we'll walk you through setup by email.

> **C.** Hi [Store name] team,
>
> One last note from us on this. If different discounts per brand for your
> [customers] would be useful, reply and we'll help you get set up by email.
> Otherwise, no need to reply.

Every follow-up ends with the full sign-off, address included (commercial
email needs a postal address in each message):

> The Vendtier team
> Chaftari Development · Bakhaaze Building, Kaslik Main Street, Sarba, Jounieh, Lebanon
> If this isn't relevant, reply "no" and we won't write again.

Send follow-ups over two or three days rather than all at once.

### 3c. Short version for Instagram, LinkedIn or a contact form

> Hi! We saw [Store name] sells [Brand A] and [Brand B] wholesale. We built a
> Shopify app that gives each wholesale customer their own discount on each
> brand, applied automatically at checkout. Happy to help you set it up if
> that's useful. No worries if not!

### 3d. Merchant who left a low review on a competitor

> Hi [first name], we came across your review of [competitor app], where you
> mentioned [their exact complaint, for example "you can't set a different
> discount per vendor"]. We built Vendtier for that case: each customer gets
> their own discount per brand, applied automatically at checkout. If you're
> still looking, it's free for up to two brands, and we're happy to walk you
> through setup by email.
>
> The Vendtier team, Chaftari Development · [postal address]
> Reply "no" and we won't write again.

Don't criticize the other app. Point only to the problem they described.

### Sending tips (staying out of spam)

- **Ramp up slowly.** vendtiersupport@gmail.com is a new account: send 3–5
  a day in the first week, then up to 10. Use Gmail's **Schedule send** to
  spread them across the recipient's morning.
- **Warm the account.** Use it normally too: answer support email, and
  have a couple of people you know email it and get replies.
- **Look like a person.** Gmail display name "Vendtier", the app icon as the
  profile photo.
- **Test placement first.** Send one draft to mail-tester.com (aim for 9+/10)
  and one to a personal Outlook and Gmail address to see which folder it
  lands in.
- **Keep each email different.** Vary the subject and opening per store
  (the daily job does this); plain text, one link, no attachments or
  tracking, "free" at most once.
- **Honor every "no" immediately.** Spam reports from recipients hurt
  delivery far more than anything in the email itself.
- **Help by email first.** Lead with "reply and we'll walk you through it";
  offer a call only as an option. A call is a big ask from a stranger.
- **Later, not free:** your own domain (around $10 a year) with SPF, DKIM and
  DMARC looks more professional; it needs the same slow warm-up.

---

## 4. Community posts

### 4a. Shopify Community answer

Reply only where someone asks about per-customer, per-brand or per-vendor
wholesale discounts. Answer the question first.

> There are a few ways to do this:
>
> 1. **Shopify's built-in discounts:** a discount code limited to one
>    customer and one brand's collection works for a handful of customers,
>    but you need one code per customer-and-brand combination, and customers
>    have to remember and enter them.
> 2. **An app** that stores each customer's discount per brand. Disclosure:
>    I built one, Vendtier (https://apps.shopify.com/vendtier-wholesale-by-brand),
>    which applies them automatically at checkout. Other wholesale apps handle
>    per-customer price lists too.
>
> For your case ([their details]), I'd start with [honest recommendation].

Always say you built it. If the built-in option is enough for them, say so.

### 4b. Reddit launch post (r/ShopifyApps or r/SideProject, check each subreddit's rules first)

**Title:** I built a Shopify app for wholesale discounts that differ by brand.
Looking for feedback.

> I built this for a client whose store sells several brands to
> wholesale customers. Each retailer had negotiated different discounts per
> brand, and handling that with discount codes was a mess.
>
> So I built Vendtier: you register your brands, then set each customer's
> discount for each brand from the customer page. It's applied automatically
> at checkout through a Shopify discount function, so there's nothing to add
> to the theme.
>
> It just went live on the App Store:
> https://apps.shopify.com/vendtier-wholesale-by-brand
>
> I'd really like feedback from anyone who sells wholesale: does this match
> how you set wholesale terms? What would you need before using it?

### 4c. Facebook group post (no link in the post unless the group allows it)

> For anyone selling several brands wholesale: how do you handle retailers
> who get a different discount on each brand?
>
> I've seen people use one discount code per customer, separate price lists,
> or manual draft orders. Curious what works for you. (I built a small app for
> this after a client ran into it, happy to share it if anyone wants, but
> mostly interested in how others do it.)

---

## 5. Pitches to partners and writers

### 5a. Author of a "best Shopify wholesale apps" article

**Subject:** A per-brand option for your wholesale apps list

> Hi [name], we read your [article title]. One case it doesn't cover:
> stores that give each wholesale customer a different discount on each
> brand. That's the only thing Vendtier does, applied automatically at
> checkout with no codes.
>
> If you'd like to try it for an update, we'll set you up with a free
> account on a development store and walk you through it.
>
> https://apps.shopify.com/vendtier-wholesale-by-brand
>
> The Vendtier team, Chaftari Development

Follow up once after a week, then stop.

### 5b. Agency or freelancer who builds B2B stores

> Hi [name], we saw you build wholesale and B2B stores on Shopify (for
> example [client or portfolio piece]). We make Vendtier, an app that gives
> each wholesale customer their own discount per brand, applied automatically
> at checkout. It's useful for clients who distribute several brands.
>
> If you have a client with this need, we'll do the setup with you or them
> for free, and we're happy to add features you run into. Development stores
> are free to test on.
>
> The Vendtier team

### 5c. A complementary B2B app (similar size, not a competitor)

Good fits: wholesale order forms, net terms or invoicing, B2B registration
and approval, quick order lists.

> Hi [name], we make Vendtier (per-brand wholesale discounts at checkout).
> Our apps solve neighboring parts of the same wholesale setup, and we think
> our merchants would use both. Would you be open to mentioning each other,
> for example a "works well with" line in our docs or onboarding, or a joint
> setup guide?
>
> The Vendtier team

---

## 6. Content

### YouTube tutorial (public, unlike the review screencast)

**Title:** How to give wholesale customers a different discount per brand on
Shopify

**Description:**

> Step by step: set a separate wholesale discount for each customer on each
> brand you sell, applied automatically at checkout with no discount codes.
>
> 0:00 The problem: one retailer, different discounts per brand
> [timestamps from the recording]
>
> App used: Vendtier: Wholesale by Brand
> https://apps.shopify.com/vendtier-wholesale-by-brand

Show the problem first (a cart with two brands and the discount codes
alternative), then the setup, then the checkout result.

### Website (live since 25 November 2026)

Static pages in `web/public/`, deployed with the app's Cloudflare Pages site.
Opening `brand-gating.pages.dev/` directly (outside Shopify admin) redirects
to the product page; inside admin the app loads as before.

- Product page: <https://brand-gating.pages.dev/vendtier/>
- Guide: <https://brand-gating.pages.dev/guides/wholesale-discount-per-brand-shopify/>
  (discount codes vs. B2B price lists vs. an app)
- Comparison: <https://brand-gating.pages.dev/compare/vendtier-vs-wholesale-apps/>
  (honest: what Vendtier doesn't do)
- `sitemap.xml`, `robots.txt`

Use the guide link in community answers and replies; it helps more than
the App Store link when someone is still comparing options. Next: add the
tutorial video once recorded, and submit the sitemap in Google Search
Console and Bing Webmaster Tools. A branded address (free `vendtier.pages.dev`
as a separate Cloudflare project, or a paid domain) can come later.

### First customer (custom app)

They can't review the public listing, because they use the separate custom
app. Ask them instead for a short case study for the website (with their
permission and their own words): what they were doing before, and what changed.

---

## 7. Asking for a review

The in-app request is already handled by
[web/src/api/reviews.js](../web/src/api/reviews.js) (Shopify's own pop-up,
only after brand discounts are in use). For merchants you've helped
personally:

- **At the end of a setup call where the discount worked:**
  "If you get a minute once you've used it a bit, a review on the App Store,
  whatever you think of it, helps a lot."
- **In a support reply after fixing their issue**, in the same conversation
  they started:

> Glad that's working now. If you have a moment, we'd value your honest
> feedback on the App Store, it helps us improve the app:
> https://apps.shopify.com/vendtier-wholesale-by-brand#modal-show=WriteReviewModal
> No pressure either way.

Ask each merchant once. If they don't leave one, don't ask again.

---

## 8. Milestones

| Milestone | What it unlocks |
|---|---|
| First 5 reviews | Better listing conversion; one of the Built for Shopify requirements |
| 50 net installs from active stores on paid Shopify plans + 5 reviews + good recent rating | Apply for **Built for Shopify** (Partner Dashboard → Distribution → Apply now): badge, search ranking boost, eligibility for the homepage and "Picked for you" |
| Good standing | Eligible for the weekly "In the spotlight" homepage pick (chosen by Shopify, not guaranteed) |
