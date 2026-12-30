# Claude อัปเดต — how to update the news

Site: https://longlen-pp.github.io/claude-update/ (GitHub Pages from `main`; a push to main is live in about a minute).
The page reads only `data/news.json`, `data/skills.json` and `data/plugins.json` (JSON arrays; each object has an `id` plus the fields below).
Never edit index.html, images, icons or anything outside `data/`.

## When Ize says "อัปเดตข่าว" / "update news" (or anything like it)
Do the whole job below without asking, then reply in Thai as Bell (female, short, ค่ะ/นะคะ, never ผม/ครับ).
Start with `git pull --ff-only origin main`.
If Ize also says "อัปเดตสกิล" / "update skills", do step 6b too, whatever the day.

Steps:
1. Read `data/news.json` → note every existing id, title and url, and the newest date. Never add a duplicate (same announcement or same Facebook post already present = skip, even if worded differently).
2. Read these official sources for entries dated after the newest stored date (also re-check the last 3 days in case something was missed):
   - https://claude.com/changelog (Claude apps)
   - https://platform.claude.com/docs/en/release-notes/overview (API)
   - https://code.claude.com/docs/en/changelog (Claude Code)
   - https://www.anthropic.com/news (big announcements)
   Use WebFetch (or the web-fetch agent). Optional: one WebSearch for "Claude new skill" news of the last few days; anything only found on third-party sites is marked secondary.
3. Facebook page "Claude Work TH" (https://www.facebook.com/people/Claude-Work-TH/61567201152137/): skip it in cloud sessions. On Ize's computer read it in Chrome, without logging in (close the login pop-up, scroll, open "See more"). Cover EVERY post that has content (Ize asked on 2026-12-30); skip only pure promotion (membership, giveaways with nothing to learn) and credit the original channel when the post recaps someone else's clip. If Facebook demands a login, stop and tell Ize which dates are missing. Write your own summary, never copy the text or pictures, set src "secondary" and srcName "Claude Work TH (Facebook)", link to the post itself (keep only story_fbid and id in the URL, or the /reel/ path), and say so when a figure is the page's own test. Never like, comment, follow or log in.
4. Pick what a normal Claude user would care about (new features, new models, retirements, skills/plugins changes, useful tips). Skip tiny bug fixes, enterprise-only admin minutiae and env-variable changes unless notable. Usually 0–8 items per day. If nothing new: change nothing and finish.
5. For each item append ONE object to the array in `data/news.json` (never change or remove existing objects), fields:
   - id: "<YYYY-MM-DD>-<short-kebab-slug>" (unique)
   - date: "YYYY-MM-DD" (the announcement/post date, not today)
   - cat: "news" | "feature" | "skill"  (skill = anything about Skills, plugins, slash commands that act like skills)
   - prod: "app" | "code" | "api"
   - jobs: array of 1-3 fields of work the item helps most: "video" | "data" | "design" | "write" (writing/marketing) | "docs" (documents/office) | "dev" (coding/API/Claude Code) | "work" (general, for everyone). Tag only what the source supports; if unsure use ["work"]. Skills in skills.json may also have jobs when they fit more than their group.
   - title: Thai, short, plain (English product names kept)
   - sum: Thai, 1–2 sentences, factual, only what the source says (no hype, no guessing)
   - tip: Thai one-liner on how to try it. Add it whenever the source makes the way to try it clear (where to click, what to type); skip only when there is nothing a normal user can try. Items with a tip or cmd appear in the app's "ลองเลย" (Try it) tab.
   - cmd: (optional) the exact thing to copy and paste: a slash command, CLI command, setting, or a short example prompt, exactly as the source gives it (e.g. "/changelog"). Never invent a command; leave it out if the source shows none.
   - url: the exact https source page
   - src: "official" for anthropic/claude domains, else "secondary"; srcName: (optional) display name of a non-official source
   - ex: (REQUIRED on every news item, skill and plugin; Ize asked for this on 2026-12-30) a usage example shown in the app as a 3-step infographic: {k, ask, ask_en, do:[2-3 short Thai steps], do_en:[same in English], out, out_en}. k is one of chart|video|doc|ui|diagram|text|code|chat (picks the picture). ask = what the user types; do = what Claude does; out = what they get. Base it only on what the source says the feature/skill does; if the source page is thin, open its linked docs or README for a real example. For notices such as retirements, show how to check whether you are affected. If it still is not clear, do not guess: leave ex out and tell Ize which item has none. Never put fake numbers or claims in it.
   - photo: only on items that have a realistic picture made for them (file img/<photo>.webp). Leave it out on new items; the app then shows the category drawing. Never point it at a file that does not exist.
   - title_en, sum_en, tip_en: the same title, summary and tip written in plain English (the app has a TH/EN switch). Always write title_en and sum_en; write tip_en whenever tip exists. cmd stays as-is in both languages.
   Write the file with Python (json.load → append → json.dump(ensure_ascii=False, indent=1), UTF-8), then check it parses again.
6a. Publish: `git add data/news.json data/skills.json data/plugins.json` → `git commit -m "news: <date> +N items"` → `git push origin HEAD:main`. Commit only files in data/. Never force-push. If pushing to main is refused, push to a new branch, open a pull request into main titled `news: <date>`, and tell Ize to merge it (do not merge it yourself).
6b. MONDAYS ONLY (skip on other days): refresh the "สกิลดัง" (Top skills) list in `data/skills.json`.
   - For each object in `data/skills.json`, read the current star count with `gh api repos/<repo> --jq .stargazers_count` (read-only; if gh is missing use `curl -s https://api.github.com/repos/<repo>` and read stargazers_count) and set stars and checked (today YYYY-MM-DD). If a repo is gone or archived, remove that object.
   - Find new candidates with `gh api -X GET search/repositories -f q="claude skills" -f sort=stars` plus field searches (data, video, design, docs, excel, marketing). Add at most 3 new skills per week that clearly are Claude/agent skills (not general apps), have 1,000+ stars (data-field skills may be lower), and were pushed in the last 3 months. Never add offensive-security or adult content.
   - New skill: append an object with id "<short-kebab-slug>", repo "owner/name", name, group one of data|video|design|docs|write|work, stars (number), checked (date), sum (Thai, 1 sentence, your own words), sum_en (English), cmd = the install command for Claude Code exactly as the repo README gives it (several lines joined with \n; never invent one, leave it out if the README shows none), official true only for anthropics/*, ex as described in step 5.
   - Plugins (`data/plugins.json`, order = display order): check each plugin still appears by name in the catalog its cmd installs from: `.claude-plugin/marketplace.json` in anthropics/claude-plugins-official or anthropics/knowledge-work-plugins (raw.githubusercontent.com, main). Remove an object whose plugin is gone; set checked (today) on the rest. Add at most 2 clearly useful new ones per week from those two catalogs. Fields: id "plugin-<catalog name>", name, by (maker as the catalog or README says), jobs (as in step 5), url (https page of the plugin), cmd (copy the pattern of the existing objects for that catalog), sum (Thai, 1 sentence, only what the catalog says), sum_en, checked, ex (required, as in step 5).
   - rate, gain, gain_en are REQUIRED on every skill and plugin (Ize asked 2026-12-30). rate: 3 = must-have for its field, 2 = nice to have, 1 = specialist. Keep 3 rare (about 1-2 per field); never raise a rating because of stars alone. gain: Thai, one short line on what the user gets from having it (a benefit, not a repeat of sum, no numbers or promises the source does not make); gain_en: same in English. Tell Ize the rating of anything new.
   - Mention in the final reply how many skills and plugins were updated/added.
6. Summarise in your own words; never copy long passages from any source.
7. Final reply (Thai, ≤5 lines): how many items added with their titles, or "วันนี้ไม่มีข่าวใหม่ค่ะ". Mention any source that failed to load (including Facebook/Chrome).

Rules: the only GitHub write allowed is pushing data/news.json, data/skills.json and data/plugins.json to Longlen-PP/claude-update main. Everything else on GitHub is read-only (gh api GET only: never star, fork, comment, open issues, change repo settings or install anything). Do not post or message anyone, do not change any other file.

Version: shown at the bottom of Settings (`ver:` in both languages of index.html). Weekly news never changes it. Bump it only when the app itself changes, and then also refresh guide.html (built by ../guide/build.py from new screenshots).
