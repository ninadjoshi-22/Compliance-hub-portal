# Compliance CIB Hub: setup and deploy guide

Two files:

| File | What it is |
|---|---|
| `CIB-Compliance-Hub.html` | The hub itself. Upload it once. All content comes from lists. |
| `Hub-List-Setup.html` | Setup helper. Creates the 7 lists with every column, loads your current 35 tools, and locks the Dev/UAT links. |

> **Already running the hub?** Go to [section 7](#7-update-an-existing-hub-december-2026-review) for the December 2026 update.

---

## 1. Deploy in 6 steps

1. **Upload both files** to **Site Assets** on the hub site.
2. **Create the admin group** (if you don't have one): Site Settings > People and groups > create a group named exactly **`Compliance Hub Admins`** and add yourself and the other admins.
   To use a different name, change `adminGroupNames` in CONFIG at the top of the script in `CIB-Compliance-Hub.html`, and `ADMIN_GROUP` in `Hub-List-Setup.html`.
3. **Create the lists.** Make a test page, add a **Content Editor Web Part**, set its **Content Link** to the URL of `Hub-List-Setup.html`, save, then click **Create lists**. Wait for "All done". Then click **Lock Dev/UAT links** and wait for "Done". Delete that test page afterwards, and delete `Hub-List-Setup.html` from Site Assets: its starter data contains Dev/UAT links.
   (You can also create the lists by hand. The columns are in section 3.)
4. **Fill in Hub_Settings:** set `LlmChatUrl` (the LLM@CIB Chat link), `PromptLibraryUrl` (the All Prompts site page), `SupportEmail`, and optionally `AccessRequestUrl` (the MyIAM link).
5. **Add the hub to the page:** on your hub site page, add a **Content Editor Web Part** > Edit Web Part > **Content Link** = `/sites/<yoursite>/SiteAssets/CIB-Compliance-Hub.html`. Under Appearance, set Chrome Type = **None**. Click OK, then save or publish the page.
6. **Permissions:** visitors only need **Read** on the site, which also covers the lists. The one exception is `Hub_Environments`, which "Lock Dev/UAT links" limits to the site owners and admins. Admins need **Edit** or **Full Control** so they can edit the lists.

That's it. From now on you only edit the lists.

---

## 2. Who sees what

| | Visitors | Admins (in `Compliance Hub Admins`, or site collection admins) |
|---|---|---|
| All tools, categories, pipeline, links, updates | ✓ | ✓ |
| Tool link | **Prod URL only.** Tools in Dev or UAT show "Not live yet". | Link for the tool's current stage, plus all three Dev/UAT/Prod URLs on Details and the tool page |
| Orange admin bar | – | ✓ with "View as visitor", quick links to each list, and ⚠ warnings if something needs fixing |

> **Dev and UAT links are restricted at the source.** They are stored in `Hub_Environments`, a list that only the site owners and `Compliance Hub Admins` can open. Visitors' browsers never receive them. They cannot read them through the SharePoint API either. "View as visitor" shows what a visitor sees, but it does not test permissions. To test permissions, sign in as a standard user (see section 8).

---

## 3. Lists and columns

**Create each column with the exact internal name shown (no spaces).** The page reads columns by internal name, so you can change the display name afterwards. The setup file does all of this for you.

Every list uses the built-in **Title** column. Most lists also have **SortOrder** (Number, lowest first) and **IsActive** (Yes/No, default Yes). Set IsActive to No to hide an item without deleting it.

### Hub_Settings (one row per setting: Title = key, Value = value)
| Column | Type |
|---|---|
| Title | (built-in), the key |
| Value | Multiple lines, **plain text** |

Keys: `HubName`, `HubTagline`, `HeroEyebrow`, `HeroTitle`, `HeroHighlight`, `HeroText`, `QuickFilters` (comma-separated), `LlmChatUrl`, `LlmChatTitle`, `PromptLibraryUrl`, `PromptLibraryTitle`, `PromptLibraryText`, `DefaultTeam`, `SupportText`, `SupportEmail`, `AccessRequestUrl`, `CatalogueSteward`, `FooterText`, `AccessText`.
If a key is missing or empty, the page uses a built-in default.

- `HubName`: the header shows this name only, with no logo. Default: "Compliance CIB TSS Data & Tooling". `LogoUrl` is no longer used.
- `QuickFilters`: topics only. Tool types (Power BI, SharePoint, Web App, Other) are skipped automatically; the technology shows as a small label on each card instead.
- `LlmChatUrl` / `PromptLibraryUrl`: the two buttons at the top right. While a link is empty, its button shows but cannot be clicked ("Link coming soon").
- `CatalogueSteward`: who keeps the directory up to date, shown in the footer. Default: "To be agreed".

### Hub_Categories (the tiles)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | Category name |
| ShortTag | Single line | Short label in the pipeline, e.g. `FIN SEC` |
| Description | Multiple lines, plain | Shown under the tile |
| IconName | Single line | See icon names below |
| SortOrder | Number | |
| IsActive | Yes/No | |

### Hub_Tools (the main list)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | Tool name |
| Category | **Lookup** → Hub_Categories (Title) | |
| ToolType | Choice: Power BI, SharePoint, Web App, Other | Add more choices whenever you like. Filters update automatically. |
| Status | Choice: Prod, UAT, Dev | Current stage. An empty or unknown value shows as **"Status not confirmed"**, never as live. |
| Domain | Single line | e.g. All, AML, KYC |
| Description | Multiple lines, plain | **The first line is the card's one-line purpose.** The rest shows on Details and the tool page. |
| ProdUrl | Multiple lines, plain | **Everyone** sees this link |
| UatUrl, DevUrl | Multiple lines, plain | **Old columns, leave them empty.** "Lock Dev/UAT links" moves their content to `Hub_Environments`. |
| GuideUrl | Multiple lines, plain | Optional. Adds a "User guide" button. |
| AccessGroups | Multiple lines, plain | **One MyIAM group per line.** To say who a group applies to, write `EMEA :: group name`. "Get access" shows it as "Applies to: EMEA". |
| AccessNote | Single line | e.g. "Open to all — read only", "To be created once in Prod" |
| BAUTeam | Single line | Empty = `DefaultTeam` from settings |
| Keywords | Single line | Extra search words (optional) |
| SortOrder | Number | |
| IsActive | Yes/No | |
| ToolOwner | Single line | Accountable owner. Empty = "To be confirmed". |
| SupportContact | Single line | Support mailbox (`name@…`) or a ticket link (`https://…`). Empty = `SupportEmail` from settings. |
| RequestUrl | Multiple lines, plain | Direct access request link. Empty = `AccessRequestUrl` from settings. |
| LastVerified | Date only | When the catalogue steward last checked this entry. Shown separately from the data refresh. |
| DataRefreshed | Single line | When the report's data refreshes, e.g. "Daily 07:00 CET". |

### Hub_Environments (admin only: Dev and UAT links)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | The tool's name (for you; the hub uses the Tool column) |
| Tool | **Lookup** → Hub_Tools (Title) | |
| UatUrl | Multiple lines, plain | |
| DevUrl | Multiple lines, plain | |

Permissions: only the site owners and `Compliance Hub Admins`. "Lock Dev/UAT links" sets this up. To check it, go to List settings > Permissions for this list. It should say "This list has unique permissions", with only those two groups.

*Why are the URL columns "multiple lines" and not "Hyperlink"?* Hyperlink and single-line columns stop at 255 characters, and some Power BI paths are longer than that.

### Hub_Links (Useful links section and extra header links)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | Link text |
| LinkUrl | Multiple lines, plain | |
| Description | Single line | |
| IconName | Single line | |
| Placement | Choice: Useful links, Header | Useful links = shown in the "Useful links" row at the top of the page **and** in the Useful links section. Header = shown in the top navigation. |
| SortOrder, IsActive | | |

A useful link with an empty `LinkUrl` still shows, greyed out as "Link coming soon". This is how Jira, ServiceNow and MyCompanion start: "Create lists" adds them, and you paste each address into `LinkUrl` when you have it. The change shows after a refresh, with no code change.

### Hub_Announcements ("What's new" + the bell badge)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | |
| Message | Multiple lines, plain | |
| LinkUrl | Multiple lines, plain | Optional |
| PublishDate | Date only | Newest first, the latest 3 are shown |
| ExpiryDate | Date only | Optional. Hidden after this date. |
| IsActive | Yes/No | |

### Hub_Roadmap ("What's next for the hub")
| Column | Type | Notes |
|---|---|---|
| Title | built-in | |
| Description | Multiple lines, plain | |
| RoadmapStatus | Choice: Planned, In progress, Live | Tag colour changes |
| IconName | Single line | |
| DataSource | Single line | Small footer line, e.g. "Could draw on: …" |
| SortOrder, IsActive | | |

If a list is empty or missing, its section hides itself. The admin bar tells admins which list it could not read.

**Icon names:** `shield`, `search`, `candles`, `database`, `kanban`, `flask`, `chart`, `site`, `globe`, `sparkle`, `key`, `refresh`, `megaphone`, `book`, `plus`, `activity`, `doc`, `mail`, `link`, `users`, `grid`, `ticket`.

---

## 4. Everyday edits

- **New tool:** add a row in Hub_Tools. Put its Dev/UAT links in Hub_Environments, not in Hub_Tools. **Moving it to Prod:** set Status = Prod and fill ProdUrl.
- **New category:** add a row in Hub_Categories. It shows up as a tile under "Browse by Compliance domain" automatically.
- **Change the LLM@CIB Chat or Prompt Library link:** edit `LlmChatUrl` or `PromptLibraryUrl` in Hub_Settings.
- **Checked an entry:** set its `LastVerified` date in Hub_Tools.
- **Post an update:** add a row in Hub_Announcements.

Changes show up as soon as someone refreshes the page.

---

## 5. Preview without SharePoint

Open `CIB-Compliance-Hub.html` in a browser to see it with demo data. Add one of these to the address:

| Add | To see |
|---|---|
| `?admin` | the admin view |
| `?theme=dark` | dark mode (or click the moon button at the top right; the choice is remembered in that browser) |
| `?simulate=unconfirmed` | tools with an empty or invalid status ("Status not confirmed") |
| `?simulate=empty` | an empty directory ("No tools yet") |
| `?simulate=unavailable` | a directory that could not be loaded ("The directory is unavailable right now") |

You can combine them, e.g. `?admin&theme=dark`.

---

## 6. If something doesn't work

| Symptom | Fix |
|---|---|
| Web part is blank | Check the Content Link URL. Some farms block `.html` in CEWP: rename the file to `.txt` and point the link at that. |
| Page works only after a full refresh | Turn off the **Minimal Download Strategy** site feature (Site Settings > Manage site features). |
| Admin doesn't see the admin bar | The group name must match `adminGroupNames` in CONFIG exactly. As a check, open `/_api/web/currentuser/groups` in the browser to see your groups. |
| Setup log shows "⚠ SharePoint named it X" | A column with that name already existed. Rename the column in list settings, or delete it and run setup again. |
| Fonts look like Segoe UI | Google Fonts is blocked on your network. The page falls back to Segoe UI automatically, so nothing breaks. |
| Lists live on another site | Set `listsSiteUrl` in CONFIG to that site's URL. |
| Admin bar: "owner, support and date columns are missing" | Run `Hub-List-Setup.html` again and click **Create lists**. It only adds what is missing. |
| Admin bar: "Hub_Environments not found" or "is not locked yet" | Click **Lock Dev/UAT links** on the setup page. |
| Admin bar: "N tools still have Dev/UAT links in Hub_Tools" | Someone typed a Dev/UAT link in Hub_Tools. Click **Lock Dev/UAT links** again to move it. |
| "Lock Dev/UAT links" says the group was not found | Create the `Compliance Hub Admins` group (section 1, step 2), then click the button again. |
| Visitors see "The directory is unavailable right now" | The hub could not read Hub_Tools (SharePoint busy, or the list was renamed or deleted). An empty list shows "No tools yet" instead. |

---

## 7. Update an existing hub (December 2026 review)

1. Upload the new `CIB-Compliance-Hub.html` and `Hub-List-Setup.html` to Site Assets and replace the old files. The previous versions are in `backup/`.
2. Open your setup page, untick "starter data", and click **Create lists**. This adds:
   - the new Hub_Tools columns;
   - the `Hub_Environments` list;
   - the new settings keys;
   - the Jira, ServiceNow and MyCompanion rows in Hub_Links.

   Nothing you already have is changed.
3. Click **Lock Dev/UAT links**.
4. In **Hub_Settings**:
   - set `HubName` = `Compliance CIB TSS Data & Tooling`;
   - paste the LLM@CIB Chat link into `LlmChatUrl`;
   - check `PromptLibraryUrl`;
   - optionally remove "Power BI, SharePoint" from `QuickFilters` (the hub already skips them).
5. In **Hub_Tools**, for each live tool:
   - write a one-line purpose as the first line of `Description`;
   - fill `ToolOwner`, `SupportContact` and `RequestUrl` where known;
   - set `LastVerified` once an entry is checked.
6. In **Hub_Links**, paste the Jira, ServiceNow and MyCompanion addresses into `LinkUrl` when you have them. Until then they show as "Link coming soon".
7. Refresh the hub as an admin. The orange bar should show no ⚠ warning.
8. **Delete `Hub-List-Setup.html` from Site Assets** (and the test page). Its starter data contains the old Dev/UAT links, and Site Assets can be read by visitors. Keep your local copy to use again later.

## 8. Pre-launch test with a standard user account

The test uses a standard (non-admin) account, Charles Roux's profile, during his 28–31 Dec 2026 availability. It does not use "View as visitor".

| Check | Expected |
|---|---|
| Header | "Compliance CIB TSS Data & Tooling", no logo. LLM@CIB Chat and Prompt Library on the right, both opening the right pages. |
| Home page | Search, Browse by Compliance domain, My tools and the directory come first. The pipeline and roadmap are further down. |
| Directory | Live tools by default. No tool-type filter, and the technology is shown as a small card label. |
| A card | One-line purpose. Open opens the tool, Get access opens the access dialog. |
| Get access | Shows the owner, support, the MyIAM group(s) with "Applies to", the request link, and the two dates. Esc closes it and focus returns to the button. |
| Copy a group | "✓ Copied" shows for 2 seconds, and the group can be pasted. |
| Pin a tool | It appears in My tools with a short highlight. |
| Moon button | Switches to dark mode, and the choice is kept after a refresh. |
| Dev/UAT links | None visible. Opening `…/_api/web/lists/getbytitle('Hub_Environments')/items` gives "access denied". |
| Status | A tool with an empty Status shows "Status not confirmed" and is not listed as live. |
| Reduced motion (Windows: Settings > Accessibility > Visual effects > Animation effects off) | No movement. The "Copied" text and focus outlines still show. |
