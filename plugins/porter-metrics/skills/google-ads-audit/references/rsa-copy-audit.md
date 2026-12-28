# RSA copy — is it built to win

**What you deliver:** a per-ad-group verdict and the specific ads worth
rewriting, ranked by the spend behind them.

## Input

Start from the creative inventory (`get_knowledge`, "creative inventory"): its `creative_graph` is
this analysis's input. Do not re-pull the ads.

## The three checks

**1. Ad Strength.** Google's own grade (Poor / Average / Good / Excellent). It is
a *diagnostic of input variety*, not a performance prediction — an Excellent ad
can convert badly and a Poor one can carry an account. Report it as what it is:
a signal that the auction has little to work with.

**2. Headline diversity.** Count genuinely distinct angles, not distinct strings.
Fifteen headlines that all say the same thing in different word order give the
auction one option, not fifteen. Look for near-duplicates, and for whether the
set covers different appeals — offer, proof, urgency, audience, feature.

**3. Pinning.** Every pin removes rotation. A headline pinned to position 1
means Google can never test another opener. Pinning all three positions turns a
responsive ad into a static one.

Pinning is legitimate for legal or compliance copy that must always appear. It
is not legitimate as a way to keep a favourite headline. Flag ad groups where
pinning is heavy, and say what it costs: fewer combinations tested, so a lower
ceiling on CTR.

## Ranking

Order by ad-group spend. A Poor Ad Strength on an ad group spending $30 a month
is not the finding to lead with.

## Where the fix lives

Rewriting copy is a creative act, not a computation. Say which ad group, what is
missing (angles, diversity, unpinned slots) and why it matters. Do not generate
replacement headlines unless the user asks for them.
