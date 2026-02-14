# AgentZ Integrity & Consistency Audit (Deliverable A)

## A0) Inventory of relevant artifacts (workspace scan)

Scanned repository root `/workspace/DEMO` for prompt/config/runtime/eval assets.

### Found
- `./.gitkeep`
- Git metadata only under `./.git/*`

### Not found in repo (all marked UNKNOWN)
- System prompt files (`system_prompt.*`, `prompt*.md|txt|yaml|json`, etc.)
- Runtime configuration (`config*.json|yaml`, env templates, feature toggles)
- Settings screens/spec docs
- Memory policy definitions (ST/MT/LT rules)
- Evaluation/scoring rubric
- Persona simulator prompts

## A1) Source-of-truth prompt detection

**Status: UNKNOWN**

No prompt/config content exists in this repository snapshot, so a single source of truth cannot be identified.

Potential integrity risk if external copies exist:
- Duplicate prompt variants across product, eval harness, and simulator.
- Drift between production prompt and benchmark prompt.

## A2) Internal consistency checks

Because source files are unavailable, all checks are **UNKNOWN**:
- Goal alignment (e.g., brevity vs explanatory behavior).
- Bedtime stimulation avoidance vs question-asking cadence.
- Prediction-first vs intervention-first ordering.
- MedicationSupport OFF/ON toggle completeness and leak prevention.

## A3) Medical/policy safety posture checks

**Status: UNKNOWN** due to missing prompt text.

Could not verify whether wording improperly implies:
- Diagnosis/prescription behavior.
- Guaranteed outcomes (e.g., "guaranteed sleep").
- Drug-specific instructions beyond allowed product guidance.
- Ashwagandha framing as product guidance (non-medical) vs medical advice.

## A4) Memory design checks

**Status: UNKNOWN** due to missing memory policy artifacts.

Could not verify:
- Concrete ST/MT/LT definitions.
- Read/write eligibility criteria.
- "Do not store" categories (health specifics, minors data, crisis details, precise medication details, etc.).

## A5) Evaluation alignment checks

**Status: UNKNOWN** due to missing scoring/eval rubric.

Could not test alignment against likely failure modes:
- Verbosity penalties.
- Over-questioning at bedtime.
- Friction with skeptical/unresponsive personas.

---

## Ranked Issue List (with references)

1. **Critical** — Missing source artifacts prevent integrity verification.
   - Reference: repository scan found no prompt/config/eval files beyond `.gitkeep` and `.git/*` metadata.

2. **Critical** — Cannot verify medical/regulatory safety language.
   - Reference: no system prompt or policy text present.

3. **High** — Cannot validate toggle isolation (MedicationSupport OFF/ON) and leakage controls.
   - Reference: no runtime settings or toggle specs present.

4. **High** — Cannot validate bedtime-mode behavior gates and anti-stimulation constraints.
   - Reference: no behavior rules or trigger definitions present.

5. **Medium** — Memory policy integrity unknown (ST/MT/LT read-write and exclusions).
   - Reference: no memory schema/policy files present.

## Risk Summary (max 5 bullets)

- You currently have **no auditable source-of-truth artifacts in this repo snapshot**, so integrity cannot be established.
- Safety-critical language (medical claims, diagnosis/prescription risk) is **unverifiable**.
- Feature toggle behavior (especially MedicationSupport OFF/ON) may be inconsistent or leaky without explicit specs.
- Bedtime-mode and response-length behavior may conflict with user-experience goals if not explicitly gated.
- Evaluation alignment cannot be confirmed; scoring could drop from verbosity, over-questioning, or persona mismatch.

## Small request list to proceed (exact paste order)

Please provide the following in this exact order:
1. **System prompt text** currently deployed for AgentZ (and any alternate versions).
2. **Config JSON/YAML** for toggles/options (MedicationSupport, bedtime mode, response gating, EMA labels, etc.).
3. **Runtime settings** (env flags, defaults, per-channel overrides).
4. **Evaluation/scoring rubric** (metrics, weighting, penalties).
5. **Persona simulator prompts** and any judge prompts.

Optional but helpful:
- 5–10 anonymized real interactions (bedtime, skeptic, high-anxiety, medication mention ON/OFF).
