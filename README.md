# Mortality data tools: GitHub Pages site

This folder is ready to publish as a static website. `index.html` is the embed test page. The other `.html` files are the four flowcharts and the six data tools.

## Publish on GitHub Pages

1. On GitHub, select **New repository**. Give it a name such as `mortality-data-tools` and choose **Public**. (GitHub Pages is available for public repositories on GitHub Free.)
2. In the new repository, select **Add file > Upload files**. Drag in the **contents** of this folder so that `index.html` sits at the top level, not inside a subfolder. Select **Commit changes**.
3. Open **Settings > Pages** (under "Code and automation").
4. Under "Build and deployment", set **Source** to **Deploy from a branch**. Choose the `main` branch and the `/ (root)` folder, then save.
5. Wait up to about 10 minutes, then visit `https://YOUR-USERNAME.github.io/mortality-data-tools/`. For an organization account, use the organization name in place of the username.

The test page shows the exact address to embed for Flowchart 1. Each other page has the same address pattern, for example `.../mortality-data-tools/flowchart-2-cause-of-death-mccd.html`.

## Embed in GitBook

1. Check the address first at https://iframely.com/try. GitBook embeds web addresses through this service, so it shows what GitBook is likely to display.
2. In GitBook, add an **Embed** block, or paste the address into an empty block and press Enter.
3. Click through a full route in the embedded flowchart.

GitBook cannot embed raw HTML `<iframe>` tags, so the Embed block is the only route. The page must be publicly available.

## If GitBook shows a link card instead of the live page

- Put a normal link or button in the GitBook page that opens the flowchart in a new tab. This always works.
- Host the page on a service GitBook already embeds, such as CodePen (GitBook lists it as an example). Paste each page's HTML into a public pen and embed the pen's address.
- Contact GitBook support, and ask Iframely about adding your site as an embed provider.
