# OOAS: Open Operator Attestation Standard

Version 0.2-draft. Specification license CC BY 4.0.

## 1. Purpose

A signed, expiring, revocable statement by a Solana validator operator about a control it claims to operate, verifiable by anyone with the operator's public key and no account with anyone.

## 2. Scope

Operational and security controls: key custody and rotation, backup and recovery, patching, monitoring and alerting, continuity, change control, legal identity, infrastructure location.

Out of scope: leader-slot conduct (ordering, MEV, extraction). That is the Operator Register's subject, and OOAS does not duplicate it.

## 3. Attestation document

JSON, canonicalized per RFC 8785 before signing.

```json
{
  "ooas_version": "0.1",
  "subject": {
    "vote_account": "<base58>",
    "identity": "<base58>"
  },
  "claims": [
    {
      "id": "<control id from the registry, section 5>",
      "assertion": "<short statement in plain words>",
      "evidence_hash": "<sha256 hex of the supporting document, or null>",
      "issued_at": "<RFC 3339 UTC>",
      "expires_at": "<RFC 3339 UTC>",
      "attester": {
        "kind": "self | third_party",
        "pubkey": "<base58, null when self>",
        "name": "<display name, null when self>",
        "signature": "<base58 Ed25519 over the canonical claim, null when self>"
      }
    }
  ],
  "issued_at": "<RFC 3339 UTC>",
  "signature": {
    "signer": "identity | withdraw_authority",
    "pubkey": "<base58>",
    "value": "<base58 Ed25519 over the canonical document minus this field>"
  }
}
```

Rules:
- A claim with `attester.kind = "self"` is self-attested. Verifiers must label it as such and must never present it as third-party verified.
- A claim with `attester.kind = "third_party"` carries the attester's own signature over the canonical claim, plus the operator's document signature. Both must verify.
- `expires_at` is required on every claim. A claim past expiry is reported as expired, never as valid.
- The document signature is by the validator identity key or the vote account's withdraw authority. The verifier confirms the key matches on-chain.

## 4. Revocation

A signed tombstone:

```json
{
  "ooas_version": "0.1",
  "revokes": "<sha256 hex of the canonical attestation document>",
  "claim_ids": ["<id>", "..."],
  "reason": "<optional>",
  "issued_at": "<RFC 3339 UTC>",
  "signature": { "signer": "...", "pubkey": "...", "value": "..." }
}
```

An empty `claim_ids` revokes the whole document.

## 5. Control registry

Format: `<domain>.<control>`, lowercase, dot-separated. Adding or renaming a control is a versioned change to this file.

Control IDs are stable once published. `rcm_ref` points at the the NORS Solana Risk & Control Matrix v2.0 (Perihelion edition), an adaptation of the NORS Risk Control Matrix (NORS is credited as the source framework and does not endorse this adaptation). Controls marked "none" have no matrix source.

| id | rcm_ref | meaning | typical evidence | self-attestable |
|---|---|---|---|---|
| infra.location_asn | M-1a | primary node location, ASN, hosting provider as disclosed | gossip, ASN lookup | yes, on-chain verifiable |
| infra.client_version | A-1c, C-1a | validator client and version; upgrades within the staggered window | gossip version, upgrade log | yes, on-chain verifiable |
| ops.vote_performance | A-1a, A-2a | skip rate and consensus participation against the service level | epoch stats export | yes, on-chain verifiable |
| ops.monitoring_alerting | I-4a, S-1a | external monitoring with alert routing to a reachable person | status page URL, probe config hash | yes |
| ops.governance_participation | M-6a | voted or abstained in every open protocol-change round | vote tx signatures | yes, on-chain verifiable |
| ops.patch_cadence | C-1a, S-5a | OS and client patch policy; no overdue critical patch at period end | runbook hash, patch log | yes |
| ops.incident_reporting | S-1c | delegator-affecting incidents reported within the agreed window | incident report hashes | yes |
| custody.withdraw_authority_model | K-1c, K-2a, K-2b | how the withdraw authority is held (hardware, multisig, custodian) | signed statement, multisig address | no, needs third party |
| custody.key_rotation | K-1a, K-1d | identity and vote key rotation policy and last rotation date; BLS public key re-registered after any authorized-voter rotation | on-chain history | yes |
| continuity.incapacity_bridge | M-2a, D-1a | named backup operator and current handoff procedure | letter of instruction hash | no |
| continuity.config_backup | K-1e, S-1e | off-node config and script backup with restore test date | manifest hash, restore log | yes |
| commercial.commission_disclosure | M-3a | commission and MEV revenue-share settings; change notice period | on-chain config, announcement URL | yes, on-chain verifiable |
| commercial.stake_source_disclosure | M-5a | stake sources and related-party delegation | stake account list, signed statement | no |
| legal.entity | ELC-4a | legal entity, jurisdiction, signatory; bond or insurance in force | registry document hash | no |
| consensus.admission | A-1d | BLS public key matching the authorized voter is registered; validator admitted every epoch in the period | vote account BLS key, admitted-set records | yes, on-chain verifiable |
| consensus.vote_account_funding | A-1a | vote account held above rent-exempt minimum plus the Validator Admission Ticket in force, every epoch in the period | balance history, admission records | yes, on-chain verifiable |
| consensus.single_active_identity | A-1b | staked identity running on exactly one node; failover under a documented procedure for the current client release; no duplicate-block report | failover log, duplicate-block query | yes |
| custody.key_inventory | K-1a | key inventory complete and reconciled to on-chain authorities on the stated date | reconciliation record hash | yes |
| custody.no_client_authority | M-4a | operator holds no stake or withdraw authority over any client or depositor stake account | stake-account authority query | yes, on-chain verifiable |
| continuity.breakglass_separation | K-1e | emergency server access and funds authority held by different people; last end-to-end test date | break-glass test record hash | no |
| continuity.hosting_second_contact | M-2b | a second person has standing on each hosting account | provider contact list hash | yes |
| infra.operating_party | M-1a | party that operates the node day to day, where different from the operator | signed statement | no |
| infra.domain | none | domain bound to the vote account for publication and discovery (section 6) | signed claim, DNS | yes |
| commercial.no_pay_for_stake | M-3a | nothing offered or accepted in exchange for stake | signed statement | no |

Changes in 0.2: `rcm_ref` values now point at the v2.0 matrix (Alpenglow edition) instead of the 36-control source; the `ops.vote_performance` and `custody.key_rotation` meanings were updated for Alpenglow; ten IDs were added; `infra.domain`, which section 6 already relied on, is now registered. No published ID was renamed or removed.

### 5.1 Reserved: stake pool claims

Reserved for a future version, not yet valid in documents. These IDs describe a stake pool rather than a vote account: `pool.authority_inventory`, `pool.change_control`, `pool.admission_policy`, `pool.transition_policy`, `pool.delegation_methodology`, `pool.allocation_disclosure`, `pool.member_monitoring`, `pool.concentration`, `pool.operations_monitoring`, `pool.dependencies`, `pool.reporting`, `pool.conflicts`, `pool.no_pay_for_stake` (matrix refs P-1a to P-7a).

They are reserved rather than active because two things are not yet specified:

- a `subject` field for a pool address in section 3;
- a signing model for pool authorities held by a multisig. A multisig vault cannot produce an off-chain Ed25519 signature, so the spec must define a pool attestation key that the multisig authorizes on-chain.

The same gap applies today to `signature.signer = "withdraw_authority"` when the withdraw authority is a multisig.

## 6. Publication and discovery

Published at `https://<domain>/.well-known/solana-operator-attestation.json`. The domain is bound to the vote account by an `infra.domain` claim signed by the identity key, so a verifier can go from vote account to document with no central registry.

Optional notarization: the document's sha256 may be written to a Solana Attestation Service attestation with the canonical JSON on Arweave. This is the Operator Register's pattern; adopting it means an OOAS document can be referenced from a Register record and vice versa.

## 7. Verification

Given a vote account:
1. Read identity and withdraw authority from the vote account on-chain.
2. Resolve the domain claim, fetch the document.
3. Canonicalize, verify the document signature against the on-chain key.
4. For each claim: check expiry; verify the third-party signature if present; check for a revocation tombstone.
5. Return per-claim status: `valid`, `valid_self_attested`, `expired`, `revoked`, `signature_invalid`, `unsigned`.

Never a single pass/fail score.

## 8. On-chain registry mapping

The `allowlist` program in `Digitalenergyllc/permissioned-token` stores the same semantics on-chain: a Registry per subject with one attester, Entry per claimant with `expires_at` and `revoked`. An on-chain entry corresponds to one claim with `attester.kind = "third_party"` where the attester is the registry's attester key.

## 9. Prior art

- Operator Register (Extol): conduct attestations with oracle evidence, SAS + Arweave notarization. OOAS covers controls, not conduct, and uses the same notarization pattern so the two can reference each other.
- Solana Attestation Service: the notarization primitive.
- RFC 8785 JSON Canonicalization Scheme: signing input.
