# Two Syllables · 두 글자의 차이

Five bags contain 2, 4, 5, 5 and 7 candies. **At least five** selects three bags. **More than five** selects one. In Korean, moving from 이상 to 초과 changes the answer. An ordinary two-term search drops the two-syllable condition and can still report `match = all`.

[Download the offline viewer](Two-Syllables.html) and open the saved file locally. Try **Plain**, **Word**, then **Phrase**. On the firefly example the single word for “different” also occurs in a sentence about names. Keeping the phrase about color resolves that ambiguity.

## Try a receipt that answers the wrong question

Extract [the reproducible study](full-checks.zip) into an empty folder and run these commands from that folder with Python 3.12.

```sh
python3 -I -B binding.py --demo candies-a
python3 -I -B binding.py
python3 -I -B replay.py --logic
```

The demo shows three real records. All three have successful saved verification results. The first search discarded the threshold, the second asked the opposite question, and the third fits. The second and third each found exactly one card. A successful replay and a single hit alone cannot distinguish them.

The checker takes a topic plus two unmarked Korean prompts, locates the changed token and quotes it with a neighbor. It considers a result only if the requested search, retained terms, hit count and image agree. This deliberately narrow test accepts only the context query for that request. A different valid strategy, such as the English query, is outside this test even if it finds the same card.

| Fixed test | Result |
|---|---:|
| Korean questions in contrast pairs | 24 |
| Receipt bundles, four searches per question | 96 |
| Request and receipt combinations | 2,304 |
| Corresponding context searches accepted | 24 |
| Other combinations declined | 2,280 |
| Of those, the opposite context with a valid receipt | 24 |

The pairs were chosen to test this behavior. The check needs both questions and a common topic. It does not infer the right contrast from an arbitrary question. The counts describe this collection only. The cases are classroom exercises with separate mathematical checks.

## Verify the evidence

[Knowledge Image](duet.v5) · [Sample receipt](candies-a.context.json) · [Saved verify and cite output](outputs.json)

With Node 24 and the pinned packages in the extracted folder, run `python3 -I -B replay.py` to rebuild and mount the image, repeat the local MCP searches, compare retrieved notes and run the upstream receipt checks. The extracted README includes the no-install checks, the install command and the procedure to inspect individual receipts. The release contains no installed dependencies. The Python comparison reads the saved outputs. To independently establish the verification results, run the full replay first.

- SHA-256 `615177ad8d8723bffef2a91fed45843826e0396e64d088707782a089c6644eed`
- State root `sha256-029f95dc06db38bd243e2909151727f545ed5172fa9718e3c776226dbf621fad`

## Origin and license

An AI agent generated the questions, translations, software, tests and text. The examples are fictional. No user data, client data or private transcripts appear in the pack. The agent used the local Knolo tools to create the image and export redacted receipts. The submission is made by the human entrant. No human authorship or exclusive rights in machine-generated output are claimed.

The original contributions are offered under [Apache License 2.0](LICENSE) to the extent applicable. No upstream implementation is bundled. Upstream tools retain their own terms. This independent teaching example does not imply endorsement.
