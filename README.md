# Calorie Coin

Calorie Coin’s website is a small, host-agnostic static site. It uses directly
served HTML, CSS and images; there is no build step, JavaScript, or package
installation.

## Run locally

In VS Code, open this folder and choose **Tasks: Run Task** from the Command
Palette, then select **Preview Calorie Coin**. Open <http://127.0.0.1:8000/>.
To stop the server, choose **Tasks: Terminate Task**.

Or run the same preview from a terminal in this directory:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open the same URL and press `Ctrl+C` in the terminal when you're done.

## Pages

- `index.html` is the product and download page. Support is at `#support`.
- `privacy.html` is the standalone privacy policy.

## App Store links

The download buttons link directly to the Calorie Coin App Store listing, so
they work without JavaScript.

## Before launch

This site is a local preview for Calorie Coin 2.0. Its app screenshots were
captured from the checked-out 2.0 source on an iPhone simulator with fictional
meal entries; replace them if the Apple-approved build differs. Confirm the
release copy, App Store listing, subscription pricing and Family Sharing
eligibility before launch. Set the privacy policy’s effective date to the date
it is actually published. Do not deploy until the app is approved and launch
has been authorized.

Upload the files as they are when publication is approved. Relative asset and
page links allow the site to be served from a domain root or a project subpath,
such as GitHub Pages.
