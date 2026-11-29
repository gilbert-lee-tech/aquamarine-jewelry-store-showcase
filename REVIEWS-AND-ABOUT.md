# Six more weeks: customer reviews and an About us page

After the [two weeks of photo crops, phone apps and faster builds](MORE-CHANGES.md), the owner kept filling the shop. Between October 17 and November 28 the owner made 555 more saves from a phone, and the shop grew from 69 pieces to 287.

Two requests in that time changed what the site is for. Until then it showed the jewelry. Now it also shows what buyers say about the shop, and how buying from it works.

Each change went the same way as before: an issue, a branch, a try on the dev site, a pull request into the live branch, and a tag before each release.

| What the owner wanted | What changed |
|---|---|
| A place for her five-star Facebook Marketplace reviews. The owner had added them as a "Review" category with two "products" full of screenshots. | A Reviews page, with one card per review, quotes on the home page, and a Reviews section in the admin. |
| One page for the shop's story, rules, pick-up and shipping, and FAQ, instead of the same block of text in every listing. The page should be made of sections she can add, remove and reorder. | An About us page built from sections, which she arranges in the admin. |

## 1. A page for customer reviews

The owner's reviews were screenshots from Facebook Marketplace, put together into 26 collages. To get them on the site, the owner created a "Review" category and two products, "2025 Customer's Reviews" and "2026 Customer's Reviews", with the collages as their photos.

That worked, but the site treated the reviews as jewelry. They appeared among the pieces for sale and in the piece count, their pages had a "Message for price" button, and "Review" sat in the menu between bracelets and earrings. The words were only inside pictures, so search engines and screen readers could not read them.

| The Reviews page | Quotes on the home page |
|---|---|
| ![The Reviews page on a phone: a five-star headline with the count, then quote cards](docs/images/reviews-page-phone.jpg) | ![Three quote cards under "What customers say" on the home page, with a "Read all reviews" button](docs/images/home-reviews-phone.jpg) |

*Customer names are blurred in these screenshots.*

- **26 collages became 98 reviews.** A script finds the dividing lines in each collage and saves one screenshot per review. It checks each collage against the reviewers it expects, and it handles a review repeated across two collages. I checked a contact sheet of the results before using them. Then each review was typed in: name, date, stars, the words, and the strengths the buyer ticked.
- **A page that stays short.** It opens with a five-star headline and the number of reviews, counted from the list (98 at launch, 101 now). Six quote cards come next, and the rest are folded under "Show more" as small cards, two per row on a phone. A tap on "Screenshot" opens the original over the page, and the phone's Back button closes it again.
- **Reviews show up around the site.** There is a rating line and three quotes on the home page, a line on every product page, and a link in the footer. They are not in the top menu, by choice.
- **The owner adds new ones herself.** The admin has a Reviews section. Only the name is required, so a half-filled save cannot break the site. The stars are five buttons to tap instead of a dropdown, and a "★ Home page" marker shows which three are on the home page. The owner has added three reviews since.
- **I cleaned up the old entries.** Usually only the owner changes products. This time I removed the two review "products" and the "Review" category in a release myself, after checking that every review had moved to the new page.

## 2. An About us page the owner arranges herself

Every Marketplace post and many product descriptions ended with the same long block: how long the shop has been selling, its rules, pick-up and Canada Post options, and a FAQ. In October I had built a page with three fixed parts (policy, shipping and FAQ), and then put it on hold.

This time the owner was specific. The page should be made of sections. Each has a header, which can be left out, and some text. The owner wants to add sections, delete them and change their order.

| In the admin | The top of the page | A section |
|---|---|---|
| ![The admin on a phone: a Page title field and five sections, each with up and down arrows, and an Add section button](docs/images/admin-about-sections-phone.jpg) | ![The About us page: the title and links to each section](docs/images/about-top-phone.jpg) | ![The Shop Policies section: its header between two thin lines, then a short list of rules](docs/images/about-section-phone.jpg) |

- **One list in the admin.** A Page title, which is also the link at the bottom of every page, then the sections. The list opens collapsed, showing only each header, so the order is easy to see. Each section has up and down arrows, which work with a thumb on a phone, as well as Remove and Add section.
- **Three header styles to choose from.** I mocked them up on the real page at phone width. The one chosen puts each header in the shop's aquamarine between two thin fading lines, like the wordmark on the owner's Marketplace cards. Long headers that wrap onto two lines keep a short line on each side.
- **No arrangement can break the site.** A section with no text is skipped. If every section is removed, the page says "coming soon" and its links disappear, but the page itself stays, so a link someone has shared still works.
- **Her text, as she wrote it.** The page starts with her five sections. The only changes were light formatting (bullet points, bold questions, clickable links), one spelling fix, and two headers for sections that had none, which she can rename.

## How long it took

The times are when each change went live, Pacific time.

| When | What |
|---|---|
| Oct 26, 16:58 | Issue opened for the reviews page |
| Oct 26, 21:32 | Reviews page released, with 98 reviews |
| Oct 26, 22:13 | Old review products and the "Review" category removed |
| Nov 27, 18:21 | Issue opened for the About us page |
| Nov 27, 21:14 | About us page released |

Both went from request to live in one evening, with a try on the dev site in between.

## What I took from it

- **Something that looks like a product may not be one.** The owner used the tool she had, a category and a product, for something that was neither. Seeing what she was trying to do mattered more than how she did it.
- **Let the owner arrange things, and make every arrangement safe.** Sections she can add, remove and reorder are only useful if no combination of them can break the site.

---

The source code and the shop's content are kept in a private repository. Back to the [README](README.md).
