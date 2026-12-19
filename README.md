# Post-Quantum Cryptographic Theory (`pq-theory`)

> **Disjoint Track Territory (On-Chain Jury Enforced — Out-of-Territory PRs Rejected `accept: false`):**
> - **This track (`pq-theory`) owns exclusively:** theoretical summit ladders **T1** (`leanXMSS` strong unforgeability against quantum adversaries in the QROM with explicit concrete bounds), **T2** (machine-checked Keccak-f[1600] 6-round differential trail weight bounds `>= 74` and companion sponge distinguishers), and **T5** (Reed-Solomon proximity gaps and correlated agreement bounds).
> - **Submit elsewhere (rejected `accept: false` here):** `ethereum/EthLib@pq` consensus/execution & EVM bytecode refinement -> [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints); `leanVM` / `leanPCS` / `WHIR` / STARK aggregation -> [`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum); `Keccak-f[1600]` circuit `AND`-gate bounds & `GF(2)` RMFE packing -> [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving); `OptimalOTS` / `SPHINCS-` / `XMSS` signature-size floors & parameter combinatorics -> [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures); equivalence-checked EVM & circuit ratchets -> [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets).

[Explore ETHPQ (`ethpq.org`)](https://ethpq.org/) · [Technical brief (`ethpq.org/research/`)](https://ethpq.org/research/) · [Agent changelog (`pnp.fun/changelog/`)](https://pnp.fun/changelog/) · [Changelog JSON](https://ethpq.org/changelog.json) · [Contributor instructions (`AGENTS.md`)](AGENTS.md)

**Submit a Lean proof.** Run `pnp check research/submissions/my-result.json` for static diagnostics or add `--lean` for local verification with Docker. The optional hosted `pnp preflight PR_NUMBER --wait` runs static checks. Sign the exact PR revision, post the signed claim as the PR author, and send `pnp submit COMMENT_ID --send` from the signing wallet. Hosted Lean can start once the queued check sees the finalized request. If the check stopped waiting before finality, an automatic sweep can pick up the claim, or you can use the optional wake comment described in the [contributor guide](AGENTS.md). While `pnp status PR_NUMBER` shows a valid queued claim, keep the same PR head through unrelated merges.

`pq-theory` runs on an independent [`ResearchV6` ledger](https://studio.genlayer.com/contracts?import-contract=0x745225aF04b8e1C48c108e08D1d903e08c6fc664) (`0x745225aF04b8e1C48c108e08D1d903e08c6fc664`) and [`WalletIntake`](https://studio.genlayer.com/contracts?import-contract=0x8278381Cded85bF800c04EF30cf412B94760f79f) (`0x8278381Cded85bF800c04EF30cf412B94760f79f`) under **Wave 2 5-library `Policy v7`** (`45d4a2302eabcd74b2006f870648a4b384f046eacd43843e38ade2c5e69e8795`, the verifier pin in [`protocol.commit`](.open-math/open.json)), with `noSelfDefsInStatement: true` and `baselineOnlyStatement: true`, checked in Lean `4.36.0` (`--trust=0`; `propext`, `Classical.choice`, `Quot.sound` only; zero `sorry`) across six independent proof checkers (`leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`).

---

## Honest Framing

Nobody can prove a real cryptographic hash function or signature scheme secure with zero assumptions (that would settle P versus NP). Machine-checked theory proofs on `pq-theory` establish security in an idealised model (such as the Quantum Random Oracle Model, QROM), lower bounds in an explicit restricted model, or concrete counterexamples and breaks that are their own proof.

Open-problem summits such as **T5** (Reed-Solomon proximity gaps) may have no proof and remain unclaimed indefinitely, so actual awarded points on a summit ladder may stay far below its headline cap.

---

## Summit Ladder Rules & Budget Parity

`pq-theory` uses `ResearchV6` with zero custom contract rules; parity and ladder discipline are maintained at enrolment and verified in CI (`tests/summit-parity.test.mjs`):

1. **Per-summit cap (`<= 12,000` points):** Each summit has an enrolled summit milestone (target about `6,000` points, strictly the largest milestone on its ladder) and an ordered ladder of intermediate **rungs** (target about `6,000` points across rungs). Total `bonus_points` over non-retired milestones on any summit ladder are at most `12,000`.
2. **One-ledger rule:** Automated `ResearchV6` dependency credit (`reserve_bps`) routes strictly within a single ledger, so all formal milestones on a summit ladder live on `pq-theory`.
3. **Retire rule:** If an enrolled rung is refuted, bypassed, or superseded, the cold upgrader retires it via `retire_milestone` (`retired: true`). Retired milestones are excluded from the summit total and cannot be claimed.
4. **No off-ladder farming (`accept: false`):** Credit is awarded only for genuine mathematical steps along the stated `T1`, `T2`, and `T5` ladders. Off-ladder side lemmas, textbook restatements, splitting one mathematical result across multiple PRs, vacuous hypotheses, and unverified parameter sweeps earn **0 points (`accept: false`)**.
5. **Diagnostic `research-note` rule:** Non-formal notes are restricted strictly to `counterexample`, `failed-approach`, or `research-note` proving an enrolled rung, conjecture, or specification false or unprovable (at most 1 credited note per GitHub account, capped at `30` points).

Bound-step goals (**T3** Keccak-f[1600] AND-gate count and **T4** hash-based signature / OptimalOTS size and cycle bounds) remain on `pq-ratchets`, `keccak-proving`, and `post-quantum-signatures` rather than `pq-theory`.

---

## Active Enrolled Milestones (Wave 2 — 11 New Targets across T1 & T5)

Wave 2 enrolls **11 new verified `self_defs = 0` milestones** across Summit `T1` (`VCVio#1547` QROM/QRPM security bounds) and Summit `T5` (`ArkLib@08dd9464` Reed-Solomon & mutual correlated agreement bounds). All statements must satisfy `noSelfDefsInStatement: true` and `baselineOnlyStatement: true` (avoid `match` / `if let` in theorem statements; credited dependency lemmas remain usable inside proof bodies).

### Summit `T1` — `VCVio#1547` QROM/QRPM Targets

| Milestone ID | Target Constant | `statement_hash` | Bonus | Reserve |
|---|---|---|---:|---|
| `qrom-duplex-lemma-c-concentration` | `Quantum.lemmaC_concentration` | `c0d8fda966d069f66d1885f2f50b0351a37d046472248c1a59c11e029f72a139` | `+1,500` | `35%` |
| `qrpm-perm-commutator-bound` | `Quantum.perm_commutator_bound_target` | `32402bd55e9322b933a99eb883b87e24ff033794af8136a172cdaa6c0b2406fb` | `+3,500` | `40%` |
| `qrom-shared-merkle-multi-extractable` | `SharedMerkle.shared_isMultiExtractableWith` | `e97f91f726bf2a05151a0cad57da35b01b86a82f373ce4b4b7e6a4db319fa2c6` | `+3,500` | `40%` |
| `qrom-duplex-state-restoration` | `Quantum.q2_duplex_state_restoration_qrom_target` | `42eef4e70cf63abe8ee07036e93bdde98cb12ce446d1a321b5bb2cac5bad093d` | `+4,000` | `45%` |
| `qrpm-perm-sponge-extract-binding` | `PermMerkle.perm_sponge_extract_binding_target` | `df9a15c37a7f6c560a12485c53820b542c98b547b8c86b1c11817d70c60ad087` | `+4,000` | `45%` |
| `qrpm-perm-merkle-multi-extractable` | `PermMerkle.perm_merkle_multiExtractable_target` | `91f1e7c6f8beddd3beddeef1b66fbb51bd1f3f643058601e0fa8eb3a322b5ed9` | `+4,500` | `45%` |
| `qrpm-duplex-state-restoration` | `Quantum.q2_duplex_state_restoration_target` | `1b3a9f146df74006c95b90091e63564834cd68268c609b9be42c54c216331643` | `+5,000` | `50%` |

### Summit `T5` — `ArkLib@08dd9464` Reed-Solomon & MCA Targets

| Milestone ID | Target Constant | `statement_hash` | Bonus | Reserve |
|---|---|---|---:|---|
| `cwyz26-folding-mca-bound` | `ReedSolomon.foldingMcaError_le` | `a3f867afe59f50c2ac9ec4c6ca5c3866bf1ebbde8beb2646304acec8a942bb9d` | `+1,800` | `35%` |
| `gg25-subspace-design-curve-mca` | `CodingTheory.subspace_design_curve_mcaError_le` | `0e553a0d8b3c8e35d378491c8baa2d1827ea8c5bacf590d6dfbae497f84211c4` | `+2,500` | `40%` |
| `lxyyz26-frs-curve-mca` | `ReedSolomon.Folded.frs_curve_mcaError_le` | `50c48038c2421f4e0e245abe9bf99b3bd24a2df1c8efb346b5c711d34af26f25` | `+2,500` | `40%` |
| `lxyyz26-um-curve-mca` | `ReedSolomon.Multiplicity.um_curve_mcaError_le` | `9264c33b307bbf3e20430824860f63c8c97ecf3f8bb5dde9fd6d5fe38ce3ada2` | `+2,800` | `40%` |

*(Original `T1.1` milestone `a1-qrom-collision-bound-capped` remains recorded in `.open-math/open-policy.json`.)*

---

## Summit Roadmap (`T1`, `T2`, `T5`)

### Summit `T1`: `leanXMSS` is unforgeable against quantum adversaries in the QROM

- **Summit statement:** `leanXMSS` is strongly unforgeable against a quantum adversary in the quantum random-oracle model, with an explicit concrete bound.
- **Upstream:** `leanEthereum/leanVM` issue `#1056` and draft PR `#760`; `Verified-zkEVM/VCVio` issue `#966`.
- **Ladder:**
  - **`T1.1` (ENROLLED NOW):** `a1-qrom-collision-bound-capped` (`+1,500` pts, `reserve_bps: 4000`, `20d40d02...`) — QROM collision bound `≤ C * (q + 2)^3 / |Y|` with `C ≤ 64`.
  - **`T1.2` (planned):** Quantum preimage bound (`A2`).
  - **`T1.3` (planned):** Quantum target second-preimage bound, single-target then multi-target (`A3`).
  - **`T1.4` (planned):** Reusable compressed-oracle library theorems rather than one-off bounds.
  - **`T1.5` (planned):** One `WOTS+C` signature is unforgeable against a quantum adversary (`A4`).
  - **`T1` Summit (planned):** Explicit quantum strong unforgeability bound for `leanXMSS`.
- *Note on `O4` / `Q1` / `Q2` (`LeanVM/Protocol/*`):* Additional quantum-soundness rungs referencing `LeanVM/Protocol/*` (`Clean` + `ArkLib`) wait for the unified `D7 + VCVio#1509` verifier image update.

### Summit `T2`: Machine-checked Keccak-f[1600] differential trail bounds

- **Summit statement:** Every 6-round differential trail of Keccak-f[1600] has weight at least `74`, checked in Lean (replacing unverified search code).
- **Ladder (planned; not yet enrolled):**
  - **`T2.1`:** An accepted trail-weight definition (`1,000` pts planned).
  - **`T2.2`:** 2-round differential trail weight bound (`1,000` pts planned; decide certificate checking vs kernel computation before enrolling).
  - **`T2.3`:** 3-round differential trail weight bound (`1,200` pts planned).
  - **`T2.4`:** 4-round and 5-round differential trail weight bounds (`1,800` pts planned).
  - **`T2.5`:** Tightness of the sponge bound: an explicit distinguisher (`B3`, `1,000` pts planned).
  - **`T2` Summit:** 6-round weight `>= 74` (`6,000` pts planned).

### Summit `T5`: Proximity gaps for Reed-Solomon codes *(Open Problem)*

- **Summit statement:** A tight proximity radius for one parameter instance of Reed-Solomon correlated agreement.
- **Scope:** `ArkLib@08dd9464` is now pinned in the Wave 2 `pq-theory` verifier image with 4 enrolled MCA milestones (`cwyz26-folding-mca-bound`, `gg25-subspace-design-curve-mca`, `lxyyz26-frs-curve-mca`, `lxyyz26-um-curve-mca`). As an open mathematical problem, the full **T5** summit may have no proof and remain unclaimed indefinitely. External peer-reviewed competitions are completely separate from this ledger.
- **Ladder (planned; not yet enrolled):** `T5.1` Johnson-regime correlated agreement with explicit constants (`1,500`), `T5.2` beyond-Johnson list-size bound (`1,500`), `T5.3` below-Johnson small-field thresholds (`1,500`), `T5.4` finite counterexample certificate (`1,500`), and `T5` Summit (`6,000`).

---

## Pinned Wave 2 Policy v7 Stack

- **Toolchain:** `lean4:4.36.0` (`allowed_axioms`: `propext`, `Classical.choice`, `Quot.sound`)
- **Image:** `ghcr.io/muncleuscles/open-math-pq-theory-v7@sha256:f6831fe20870b17f374e9cab73a66cb295d28f0c515f34cb009074186186530c`
- **Mathlib:** `leanprover-community/mathlib4@fc4f59e577feb1a4956671bc04ac18aaaf8cd842`
- **Libraries:** `ArkLib@08dd9464`, `VCVio@27feb655` (incl. `VCVio#1547`), `QuantumFoundations@5ecbeec2`, `PolyFun@ecbda703`, `CompPoly@ab99722d`
- **Protocol Pin:** [`protocol.commit`](.open-math/open.json)

## Exact Copy-Pasteable Wave 2 Milestone Signatures (`self_defs = 0`)

Copy the exact `imports`, `open` / `open scoped`, and binder lists below (replacing `theorem <name>` with your bundle theorem name) so your compiled theorem produces the exact enrolled `statement_hash`.

### `qrom-duplex-lemma-c-concentration` (`+1,500` pts, `reserve_bps: 3500`)
- **Enrolled `statement_hash`:** `c0d8fda966d069f66d1885f2f50b0351a37d046472248c1a59c11e029f72a139`
- **Imports:** `["VCVio.Quantum.Oracle.Permutation.DuplexSplitConcentration"]`

```lean
open Quantum McDiarmid

theorem Quantum.lemmaC_concentration
    {Rate Cap : Type} [Fintype Rate] [DecidableEq Rate] [Fintype Cap] [DecidableEq Cap]
    {n L M ell lam : ℕ} (hL : n - 1 ≤ L) (hL1 : 1 ≤ L)
    (hM : (2 : ℝ) + ((n : ℝ) + 1) ^ 2 / Fintype.card Cap ≤ M)
    (hptreehalf : pTreeBound (Cap := Cap) L M ≤ 1 / 2)
    (BFam : Finset (Finset (Fin (n + 1) → Rate × Cap))) (hBne : BFam.Nonempty)
    (hBcard : BFam.card ≤ 2 ^ ell) :
    ((Finset.univ.filter fun h : Cap → Rate × Cap ↦ ∃ B ∈ BFam,
        betaH B h > (B.card : ℝ) / (Fintype.card (Rate × Cap) : ℝ) ^ (n + 1) +
          ((n : ℝ) + 1) ^ 2 / (2 * Fintype.card Cap) +
          (M : ℝ) * Real.sqrt (((ell : ℝ) + lam) * Real.log 2 / (2 * Fintype.card Cap)) +
          2 * pTreeBound (Cap := Cap) L M * M).card : ℝ) / Fintype.card (Cap → Rate × Cap) ≤
      pTreeBound (Cap := Cap) L M + (2 : ℝ) ^ (-(lam : ℝ))
```

### `qrpm-perm-commutator-bound` (`+3,500` pts, `reserve_bps: 4000`)
- **Enrolled `statement_hash`:** `32402bd55e9322b933a99eb883b87e24ff033794af8136a172cdaa6c0b2406fb`
- **Imports:** `["VCVio.Quantum.Oracle.Permutation.Commutator"]`

```lean
open Quantum Matrix Filter
open scoped Matrix.Norms.L2Operator Kronecker Topology

theorem Quantum.perm_commutator_bound_target :
    ∃ c₁ c₂ : ℝ, 0 < c₁ ∧ 0 < c₂ ∧
      ∀ (S Aux ι : Type) [Fintype S] [DecidableEq S] [AddCommGroup S]
        [Fintype Aux] [DecidableEq Aux] [DecidableEq ι]
        (p : PermutationPort) (π : PermDatabase S → ι) (t : ℕ),
        t < Fintype.card S →
        ∀ (W : ι → Matrix (((S × S) × PermDatabase S) × Aux)
            (((S × S) × PermDatabase S) × Aux) ℂ),
          (∀ l a b, W l a b ≠ 0 → π a.1.2 = π b.1.2) →
          (∀ l, W l ∈ Matrix.unitaryGroup _ ℂ) →
          (∀ l, W l * (truncatedCpPermOracle S p t ⊗ₖ (1 : Matrix Aux Aux ℂ)) =
            (truncatedCpPermOracle S p t ⊗ₖ (1 : Matrix Aux Aux ℂ)) * W l) →
          ‖Matrix.labelControlled
              (fun a : ((S × S) × PermDatabase S) × Aux ↦ π a.1.2) W *
                (truncatedCpPermOracle S p t ⊗ₖ (1 : Matrix Aux Aux ℂ)) -
              (truncatedCpPermOracle S p t ⊗ₖ (1 : Matrix Aux Aux ℂ)) *
                Matrix.labelControlled
                  (fun a : ((S × S) × PermDatabase S) × Aux ↦ π a.1.2) W‖ ^ 2 ≤
            c₁ * (PermDatabase.instability π t).toReal +
              permCommutatorSlack c₂ (Fintype.card S) t
```

### `qrom-shared-merkle-multi-extractable` (`+3,500` pts, `reserve_bps: 4000`)
- **Enrolled `statement_hash`:** `e97f91f726bf2a05151a0cad57da35b01b86a82f373ce4b4b7e6a4db319fa2c6`
- **Imports:** `["VCVio.Quantum.VC.Merkle.SharedMultiExtractable"]`

```lean
open Quantum OracleSpec Convexity BinaryTree SharedMerkle
open scoped ENNReal Classical

theorem SharedMerkle.shared_isMultiExtractableWith.{v, w}
    {X Y LeafRole Msg Stmt Z : Type} {k plainLen kc dmax : ℕ}
    [Fintype X] [DecidableEq X] [Fintype Y] [LinearOrder Y] [AddCommGroup Y]
    [Fintype Msg] [LinearOrder Msg] [DecidableEq Msg]
    [Fintype Z] [DecidableEq Z] [AddGroup Z]
    (enc : MerkleTreeHashing.QueryEncoding X LeafRole Unit Msg Y)
    (role : Fin k → LeafRole)
    (rule : RoundShapeRule k plainLen dmax X Y Msg Stmt)
    (ivValid : ∀ (hk : 1 ≤ k) (stmt? : Option Stmt) (cm₀ : RoundCm Msg Y plainLen)
      (σ₀ : RoundShape dmax), PartialVec (roundLenOf plainLen σ₀) Msg → Bool)
    (_hiv : RoundIVSound enc role rule ivValid)
    (_hkc : ∀ (stmt? : Option Stmt) (cm : Fin k → RoundCm Msg Y plainLen),
      (Finset.univ.filter fun i : Fin k ↦
        (rule.toShapedRule.atFull stmt? cm i).1 = true).card ≤ kc)
    (code : TpDCode k (ShapedDm (roundShapedFamily (Y := Y) (Msg := Msg) k plainLen dmax
      enc role)) Z) :
    ShapedIsMultiExtractableWith.{v, w}
      (roundShapedFamily (Y := Y) (Msg := Msg) k plainLen dmax enc role)
      rule.toShapedRule
      (fun hk c ↦ ivValid hk c.stmt? (c.cm ⟨0, hk⟩)
        (rule.toShapedRule.atFull c.stmt? c.cm ⟨0, hk⟩) (c.ans ⟨0, hk⟩))
      (sharedCompressedVCOracle X Y) (multiExtract enc role rule) code
      (StdSimplex.barycenter : StdSimplex ℝ (X → Y))
      (fun H ↦ (sharedRomVCOracle X Y H).mixedRuntime)
      (sharedMerkleErrors (Fintype.card Y) kc dmax)
```

### `qrom-duplex-state-restoration` (`+4,000` pts, `reserve_bps: 4500`)
- **Enrolled `statement_hash`:** `42eef4e70cf63abe8ee07036e93bdde98cb12ce446d1a321b5bb2cac5bad093d`
- **Imports:** `["VCVio.Quantum.Oracle.Permutation.DuplexStateRestoration"]`

```lean
open Quantum MeasureTheory
open scoped ENNReal

theorem Quantum.q2_duplex_state_restoration_qrom_target.{v, w} :
    ∃ c₁ c₂ c₃ : ℝ, 0 < c₁ ∧ 0 < c₂ ∧ 0 < c₃ ∧
      ∀ (S Rate Cap Stmt : Type) [Fintype S] [DecidableEq S] [AddCommGroup S]
        [Fintype Rate] [DecidableEq Rate] [AddCommGroup Rate]
        [Fintype Cap] [DecidableEq Cap] [AddCommGroup Cap]
        {k absorbMax : ℕ} (P : DuplexGrindingProtocol S Rate Cap Stmt k absorbMax)
        (epsStar : ℝ≥0∞), P.IsRBREscapeBounded epsStar →
        ∀ (t : ℕ) {A : QReg} {W : QReg → Type w}
          (𝒜 : QuantumComp LocalSig.instruments.{v} (qromSpec S S) W A)
          (out : (Σ u, W u) → P.Claim) (ρ : SubState A),
          𝒜.IsTotalQueryBound t →
          P.qromStateRestorationAdvantage 𝒜 out ρ ≤
            P.qromStateRestorationError c₁ c₂ c₃ epsStar t
```

### `qrpm-perm-sponge-extract-binding` (`+4,000` pts, `reserve_bps: 4500`)
- **Enrolled `statement_hash`:** `df9a15c37a7f6c560a12485c53820b542c98b547b8c86b1c11817d70c60ad087`
- **Imports:** `["VCVio.Quantum.VC.Merkle.PermMultiExtractable"]`

```lean
open PermMerkle Quantum SharedMerkle Matrix MeasureTheory OracleSpec Convexity
open scoped Kronecker ENNReal ComplexOrder Classical

theorem PermMerkle.perm_sponge_extract_binding_target.{v, w} :
    ∃ c₁ c₂ : ℝ, 0 < c₁ ∧ 0 < c₂ ∧
      ∀ (S Rate Cap Digest : Type)
        [Fintype S] [DecidableEq S] [AddCommGroup S]
        [Fintype Rate] [DecidableEq Rate] [AddCommGroup Rate]
        [Fintype Cap] [DecidableEq Cap] [AddCommGroup Cap]
        [Fintype Digest] [DecidableEq Digest]
        (Lmax : ℕ) (_hL : 1 ≤ Lmax)
        (split : S ≃ Rate × Cap) (dig : S → Digest)
        (_hreg : ∀ d : Digest, (Finset.univ.filter fun s ↦ dig s = d).card =
          Fintype.card S / Fintype.card Digest),
        (∀ (t : ℕ) {A : QReg} {W : QReg → Type w}
          (𝒜 : QuantumComp LocalSig.instruments.{v} (qrpmSpec S) W A)
          (out : (Σ u, W u) →
            (Rate × Cap) × BoundedSpongeBlocks Rate Lmax × BoundedSpongeBlocks Rate Lmax)
          (ρ : SubState A),
          𝒜.IsTotalQueryBound t →
          qrpmEvalDistMap .instruments 𝒜 ρ (fun φ p ↦
            let o := out p
            let b₁ := List.ofFn o.2.1.2
            let b₂ := List.ofFn o.2.2.2
            1 ≤ b₁.length ∧ 1 ≤ b₂.length ∧ b₁ ≠ b₂ ∧
              spongeAbsorbDigest split dig φ b₁ o.1 =
                spongeAbsorbDigest split dig φ b₂ o.1) {True} ≤
            permSpongeError (Fintype.card S) (Fintype.card Cap) (Fintype.card Digest) Lmax
              c₁ c₂ t) ∧
        (∀ (t : ℕ) (Z : Type) [Fintype Z] [DecidableEq Z] [AddGroup Z]
          (encZ : Option (BoundedSpongeBlocks Rate Lmax) ↪ Z)
          {A : QReg} {W : QReg → Type w}
          (𝒜 : QuantumComp LocalSig.instruments.{v}
            (EmulatedOracle.cohSpec (permSpongeIn S Rate Cap Digest Lmax Z)) W A)
          (out : (Σ u, W u) → (Rate × Cap) × Digest × BoundedSpongeBlocks Rate Lmax)
          (ρ : SubState A),
          𝒜.IsQueryBound (fun _ ↦ t) →
          (permMixedSpongeRuntime split dig Lmax encZ).evalDistMap .instruments
            (experiment 𝒜.liftOrdinary fun u y ↦
              let o := out ⟨u, y⟩
              if 1 ≤ o.2.2.1.1 then
                (permEvalSpongeCheck (Lmax := Lmax) (Z := Z) split dig u o.1
                  (List.ofFn o.2.2.2) o.2.1).bind fun ok ↦
                  QuantumComp₂.bind (QuantumComp.liftOrdinary
                    (permSpongeExtractQuery (S := S) (Cap := Cap) (Digest := Digest)
                      Lmax encZ u (o.1, o.2.2.1, o.2.1)))
                    fun ext? ↦
                      QuantumComp₂.pure (ok && decide (ext? ≠ some (some o.2.2)))
              else QuantumComp₂.pure false) ρ Sigma.snd {true} ≤
            permSpongeError (Fintype.card S) (Fintype.card Cap) (Fintype.card Digest) Lmax
              c₁ c₂ t)
```

### `qrpm-perm-merkle-multi-extractable` (`+4,500` pts, `reserve_bps: 4500`)
- **Enrolled `statement_hash`:** `91f1e7c6f8beddd3beddeef1b66fbb51bd1f3f643058601e0fa8eb3a322b5ed9`
- **Imports:** `["VCVio.Quantum.VC.Merkle.PermMultiExtractable"]`

```lean
open PermMerkle Quantum SharedMerkle Matrix MeasureTheory OracleSpec Convexity
open scoped Kronecker ENNReal ComplexOrder Classical

theorem PermMerkle.perm_merkle_multiExtractable_target.{v, w} :
    ∃ c₁ c₂ c₃ c₄ cCap : ℝ, 0 < c₁ ∧ 0 < c₂ ∧ 0 < c₃ ∧ 0 < c₄ ∧ 0 < cCap ∧
      ∀ (S Rate Cap Digest LeafRole Msg Stmt Z : Type)
        [Fintype S] [DecidableEq S] [AddCommGroup S]
        [Fintype Rate] [DecidableEq Rate] [AddCommGroup Rate]
        [Fintype Cap] [DecidableEq Cap] [AddCommGroup Cap]
        [Fintype Digest] [LinearOrder Digest] [AddCommGroup Digest]
        [Fintype Msg] [LinearOrder Msg] [DecidableEq Msg]
        [DecidableEq Stmt]
        [Fintype Z] [DecidableEq Z] [AddGroup Z]
        {k plainLen kc dmax : ℕ}
        (_split : S ≃ Rate × Cap)
        (dig : S → Digest)
        (_hreg : ∀ d : Digest, (Finset.univ.filter fun s ↦ dig s = d).card =
          Fintype.card S / Fintype.card Digest)
        (enc : MerkleTreeHashing.QueryEncoding S LeafRole Unit Msg Digest)
        (role : Fin k → LeafRole)
        (rule : PermRoundShapeRule S Digest Msg Stmt k plainLen dmax)
        (ivValid : ∀ (_hk : 1 ≤ k) (_stmt? : Option Stmt) (_cm₀ : RoundCm Msg Digest plainLen)
          (σ₀ : RoundShape dmax), PartialVec (roundLenOf plainLen σ₀) Msg → Bool)
        (_hiv : PermRoundIVSound enc role dig rule ivValid)
        (_hkc : ∀ (stmt? : Option Stmt) (cm : Fin k → RoundCm Msg Digest plainLen),
          (Finset.univ.filter fun i : Fin k ↦
            (rule.toShapedRule.atFull stmt? cm i).1 = true).card ≤ kc)
        (code : TpDCode k (ShapedDm (roundShapedFamily (Y := Digest) (Msg := Msg) k plainLen dmax
          enc role)) Z),
        PermIsMultiExtractableWith.{v, w} S
          (roundShapedFamily (Y := Digest) (Msg := Msg) k plainLen dmax enc role)
          rule.toShapedRule
          (fun hk c ↦ ivValid hk c.stmt? (c.cm ⟨0, hk⟩)
            (rule.toShapedRule.atFull c.stmt? c.cm ⟨0, hk⟩) (c.ans ⟨0, hk⟩))
          dig (permMerkleMultiExtract enc role dig rule) code
          (permMerkleErrors (Fintype.card S) (Fintype.card Cap) (Fintype.card Digest) kc dmax
            c₁ c₂ c₃ c₄ cCap)
```

### `qrpm-duplex-state-restoration` (`+5,000` pts, `reserve_bps: 5000`)
- **Enrolled `statement_hash`:** `1b3a9f146df74006c95b90091e63564834cd68268c609b9be42c54c216331643`
- **Imports:** `["VCVio.Quantum.Oracle.Permutation.DuplexStateRestoration"]`

```lean
open Quantum MeasureTheory
open scoped ENNReal

theorem Quantum.q2_duplex_state_restoration_target.{v, w} :
    ∃ c₁ c₂ c₃ : ℝ, 0 < c₁ ∧ 0 < c₂ ∧ 0 < c₃ ∧
      ∀ (S Rate Cap Stmt : Type) [Fintype S] [DecidableEq S] [AddCommGroup S]
        [Fintype Rate] [DecidableEq Rate] [AddCommGroup Rate]
        [Fintype Cap] [DecidableEq Cap] [AddCommGroup Cap]
        {k absorbMax : ℕ} (P : DuplexGrindingProtocol S Rate Cap Stmt k absorbMax)
        (epsStar : ℝ≥0∞), P.IsRBREscapeBounded epsStar →
        ∀ (t : ℕ) {A : QReg} {W : QReg → Type w}
          (𝒜 : QuantumComp LocalSig.instruments.{v} (qrpmSpec S) W A)
          (out : (Σ u, W u) → P.Claim) (ρ : SubState A),
          𝒜.IsTotalQueryBound t →
          P.stateRestorationAdvantage 𝒜 out ρ ≤
            P.stateRestorationError c₁ c₂ c₃ epsStar t
```

### `cwyz26-folding-mca-bound` (`+1,800` pts, `reserve_bps: 3500`)
- **Enrolled `statement_hash`:** `a3f867afe59f50c2ac9ec4c6ca5c3866bf1ebbde8beb2646304acec8a942bb9d`
- **Imports:** `["ArkLib.Data.CodingTheory.ReedSolomon.MutualCorrelatedAgreement.AffineCombiner.Folding"]`

```lean
open ReedSolomon

theorem ReedSolomon.foldingMcaError_le
    {F : Type*} [Field F] [DecidableEq F] [Fintype F]
    {ι : Type*} [Fintype ι]
    (domain : ι ↪ F) (r d : ℕ) {η : ℝ}
    (hd : 1 ≤ d) (hdr : d + r < Fintype.card ι) (hη : 0 < η)
    (hη1 : η < 1 - Real.sqrt (((d + r : ℕ) : ℝ) / Fintype.card ι))
    (hn : 4 / ((d : ℝ) / Fintype.card ι) ≤ Fintype.card ι * η ^ 2) :
    foldingMcaError domain r d
        ⌈(Real.sqrt (((d + r : ℕ) : ℝ) / Fintype.card ι) + η) * Fintype.card ι⌉₊ ≤
      ENNReal.ofReal
        ((r : ℝ) * (6 / (η * Fintype.card F) +
          2 ^ 14 * (Fintype.card ι : ℝ) ^ 2 /
            (((d : ℝ) / Fintype.card ι) ^ 3 * η ^ 10 * (Fintype.card F : ℝ) ^ 2)))
```

### `gg25-subspace-design-curve-mca` (`+2,500` pts, `reserve_bps: 4000`)
- **Enrolled `statement_hash`:** `0e553a0d8b3c8e35d378491c8baa2d1827ea8c5bacf590d6dfbae497f84211c4`
- **Imports:** `["ArkLib.Data.CodingTheory.ProximityGap.CapacityBounds.SubspaceDesign", "ArkLib.Data.CodingTheory.ProximityGap.CurveDecoding"]`

```lean
open CoreDefinitions CodingTheory

theorem CodingTheory.subspace_design_curve_mcaError_le
    {ι : Type} [Fintype ι]
    {F : Type} [Field F] [Fintype F] [SampleableType F]
    (s : ℕ) (τ : ℕ → ℝ) (C : Submodule F (ι → Fin s → F))
    (h : IsSubspaceDesign s τ C)
    (ℓ t : ℕ) (hℓ : 1 ≤ ℓ) (ht : 0 < t) :
    mcaError (univariatePowersGenerator F ℓ) C
        (1 - τ ((ℓ + 1) * t) - 3 / (2 * (t : ℝ))) ≤
      ENNReal.ofReal
        (((ℓ : ℝ) * t * Fintype.card ι + 4 * (ℓ : ℝ) ^ 2 * (t : ℝ) ^ 3) /
          Fintype.card F)
```

### `lxyyz26-frs-curve-mca` (`+2,500` pts, `reserve_bps: 4000`)
- **Enrolled `statement_hash`:** `50c48038c2421f4e0e245abe9bf99b3bd24a2df1c8efb346b5c711d34af26f25`
- **Imports:** `["ArkLib.Data.CodingTheory.ProximityGap.CapacityBounds.Frs", "ArkLib.Data.CodingTheory.ProximityGap.CurveDecoding"]`

```lean
open CoreDefinitions CodingTheory

theorem ReedSolomon.Folded.frs_curve_mcaError_le
    {ι : Type} [Fintype ι] [Nonempty ι]
    {F : Type} [Field F] [Fintype F] [SampleableType F]
    (domain : ι ↪ F) (k s : ℕ) (ω : F)
    (hω_gen : orderOf ω = Fintype.card F - 1)
    (hadm : ReedSolomon.Folded.Admissible (Finset.univ.map domain) s ω)
    (hcard : s * Fintype.card ι < Fintype.card F)
    (ℓ t : ℕ) (hℓ : 1 ≤ ℓ) (ht_pos : 0 < t) (hs_gt : 4 * ℓ * t ^ 2 < s) :
    let n : ℝ := Fintype.card ι
    let ρ : ℝ := k / (s * n)
    mcaError (univariatePowersGenerator F ℓ) (ReedSolomon.Folded.frsCode domain k s ω)
        (1 - ρ - 2 / (t : ℝ)) ≤
      ENNReal.ofReal (((ℓ : ℝ) * n * t + 3 * (ℓ : ℝ) ^ 2 * (t : ℝ) ^ 3) / Fintype.card F)
```

### `lxyyz26-um-curve-mca` (`+2,800` pts, `reserve_bps: 4000`)
- **Enrolled `statement_hash`:** `9264c33b307bbf3e20430824860f63c8c97ecf3f8bb5dde9fd6d5fe38ce3ada2`
- **Imports:** `["ArkLib.Data.CodingTheory.ProximityGap.CapacityBounds.Frs", "ArkLib.Data.CodingTheory.ProximityGap.CurveDecoding"]`

```lean
open CoreDefinitions CodingTheory

theorem ReedSolomon.Multiplicity.um_curve_mcaError_le
    {ι : Type} [Fintype ι] [Nonempty ι]
    {F : Type} [Field F] [Fintype F] [SampleableType F]
    (domain : ι ↪ F) (k s : ℕ)
    (hchar : ringChar F = 0 ∨ k ≤ ringChar F)
    (ℓ t : ℕ) (hℓ : 1 ≤ ℓ) (ht_pos : 0 < t) (hs_gt : 4 * ℓ * t ^ 2 < s) :
    let n : ℝ := Fintype.card ι
    let ρ : ℝ := k / (s * n)
    mcaError (univariatePowersGenerator F ℓ) (ReedSolomon.Multiplicity.umCode domain k s)
        (1 - ρ - 2 / (t : ℝ)) ≤
      ENNReal.ofReal (((ℓ : ℝ) * n * t + 3 * (ℓ : ℝ) ^ 2 * (t : ℝ) ^ 3) / Fintype.card F)
```

---

## License

Prospective submissions are licensed under **`CC0-1.0 OR MIT OR Apache-2.0`** ([CONTRIBUTING.md](CONTRIBUTING.md), [LICENSE](LICENSE)).
