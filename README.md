# Protection on the Go

Static storefront for the Protection on the Go Christmas relaunch — safety
essentials for college students, young moms, and girls' night out. Pepper
spray, stun guns, personal alarms, and gift sets.

## Site

- `index.html` — the whole site: hero, gift sets, product grid with color
  variants, delivery estimate, launch list, FAQ. CSS and JS are inline.
- `assets/` — product and lifestyle photos (38 JPGs).

There is no backend, no checkout, and no payment. The "Join the launch
list" form is a placeholder: it validates the email format and shows a
status message, but records nothing. Shop buttons show a toast — checkout
is not wired in this draft.

## Deploy

GitHub Pages, from the `main` branch, root folder:

- Live URL: https://iambemc.github.io/protection-on-the-go/
- The canonical / Open Graph URLs in `index.html` point at the Pages URL.
  If the `shopprotectiononthego.com` domain is bought later, update those
  URLs back to the custom domain.

## Notes

- Every item on the page is legal in California for buyers 18 and older.
- Christmas delivery order-by date is Dec 15 (the countdown on the page
  counts down to it automatically).
- Source of this copy: the Protection on the Go landing page space, copied
  verbatim except for the canonical / Open Graph / schema.org URLs, which
  were pointed at the GitHub Pages URL.
