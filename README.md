# Which drawing shipped?

**[Open the page](https://troroorosi.github.io/which-shipped/)**, or download `index.html` and open it locally in a browser.

One standalone HTML page with 20 real icon revisions from [Lucide](https://github.com/lucide-icons/lucide) (merged since July 2026).

This page and the measurement behind it were built and checked with AI models.

## What the page does

1. **First 10 pairs:** Each pair shows an older Lucide icon and the later revision that maintainers merged, both enlarged and at 24px. Pick the one that shipped.
2. **Six real revisions:** Each visit is assigned at random to either the **drawings only** group or the **drawings and words** group (six revision histories with primary quotes linked to the original Lucide pull requests and issues).
3. **Second 10 pairs:** Ten more pairs from different pull requests.
4. **Scores and links:** Your score sits next to two models' single-pass scores on the same 20 pairs, followed by all 20 pairs with links to their pull requests, an interactive 2-pixel gap check based on `toggle-left`, and an optional local JSON download.

## Three separate numbers

The page keeps three counts distinct:

- **Your 20 pairs (single pass):** How many of the 20 randomly drawn Lucide pairs each model got right in one pass with no examples and no tools. This number varies with the draw.
- **All 71 Lucide revisions since July 2026 (single pass):** `claude-sonnet-5-6` scored **29/71** and `gpt-6.3-astra` scored **33/71**.
- **144 revisions across Lucide, Fluent System Icons, and Tabler Icons (swapped and counted twice):** The two-model average was **49.5%** (95% bootstrap interval: 42.3 to 56.3). On a control check where total ink or bounding-box area differed by at least 5%, the same models identified the larger side about **98%** of the time.

One pair—`dot` in [PR #4492](https://github.com/lucide-icons/lucide/pull/4492)—is excluded from the 20-question draw because both versions turn the exact same pixels on and off at 24px. Both models marked it correct; it stays in the 71-pair total.

## Scope and limits

- **What was tested:** Two models guessing which revision maintainers shipped. This is not a test of whether AI can draw icons or write code.
- **Automated PR notes:** Automated review notes on Lucide icon fixes—17 after setting aside notes saying a review could not run—focus mainly on tags, formatting, and mismatches with PR descriptions. They do not decide which drawing ships.
- **Reading your score:** For one person, the first half and second half can differ by 2 or 3 questions by chance. If human scores across a larger sample stay under 55%, the question is difficult for people as well, and a low model score is not by itself evidence of a weak model eye.
- **Some answers are not in the drawing:** In `blend` (#3105), `route` (#4729), and `shrimp` (#3613), the newer drawing is the older one turned or mirrored. `key` (#3111) was turned and redrawn. `trash` (#3141) and `link` (#5325) were replaced because another version was used more. Without those six, the same single pass was 27/64 and 30/64.
- **Memory is not controlled:** Someone who already uses Lucide may remember one of the two drawings. The page does not ask, so a high score can be memory.
- **20 questions are few:** Guessing alone gets 10 or more of 20 about 59% of the time. Beating a model here does not show that your eye is better. The counts do support one thing: do not let a vote from these two models settle which of two icon drawings to keep.
- **What has been checked:** Automated browser runs verified the page at 1280px and 360px in both groups with zero console errors, zero horizontal overflow, zero outbound requests, and matching 20-item JSON exports. Real mobile handsets have not been tested yet, and no external human responses have been collected yet.

## Privacy

`index.html` uses a Content Security Policy (`default-src 'none'; connect-src 'none'`). It sends no data, has no name or contact fields, and stores nothing unless you click **Save a file on this device**, which writes an anonymous `which-shipped.json` file locally.

## Licenses

- Page code (`index.html`): MIT License.
- Icon drawings: [Lucide](https://github.com/lucide-icons/lucide) (ISC License), with icons derived from Feather under the MIT License.
- Aggregate 144-icon reference sets: [Fluent System Icons](https://github.com/microsoft/fluentui-system-icons) (MIT License) and [Tabler Icons](https://github.com/tabler/tabler-icons) (MIT License).

Full license notices are included in [LICENSE](LICENSE) and inside the **Notices** section of `index.html`.
