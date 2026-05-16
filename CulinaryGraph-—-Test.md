# CulinaryGraph — Test Wiki

## 1. Authentication

| TC | Steps | Expected (P) |
|---|---|---|
| AUTH-01 | Visit `https://culinary-service-727322696060.europe-west10.run.app`, click **Join**, fill `first_name`, `last_name`, valid email, password ≥ 1 char, submit | Green banner: "Account created! You can log in now." |
| AUTH-02 (N) | Repeat AUTH-01 with the same email | Red banner: "An account with this email already exists." |
| AUTH-03 (N) | Submit register form leaving any field blank | Red banner: "All fields are required." |
| AUTH-04 | Visit `/login/`, submit registered email + correct password | Redirected to `/entry/` |
| AUTH-05 (N) | Visit `/login/`, submit wrong password | Red banner: "Invalid email or password." (status 200, stays on `/login/`) |
| AUTH-06 (N) | Visit `/login/`, submit unknown email | Same error as AUTH-05 |
| AUTH-07 | While logged in, click **Logout** | Redirected to `/`, header now shows **Join / Sign in** |
| AUTH-08 | While logged in, visit `/login/` directly | Redirected to `/entry/` (already authed) |
| AUTH-09 (N) | While logged out, visit `/entry/`, `/profile/`, `/recipes/add/`, `/proposals/`, `/reports/`, `/culinary-compare/`, `/culinary-road/`, `/search/` | Each redirects to `/login/?next=…` |

---

## 2. Profile (FR-4 region immutability)

Sign in as **U1**.

| TC | Steps | Expected (P) |
|---|---|---|
| PROF-01 | Visit `/profile/` for the first time | Empty form, all fields required, region/country dropdown populated |
| PROF-02 (N) | Save with any field empty | Red banner: "Required: country, about me, date of birth, gender." (list reflects missing fields) |
| PROF-03 | Fill all fields, pick **France**, attach photo, save | Green banner "Profile saved successfully."; photo visible after reload |
| PROF-04 | Reload `/profile/`; in the country dropdown try to select **Italy** and save | Country selector should be disabled/locked OR save silently keeps **France** (FR-4 enforcement at [core/models.py:36-41](core/models.py#L36-L41)) |
| PROF-05 | Update only the description / DOB / gender / photo | Green banner; region still **France** |
| PROF-06 | Visit `/recipes/add/` before completing profile (use a freshly registered user) | Redirected to `/profile/?required=1`, page shows: "Complete your profile to start adding recipes." |

---

## 3. Entry / Dashboard

| TC | Steps | Expected (P) |
|---|---|---|
| ENT-01 | After login, land on `/entry/` | "Your region: France" header; "My Latest Entries" panel (empty for new user); "From the Community" panel populated from existing recipes |
| ENT-02 | After adding a recipe (REC-01), revisit `/entry/` | New recipe appears under **My Latest Entries** |

---

## 4. Recipes

### 4.1 Add (`/recipes/add/`)

| TC | Steps | Expected (P) |
|---|---|---|
| REC-01 | Title="Bouillabaisse", instructions, cultural significance, cook_time=45, difficulty=Medium, image upload, **click a point on the map** (Marseille), tick 2 ingredients + 2 techniques, save | Redirected to `/entry/`; recipe visible in list |
| REC-02 (N) | Submit with empty title/instructions/cultural_significance | Red banner: "Title, instructions and cultural significance are required." |
| REC-03 (N) | Submit without clicking the map | Red banner: "Pick a location on the map." |
| REC-04 | Submit with cook_time="abc" | Recipe created with cook_time=30 (silently coerced — [view.py:457-459](view.py#L457-L459)) |
| REC-05 | Verify recipe's `regions` automatically set to U1's `sharing_region` (France) — visit detail page | "France" listed under regions |

### 4.2 List + filters (`/recipes/`)

| TC | Steps | Expected (P) |
|---|---|---|
| REC-10 | Visit `/recipes/`; no filters | Up to 60 recipes listed, newest first |
| REC-11 | Filter `title=bou` | Only "Bouillabaisse" returned |
| REC-12 | Filter `region=France` | All France-tagged recipes returned |
| REC-13 | Filter `difficulty=Hard` | Only Hard recipes |
| REC-14 | `cook_min=60`, `cook_max=30` → swapped automatically | Min/max swapped server-side, filter applied as 30-60 |
| REC-15 | `ingredient=tomat` (substring) | Recipes referencing tomato-containing ingredients |
| REC-16 | `ingredient=tomatto` (typo) | Result set uses fuzzy correction; UI shows "Showing results for: Tomato" hint |
| REC-17 | `technique=brais` (substring) | Recipes using **Braising** etc. |
| REC-18 | `instructions=simmer` | Recipes whose `content` contains "simmer" |
| REC-19 | Combination: `region=France&difficulty=Medium&cook_max=60` | Intersection of all filters applied |

### 4.3 Detail + like (`/recipes/<pk>/`)

| TC | Steps | Expected (P) |
|---|---|---|
| REC-20 | Open any recipe detail | Title, image, regions, ingredients, techniques, cultural significance, cook time, difficulty, author, like count, comment section visible |
| REC-21 | Click **Like** | Counter +1, button switches to "Liked" state |
| REC-22 | Click **Like** again | Counter −1, button reverts |

---

## 5. Techniques

| TC | Steps | Expected (P) |
|---|---|---|
| TEC-01 | `/techniques/add/` → fill name/description/cultural_significance, optional necessary_tools, save | Redirected to `/techniques/`; new entry visible |
| TEC-02 (N) | Submit add form missing any required field | Red banner: "Name, description and cultural significance are required." |
| TEC-03 | `/techniques/?name=brais` (substring) | Matching results |
| TEC-04 | `/techniques/?name=brassing` (typo) | Fuzzy correction applied, "Showing results for: Braising" |
| TEC-05 | `/techniques/?tools=knife` | Filters by `necessary_tools` |
| TEC-06 | Visit `/techniques/<pk>/` | Detail page renders with regions and comments |

---

## 6. Ingredients

| TC | Steps | Expected (P) |
|---|---|---|
| ING-01 | `/ingredients/add/` → name + description, save | Redirected to `/ingredients/`; new entry visible |
| ING-02 (N) | Submit add form with empty name or description | Red banner: "Name and description are required." |
| ING-03 | `/ingredients/?name=tom` (substring) | Tomato-style results |
| ING-04 | `/ingredients/?name=tomatto` (typo) | Fuzzy correction shown |
| ING-05 | `/ingredients/?author=erotg` | Author email substring match |
| ING-06 | Visit `/ingredients/<pk>/` | Detail renders, comment section present |

---

## 7. Search (`/search/`)

| TC | Steps | Expected (P) |
|---|---|---|
| SCH-01 | Submit `q=` (empty) | Three empty result groups, no error |
| SCH-02 | Submit `q=bouilla` | Recipes matching title; ingredients/techniques sections may be empty |
| SCH-03 | Submit `q=cultural` | Hits across all three groups where description / cultural_significance contains the word |

---

## 8. Culinary Road (`/culinary-road/`)

| TC | Steps | Expected (P) |
|---|---|---|
| ROAD-01 | Visit `/culinary-road/` | Interactive map shown; count badge matches number of recipes with lat/long set |
| ROAD-02 | Click any marker | Popup shows recipe title, image (if present), cultural significance, link to detail page |
| ROAD-03 | Add a recipe at a new location (REC-01) then revisit | New marker appears |

---

## 9. Culinary Compare (`/culinary-compare/`)

| TC | Steps | Expected (P) |
|---|---|---|
| CMP-01 | Visit `/culinary-compare/` (default `kind=recipe`) | "Recipes" tab active; multi-select shows all recipes; empty hint shown ("No entries selected yet…") |
| CMP-02 | Pick 1 recipe, click **Compare** | Hint: "Pick at least two entries to see a side-by-side comparison." |
| CMP-03 | Pick 2+ recipes, click **Compare** | Side-by-side table with Title, Author, Regions, Cook Time, Difficulty, Ingredients, Techniques, Instructions, Cultural Significance |
| CMP-04 | Switch to **Ingredients** tab | Page loads successfully (previously crashed with 500 before the [view.py:366](view.py#L366) fix). Multi-select shows all ingredients |
| CMP-05 | Pick 2+ ingredients, **Compare** | Table renders with Name, Author, Description, Cultural Significance |
| CMP-06 | Switch to **Techniques** tab, pick 2+, **Compare** | Table with Name, Author, Regions, Description, Cultural Significance, Necessary Tools |
| CMP-07 (N) | Manually craft URL `/culinary-compare/?kind=bogus` | Falls back to `kind=recipe` silently |
| CMP-08 (N) | Pass non-numeric `ids` (`?ids=foo&ids=1`) | "foo" ignored, "1" considered — no 500 |

---

## 10. Comments (recipes / ingredients / techniques)

Test on a recipe detail page (`/recipes/<pk>/#comments`).

| TC | Steps | Expected (P) |
|---|---|---|
| COM-01 | Submit a top-level comment | Comment appears immediately, attributed to logged-in user |
| COM-02 (N) | Submit an empty comment | Page reloads, no comment created |
| COM-03 | Click **Reply** on a comment, submit a reply body | Reply nested under the parent; reply count visible |
| COM-04 (N) | Try to reply to a reply (not a top-level comment) | Server treats parent as null (one-level threading enforced at [view.py:716](view.py#L716)) — reply becomes a top-level comment |
| COM-05 | As U2, click **Like** on a U1 comment | Like counter +1 |
| COM-06 | Click **Like** again as U2 | Like counter −1 |
| COM-07 | Click **Dislike** on a previously liked comment | Like −1, Dislike +1 (mutual exclusion at [view.py:730](view.py#L730)) |
| COM-08 | Repeat 01–07 on `/ingredients/<pk>/` and `/techniques/<pk>/` | Same behavior across all three target kinds |

---

## 11. Edit + Edit Proposals

### 11.1 Owner edits directly

| TC | Steps | Expected (P) |
|---|---|---|
| EDT-01 | As U1, open one of U1's recipes, click **Edit** | Form pre-filled with current values |
| EDT-02 | Change title, save | Detail page reflects new title immediately |
| EDT-03 (N) | Clear required field (e.g. title) and save | Red banner: "Title is required." |
| EDT-04 | Edit a technique's `necessary_tools` to empty and save | Save succeeds (field is optional — `_EDIT_OPTIONAL` at [view.py:41](view.py#L41)) |
| EDT-05 | Edit a recipe with `cook_time="-3"` | Coerced to 1 (lower bound at [view.py:756](view.py#L756)) |

### 11.2 Non-owner proposes (`/recipes/<pk>/edit/`)

| TC | Steps | Expected (P) |
|---|---|---|
| EDT-10 | As U2, open one of U1's recipes → **Edit**; change title; submit | Redirected to `/recipes/<pk>/?proposed=1`; recipe title unchanged on disk |
| EDT-11 (N) | As U2, click **Edit** but submit identical values | Red banner: "No changes to propose." |
| EDT-12 | As U1, visit `/proposals/` | U2's proposal in **Incoming** section with a diff (old → new) |
| EDT-13 | U2 visits `/proposals/` | Same proposal listed under **Outgoing** with status=pending |
| EDT-14 | As U1, click **Approve** with note | Status → approved; recipe title now reflects U2's value; `decided_at` populated |
| EDT-15 | As U1, repeat EDT-10 from U2, click **Reject** with note | Status → rejected; recipe unchanged |
| EDT-16 (N) | As U1, manually `POST /proposals/<id>/decide/` against someone else's proposal | HTTP 403 "Only the entry owner can decide." |
| EDT-17 (N) | Approve an already-decided proposal | Silently redirects to `/proposals/` (idempotency at [view.py:864-865](view.py#L864-L865)) |

---

## 12. Reports / Moderation

### 12.1 Submit (any user)

| TC | Steps | Expected (P) |
|---|---|---|
| RPT-01 | As U2, open U1's recipe → **Report** → reason "Spam" → submit | Redirected to `/recipes/<pk>/?reported=1` |
| RPT-02 (N) | Submit report with empty reason | Red banner: "Please describe why you are reporting this entry." |
| RPT-03 | Repeat for an ingredient and a technique | Each `Report` row created with the correct polymorphic FK |

### 12.2 Inbox (admin-only)

| TC | Steps | Expected (P) |
|---|---|---|
| RPT-10 (N) | As U1 (non-staff), visit `/reports/` | HTTP 403 "Admin access only." |
| RPT-11 | As ADMIN, visit `/reports/` | Pending reports + recent (resolved/dismissed) sections visible |

### 12.3 Admin actions

| TC | Steps | Expected (P) |
|---|---|---|
| RPT-20 | As ADMIN, on a pending report click **Dismiss** with a note | Status → dismissed; resolution_note saved; vanishes from pending |
| RPT-21 | As ADMIN, **Ban User** action | Target entry's author `is_active=False`; the user can no longer log in (verify AUTH-04 fails for them) |
| RPT-22 | As ADMIN, **Delete Entry** action | Target row deleted; a new resolved `Report` row created for the audit trail ([view.py:942-946](view.py#L942-L946)); detail page returns 404 |
| RPT-23 (N) | As ADMIN, action an already-resolved report | Silently redirects to `/reports/` |