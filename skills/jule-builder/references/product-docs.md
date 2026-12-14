# Jule Product Docs

The public Jule documentation at https://docs.jule.ai explains every part of the product for the people who use it: installing the widget, the editor, display rules, coupons, preference centers, A/B tests, analytics, workspace settings, the JavaScript API, webhooks and this connection. Every page is also published as plain Markdown, written for assistants to read.

## When to read it

The tools and the live `jule://workspaces/{id}/*` resources say what is true for this user's workspace right now; the docs say how the product works in general. Read the docs when:

- the user asks how a Jule feature works, what an option means, or what they should do next ("how do I install this on my site?", "what does frequency capping do?", "how are webhooks signed?");
- a task ends in a step the user takes in the dashboard or on their own site — installing the embed snippet, connecting Iterable, setting a custom domain, inviting teammates, creating a webhook destination — so you can give them the exact steps and the page to follow;
- something these tools cannot do has to be pointed at: link the page that shows the dashboard way.

When a page and a tool result disagree, the tool result is what this workspace has; say so.

## How to read it

1. **The index** — https://docs.jule.ai/llms.txt lists every page with a one-line summary and its Markdown link. Read it first to pick the page.
2. **One page** — add `.md` to any docs URL: https://docs.jule.ai/getting-started/embed-your-widget.md is the Markdown of https://docs.jule.ai/getting-started/embed-your-widget. Each page carries its title, summary, headings, tables, every code tab and image links.
3. **Everything at once** — https://docs.jule.ai/llms-full.txt holds every page in one file, each inside `<page url="…">`. Use it for broad questions; prefer single pages otherwise, it is large.

Fetch these with whatever reads a web page where you run (a fetch or browser tool). When you cannot fetch URLs, give the user the link instead of guessing at its content. When you quote the docs to the user, link the page without `.md` — that is the page people read.

## Where things are

| The user asks about                                                                                                                 | Page                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Installing the widget, the embed snippet, inline placement                                                                          | https://docs.jule.ai/getting-started/embed-your-widget                                                                                |
| Script attributes, `window.Jule.show()`, `window.JULE_USER_DATA`                                                                    | https://docs.jule.ai/developers/widget-script, https://docs.jule.ai/developers/javascript-api                                         |
| Connecting Iterable, what syncs on submit, triggered journeys                                                                       | https://docs.jule.ai/iterable/connect, https://docs.jule.ai/iterable/audience-sync, https://docs.jule.ai/iterable/triggered-campaigns |
| Elements, pages and buttons, logic, styling, languages, versions                                                                    | https://docs.jule.ai/widgets/elements (and the other pages under /widgets)                                                            |
| Display modes, triggers, targeting, frequency, custom events                                                                        | https://docs.jule.ai/display/modes (and the other pages under /display)                                                               |
| Coupons, QR codes, Iterable coupon sync, Stripe and Shopify codes                                                                   | https://docs.jule.ai/coupons/overview (and the other pages under /coupons)                                                            |
| Preference centers, channels, custom domain, unsubscribe                                                                            | https://docs.jule.ai/preference-center/overview, https://docs.jule.ai/preference-center/custom-domain                                 |
| A/B tests: setup, reading results, the statistics                                                                                   | https://docs.jule.ai/ab-testing/setup, https://docs.jule.ai/ab-testing/results                                                        |
| Analytics numbers and event definitions                                                                                             | https://docs.jule.ai/analytics/overview, https://docs.jule.ai/analytics/events                                                        |
| Workspace settings, team and roles, security, branding, assets                                                                      | https://docs.jule.ai/workspace/team-and-roles (and the other pages under /workspace)                                                  |
| Webhook payloads and signature checks                                                                                               | https://docs.jule.ai/developers/webhooks                                                                                              |
| Connecting an assistant, access tokens, limits, the tool list                                                                       | https://docs.jule.ai/developers/mcp, https://docs.jule.ai/developers/mcp/tools                                                        |
| End-to-end recipes (exit intent, spin to win, SMS double opt-in, embedded form, hosted preference center, A/B test a welcome offer) | https://docs.jule.ai/guides                                                                                                           |

The index at https://docs.jule.ai/llms.txt is the complete list; this table is a shortcut.

## Optimize automatically (rounds)

`create_experiment` with `optimize` instead of `variants` lets Jule improve the pop-up by itself,
the same as "Optimize Automatically" in the dashboard. `categories` picks what gets a round
(`trigger`, `layout`, `sizes`, `animation`; 1–4) and Jule runs them in that order, trigger first.
Colors, fonts, spacing and corners are no longer offered; older optimizations keep such rounds. Each
round is an ordinary A/B test of the version live at that moment against `versions_per_round` (1–3)
new versions that change that one thing only, so every answer says which change helped. Jule keeps
text readable and never changes the words or the pop-up type. `element_ids` limits design changes to
some items (`card` is the pop-up card); `values` gives the user's own picks per category (sizes like
`-20%`, a trigger like `8s`, `scroll 10%` or `exit intent`).

The call creates the optimization with round 1 as a draft and answers the plan, round 1's versions
with what each one changes, a preview link and an estimate from the project's last 28 days of
traffic (`days_per_round`, `total_days`, `recommended_versions`, `min_detectable_lift`). Show them
before starting, and suggest fewer versions when `versions_per_round` is above
`recommended_versions`. `experiment_action` `regenerate_variant` re-rolls one round-1 version and
keeps the changes whose keys are listed in `keep`. `start` on round 1 starts the optimization and
asks for confirmation, because from then on Jule publishes winners by itself; each later round is
made from the live version when it starts.

Every round counts sign-ups per visitor and splits visitors evenly. Jule decides once a week,
stricter in the early weeks. A round ends when a new version wins (it goes live), when the current
version wins, or at `max_round_days` (default 28; 14–56 in whole weeks) with no clear difference,
and then the current version stays. A version that changes when the pop-up shows gets its own
trigger for the round. Exit intent shows on desktop only: phone and tablet visitors of that version
see no pop-up, so call it "desktop only" wherever it comes up. When at least one round shipped a new
version, a 2-week final check runs the best version against the original: when the original does
clearly better it goes back live, otherwise the best version stays. Its lift is the optimization's
only total; never add up or multiply round lifts. `get_experiment` on a round test shows each
round's answer and the final check. `experiment_action` `stop_optimization` ends the running round
or final check with no winner, keeps the live pop-up and cancels the rest; pause, resume, conclude
and promote_winner on a round test act on that round, and a winner picked by hand counts as the
round's answer. Landing pages and inline forms have no trigger or open animation to change.

The dashboard's Let Jule Decide starts an optimization the user sets nothing up for, every round
run with AI decisioning, which moves traffic toward the version doing best every few minutes
instead of the even split above. Round 1 tries every timing at once: right away, each delay from
1 to 12 seconds, scroll 10, 25, 50 and 75%, and exit intent. Round 2 runs only when the best
timing was 12 seconds or 75% and tries 15, 20 and 30 seconds or 90%. Round 3 combines the best
delay and the best scroll from the timing rounds into one Conditional Behavior trigger: once both
have happened, or as soon as either does (skipped when there is no pair). Round 4 tries showing the
pop-up once more after a close (`settings_config.follow_up`: off, past halfway, when leaving,
or either), skipped when the display frequency allows one show. Round 5 tries how often it shows
(until they sign up, until they close it, once per visit, once a day; never every page). It never
changes how the pop-up looks. Jule ends a round from day 7 once it is 95% sure no version beats
the leader by more than 5%, the leader has `min_sample_size` visitors and the leader is 95% likely
to beat the current pop-up; otherwise the current pop-up stays. At `max_round_days` it keeps a
leader that is 95% likely to beat the current pop-up, or keeps the current one. These tools cannot
start it yet: send the user to New A/B Test, Let Jule Decide. Its rounds read like any other round
in `get_experiment`.
