# Yummy Yummy

Website for Yummy Yummy, a Vietnamese restaurant at 1015 Irving Street, San Francisco.

It is a static site with no build step. Open `index.html` in a browser, or host the folder as it is. On Vercel, import the repo, choose the "Other" preset and leave the build command empty.

## Files

- `index.html`: the whole page, including styles, drawings and script
- `photos/`: food photos, storefront photo and paper texture
- `fonts/`: Lora, Be Vietnam Pro and LXGW WenKai TC (SIL Open Font License). The Chinese font holds only the nine characters on the page, so new characters need a new file
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`: browser and home screen icons

## Editing

Near the end of `index.html`, look for `Edit here`:

- `MENU_PDF`: paste the link to the PDF menu. Until then, the "Full menu (PDF)" button and the "Menu" links in the nav and footer scroll to Local favorites
- `DISHES`: the Local favorites cards
- `SHOW_GUESTS`: the Familiar faces section is hidden for now. Change `false` to `true` to show it
- `GUESTS`: names, years and photos for the guest strip

Colors, type sizes, spacing, grid and line weights are set as variables at the top of the `<style>` block.

## Before launch

- Once the domain is set, add `og:url`, `og:image` and a canonical link in the `<head>` so shared links show a picture
- Add the PDF menu link
- Replace the sample guest portraits with real photos and names, then set `SHOW_GUESTS` to `true`
- Optional: replace the two labeled Yelp summaries with real quotes and reviewer names
- Confirm the dish names with the restaurant
- Confirm permission to use the food photos, guest photos and Yelp quotes
