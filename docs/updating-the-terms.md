# Updating the Jet Avenue Work Authorization Agreement

The agreement appears in three places. All three read one file. This page is the
procedure for changing it without the three drifting apart.

## Where it lives

```
SOURCE OF TRUTH   jetavenue.net   src/data/work-auth-terms.ts
                  75 blocks of text + a fingerprint that identifies the version

  reads it        the Terms & Conditions modal on /work-order
  reads it        the public /terms page

MIRROR            recoilone.com   src/lib/legal/jetavenue-terms.ts
                  an exact copy, written by the sync script, never by hand

  reads it        the Work Authorization PDF emailed to the customer
  reads it        the work-order endpoint, for the deploy-integrity check
```

The backend keeps a copy rather than fetching the text, on purpose: a contract
attached to a customer's confirmation email must never depend on another server
answering a request.

## The fingerprint

A twelve-character code computed from the agreement text, for example
`f70b490b57c9`. Same text, same code. Change one comma and the code changes.
It is printed in the footer of every page of the generated PDF, so any PDF can be
traced back to the exact version it carries.

## Procedure for a revision

Jet Avenue sends new wording. Then:

**1. Edit the source, and only the source.**
`src/data/work-auth-terms.ts`. Keep the block kinds as they are: `title`,
`section`, `subhead`, `para`, `bullets`. Do not edit the copy to fix grammar,
punctuation, or apparent contradictions. It is the client's document.

**2. Sync and restamp.**

```bash
node scripts/sync-terms.mjs
```

This recomputes the fingerprint, writes it into the source, copies the agreement
into the backend repo, and verifies both copies match. It needs both clones on the
same machine. Override the backend location with `BACKEND_REPO=/path/to/recoilone.com`.

**3. Check before you ship.**

```bash
node scripts/sync-terms.mjs --check
```

Four checks, all of which must pass:

```
source fingerprint matches its own text
all blocks identical across both repositories
both repositories state the same fingerprint
mirror fingerprint matches its own text
```

A non-zero exit means do not deploy.

**4. Rebuild and verify all three surfaces.**

```bash
npm run build
```

Both pages assert the fingerprint at build time, so a stale stamp fails the build
rather than shipping. Then confirm the word counts agree: the modal, the public
page and pages 2+ of the generated PDF must all carry the same agreement.

**5. Deploy the backend first, then the site.**

Both repositories must ship. Deploy order is covered below.

## Why deploy order matters

The site and the backend deploy independently, so for a few minutes one can be
newer than the other. Deploy the backend first. During that window the customer
accepts the old agreement and would receive the new one attached; the reverse
order means they accept the new one and receive the old. Neither is good, but the
first is the shorter exposure, because the site deploy follows immediately.

The window cannot be made zero. It is covered by the check below.

## The deploy-integrity check

The work-order form sends the fingerprint of the agreement it actually showed the
customer. The backend compares it to its own copy before building the PDF.

```
same       normal
different  the work order still goes through untouched
           the row records "accepted X, attached Y"
           the archive copy to admin@recoilone.com is subject-tagged
             [TERMS MISMATCH]
           the client's copy is NOT tagged
absent     noted on the row (a stale cached page)
```

**Known limitation.** This detects and reports a mismatch. It does not guarantee
the customer receives the agreement they accepted: the PDF is always built from
the backend's copy. Closing that gap means storing versioned agreements and
building the PDF from the version named in the submission. That is banked as a
future improvement, not built.

## If the two ever drift

Do not hand-edit the mirror. Fix the source, run `node scripts/sync-terms.mjs`,
and redeploy both.
