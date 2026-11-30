# Bailey Hopp | Social Media Portfolio

A static portfolio site for Bailey Hopp, social media manager, built for GitHub Pages. It uses plain HTML and CSS with no build step and no dependencies.

Live site: https://baileyhopp.github.io/portfolio/

## What is inside

| Path | Purpose |
| --- | --- |
| `index.html` | Home page: intro, results, selected work, tools and background |
| `assets/style.css` | Shared styles, with automatic light and dark mode |
| `assets/ads/` | Screenshots of CBT Nuggets LinkedIn ads from LinkedIn's public Ad Library |
| `emails/` | Archived Bamboo newsletter issues and a campaign email, cleaned of tracking and unsubscribe links |
| `work/cbt-nuggets.html` | CBT Nuggets role page, with results, report snapshot, ads, and LinkedIn posts |
| `work/bamboo.html` | Bamboo role page, with the community site, LinkedIn posts, and email examples |
| `work/within.html` | WITHIN role page, with LinkedIn posts |
| `work/wander-willamette.html` | IronGlove Studio / Wander Willamette page, with influencer posts |
| `work/davies-dixon.html` | davies + dixon role page, with owned content and Doughp client posts |
| `work/social-posts.html` | Live post examples across LinkedIn, LinkedIn Ads, Instagram, YouTube, Facebook, and email |

## Content status

Metrics and role details come from the 2026 resume, LinkedIn profile, and the CBT Nuggets Sprout Social reports. Posts are embedded live from each platform, so they depend on the original posts staying public.

## Folder structure matters

The pages expect this exact layout, so keep the folders when uploading:

```
index.html
assets/style.css
assets/ads/*.jpg
emails/*.html
work/*.html
```

## Publish on GitHub Pages

1. Put the files in the repository `baileyhopp/portfolio` on the `main` branch, keeping the folders above.
2. Open **Settings > Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. After a few minutes the site is live at https://baileyhopp.github.io/portfolio/. If an edit does not show up, hard refresh the page.

## Customize

- To change text, open a file on GitHub, click the pencil icon, edit the words between the HTML tags, and commit.
- Edit colors at the top of `assets/style.css` (the `:root` block).
- To add a post to a carousel, copy an existing `<div class="post ...">` block in the same section and swap in the new embed link and caption.
- To add a project, copy a file in `work/`, edit it, and add a matching block to the selected work section in `index.html`.
