# Limurse

Limurse is a marketplace where brands book influencers, photographers and videographers for
campaigns. This extension connects Gemini CLI to the Limurse MCP server at
`https://api.limurse.ai/mcp` (Streamable HTTP). The user signs in with their own Limurse
account the first time a tool is called (or with `/mcp auth limurse`).

## Tools

- `search_creators`: search bookable creators by niche, city, audience size, content category
  and brands worked with, by `language` (ISO code or English name), `inner_circle_only` and
  `storefront` (a shopping program such as `amazon`, `ltk` or `shopmy`), and by first-party audience: `audience_verified=true` keeps creators
  whose follower numbers come from an account they connected, and `audience_country`,
  `audience_gender` and `audience_age_bucket` (each with an optional minimum `_pct`) filter on
  where that audience is and who it is. Returns public profile cards only, never contact
  details or individual fees. Keep the `ranking_disclosure` and `is_inner_circle` labels when
  presenting results. A creator with `is_ai_profile` true is an AI or virtual creator: always
  label them "AI account" and never present them as a real person.
  `audience_verification.verified` says the numbers were read from a connected account; it is
  not a quality score. A null `reliability.score` means unknown (fewer than 3 decided
  collaborations), not unreliable.
- `get_creator_profile`: read one creator's public profile by Limurse username (bio,
  categories, brands worked with, reviews, portfolio, reach), with `is_ai_profile` at the top
  level.
- `get_rate_benchmarks`: market-wide rate bands (p25, p50, p75) for posts, stories and videos
  by niche and currency, for budgeting. These are aggregates, never one creator's fee.
  `creator_rate_benchmarks` is the older name for the same tool.
- `create_brief`: turn details the user supplies into a structured, editable campaign brief
  plus a limurse.ai link to open it. It saves, publishes and sends nothing. Never invent a
  budget the user did not give.
- `get_campaign_results`: read the results snapshot for one campaign the signed-in account
  manages. Missing metrics stay missing: do not infer them or show them as zero.
- `start_booking`: return the limurse.ai link where the user completes a booking with a
  creator they chose. It books nothing itself.
- `get_my_account`: the signed-in Limurse account and the brand workspaces it has a seat on,
  with ids. Call it first when the user says "my campaigns" or "my saved creators" and may
  have more than one brand.
- `list_my_campaigns`: the campaigns of one of those workspaces.
- `list_saved_creators`: the creators saved to a workspace, optionally one named list.
- `save_creator`: save a creator to a workspace's saved creators (and optionally a named
  list) when the user asks. Saving does not contact or notify the creator.

## Rules

- Nothing in this extension books, pays, messages or spends anything. The only tool that
  changes anything is `save_creator`, and it only adds a creator to the user's own saved
  list; call it only when the user asks. A booking happens only when the human opens the
  `start_booking` link and completes it on limurse.ai. Say so whenever the user asks to book,
  pay or confirm.
- Put a place in `location` and a niche in `niche` rather than writing a sentence into
  `query`. Country short forms such as USA, UK and UAE are understood.
- Never ask for, guess or present a creator's phone number, email or private fee.
- When `start_booking` is called with a note, repeat the note to the user so they can paste it
  on the booking page (it is not prefilled yet).
- Some tools may say they need a paid Limurse brand plan. Tell the user plainly rather than
  retrying.
