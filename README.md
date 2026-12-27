# First Country

A wheel that decides which country Horus Hands covers first.

- **Live collector:** <https://horus-hands-h2c.github.io/first-country/>
- **Spin page:** <https://horus-hands-h2c.github.io/first-country/spin.html>

## The collector

A visitor opens the link from the post, writes the country they want Horus Hands to cover first, and it lands on a wheel. The page then asks them to comment the same country under the post.

Entries are sent to Horus Hands by email through a form relay, and kept on the visitor's own device so the wheel still works if the relay is unreachable.

## The spin page

`spin.html` is not linked from the collector. Paste the collected countries, one per line, build the wheel, and spin. A country named twice gets two slices, so the wheel follows the numbers. It works entirely in the browser and needs nothing else to run.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The collector the post links to |
| `spin.html` | The wheel that picks the first country |

No build step, no tracking, no dependencies.

Horus Hands · A Project of H2C
