## AI Related Content

Show readers pages about the same topic. The module uses your site’s vector search index to find related content and can give recent popular matches a ranking boost.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and AI and AI Search. Set up a vector-capable Search API index with an embedding vector field.

## Set up and try it

1. Configure an embedding provider and a vector-capable Search API index. Index the content you want to recommend.
2. At `admin/config/ai/ai-related-content`, choose the index and fill in any backend-specific settings.
3. Open the **Test Related Content** tab at `admin/config/ai/ai-related-content/test` to check a node with known related content.
4. Place either **AI Related Content (Legacy Block)** or the block display from the shipped **AI Related Content** view. Check display settings and review the results while signed in as a typical reader.
5. Optionally enable view tracking. Turn on popularity blending when you want recent traffic to influence the ranking.

## Popularity (trending) blending

Related results can be re-ranked with recent page views so trending items
among the related candidates rise. Unrelated popular content is never added.

- A small JavaScript beacon on full node pages posts one view per node per
  browser session to `ai-related-content/hit`, so views served from the page
  cache still count. Bots, users with "administer nodes", and IPs over the
  hourly limit are ignored.
- Views are stored as daily counts in `ai_related_content_views` and pruned on
  cron after the configured window.
- Ranking: `blended = (1 - w) * similarity + w * trending`, both normalised to
  0..1 within the candidate pool. Trending uses exponential decay (configurable
  half-life) and `log1p` damping.
- While blending is on, results are cached for the shorter popularity
  cache lifetime instead of one week.

Configure under **Popularity (trending)** at
`admin/config/ai/ai-related-content`. Blending is off by default: switch on
"Blend popularity into related content ranking" to use it. View tracking is a
separate setting, so history can build up before blending is switched on.
Turning blending off restores pure similarity ranking. The test tab shows
similarity, trending views and blended score.

Note: the Views block narrows results to the chosen node IDs, then applies the
View's own sort. Blending changes which items appear there; the legacy block
also keeps the blended order.

## Troubleshooting

- If no index appears, verify that the server supports vector search and the index has an embedding vector field.
- If results are empty, verify that multiple accessible nodes have been indexed and that the configured embedding model matches the index. Review exclusions and thresholds.
- If the Views block ordering differs from the test page, check the View’s sort settings.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_related_content/issues)
