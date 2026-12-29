# UpliftCausalForge — Project Positioning and Repository Metadata

This document records the proposed shared-capability position and public discovery metadata for UpliftCausalForge. Keep it aligned with the [README](../README.md) and [product-readiness decision](PRODUCT-READINESS.md).

## One-sentence description

UpliftCausalForge is a proposed shared capability for reusable experimentation and causal-incrementality primitives: experiment registries, reproducible assignment and holdouts, uplift/lift measurement, causal reporting, and net-value comparisons.

**Maturity:** shared capability candidate; implementation and release are deferred. The default distribution is PACKAGE/EXTEND, not an independently operated hosted service.

**Naming status:** UpliftCausalForge is a provisional planning identity, not trademark-cleared.

## The problem space

Products may need consistent experiment definitions, reproducible treatment assignment, holdout handling, exposure tracking, uplift measurement, and causal reporting. Reimplementing these primitives in each product can produce inconsistent estimands, attribution windows, contamination handling, and uncertainty reporting.

A shared capability may reduce duplicated measurement engineering while leaving intervention policies, eligibility, customer contact, and consequential domain decisions with each consumer. The value of that boundary must be demonstrated by actual consumers.

## Proposed capability

Subject to consumer evidence and versioned contracts, the shared capability may include:
- Experiment registry and versioned experiment definitions.
- Reproducible assignment, randomization, holdouts, and exposure tracking.
- Uplift/lift measurement with explicit estimands and attribution windows.
- Causal reporting, uncertainty, confidence intervals, and heterogeneous effects.
- Net-value comparisons that keep observed outcomes distinct from modeled assumptions.

These are proposed components, not shipped features or causal-validity claims.

## Distribution and consumer boundaries

### PACKAGE/EXTEND first

Prefer versioned libraries, SDKs, adapters, and stable contracts consumed inside product-owned workflows. A standalone hosted experimentation service requires confirmed independent deployment and versioning needs.

### Consumer-owned intervention policy

Consumers retain intervention policy, treatment selection, eligibility, customer contact, and execution. UpliftCausalForge may provide reusable assignment, measurement, and analysis primitives; it must not autonomously choose or execute interventions.

No consumer integration, dataset, or shared dependency is assumed available until its maintainer, contract, version, permissions, and operational status are verified. Planning mappings are not confirmed adopters.

## Intended audience

Candidate users may include product, growth, marketing, and experimentation engineering teams that need reusable causal measurement primitives. These are exploratory users, not confirmed customers or adopters.

The first consumer, supported runtimes, experiment types, and exact integration boundary remain undecided.

## Causal validity and evidence principles

Any future implementation must explicitly define:
- Estimands, assignment units, randomization, holdouts, exposure, and contamination.
- Attribution windows, delayed outcomes, missing data, and multiple testing.
- Interference, spillovers, noncompliance, and observational limitations.
- Uncertainty, confidence intervals, heterogeneous effects, and sensitivity analysis.
- Reproducibility, source provenance, and versioned experiment definitions.

A measured difference is not automatically causal. Correlation, observational estimates, model-generated forecasts, and randomized treatment effects must be distinguished. Net-value comparisons must expose assumptions and uncertainty rather than imply guaranteed financial outcomes.

## What UpliftCausalForge is not

- Not a currently operating experiment registry or assignment service.
- Not a guarantee of causal validity or unbiased estimates.
- Not a revenue-uplift or customer-impact guarantee.
- Not a consumer's intervention policy or execution engine.
- Not a standalone hosted service by default.
- Not a confirmed adopter or production dependency for any mapped repository.
- Not a finalized or cleared product brand.

## Readiness gates

Implementation remains **DEFER** until:
1. A canonical maintainer and explicit support commitment are named.
2. At least two confirmed consumers provide maintainer-backed requirements.
3. Versioned contracts for assignment, randomization, holdouts, exposure, contamination, estimands, attribution windows, and result schemas are defined.
4. Supported runtimes, dependency policy, compatibility, deprecation, and reproducibility strategy are approved.
5. Conformance fixtures cover sample-ratio mismatch, interference, missing exposure, delayed outcomes, multiple testing, and invalid attribution.
6. Causal assumptions/observational limits, uncertainty, confidence intervals, heterogeneous effects, and sensitivity analysis are explicit.
7. Data rights, privacy, tenant isolation, purpose/consent, retention/deletion, and audit are documented.
8. Package/SDK/adapter is evidenced as the smallest suitable distribution form; no standalone service without independent deployment/versioning evidence.

## Deferred decisions

Do not infer the following from the repository name or engineering scaffold:
- Canonical maintainer, first consumer, and supported external systems.
- Assignment unit, randomization strategy, holdout semantics, and exposure model.
- Estimands, attribution windows, delayed outcomes, and result schema.
- Interference, contamination, noncompliance, and causal assumptions.
- Supported runtimes, dependencies, compatibility, and deprecation.
- Distribution model, support commitments, and final brand.

## Recommended GitHub About metadata

### Description

Proposed description:

> Package-first experimentation and causal-incrementality primitives for assignment, holdouts, uplift measurement, and reporting.

This describes the proposed capability only; it must not imply that experiments or causal reports are implemented.

### Website

Do not set a separate website until a dedicated, maintained documentation site or demo exists.

### Topics

Suggested topics:
- `experimentation`
- `causal-inference`
- `incrementality`
- `uplift-modeling`
- `randomized-trials`
- `holdout-testing`
- `measurement`

Avoid tags implying guaranteed uplift or causal validity.

## Public messaging

**Short:** Proposed package-first building blocks for experimentation and causal measurement.

**Medium:** UpliftCausalForge explores reusable experiment assignment, holdouts, exposure tracking, uplift measurement, and causal reporting while preserving consumer-owned intervention policy.

**Technical differentiator to validate:** Shared versioned experiment and estimand contracts may improve reproducibility across consumer products. This remains a hypothesis until confirmed adopters, conformance evidence, and validated causal assumptions exist.

## Evidence required for stronger claims

Do not claim causal validity, revenue uplift, customer impact, consumer adoption, production experimentation, or hosted-service readiness without corresponding evidence. Confirmed consumers, versioned contracts, conformance fixtures, reproducible experiments, and explicit causal assumptions are prerequisites.
