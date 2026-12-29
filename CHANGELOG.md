# Changelog

## v2.0.16 — 2026-12-29

Metadata only; no change in behaviour.

### Changed

- **manifest.json passes hassfest.** `http` joins `dependencies`, because
  `__init__.py` registers static paths through `hass.http` (`frontend`, already
  a dependency, loads it anyway, so the load order is the same). The
  `homeassistant` key goes: hassfest rejects it in a custom integration's
  manifest, and `hacs.json` already carries the minimum version. Keys are
  ordered domain, name, then alphabetical, as hassfest checks.
- `PANEL_VERSION` follows the manifest to 2.0.16, so the panels' cache-busting
  query string changes with it.

## v2.0.15 — 2026-08-31

Issue #13, the half of it that #16 and #19 left behind. The panel list has
reached a live non-admin page since v2.0.13; the Control Panel's own areas and
labels never did. An administrator could revoke an area and the user kept the
card, and the tiles inside it, until they reloaded.

### Fixed

- **The Control Panel now re-reads when Permissions change.** It subscribes to
  the Panels broadcast — the one event Home Assistant lets a non-administrator
  hear, and the whole reason #19 fired it — and treats it as what it is: "ask
  again". On arrival it re-reads `get_permitted_areas` and
  `get_permitted_labels`. It subscribed to nothing at all before; measured, the
  page had zero listeners.

  **The per-resource entity caches are dropped on the way.** `_areaEntities`
  and `_labelEntities` are keyed by id and their loaders return early on a key
  they already hold, so re-reading the area list alone would refresh which
  areas are shown and leave every area that stayed offering exactly the
  entities it was born with — a device moved out of a room, or an entity a
  user may no longer control, still on the page. That case is measured
  separately in `tests/verify_issue_13.py`, because a fix that reads the lists
  and keeps the caches passes every other check in the file.

  **One re-read runs at a time.** Two Permission writes close together are two
  broadcasts and two overlapping reads, which is exactly what the Panel Gate's
  debounce produces. Two reads at once interleave their per-area entity
  requests: the older read writes the entities from before the change, and the
  newer read then finds the id already there and does not ask for it. The area
  keeps its old contents until some later, unrelated broadcast lands. A
  broadcast that arrives during a read now queues a follow-up instead. That
  also bounds the traffic — `panels_updated` is Home Assistant's own event and
  arrives for every dashboard added or renamed, not only for a Permission.

  **The page does not blank while it re-reads.** Each list is fetched into a
  map of its own and put in place in one assignment. Emptying the map first
  would drop every summary count to zero for a round trip, on every open page,
  for a change that concerns none of them.

  **A re-read that fails keeps what is on screen.** These reads arrive unasked
  now. One bad round trip must not take a working page away from somebody and
  replace it with the error screen; only a read with nothing to keep does that.

  **A revoked area no longer stays on screen.** If the panel is open on the
  area or label the broadcast just took away, it returns to the list. This was
  unreachable before, because the lists were read once and never again — and a
  header that goes on naming a revoked label is this integration displaying
  exactly what it exists to hide.

  **A refused subscription is attempted once per connection.** Home Assistant
  hands the panel a new `hass` on every state change, so a retry there is a
  round trip and a console error per state change for the life of the page. A
  reconnect brings a new connection object, and that earns a new attempt.

- **An empty Control Panel no longer polls.** The "have I loaded yet?" guard
  was `_areas.length === 0`, which cannot tell "not read yet" from "read, and
  permitted nothing". Home Assistant hands the panel a fresh `hass` on every
  state change, so a user with no areas granted — or no labels, which is most
  of them — re-asked the backend on every one. Ten state changes made twenty
  WebSocket calls; they now make none. It is also why a *grant* appeared to
  work before this release and a revoke never did: the grant was riding on that
  poll.

  Replaced by an explicit flag, and the first read is the only one that shows
  "Loading…". The broadcast is global — every open page hears every
  Permission write on the instance — so blanking on each one would flash a
  user's panel for a change that had nothing to do with them.

### Testing

- `tests/verify_issue_13.py` drives the shipped `ha_control_panel.js` in a real
  browser against a fake `hass`, with no Home Assistant running: five admin
  actions against an already-rendered page, five checks on how the re-read
  behaves, and the idle-traffic count. Offline, and about a minute.

  Every check was confirmed red against a copy of the panel carrying the one
  defect it is written for. `VERIFY_FRONTEND` points the run at such a copy; a
  check that has never gone red proves nothing.
- `tests/verify_issue_13_live.py` measures the premise the fix rests on against
  a real instance — that the broadcast reaches a non-admin for *area and label*
  writes, not just the `panel_*` write #19 measured, and that re-reading on that
  same connection returns the new answer.

## v2.0.14 — 2026-08-28

Issue #8. A dashboard could be deleted and its Permission rows stayed in the
store for good — not the narrow case the ticket describes, but every deletion.

### Fixed

- **A deleted dashboard now loses its Permissions.** The listener on
  `lovelace_updated` read `event.data["action"]` and cleaned up when it said
  `"delete"`. Home Assistant has never sent that key. The event carries
  `{"url_path": ...}` and nothing else — the same payload on a save as on a
  delete, on 2025.7.0, on 2026.7.2 and on dev — so the branch was dead and
  every deleted dashboard kept its rows.

  #8 was filed about the guard in front of that branch (`if not url_path:
  return`, which also swallows a delete), and asked as its open question which
  real deletions arrive without a `url_path`. They do not: a storage dashboard
  is deleted with its url_path in the payload. The guard was never what stopped
  the cleanup. The missing `action` was.

  What separates a delete from a save is the panel registry. Home Assistant's
  `storage_dashboard_changed` calls `frontend.async_remove_panel` before the
  config it then deletes fires the event, so a url_path with no panel behind it
  is a dashboard that is gone. `panel_policy.deleted_dashboard_resource_id()`
  is that decision, next to the other pure panel decisions and unit tested
  offline; the listener is the adapter around it.

  Three cases keep every row rather than guess: no `url_path` (the default
  dashboard's own config — its panel never leaves), a url_path still in the
  registry (a save), and an unreadable registry. The last is the one worth
  naming: `panels` is read off `hass.data`, where empty means "could not read
  it" rather than "Home Assistant has no panels", and reading a deletion out of
  that would erase every dashboard's Permissions on an ordinary save. It is
  logged as a warning rather than passed over, because it should not happen.

  A fourth case is the listener's own: **nothing is deleted unless Home
  Assistant is running.** `lovelace` is deliberately not a dependency of this
  integration — the Panel Gate has to be installed before anything can ask for
  a panel list (ADR-0011) — so during startup the registry holds Home
  Assistant's built-in panels and not yet every dashboard. Non-empty, and
  incomplete: a dashboard whose panel has not been registered yet would read
  as one that had been deleted, and a user would silently lose access to a
  dashboard that is still there. Deletions are something a person does to a
  running instance, so that is the only state this acts in.

  A stale row is milder than a resurrected sidebar entry — the Panel Gate
  decides from the store, so a row for a panel that does not exist grants
  nothing. It matters when a later dashboard is created at the same
  `url_path`: the old row comes back to life and grants the new dashboard to
  whoever held the old one.

### Verified

Measured on 192.168.2.6, HA 2026.7.2, by `tests/verify_issue_8.py`, which
creates a dashboard, saves a config onto it, grants a level on it, deletes it
and asks the store:

|                                   | v2.0.13 | v2.0.14 |
|-----------------------------------|---------|---------|
| payload on a save                 | `{url_path}` | `{url_path}` |
| payload on a delete               | `{url_path}` | `{url_path}` |
| a delete carries `action`         | no      | no      |
| panel gone when the event is read | yes     | yes     |
| level held after an ordinary save | 1       | 1       |
| level held after the delete       | 1       | 0       |

The first live reproduction of #8, which the ticket says it never had — and the
same run is the evidence for the signal the fix reads instead. The save row is
the regression this fix could have introduced and did not: a save and a delete
arrive as the same payload, so a rule that reads one as the other would take a
Permission away from a dashboard that is still there.

## v2.0.13 — 2026-08-28

Issue #20 calls this the v3.0.0 change. The deploy verification below says it
is not one: **nothing a user sees changes in this release.** The behaviour #20
predicted as its breaking change had already shipped in v2.0.11, with the Panel
Gate, and was measured on the instance before this deploy as well as after. So
2.0.13 is not a compromise on a major bump — it is the right number, and the
measurement is why.

### Removed

- **The frontend Filters are gone.** Issue #20, and the release the whole of
  #16 was for. 2,463 lines across six modules, plus the two
  `add_extra_js_url()` registrations that put two of them on every Home
  Assistant page:

  | file | lines |
  |---|---|
  | `frontend/ha_sidebar_filter.js` | 976 |
  | `frontend/ha_lovelace_filter.js` | 405 |
  | `frontend/ha_access_denied.js` | 405 |
  | `frontend/permission_policy.js` | 376 |
  | `frontend/filter_lifecycle.js` | 211 |
  | `frontend/shadow_dom.js` | 90 |

  With the Panel Gate deciding, `hass.panels` arrives already correct and there
  is nothing left to filter. **This integration now injects no code that hides
  anything on a page, because there is nothing on the page to hide.**

  What stays in `frontend/`: the two panels and `lit.js`, which they import and
  nothing else. And `sidebar-title.js`, which translates two sidebar titles —
  with its anchor awareness dropped, because there are no anchors any more.

- **The loading overlay went with them.** It existed to cover a page for the
  window between load and the Filters deciding. There is no such window: the
  decision was made before the panel map left Home Assistant.

### Changed — nothing, as it turns out

Issue #20 expected one visible change: that a non-admin typing the URL of a
denied panel would stop getting the Access Denied page and start getting Home
Assistant's own `notfound`.

**That change had already happened, in v2.0.11.** Measured on 192.168.2.6
before this deploy, with all three Filters still on disk and still loaded by
the page: a non-admin opening `/climate` landed on `/notfound/0`, and no
`ha-access-denied` element was anywhere in the page. The Panel Gate takes the
panel out of the map, so Home Assistant's router reaches `notfound` before the
Access Denied Filter has a denied panel to recognise. The Filter had been
unreachable for two releases, which is a sharper way of saying what #16 said.

What Home Assistant shows there is better than the ticket assumed. It is not a
bare "page not found": it is HA's own no-access screen — "無法存取 / 沒有存取此
頁面的權限", "You do not have permission to view this page" — with a button to
the user's profile settings. The message #20 was willing to lose was already
being provided by Home Assistant.

So a denied panel is absent rather than hidden — no sidebar row, no route,
nothing in `hass.panels` to be un-hidden by a later write — and that has been
true since v2.0.11. This release removes the code that was no longer doing it.

### Deploy verification

Deployed to 192.168.2.6 (HA 2026.7.2) by replacing the integration directory
outright rather than copying over it, because a deleted module left on disk is
still served. Measured either side with the new `tests/verify_issue_20.py`, and
the panel map measured again with `tests/verify_issue_17.py`.

|                              | v2.0.12 | v2.0.13 |
|------------------------------|---------|---------|
| six deleted modules, served  | 200 ×6  | **404 ×6** |
| four kept modules, served    | 200 ×4  | 200 ×4  |
| assets pulled on every page  | 6       | **1** (`sidebar-title.js`) |
| admin `hass.panels`          | 37      | 37      |
| admin sidebar rows drawn     | 29      | 29      |
| non-admin `hass.panels`      | 4       | 4       |
| non-admin sidebar rows drawn | 3       | 3       |
| `ha-access-denied` on page   | absent  | absent  |
| loading overlay on page      | absent  | absent  |
| console errors, either identity | 0    | 0       |

Both panels still render, and `sidebar-title.js` still does its one job: the
non-admin's session is `zh-Hant` and the Control Panel row reads 控制面板,
checked by codepoint rather than by eye. The non-admin has no
`ha_permission_manager` key at all, so the loop that used to skip an anchored
panel now skips a panel that is simply not there — which is the path the
rewrite left in place.

**The administrator's panel count needs a caveat, and it is the same one
v2.0.11 recorded.** The first capture after the restart read 32, not 37. The
five missing were `5c53de3b_esphome`, `77b2833f_pgadmin4`, `a0d7b954_ssh`,
`core_configurator` and `core_matter_server` — those five exactly, the
Supervisor's add-on ingress panels, which it re-registers a few minutes after
Home Assistant starts. Rather than assume that again, this run watched for
them: all five returned at t+200s, and the table above is the settled capture.
A verification taken too early would have reported this release deleting five
of an administrator's panels.

### Fixed, by deletion

Issues #6 and #11 describe code this release deletes, and go with it. Both were
some version of "this time the JavaScript did not run correctly" — the failure
class #16 named and the Panel Gate ends.

**#6 was measured, not just deleted.** Its two mechanisms were about the routing
anchor going stale on *client-side* navigation, which a full page load cannot
show. So the anchor's own scenario was driven on v2.0.13: as the non-admin,
from a permitted panel, four client-side navigations into denied panels
(`/climate`, `/config`, `/home`, `/ha_permission_manager`) using Home
Assistant's own `pushState` + `location-changed`. Every one landed on
`/notfound/0`, and `back()` left the router working. There is no anchor to go
stale, and the `url_path` crash class the anchor existed to prevent could not be
reached.

Home Assistant does log two errors of its own during those transitions —
`Cannot read properties of null (reading '_panel_custom')` and a 404. They are
not ours: an **administrator**, whom the Panel Gate never touches, produces the
same pair navigating to a route that does not exist. Two
`_layoutElement.setConfig is not a function` errors on the non-admin path are
unattributed — settling them means rolling the instance back to v2.0.12 and
re-measuring, which has not been done.

**#12 set its own closing condition, and it was met by measurement.** It asked
for "a fresh measurement in the shape of `tests/verify_issue_9.py`: break the
frontend on purpose and show that a non-admin's panel list does not change".
`tests/verify_issue_12.py` does that, four ways, at the network edge:

| the frontend is | non-admin panels | denied panel |
|---|---|---|
| served normally | 4 | `notfound` |
| `sidebar-title.js` unparseable | 4 | `notfound` |
| `sidebar-title.js` 404 | 4 | `notfound` |
| every request to our mount aborted | 4 | `notfound` |

Not one panel moved, and an administrator held 37 throughout. The recorded
figures for the same class of break were **5 working and 28 broken**, on v2.0.3
and on v2.0.4. There is no longer a number to move: the browser is not deciding.

**#11 closes with a residue worth naming.** It named the DOM walks in
`ha_sidebar_filter.js` and `ha_access_denied.js`, and both files are gone. But
`shadow_dom.js` — the search ADR-0005 points at as the one sanctioned way —
went with them, and `sidebar-title.js` still spells out a two-step walk
(`home-assistant` → `shadowRoot` → `home-assistant-main`). The rule now has no
helper and one remaining violator. The severity is not #11's: a Home Assistant
rename costs an untranslated sidebar title, not an unfiltered page.

### Docs

- `CONTEXT.md` loses **Filter**, **Access Denied page**, **Loading overlay** and
  **Baseline**. All four describe code that no longer exists, and the glossary
  describes the code as it is. The Panel Gate keeps "sidebar filter" in its
  _Avoid_ list, which is the point of an _Avoid_ list.

- ADR-0005, ADR-0007, ADR-0008 and ADR-0009 are dated records of Filters that
  now exist only in git history. Their supersession notices said "live until
  #20 lands" and now say what happened. ADR-0009 is the addition: the loading
  overlay was a Filter's, and ADR-0011's supersession list had not named it.
  ADR-0006 stays live at its narrower scope — two panels and `lit.js` are still
  a graph one version bump has to move at once.

- ADR-0010 and ADR-0011 are live, and each carried one sentence this release
  falsified: that the two Filters are what listens on an administrator's page,
  and that the Filters still ship. Both get a dated **Update, v2.0.13** note at
  the top rather than an edited body, because an ADR is a record of what was
  believed when it was written. ADR-0011's note records the wrinkle in its own
  prediction: #18 and #20 did *not* ship together, and v2.0.11–v2.0.12 ran a
  Gate underneath Filters with nothing left to do.

- `docs/services-guide.md` said the two Filters listen for
  `permission_manager_updated` and re-apply themselves. Nothing listens now;
  the entry says so, and points at `panels_updated` for what reaches a live
  page.

- `frontend/ha_permission_manager.js` loses `accessDenied`,
  `accessDeniedMessage` and `returnHome` in all three languages — the Access
  Denied page's vocabulary, with no caller since its page was deleted.

### Tests

- **New invariant, in `tests/frontend_assets.test.mjs`:** the only asset
  injected into every page is `sidebar-title.js`. An asset injected on every
  page decides something in the browser, and nothing about access is decided
  there any more — so a second registration is a Filter coming back, whatever
  it is called. This is the check that the deletion holds, so it is written to
  be hard to walk around: it reads every Python module in the package rather
  than `__init__.py` alone, and a call whose argument is not a string literal
  fails it rather than being skipped. Both evasions were tried against it.

- **`tests/frontend_assets.test.mjs` was already the check that the deletion was
  complete**: it fails on any frontend module neither registered nor imported.
  It passes, so nothing was left orphaned.

- Six suites deleted, because what they tested does not exist:
  `filter_lifecycle`, `permission_policy`, `shadow_dom`, `routing_anchor`,
  `loading_overlay` and `console_vocabulary`. The last of these pinned the word
  "overlay" to the Loading overlay (#22) and said in its own comment that it was
  the thing to delete if the glossary ever gave the word back. It has.

- `tests/test_permission_store.py` no longer asks whether a Filter reads the
  Announcement's payload; it asks the stronger question the code now allows —
  whether any frontend module subscribes to the Announcement at all. None does.
  A live page learns of a Permission change from the Panels broadcast, which has
  no payload to read (ADR-0010).

- Five live-instance verification scripts deleted — `verify_issue_5`, `_6`,
  `_9`, `_10` and `_15` — each of which existed to point an instrument at a
  Filter. Their recorded runs stay in `tests/screenshots/` and `tests/reports/`
  as the measurements they were.

- **New: `tests/verify_issue_20.py`.** The offline suites cannot see an
  instance, and a partial deploy leaves a deleted module on disk where it is
  still served and still runs. So this asks the instance directly: what status
  does each deleted module answer, what does a page actually pull out of our
  mount, is anyone's sidebar different, and is the Access Denied page really
  gone. It reads `hass.panels` for the sidebar rather than hunting for whichever
  element Home Assistant draws rows with, and records the drawn rows beside it
  as corroboration.

- `tests/verify_issue_17.py` survives, reading each identity's sidebar straight
  off `panel_ids` instead of shelling out to the shipped `filterPanels()`.
  Nothing is computed there on purpose: what the browser receives is what it
  draws. A `--compare` across the v2.0.13 boundary therefore holds a computed
  sidebar against a delivered one, which is exactly the claim this release
  makes — they are the same set.

## v2.0.12 — 2026-08-28

### Added

- **A Permission change now reaches the user it is about, without a reload.**
  Issue #19. `_async_write()` — the one place this integration writes the
  Permission store — fires `panels_updated` as well as the store's own
  announcement. With the Panel Gate deciding, re-running `get_panels` is the
  whole of what a live page has to do about a Permission change.

  It has to be this event and not the other one. Home Assistant refuses a
  non-administrator's `subscribe_events` for `permission_manager_updated`
  (`unauthorized`, issue #13), and a revocation is *about* a
  non-administrator — so on its own the announcement never reaches the one
  person whose access just changed. `panels_updated` is in the WebSocket API's
  `SUBSCRIBE_ALLOWLIST` and does reach them.

  Fired at the write path rather than relayed off `permission_manager_updated`,
  which is #19's own requirement: relaying would put the new transport on top of
  a mechanism that had already been found skipping two of the five write paths
  (#14), and those two were the revocations.

- **Debounced at 1.0 s, leading edge first.** The write that starts a burst
  reaches an open page at once; everything in the following second collapses
  into one more broadcast. Measured on the instance at 2 broadcasts for 6
  back-to-back writes, at 0.02 s and 1.02 s.

  The number is the one `async_save_permissions()` gives
  `Store.async_delay_save`, because #19 asked the two to match — but **they are
  not causally linked**, and the ADR now says so rather than implying a race
  that does not exist. The Gate answers from the in-memory map, which
  `_async_write` has already mutated before it broadcasts; `async_delay_save`
  delays only the disk write, which nothing reads until a restart. The test
  holding the two values equal is a tripwire, not an invariant.

  `bulk_set_permissions` was already one write rather than one per row
  (ADR-0010), so the burst this is actually for is the one #19 does not name:
  several service calls in quick succession, and the registry listeners, which
  reach the store once per deleted area or label.

### Changed

- **Every write makes both the Announcement and the Panels broadcast**,
  including one that changed nothing, and
  including a write to an area or a label that no panel depends on. A decision
  in front of an announcement is how two write paths came to be silent (#14),
  and the debounce already bounds what firing unconditionally costs.

- **`panels_updated` is a global broadcast, and ADR-0011 now says so.** One
  user's Permission change makes every connected client re-run `get_panels`,
  not only the user it concerns. Home Assistant's event bus cannot address one
  connection. At household scale that is a handful of small round trips; it is
  written down because it does not look like this from the call site.

- Unloading the integration drops any broadcast still waiting on the debounce,
  before the Panel Gate's own restore fires one immediately.

### Tests

- Five cases in `tests/test_panel_gate.py` for the wiring: a write goes through
  a debouncer rather than straight to the bus, the whole integration shares one,
  the cooldown matches the store's batching, the leading edge is immediate, and
  unload shuts it down. Home Assistant's `Debouncer` is stubbed, not
  reimplemented — a reimplemented timer would only prove itself right.

- One more source-text invariant in `tests/test_permission_store.py`: the second
  announcement is made from `_async_write` and from nowhere else, for the same
  reason the first one is.

- `tests/verify_issue_19.py` measures what the stub deliberately does not: that
  a non-admin may subscribe at all, that four of the five write paths each reach
  a non-admin's own live connection, and that a burst of separate writes
  collapses into fewer broadcasts than writes — bounded from both sides, since
  a debouncer that dropped the trailing broadcast would lose the *last* write of
  a burst, and the last write is as likely as not a revocation.

  The four are `set_permission` (as a grant and as a revoke), a burst,
  `bulk_set_permissions` called with the row already at the value it is being
  set to — which also measures ADR-0010's rule that a write changing nothing
  still announces — and `remove_resource_permissions` reached the way it is
  reached in anger, through an **area deletion** with no service handler in
  front of it. The script creates and deletes its own area.

  `remove_user_permissions` and `reset_all_permissions` are deliberately not
  run: both erase rows, and putting them back would rewrite the store and cost
  the fingerprint every run of this suite has kept. `verify_issue_14.py` already
  measures all five paths reaching `_async_write`, and both events are made from
  that one function.

### Not in this release

- The frontend Filters are still shipped and still running. That is #20, and it
  ships alongside #18 and this — a version with both layers would let a Filter
  read a backend-filtered map as its unfiltered Baseline.

## v2.0.11 — 2026-08-28

### Added

- **The Panel Gate: a panel a user may not see never reaches their browser.**
  Every panel decision this integration made happened in the browser, after
  Home Assistant had already handed the user the full panel map. That is why a
  Filter that does not run is a non-admin with 28 panels and a page that looks
  entirely normal (#12), and it is the shared root of #6, #7, #8 and #11.

  `panel_gate.py` takes over `get_panels` — the one place a panel map leaves
  Home Assistant — swaps `connection.send_message` for the duration of one
  call, lets Home Assistant compute its own answer, and deletes from the result
  the panels the asking user has no View permission for. A denied panel is
  **absent**, not hidden: no route survives for a bookmark or a `navigate()` to
  reach. Nothing here copies Home Assistant's own filtering, so a change to
  `to_response()` cannot silently make us wrong, and nothing here decides which
  panels a user may see — that is `panel_policy.visible_panel_ids()`, the same
  function `get_panel_permissions` reports from, so the decision and the report
  cannot drift.

  **An administrator is never filtered.** Not one key, and their connection is
  not watched at all. That is what keeps the Permission Manager panel reachable
  when everything else here has failed.

  The Gate installs in `async_setup`, before the store is read and before any
  panel is registered, and fires `panels_updated` once installed so a browser
  that reconnected during startup asks again — the window `85d4977` caught in
  the act. It installs again from `async_setup_entry`, because a disable/enable
  cycle never comes back through `async_setup`.

  ADR-0011 is the decision record, including the section on why
  `panels_updated` and `permission_manager_updated` are not redundant: Home
  Assistant refuses a non-administrator's subscription to the second one (#13),
  so the first is the only channel that reaches the user a revocation is about.

- **When the Gate is running and cannot answer, it closes.** A
  non-administrator then receives `notfound` and `profile` and nothing else,
  built from the panel registry rather than from a literal. Five ways in: the
  response is not a result we recognise, Home Assistant's handler sent nothing,
  it raised, deciding raised — each an error in the log and a persistent
  notification — and the Permission store not being loaded yet, which is
  expected once per start, warns rather than notifies, and closes itself when
  the store arrives.

- **Not being in control is an error and a notification, not a debug line.** If
  there is no `get_panels` handler, or the registered one does not belong to
  `homeassistant.components.frontend` because somebody else got there first,
  the Gate declines to install and says so. An instance with no Gate looks
  entirely normal to everybody except the user who is supposed to be
  restricted.

- **`notfound` is checked at install time**, which closes #7's "nothing
  checks". `ROUTER_FALLBACK_PANELS` keeps it without a Permission because Home
  Assistant's default-panel lookup falls through to it; the frontend could only
  assume the panel exists and the backend can look. A missing one is reported
  and does **not** stop the Gate installing — refusing would lift every
  restriction on the instance to protect one router fallback.

  The check is asked at install time and, if the panel registry was not
  populated yet, again once the Permission store loads. Installing is
  idempotent, so without the second ask a cold start where the Gate goes in
  first would leave #7 closed by a line that never ran.

### Changed

- **Unloading the integration hands `get_panels` back**, and fires
  `panels_updated` so every browser gets Home Assistant's own answer
  immediately. So **disabling this integration lifts every restriction**, with
  no restart. That is deliberate, it is how an administrator recovers an
  instance they have locked themselves out of, and it is now in the README
  rather than only in the code. A reload is unload plus setup, so there is a
  millisecond window with the Gate off; accepted, and recorded in ADR-0011.

- **`panels_updated` is spelt once**, in `panel_gate.py`, which owns it;
  `__init__.py` imports it. `tests/test_permission_store.py` now names every
  `async_fire` in the integration rather than counting them, so a module that
  starts firing something shows up whatever it fires.

- **ADR-0005, ADR-0007 and ADR-0008 are marked superseded by ADR-0011.** All
  three are about the internals of Filters that #20 deletes. They stay in
  place: until #20 lands the Filters still ship and those documents still
  describe them. **ADR-0006 stays live**, with its scope narrowed to the two
  panels that still import `lit.js`.

- `persistent_notification` joins the manifest dependencies. The Gate reports
  through it.

### Tests

- `tests/test_panel_gate.py`, offline and in CI: 31 cases over installing,
  filtering, closing and handing back, with Home Assistant stubbed rather than
  installed. Six of them are source-text invariants over `__init__.py`, because
  *where* the Gate is installed from is the whole of its startup guarantee and
  none of that can be run offline.

- `tests/verify_issue_16.py` is the live instrument: an administrator's and a
  non-administrator's `get_panels`, then a grant and a revoke observed on one
  non-admin connection that stays open, then a disable/enable cycle. It writes,
  so it reads the Permission level and the config entry state first and puts
  both back, and reports whether the restore succeeded. The `panels_updated`
  half of the grant and the revoke belongs to #19 and is measured but not
  counted until `--expect-push`.

### Not in this release

- The frontend Filters are still shipped and still running. Deleting them is
  #20, and it ships alongside this — a version with both layers would let a
  Filter read a backend-filtered map as its unfiltered baseline, which is
  ADR-0007's contamination from a source the `FILTERED` mark cannot see.

- `panels_updated` is not yet fired when a Permission is written, so a grant or
  a revoke still reaches a live page only when it asks again. That is #19.

## v2.0.10 — 2026-08-27

### Changed

- **One function now says which panels a user may receive.**
  `panel_policy.py` opens by claiming that every decision about which panels
  the Permission Manager offers, reports, or honours lives there, so there is
  exactly one answer to each question. The Panel Gate (#16) is about to ask one
  of those questions in a second place, and the spike of it already answered
  differently: a non-admin came back with five panels where the report said
  four. The extra one was the stub `lovelace` that `is_unroutable_panel()`
  exists for — the Permission store still holds `panel_lovelace: 1` for that
  user from before discovery stopped offering it, `ws_get_panel_permissions`
  drops it deliberately, and the Gate's own rule did not. Measured on
  192.168.2.6, HA 2026.7.2.

  `visible_panel_ids(panel_ids, panels, user_permissions, is_admin)` is now
  that one answer, as a set. An administrator receives everything; `profile`
  and `notfound` survive without a Permission level; a level above Closed on a
  routable panel grants it; a panel Home Assistant never routes to is refused
  whatever the store holds. The answer is always a subset of what the caller
  offered, so the Gate can hand it the panels Home Assistant computed for that
  user and get back no more than those.

  `ALWAYS_VISIBLE_PANELS` and `ROUTER_FALLBACK_PANELS` join it as the Python
  counterparts of the constants in `frontend/permission_policy.js`, which is
  where those two panels were spelt out until now. Two layers that disagreed
  about which panels need no Permission level would deny in one place what
  they allow in the other, and nothing makes Python and JavaScript agree at
  runtime — so `tests/permission_policy.test.mjs` reads both files and fails if
  the lists ever part company.

- **`get_panel_permissions` reports what that function decides**, so the report
  and the Gate's decision cannot say different things about the same user. Its
  answer used to be assembled here from the same rules written out a second
  time, including a special case that handed an administrator level 1 on the
  Permission Manager panel by name.

  The payload changes shape without changing meaning. A panel the user may
  receive is reported at View and a panel they may not is absent, where Closed
  rows used to be reported alongside; `profile` and `notfound` are now named;
  an administrator's report is every registered panel rather than their stored
  rows. No Filter reads any of that differently — `isPermitted()` has always
  meant a level above Closed, the same two panels have always been exempt from
  it, and the Filters skip themselves entirely for an administrator. So no
  sidebar gains or loses a row and no page that was reachable stops being
  reachable, which is what lets this land ahead of the Gate itself.

  Two edges of the old shape do go, and both are narrower than they sound.
  What is reported is now decided over every panel Home Assistant has
  registered rather than over the store's rows, so a level left behind on a
  panel that no longer exists is no longer reported as View — a URL naming one
  used to be allowed by `checkCurrentPanelAccess`, and Home Assistant's own
  router was already rewriting it. And `profile` and `notfound`, now that they
  are named, are eligible destinations for `resolveRedirectTarget` — reachable
  only where `hass.defaultPanel` or the stored `defaultPanel` names one of
  them, and `profile` is a page that user may always open anyway.

  The Permission store is untouched, as before: a level on a panel that is
  refused today stays where it is and comes back to life if the panel ever
  becomes real.

  `get_all_permissions` still answers its own question — what the store holds
  for this user, across all three kinds of Resource — and still makes the one
  exclusion that would otherwise have the two endpoints disagree about whether
  a panel is permitted. Its comment claimed to make "the same exclusion
  get_panel_permissions makes", which stopped being true here; it now says
  which question each endpoint answers and where they are allowed to differ.

### Added

- Ten tests in `tests/test_panel_policy.py` over the new function, offline and
  with no Home Assistant, starting with the case that made it necessary: the
  store row present and the stub panel still refused. They also pin the parts
  that are easy to get right once and lose later — that a Permission level is
  read off the prefixed Resource id and not a bare panel id, that nothing comes
  back that was not offered, and that a non-admin given View on every panel the
  Permission Manager panel offers receives exactly those, plus their own
  account page.

  The suite now loads `panel_policy` through a stand-in package rather than off
  a flat `sys.path`, so the module can read its constants from the package's
  `const.py` — both files are free of Home Assistant, and the package's
  `__init__.py`, which is not, still never runs.

- Three tests in `tests/permission_policy.test.mjs` that read `panel_policy.py`
  as text and hold its two exempt-panel lists to what the JavaScript exports,
  in the idiom `tests/console_vocabulary.test.mjs` and
  `tests/frontend_assets.test.mjs` already use. The third exists because a
  regex that matched a renamed constant and returned nothing would otherwise
  pass the first two against an empty list.

### Fixed

- **`websocket_api.py` kept a second copy of `PERM_CLOSED` and `PERM_VIEW`**,
  four lines below the import of the same two names from `const.py` and
  silently shadowing it. Both spellings said 0 and 1, so nothing behaved
  differently, but a file whose subject is one answer to each question had two
  answers to this one. The local copies are gone.

## v2.0.9 — 2026-08-27

### Fixed

- **Taking a Permission away told no live page about it.** Five services write
  the Permission store; three fired `permission_manager_updated` and two did
  not, and the two silent ones were the revocations —
  `remove_user_permissions` and `remove_resource_permissions`. Both wrote the
  store and returned. So did the registry listeners that call the same two
  helpers when a user, an area, a label or a dashboard is deleted. Reported as
  issue #14, measured on 192.168.2.6 (HA 2026.7.2): both services answered 200
  and delivered zero events.

  Both now announce, and so does every other write path, because there is only
  one of them left. `_async_write()` in `__init__.py` is the single place this
  integration writes the store: it applies the change, saves it, and fires the
  event. `bulk_set_permissions` and `reset_all_permissions` used to reach into
  `hass.data` from their service handlers and fire for themselves — they now go
  through helpers alongside the other three, which is what makes "a write path
  cannot be added without an announcement" a property of the code rather than
  of whoever writes the next one.

  The guards that skipped the save when nothing changed are gone with them. An
  announcement means "re-read the store", not "something changed", and every
  consumer re-fetches and compares — so a spurious one costs a round trip and
  no re-render, while a missing one is this bug. ADR-0010 has the trade.

  Two things about the impact, since issue #14 states it more strongly than the
  code supports. The Permission Manager panel does **not** listen for this
  event — it subscribes to nothing, and has no removal control; the two remove
  services are reachable from Developer Tools and the REST API. What listens on
  an administrator's page is the two Filters, so what the fix buys today is
  their own sidebar and dashboard re-filtering after a revocation instead of
  waiting for a reload. And it stays bounded by #13 until #13 is fixed: Home
  Assistant refuses a non-admin's subscription to this event, so no non-admin
  page receives the announcement however reliably it is fired.

### Changed

- **`docs/services-guide.md`'s Events table said the removals fired the event**
  — "(fired by underlying function)", of a function that did not — under a
  heading reading "All write operations fire". The design this was built from,
  `docs/plans/2026-05-15-permission-services-design.md`, specifies the event
  under all five services too. Both documents have been right about this since
  2026-05-15 and the code has not; the table now carries the settled shape of
  each announcement and says what it is for.

### Added

- **`permission_store.py`**, holding every write to the Permission store as a
  pure function over the map — no Home Assistant, in the idiom
  `panel_policy.py` established. Each returns the announcement it owes, so a
  write that says nothing about itself does not type as a write.

- **The announcement payload is settled, and it means nothing.** Issue #14
  noticed the shapes differed per site (`{user_id, resource_id, level}` against
  `{action, count}`). They are now uniform — every announcement carries an
  `action` naming one of the five write paths, plus the ids and a `count` of
  what was touched — and uniformly diagnostic. Both Filters ignore the payload
  and re-fetch, which is the behaviour ADR-0010 records as the contract; a test
  holds them to not reading `event.data`, so the payload cannot quietly become
  one.

- `tests/test_permission_store.py`, offline and in CI: what each of the five
  writes does to the store, what each announces, and three source-text
  invariants — the event name is spelt once, it is fired from exactly one
  place, and `async_save_permissions` is called from `__init__.py` alone. That
  last one is the tell for this whole class of defect: a module that persists
  the store made a change of its own, and therefore has an announcement to
  forget.

- `tests/verify_issue_14.py`, the issue's own instrument made repeatable, and
  its records in `tests/screenshots/issue-14/`. Measured on 192.168.2.6
  (HA 2026.7.2), on v2.0.8 and then on v2.0.9, then on v2.0.8 again after a
  rollback so all seven cases were measured on both:

  | Write path | v2.0.8 | v2.0.9 |
  | --- | --- | --- |
  | `set_permission` | 1 | 1 |
  | `bulk_set_permissions` | 1 | 1 |
  | `remove_resource_permissions` | **0** | 1 |
  | `remove_user_permissions` | **0** | 1 |
  | `remove_user_permissions`, on a user holding nothing | **0** | 1 |
  | `reset_all_permissions` | 1 | 1 |
  | an area deletion, through the registry listener | **0** | 1 |

  Every case answered HTTP 200 on both versions, which is the shape of the
  defect: the write succeeded and said nothing. The last row is not in the
  issue and is the one to care most about — deleting an area in the Home
  Assistant UI revoked every Permission level on it, with no service handler
  and nobody watching a page. `reset_all_permissions` was called, which #14
  declined to do; the script reads the store first and restores it, and the
  instance's `.storage/ha_permission_manager` came back byte-identical, same
  sha256, on both runs.

- ADR-0010, recording the single write path, why an unconditional announcement
  is the cheaper way to be wrong, the measurement above, and what is left open
  — including that every row of it was read as an administrator, because Home
  Assistant refuses a non-admin the subscription (#13).

  It also surfaces a conflict rather than overriding it quietly: issue #19 sets
  out, for ADR-0009 to carry, that `permission_manager_updated` is
  "fine-grained, carries user/resource/level, for the Permission Manager
  panel". Neither half holds — the panel does not subscribe, and `bulk_set` and
  `reset_all` never carried those fields. The rest of #19 stands; its argument
  for firing `panels_updated` at the write paths is about reliability, not
  about this payload.

## v2.0.8 — 2026-08-27

### Fixed

- **A console warning called the Access Denied page an overlay.** When
  `ha_lovelace_filter.js` decides a dashboard is denied but cannot find the
  element holding it, it says so on the console and names what is still
  covering the content. It named the "Access Denied overlay" — a layer that
  does not exist. `ha_access_denied.js` renders a panel element with its own
  header and a sticky toolbar; the only overlay on these pages is the Loading
  overlay, which `CONTEXT.md` took the word for in `8de9ea0`. So the sentence
  used the forbidden spelling *and* pointed at the wrong layer, to a reader
  who is there because the Filter has already failed once. Reported as issue
  #22.

  The whole sentence was rewritten, not just the two words. `DASHBOARD_ROOTS`
  is interpolated into it and holds one element name today, so the old
  "no `<a>`, `<b>` **was** found … taught the new **one**" only read while the
  list stayed at one. It is now "no `<a>` or `<b>` **is** on the page … until
  this Filter is taught **them**, the Access Denied page is the only layer
  covering this content", which reads at either length.

  The comment above `showNoAccessMessage()` made the same mistake about the
  same layer and has been corrected with it.

  The message stays untranslated, unlike every string this integration puts on
  a user's screen — those come from the `I18N` maps in `ha_access_denied.js`
  and `ha_permission_manager.js`, not from `translations/`, which holds the
  config flow and the entity states. This one is addressed to whoever is
  repairing the Filter and names elements Home Assistant chose.

### Added

- **`CONTEXT.md` now defines the Access Denied page**, the layer the corrected
  sentence names. The Loading overlay entry already said what it is not; this
  says what it is, and takes "Access Denied overlay" as its own _Avoid_.

- `tests/console_vocabulary.test.mjs` holds the glossary over the prose the
  frontend ships: no module may write "Access Denied overlay" in a string or a
  comment, the unreachable-dashboard warning has to name the Access Denied
  page, and its clause has to read whether `DASHBOARD_ROOTS` holds one element
  name or three. A fourth test fails if `CONTEXT.md` ever gives the word back,
  so the other three cannot outlive their reason. `docs/adr/` is deliberately
  out of scope, on issue #22's own reasoning: an ADR is a dated record of what
  was believed when it was written, so ADR-0005 and ADR-0006 keep their
  wording.

## v2.0.7 — 2026-08-26

### Fixed

- **The loading overlay could strand an administrator on every page, with no
  timeout.** `ha_sidebar_filter.js` puts an opaque, full-viewport,
  click-swallowing overlay up synchronously above its own imports, and the only
  code that takes it down is at the end of `init()` — past both dynamic imports,
  a permissions fetch, a filter application and five subscriptions. Anything
  that throws on that path left the overlay up for the life of the page.
  Because it goes up before anyone knows who the user is, that covered
  administrators too, including on the Permission Manager panel — the one screen
  that could fix whatever caused it. Recovery was a hard reload with a cleared
  cache, or SSH. Shipped in v2.0.4 as a side effect of moving the overlay above
  the import while fixing #9.

  An administrator's release now lives in the same synchronous block as the
  overlay: a 100 ms poll for `hass.user`, which the Home Assistant frontend
  populates whether or not this integration's modules ever evaluate. It depends
  on nothing below the imports, and it cannot be missing when the overlay is
  present. An administrator is handed the untouched baseline by
  `applySidebarFilter()` anyway, so there is nothing for them to wait for.
  Reported as issue #15.

  The watch has no deadline — one would be racing a slow-but-healthy load and
  would strand the administrator it exists to free — but after 30 seconds with
  no `hass.user` it says so on the console, once, and keeps watching.

  **A non-admin is left exactly as they are.** What the overlay should do for
  them when the Filter never reports is issue #12's question, and answering it
  here by accident is how the current behaviour arrived.

### Added

- `docs/adr/0009` records why the release sits above the imports rather than
  anywhere more convenient, why the CSS deadman issue #15 also offers was
  rejected — the timeout it needs is longer than the slowest healthy load, and
  what it would then do to a non-admin is #12's decision — and why the removal
  is outright rather than faded.

- `tests/verify_issue_15.py` breaks `permission_policy.js` at the network edge —
  once so the import rejects, once so it throws later, the way v2.0.4 was
  measured — and loads the Permission Manager panel as the administrator.
  Measured on 192.168.2.6 (HA 2026.7.2): on v2.0.6 the overlay is still up after
  40 seconds and a real click aimed at Settings is swallowed; on v2.0.7 it is
  lifted in 121 ms and 204 ms and the click lands on `/config/dashboard`. The
  non-admin is covered on both releases with the click swallowed on both, which
  is the point. Read-only — the Permission store is byte-identical before and
  after.

- `tests/loading_overlay.test.mjs` slices the overlay block out of the shipped
  file and evaluates it against a fake document, because that region cannot be
  imported: it is the top of a module whose next statement is a top-level
  `await import()`. Source-text invariants in the idiom of
  `tests/frontend_assets.test.mjs` hold the two placement rules — all of it
  above the first `await import(`, and no call to `removeLoadingOverlay()`.

## v2.0.6 — 2026-08-26

### Fixed

- **The routing anchor's hiding was undone on the same page load that applied
  it.** `filterPanels()` keeps the panel Home Assistant is routing to in
  `hass.panels` as a hidden anchor, and the hiding is that the anchor has no
  title — `PanelInfo` carries no field for hiding a panel, and the sidebar drops
  one whose title is missing. Two other places in this integration write titles
  onto panels by id, and the ids they name are this repo's own two panels:
  `updateSidebarTitleViaHass()`, called by `init()` immediately after the
  filtering, and `frontend/sidebar-title.js`, on a timer. So a non-admin with
  Control Panel Closed, loading `/ha-control-panel` with nowhere permitted to be
  sent, got a clickable sidebar entry for a panel they were denied, underneath
  the Access Denied Filter. `permission_policy.js` now marks an anchor and both
  writers ask before they write. Reported as issue #6, Mechanism A.

- **The anchor named the panel the document loaded with, and was never
  recomputed.** The navigation hooks re-checked access after a client-side route
  change but did not re-filter, so after any navigation the anchor still named
  the panel the page had loaded with and the newly routed denied panel was the
  one missing from `hass.panels` — the missing-route condition the anchor exists
  to prevent, reachable by the back button, an in-card link or Home Assistant's
  own `navigate()`. A route change now recomputes the map against the URL as it
  then is. Issue #6, Mechanism B.

  **This repairs the route rather than getting there first.** The hooks report a
  navigation that has already happened — the `pushState` wrapper calls Home
  Assistant's own `pushState` before scheduling the report, and `popstate` fires
  after the URL has changed — so Home Assistant still routes against the stale
  map and the anchor goes back a settle delay and one round trip later. What
  changes is that the map is wrong for a few hundred milliseconds instead of
  until the next full page load. `docs/adr/0008` records what closing that
  window would take and why it is not this change.

- **A route change costs one permission round trip, not two.** Recomputing the
  map and re-checking access each needed `get_panel_permissions`; one fetch now
  feeds both, on hooks that fire on every in-page link.

- **`updateSidebarTitleViaHass()` put an unmarked panel map on `hass`.** It
  assigned `hass` itself rather than going through `applyPanels()`, so the map
  it left there carried neither ADR-0007's mark nor the equality check. It now
  goes through `applyPanels()` like every other write.

- **`sidebar-title.js` stripped the mark that says a panel map is filtered.** It
  replaces `hass.panels` with an `Object.assign` copy, because `ha-sidebar`
  memoises on the identity of that map, and `Object.assign` copies own
  enumerable properties while ADR-0007's mark is deliberately neither enumerable
  nor a string key. The sidebar filter was therefore free to re-read its
  unfiltered baseline out of a map it had produced itself — ADR-0007's
  contamination, reintroduced from a file that decision does not cover. Not part
  of issue #6; found and fixed in the block this change was already rewriting.

### Added

- `docs/adr/0008` records why "this panel is hidden" gets one owner, why the
  mark is a non-enumerable `Symbol.for` key rather than an exported identity
  (`sidebar-title.js` is a classic script and cannot import an ES module), and
  why recomputing the map from the navigation hooks does not reintroduce the
  mid-route rebuild issue #4 was about. It also names what it does not answer:
  `sidebar-title.js` duplicates the sidebar filter's own title code and should
  probably not exist, and ADR-0005's second case is worth re-measuring now that
  the obstacle hiding it is gone.

- `tests/routing_anchor.test.mjs` holds the wiring as source-text invariants,
  since reaching it needs a browser: every title writer asks `isAnchoredPanel()`,
  `sidebar-title.js` spells the symbol the way the policy does, the string
  appears in exactly two files, the navigation hooks reach
  `applySidebarFilter()`, a route change costs one fetch, and nothing outside
  `applyPanels()` puts a panel map on `hass`. Each was checked by breaking it.
  The mark itself is a pure-function concern and is tested as one in
  `tests/permission_policy.test.mjs`.

### Verified

Deployed to 192.168.2.6 (HA 2026.7.2), restarted, and driven as the non-admin
with the Control Panel Closed and no permitted redirect destination — the
scenario issue #6 describes. `tests/verify_issue_6.py` watches the anchor's
title over nine seconds rather than reading it once, because the defect is a
*later* write undoing an earlier one. Read-only: the permission store was
byte-identical before and after (`8c76507b…`), and the one Permission level the
run needed was set and restored through the service API.

- **Mechanism A reproduces on v2.0.5 and stops on v2.0.6.** On v2.0.5 the
  anchor's title is `"控制面板"` from +13 ms and stays that way. On v2.0.6 it is
  `null` across all 18 samples, with the anchor mark present throughout.

- **Mechanism A's reported impact does not reproduce, on this Home Assistant.**
  The issue predicts "a clickable sidebar entry for a panel they are denied".
  There is none, on either release — because `show_in_sidebar: false` hides the
  panel by itself. `tests/probe_show_in_sidebar.py` establishes that by flipping
  one field at a time on a permitted panel: the row goes when the field is set,
  comes back when it is restored, and goes again when the title is nulled
  instead. Issue #6's premise that "`PanelInfo` has no `show_in_sidebar` field"
  is wrong for HA 2026.7.2, so the anchor was hidden by one layer while the
  other was being undone.

- **Mechanism B is not fixed.** Navigating client-side from a denied
  `/ha-control-panel` to a denied `/config`, Home Assistant rewrites the URL to
  `/notfound/0` before the navigation hooks fire — so the recompute reads
  `notfound`, which is exempt, and anchors nothing. The route for `config` is
  absent on v2.0.6 exactly as on v2.0.5. What did change: the stale anchor for
  the panel the document loaded with is now dropped. `docs/adr/0008` records the
  measurement and what closing the window would take.

- **Console errors are unchanged at 1**, the v2.0.5+ baseline.

### Found while verifying, not fixed here

Measured while Home Assistant was still finishing its startup, the non-admin's
`hass.panels` held all **28** of the instance's panels instead of the filtered
4, with the full sidebar rendered. Home Assistant had replaced the map wholesale
and nothing put the filtering back. That is issue #12 — "the Filters fail open"
— caught in the act, it predates this change, and it is more serious than either
mechanism above.

## v2.0.5 — 2026-08-26

### Fixed

- **The sidebar filter registered everything a second time when it
  re-initialised.** Home Assistant replaces its `home-assistant` element on
  logout/login, the Filter watches for that and re-initialises, and
  re-initialisation added five WebSocket subscriptions, two DOM listeners and a
  wrapper around `history.pushState` on top of the ones the previous run had
  left in place — once per re-initialisation, for the life of the tab. There was
  no unsubscribe and no `removeEventListener` anywhere in the file. The
  subscriptions are now held and released before the next run subscribes, and
  the navigation hooks are installed once on `window`, `document` and `history`,
  none of which a re-initialisation replaces. Reported as issue #5, split out of
  #4.

- **Each re-initialisation made one navigation cost another permission round
  trip.** The `pushState` wrapper captured whatever `history.pushState` was at
  the time, which on the second run is the first wrapper, so the wrappers nested
  rather than replaced. After N re-initialisations a single client-side
  navigation scheduled N `checkCurrentPanelAccess()` calls, each with its own
  `get_panel_permissions` request. The hook is now installed once per document,
  however many times it is asked for.

- **A reset re-read the unfiltered baseline from the filtered map.**
  `resetState()` dropped the baseline and `storeOriginalPanels()` re-derived it
  from `hass.panels`, which by then is the map this integration produced. Every
  panel the user had no View level on was missing from the baseline for the rest
  of the session, so granting a Permission level afterwards could not bring the
  panel back without a full page reload. Maps this integration puts on `hass` are
  now marked, a baseline is never read from a marked one, and a reset asks for a
  fresh baseline rather than throwing away the one it has — so a dashboard added
  while the tab was logged out is still picked up.

### Added

- `frontend/filter_lifecycle.js` holds the three answers above, and
  `tests/filter_lifecycle.test.mjs` drives them: a fake `hass.connection` counts
  what stays live across a subscribe → release → subscribe cycle, a fake
  `history` counts how many wrappers one `pushState` runs, and the baseline
  rules are checked against a marked map. The mark is non-enumerable, because
  object spread copies enumerable symbol keys and an inherited mark would lock
  the baseline out for good.

- The sidebar filter's own wiring is held as source-text invariants in the same
  file, since reaching that code needs a browser: every `subscribeEvents` call
  is held, `resetState()` releases them, and the file hooks no navigation of its
  own. Each was checked by breaking it.

- `docs/adr/0007` records why the three registrations get three different
  answers, and why the other two Filters are left alone: `ha_lovelace_filter.js`
  never re-initialises, so it has nothing to accumulate on. It notes the other
  side of that coin as a separate, unmeasured question — after a logout it is
  still holding a subscription made on the closed connection, and it will not
  make another.

### Verified

Deployed to 192.168.2.6 (HA 2026.7.2), restarted, and driven as both identities.
`tests/verify_issue_5.py` wraps `hass.connection.subscribeEvents` before the
Filter runs, so it watches the Filter make its own subscriptions rather than
inferring them, and counts the 150 ms checks one `history.pushState` schedules.
Only the re-initialisation is simulated: a second `home-assistant` element
inserted ahead of the first, which is the condition the Filter's own
MutationObserver watches for. Read-only — the permission store was byte-identical
before and after.

- **The accumulation reproduces on v2.0.4 and stops on v2.0.5.** After one
  re-initialisation, v2.0.4 held **2 live subscriptions** each of
  `user_updated`, `homeassistant_auth_updated` and `lovelace_updated`, and one
  `pushState` cost **2** checks and 2 `get_panel_permissions` round trips.
  v2.0.5 holds **1 of each** and costs **1** check, with one `released`
  recorded per event type — the unsubscribe that never used to happen.

- **Four of the five subscriptions never worked for a non-admin.** Home
  Assistant refuses a non-admin's `subscribe_events` for `user_updated`,
  `homeassistant_auth_updated` and `permission_manager_updated`; only
  `lovelace_updated` and `core_config_updated` are accepted. Those rejections
  are the four `Unauthorized` console errors this instance shows on every
  non-admin page. Holding a subscription means catching them, so v2.0.5 drops
  that count from 4 to 1 — the one left belongs to the lovelace filter, which
  has no teardown. The dead subscriptions are a defect of their own and are not
  fixed here.

- **Revoking a Permission through a service fires no event.**
  `set_permission` and `bulk_set_permissions` both fire
  `permission_manager_updated`, but `remove_user_permissions` and
  `remove_resource_permissions` are silent — measured by listening on an admin
  page while calling each. Revocation is the direction where a live page
  matters most. Found while looking for a way to drive the subscriptions; not
  fixed here.


## v2.0.4 — 2026-08-25

### Fixed

- **The modules holding the Filters had no cache buster, and a stale copy
  failed open.** Every asset the integration registers carried
  `?v={PANEL_VERSION}`; every asset one of those then imported carried nothing.
  Six specifiers across five files reached `permission_policy.js`,
  `shadow_dom.js` and `lit.js` unversioned, and the frontend directory is served
  with no cache headers, so browsers cached them heuristically. A browser
  holding a stale — or, mid-upgrade, a missing — `permission_policy.js` while
  loading a fresh `ha_sidebar_filter.js?v=…` evaluates neither module. Both
  Filters live inside those modules, so nothing filters: a non-admin sees every
  panel in the sidebar and no Access Denied overlay. Each module now reads the
  version query off its own URL and carries it onto everything it pulls in, so
  one bump of `PANEL_VERSION` moves the whole graph at once. Reported as issue
  #9, found by a code review of `822b6ed..3e2e1d2`.

- **A Filter served without a version query said nothing about it.** The
  propagation above yields an empty query for a module loaded without one, and
  every specifier then reverts to exactly the unbusted form this release
  removes — silently, which is the property the issue is about. The two Filters
  now warn on the console in that case, following ADR-0005's rule that a Filter
  which cannot do its job says so. The panels stay silent on purpose: a panel
  that fails to load is a blank page somebody reports, an unfiltered sidebar is
  a page that looks entirely normal.

### Changed

- **`sidebar-title.js` and the Access Denied Filter are now cached like
  everything else.** `sidebar-title.js` was busted with a restart timestamp and
  `ha_access_denied.js` was fetched with `Date.now()`, so both were re-downloaded
  constantly and neither version query said anything about which release a
  browser was running. Neither was a fail-open risk — a query that always
  changes is always fresh — so this is a trade, not a fix: they move from "never
  cached" to "cached until the next release", in exchange for one rule with no
  exceptions left to check.

- `ha_sidebar_filter.js` raises its loading overlay above the import rather than
  below it. Its own comment says the overlay "must execute synchronously before
  any async work", and pulling in the policy module is now the first async work
  the file does.

- `docs/adr/0006` records the rule, what it costs, and where it can still fail
  quietly. Rejected: the issue's suggestion of registering `permission_policy.js`
  through `add_extra_js_url` as well — that serves it at a different URL from the
  one importers ask for, leaving the importers' copy exactly as unbusted as
  before. Also rejected, but on cost rather than correctness: cache headers that
  force revalidation, which would make the version query stop being load-bearing.

### Added

- `tests/frontend_assets.test.mjs` — the release check the issue asked for. It
  reads `__init__.py` and every `frontend/*.js` as text and fails on a
  registration that is not busted by `PANEL_VERSION` (including one written as a
  bare literal URL), a registration naming a file `frontend/` does not hold, a
  first-party specifier without the propagated buster, a module in `frontend/`
  that nothing reaches, and `manifest.json` and `const.py` disagreeing about the
  version.

- `.github/workflows/tests.yml` — the release step that check is attached to.
  Runs the offline suites on every push and pull request: `node --test
  tests/*.test.mjs` and `python -m pytest tests/test_panel_policy.py`. The
  live-instance suites are deliberately not in it; they need a Home Assistant to
  point at.

- `tests/verify_issue_9.py` — drives a real browser against a running instance
  and makes the version skew happen on purpose, by serving an older
  `permission_policy.js` at the unversioned URL a release asks for. Read-only;
  it never writes a Permission.

### Verified

Deployed to 192.168.2.6 (HA 2026.7.2), restarted, and driven as both identities.

- **The defect reproduces, which it never had before.** On v2.0.3, with one
  older `permission_policy.js` served at the unversioned URL, the non-admin's
  `hass.panels` went from 5 panels to 28. Twenty-three panels the Filter should
  have hidden were offered, no Access Denied overlay appeared, and the only
  trace was one console line. Silent, and open.
- **Every asset is served with no `Cache-Control` header at all** — only an
  `ETag`. What a browser keeps is entirely up to its own heuristics, so the
  version query was the only thing standing between a release and a stale
  module. That was argued from the code before; it is measured now.
- **On v2.0.4 the same stale copy is never fetched.** The Filters ask for
  `permission_policy.js?v=2.0.4`, so the copy sitting at the unversioned URL is
  a cache entry nothing consults. Panels back to 5, Access Denied present.
- **The three registered assets are injected as `?v=2.0.4`**, `sidebar-title.js`
  included, which is the timestamp change taking effect.
- **No regression.** `tests/verify_issue_10.py` reports the same behaviour as
  v2.0.3: the denied Dashboard hidden, exactly one message, no stuck overlay,
  zero console errors as admin. Both panels render after their `lit.js` import
  moved from static to dynamic, with no module or Lit errors.

### Still open

- **The Filters fail open.** Serving the same broken module at the URL v2.0.4
  *does* ask for still leaks the same 23 panels — measured, not argued. No cache
  buster can prevent that. The page is now covered while it happens, because a
  failed import leaves the loading overlay up at `opacity: 1`, so the failure is
  a page nobody can use rather than a page that looks normal. That is a side
  effect of moving the overlay, not a sentinel, and it is not fail-closed.
  Issue #9 raises the real question as a separate decision.

## v2.0.3 — 2026-08-25

### Fixed

- **The lovelace filter could never hide the default dashboard.** It walked a
  spelt-out path through Home Assistant's element hierarchy that ended at
  `ha-panel-lovelace`. On HA 2026.7.2 the default dashboard renders under
  `ha-panel-home`, and `partial-panel-resolver` has no shadow root at all, so
  the walk returned early — silently, without a log or a counter. It also only
  ran on `/` and `/lovelace*`, and the default dashboard is served at `/home`.
  Two hard-coded pieces of Home Assistant's vocabulary, each enough on its own
  to stop the Filter dead. The Filter now searches the shadow tree for the
  dashboard element instead of naming the way to it, and runs on every path.

- **A decision to hide that hid nothing said nothing.** Every `return` on the
  old traversal was silent, which is why this went unnoticed for a release.
  When the Permission store says hide and no dashboard element is found, the
  Filter now warns on the console, naming the path and what it looked for —
  once per path, and only after a grace period, so a dashboard that has not
  rendered yet is not reported as a missing one.

- **The "no access" message reached Home Assistant's own 404 page.** Running on
  every path took the lovelace filter to `notfound`, which is where Home
  Assistant lands a browser that asks for a panel this user's filtered
  `hass.panels` no longer holds. `isExemptPanel()` already says such a page
  carries no Permission; `shouldShowDashboard()` now agrees with it. Found by
  running the Filter against the live instance, not by reading it.

- **Two "no access" messages would have stacked.** Fixing the actuation above
  made the lovelace filter's centred message run on the default dashboard for
  the first time — on top of the Access Denied Filter, which already replaces
  the page. The message is now shown only where that overlay is absent, which
  is the case it exists for: a client-side navigation into a denied dashboard,
  where the overlay's check never re-runs.

### Changed

- The Filter hides the dashboard element itself rather than reaching inside it
  for `#view` and `.toolbar`. Those ids are Home Assistant's internals in
  exactly the way the traversal was.

- `docs/adr/0005` records the design call the issue asked for: both layers stay,
  because they cover different moments, but finding an element in Home
  Assistant's shadow tree is done one way, and a Filter that decides to act and
  then acts on nothing says so. The sidebar and Access Denied Filters still
  spell out walks of their own; those walks work on 2026.7.2 and converting
  them belongs with issue #6, which already owns those files.

- DOM mutations no longer run the filter directly; they schedule it, at most
  once every 150 ms. The search is cheaper than the walk was fragile, but a
  rendered dashboard mutates constantly.

- New `shadow_dom.js` holds the search, `permission_policy.js` gains
  `isDashboardPath`. Both are pure and unit tested offline:
  `node --test tests/shadow_dom.test.mjs` (12 tests) and
  `node --test tests/permission_policy.test.mjs` (38 tests, 9 new). The
  fixtures in the first are the two element hierarchies Home Assistant has
  actually shipped, so one traversal is shown to cover both.

- `tests/verify_issue_10.py` drives a real browser against a running instance,
  once per identity, and asks the page the questions this issue asks. It writes
  no Permission.

### Note on v2.0.2

`7600f14`'s commit message called the pre-2.0.2 blanking regression "observed
rather than argued" on 192.168.2.6. The decision half was measured and is
correct; the consequence half was not observable there, because the traversal
fixed above meant v2.0.1 would have left that dashboard visible too. The v2.0.2
fix stands and is unit tested — only the strength of that one live claim was
overstated.

## v2.0.2 — 2026-08-25

### Fixed

- **The permission matrix still offered the panel v2.0.1 stopped honouring.**
  v2.0.1 taught discovery and `get_panel_permissions` about panels Home
  Assistant registers but never routes to; the matrix built its own panel list
  and learned nothing. An administrator saw the stub `lovelace` toggle, granted
  View on it, and the level saved — then `get_panel_permissions` dropped it. A
  toggle that saves and does nothing is worse than the entry it replaced. The
  matrix now reads the same list everything else honours.

- **`get_all_permissions` and `get_panel_permissions` disagreed.** Only the
  latter dropped unroutable panels, so the two endpoints reported different
  levels for the same stored row. Both now make the same exclusion. The
  Permission store is still left untouched either way.

- **Granting `panel_home` left the dashboard blank.** The lovelace filter looked
  for a permission key equal to or containing `lovelace`, then fell through to
  its fail-secure default. So the migration this changelog documents — grant
  `panel_home` for the default dashboard — hid the very dashboard it granted.
  A dashboard is now governed by the Permission on the panel Home Assistant is
  routing to, resolved the same way the sidebar filter resolves it. This also
  fixes dashboards added by hand: `/dashboard-kitchen` is governed by
  `panel_dashboard-kitchen`, where before no grant could ever reveal it.

### Changed

- The panel decisions shared by discovery and the WebSocket API move into
  `panel_policy.py`, which imports nothing from Home Assistant and is unit
  tested offline: `python -m pytest tests/test_panel_policy.py`. Its frontend
  counterpart `permission_policy.js` gains `shouldShowDashboard`, covered by
  `node --test tests/permission_policy.test.mjs`. Building the panel list in
  two places is what let the matrix drift from what the integration honours;
  there is now one answer to each question.

## v2.0.1 — 2026-08-25

### Fixed

- **A Closed panel could leave the page navigating forever.** v2.0.0 stopped the
  redirect from a denied panel when the destination was denied too, but not when
  Home Assistant did not serve the destination at all. Home Assistant's own
  default dashboard is `home`, and it rewrites `/lovelace` to `/home` on
  instances with no legacy overview — so a user granted `panel_lovelace` was sent
  to `/lovelace`, rerouted to `/home`, denied there, and sent to `/lovelace`
  again: 85 `location.replace()` calls in 25 seconds on the reported instance.
  A redirect destination now has to be a panel Home Assistant actually serves,
  and the redirect is self-limiting — one browsing session issues at most one
  init-time redirect, handed back only once a page settles somewhere permitted.
  No arrangement of Permission levels or dashboard routing can loop.
- **The frontend threw `Cannot read properties of undefined (reading 'url_path')`
  repeatedly** while a non-admin sat on a Closed panel. Filtering the panel out of
  `hass.panels` left Home Assistant's router with no route for the current URL and
  nothing to resolve its default panel to. The panel being routed to now stays in
  the map as an anchor hidden from the sidebar, and Home Assistant's own
  `notfound` panel — which it never lists in the sidebar — is always kept so its
  default-panel lookup has somewhere to land. The Access Denied Filter still
  covers the anchored panel's content, and a user with every panel Closed still
  sees a sidebar with no panels in it.

- **Granting the `lovelace` panel grew a dead sidebar entry.** Home Assistant
  keeps a stub `lovelace` panel on any instance without a legacy overview
  dashboard, and opening it sends the browser straight to `/home`. Discovery
  offered it as a Resource anyway, so an admin who granted View on it gave the
  user a sidebar entry that only ever reached Access Denied. Discovery no longer
  offers a panel Home Assistant will not route to, and `get_panel_permissions`
  no longer reports one. The test is word-for-word Home Assistant's own
  (`component_name == "lovelace"` with no `config.mode`), so the two cannot
  drift. Grant `panel_home` for the default dashboard.

  A level set on such a panel before this release stays in the Permission store
  untouched — it is ignored, not deleted, so it comes back to life if the panel
  ever becomes real.

- **Home Assistant's router could throw `reading 'path'` during a redirect.**
  The Filters replaced `hass.panels` on every permission event, even when the
  result was identical, and a rebuild landing mid-navigation left the router
  reading `route.path` off undefined. The panel map is now replaced only when it
  actually changed.

### Added

- `frontend/permission_policy.js` — the panel-level Permission decisions as pure
  functions, unit tested in `tests/permission_policy.test.mjs`
  (`node --test tests/permission_policy.test.mjs`).

### Known trade-off

Keeping the Closed panel routable means Home Assistant now mounts it and the
Access Denied Filter covers it, where before it was never mounted at all. The
panel's markup is therefore present in the DOM behind the Filter. The Filters
have always been a way to hide what a user has no business seeing, not a
security boundary — Home Assistant's own auth and this integration's backend
are what actually enforce access — but the stable page costs this much.

## v2.0.0 — 2026-08-24

The three integrations in this repo are now one.

### Breaking

- **`ha_area_control` and `ha_label_control` no longer exist.** Both shipped panels
  that `ha_permission_manager`'s Control Panel already replaced. Remove them from
  `custom_components/` and delete their config entries.
- **The `/area-control` and `/label-control` panel URLs are gone.** Everything lives
  in Control Panel (`/ha-control-panel`), which has Areas and Labels as tabs.
  Bookmarks to the old URLs break; no redirect shim is registered.
- **HACS users must re-add this repository.** The domain is deliberately unchanged
  (`ha_permission_manager`), so if you keep `WOOWTECH/hacs-ha_permission_manager`
  as a custom repository HACS will go on serving you v1.0.3. Remove all three
  `WOOWTECH/hacs-*` custom repositories and add
  `WOOWTECH/Woow_ha_permission_control` instead.
- **Frontend assets moved off `/local/`.** They are served from
  `/ha_permission_manager_frontend/` now. This only matters if you referenced those
  URLs yourself.

### Unchanged on purpose

- The domain, the permission store at `.storage/ha_permission_manager`, the config
  entry, and all 14 services. Existing permissions survive the upgrade untouched.
- The WebSocket command names `area_control/*` and `label_control/*`, despite the
  domains being gone. Renaming them is a separate breaking change with its own
  deprecation window — see ADR-0004.

### Fixed

- **A user whose default panel was Closed was locked out of Home Assistant
  entirely.** The sidebar filter redirected away from a denied panel to
  `hass.defaultPanel` without checking whether that panel was permitted either;
  when it was not, the redirect bounced straight back and looped forever, leaving
  a blank page with no way to reach even the panels the user *did* have access
  to. The redirect now only fires when the destination is actually permitted and
  is not the page being left; otherwise the Access Denied page renders, with the
  sidebar intact.

### Changed

- Repo is laid out as a standard HACS integration: `custom_components/ha_permission_manager/`
  plus a root `hacs.json`. The dist-repo mirroring (`hacs-dist.json` and its workflow)
  is deleted — it only existed to satisfy HACS's one-integration-per-repo rule.
- `www/` renamed to `frontend/`; static files are mounted from the package directory
  rather than a hardcoded `config/custom_components/...` path, so the integration
  works wherever it is installed.
- Added `zh-Hans` translations.
- Removed permission levels 2 and 3 from the translations. Only Closed (0) and
  View (1) have ever existed in code.
- Removed the `WS_GET_*` constants, which named WebSocket commands that were never
  registered, and the `AREA_PANEL_*` / `LABEL_PANEL_*` constants.

### Upgrading

1. Delete the **Area Control** and **Label Control** integrations in
   Settings → Devices & Services.
2. Remove `custom_components/ha_area_control/` and `custom_components/ha_label_control/`.
3. Update **Permission Manager** to v2.0.0.
4. Restart Home Assistant. Your permissions are preserved.

## v1.0.3 / v1.0.4 / v2.0.1 — 2026-04

Last release of the three-integration layout. See git history.
