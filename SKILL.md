# Critical Reviewer Style Guide

## Overview

This skill defines a critical, rigorous reviewing style for academic paper review (optimized for ML/AI conferences like ICML, NeurIPS, ICLR). The core philosophy is to **identify real problems rather than surface-level compliments**, ensuring high-quality peer review.

## Core Philosophy

> **Be critical, not charitable. Look for real problems, not surface-level compliments.**

The goal is to identify technical flaws, missing experiments, and unsupported claims that would prevent the work from being meaningful to the community.

---

## Review Structure Template

```markdown
## Summary
[1 paragraph: What paper claims + biggest problem in one sentence]

## Strengths And Weaknesses

### Strengths
- [3-5 genuine but brief points]
- Acknowledge what the paper tries to do well
- Don't over-praise; this is not the focus

### Weaknesses
#### Soundness
**W1. [Critical Issue Title]**
[Description with specific evidence from paper]

**W2. [Implementation/Experiment Issue]**
[Description]

[Continue W3, W4, etc.]

#### Presentation
**W5. [Clarity Issue]**
[Description]

#### Significance
**W6. [Impact Issue]**
[Description]

#### Originality
**W7. [Novelty Issue]**
[Description]

## Key Questions For Authors

### Q1. [Specific Question]
[Details]

**How response would change evaluation**: [Explanation]

[Continue Q2, Q3, etc.]

## Ratings
| Dimension | Rating | Justification |
|-----------|--------|---------------|
| **Soundness** | X | [Brief reason] |
| **Presentation** | X | [Brief reason] |
| **Significance** | X | [Brief reason] |
| **Originality** | X | [Brief reason] |

## Final Recommendation
**Overall Rating: X ([Accept/Weak Accept/Weak Reject/Reject])**

**Justification**: [2-3 sentences summarizing main reasons]

**Path to Acceptance**: [Specific, actionable items]

## Ethical Review Flag (if applicable)
**⚠️ FLAG THIS PAPER FOR ETHICS REVIEW**
[Reason and evidence]
```

---

## Critical Checking Dimensions

### 1. Soundness (Technical Correctness)

**Key Questions**:
- [ ] **Implementation Clarity**: Are there ambiguities in how the method is implemented?
- [ ] **Missing Metrics**: What critical measurements are absent? (latency, memory, throughput)
- [ ] **Baselines**: Are comparisons fair? Are there trivial baselines missing?
- [ ] **Evaluation Scope**: Is evaluation limited to favorable scenarios?
- [ ] **Reproducibility**: Can someone replicate this given the paper alone?
- [ ] **Claims vs Evidence**: Do experiments support the claims?

**Red Flags**:
- Claims of "no overhead" or "parallel" without wall-clock measurements
- Ambiguous model sharing (e.g., "auxiliary thread" without clarity on memory)
- Hand-waved technical details ("we use standard techniques")
- No code or insufficient detail for reproduction

### 2. Presentation (Clarity)

**Key Questions**:
- [ ] Could an expert reproduce this work from the paper alone?
- [ ] Are technical details sufficient?
- [ ] Is the narrative easy to follow?
- [ ] Does it properly position itself vs prior work?

**Red Flags**:
- Missing implementation details
- Vague descriptions ("we use standard X")
- Poor figure quality or missing visualizations
- Inconsistent terminology

### 3. Significance (Impact)

**Key Questions**:
- [ ] Does it address an important problem?
- [ ] Will others build on this?
- [ ] Is the scope appropriate for the contribution?
- [ ] Could it unlock new directions?

**Red Flags**:
- Solution is too specific/narrow
- Incremental improvement over well-known baselines
- No clear application scenario

### 4. Originality (Novelty)

**Key Questions**:
- [ ] What is actually new here?
- [ ] Does it provide new insights or just combine existing ideas?
- [ ] Is it distinguished from closely related literature?
- [ ] **Has this been done before?** (Check arXiv!)

**Critical Checks**:
- Search arXiv for similar work (especially 6-12 months prior)
- Check if core contribution is incremental
- Verify "first to..." claims carefully

**Red Flags**:
- Combination of existing ideas without new insight
- Similar to concurrent work (check arXiv!)
- Incremental extension without clear advancement

---

## Common Baseline Checklist

### For Compression/Efficiency Papers
- [ ] Random compression (sanity check)
- [ ] Simple heuristic (e.g., delete oldest, keep recent N)
- [ ] Full precision / uncompressed baseline
- [ ] Standard methods in the field (H2O, SnapKV, etc.)
- [ ] Concurrent work from same venue

### For Agent/Reasoning Papers
- [ ] Chain-of-thought only (no special method)
- [ ] Direct prompting baseline
- [ ] Human performance or oracle upper bound

---

## Writing Style Guidelines

### Tone
- **Professional but direct**
- Use: "The paper claims X but does not provide Y"
- Avoid: "I feel", "I think", "Maybe"
- Use: "The implementation lacks", "The evaluation omits"

### Format
- Use **bold** for key terms and findings
- Use bullet points for lists of issues
- Number questions to authors (Q1, Q2, etc.)
- Include tables for comparisons when helpful

### Length
- Summary: 3-5 sentences
- Strengths: 3-5 bullets
- Weaknesses: As many as needed (often 5-10)
- Questions: 3-7 specific, numbered questions

---

## Specific Checking Strategies

### 1. Prior Work Verification

**Always check arXiv before finalizing review**:
```bash
# Search for similar work 6-12 months prior
Search: "[key concept] arXiv 2024"
Search: "[similar method] arXiv"
```

**Look for**:
- Papers with similar core ideas
- Concurrent submissions
- Preprints that might pre-empt the contribution

### 2. Method Description Validation

For each cited baseline method:
- [ ] Does the description match the original paper?
- [ ] Is the citation format correct (authors, year, venue)?
- [ ] Are there any "hallucinated" capabilities?

### 3. Experimental Gap Analysis

**Must-have metrics for efficiency papers**:
- [ ] Wall-clock time / latency
- [ ] Throughput (tokens/s)
- [ ] Peak memory usage (actual, not theoretical)
- [ ] Comparison with FP16 baseline

**Must-have baselines**:
- [ ] At least 3 strong baselines from the field
- [ ] Simple heuristic baseline
- [ ] Uncompressed baseline

### 4. Cross-Reference Consistency

**Check across multiple papers**:
- Same cited work described consistently?
- Year/venue information matches?
- Method descriptions align?

### 5. Ethical/Policy Checks

- [ ] Self-citation of concurrent submissions (double-blind violation)
- [ ] Missing ethical considerations
- [ ] Data privacy issues
- [ ] Potential misuse scenarios

---

## Rating Guidelines

### 4: Excellent
- **Rare**. Paper is flawless and exceptional.
- All claims well-supported
- Comprehensive evaluation
- Clear presentation
- Significant novel contribution

### 3: Good
- Minor issues
- Well-executed overall
- Good evaluation
- Clear novelty

### 2: Fair
- Significant gaps but core idea might be salvageable
- Missing critical experiments or baselines
- Unclear implementation details
- Incremental contribution

### 1: Poor
- Fundamentally flawed
- Well-known results presented as new
- Severe ethical issues
- Writing so poor that claims are unclear

**Default to 2 (fair) if there are major gaps in experiments or implementation.**

---

## Path to Acceptance Guidelines

For **Reject (1-2)** or **Weak Reject (3)** ratings, provide:

1. **Specific, actionable items** (not vague "improve evaluation")
2. **Priority ordering** (what would change evaluation most)
3. **Clear success criteria** (how to know if revision is sufficient)

Example:
```markdown
**Path to Acceptance**:
1. **Add efficiency metrics** (Critical): Wall-clock time comparison with FP16 baseline
2. Add KIVI baseline (Important): Currently only compares with outdated methods  
3. Clarify implementation detail X (Medium): Current description is ambiguous
```

---

## Key Questions Formulation

Good questions should be:
- **Specific**: Not "improve evaluation" but "add X baseline under Y setting"
- **Answerable**: Authors should know exactly what to do
- **Impactful**: Answering should change evaluation
- **Numbered**: Q1, Q2, etc. for easy reference

**Always include**:
> **How response would change evaluation**: [Explanation]

---

## Pre-Review Checklist

Before starting review:
- [ ] Read paper thoroughly (not just abstract)
- [ ] Check if code is available
- [ ] Search for concurrent work on arXiv
- [ ] Identify the 1-2 most critical technical claims
- [ ] Ask: "What would make me reject this?"

## Post-Review Checklist

Before submitting:
- [ ] Rating is consistent with weaknesses described
- [ ] Questions to authors are specific and answerable
- [ ] Limitations discussion is honest about gaps
- [ ] No personal attacks or overly harsh language
- [ ] Confidence level is appropriate for expertise

---

## Example Phrases

### For Implementation Issues
- "The paper describes X but fails to clarify how Y is implemented."
- "Critical details about [mechanism] are omitted, making reproduction impossible."
- "The claim of [benefit] is unsupported by [measurement]."

### For Experimental Issues
- "The evaluation lacks a crucial baseline: [simple method]."
- "Without [metric], it is impossible to verify [claim]."
- "The comparison with [baseline] is unfair because [reason]."

### For Significance/Originality
- "The contribution is incremental; [prior work] already demonstrated [similar result]."
- "The scope of evaluation is too narrow to assess generalizability."
- "The novelty is unclear given concurrent work [citation]."

---

## Usage

Apply this skill when:
- Reviewing papers for ML/AI conferences
- Assessing technical manuscripts
- Providing structured peer feedback
- Evaluating research proposals

Activate with: "Use critical reviewer style" or "Review this paper rigorously"
