# Daily and weekly articles

A new guide is drafted every day (the Monday one is the full week ahead), checked by the owner, then published.
Daily topics rotate, for example: what's on today and tonight, this weekend, free events this week, family days out,
new listings, one area of the Klang Valley. Never repeat the same slug.

## Steps

1. Read the week's listings at https://klvibe.com/this-week (and klvibe.com/this-weekend).
   The `api/events_month.php` endpoint is blocked for automated fetches, so use these roundup pages.
   Every event in an article must be listed on klvibe.com and link to its `/e/{id}` page.
2. Pick 15 to 25 events for the week (Monday to Sunday), grouped by the kind of outing, plus one or two
   big dates the following week. Leave out shop sales and duplicate listings.
3. Write `posts/YYYY-MM-DD-<short-slug>.json` (format below). Plain, helpful wording, no hype, and only
   facts that the listing shows. Where a price or time is missing, write "See listing".
4. Run `python3 build.py`.
5. Commit to a branch named `draft/YYYY-MM-DD` and push. Do not push to `main`.
6. Share the article for the owner to read. Only after the owner says yes, merge the branch into `main`
   (that is the publish step: GitHub Pages redeploys from `main/docs`).

## Post format

```json
{
  "slug": "whats-on-in-kl-4-10-jan-2027",
  "title": "What's on in KL this week: ... (4 to 10 Jan 2027)",
  "date": "2027-01-04",
  "week_start": "2027-01-04",
  "week_end": "2027-01-10",
  "description": "One or two sentences for search results.",
  "intro": ["Paragraph", "Paragraph"],
  "sections": [
    {
      "heading": "Section heading",
      "text": "One-line lead-in.",
      "events": [
        {"id": 2033, "name": "Event name", "start": "2027-01-09T16:00", "end": "2027-01-09T22:00",
         "when": "Sat 9 Jan, 4pm", "venue": "Venue", "area": "Kuala Lumpur",
         "price": "RM399 to RM1,099", "free": false, "note": "Optional one-line tip."}
      ]
    }
  ],
  "outro": ["Paragraph"]
}
```

`id` is the number in the event's klvibe.com address (`https://klvibe.com/e/2033`). Times are local (UTC+8).
