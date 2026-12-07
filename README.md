# LoadPath Strategy website

Static site for **www.loadpathstrategy.ai**. Plain HTML and inline styles, so there is no build step and nothing to install.

## Files

| File | Page |
| --- | --- |
| `index.html` | Home |
| `about.html` | About |
| `case-studies.html` | Case Studies |
| `insights.html` | Insights |
| `contact.html` | Contact |
| `assets/` | Logos (SVG) and founder headshot |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

Fonts load from Google Fonts (Inter). Everything else is local.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example, `loadpathstrategy-site`).
2. Upload the contents of this folder to the repository root (drag and drop on github.com works), or from a terminal:
   ```
   git init
   git add .
   git commit -m "LoadPath Strategy website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/loadpathstrategy-site.git
   git push -u origin main
   ```
3. In the repository, go to **Settings > Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Under **Custom domain**, confirm `www.loadpathstrategy.ai` (it is read from the `CNAME` file), and tick **Enforce HTTPS** once it becomes available.

## DNS for loadpathstrategy.ai

At your domain registrar, add:

| Type | Host | Value |
| --- | --- | --- |
| CNAME | www | YOUR-USERNAME.github.io |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

The A records make the bare domain (loadpathstrategy.ai) redirect to www. DNS changes can take up to a day to take effect.

## Editing

Each page is a single HTML file. Open it in any text editor, change the text, and commit. Contact links point to ed@loadpathstrategy.ai.
