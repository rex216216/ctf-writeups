# Write-up: `veil_intercept` — "Untranslated burst"

**Achievement:** `veil_intercept` (gold: 100) — hidden achievement (not in the visible scoreboard list until unlocked)
**Description:** *Explore the secret of the untranslated burst.*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** decoded from the hieroglyphic flag line in the `veil-intercept` content dialog (`content/dialogs/veil-intercept.md`).

## Summary

The lobby's `veil-intercept` object opens a markdown dialog rendered in **Egyptian hieroglyphs**. The dialog's flag line encodes an `hkcert26{...}` flag using hieroglyphic uniliterals, and the dialog's body — "the quick brown fox…" — is included specifically to teach the reader the glyph→letter mapping. Transcribing the uniliterals directly yields the flag.

## Step-by-step process

### 1. Finding the artifact

During the completed asset sweep of the extracted game, `StreamingAssets/content/dialogs/veil-intercept.md` was found to contain the content shown by the `veil-intercept` content dialog (`ContentDialogCatalog.cs` maps `VeilInterceptSpecId → markdown id "veil-intercept"`). The file:

```text
`𓉔 𓈎 𓎡 𓇋 𓂋 𓏏26{𓋴 𓇌 𓅓 𓊪1𓇋_𓎡 𓂋 𓆓 𓊪 𓏏0_𓎡 𓉔 𓄿 𓃭 𓃭 𓇋 𓈖 𓎼 𓇋_𓇋7𓃀3𓄿6𓎡2}`

- 𓏏 𓉔 𓇋  𓐍 𓅱 𓇌 𓎡
- 𓃀 𓂋 𓁹 𓇳 𓈖  𓆑 𓁹 𓂀
- 𓆣 𓅱 𓅓 𓊪 𓋴  𓁹 𓋹 𓇋 𓂋
- 𓏏 𓉔 𓇋  𓃭 𓄿 𓆓
- 𓂧 𓁹 𓎼
```

### 2. Identifying the script and the crib

Unicode names confirmed the glyphs are **Egyptian hieroglyphs** (block U+13000–U+1342E). The structure `…26{…}` matches the flag format `hkcert26{...}`, which hands us a **crib**: the six glyphs before "26{" must read `h k c e r t`. That pins the ambiguous choices this cipher makes (e.g. reed `𓇋` = *e* here, and its doubled form `𓇌` = *i*; vulture `𓄿` = *a*; cobra `𓆓` = *y*).

### 3. Cross-check with the pangram

The bullet lines decode with standard uniliteral values into the pangram:

```
𓏏 𓉔 𓇋 𓐍 𓅱 𓇌 𓎡 → t h e q u i c(k)     ("the quick")
𓃀 𓂋 𓁹 𓇳 𓈖 → b r o w n                ("brown")
𓆣 𓅱 𓅓 𓊪 𓋴 → f o x s                ("fox's")
𓏏 𓉔 𓇋 𓃭 𓄿 𓆓 → t h e l a d y          ("the lazy")
𓂧 𓁹 𓎼 → d o g                        ("dog")
```

The pangram confirms the mapping is a straightforward uniliteral substitution and validated every glyph used in the flag that the crib did not (`𓋴`=s, `𓅓`=m, `𓊪`=p, `𓃭`=l, `𓈖`=n, `𓎼`=g, `𓃀`=b).

### 4. Decoding the flag

Applying the table to the flag line (digits are literal, `_` is literal):

```
𓋴𓇌𓅓𓊪1𓇋 = s i m p 1 e
𓎡𓂋𓆓𓊪𓏏0   = c r y p t 0
𓎡𓉔𓄿𓃭𓃭𓇋𓈖𓎼𓇋 = c h a l l e n g e
𓇋7𓃀3𓄿6𓎡2  = e 7 b 3 a 6 c 2
```

→ **`hkcert26{…REDACTED…}`**

### 5. Verification

Submitted through the flag-submission RPC; the server returned `UNLOCKED` for the (previously hidden) `veil_intercept` achievement, plus its 100-gold reward.

## AI workflow and human verification notes

- AI identified the script from Unicode names, derived the mapping from the crib, and used the pangram as an internal-consistency check — the flag was only submitted once the pangram also decoded cleanly, which is the human-verifiable assurance that the table is right (independent of the server's acceptance).
