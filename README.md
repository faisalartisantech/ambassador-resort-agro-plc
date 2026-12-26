# Ambassador Resort & Agro PLC

Website for Ambassador Resort & Agro PLC, Hotapara, Gazipur. One static page in Bangla and English, with no build step.

**Status: draft (v1.5.0).** The page shows a draft notice and is hidden from search engines until the resort approves it.

## Files

- `index.html`: the whole site (markup, styles, script)
- `images/`: photos and logo used on the page

## Change something

- **Photo:** replace the file in `images/` and keep the same name.
- **Home slides:** edit the `SLIDES` list in `index.html`. Each photo needs a full copy in `images/` and one about 1000 px wide in `images/hero/`.
- **Text:** the Bangla text is in the HTML. The English version sits beside it in `data-en`.
- **Phone and email:** search for `01709` and `ambassadorresort7` in `index.html`.
- **Share popup:** it opens once per visit after 5 seconds. Change `POPUP_DELAY` in `index.html`, or replace the six pages in `images/brochure/` (1080 x 2295 px).

## Before the official launch

1. Get permission for the photos, or replace them with the resort's own. The current ones come from public Google Maps and BD Places listings (they belong to the people who took them) and from the resort's own leaflets and presentation. The images in `images/design/` are architectural designs by Venna Architects.
2. Confirm the phone number, address, facilities and room rates with the resort.
3. In `index.html`, remove the `robots` meta tag and the `<div class="draft">` bar.
