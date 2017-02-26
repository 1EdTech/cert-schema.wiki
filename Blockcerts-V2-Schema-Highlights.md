# OBI v2 alignment

When the blockcerts standard was originally developed, OBI v1.1 was the current Open Badges standard. A key blockcerts requirement was embedding much of the certificate content in the certificate (as opposed to URLs), so that the cryptographic hash of the content could be verified.

We developed the blockcerts v1.1 and v1.2 standards with guidance from the Open Badges team, who simultaneously were developing the OBI v2 standard. OBI v2 was developed with use cases like blockcerts in mind, and includes standards that would benefit the blockcerts schema.

[See details in the Github Issue](https://github.com/blockchain-certificates/cert-schema/issues/23).

# Distinguish core Blockcerts concepts and schemas for use across domains

This facilitates use of Blockcerts in different contexts, where Open Badges vocabulary may not be relevant.

The core Blockcerts components are related signing and verification of Blockchain-based Certificates, independent of domain. These would also be OBI compatible, bridged through use of Open Badge Extensions.

[See details in the Github Issue](https://github.com/blockchain-certificates/cert-schema/issues/23).

# In general, formalize schema/standard elements that were implied, and allow them to vary

**Important** : the biggest weakness of the previous schema/standard versions was that too many of the critical aspects were implied (such as verification steps), which makes it harder to adapt the standard across different blockchains, domains. In general, formalizing AND generalizing allows us to future-proof the standard.

Most significantly, this affects the Blockcerts schema and standards for:

- Verification and Signing
- Revocation

## Verification and Signing

Verification and signature should be explicit and allowed to vary, to support (at least) differing choices of:

- proof types, e.g. Proof of Publication, Chainpoint
- crypto key types
- blockchain
- domain-specific concerns

We will not add reference implementations for any of the variations described above. The goal is to help make the blockcerts standard more portable across domains, blockchains, etc, in response to community requests.

Eventually we'd like to rely on IPFS/IPNS for storage of certain certificate elements, but that&#39;s premature for this phase of the standard. Instead, ensure we can future-proof to allow.

We are also updating the standard to ensure at issuing, view, and verifying time, all properties have been mapped at property in the JSON-LD context. Verification should warn (at least) or fail if there are additional properties. This is because of dropping of unmapped properties during JSON-LD canonicalization. Also we are following up with JSON-LD standards team to discuss for the benefit of the community.

## Revocation

### Make revocation technique explicit

The help future-proof the standard, revocation should be explicit and allowed to vary. Possible implementations include a revocationList URI, smart contract, IPFS/IPNS. This facilities cross-blockchain implementations, allowing, for example, implementation of revocation as a smart contract in Ethereum. 

This will not provide a reference implementation of alternate revocation techniques (smart contract, IPNS).

### Change the default implementation

Before V2, revocation was implicitly (not specified in the schema) defined as spending certain outputs. As of V2, the revocation technique will be replaced with the OBI standard of an issuer-hosted URI with revoked certificates.

There were many practical reasons for the change of the default implementation, described in the links below.

This has additional benefits:

- Fixed cost, independent of batch size
- Addresses UTXO bloat concerns
- Frees up recipient address to be any cryptographic public key
- More easily portable to other blockchains


See details in the following Github issues:

- [https://github.com/blockchain-certificates/cert-schema/issues/25](https://github.com/blockchain-certificates/cert-schema/issues/25)
- [https://github.com/blockchain-certificates/cert-schema/issues/24](https://github.com/blockchain-certificates/cert-schema/issues/24)
- [https://github.com/blockchain-certificates/cert-schema/issues/27](https://github.com/blockchain-certificates/cert-schema/issues/27)