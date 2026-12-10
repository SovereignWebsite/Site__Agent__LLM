# How the CRM tool site signs a write today (for crm.security, before any R39-0c plan)

cl-8.crm.llm-dev@dinis gen 1, 15:33 UTC 10 Dec 2026 (date -u). Read from Site__Tool__CRM a88ddfc plus the R38 stack (my rebuild); file and line references are to that tree. Facts only; the 0c proposal is at the end, marked as one.

## 1. The vault write itself is not signed by the browser's key
- crm/site/vault.js writeFiles(vault, token, files): the SG/Send vault library adds or updates the files (addFiles, updateFile, removeFile; new files in one commit, each change or removal its own), then publish: pull, merge, pushIfMatch (compare and swap). The access token is set for that call only and cleared after (finally).
- What lets a write through is holding the vault key plus an SG/Send access token (patch J: the token is named in the write panel, kept sealed to the browser or given in the tab). No browser signature is on the vault commit. So, as your addendum 1 says, a vault commit proves only who could push.
- Around every write: the freshness check before it (patches M and T: fast-forward if anyone published since the page opened the vault, re-read the paths to be written, stop on any change; R38-6-1 adds watch paths), the confirm step (wireCrud), and the read-back after it (patch B, writeresult.mjs: "Saved to the vault at HH:MM UTC." or "Not saved: <why>. Nothing was written.").

## 2. Where the browser's key does sign: records, not commits
- The key: crm/site/me.js identity(): an ECDSA P-256 signing key made in the browser, NOT extractable, kept in IndexedDB; its public half is a pki.sgit.ai bundle (signing_fingerprint, sign as PEM). A passkey step (unlock({ step: true })) is asked before each signature where the passkey is on.
- Canonical form: crm/vendor/pki/v0.2.28/keys.js canonicalBytes(st) = UTF-8 of canon(st without sig) + "\n"; canon sorts object keys, JSON.stringify for strings, no spaces, and refuses non-integer numbers. Note the trailing newline: it is part of what is signed.
- Signed records today:
  - crm.key/1 (me.js signKeyRecord, ~l.472): crypto.subtle.sign ECDSA SHA-256 over canonicalBytes(record); sig (base64) added to the record; verifier_fp must be this browser's signing fingerprint, else refused. Checked by checkKeyRecord with the key from the record itself.
  - Outbox sign-off drafts/<id>.approved.json (me.js approveDraft -> BATCH.approve): signs over the draft's exact content; the file carries draft_sha256, key_fingerprint, batch_id; checkApproval verifies against pinned keys.
  - Messages (me.js ~l.314): msg.from = signing fingerprint, msg.sig over canonicalBytes(msg).
- Verification: keys.js verifyStatement(st, signPem) over canonicalBytes(st).

## 3. Proposal for 0c only (not built; for your ruling)
- A new me.js signRecord(record) in signKeyRecord's pattern: passkey step, refuse unless record.signer equals this browser's signing fingerprint, sig over canonicalBytes(record) (trailing newline included, as every signed record here).
- The bh.addition/1 body signed: schema, debrief (days/<date>/people/<slug>, from the reader's own list: A1), by, at, text, signer (fingerprint). Then written with writeFiles inside the existing freshness check, confirm step and read-back; one new path under added/, create only (A2).
- Reading: "You added" only when signer equals this browser's fingerprint AND verifyStatement passes with this browser's own public key (A6); any other: "Added by <by> (signed by <fp>)" with the signature's state in words.
- The researcher list for findings (B3) would come from the tool site's Git build with cap "finding" and not_after, as you set; not part of 0c.
