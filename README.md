# AI Interactive for Android

Open `index.html` directly to preview. The English site uses static HTML and CSS. It needs no build, dependencies or environment variables. Update the pages and structured data together when changing the metadata in `site.json`.

## Publishing

Use the tracked repository root. Never include local configuration or workspace files in an upload.

- In Vercel, choose Add New → Project, import the repository, select Other, leave the build command empty and set the output directory to `.`. Add the custom domain under Settings → Domains.
- In Cloudflare, choose Workers & Pages → Create → Pages → Connect to Git. Select the repository, choose None, leave the build command empty and publish the root directory. Set the domain under Custom domains.

Use the same domain as the developer website on Google Play. Replace `example.com` below with that domain and verify these addresses after publishing.

- Developer website — `https://example.com/`
- Ads declaration — `https://example.com/app-ads.txt` (comment only until configured)
- Privacy Policy — `https://example.com/policies.html`
- Data deletion — `https://example.com/policies.html#delete-data`
- Terms — `https://example.com/terms.html`

Check that an unknown path returns the custom 404 page and that the download links reach the correct listing. The links use the Android package ID while the store URL is empty.
