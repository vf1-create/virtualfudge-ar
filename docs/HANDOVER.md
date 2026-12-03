# Handover: The Sweetest Season AR filter

For Josh. Everything needed to keep the holiday filter running after Dec 4. Details live in the README.

## What and where

- **Live:** https://vf1-create.github.io/virtualfudge-ar/ (press link: `?src=press`, event tablet: `?booth`)
- **Promo kit** (QR codes, posts, Stories, posters, NFC): https://vf1-create.github.io/virtualfudge-ar/tools/kit.html
- **Docs in Drive:** Marketing shared drive › Current Demos, Media › Sweetest Season Holiday AR Filter (2026): this note, the launch copy (press release, post, offer) and the social audit. https://drive.google.com/drive/folders/1ZquyZjJnMn04iY5LZqCWNq0HGyklmqMo
- **Code:** GitHub `vf1-create/virtualfudge-ar`, branch `main`. Every push to `main` goes live through GitHub Pages in about a minute.
- **Shared repo:** the folder `a/` holds private pitch demos (currently Roland). Leave it alone when editing the filter. To take a demo offline: `node tools/remove-activation.js roland`, then push.
- **State on Dec 1:** no open bugs. Last site change Nov 17, with all 120 automated checks passing. `main` is the only branch that matters; `audit-fixes-wip` is an old copy of it and can be deleted on GitHub's Branches page.
- **Also in the repo:** `README.md` (setup, hosting, promo kit, booth mode), `CHANGELOG.md` (every change, day by day), `docs/audit.md` (October quality audit, all 69 findings fixed).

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
- **Social and listings fixes** from the Nov 18 audit:
  - DesignRush shows a $25k–$50k minimum and $200/hr; hide both in its dashboard.
  - Two handle spellings: Instagram, X and Threads are `@virtual_fudge`; TikTok, Facebook, LinkedIn and YouTube are `virtualfudge`. The filter tags `@Virtual_Fudge`, so TikTok captions should tag `@virtualfudge`.
  - Team size and founding year differ across LinkedIn, Clutch, GoodFirms and DesignRush; pick the true ones and fix all four.

## What stops on Dec 4

- The automatic weekday update (a Claude scheduled task on Vemir's account) is switched off. Nothing in the filter depends on it.
