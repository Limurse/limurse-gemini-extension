# Limurse for Gemini CLI

Find, save and book creators on [Limurse](https://limurse.ai) from Gemini CLI. Limurse is a
marketplace where brands book influencers, photographers and videographers for campaigns.

This extension connects Gemini CLI to the Limurse MCP server at `https://api.limurse.ai/mcp`
(Streamable HTTP, OAuth). You sign in with your own Limurse account the first time a tool runs.

## Install

```bash
gemini extensions install https://github.com/Limurse/limurse-gemini-extension
```

Then ask, for example: "find 10 skincare creators in Dubai with a verified audience". If the
browser sign-in does not open by itself, run `/mcp auth limurse`.

## What it can do

- Search bookable creators by niche, city, language, audience size, content category, brands
  worked with, Inner Circle membership, shopping storefront (Amazon, LTK, ShopMy and more) and
  verified audience (country, gender, age).
- Read a creator's public profile.
- Benchmark market rates for posts, stories and videos by niche, as bands.
- Turn your campaign details into an editable brief.
- Read results of campaigns your Limurse account manages.
- List your workspaces, campaigns and saved creators, and save a creator to your lists.
- Open the booking link for a creator you chose.

It never books, pays or messages anyone. You confirm and pay on limurse.ai yourself. Contact
details and individual fees are never returned.

Docs: https://limurse.ai/developers/mcp · Privacy: https://limurse.ai/privacy-policy
