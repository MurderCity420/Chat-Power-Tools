# Filters

[← Back to README](../README.md) · [All docs](getting-started.md)

**Settings → Filters** filters words you don't want to see in the chat feed.

| The Keywords tab |
|:---:|
| ![Keywords tab](../screenshots/keywords-tab.png) |

---

## Filter modes

Pick how matched words are handled:

- **Redact** *(default)* — replaces just the matched word with asterisks (`****`), leaving the rest of the message intact. Whole-word, case-insensitive (so `class` won't match inside `classic`).
- **Hide** — hides the **entire message** that contains the word.

**Example:** add `spoiler` with **Redact**:

| The word is replaced, the rest of the message stays |
|:---:|
| ![The word is replaced, the rest of the message stays](../screenshots/keywords-redacted.png) |

---

## Managing the list

- Type a word or phrase and click **Add**.
- Remove any entry with its **Remove** button.

All keywords are stored lowercase and matched case-insensitively.
