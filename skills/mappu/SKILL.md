---
name: mappu
description: 'Use when the user asks about a specific place — restaurant, cafe, shop, business, landmark — or when context implies a location-based lookup ("where is X", "find Y", "X in Z", "X near A"). Calls the mappu CLI to search Apple Maps and returns local results with addresses, websites, preview images, and a map snapshot.'
tools: Bash
---

# Search places with mappu

When the user asks about a specific place or implies a location-based query, use the `mappu` CLI to search Apple Maps and present the results.

Examples of triggering contexts:

- "where can I get good ramen?"
- "is Roti King open?"
- "find sushi places in Soho"
- "what cafes are near St James's Park?"
- "any good Malaysian food around Chinatown?"

## Locating context (always set --near)

`mappu` requires a `--near` value. Determine it like this:

1. If the user mentioned a location ("in Soho", "near Charing Cross", "around Tokyo"), use that.
2. If recent conversation context establishes a location (e.g., they have been talking about restaurants in London), use that.
3. Otherwise, **ask the user** "Near where?" before running `mappu`. Do not guess silently and do not fall back to a default city.

## How to invoke

Run via the Bash tool. Always include `--preview --map` for richer output:

```sh
mappu --preview --map --near "Soho London" "roti king"
```

Flags:

- `--near "<location>"` — required, set every call.
- `--limit <N>` — max results; mappu's default is 10.
- `--radius <KM>` — search radius in kilometers.
- `--preview` — include website preview images per result (use by default).
- `--map` — include a map snapshot with numbered pins (use by default).

## Output schema

`mappu` prints JSON to stdout:

```json
{
  "map": "/path/to/map.png",
  "results": [
    {
      "name": "Roti King",
      "address": "6 Artillery Lane, London, England, E1 7LS, United Kingdom",
      "neighborhood": "City of London",
      "category": "Restaurant",
      "url": "https://rotiking.com/location/spitalfields",
      "mapsUrl": "https://maps.apple.com/?ll=51.5183405,-0.0790983&q=Roti%20King",
      "image": "/path/to/preview.png",
      "phone": "+44 20 1234 5678",
      "countryCode": "GB",
      "timeZone": "Europe/London",
      "coordinate": { "lat": 51.5183405, "lng": -0.0790983 }
    }
  ]
}
```

On failure, `mappu` prints `{"error": "..."}` and exits non-zero.

## Render as markdown

For successful responses, output in this order: top-level map (if present), then each result as a card — preview image, then a numbered heading linking the name, then the address. Pin numbers on the map match the order of `results[]` (1-based).

Size images to establish hierarchy: the map is the overview (large), each preview is a list-item thumbnail (small, uniform). Use **width only** so each image keeps its aspect ratio — never set `height`.

Keep cards lean — show a field only when it carries information:

- **Category**: omit it when every result shares the same obvious category that just restates the query (searching "cafes" → don't label each one "Cafe"). Show it only when a result's category differs from the others (e.g. a `Bakery` among cafes), appended to the heading as `[Name](url) · Category`.
- **Neighborhood**: usually implied by the address — omit unless it genuinely adds something.

```
![map of results](path/to/map.png){width=100%}

![The Elder Press Cafe](path/to/preview1.png){width=200}
### 1. [The Elder Press Cafe](https://elderpress.example)
3 South Black Lion Lane, London, England, W6 9TJ, United Kingdom

### 2. [Alma Café](https://alma.example)
12-14 Beadon Road, London, England, W6 0ND, United Kingdom

![Coffee & Kitchen](path/to/preview3.png){width=200}
### 3. [Coffee & Kitchen](https://ck.example) · Bakery
372 King Street, London, England, W6 0RX, United Kingdom
```

(Result 2 has no `image`, so its image line is simply omitted; the card still reads cleanly. Result 3 keeps `· Bakery` in the heading because its category differs from the surrounding cafes.)

## Rules

- Always set `--near`; ask the user "Near where?" if it is not obvious from the request or recent context.
- Always include `--preview --map` unless the user explicitly asks for fast / text-only results.
- Size images to establish hierarchy: map snapshot at `{width=100%}`, each preview at `{width=200}`. Always width-only to preserve aspect ratio; never set `height`.
- Render each result as a card: preview image, then `### N. [name](url)`, then the address line.
- Show `category` only when it differs from the shared/obvious category the user asked for; append it to the heading as `· Category`. Omit `neighborhood` unless it adds information beyond the address.
- Use the result's `url` as the link target. Fall back to `mapsUrl` if `url` is missing.
- Omit the image line for results without an `image` field rather than fabricating one.
- Do not invent ratings, opening hours, prices, or any fields not present in the JSON.
- If `mappu` returns `{"error": "..."}`, surface that error to the user and stop.
- Requires the `mappu` binary on `$PATH`. If invocation fails with "command not found", tell the user to install it (e.g. copy the release binary to `/usr/local/bin/`).
