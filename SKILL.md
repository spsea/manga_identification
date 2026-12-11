# Identify a manga from a social post

## What this skill is for

- Use this skill when the user sends an X post, an Instagram reel or post, another social link, or a manga page image and wants to know what work it is from.

- Deliver the exact title, the author or circle, and an official product ID or official link when one exists, plus a one or two sentence premise so the user can tell it is the right work.

- Treat "no formal title exists" as a valid answer. Many posts show an artist's own X one-pager or short with no commercial release, and saying so plainly beats inventing a title.

- Acknowledge intake right away when the work will take several steps, for example with a 👍 reaction or a one line note. Silence while searching reads as being ignored.

- When several links arrive together, confirm you received all of them, work them in parallel where possible, and report each one as it resolves with the remaining count.

## Read the post first

- For an X post, fetch `https://api.fxtwitter.com/<handle>/status/<id>` with `browser.open` before anything else. Direct x.com fetching is blocked and the live browser often hits login or sensitive content walls, while this endpoint returns the tweet text, media URLs, link cards, and embedded affiliate links.

- Read the tweet text and the link card first. Repost and promo accounts very often embed the official store link, and the card title alone may already name the work.

- Resolve short links in the tweet text, such as x.gd or al.fanza.co.jp affiliate links, with `browser.open`. They usually land on the official FANZA or DLsite product page and expose the title, author, and product code.

- Download the post images with `curl` through `muse.exec` and read them with `muse.read`. Check file hashes before assuming two images are different pages, because repost accounts often upload the same page twice.

- For an Instagram reel or post, follow the Instagram connector doc and its content questions reference. When no account is linked, a browser task through `browser.browse` is the working route for the caption and frames.

- Ask the browser task to report the poster account, the full caption exactly as written, any on-screen credit such as 「引用：〜」, key dialogue lines, and to download clear frames, especially the first frame and any frame with a credit, title page, or QR code.

- Never like, follow, comment on, or otherwise interact with the post. This is read-only identification.

- Search memory with `muse.memory_search` using the post or reel ID before starting. The same work often comes back weeks later, and a memory hit turns a long search into a quick duplicate answer.

## Pin down the work

- Look for a title page among the images first. Manga one-shots usually print the title and author on the first page, and that settles the identification in one step.

- Use credits burned into the pages, such as an author handle in a corner or a 「引用：<circle>」 line in a reel frame. Search that handle or circle name to reach the author's own posts or store page.

- Decode QR codes on poster style images locally. A Python venv with `zxingcpp.read_barcodes` on the full poster image works well. Crops alone often fail, so decode the full image.

- Search the web on the strongest clues you have, in this order: exact title fragment, author or circle name, character names, and distinctive premise details. Quote Japanese title fragments to cut noise.

- Use reverse image search when text clues run out. SauceNAO and Yandex Images have both been decisive for doujinshi pages. Google Lens works too, but never hand it the user's Google credentials. Skip Lens when it demands a login and use another engine.

- Treat search snippets and aggregator sites as leads, not proof. Confirm the title, author, and product code against an official store or publisher page before stating them.

- Watch for dialogue-edited meme composites. When the user suspects an edit, trace the original by reverse image search and report the original title and author, noting that the posted version is edited.

## Verify against official sources

- Acceptable official sources are FANZA and DLsite product pages or IDs, publisher and serialization pages, BookLive or Amazon listings, and the author's own X, pixiv, FANBOX, or blog posts.

- State a FANZA or DLsite product code only when you have seen it on an official page, in an official link, in a QR decode, or in an asset URL from the official page. A guessed or unverified code is worse than none.

- Do not click through FANZA or DMM age gates without the user's explicit authorization for that check. Product codes are usually visible in search results, redirect targets, or page text before the age popup.

- Cross-check the premise, not just the title. Match at least one concrete detail from the post, such as a character name, a scene, or a line, against the official synopsis before calling it identified.

- When a check is only partial, for example the caption matched but the frames could not be read, say exactly which part is unverified instead of presenting the whole answer as confirmed.

## Edge cases that recur

- Artist's own X short: the poster is the artist and the post is a one-pager or short with no store release. Report the artist, the caption, and that no formal title or product ID exists. Mention the artist's known series only as context, and do not claim the page belongs to it without evidence.

- Sequel or volume 2 shown: users often want part 1. When the post shows a sequel, identify volume 1 as the main answer and name the sequel as the thing actually posted.

- Duplicate reappearance: when memory or the conversation shows the work was already identified, say it is the same work as before, restate title and author, and do not record it again.

- Not manga at all: posts sometimes turn out to be a voice drama, a mainstream serialization, or a Korean web comic on the author's blog. Name what it actually is instead of forcing a doujinshi answer.

- Titleless Korean or Chinese repost captions: the caption may be a translated or invented title. Find the Japanese original through the images and credits, and do not present the caption translation as the official title.

- Inaccessible post: when a reel or post will not load after real attempts, say so, and ask the user for a screenshot or a fresh link instead of guessing.

## Deliver and record

- Lead with the title in 『』 brackets, then author or circle, publisher or store, product ID, page count, and release date when confirmed. Keep it to a few lines plus the premise.

- Link the official page with a labeled link, for example [FANZA official page](url) or [DLsite official page](url). Use URLs exactly as a tool returned them.

- Write in the user's language and match their register. Keep the answer short. The user usually sends the next link right after.

- If the user keeps a storage chat or list for identifications, record title and author only, in the plain format they agreed to, and skip duplicates. Verify the record actually landed with non-empty content before telling the user it is saved. An accepted send receipt is not proof the content arrived intact.

- Save durable identification results to memory when the setup uses it, so a reappearance months later is recognized as a duplicate.

## Boundaries

- Provide official store and serialization links only. Never search for, link to, or help retrieve pirated copies, including on request framed as reporting. Offer instead to draft a tip-off to the circle or a report to the store, which the rights holder can act on.

- A pirate site ID already printed in a caption the user sent may be acknowledged as such, but never turn it into a link or a lookup.

- Quote no more than a few words from any one work. Summarize premises in your own words.

- Do not invent titles, authors, product codes, page counts, or release dates. "Not confirmed" is always an acceptable part of the answer.

## Worked examples

- Tweet with an embedded store card: the fxtwitter response card title named the work and the link carried the DLsite product ID. One search on that ID confirmed the circle and release date. Total work was two lookups.

- Tweet with only a short link and the caption "cosplay hobby, found out": resolving the x.gd link landed on the FANZA Books tankoubon page with title, author, price, and contents. The caption alone would not have identified anything.

- Two page images with no caption clues: the second image was the title page, printing the title and author. One search on that exact title confirmed the magazine, publisher, product code, and page count.

- Artist's own one-pager: the poster was a manga artist with a large following and the image was a single gag page. The answer named the artist, noted there is no formal title or product ID, and mentioned her known series as context without claiming the page was part of it.

- Instagram reel with no credit in the caption: the frames carried the author's handle in a page corner, and the first frame matched the first page of the author's own blog post. The work was a Korean web comic, identified through the blog rather than any store.

- Reel with a QR code on the poster frame: decoding the full poster image locally gave the official product URL directly, which settled title, author, and code at once.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading a linked account's posts and for the content questions route on reel and post links.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [fxtwitter API](https://api.fxtwitter.com/) for reading an X post's text, media, and link cards without login walls. Fetch `https://api.fxtwitter.com/<handle>/status/<id>` with `browser.open`.

- [SauceNAO](https://saucenao.com/) for reverse image search on doujinshi and manga pages when text clues run out.

- [Yandex Images](https://yandex.com/images/) for reverse image search. It has matched pages that other engines missed.

- FANZA Books and DLsite product pages for confirming title, author, and product code. Reach them through links from the post or search results, and respect the age gate rule above.
