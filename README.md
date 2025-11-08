# Le blog Zénith

"Le blog Zénith" is a modern, clean, and responsive static blog website created with pure HTML and CSS. It's designed to be a platform for discovering the latest weekly offers from various supermarkets.

This project was built to be lightweight, fast, and easily deployable on any static hosting provider.

## Features

-   **Pure HTML & CSS:** No JavaScript, ensuring maximum performance and simplicity.
-   **Responsive Design:** Mobile-first layout that adapts to desktops, tablets, and phones.
-   **SEO Optimized:** Clean, semantic HTML structure with proper meta tags for better search engine ranking.
-   **Modern UI:** A clean and professional design inspired by the "Zenith" theme, using the "Inter" font.
-   **Easy to Customize:** Well-structured CSS with variables for easy modification of colors and fonts.

## File Structure

The blog now uses a category-based structure.

```
/
├── index.html                      # Homepage (displays latest articles)
├── offers.html                     # Main hub listing all supermarket categories
├── about.html                      # About sub-page
├── contact.html                    # Contact sub-page
│
├── category-checkers.html          # Category page for Checkers
├── article-checkers-specials.html
├── article-checkers-xtra-savings.html
├── article-checkers-planning.html
│
├── category-shoprite.html          # Category page for Shoprite
├── article-shoprite-weekly-deals.html
├── article-shoprite-budget-buys.html
├── article-shoprite-money-market.html
│
├── category-picknpay.html          # Category page for Pick n Pay
├── article-picknpay-smartshopper.html
├── article-picknpay-weekly-specials.html
├── article-picknpay-private-label.html
│
├── category-woolworths.html        # Category page for Woolworths
├── article-woolworths-quality.html
├── article-woolworths-wrewards.html
├── article-woolworths-food-specials.html
│
├── category-spar.html              # Category page for Spar
├── article-spar-community.html
├── article-spar-rewards.html
├── article-spar-private-brands.html
│
├── category-foodlovers.html        # Category page for Food Lover's Market
├── article-foodlovers-fresh.html
├── article-foodlovers-daily-deals.html
├── article-foodlovers-convenience.html
│
├── category-boxer.html             # Category page for Boxer
├── article-boxer-punch-prices.html
├── article-boxer-butchery.html
├── article-boxer-community-hub.html
│
├── category-makro.html             # Category page for Makro
├── article-makro-bulk.html
├── article-makro-mcard.html
├── article-makro-range.html
│
├── category-bluffmeat.html         # Category page for Bluff Meat Supply
├── article-bluffmeat-quality.html
├── article-bluffmeat-bulk.html
├── article-bluffmeat-weekly.html
│
├── styles.css                      # All CSS styles
└── README.md                       # This file
```

### How to Add a New Category

1.  **Create a new category page:** Copy an existing category page and rename it (e.g., `category-new.html`). Update the title and heading.
2.  **Write articles:** Create 3 new HTML files for the articles in that category. Use an existing article file as a template.
3.  **Link articles:** Update the new category page to link to your 3 new articles.
4.  **Update "Offers" page:** In `offers.html`, find the corresponding category card, add a link to your new category page, and remove the `disabled` class to activate it.
5.  **Update sidebars:** In each new article, update the "Articles similaires" widget to link to the other two articles in the same category. Update the main category list in the sidebar on all other category pages.

## How to Deploy for Free

This static website can be deployed in minutes on various free hosting platforms. Here are the general steps for most providers:

1.  **Push to a Git Repository:**
    -   Create a new repository on GitHub, GitLab, or another Git provider.
    -   Add all the project files (`.html`, `.css`) to the repository.
    -   Commit and push your files.

2.  **Choose a Hosting Provider:**
    -   **Netlify:** Sign up, connect your Git repository, and Netlify will automatically build and deploy your site.
    -   **Vercel:** Similar to Netlify, connect your Git repository for seamless, automatic deployments.
    -   **GitHub Pages:** Enable GitHub Pages in your repository settings. Set the source branch to `main` (or `master`) and the folder to `/` (root).
    -   **Cloudflare Pages:** Connect your Git repository, and Cloudflare will handle the deployment.
    -   **Surge.sh:** A command-line tool for static site publishing. Install it via npm (`npm install -g surge`) and run `surge` in your project directory.

Since this is a pure HTML/CSS project, no build step is required. You can simply point the hosting provider to your repository's root directory.