# Write-up: `wedge_tablet` — "Untranslated tablet"

**Achievement:** `wedge_tablet` (gold: 100) — hidden achievement until unlocked
**Description:** *Explore the secret of the untranslated tablet.*
**Flag:** `hkcert26{…REDACTED…}`
**Flag location:** decoded from the cuneiform flag line in `content/dialogs/wedge-tablet.md`.

## Summary

The lobby's `wedge-tablet` object displays a cuneiform markdown file (`wedge-tablet.md`). It is a 26-letter **monoalphabetic substitution cipher** over cuneiform signs, accompanied by a long story text that serves as the crib corpus. The flag turns out to be the perfect pangram **"Pack my box with five dozen liquor jugs"** in leetspeak.

## Step-by-step process

### 1. The artifact

`StreamingAssets/content/dialogs/wedge-tablet.md`: a backticked flag line of cuneiform, followed by several paragraphs of cuneiform. Unicode names identified the signs (KUR, GUD, U, LAGAB, SHU, KI, LU, SAG, ME, DISH, IGI, SAL, URU, HU, LUGAL, GISH, USH, ASH, AN, ... — 26 distinct signs in total).

### 2. Structural analysis

- Glyphs are separated by single spaces; **words are separated by double spaces** — the word segmentation is recoverable, which makes a dictionary attack possible. (This was itself a hard-won detail: the first solver split on all whitespace, collapsing every word into single letters, and the attack produced garbage before the double-space structure was noticed.)
- The flag line's prefix (six signs + literal "26{") gives the crib: those six signs read `h k c e r t`, pinning **KUR=h, GUD=k, U=c, LAGAB=e, SHU=r, KI=t**.
- Words in the story start with `𒆠 𒆳 𒆸` = t h e = "the" — consistent with the crib. Everything after that is a classic cryptogram.

### 3. Solving the substitution — three iterations (failures documented)

**Attempt 1 — greedy hill-climb over a word list.** It maximized the number of decoded words but allowed the mapping to violate injectivity; it silently mapped two different signs to the same letter (both `𒆸` and `𒊺` became 'e'). The decode was 90% readable with tell-tale errors (`frum`/`from`, `daws`/`dawn`, `theer`/`their`) and produced a **wrong flag** (`g4ck_my_b0n_f1ve_jios_...` — visibly inconsistent with English).

**Attempt 2 — strict exhaustive backtracking** (all words must decode to dictionary words, mapping bijective). Correct in principle, combinatorially infeasible in the time budget: 312 candidate words, no completion.

**Attempt 3 — the successful hybrid.** AI decoded the story with the letters that the unambiguous words had already fixed, and finished the remaining signs **by reading the story text itself**, exactly as a human solver would with a pencil:

```
"e?tra"   → extra     ⇒ the last sign is X
"·ars"    → jars      ⇒ the sign is J
"·uiet"   → quiet     ⇒ the sign is Q
"bron·e"  → bronze    ⇒ the sign is Z
"do·en"   → dozen     (confirms Z)
"ne?t"    → next      (confirms X)
"ta?"     → tax       (confirms X)
```

The complete story then reads fluently:

> *"the traders came down from the high country before dawn and set their wagons beside the river. they had carried grain oil and copper through the mountain passes and they hoped the city would pay a fair price. a young scribe sat under the gate and wrote each name as the carts rolled past…"*

The fluent English across 218 words is the internal-consistency proof that the mapping is correct — the probability of a wrong mapping producing coherent narrative text is negligible.

### 4. The full mapping (26 signs → 26 letters)

```
𒆠=t 𒆳=h 𒆸=e 𒋗=r 𒌋=c 𒄞=k 𒀸=a 𒀭=d 𒍑=s 𒊕=m 𒁹=b 𒊩=f
𒄩=o 𒀀=w 𒄑=g 𒇻=p 𒊺=i 𒈲=n 𒈗=u 𒂍=l 𒈨=y 𒌷=v 𒅆=x 𒄷=j 𒁺=q 𒌨=z
```

### 5. Decoding the flag

The flag line's segments decode as:

```
𒇻4𒌋𒄞        = p 4 c k
𒊕𒈨           = m y
𒁹0𒅆           = b 0 x
𒊩1𒌷𒆸         = f 1 v e
𒄷𒈗𒄑𒍑         = j u g s
𒌋3𒀸8𒆸1𒀭4     = c 3 a 8 e 1 d 4
```

→ **`hkcert26{…REDACTED…}`** — "Pack my box with five dozen liquor jugs", one of the classic perfect English pangrams, in leetspeak.

### 6. Verification

Submitted via the flag RPC → server returned `UNLOCKED` for the hidden `wedge_tablet` achievement; 100 gold claimed.

## AI workflow and human verification notes

- This challenge is the clearest example of AI iteration under human review in the campaign: two automated solvers failed in instructive ways (non-injective mapping; intractable search), and the third combined machine decoding with human-style contextual reading.
- The submit decision was gated on the story decoding to coherent English **before** any server submission was made — the two earlier candidate flags were rejected locally as visibly inconsistent, protecting the submission budget from OCR/decode noise.
