# Jule Settings Guide

Behaviour settings live in `settings_config` (a `SettingsInfo`): when a popup shows (trigger,
targeting, schedule, frequency), how it is embedded (`sign_up_config`), what happens in Iterable
on submit, page logic, languages, landing page addresses and the email deliverability check. Field names and types are in
the schema parts `jule://docs/schema/settings_config` and `jule://docs/schema/sign_up_config` (or
`whoami` with `doc: "document-schema"`, `section: "settings_config"` / `"sign_up_config"`); this guide explains the semantics the widget and Jule
actually apply. Display-related `sign_up_config` fields are in `jule://docs/project-style`.

Unknown keys in `settings_config` are dropped on save, and
`settings_config.iterable_integration.api_key` is always stripped (the workspace connection holds
the key). Saving merges `settings_config` key by key over the stored one (top-level keys you send
replace the stored value; keys you omit stay).

## Triggers: `trigger_id` versus `trigger_*` fields

A popup's trigger is a **workspace trigger** referenced by the top-level `trigger_id` (null for
none). The document's own `trigger_type`, `trigger_delay`, `trigger_scroll_depth`,
`trigger_desktop_enabled`, `trigger_mobile_enabled`, `trigger_manual_condition`,
`targeting_conditions`, `schedule_config` and `display_frequency` are what the widget reads —
but when `trigger_id` is set Jule **overwrites all of them** from the trigger every time
the widget payload is built. So: attach a trigger with `trigger_id` (tools: `list_triggers`,
`save_trigger`; the editor's Settings tab has the picker) and leave the `trigger_*` fields alone,
or leave `trigger_id` null and write the fields directly. `trigger_id` must belong to the
project's workspace.

Trigger types (`trigger_type`): `immediate` (the widget's default when nothing is set) and
`delay` (both open as soon as the targeting conditions pass; add a `time_on_page` condition to
wait, because the widget ignores `trigger_delay`), `scroll` (at `trigger_scroll_depth` percent),
`exit_intent` (mouse leaves the viewport, or a tab or app switch on a phone; the editor locks the
device to desktop), `manual` (opened by `Jule.show()` in the host page or by
`trigger_manual_condition`, JavaScript run on the page that either returns true or calls
`Jule.show()` itself; the editor excludes time-on-page and scroll-depth conditions for it),
`engagement` (editor label "Conditional Behavior": show when the targeting conditions pass,
including the behavioural ones). The workspace trigger form offers Conditional Behavior, Exit
Intent and Manual (JavaScript API); `delay` and `scroll` are stored variants of Conditional
Behavior. `trigger_desktop_enabled` / `trigger_mobile_enabled` are stored but ignored by the
widget; gate by device with a `device_type` targeting condition.

Inline popups (`sign_up_config.display_mode: "inline"`) ignore delay/scroll/exit triggers and
evaluate only the static targeting conditions; in bubble/teaser mode without a `trigger_type`
the teaser click is the trigger.

## Targeting conditions (`targeting_conditions`)

```json
{
  "topLevelOperator": "AND",
  "rules": [
    {
      "operator": "AND",
      "conditions": [
        {
          "type": "device_type",
          "operator": "equals",
          "value": "desktop",
          "enabled": true
        },
        {
          "type": "country",
          "operator": "any_of",
          "value": ["US", "CA"],
          "enabled": true,
          "logicOperator": "and"
        }
      ]
    }
  ],
  "display_until": { "enabled": true, "events": ["form_submit"] }
}
```

- `rules[]` are groups; `topLevelOperator` (`AND` | `OR`) combines groups, `rules[].operator`
  combines the conditions of a group, and each condition after the first may carry
  `logicOperator` (`and` | `or`, plus `and_not` | `or_not` in the type) describing how it chains to
  the previous one in the editor's diagram. `arrows` (`[{ fromIndex, toIndex }]`, indexes into
  the group's `conditions`) are the editor's canvas connectors — layout only; omit them and the
  editor draws the chain from `logicOperator`. `enabled: false` switches a condition off without
  deleting it.
- Condition types, editor label, operators and value format:

| `type`                                | Editor label                      | Operators                                               | `value`                                               |
| ------------------------------------- | --------------------------------- | ------------------------------------------------------- | ----------------------------------------------------- |
| `device_type`                         | Device Type                       | `equals`, `not_equals`, `any_of`                        | `phone` \| `tablet` \| `desktop` (array for `any_of`) |
| `country`                             | Country                           | `equals`, `not_equals`, `any_of`                        | ISO 3166-1 alpha-2 code(s) (`"US"`)                   |
| `time_on_page`                        | Total seconds on page             | `greater_than`, `less_than`                             | seconds                                               |
| `past_visits`                         | Past Visits                       | `greater_than`, `less_than`, `equals`                   | number of visits                                      |
| `referring_url`                       | Website URL                       | `equals`, `contains`, `not_contains`                    | string                                                |
| `first_time_visitor`                  | First Time Visitor                | `equals`                                                | `"true"` \| `"false"`                                 |
| `pages_visited`                       | (not in the editor list)          | —                                                       | number                                                |
| `cookie_value`, `local_storage_value` | Cookie Value, Local Storage Value | `equals`, `contains`                                    | `"name=value"` style string as the editor writes it   |
| `scroll_depth`                        | Scroll Depth                      | `greater_than`, `less_than`, `equals`                   | percent                                               |
| `exit_intent`                         | (behavioural)                     | —                                                       | —                                                     |
| `iterable_list_membership`            | Iterable List                     | `any_of` (show to members), `none_of` (exclude members) | Iterable list ids as numbers (`[123]`)                |
| `iterable_user_exists`                | Existing Iterable User            | `equals`                                                | `"true"` \| `"false"`                                 |

- `time_on_page`, `scroll_depth` and `exit_intent` are **behavioural**: evaluated while the page is
  used; inline popups disable them. The two `iterable_*` types are evaluated **server-side**
  (`POST /projects/:id/audience/evaluate`) with the workspace's Iterable key and need an active
  Iterable connection; the list ids must exist (`jule://workspaces/{id}/integrations` → `lists`).
  They only see a visitor Jule recognized: one who submitted a Jule form that sends to Iterable,
  came from a signed email link (`?email=…&hash=…`, needs the HMAC secret in Settings → Integrations), or is
  using the dashboard preview. A page that only sets `JULE_USER_DATA`, a plain `?email=` link or a
  user id is not enough. Everyone else gets the no-identity default: `any_of` and
  `iterable_user_exists = true` hide the widget, `none_of` and `iterable_user_exists = false` show it.
  When Iterable cannot be read at that moment the check fails open: the widget shows, whatever the
  rule says. `check_iterable_setup` (area `targeting`) confirms the lists exist and are static.
- `display_until`: keep showing the widget until one of the named widget events (`form_submit`,
  `close`, …) has happened for the visitor.

## Schedule (`schedule_config`)

`enabled`, `start_date` / `end_date` (`YYYY-MM-DD`), `start_time` / `end_time` (`HH:mm`, apply on
the first/last day), `active_start_time` / `active_end_time` (daily window), `active_days`
(0 = Sunday … 6 = Saturday), `timezone` (IANA name; the editor lists
`Intl.supportedValuesOf('timeZone')`). Outside the schedule the popup does not show.

## Display frequency (`display_frequency`)

`type`: `until_completed` (default — show until the visitor submits), `once`, `always`, `multiple`
(up to `max_displays`), `once_per_session`, `cooldown` (again after `cooldown_days`). Editor labels:
Once, Always, Multiple times, Once per session, Once every N days. On a successful submit the
widget marks the popup completed for `until_completed` and `once`, and records a display for every
type. Preference centers ignore frequency.

## Show again after close (`follow_up`)

Off unless `enabled` is `true`. When the visitor closes the popup, it shows once more in the same
visit: when they are past half the page, or on desktop when they start to leave, whichever comes
first. After that it stays closed for the rest of the visit, so a visitor gets at most two automatic
shows per visit, and never after a submit. Without it, `until_completed` brings the popup back on
every page load until the visitor submits. `cooldown_seconds` (default 30, 0 to 1800) is how long
after the close the second show can start. `moments` limits what can bring it back: `["scroll"]`
only past half the page, `["exit"]` only when a desktop visitor starts to leave (phone visitors then
never get the second show); absent or empty means both. It has no effect when the display frequency allows only
one show: `once`, `once_per_session`, `cooldown` of more than 0 days, or `multiple` with
`max_displays` below 2. To test it, give two versions the same content and different `follow_up`,
then compare sign-ups per visitor. Editor label: Show Again After Close.

## Sign-up config (`sign_up_config`) — behaviour half

`display_mode` and the teaser/bubble/banner looks are described in the project style guide. The
behaviour fields: `success_behavior` (`message` | `redirect` | `hide`; editor: Show Message,
Redirect, Hide Form) with `success_message` and `success_redirect_url` — these are the **legacy**
post-submit path, used only when the page has no `success_message` item; `i18n[locale]` overrides
`bubble_text` and `success_message`. Every popup created in the editor has a `sign_up_config`
(`{ "display_mode": "popup" }` at minimum); its presence is what makes the widget reveal
`success_message` items after submit, so always include it in a popup document.

## Page logic (`logic_rules`, `logic_fallback`, `logic_fallback_scores`, `logic_positions`)

Rules branch the visitor when they leave a page with a forward action. All maps are keyed by
**page id** (real UUIDs — placeholders are not remapped, so add logic in a second save).

```json
{
  "logic_rules": {
    "<page-id>": [
      {
        "id": "r1",
        "conditions": [
          { "field": "plan", "operator": "equals", "value": "pro" }
        ],
        "destination": { "type": "page", "pageId": "<pro-page-id>" },
        "score": 5
      }
    ]
  },
  "logic_fallback": { "<page-id>": { "type": "submit" } },
  "logic_fallback_scores": { "<page-id>": 0 }
}
```

- Evaluation order on Next: the **first rule whose conditions all hold** (AND) wins → else the
  page's `logic_fallback` → else the next page in order → else `submit`. A rule pointing at a
  deleted page falls through to `submit`. A matched rule overrides the clicked button's own
  destination; a button's terminal action (redirect, target page, close) overrides only the
  fallback. A Submit button routed by a rule to a terminal page or a URL still submits
  (`submit_and_page` / `submit_and_redirect`).
- `conditions[].field` is an input or rating `fieldName`, or `__score__` (running total of the
  `score` values of matched rules and taken fallbacks, one contribution per page; shown in text
  with `{% __score__ %}`). Only fields on
  the current or earlier pages can be used.
- `operator`: `equals`, `not_equals` (numeric when both sides parse as numbers, else string),
  `contains`, `not_contains` (substring, case-insensitive; array membership for multi-value
  answers), `greater_than`, `less_than`, `greater_or_equal`, `less_or_equal` (numeric only),
  `any_of`, `none_of` (`value` is an array), `is_empty`, `is_not_empty` (no `value`). The editor
  offers per field kind: text → equals/not_equals/contains/not_contains/is_empty/is_not_empty;
  number and rating → comparisons; choice (radio, dropdown, single-select) →
  equals/not_equals/is_empty/is_not_empty; multiselect → contains/not_contains/is_empty/is_not_empty
  (a `contains` value is one option `value`); checkbox → equals/not_equals against `"true"`; date and
  time → comparisons (lexical `YYYY-MM-DD` / `HH:mm`).
- `destination.type`: `page` (+ `pageId`), `submit`, `close`, `redirect` (+ `url`),
  `submit_and_page` (+ `pageId`), `submit_and_redirect` (+ `url`).
- `logic_positions` (`{ "<page-id>": { x, y } }`, px on the Logic canvas) are optional. The
  dashboard's Logic canvas lays every page and terminal out by itself (top to bottom, branches
  side by side: 280×120 page cards, 180×64 terminals, 100px between ranks, 80px between
  siblings) and only uses `logic_positions` for nodes the user dragged, so **omit the map**: a
  document without it opens as a clean diagram, and "Reset layout" in the dashboard clears it.
  Send positions only to pin a page where the user placed it.

### Designing logic: branching, quizzes, scores

- **Rule order matters.** Rules of a page are tried top to bottom and the first full match wins,
  so put the specific rule (`plan equals "enterprise"`) before the broad one (`plan is_not_empty`).
  Every rule of one page is keyed by that page's id; a rule can read any field answered on the
  current page or an earlier one — never a later one.
- **Branching.** One question page whose `single-select` input, `rating` or `choice-group` has
  `submitOnSelect: true` (so the tap advances) or a `next` button (a `radio` needs the button), then one rule per option (`equals` the option `value`,
  not its label) with `destination.type: "page"`, and a `logic_fallback` for the options no rule
  names. Give branch pages their own `next` / `submit` buttons; a page reached by a rule is
  otherwise linear from there (the next page in order) unless it has rules of its own.
- **Quiz with a score.** Each answer page carries rules whose only job is `score`: one rule per
  correct or weighted answer (`conditions: [{ field: "q1", operator: "equals", value: "b" }]`,
  `score: 10`, `destination` = the next question page), plus `logic_fallback` to the same next
  page with `logic_fallback_scores[pageId]: 0` for a wrong answer. The result page(s) branch on
  `__score__`: on the **last question page** write rules ordered high to low (`__score__`
  `greater_or_equal` 20 → "Expert" page, `greater_or_equal` 10 → "Intermediate" page) and a
  `logic_fallback` to the "Beginner" page. Show the total in a `text` item with `{% __score__ %}`
  (`{{…}}` reads the Iterable profile, not the quiz). Result
  pages end with `close` or `redirect` (an exit, not a dead end) or a `submit` button when the
  answers should be recorded; with a submit earlier in the flow the result page just shows.
  Send the score to Iterable with `page_iterable_fields[resultPageId]` (`source: { type: "score" }`).
- **Fallbacks.** A page with rules always needs `logic_fallback` when some answer matches no rule;
  without it the widget goes to the next page in order, which is right for a linear quiz and
  wrong for a branch whose "other" path should submit or close. `validate_project_document` warns
  about pages with no way forward; it cannot know which branch you meant, so check every rule's
  `pageId` against the ids `get_project` returns (a rule to a missing page silently submits).
- **Two saves.** Placeholder page ids are not remapped inside `logic_rules`, `logic_fallback`,
  `logic_fallback_scores` or `page_iterable_*`: save the pages first, read the real ids, then save
  again with the logic.

## Pages behind an access code (`open_without_code`)

A page with an `accessCode` rule on a `password` input closes every page after it, in page order,
until the visitor types a right code. Opening a closed page by any route (`go_to_page`, its own
address, Back or Forward, a countdown, a logic rule) shows the first access code page not passed
yet. With several access code pages, each one before a page counts. The 404 page is never closed.
A passed code is remembered for the browser tab. Two settings open a page without the code:

- **The page, by any route:** `"open_without_code": { "<page-id>": true }`. The map works on every
  project type; leave a page out to keep it closed. A placeholder page id you give a new page in
  the same save works as the key. `patch_project` replaces the whole map, so send every page that
  stays open.
- **One button:** `openWithoutCode: true` on a `go_to_page` button opens its target for that click.

Each opens only that page: the pages after it stay closed, and submitting from it does not ask for
the code. An access code field hidden on the visitor's device, or inside a choice option, closes
nothing. Validate and save warn about an entry or a button that opens nothing new, and refuse an
access code page whose only way on is a countdown to a closed page. Pressing `go_to_page` on the
access code page itself checks the code first. This is not a
security lock: the closed pages are already loaded in the browser.

## Languages (`localeConfig`)

The full guide — which fields of every item type are translated, how the visitor's language is
chosen, RTL, what happens when a translation is missing, and the completeness warnings — is
`jule://docs/languages`. In short:
`{ "defaultLocale": "en", "enabledLocales": ["en", "de", "ar"], "directions": { "ar": "rtl" } }`.
The base strings stay in the plain fields; translations go into the `i18n` maps of items
(`config.i18n[locale][field]`, `style_info.i18n[locale]`), `style_config.i18n[locale]` (header/footer
HTML, SEO strings, button labels) and `sign_up_config.i18n[locale]` (`bubble_text`,
`teaser_after_signup_text`, `success_message`). The widget picks the visitor's locale from the enabled list and falls back to
the base string per field, so partial translations are safe. Coupon nested texts (screens, wheel
labels) are translated too. The editor's language list has 31 curated codes (`en`, `es`, `fr`, `de`,
`it`, `pt`, `pt-BR`, `nl`, `sv`, `no`, `da`, `fi`, `pl`, `cs`, `ro`, `el`, `tr`, `ru`, `uk`,
`ja`, `ko`, `zh`, `zh-TW`, `th`, `vi`, `id`, `hi`, `ar`, `he`, `fa`, `ur`); `ar`, `he`, `fa`,
`ur` are RTL.

## Iterable on submit (`iterable_integration`)

Per-project behaviour; the workspace holds the API key. `actions` (`subscribe`, `track_event`,
`update_profile`; `action` is the legacy single value) decides what runs on submit:

- `subscribe`: `list_ids` (numbers; `list_id` is legacy), `unsubscribe_list_ids`,
  `subscribe_channel_ids`, `unsubscribed_channel_ids`, `subscribed_message_type_ids`,
  `unsubscribed_message_type_ids`. The lists and message types are added to the ones the person
  already has. Checkbox inputs add their own `iterable*Ids` when checked, on a preference center only:
  a pop-up or landing page ignores them.
- `track_event`: `event_name`, `track_event_mappings` (`{ survey_field: <fieldName or item id>,
iterable_field, survey_field_name, enabled, actions?, group? }`), `track_event_custom_fields`
  (`{ key, value }`; the value is sent exactly as written, `{{…}}` is not filled in),
  `track_event_groups` (editor labels). A journey email reads the event as `{{project}}` and
  `{{fields.<iterable_field>}}`.
- `update_profile`: `update_profile_mappings`, `update_profile_custom_fields`,
  `update_profile_groups`. `iterable_integration.field_mappings`, `.action`, `.enabled`,
  `.send_on_complete` and `.send_on_question` are legacy and not read (a mapping's own `enabled` is).
- **Which Iterable field names exist.** `jule://workspaces/{id}/integrations` → `iterable.fields`
  lists the workspace's user-profile fields with their Iterable types (`string`, `long`, `date`,
  `boolean`, …) — the same list the dashboard's mapping dropdown shows. Write `iterable_field`
  from that list: `email` and `phoneNumber` are Iterable's reserved profile fields (a phone input
  must map to `phoneNumber` or SMS can never reach the visitor), `userId` identifies by id; any
  other name creates a custom field on first write. A `date` field wants a date-time input with
  `timeValueFormat: "offset"` or `"utc"`. Put related fields in a `group` (`group: "address"`)
  to nest them (`address.city`).
- **Which event names exist.** `event_name` (and `page_iterable_actions[pageId].eventName`) should
  be a custom event of the workspace: `jule://workspaces/{id}/events` lists them with their
  descriptions. A name that is not listed is created for you on save when you hold the
  permission the dashboard's Events page needs (the save result names what it created); without
  it the save keeps the name and warns, and the dashboard's Events page shows the gap.
- **Hosted unsubscribe.** The workspace-level one-click-unsubscribe setting (what the "unsubscribe"
  link in an Iterable email does: `campaign_channel`, `global_email` or `specific_channels` with
  channel ids) is read-only in `jule://workspaces/{id}/integrations` → `iterable.settings`; it is
  changed in the dashboard (Settings → Integrations → Iterable). The per-project
  `one_click_unsubscribe_behavior` below overrides it for that preference center.
- Timing: the actions run when the visitor submits; fields and events per page go through
  `page_iterable_actions`.
- With Iterable's own tools in the same conversation, jule://docs/with-iterable says what to set up
  on Iterable's side, and `get_project` returns the `iterable` contract (events, lists, message types,
  mapped fields with their Iterable types).
- Preference center: `preference_center_enabled` loads the visitor's subscriptions and writes them
  back; `channels` (`{ id, name, channelType? }`) and `message_types`
  (`{ id, name, subscriptionPolicy? }`) mirror the live Iterable data for rendering. **What a
  toggle shows on arrival** follows the message type's `subscriptionPolicy`: `OptIn` and
  `DoubleOptIn` types start unchecked unless the visitor is explicitly subscribed; every other
  policy (`OptOut`, or none) starts checked unless the visitor is explicitly unsubscribed, which is
  Iterable's own default. Copy `subscriptionPolicy` from the integrations resource so the page
  shows the real state, and never set `defaultValue` on a channel toggle.
- Visitor identity on a hosted page: the URL carries `?email=` (or `?userId=`) **and** `?hash=`, an
  HMAC of that email or userId signed with the workspace's Iterable HMAC signing secret (Settings →
  Integrations → Iterable; an Iterable template computes it with `{{hmacSHA256 email}}`). Without a
  valid hash the page refuses to load or save the preferences — always: `use_token_validation`
  changes nothing, and a host page that only sets `window.JULE_USER_DATA` is not enough. That secret
  is what the "HMAC signing secret is missing" warning is about; `token_secret` is write-only and
  configured in the dashboard. The URL to paste into Iterable is in `jule://workspaces/{id}/integrations`
  → `hosted_unsubscribe`.
  `one_click_unsubscribe_behavior` (`campaign_channel` | `global_email` | `specific_channels` +
  `channel_ids`) overrides the workspace one-click setting for this page only.
- SMS double opt-in: `sms_double_opt_in_message_type_ids` names the SMS message types that need the
  visitor's own confirmation. When a submission carries a phone number and an email or userId,
  Jule asks Iterable to start its SMS double opt-in for those types instead of subscribing them
  outright (once per phone number per workspace per day); `sms_double_opt_in_brand_name` is the
  brand named in the confirmation text. With only double-opt-in types configured, the ordinary
  subscribe step is skipped.

### SMS confirmation (`sms_confirmation_mode`, `sms_reveal_window_seconds`)

`sms_confirmation_mode` decides what happens after a visitor enters a phone number on a pop-up or a
landing page (a preference center with a channels group ignores it):

- `none` (default): the offer is shown right after the form is sent; the number is not checked.
- `double_opt_in` ("Reply by text"): Iterable texts the visitor "Reply Y" for the message types in
  `sms_double_opt_in_message_type_ids`, and the form's coupon code is issued only once they reply.
  A visitor already subscribed to one of those types gets the code at once.
- `otp` ("Enter a code"): Jule texts the visitor a one-time code, the form asks for it, and the
  offer (or the "you're subscribed" state) appears as soon as the right code is typed; the visitor
  is then subscribed to the message types in `sms_double_opt_in_message_type_ids`. Enter a code
  needs Phone verification set up in the workspace settings (Settings → Integrations → Iterable);
  publishing is refused without it. The code screen is the project's SMS Code page: the page holding
  the `sms-code` item, kept last in `pages`, with one `sms_resend` button (`label`; `cooldownLabel`
  while a new code cannot be sent, `{{seconds}}` counting down) and one `sms_edit_number` button.
  The boxes take `boxWidth`, `boxHeight`, `boxGap`, `boxRadius`, `boxBorderWidth`, `boxBorderColor`,
  `boxBackground`, `boxActiveColor` and `errorColor`; `{{phone}}` in its text is the number typed. A
  Next or Submit button there checks the code, Previous goes back to the form. The dashboard adds
  the page when the mode is turned on and keeps it when the mode is turned off. Without that page the built-in screen shows, worded by `style_config.sms_code_*`;
  `sms_code_wrong_text`, `sms_code_expired_text` and `sms_code_too_many_text` word the errors either way.

On a form without a coupon, `sms_confirmed_page_id` (the id of one of this project's pages) opens that
page once the number is confirmed, in place of the "you're subscribed" message; unset keeps the message.

With `double_opt_in` the pop-up or landing page shows a waiting screen ("Check your texts") in place of the form's
own ending until the reply arrives, then carries on with that ending (the coupon page shows the
code). That screen is the project's SMS Waiting page: the page holding the text item marked
`smsStatus` (its `content` is the waiting text under three waiting dots), kept last, with one
`sms_edit_number` button. The status text switches to `sms_after_wait_text`, `sms_subscribed_text`
or `sms_no_code_text` as the step moves on; once confirmed or failed the page shows only it. The
dashboard adds the page when the mode is turned on. Without it the built-in screen shows, worded by
`style_config.sms_waiting_*` and the others listed in the project-style guide.
On a pop-up, once confirmed, the teaser's code state (`sign_up_config.teaser_after_signup_*`) keeps the code in
a corner of every page for up to a day (a landing page has no teaser and shows the code on the page), also for visitors who closed the pop-up or the tab. It does
not need `teaser_enabled`. Without a coupon it is off unless turned on, and then says the visitor is
subscribed. `teaser_after_signup_enabled` (unset = on with a coupon, off without),
`teaser_after_signup_text` (translatable; `{{coupon_code}}`, `{{discount}}`, `{{expires_in}}` with a
coupon, empty without one; default "You're subscribed ✓" without one; unknown tags are dropped), `teaser_after_signup_tap` `copy` (a second tap
opens the coupon page) or `open` (the coupon page); without a coupon a tap does nothing; `teaser_after_signup_ttl` `dismiss` or
`24h` (never past 24 hours). Its look is its own, never the pop-up teaser's:
`teaser_after_signup_position` (corners and top/bottom centre, default bottom-right),
`teaser_after_signup_bg_color`, `teaser_after_signup_text_color`, `teaser_after_signup_font_size`,
`teaser_after_signup_font_weight`, `teaser_after_signup_font_family` with
`teaser_after_signup_font_url`, `teaser_after_signup_letter_spacing`,
`teaser_after_signup_line_height`, `teaser_after_signup_text_align`, `teaser_after_signup_bg_image_url`,
`teaser_after_signup_width` (px; unset = Auto: hugs the text plus padding, never wider than the screen),
`teaser_after_signup_height` (unset = Auto, same as width), corners `teaser_after_signup_radius_top_left`,
`teaser_after_signup_radius_top_right`, `teaser_after_signup_radius_bottom_right`,
`teaser_after_signup_radius_bottom_left` (30), edges `teaser_after_signup_margin_top`,
`teaser_after_signup_margin_right`, `teaser_after_signup_margin_bottom`,
`teaser_after_signup_margin_left` (24), inner spacing `teaser_after_signup_padding_top`,
`teaser_after_signup_padding_bottom` (14), `teaser_after_signup_padding_right`,
`teaser_after_signup_padding_left` (20) and `teaser_after_signup_show_close_button` (true). Plain coupon pop-ups (no SMS mode) use the same fields (unset `teaser_after_signup_enabled` = off there).

`sms_reveal_window_seconds` (30–300, default 120) is how long the page waits for the reply before
telling the visitor the code will follow by text or email. Publishing is refused while a
confirmation mode is on without a double opt-in message type, or without an email field (or a
`user_id` field) to identify the visitor; an optional phone field left empty gets the offer
without confirmation. SMS confirmation runs only for organizations in the rollout — `whoami`
reports `features.sms_confirmation`. While it is off the form behaves as `none` whatever the mode
says, and publishing a confirmation mode is refused; set the mode to `none` or ask the user to
contact support to join the rollout.

Per-page Iterable writes: `page_iterable_actions[pageId]` (`enabled`, `actions` of
`update_profile` / `track_event`, `eventName`) and `page_iterable_fields[pageId]`
(`{ id, fieldKey, source: { type: "static", value } | { type: "score" } }`) fire when the
visitor reaches that page. Keys are page ids.

## Page addresses and SEO per page (`page_meta`)

Landing pages only (a preference center with a channels group and every pop-up keep their pages as
steps, and saving drops `page_meta` there). Every page after page 1 gets its own address: the
project's address + `/` + the page's `path` — `pages.acme.com/offer/windows`, or
`pages.acme.com/windows` when the project sits at the domain root. Page 1 is the project's address
and has no entry: the user sets it in the dashboard's Page Settings, where its slug follows page 1's
title until they type their own. Keys are page ids; a placeholder page id you give a new page in the same save
works as the key.

```json
"page_meta": {
  "<page-2-id>": { "path": "windows" },
  "<page-3-id>": { "path": "get-a-quote", "path_is_manual": true, "seo_page_title": "Get a quote" },
  "<page-4-id>": { "path": "thank-you", "seo_noindex": true }
}
```

- **Paths come from page titles.** Saving fills in every missing path: "Windows and Doors" →
  `windows-and-doors`, accents dropped, anything else becomes `-`, cut to 63 characters. A title
  with no Latin letters or digits gets `page-<n>`; a reserved word gets `-page` (`login-page`); a
  duplicate gets `-2`, `-3`. Renaming a page moves its path along — unless `path_is_manual` is
  `true`, which is how an address someone already shared is kept. To set your own address, send
  `path` **and** `path_is_manual: true`; a path without it is replaced from the title on save.
  `patch_project` merges `page_meta` page by page: send only the pages and fields that change.
- **Rules.** Up to 63 lowercase letters, numbers and hyphens, starting and ending with a letter or
  number; reserved words (`login`, `api`, `admin`, `app`, `www`, …) are refused; two pages of one
  project cannot share a path. A leading `/` and anything from `?` or `#` on are dropped: URL
  parameters (`?utm_source=…`) go on the link that is shared, and they stay on the address while
  the visitor moves between pages. Validation refuses a manual path that breaks these rules; on a
  project at the domain root, publishing also refuses a page path that another project on that
  domain uses.
- **Moving between pages.** Buttons with `go_to_page` (or `next`, submit) swap the page in place
  without a reload and the address follows; Back and Forward work, and opening a page's address
  directly starts there — except a page closed by an access code, which shows the access code page
  (section "Pages behind an access code"), a page with a coupon (or the SMS code step before it) and a quiz
  result page reached by score, which open page 1. On submit, a required field left empty on an
  earlier page the visitor skipped (direct entry or `go_to_page`) takes them back to it; an access code field does not. Only
  published addresses are live: until the next publish nothing changes.
- **Changing a live address.** Renaming or deleting a published page, moving it to page 1 or editing
  its path changes its live address at the next publish, and old links then open page 1. The save
  result warns about it; to keep the old address, set that page's `path` back with
  `path_is_manual: true`.
- **SEO per page.** `seo_page_title`, `seo_meta_description` and `seo_og_image_url` override the
  project's `style_config` fields for that page; an empty field uses the project's value at the
  time the page is served, so changing the project's SEO later carries through. An empty
  `seo_page_title` uses the page's title first (a default "Page 3" is skipped), then the project's. `seo_noindex: true`
  hides the page from search engines and leaves it out of the domain's sitemap.xml (thank-you
  pages); page 1 uses `style_config.seo_noindex`. The favicon stays project-wide.
  Translations go in `i18n[locale]` (`seo_page_title`, `seo_meta_description`) — see
  `jule://docs/languages`.
- **404 page (`role: "not_found"`).** Every landing page has one page marked
  `"role": "not_found"`, titled "404" unless renamed. It is served for an address that matches no
  page, is hidden from search engines and never shows in the normal page flow. A save that deletes
  it or drops its `role` is refused, so a `document` save sends it back as `get_project` returned
  it (page and `page_meta` entry). While `linked` is absent or `true`, its items are copied from
  the workspace 404 page (designed in the dashboard editor from Branding → 404 Page) each time the
  page is served or opened, with its Home button going to page 1; a change to the workspace page
  shows on every linked landing page without a publish, and items you send for a linked page are
  replaced on save. `"linked": false` keeps this project's own items; setting it back to `true`
  replaces them with the workspace version on the next save.
- **Where page 1 lives.** Every landing page gets the organization's Jule page address,
  `julepage.com/<organization>/<slug>`, by its first publish at the latest, until the user picks a
  custom domain in the dashboard (Page Settings, the menu on the URL line). The old Jule page address
  then redirects there while the slug stays the same. `page_url` in `get_project`, `list_projects`
  and `preview_project` is the page's address, live or not. The domain and page 1's slug are set in
  the dashboard.

## Email deliverability check (`email_deliverability_check`)

Default **on** (the served payload sets it to `true` unless the document says `false`; the editor's
Settings tab toggle "email deliverability" exists for popups). Before advancing from a page with an
`email` input, and again before submit across all pages, the widget asks the server whether the
domain can receive mail (DNS MX lookup). It is fail-open: timeouts, network errors and server
errors let the visitor through; only an explicit "no mail server" answer blocks, with the message
"This email domain can't receive mail. Please check for a typo." (localized for es/fr/de). Set it
to `false` only when the audience uses internal domains without public MX records.
