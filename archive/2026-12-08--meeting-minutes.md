# Sigsum weekly

- Date: 2026-12-08 1215 UTC
- Meet: https://meet.glasklar.is/sigsum
- Chair: rgdd
- Secretary: nisse

## Agenda

- Hello
- Status round
- Decisions
- Next steps
- Other (after the meet if time permits)

## Hello

- rgdd
- nisse
- elias
- tta
- gregoire
- florolf
- quite
- mw
- warpfork

## Status round

- florolf: Sigsum/v1.1 support in sigmon
  - in a branch currently, will be merged to main eventually
  - tested with quite's log-go branch, seems to be working
  - tlog style policy -> talk's to checkpoint endpoint
  - sigsum-style -> get-tree-head
      - (rather than switching on presence of mldsa keys, to not
        ignore vkey names)
  - what is the plan for the regular sigsum tooling?
    - nisse: still unclear, but what you're doing probably makes sense!
- florolf: upgraded litewitness on my witness to support ML-DSA
  - new litewitness and sigsum-agent releases worked smoothly
- elias: working on Glasklar witness group deployment things
  - mldsa keys
- elias: DNS changes for witness-network.org domain, need help from filippo
  - will follow up with filippo async
- elias: Policy work (see next steps and Other section)
- tta: can the testing ATrans have a higher per-day rate limit for seasalp?
  - send a mail to sigsum-general w/ rationale (it's me testing larger collections)
  - to sum up, w/ 10k records per manifest, ArXiV pdf+sources is 4500 manifests...
      ...and at 1 mirror sig per manifest w/ 288 per-day rate limit, its 15+ days!
  - (for now I'm the only observer, but later all observers will share same rate)
- tta: having issues working with larger collections in ATrans
  - no unattended signing for observers (it's a choice, may need to reconsider) while
      submissions are rate-limited, so to submit many, need to "sign now submit later"
      in a schedule... and then, sometimes mirror or obs gets late on the schedule, and
      submit that looks signed not at the time it is submitted :o)
  - to sum up: through a chain of choices I got myself stuck in a corner of my doing
  - will first continue writing current spec before doing more modification (and for
      now ATrans will thus require observers to split collections in ~1-5M pieces)
- mw: working on getting mldsa deployed to the our witness group, new packages etc
- mw: sign-if-logged
- quite: was sick last week; worked on releasing
  key-mgmt/sigsum-agent; seems to have something working in terms of
  GET /checkpoint.
  - thanks warpfork for merging stuff in torchwood!
  - thanks florolf for testing checkpoint endpoint!
- gregoire: working on new policy format
- rgdd: short summary of where leaf spec work with hayden et al. is at
  - working name: "idleaf-tlog"
  - algorithm list: null, mldsa, unclear if ed25519 should be in or
    something with a larger call. Followup MR with additional
    algorithms. Sync space with sign-note? Some pros and cons, risk of
    confusion, in particular for codepoint 0x06. Maybe extensible?
  - Moving receipt type into leaf-owner hash
- rgdd: looked at warpfork's suggested https-bastion revisions
- rgdd, elias: about page for witness-g1 finalized
  - https://git.glasklar.is/glasklar/services/witnessing/-/blob/main/g1.witness.glasklar.is/about.md
- rgdd: sync:ed roadmap with folks and prepared decision for today

- warpfork: indeed, ML-DSA in litewitness cosigs now :3
  - as well as the rest of quite's work on signing with multiple keys at once.
  - and there's a liteagent, but as florolf proved, quite optional :)
  - bastion auth is still older formats... some discussion needed:
    - https://github.com/C2SP/C2SP/pull/406
  - rgdd: Would appreciate slides/docs in package management presented last week

- nisse: writing evil test for prototype Sigsum v2 storage server,
  trying to kill it in th emiddle of updates and fix what needs
  fixing. Seems to work, but test takes a very long time to run (20m,
  it's annoying).
- nisse: looking at next sigsum-go things, in particular ml-dsa-44 in sigsum-key and sigsum-witness
  - question: any thoughts on sigsum-submit and sigsum-verify will work?
  - plan is to use tlog-proof, there are submit and verify tools in
    the prototype repo that uses tlog-proof. For the things that go in
    sigsum-go, need some kind of toggle.
  - but plan is to use tlog-proof

## Decisions

- Decision: Cancel sigsum weekly 2026-12-29 and 2027-01-05 due to holidays
- Decision: Adopt upcoming roadmap, decide on a new one in March 2027
  - https://git.glasklar.is/sigsum/project/documentation/-/merge_requests/157

## Next steps

- rgdd: check & approve next batch of participate requests from Al
  - https://github.com/transparency-dev/witness-network/pull/84
- rgdd: main focus is to unblock anything related to leaf spec
- rgdd, quite: warning, next week we will be busy wrapping up ST things
  - If you need anything from us please try to get it from us this week!
- tta: update litewitness to test ML-DSA
- elias: update calender for cancelled weeklies
- elias: talk to Pim (ipng) about witnessing and sigsum policies
- elias: deploy mldsa keys for glasklar witness group
- mw: deploy mldsa44 keys with elias
- warpfork: new year's resolution (in advance) is get my publish pipeline wrangled
- nisse: get mldsa support into sigsum-key
- florian: Get mldsa and sigsum-v1.1 merged in sigmon.
- gregoire: sigsum v1.1 in sigsum-rs.
- quite: /checkpoint work

## Other

- few more words about tta's rate limit things?
  - Support burst submitters?
- elias: regarding Sigsum built-in policies:
  - some witnesses may want to roll keys, how do we handle that?
    - should sigsum-generic-* policies be time limited?
    - should we add another kind of policy besides sigsum-generic-*
      - something like "sigsum-timelimited-*" or "sigsum-shortterm-*"?
      - the idea would be that for such a policy there is a "end date"
        set already because the policy include witness keys that
        should only be used until a given date
  - will discuss witnessing and policy things with Pim on Thursday
- some of the discussion about code points and algo indicators is reminescent of the "multiformats" efforts...
  - what could we learn from that?
  - it was a glorified csv file.  (that's not an insult, necessarily.)
    - literally: https://github.com/multiformats/multicodec/blob/master/table.csv
  - it did end up using varints.
    - this actually made some spicy discussions about performant
      parsers sometimes, because it means non-fixed sizes. (may not be
      relevant in all scenarios.)
    - they combined *every* kind of algo (hash, sign, etc) in one numberspace, which made it grow into this even faster.
    - they listed *every* kind of blake2 parameterization... maybe don't do this.
    - tl;dr they grew into needing varints *fast* and it's not clear
      if that's really necessary or was a series of choices that (in
      hindsight) we can call unforced errors, and... not repeat.
    - a whopping 659 entries in that table today, so, did it really
      need more than one byte? yes. more than two? not even close. so
      varint? evidentally not required.
- gregoire: gk policy for prod witness?
  - rgdd: Defer to witness network prod-list (or other list, not blocking on prod list)?
- gregoire: git.glasklar.is robots.txt
