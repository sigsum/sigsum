# PQ PGP on the tkey

On branches of sign-if-logged and tkey-sign-if-logged I have Ed25519 pgp
key generation on for the tkey working, and some uncommitted patches show
that signing a message using the TKEY is not too far away.

However recent events on the internet render that progress kind of sad,
if the general consensus is to move away from these signatures, us moving
_towards_ them feels wrong.

So I've been looking into how to get PQ signatures going for PGP on the TKEY.

What I'm looking to investigate is if now is a good time to put in the effort
for getting PQ PGP into sign-if-logged.

This is mostly based on RFC 9980, and https://tests.openpgp.io

## Requirements:

RFC 9980 defines a post-quantum public key algorithm extension for the
OpenPGP protocol, extending RFC 9580.

Relevant for sign-if-logged, it defines composite public key signatures based
on ML-DSA, and SLH- DSA as a standalone public key signature scheme.

```
From RFC 9980, section 2.1.  Algorithm Specifications:

   For signatures, the following (composite) signature schemes are
   specified:

          +====+====================+=============+=============+
          | ID | Algorithm          | Requirement | Definition  |
          +====+====================+=============+=============+
          | 30 | ML-DSA-65+Ed25519  | MUST        | Section 5.2 |
          +----+--------------------+-------------+-------------+
          | 31 | ML-DSA-87+Ed448    | SHOULD      | Section 5.2 |
          +----+--------------------+-------------+-------------+
          | 32 | SLH-DSA-SHAKE-128s | MAY         | Section 6.1 |
          +----+--------------------+-------------+-------------+
          | 33 | SLH-DSA-SHAKE-128f | MAY         | Section 6.1 |
          +----+--------------------+-------------+-------------+
          | 34 | SLH-DSA-SHAKE-256s | MAY         | Section 6.1 |
          +----+--------------------+-------------+-------------+

                Table 1: Signature Algorithm Specifications
```

Nettle, the crypto library in tkey-sign-if-logged, has support for some of
the signature schemes, and others are planned to be worked on during
spring 2027.

```
 +====================+=============+
 | Algorithm          | In Nettle   |
 +====================+=============+
 | ML-DSA-65          | Planned     |
 +--------------------+-------------+
 | Ed25519            | Yes         |
 +--------------------+-------------+
 | ML-DSA-87          | Planned(?)  |
 +--------------------+-------------+
 | Ed448              | Yes         |
 +--------------------+-------------+
 | SLH-DSA-SHAKE-128s | Yes         |
 +--------------------+-------------+
 | SLH-DSA-SHAKE-128f | Yes         |
 +--------------------+-------------+
 | SLH-DSA-SHAKE-256s | No          |
 +--------------------+-------------+
```

### Availability in other OpenPGP implementations

https://tests.openpgp.io lists output from the OpenPGP interoperability
test suite (at the time of writing this, version 0.1.0 (b924136) on
2026-12-14T17:53)

### Schemes Nettle currently supports

The following tables come from https://tests.openpgp.io, here are
SLH-DSA-SHAKE-128s (which Nettle currently supports), and ML-DSA-65+Ed25519
(upcoming), which I suspect would be our first candidate for a composite
scheme.

These are the implementations listed at tests.openpgp.io:

```
P1  = Sequoia 2.6.0
P2  = rpgpie 0.13.1 (https://repology.org/project/rust:rpgpie/packages)
P3  = GopenPGP 3.5.2 (https://gopenpgp.org/)
P4  = OpenPGP.js 6.2.2
P5  = PGPainless 2.0.5
P6  = PGPy 0.6.0
P7  = rnp 0.18.1
P8  = Sq's GnuPG Chameleon 0.13.1
P9  = GnuPG 2.4.9 (upstream)
P10 = PHP Privacy 2.3.1
P11 = minipgp6 0.0.6
P12 = hOpenPGP 3.7.9
```

Detached Sign-Verify roundtrip with the v6 SLH-DSA-SHAKE-128s key with an
ML-KEM-768+X25519 subkey from Appendix A.5 of RFC9980.

(the ML-KEM-768+X25519 subkey is needed only for encryption and we could
create signing keys without it)

```
+-----------------------------------------------------------------------+
| Producer           | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
+====================+==================================================+
| 1 Sequoia     | ✗  |                                                  |
| 2 rpgpie      | ✓  | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗  | ✗  | ✗  |
| 3 GopenPGP    | ✓  | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗  | ✗  | ✗  |
| 4 OpenPGP.js  | ✗  |                                                  |
| 5 PGPainless  | ✗  |                                                  |
| 6 PGPy        | ✗  |                                                  |
| 7 rnp         | ✗  |                                                  |
| 8 Sq's GnuPG  | ✗  |                                                  |
| 9 GnuPG       | ✗  |                                                  |
|10 PHP Privacy | ✗  |                                                  |
|11 minipgp6    | ✗  |                                                  |
|12 hOpenPGP    | ✗  |                                                  |
+===============+=======================================================+
|               | ^^ Consumer                                           |
+-----------------------------------------------------------------------+
```

From the looks of this, what we can currently implement in terms of PQ for
PGP in  sign-if-logged is will only be consumed by `rpgpie` and `GopenPGP`
clients.

### Composite signatures (future support)

Looking at ML-DSA-65+Ed25519 support is still sparse (but better), neither
gnupg nor seqoia implements it.

```
+-----------------------------------------------------------------------+
| Producer           | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
+====================+==================================================+
| 1 Sequoia     | ✗  |                                                  |
| 2 rpgpie      | ✓  | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗  | ✓  | ✗  |
| 3 GopenPGP    | ✓  | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗  | ✓  | ✗  |
| 4 OpenPGP.js  | ✗  |                                                  |
| 5 PGPainless  | ✗  |                                                  |
| 6 PGPy        | ✗  |                                                  |
| 7 rnp         | ✗  |                                                  |
| 8 Sq's GnuPG  | ✗  |                                                  |
| 9 GnuPG       | ✗  |                                                  |
|10 PHP Privacy | ✗  |                                                  |
|11 minipgp6    | ✗  | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗  | ✓  | ✗  |
|12 hOpenPGP    | ✗  |                                                  |
+---------------+-------------------------------------------------------+
|               | ^^ Consumer                                           |
+-----------------------------------------------------------------------+
```

Tha same as above with the addition of `minipgp6`, which is--for what it's
worth--at version `0.0.6`.

### Signature sizes

```
RFC 9980 5.1.1.  EdDSA-Based Signatures

ML-DSA signature sizes

            +========================+===========+============+
            |                        | Ed25519   | Ed448      |
            +========================+===========+============+
            | Algorithm ID reference | 30        | 31         |
            +------------------------+-----------+------------+
            | Public key             | 32 octets | 57 octets  |
            +------------------------+-----------+------------+
            | Secret key             | 32 octets | 57 octets  |
            +------------------------+-----------+------------+
            | Signature              | 64 octets | 114 octets |
            +------------------------+-----------+------------+

               Table 6: EdDSA Parameters and Artifact Lengths
```

```
RFC 9980 5.1.2.  ML-DSA Signatures

          +========================+=============+=============+
          |                        | ML-DSA-65   | ML-DSA-87   |
          +========================+=============+=============+
          | Algorithm ID reference | 30          | 31          |
          +------------------------+-------------+-------------+
          | Public key             | 1952 octets | 2592 octets |
          +------------------------+-------------+-------------+
          | Secret (Private) key   | 32 octets   | 32 octets   |
          +------------------------+-------------+-------------+
          | Signature              | 3309 octets | 4627 octets |
          +------------------------+-------------+-------------+

             Table 7: ML-DSA Parameters and Artifact Lengths
```

```
RFC 9980 6.1.  The SLH-DSA Algorithms

   The following table lists the group of algorithm code points for the
   SLH-DSA signature scheme and the corresponding artifact lengths.
   This group of algorithms is henceforth referred to as "SLH-DSA code
   points".

   +=========+==================+==================+==================+
   |         |SLH-DSA-SHAKE-128s|SLH-DSA-SHAKE-128f|SLH-DSA-SHAKE-256s|
   +=========+==================+==================+==================+
   |Algorithm|32                |33                |34                |
   |ID       |                  |                  |                  |
   |reference|                  |                  |                  |
   +---------+------------------+------------------+------------------+
   |Public   |32 octets         |32 octets         |64 octets         |
   |key      |                  |                  |                  |
   +---------+------------------+------------------+------------------+
   |Secret   |64 octets         |64 octets         |128 octets        |
   |key      |                  |                  |                  |
   +---------+------------------+------------------+------------------+
   |Signature|7856 octets       |17088 octets      |29792 octets      |
   +---------+------------------+------------------+------------------+
```

### Signature generation

```
RFC 9980 5.2.2.  Signature Generation

   To sign a message M with ML-DSA + EdDSA, the following sequence of
   operations has to be performed:

   1.  Generate dataDigest according to Section 5.2.4 of [RFC9580]

   2.  Create the EdDSA signature over dataDigest with EdDSA.Sign() from
       Section 5.1.1

   3.  Create the ML-DSA signature over dataDigest with ML-DSA.Sign()
       from Section 5.1.2

   4.  Encode the EdDSA and ML-DSA signatures according to the packet
       structure given in Section 5.3.1
```

# Now what?

- Given the very limited set of clients that can acutually verify these
  signatures, how should we prioritize?
- It looks like regardless of what the tkey and signature-verifying-clients
  can work with, is that we need to fit larger signatures and generated keys
  into the wireformat.
  Reading a signature and key piece by piece will be required if we're using
  the current sized frames on the wire.
- General support for PQ in commonly used OpenPGP-clients seems far away
  from what I've gathered, maybe recent events has made things move faster
  elsewhere?
- Are there other signature schemes that would be worth investigating to
  move away from Ed25519? Does that even make sense since so much of sigsum
  is currently tied to Ed25519?

