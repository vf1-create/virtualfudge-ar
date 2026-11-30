# Handover: The Sweetest Season AR filter

For Josh. Everything needed to keep the holiday filter running after Dec 4. Details live in the README.

## What and where

- **Live:** https://vf1-create.github.io/virtualfudge-ar/ (press link: `?src=press`, event tablet: `?booth`)
- **Promo kit** (QR codes, posts, Stories, posters, NFC): https://vf1-create.github.io/virtualfudge-ar/tools/kit.html
- **Code:** GitHub `vf1-create/virtualfudge-ar`, branch `main`. Every push to `main` goes live through GitHub Pages in about a minute.
- **Shared repo:** the folder `a/` is the separate Roland demo. Leave it alone when editing the filter.

## Accounts to take over

- **GitHub `vf1-create`** (admin on this repo and vf-website). Move its two-factor login off Vemir's phone.
- Nothing else. No hosting bill, no app store, no analytics account, no API keys.

## Everyday changes

- **Words, colors, handle, links, filters:** edit `js/config.js` only, then push. No build step.
- **Before pushing a code change:** run `npm test` (about 10 minutes, 120 checks).
- **A deploy stuck in GitHub's queue:** push an empty commit (`git commit --allow-empty -m "Redeploy"`) and it goes out again.

## Dates to act on

- **Dec 1:** the 20% offer in Ilse's posts and newsletter ends ("sign by December 1"). After that, update or remove the offer in posts. The filter itself only says "Let's build yours" and needs no change.
- **Early January:** the holiday season is over. Either take the link out of bios and posts, or set a new `seasonTitle` in `config.js` for the next campaign.
- **Feb 28, 2027:** 8th Wall hosting shuts down (sales angle for the 8th Wall rebuild offer).

## Open decisions

- **Own domain** (for example `ar.virtualfudge.com`): one DNS record plus GitHub Pages settings. Then update the two link-preview tags in `index.html` and the paths in `404.html` (both covered in the README).
- **Social and listings fixes** from the Nov 18 audit: prices showing on DesignRush, two handle spellings (`@virtual_fudge` and `@virtualfudge`), mismatched company facts across directories.

## What stops on Dec 4

- The automatic weekday update (a Claude scheduled task on Vemir's account) is switched off. Nothing in the filter depends on it.
