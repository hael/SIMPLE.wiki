This wiki documents the standard operating procedure (SOP) for developing non-orthogonal features in the `simple` codebase.

A non-orthogonal feature is one that:
- interacts with multiple components
- modifies shared data structures or assumptions
- introduces cross-cutting behavior
- requires coordinated refactoring

These features carry disproportionate technical risk. This SOP exists to ensure that such changes are designed, reviewed, and tested deliberately, rather than corrected later through expensive refactoring.

This documentation serves two purposes:
- explain why additional structure is required for non-orthogonal features
- define how such features are expected to be developed in `simple`

# Why This Matters (for New Contributors)

At first glance, this process may appear heavyweight, especially if you are used to implementing features directly and relying on refactoring later. So why introduce a formal SOP?

## Non-orthogonal changes fail late

Localized changes tend to fail quickly:
- compilation errors
- unit test failures
- obvious incorrect behavior

Non-orthogonal changes often fail late:
- during integration
- in downstream workflows
- through subtle behavioral changes
- via accumulating architectural debt

Late failures are expensive and frequently require intervention by people other than the original author.

## Refactoring after the fact does not scale

Refactoring is healthy and expected, but unplanned refactoring caused by insufficient upfront design does not scale.

When a feature:
- alters shared assumptions
- spans multiple modules
- introduces new coupling

design errors propagate widely. Fixing them later typically costs more time than the original implementation.

The SOP shifts critical thinking earlier, when changes are still cheap.

## Working code is not the same as finished work

A common failure mode is treating:

"the code compiles and passes basic tests"

as equivalent to:

"the feature is complete"

For non-orthogonal features, done must include:
- explicit design intent
- peer review of system impact
- integration-aware testing

This SOP makes that definition of done explicit.

## This process is risk-based, not universal

Most work in `simple` does not require this SOP.

It does not apply to:
- isolated bug fixes
- small, orthogonal enhancements
- pure refactoring with no functional change

The process exists specifically for high-impact changes, not everyday development.

# Overview of the Process

At a high level, the development of a non-orthogonal feature proceeds through:

1. Clarifying intent
2. Designing before committing
3. Reviewing early and often
4. Testing beyond the local scope

The goal is to make architectural decisions explicit, reviewable, and intentional.

# Step-by-Step Procedure

## 1. Policy / Principles Document

Before implementation begins, the feature author writes a Policy Document describing:
- the problem being solved and why it matters
- high-level feature behavior
- constraints and invariants that must be preserved
- known interactions with existing components
- explicit non-goals

This document focuses on intent and reasoning, not implementation details.

Think of this as answering:
"What are we committing to, and what are we not?"

## 2. Policy Review and Approval

The Policy Document must be reviewed by:
- the team lead
- additional reviewers as appropriate

Feedback must be addressed before proceeding.

Design or implementation work should not begin before approval.

## 3. Design Document

After policy approval, a Design Document is created describing:
- affected components and modules
- new or modified data structures
- planned refactoring of existing code
- API or interface changes
- error handling and failure modes
- testing strategy (unit, integration, regression)

Diagrams are encouraged where helpful.

This document answers:
"How exactly will this fit into the existing system?"

## 4. Draft Implementation

A draft implementation is produced that:
- compiles
- follows the approved design
- is structurally sound

The draft does not need to be production-ready, but it must be concrete enough for meaningful review.

## 5. Peer Code Review

The draft implementation must be reviewed by at least two team members.

Reviews focus on:
- architectural correctness
- system-level impact
- maintainability
- unintended coupling or risk

This is not a style review.

## 6. Revision Based on Reviews

All substantive feedback must be addressed.

If the implementation deviates from the approved design:
- the deviation must be explicit
- the rationale must be documented

Silent design drift is a failure mode this SOP explicitly aims to prevent.

## 7. Initial Testing

Planned tests are implemented and executed, including:
- unit tests
- component-level tests
- targeted regression tests

Defects uncovered at this stage must be resolved before proceeding.

## 8. Test Reporting

A brief test report summarizes:
- tests executed
- results
- known limitations or remaining risks

This report must be visible in the pull request or linked documentation.

## 9. Integration into Production Branch

Integration occurs only after:
- reviews are complete
- tests pass
- documentation is up to date

At this point, the feature should be boring to merge.

## 10. High-Level / System Testing

System-level testing confirms that:
- the feature behaves correctly in the full system context
- no unintended interactions were introduced

Issues discovered here must be addressed before the feature is considered complete.

# Responsibilities

- Feature Author  
  Responsible for documentation, implementation, testing, and responding to reviews.

- Reviewers  
  Responsible for evaluating design adherence, system impact, and technical risk.

- Team Lead  
  Responsible for determining applicability of this SOP and granting final approval.

# Summary

This SOP formalizes practices that experienced engineers already apply instinctively when risk is high.

By requiring explicit intent, upfront design, peer review, and integration-aware testing for non-orthogonal features, the team reduces:
- late-stage refactoring
- architectural drift
- avoidable maintenance burden

The result is a codebase that remains easier to understand, easier to change, and cheaper to maintain as it grows.
