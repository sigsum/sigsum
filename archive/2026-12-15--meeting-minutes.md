# Sigsum weekly

  - Date: 2026-12-15 1215 UTC
  - Meet: https://meet.glasklar.is/sigsum
  - Chair: nisse
  - Secretary: elias

## Agenda

  - Hello
  - Status round
  - Decisions
  - Next steps
  - Other (after the meet if time permits)

## Hello

  - elias
  - nisse
  - florolf
  - quite
  - mw
  - rgdd
  - gregoire
  - david
  - filippo

## Status round

  - tta: (can't make it today due to %traveling%)
  - tta: need to create a new talk for Archive Transparency ft. Sigsum at FOSDEM: https://fosdem.org/2027/schedule/event/fosdem-2027-11175-how-to-build-an-archival-notary-with-foss-and-cryptography-we-own/
  - tta: continuing to submit leaves under the rate limit in the background 
  - rgdd: we're getting ~close to make an initial merge of idleaf-tlog
    - https://github.com/C2SP/C2SP/pull/244
    - previously there was a draft called ~"identity based leaf"
  - rgdd: fyi: general@ and announce@ available at lists.transparency.dev
    - https://lists.transparency.dev/mailman3/postorius/lists/
      - feel free to sign up for the lists there!
    - fyi: expect circulation of drafty governance doc soon at tsc@
  - elias: mldsa44 soft keys added for Glasklar's witness group g1.witness.glasklar.is
    - https://git.glasklar.is/glasklar/services/witnessing/-/blob/main/g1.witness.glasklar.is/about.md
    - https://lists.glasklarteknik.se/mailman3/hyperkitty/list/sigsum-witness-operations@lists.glasklarteknik.se/thread/HUXHSLRRJ6MUBMI4CALMG5TM526UXOTL/
  - elias: discussed with Pim (ipng) about witnessing and policy
    - status here: planning to write an about page that contains the info we need to move forward with adding pim
    - question: key rotation, what happened wrt. that?
    - elias explained that it's a bit difficult if witnesses have many different rotation policies, but he still thinks there should be rotation but doesn't have to be every year. OK to do it every 3y (so it's the max time the key can be used). Probably it's long enough for our purposes. Not decided for now, but if we think it is long enough time to add such a witness in the sigsum-generic policy (which so far doesn't have an explicit stop policy), perhaps we can do that. Or we can do a new policy with a different name, which has an explicit end date. But 3y -> far off in the future, so should be managable.
  - gregoire: working on sigsum v1.1 in Rust
  - quite: sidequest around system-transparency
  - quite: finished checkpoint endpoint
  - florolf: cleaned up Sigsum v1.1 support in Sigmon and merged that
  - florolf: tested checkpoint with mldsa
  - florolf: tools converting policy files
  - filippo: there were changes to litewitness, tag v0.11.0
  - filippo: lots of MTC
  - filippo: updated Sunlight witness to support key rotation
    - getting it more productionised for mldsa keys
    - preparing production witness with mldsa
    - considering HSMs vs USB armory devices
  - filippo: go checksum database has mldsa keys now
    - bort old key and new key will be used now
    - rgdd: when will we get witnessing for the go checksum database?
  - filippo: transparency.dev meeting
  - filippo: using yubikey ssh agent for mldsa via hybrid
    - filippo: there is a beta yubikey with mldsa
  - filippo: merkle tree certificates (MTC) mirror ecosystem is doing quite well
    - rgdd: if we could get one or two of those mirrors to join witness-network.org that would be great!
  - mw: worked on the mldsa keys for Glasklar's witness deployment
  - mw: reading up on post-quantum PGP stuff
  - david: visiting Stockholm now
  - david: discussed integration of Sigsum in the Signstar project
    - interesting prospect
    - there are some interesting monitoring questions to be solved
    - will not be able to work on that right now but possibly second half of 2027
  - david: voa - lookup directory for ways of verifying things in a operating system
    - https://voa.archlinux.page/
    - discussed how Sigsum support could be added in voa
  - nisse: working on Sigsum v2 prototype
  - nisse: refactoring in sigsum-go to prepare for mldsa support

## Decisions

  - None

## Next steps

  - rgdd: take care of witness-network.org participation requests
  - david: create some tickets to document the stuff we talked about (Sigsum+Signstar)

## Other

  - note: next week meeting as normal, then 2 weeks break, then normal meetings again
  - use Geomys production witness in a builtin Sigsum policy?
    - depends, should hardware keys be used directly?
      - could be better to deploy something, so you have something in case hardware keys take longer?
    - it would also be nice to have witnesses to add to the witness-network.org prod witness list
    - filippo: will probably aim for deploying soon then
    - similar decision to make regarding MTC
