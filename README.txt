DEPLOY YOUR PORTFOLIO (free, about 10 minutes)

1. Upload to GitHub
   - Create a new repository on github.com/Shaik-Johnsaida, e.g. "portfolio".
   - Upload index.html, robots.txt and sitemap.xml.

2. Host it (pick one)
   - Vercel: vercel.com > Add New Project > import the repo > Deploy.
     You get https://something.vercel.app
   - Or GitHub Pages: repo Settings > Pages > Deploy from branch (main, root).
     You get https://shaik-johnsaida.github.io/portfolio/

3. Replace YOUR-SITE-URL
   - In robots.txt and sitemap.xml, replace YOUR-SITE-URL with your real address
     (no https:// twice). Example: johnsaida-shaik.vercel.app
   - In index.html, add inside <head>, with your real address:
       <link rel="canonical" href="https://YOUR-REAL-URL/">
       <meta property="og:url" content="https://YOUR-REAL-URL/">
     and add "url":"https://YOUR-REAL-URL/" inside the JSON-LD block.

4. Tell Google
   - Go to search.google.com/search-console > Add property > URL prefix.
   - Verify (the HTML-tag method is easiest: paste the meta tag in <head>).
   - Open URL Inspection, paste your address, click "Request indexing".
   - Sitemaps > submit sitemap.xml.

5. Help it rank
   - Put your portfolio link on your LinkedIn (Contact info and Featured),
     GitHub profile README and repo descriptions, and your resume.
   - A custom domain such as johnsaidashaik.com or johnsaidashaik.dev helps.
   - Google Business Profile is for businesses, so skip it for now.

Realistic expectations: indexing takes days to a few weeks. Your NAME will
rank first. Phrases like "Python developer in Vijayawada" are competitive and
depend on backlinks and time, so keep adding projects and linking to the site.
