# CBOMx website

Public documentation and downloads for [CBOMx](https://github.com/node451/CBOMX), a CLI that inventories cryptography in binaries, container archives, and firmware.

The intended GitHub Pages URL is [node451.github.io/CBOMx-Website](https://node451.github.io/CBOMx-Website/). The website uses static HTML and one shared stylesheet. Links to project releases and the source repository point to the CBOMx project.

## Preview locally

Run this from the website repository and open [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000
```

## Contributing

Open a pull request in this repository for page copy, examples, accessibility, and layout changes. For scanner behavior or release problems, use the [CBOMx issue tracker](https://github.com/node451/CBOMX/issues).

- Edit the corresponding `index.html` for the home page, quickstart, detection coverage, post-quantum discovery, or CI policy.
- Use relative internal links so they work under the GitHub Pages project path and in the local preview.
- When adding a page, give it a distinct title, description, and canonical URL. Add it to the relevant navigation and `sitemap.xml`.
- When updating the release, verify the download filenames, the quickstart, the GitHub Actions example, and the homepage software metadata against the published release.

## Publishing

In **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/(root)**. GitHub Pages serves the static files directly. The `.nojekyll` file disables Jekyll processing.

Once the site is live, add the URL-prefix property `https://node451.github.io/CBOMx-Website/` in [Google Search Console](https://search.google.com/search-console/) and submit [sitemap.xml](https://node451.github.io/CBOMx-Website/sitemap.xml). If the main site URL changes, update the canonical URLs, Open Graph URLs, and sitemap together.

## License

[Apache License 2.0](LICENSE), matching the CBOMx project.
