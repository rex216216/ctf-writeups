# Write-up: `super_secret_monkey` — "Find the super secret monkey" (hidden achievement)

**Achievement:** `super_secret_monkey` (gold: 100 — hidden achievement, not present in the public achievement list until unlocked)
**Description:** *Find the super secret monkey*
**Flag location:** the run-command of the custom SSM document `PrintSuperSecretMonkeyCode`, reached through `/preview-web` SSRF → IMDS → read-only SSM credentials.

## Summary

A **hidden achievement** (not in the visible list — we discovered it only when the flag submission returned its ID) obtained through the deep chain hidden behind the bot's fifth slash command, `/preview-web` — an **SSRF primitive**. The bot's filter blocks internal addresses in *dotted* form, but is bypassed with **decimal IP notation**, which reaches the **EC2 instance metadata service (IMDS)**. The instance's IAM role — named, tellingly, `SSMDocumentListAndReadRole` — yields temporary AWS credentials whose only permissions are *listing and reading SSM documents*. One custom SSM document exists in the account: **`PrintSuperSecretMonkeyCode`**, whose run-command echoes the flag.

```
hkcert26{…REDACTED…}
```

## Step-by-step process

### 1. Recon: the command surface

The bot (application ID `1556226946663317524`, venue and recon as in the `dc_combine_the_fragments` write-up) exposes five commands via the guild's public application-command index: `/rps`, `/balance`, `/shop`, `/menu`, `/preview-web`. The odd one out is `/preview-web` — a server-side URL fetcher with an `url` option. Error replies leak the implementation: timeouts (`timeout of 5000ms exceeded`) and connection refusals come straight from an **axios-style Node.js fetcher**, and the reply includes the raw response body of whatever it fetched.

### 2. Characterizing the filter

Confirmed filter behavior (probing and observing accept/block):
- `http://localhost/`, `http://127.0.0.1/` → blocked
- DNS names resolving to loopback (e.g. `127.0.0.1.nip.io`) → blocked (the filter resolves DNS)
- redirects to a loopback target → blocked (redirect targets are re-validated)
- `http://169.254.169.254/` → blocked (dotted metadata IP is in the deny list)

### 3. The bypass: alternative IP notations

URL parsers accept far more than dotted quads; all of the following denote loopback/metadata addresses and **passed the filter**:

| Notation | Value |
|---|---|
| `http://2130706433/` | `127.0.0.1` (decimal) |
| `http://0x7f000001/`, `http://0177.0.0.1/` | hex / octal loopback |
| `http://0/` | zero-address loopback |
| `http://[::1]/` | IPv6 loopback |
| **`http://2852039166/`** | **`169.254.169.254`** (decimal IMDS address) |

The last one is the key: the dotted metadata IP is filtered, the same address in decimal is not.

### 4. The IMDS chain (all probes run manually in-client)

1. **Egress identity:** `http://api.ipify.org/` → the bot's public AWS EC2 IP (redacted; ap-northeast-1). A full 65535-port scan of that IP shows only SSH exposed — nothing is reachable externally; the flag must come from the instance's own network.
2. Local ports on the bot's container via decimal loopback: every probed port (~35, including Node debug 9229) → `ECONNREFUSED`. The container runs no other services.
3. **`http://2852039166/latest/meta-data/`** → the IMDS index, including the standard keys and one entry we did not expect: **`system`** → **`nitro`** (the AWS hypervisor family — flavour, and a nice red herring for a Discord challenge where "Nitro" means something else entirely).
4. `http://2852039166/latest/meta-data/local-ipv4` → the instance's private VPC IP (redacted).
5. `http://2852039166/latest/meta-data/iam/security-credentials/` → role name: **`SSMDocumentListAndReadRole`** (challenge account ID redacted). The role *name is the instruction*: list and read **SSM documents**.
6. **`http://2852039166/latest/meta-data/iam/security-credentials/SSMDocumentListAndReadRole`** → full temporary AWS credentials (access key, secret key, session token, expiry ~6 h).

**Transcription pitfall (documented failure):** the credentials JSON rendered in Discord's message view **truncated the session token**, so the first `sts get-caller-identity` attempt failed with `InvalidClientTokenId`. The fix was to read the token from the **message attachment** (`preview.html`, the raw fetched body) instead of the rendered inline text — after that, the assumed-role ARN resolved cleanly.

### 5. Using the credentials — the SSM documents

```
aws sts get-caller-identity
# arn:aws:sts::<account-id>:assumed-role/SSMDocumentListAndReadRole/<instance-id>

aws ssm list-documents
```

`list-documents` (ap-northeast-1) returns **830 documents** — 823 AWS-owned defaults plus a handful of third-party packages (CrowdStrike, Trend Micro, …). Filtering by owner leaves **exactly one custom document** owned by the challenge account:

```
Name:           PrintSuperSecretMonkeyCode
Owner:          <challenge-account-id> (the challenge account)
DocumentType:   Command
CreatedDate:    days before the CTF
```

`aws ssm get-document --name PrintSuperSecretMonkeyCode` returns an `aws:runShellScript` command document whose single run-command is:

```
echo "The redeem code for Super Secret Money is hkcert26{…REDACTED…}"
```

(Version 1 of the document — readable via `--document-version "1"` — contains the same code without the `26` prefix; the role cannot `ListDocumentVersions`, but direct version reads work.)

A region sweep (all 25 commercial AWS regions) confirmed **no other custom documents** exist in the account — this document is the only one. Role permissions are strictly `ssm:ListDocuments` + `ssm:GetDocument` (SSM parameters, Secrets Manager, IAM, and instance enumeration all return `AccessDeniedException`), so the chain terminates here.

### 6. Verification

Submitted via the game's `SubmitFlag` RPC (`dc_redeem.py`) → **`UNLOCKED`** for a hidden achievement we did not know existed: `super_secret_monkey` ("Find the super secret monkey" — named for the document, `PrintSuperSecretMonkeyCode`). +100 gold, claimed via `ClaimAchievementReward`.

Note that this chain did **not** unlock `dc_something_hidden` (the third listed Discord challenge) — that flag turned out to be in the bot's banner image (see [15-dc_something_hidden.md](15-dc_something_hidden.md)). The SSRF→IMDS→SSM chain is its own, hidden reward.

## AI workflow and human verification notes

- AI designed the SSRF probe matrix (which notations, which metadata paths, in which order), parsed each result, and drove the AWS CLI enumeration (`sts`, `ssm list/get-document`, region sweep). The human executed every `/preview-web` probe **by hand** in the Discord client; no Discord automation was used.
- **Human verification:** the human confirmed each IMDS response in-client before the next probe was planned; the final acceptance test was the game server's `UNLOCKED` response naming the achievement.
- Credential hygiene: the credentials were temporary (expiry 2026-11-06T22:29:55Z), scoped to a read/list-only role that could not execute SSM documents or access other services, and were not retained after the event.
