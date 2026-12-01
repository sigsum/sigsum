# Sigsum weekly

  - Date: 2026-12-01 1215 UTC
  - Meet: https://meet.glasklar.is/sigsum
  - Chair: gregoire
  - Secretary: elias

## Agenda

  - Hello
  - Status round
  - Decisions
  - Next steps
  - Other (after the meet if time permits)

## Hello

  - elias
  - mw
  - gregoire
  - David
  - Wiktor
  - rgdd
  - florolf
  - nisse
  - tta
  - filippo
  - warpfork

## Status round

  - rgdd: started on the upcoming roadmap
    - https://git.glasklar.is/sigsum/project/documentation/-/merge_requests/157
    - need to add the concrete activities, goal -- work towards decision next week
    - want input from everyone, please tell rgdd
      - will circulate in matrix room
    - things that may be included:
      - more witnesses for builtin sigsum policy
      - spec work
  - rgdd: there's now a readme and some scripts for looking at witness-g1 metrics
    - https://git.glasklar.is/glasklar/services/witnessing/-/blob/main/g1.witness.glasklar.is/metrics.md
      - script for computing uptime number, and making some plots
  - tta: demo day in Berlin went fine, it was a nice day!
  - tta: FOSDEM 2027 dev room on archives
    - https://aldm-devroom.github.io/cfp/
    - said "no, except if a slot frees up" to ATrans talk proposal
    - will go to FOSDEM anyway and talk to all the people there
  - tta: next steps for ATrans is sleep^W^W specs, docs, manual, etc
    - arxiv records are being submitted, still rough on the edges, ex:
      https://search.archive.rip/2503.13451
      https://search.archive.rip/40a0eac0da059cb4f
    - started to download 30TB of URL+sha1 from common crawl
      - should be able to build a nice whole-web oracle
      - will need more disk space (I have 35TB and ArXiv ate 15TB)
  - filippo: a lot going on in the world of cryptography
    - getting all ducks in a row for MTC ecosystem
      - includes MLDSA witnesses, HSMs and more
    - main focus on PQ (post quantum)
  - nisse: q for filippo:
    - how does tessera posix backend behave in case of crash or full disk?
      - filippo: I'd be suprised if it was not crash proof, not sure about full disk
      - filippo: worth checking
      - rgdd: is anyopne running the posix backend in production?
        - filippo: yes, I think ipng (pim) through tesseract
          - they have one log on tesseract and one log on sunlight
          - tesseract is probably the most production-ready thing on top of tessera
          - filippo: they seem to believe in the posix backend a lot
            - partly because they only have that one
        - rgdd: but your MTC log does not use tessera?
          - filippo: no, because there are two logs
            - also because I prefer my own code (sunlight)
            - but tessera is good also
          - rgdd: context: we are considering the next version of sigsum log software
            - filippo: probably a good choice to reuse code from tessera
            - filippo: tessera has implemented support for replication at least for some backends (not sure if it's supported for posix backend)
    - filippo: there is the MLDSA thing in litewitness (torchwood repo)
  - nisse: since last week there are poc sigsum v2 servers up and running
    - http://poc-v2.test.sigsum.org:2001/checkpoint, down at the moment :-(
    - continuing work related to sigsum v2
      - adding things in sigsum-go library
  - mw: will focus on sign-if-logged now
  - florolf: looking onto integrating sigsum v1.1 support in sigmon
    - tried integrating c2sp implementation of things, but got into trouble
      - hope to get that finished soon
      - also played with sigsum-rs and it's very nice!
  - David: have not yet thought about integrating tlogs in Signstar (https://signstar.archlinux.page/) but want to change that
  - David: considering adding sigsum support in Signstar
  - David: need to finish some things like backups until end of february

## Decisions

  - Adding a "Distinguished contributors" list on the sigsum web page?
    - https://git.glasklar.is/sigsum/project/documentation/-/merge_requests/155
    - listing people who are somehow affiliated with the sigsum project
    - trying to do this in the simplest form possible
    - acknowledge people with a list on the website
    - main motivation to do this now is that it could help people get funding
      - for some project applications it might help
    - considered calling it "core contributors" or "distinguished contributors"
    - some worry about administration overhead from keeping the list up to date
    - starting simple so that there is not much admin overhead
    - nisse: makes sense. in future there could also be "past contributors"
    - rgdd: ok I will prepare a decision for next weekly

## Next steps

  - rgdd: finalize roadmap and circulate on matrix
  - rgdd: make a list of the changes we'd like to commit to identity-based leaf
  - rgdd: make 1st list of distinguished contributors, circulate for weekly
  - nisse: more of the same, Sigsum v2 work. also extra meetings in office this week
  - florolf: trying to get sigsum v1.1 working
  - elias: joining the meetings in the glasklar office this week, and then working on the deployment of the glasklar witness group
  - mw: sign-if-logged
  - tta: sleeping. Also have admin work after funding period, and documenting things.
  - David: reading documentation if we have time, although still other stuff that needs to be done
    - we are mostly in Rust land, interesting to find out where the stack is that there
      - gregoire: you can talk to be, I did a small sigsum rust thing

## Other

  - rgdd: related to Signstar, do you have links that you would like us to look at?
    - then we could look at those before your visit to Stockholm
    - elias will write on matrix and figure out dates when we can meet
  - florolf: I'm struggling to understand what Signstar is for, why is it done etc.
    - high-level documentation describing that?
    - David: we want to have a solution that is administratable by a group of people who are not in the same space, but at the same time not giving a single person the key to everything
      - florolf: so the intent is to use this to secure package management?
        - it's general but we (arch Linux) will use this to sign package repositories
          - Wiktor: the RFC (https://rfc.archlinux.page/0059-automated-digital-signing-of-os-artifacts/) might have more background info?
            - florolf: the RFC looks great, thank you!
