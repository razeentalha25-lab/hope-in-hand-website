# Hope in Hand — Website

The official website for **Hope in Hand**, a youth-led initiative in Cedar Rapids, Iowa that makes meals and hygiene kits for neighbors experiencing homelessness.

> Small hands. Big hearts. Lasting impact.

## About the site

A single-file, dependency-free static site (`index.html`): HTML, CSS, and a little vanilla JavaScript.

- Responsive layout with automatic light/dark mode
- Animated impact stats (respects reduced-motion settings)
- Get Involved form that opens the visitor's email app (no backend needed)
- Accessible: semantic HTML, visible focus states, keyboard friendly

## Run locally

Open `index.html` in any browser. No build step.

## Deploy free with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

To use a custom domain, add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.

## Updating content

Edit the text directly in `index.html`. Common edits:

| What | Where |
|---|---|
| Impact numbers | `data-n` values and text in the `.band` section |
| Contact email / Instagram | the `#donate` section and the form's `mailto:` link in the script |
| Colors | CSS variables at the top of the `<style>` block |

## Contributing

Hope in Hand is student-led and we welcome help. Open an issue or pull request, or email hopeinhandcr@gmail.com.

## Contact

- Email: hopeinhandcr@gmail.com
- Instagram: [@hope.inhand](https://instagram.com/hope.inhand)

## License

Code is released under the [MIT License](LICENSE). The Hope in Hand name, logo, and mission text are the property of Hope in Hand.
