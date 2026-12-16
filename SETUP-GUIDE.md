# Compliance CIB Hub: setup and deploy guide

Two files:

| File | What it is |
|---|---|
| `CIB-Compliance-Hub.html` | The hub itself. Upload it once. All content comes from lists. |
| `Hub-List-Setup.html` | One-time helper. Creates the 6 lists with every column and loads your current 35 tools. |

---

## 1. Deploy in 6 steps

1. **Upload both files** to **Site Assets** on the hub site.
2. **Create the lists.** Make a test page, add a **Content Editor Web Part**, set its **Content Link** to the URL of `Hub-List-Setup.html`, save, then click **Create lists**. Wait for "All done". Delete that test page afterwards.
   (You can also create the lists by hand. The columns are in section 3.)
3. **Create the admin group** (if you don't have one): Site Settings > People and groups > create a group named exactly **`Compliance Hub Admins`** and add yourself and the other admins.
   To use a different name, change `adminGroupNames` in CONFIG at the top of the script in `CIB-Compliance-Hub.html`.
4. **Fill in Hub_Settings:** set `LogoUrl` (your logo in Site Assets), `PromptLibraryUrl` (the All Prompts site page), `SupportEmail`, and optionally `AccessRequestUrl` (the MyIAM link).
5. **Add the hub to the page:** on your hub site page, add a **Content Editor Web Part** > Edit Web Part > **Content Link** = `/sites/<yoursite>/SiteAssets/CIB-Compliance-Hub.html`. Under Appearance, set Chrome Type = **None**. Click OK, then save or publish the page.
6. **Permissions:** visitors only need **Read** on the site, which also covers the lists. Admins need **Edit** or **Full Control** so they can edit the lists.

That's it. From now on you only edit the lists.

---

## 2. Who sees what

| | Visitors | Admins (in `Compliance Hub Admins`, or site collection admins) |
|---|---|---|
| All tools, categories, pipeline, links, updates | ✓ | ✓ |
| Tool link | **Prod URL only.** Tools in Dev or UAT show "Not live yet". | Link for the tool's current stage, plus all three Dev/UAT/Prod URLs on Details and the tool page |
| Orange admin bar | – | ✓ with "View as visitor" and quick links to each list |

> The admin view only hides links on the page. The Dev/UAT URLs are still stored in a list that visitors can read. That's fine for links to internal sites. If a URL must stay secret, don't store it in the list.

---

## 3. Lists and columns

**Create each column with the exact internal name shown (no spaces).** The page reads columns by internal name, so you can change the display name afterwards. The setup file does all of this for you.

Every list uses the built-in **Title** column. Most lists also have **SortOrder** (Number, lowest first) and **IsActive** (Yes/No, default Yes). Set IsActive to No to hide an item without deleting it.

### Hub_Settings (one row per setting: Title = key, Value = value)
| Column | Type |
|---|---|
| Title | (built-in), the key |
| Value | Multiple lines, **plain text** |

Keys: `HubName`, `HubTagline`, `LogoUrl`, `HeroEyebrow`, `HeroTitle`, `HeroHighlight`, `HeroText`, `QuickFilters` (comma-separated), `PromptLibraryUrl`, `PromptLibraryTitle`, `PromptLibraryText`, `DefaultTeam`, `SupportText`, `SupportEmail`, `AccessRequestUrl`, `FooterText`, `AccessText`.
If a key is missing or empty, the page uses a built-in default.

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
| Status | Choice: Prod, UAT, Dev | Current stage |
| Domain | Single line | e.g. All, AML, KYC |
| Description | Multiple lines, plain | Shown on Details and the tool page |
| ProdUrl | Multiple lines, plain | **Everyone** sees this link |
| UatUrl | Multiple lines, plain | Admins only |
| DevUrl | Multiple lines, plain | Admins only |
| GuideUrl | Multiple lines, plain | Optional. Adds a "User guide" button. |
| AccessGroups | Multiple lines, plain | **One MyIAM group per line.** To add a label, write `EMEA :: group name`. |
| AccessNote | Single line | e.g. "Open to all — read only", "To be created once in Prod" |
| BAUTeam | Single line | Empty = `DefaultTeam` from settings |
| Keywords | Single line | Extra search words (optional) |
| SortOrder | Number | |
| IsActive | Yes/No | |

*Why are the URL columns "multiple lines" and not "Hyperlink"?* Hyperlink and single-line columns stop at 255 characters, and some Power BI paths are longer than that.

### Hub_Links (Useful links section and extra header links)
| Column | Type | Notes |
|---|---|---|
| Title | built-in | Link text |
| LinkUrl | Multiple lines, plain | |
| Description | Single line | |
| IconName | Single line | |
| Placement | Choice: Useful links, Header | Header = shown in the top navigation |
| SortOrder, IsActive | | |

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

**Icon names:** `shield`, `search`, `candles`, `database`, `kanban`, `flask`, `chart`, `site`, `globe`, `sparkle`, `key`, `refresh`, `megaphone`, `book`, `plus`, `activity`, `doc`, `mail`, `link`, `users`, `grid`.

---

## 4. Everyday edits

- **New tool:** add a row in Hub_Tools. **Moving it to Prod:** set Status = Prod and fill ProdUrl.
- **New category:** add a row in Hub_Categories. It shows up as a tile automatically.
- **Change the Prompt Library link or logo:** edit `PromptLibraryUrl` or `LogoUrl` in Hub_Settings.
- **Post an update:** add a row in Hub_Announcements.

Changes show up as soon as someone refreshes the page.

---

## 5. Preview without SharePoint

Open `CIB-Compliance-Hub.html` in a browser to see it with demo data. Add `?admin` to the address to see the admin view.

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
