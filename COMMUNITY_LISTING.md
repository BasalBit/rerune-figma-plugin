# Figma Community listing

Everything needed to publish the plugin in Figma Community: the listing text, the assets, the answers to Figma's data security disclosure and the notes for Figma's reviewers. Status: **submitted for review on 2026-10-29** (design-only build); **not approved on 2026-11-26**: Figma asked to remove "Figma" from the cover image and for a privacy policy that names rerune.io, says that text and frame screenshots are sent outside Figma, covers retention and deletion and confirms that uploads happen only when the user starts them. The new images are in `listing/`, and the policy's plugin section is https://rerune.io/privacy#figma-plugin. **Resubmitted on 2026-11-26**, still in review on 2026-12-14. **Security self-assessment** (the Data security answers, which Figma reviews separately): **did not pass on 2026-12-08**. Once the listing is approved, publish a new version with the rewritten answers below (see [Data security disclosure](#data-security-disclosure)). Until Figma approves it, the Community page (https://www.figma.com/community/plugin/1697181748239106841) is private: only the publisher can open it. Publishing happens by hand in the Figma desktop app (2FA on, BasalBit/ReRune publisher profile); see README → [Build and release](README.md#build-and-release).

| | |
|---|---|
| Plugin ID | `1697181748239106841` (`package.json` → `figma-plugin.id`; issued by Figma, never change it) |
| Name | ReRune |
| Publisher | BasalBit GmbH (ReRune) |
| Licence | MIT, source at <https://github.com/BasalBit/rerune-figma-plugin> |

## Which build to publish

Both builds have the same plugin ID, network access and page loading, so switching later is an update of the same Community plugin (users keep their sign-in and preferences).

| Build | Command | Manifest | Publish it when |
|---|---|---|---|
| **Design-only** | `npm run zip:design-only` | `editorType ["figma"]`, no `capabilities`, no `codegenLanguages` | Dev Mode has **not** been tested on a paid Figma plan. This is the default: the plugin's author is on the free Starter plan, which has no Dev Mode. |
| **Full** (with Dev Mode) | `npm run zip` | `editorType ["figma","dev"]`, `capabilities ["inspect","codegen","vscode"]`, 5 codegen languages | `TESTING.md` §5.5 (inspect panel), §5.6 (codegen) and spike S14 passed on a paid Figma plan with a Dev or Full seat. |

With the design-only build, leave out the description's Dev Mode paragraph and every Dev Mode image. Add both when an update switches to the full build.

## Listing fields

| Field | Value |
|---|---|
| Name | ReRune |
| Tagline | Link Figma text to ReRune translation keys, push copy as drafts and preview every language. |
| Category | Design tools (choose the development category only if the Publish modal no longer offers Design tools) |
| Price | Free |
| Support contact | info@basalbit.com |
| Privacy policy | https://rerune.io/privacy#figma-plugin |
| Website and docs | https://rerune.io/figma, https://rerune.io/docs/figma |
| Source code | https://github.com/BasalBit/rerune-figma-plugin |
| Network access | Restricted: `https://rerune.io/api/` only (manifest `allowedDomains`; `devAllowedDomains` only affects imported development builds) |
| Network access reasoning | The plugin talks only to the ReRune API to sign in, search and resolve translation keys, push draft text and upload frame screenshots. |

The reasoning is the manifest's `networkAccess.reasoning`, word for word; `test/listing.test.ts` keeps the two equal.

## Description

### Design-only build (default)

> ReRune for Figma connects the text layers of your designs to the translation keys of your ReRune project.
>
> Requires a ReRune account. Designers join free on every ReRune plan.
>
> - **Link** text layers to existing keys (search, or link every layer whose text already exists in ReRune), or create new keys with names that follow your project's naming pattern.
> - **Push** new and changed copy to ReRune as drafts of the main language, after reviewing every change. Texts changed in both places wait for your decision. Nothing is published from Figma: publishing stays in ReRune, with the people allowed to publish.
> - **Preview** any project language on the canvas, draft or published, with regional languages and variations, then reset to the original text and styles.
> - **QA** before translations ship: an overflow report of clipped, truncated and overflowing text per language, pseudo-localization, language copies of frames, sample values for placeholders and plural forms, and max-length warnings.
> - **Context** for translators: once the file's Figma link is saved, ReRune shows where each key is used, and pushes and updates from ReRune can upload a screenshot of each changed frame, and of linked frames that have none yet ("Upload frame screenshots", on by default). When your team asks for new screenshots in ReRune, **Update screenshots** brings ReRune's changed texts into those frames and uploads them.
>
> Keys created from Figma count toward your ReRune plan's key limit. The plugin works on every Figma plan, including the free Starter plan, for anyone who can edit the file. No AI runs inside the plugin. Open source under the MIT licence.

### Add for the full build (with Dev Mode)

> - **Developer handoff in Dev Mode** (paid Figma plan with a Dev or Full seat): the inspect panel lists the linked keys of the selection with their values in every language and snippets for React (i18next), Flutter, Android, iOS and Angular; the Code section shows the same snippets. Dev Mode is read-only.

## Assets

The images in `listing/` follow the dashboard's /figma page and its share card: the ReRune mark and wordmark, a key tag with the image's own listing-only key (`pluginListing_*`), the Bricolage title on an amber tile, the amber field with the airmail edge. The cover is the share card with the scholar stamp; each carousel image shows one of the plugin's real screens (Figma light, the QA one in Figma dark) large enough to read in the carousel. No image text says "Figma" (Figma's branding guidelines; the review of 2026-11-26 asked for it on the cover): the plugin's own screens keep their labels, the cover, headlines, key tags and captions don't use the word. Rendered by `node scripts/listing-art.mjs` from `listing/src/`; capture the screenshots again from the commit you publish (README → [Listing images](README.md#listing-images)). `test/listing.test.ts` checks each image's size and format and that this list names it.

- [x] Icon, 128 × 128 PNG: `listing/icon-128.png` (the ReRune mark in white on the app icon's navy)
- [x] Cover (thumbnail), 1920 × 1080 PNG: `listing/cover-1920x1080.png`
- [x] Carousel 1, 1920 × 1080 PNG: `listing/carousel-1-link.png` (Layers with key tags and states)
- [x] Carousel 2, 1920 × 1080 PNG: `listing/carousel-2-push.png` (the Push review)
- [x] Carousel 3, 1920 × 1080 PNG: `listing/carousel-3-preview.png` (Preview in German beside a canvas frame)
- [x] Carousel 4, 1920 × 1080 PNG: `listing/carousel-4-qa.png` (the QA overflow report, Figma dark)
- [x] Carousel 5, 1920 × 1080 PNG: `listing/carousel-5-dev-mode.png` (full build only: the Dev Mode inspect panel)
- [ ] Optional playground file: the Chapter example design (not made yet).

## Data security disclosure

Answers for Figma's data security disclosure (optional, reviewed by Figma, shown to signed-in users). They describe what the plugin and the ReRune server do today. Check them again if the code changes.

On 2026-12-08 Figma's security self-assessment found that the first answers did not follow its data security best practices. For a plugin that sends Figma data to its own backend, Figma asks for a documented vulnerability management process and documented security standards, and the first answers 2 and 3 had neither. Answers 1, 2, 3, 5 and 6 were rewritten on 2026-12-14. Their company facts were checked against production on 2026-12-10, when https://rerune.io/security, password rules, account lockout and two-factor sign-in went live.

To submit them: Figma desktop → Plugins → Manage plugins → ⋯ next to ReRune → **Publish new version** → **Data security** page, version notes "Updated data security details. No changes to the plugin." Figma's review can take up to two weeks. The form asks the questions in this order: 1, with 2 and 3 as its follow-ups, then 4, then 5 with 6 as its follow-up, then 7 with 8 and 9 as its follow-ups, then 10. Don't claim Google sign-in (not offered) or passkeys (not built).

1. **Does the plugin use a backend you host?** Yes: the ReRune API at `https://rerune.io/api`, run by BasalBit GmbH. It runs on a Hostinger server in Frankfurt, Germany, and the daily server backups are stored in Lithuania (EU). Current providers: <https://rerune.io/subprocessors>.
2. **Public vulnerability disclosure process?** Yes: <https://rerune.io/security>. Security reports go to info@basalbit.com, also published in RFC 9116 format at <https://rerune.io/.well-known/security.txt>. We reply within 3 business days, rate the severity and fix critical and high-severity issues first. We tell the reporter when the fix is live and inform affected customers and the data protection authority where the GDPR requires it. The page also covers scope and good-faith testing, with a commitment not to take legal action against good-faith researchers. To stay patched, Ubuntu security updates install automatically every day on the server, and GitHub Dependabot alerts us to vulnerable dependencies in the ReRune server, dashboard, CLI and Figma plugin, which we update by severity.
3. **Security standards or certifications held?** No certification. ReRune holds no ISO 27001 or SOC 2 certification and does not claim one. The measures in place today are documented at <https://rerune.io/security>: HTTPS only with HSTS, SSH with keys only, databases reachable only from the server itself or a private admin network, automatic daily security updates, dependency vulnerability alerts, password rules, temporary account lockout and optional two-factor sign-in. Personal data is processed under the GDPR. Privacy policy: <https://rerune.io/privacy>. Data processing agreement: <https://rerune.io/dpa>. Providers: <https://rerune.io/subprocessors>.
4. **Does the plugin send requests to services you don't host?** No. Figma's network access for the plugin is restricted to `https://rerune.io/api/`; the plugin has no analytics or other third-party calls. The ReRune server stores uploaded screenshots in a bunny.net Storage zone in Germany (EU), without replication; the plugin never contacts bunny.net.
5. **How are users authenticated?** ReRune accounts are managed by Keycloak, an open-source identity provider that implements OpenID Connect and OAuth 2.0, hosted by BasalBit. The plugin never asks for or sees the account password. It connects to an account through a pairing code: the plugin shows the code and opens `https://rerune.io/figma/connect` in the browser, and the user, signed in to ReRune there, checks the code and clicks Connect. The plugin then receives its own plugin token. On another network than the plugin's, the user types the code instead of confirming a prefilled one, and the account gets an email after every new connection.
6. **How are credentials protected?** Account passwords must be at least 10 characters and are stored by Keycloak only as salted hashes. After repeated failed sign-ins, Keycloak locks the account temporarily, for up to 15 minutes, and the response never reveals whether an account exists or is locked. Sign-in, sign-up and password reset are limited to 10 requests per minute per IP address. Every user can turn on two-factor sign-in with an authenticator app, with ten single-use recovery codes. The plugin token is kept only in Figma's local plugin storage (`clientStorage`) on the user's device and is sent only as an `Authorization: Bearer` header to `https://rerune.io/api/figma/…`, never in URLs or logs. The server stores only a keyed HMAC-SHA256 hash of it and its last four characters (shown under Connected apps in the ReRune profile). Tokens work only on the plugin's `/figma` routes, with the user's own project permissions, and cannot publish. A token ends after 90 days without use, at the latest 365 days after sign-in, on sign-out, on a password reset, or when the user revokes it under Connected apps in the ReRune profile. A user has at most 10 plugin tokens, and an 11th sign-in replaces the oldest. Details: <https://rerune.io/security#accounts>.
7. **Does the plugin store data obtained through the Figma API?** Yes, when the user acts (see 8).
8. **What, how and where?**
   - In ReRune's database (Frankfurt, Germany): texts the user pushes (stored as drafts of translation keys, with the frame name as a new key's description), and, once the file's Figma link is saved, the file's key, link and name, who pushed last, and for linked layers their layer IDs and the layer, frame and page names. For each uploaded screenshot: its frame and page (IDs and names), the image's type, size and SHA-256 hash, who uploaded it, and the positions of its linked layers (layer and key IDs with their boxes), with a ReRune server that supports it also each linked layer's text at the upload. A new upload of a frame clears the requests for a new screenshot of it that ReRune members made in the dashboard; the plugin only reads those requests, and **Remove request** deletes one for a frame that is no longer in the file.
   - In the bunny.net Storage zone (Germany, EU, without replication), stored under the project and screenshot IDs, only image files: with "Upload frame screenshots" on (the default) and the file's Figma link saved, the image of each top-level frame changed by a push or an update from ReRune, and, on a push or **Upload screenshots**, of each reviewed top-level frame with linked keys that has no screenshot in ReRune yet; and, whatever that setting says, the image of each frame ReRune requested when the user chooses **Update screenshots**. A newer upload of the frame replaces the image. Sandbox accounts never upload images.
   - In the Figma file (shared plugin data, stored by Figma): each linked layer's key ID, key name, project ID and a hash of its text; the original text and styles while a preview is shown; the file's ReRune server, project and Figma link; on language copies of frames, a marker with the language, source, variation and the original frame's ID; and, only when the Diagnostics write test **T1 Mark** is run, a test marker with the layer's ID and the time on the selected layers.
   - On the device (Figma `clientStorage`): the plugin token with the account's name and email, preferences (including sample values for placeholders), and, in the full build only, a cache of key names, placeholders and up to 60 characters of source text for Dev Mode's Code section (the design-only build keeps no such cache).
   - Retention: Figma data stays with its ReRune project. Deleting a key removes its links, disconnecting a file in the project's Figma settings removes the file's links and screenshots, and deleting a project removes all of its Figma data; a background job deletes removed images from storage. Details: <https://rerune.io/privacy#figma-plugin>.
9. **Who can access it?** People who can open the ReRune project, according to their ReRune permissions (screenshots are shown in the dashboard through signed links that expire), and BasalBit for operating the service.
10. **How are updates managed?** The source is public on GitHub (<https://github.com/BasalBit/rerune-figma-plugin>). GitHub Actions runs type checks, lint and tests and builds the release zips on every push to `main` and every pull request; BasalBit publishes each release by hand from the Figma desktop app with 2FA, and records it in `CHANGELOG.md`.

## Notes for Figma's reviewers

> ReRune is a localization platform for apps and websites. The plugin links Figma text layers to translation keys in a ReRune project.
>
> - **Account:** it requires a ReRune account (stated in the description). A free account works: sign up at https://rerune.io/register, verify the email, create a project with two languages (for example English and German) and add a German value to a key. In Figma: run ReRune → **Sign in with ReRune** → confirm the code in the browser → **Continue** → pick the project → **Layers** → **Page** → **Scan**. Link a layer to a key, or mark one for **Create on push** and push it from the **Push** tab; **Preview** shows German on the canvas and **Reset** restores the text. When https://rerune.io/sandbox has a free slot, a sandbox gives a ready-made demo project without signing up (it is deleted when the sandbox ends).
> - **No AI:** the plugin has no AI features and does not generate or translate text. Previews show the project's own translations.
> - **No MCP:** the plugin neither exposes nor connects to an MCP server. ReRune's MCP server is a separate, server-side product.
> - **Writes only on user action:** scans only read. The plugin changes the file only when the user clicks: link and unlink (plugin data and relaunch data on the layers), push, "Update layers from ReRune" and "Update screenshots", preview, pseudo-localization and reset, the overflow report (temporary previews and a temporary measuring copy, all reset when it ends; if the plugin window is closed before that, the plugin announces the remaining previews on that page the next time it opens and offers Reset page), language copies, saving settings, and the write tests under Settings → Advanced → Diagnostics. Figma's Undo reverts these changes to the file.
> - **Network:** only `https://rerune.io/api/`, only while the plugin is open. Screenshot upload happens only as part of a push or an update from ReRune the user starts (it can be turned off in Settings), or when the user chooses **Update screenshots** for the frames ReRune asks new screenshots of; to show that notice, the plugin reads the file's requested frames from ReRune (when it opens, after uploads and about once a minute while its window is visible and in use). On the same schedule it reads the project's details (languages, permissions) and the ReRune values of the keys the last scan showed, so edits made in ReRune show without reopening it. To find keys that already have a layer's text, opening **Push** sends the texts of the unlinked layers in scope (and the key names the plugin suggests for them), and the Link dialog and **Link exact matches** send the texts of the selected layers, for an exact-match lookup; these lookups create nothing in ReRune.
> - **Publishing:** nothing is published from Figma; pushes create drafts that people with the publishing permission release in ReRune.
>
> Full build only: in Dev Mode the plugin is read-only (inspect panel and Code section); the Code section makes no network requests.

## Before you submit

- [x] https://github.com/BasalBit/rerune-figma-plugin is public (checked on 2026-10-28: `gh repo view` reports `PUBLIC` and a signed-out request returns 200). Keep it public: the listing's source link and answer 10 point to it, and so do the dashboard's public pages `/figma` (**View source on GitHub**) and `/docs/figma` (**Source code on GitHub**), so it must be public before the dashboard is deployed.
- [ ] Production acceptance passed and recorded (`TESTING.md` §9): server and dashboard deployed, Network check and pairing against production, a push, a preview and a screenshot upload, all in Figma desktop (it is the only place an unpublished build runs).
- [ ] Build chosen (see [Which build to publish](#which-build-to-publish)). For the full build, S14 is answered in `TESTING.md` §8.2.
- [x] Icon and cover replaced.
- [x] No cover, headline, key tag or caption says "Figma" (re-rendered on 2026-11-26 after Figma's review).
- [ ] Carousel images taken from the commit you publish (`node scripts/listing-art.mjs capture`, then `render`; capture puts back the build that was in place); with the design-only build, leave out `carousel-5-dev-mode.png`.
- [ ] Last, the release build is the CI artifact of the commit you publish (`rerune-figma-plugin-design-only` or `rerune-figma-plugin`) or the same command run locally, placed where Figma desktop imported the plugin from and checked with `node scripts/check-build.mjs` (README → Build and release, step 2).
- [ ] https://rerune.io/privacy#figma-plugin (the policy's plugin section: names rerune.io, what leaves Figma and when, user-started uploads, retention and deletion) and https://rerune.io/docs/figma are live, and the data security answers above still match.
- [x] The production bunny.net Storage zone has no replication regions (confirmed by BasalBit on 2026-12-14). Answers 4 and 8 and the dashboard's legal pages say it is in Germany. Its city is not checked, so name it in answers 4 and 8 only after that.
- [ ] After the listing is approved: publish a new version with the rewritten Data security answers (the security self-assessment did not pass on 2026-12-08), as described under [Data security disclosure](#data-security-disclosure).
- [ ] Decide how reviewers sign in (a free account as above, or a test account BasalBit creates; never commit its password).
- [ ] After approval: run the post-publish smoke test (`TESTING.md` §10: the published build in browser Figma, and in Figma for VS Code for the full build), merge the dashboard's draft PR [BasalBit/rerune-dashboard#57](https://github.com/BasalBit/rerune-dashboard/pull/57) (it sets `figmaCommunityPluginUrl`) and deploy it, add the Community link to README → Install, and replace "not yet published" in the `CHANGELOG.md` heading of the released version with the publish date.
