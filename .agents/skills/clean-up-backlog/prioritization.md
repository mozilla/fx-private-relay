# Relay Bug Prioritization

Summary of the
[Bugs prioritization framework](https://mozilla-hub.atlassian.net/wiki/spaces/PXI/pages/1431273556/Bugs+prioritization+framework).
If this file and the doc disagree, the doc wins. This applies to bugs only, not
stories, feature requests, or spikes.

## Dimensions

Consider all four when choosing a priority:

- **Centrality:** Does it hit a core journey or an ancillary one (see list
  below)?
- **Frequency:** Is it common or rare, given what we know about how often the
  feature is used?
- **Reach:** All surfaces or some? Mobile, desktop, or both? All locales or a
  few? The Firefox integration is the most sensitive surface.
- **Severity:** Does it affect function or only looks? Does it put users at
  risk? How much does it degrade the experience? Is there a workaround users
  could find?

## Priority levels

| Priority     | Typical examples                                                                                          | What happens                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Highest      | Blocks a core journey reliably on most surfaces. User data at risk. Service down.                         | Goes into the current sprint immediately. Triggers an incident and post-mortem. |
| High         | Blocks a core journey sometimes or on some surfaces. Users likely need help. User data could be at risk.  | Goes into the current sprint. Should not roll over between sprints.             |
| Medium       | Core task possible but frustrating or confusing. Ancillary task blocked. High-visibility cosmetic issues. | Considered for future sprints.                                                  |
| Low / Lowest | Minor usability problem that blocks nothing.                                                              | Done if tiny or someone wants it. Often a Fixit Week candidate.                 |

A stale ticket that truly fits Highest or High is a red flag. It should not
have sat untouched for months. Call it out at the top of the report instead of
just re-prioritizing it.

## Business considerations

- Likely High / Highest: legal risk to Mozilla; anything that would be
  embarrassing, off brand, or hurt user trust if made public.
- Likely High: severely blocks a company OKR or the roadmap.
- Likely Medium: hurts engineering productivity or quality (build breaks, test
  failures); hurts product telemetry we use to make decisions.

## Core vs ancillary journeys

Core:

- Account creation, sign-in, or deletion
- Subscribing to Relay Premium
- Receiving relayed emails, phone calls, or SMS
- Creating masks
- Blocking all email on a mask
- Deleting a mask
- Turning tracker removal in forwarded emails on or off

Ancillary:

- Turning "account names" on or off in Settings
- Changing a mask's label
- Blocking promotional emails on a mask
- Dashboard privacy stats
- Searching or filtering masks
- Getting or using an API key
- Relay "News" and its history

These lists are not complete. For a journey that is not listed, decide by
whether it is part of the core promise: masks that forward mail and calls.
