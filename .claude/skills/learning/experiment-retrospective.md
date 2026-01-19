# Experiment Retrospective Skill

When the user invokes `/retro` or asks about analyzing experiments, understanding what worked or failed, or updating mental models, follow this framework.

---

## Required Context Files

**Must read before analysis:**
- `/business_os/execution/experiments/[completed].md` - Experiment data
- `/business_os/strategy/hypotheses_tracker.md` - Original hypothesis
- `/business_os/metrics/daily/[experiment_period].md` - Metrics during experiment

**Should read:**
- `/business_os/learning/what_worked.md` - Previous patterns
- `/business_os/learning/what_failed.md` - Previous failures
- `/business_os/config/goals.md` - Success criteria

**Should write to:**
- `/business_os/learning/what_worked.md` - If experiment succeeded
- `/business_os/learning/what_failed.md` - If experiment failed
- `/business_os/strategy/hypotheses_tracker.md` - Update validation status
- `/business_os/meta/weekly_reflection.md` - Mental model updates
- `/business_os/strategy/decisions_log.md` - Log learnings

**Example:**
When `experiment-retrospective.md` skill runs, it should:
1. Read the completed experiment documentation
2. Read metrics from the experiment period
3. Compare results against original hypothesis
4. Determine success/failure and WHY
5. Write learnings to what_worked.md or what_failed.md
6. Update mental models in weekly_reflection.md
7. Archive experiment with learnings

---

## Core Philosophy

```
Every experiment teaches something.
The goal isn't always to "win" - it's to LEARN.

A failed experiment with clear learnings >
A successful experiment with no understanding of why
```

---

## 1. What Worked & Why (成功分析)

### Success Analysis Framework

```
Don't just celebrate wins. Understand them.

Questions to ask for every success:
1. What specifically drove the success?
2. Was it the change we made, or something else?
3. Can we replicate this?
4. What did we do that we should do more of?
5. Was this luck or skill?
```

### Success Attribution Checklist

```markdown
## Success Analysis: [Experiment Name]

### What Worked
**Outcome:** [What improved, by how much]
**Hypothesis:** [What we believed would happen]
**Actual:** [What actually happened]

### Attribution Analysis
**Direct causes (things we changed):**
- [Change 1] → [How it contributed]
- [Change 2] → [How it contributed]

**Indirect factors (context that helped):**
- [External factor] → [How it helped]
- [Timing factor] → [How it helped]

### Confidence in Attribution
How sure are we that OUR change caused this?
- [ ] Very sure (controlled A/B test, clear causation)
- [ ] Moderately sure (correlation strong, logical mechanism)
- [ ] Uncertain (could be other factors)

### Evidence for Causation
- Did the change precede the effect? [Y/N]
- Did we control for other variables? [Y/N]
- Does the mechanism make logical sense? [Y/N]
- Is the effect size plausible? [Y/N]

### Replicability Assessment
Can we repeat this success?
- [ ] Yes, we understand exactly why it worked
- [ ] Partially, some elements were situational
- [ ] Unclear, may have been timing/luck
```

### Success Pattern Recognition

```markdown
## Success Patterns Log

### Pattern: [Name this pattern]
**First observed:** [Experiment name, date]
**Repeated in:** [Other experiments]

**The pattern:**
When we [action], [outcome] happens because [mechanism].

**Examples:**
1. [Experiment A]: [How pattern appeared]
2. [Experiment B]: [How pattern appeared]

**How to leverage:**
[How to apply this pattern to future experiments]

---

[Repeat for other patterns]
```

---

## 2. What Failed & Root Cause (失败分析)

### Failure Analysis Framework

```
Failures are more valuable than successes IF you learn from them.

Don't blame. Diagnose.
Don't hide. Document.
Don't repeat. Apply learnings.
```

### The 5 Whys Technique

```markdown
## 5 Whys Analysis: [Experiment Name]

**Problem:** [What failed]

**Why #1:** Why did [problem] happen?
→ [Answer 1]

**Why #2:** Why did [Answer 1] happen?
→ [Answer 2]

**Why #3:** Why did [Answer 2] happen?
→ [Answer 3]

**Why #4:** Why did [Answer 3] happen?
→ [Answer 4]

**Why #5:** Why did [Answer 4] happen?
→ [ROOT CAUSE]

**Root cause summary:**
[One sentence describing the fundamental issue]

**Fix for root cause:**
[What to change to prevent this class of failure]
```

### Failure Categories

```markdown
## Failure Classification

### Hypothesis Failures (The idea was wrong)
- [ ] Problem doesn't exist as assumed
- [ ] Solution doesn't address the real problem
- [ ] Target user doesn't exist or care
- [ ] Assumption about behavior was wrong

### Execution Failures (The idea was right, execution was wrong)
- [ ] Implementation had bugs
- [ ] UX was confusing
- [ ] Copy didn't resonate
- [ ] Timing was wrong
- [ ] Not enough traffic/time

### Measurement Failures (We can't tell if it worked)
- [ ] Tracking was broken
- [ ] Sample size too small
- [ ] Wrong metric measured
- [ ] External factors contaminated results

### Which type was this?
[Hypothesis / Execution / Measurement]

### Implication:
- If Hypothesis failure → Change strategy
- If Execution failure → Iterate on implementation
- If Measurement failure → Improve process, re-run
```

### Root Cause Analysis Template

```markdown
## Root Cause Analysis: [Experiment Name]

### What Happened
**Expected:** [What we thought would happen]
**Actual:** [What actually happened]
**Gap:** [Size and nature of the gap]

### Timeline of Events
1. [Date]: [What we did]
2. [Date]: [What we observed]
3. [Date]: [When we realized it failed]

### Hypothesis Autopsy
**Original hypothesis:**
"We believed [change] would cause [outcome] because [reason]"

**Which part was wrong?**
- [ ] The change wasn't implemented correctly
- [ ] The outcome we expected was unrealistic
- [ ] The reason/mechanism was flawed
- [ ] All correct, but external factors interfered

### Contributing Factors
| Factor | Contribution | Preventable? |
|--------|--------------|--------------|
| [Factor 1] | [High/Med/Low] | [Y/N] |
| [Factor 2] | [High/Med/Low] | [Y/N] |
| [Factor 3] | [High/Med/Low] | [Y/N] |

### Root Cause Statement
The experiment failed because [root cause], which led to [immediate cause], which resulted in [observed failure].

### Prevention Plan
To prevent this type of failure:
1. [Process change]
2. [Check to add]
3. [Assumption to validate earlier]
```

---

## 3. Mental Model Updates (更新认知模型)

### What Are Mental Models?

```
Mental models = Your beliefs about how things work

Before: "Users want more features"
Experiment result: Users overwhelmed by options
Updated: "Users want the RIGHT features, well-designed"

Mental models should evolve with evidence.
```

### Mental Model Update Process

```markdown
## Mental Model Update

### Experiment: [Name]
### Date: [When]

### Previous Belief
"[What I/we believed before]"

**Confidence:** [High/Medium/Low]
**Based on:** [Previous evidence or assumption]

### New Evidence
"[What the experiment showed]"

**Strength of evidence:** [Strong/Moderate/Weak]
**Why:** [Explain evidence quality]

### Updated Belief
"[New, refined belief]"

**New confidence:** [High/Medium/Low]
**What would change this:** [Future evidence that would update again]

### Implications
**What we should do differently:**
1. [Action/decision this changes]
2. [Assumption to update in future experiments]

**What stays the same:**
[What this doesn't change]
```

### Mental Model Catalog

```markdown
## Mental Model Catalog - [Product]

### User Behavior Models

**Model: First impression determines retention**
- Status: [Validated / Partially validated / Invalidated]
- Evidence: [Experiments that informed this]
- Implication: [How this affects decisions]
- Last updated: [Date]

**Model: Users will pay for time savings**
- Status: [Validated / Partially validated / Invalidated]
- Evidence: [Experiments that informed this]
- Implication: [How this affects decisions]
- Last updated: [Date]

### Product Models

**Model: Simpler onboarding = higher activation**
- Status: [Validated / Partially validated / Invalidated]
- Evidence: [Experiments that informed this]
- Implication: [How this affects decisions]
- Last updated: [Date]

### Marketing Models

**Model: Reddit traffic converts better than Twitter**
- Status: [Validated / Partially validated / Invalidated]
- Evidence: [Experiments that informed this]
- Implication: [How this affects decisions]
- Last updated: [Date]

---

### Invalidated Models (What we learned was WRONG)

**Model: [Old belief]**
- Invalidated by: [Experiment]
- What we believed: [Old belief]
- What we learned: [New understanding]
- Date invalidated: [Date]
```

---

## 4. Experiment Retrospective Template

### Full Retrospective Document

```markdown
## Experiment Retrospective: [Experiment Name]

### Overview
- **Experiment type:** [A/B test / Feature launch / Campaign / etc.]
- **Duration:** [Start date] - [End date]
- **Owner:** [Who ran it]
- **Status:** [Success / Failure / Inconclusive]

### Hypothesis
We believed that [change]
Would cause [outcome]
Because [reason]
We would know this is true when [metric] changes by [amount]

### Setup
**What we changed:**
[Description of the change]

**Control:**
[What the control group experienced]

**Treatment:**
[What the treatment group experienced]

**Metrics tracked:**
- Primary: [Main metric]
- Secondary: [Supporting metrics]

### Results

#### Quantitative
| Metric | Control | Treatment | Lift | Significant? |
|--------|---------|-----------|------|--------------|
| [Primary] | X | X | +X% | Y/N |
| [Secondary 1] | X | X | +X% | Y/N |
| [Secondary 2] | X | X | +X% | Y/N |

#### Qualitative
[Any qualitative observations, user feedback, etc.]

### Analysis

#### What Worked
1. [Thing that worked] because [why]
2. [Thing that worked] because [why]

#### What Didn't Work
1. [Thing that failed] because [why]
2. [Thing that failed] because [why]

#### Surprises
1. [Unexpected finding]
2. [Unexpected finding]

### Root Cause (if failure)
**5 Whys:**
[Complete 5 whys analysis if relevant]

**Root cause:**
[Summary statement]

### Learnings

#### Validated Assumptions
- [Assumption that proved true]

#### Invalidated Assumptions
- [Assumption that proved false]

#### New Questions
- [New question raised by this experiment]

### Mental Model Updates
**Before:** [Previous belief]
**After:** [Updated belief]
**Confidence:** [High/Medium/Low]

### Recommendations

#### Immediate Actions
- [ ] [Action to take now]
- [ ] [Action to take now]

#### Future Experiments
- [Follow-up experiment idea]
- [New hypothesis to test]

#### Process Improvements
- [How to run experiments better next time]

### Key Takeaway
[One sentence: The most important thing we learned]
```

---

## 5. Learning Velocity Tracking

### Experiment Log

```markdown
## Experiment Log - [Time Period]

| # | Name | Type | Hypothesis | Result | Key Learning |
|---|------|------|------------|--------|--------------|
| 1 | [Name] | [A/B] | [Short version] | [Win/Loss/Inconclusive] | [One sentence] |
| 2 | [Name] | [Feature] | [Short version] | [Win/Loss/Inconclusive] | [One sentence] |

### Summary Stats
- Experiments run: [X]
- Win rate: [X%]
- Learnings documented: [X]
- Mental models updated: [X]

### Biggest Win
[Experiment name] - [What we learned]

### Biggest Learning from Failure
[Experiment name] - [What we learned]
```

### Monthly Learning Review

```markdown
## Monthly Learning Review - [Month]

### Experiments Run
| Week | Experiments | Wins | Losses | Inconclusive |
|------|-------------|------|--------|--------------|
| W1 | X | X | X | X |
| W2 | X | X | X | X |
| W3 | X | X | X | X |
| W4 | X | X | X | X |
| **Total** | **X** | **X** | **X** | **X** |

### Top Learnings This Month
1. **[Learning 1]**
   - Experiment: [Name]
   - Impact: [How this changes what we do]

2. **[Learning 2]**
   - Experiment: [Name]
   - Impact: [How this changes what we do]

3. **[Learning 3]**
   - Experiment: [Name]
   - Impact: [How this changes what we do]

### Mental Models Updated
| Model | Previous | Updated | Evidence |
|-------|----------|---------|----------|
| [Model] | [Before] | [After] | [Experiment] |

### Assumptions Invalidated
| Assumption | What We Learned | Impact |
|------------|-----------------|--------|
| [Assumption] | [Truth] | [What changes] |

### Questions for Next Month
1. [Question we still need to answer]
2. [Question we still need to answer]

### Experiment Backlog Updates
Based on learnings, reprioritize:
- Move up: [Experiments that are more important now]
- Move down: [Experiments that are less important now]
- Remove: [Experiments no longer relevant]
- Add: [New experiments based on learnings]
```

---

## 6. Learning Anti-Patterns

### What NOT to Do

```
❌ Celebrate wins without understanding why
→ You'll make wrong decisions

❌ Hide failures
→ You'll repeat them

❌ Blame people for failures
→ You'll stop taking risks

❌ Draw conclusions from one data point
→ You'll be fooled by noise

❌ Confirm existing beliefs only
→ You'll miss new insights

❌ Move on without documenting
→ Knowledge lost, lessons forgotten
```

### Good Learning Habits

```
✓ Document every experiment, win or lose
✓ Ask "why did this work?" not just "did it work?"
✓ Share failures openly
✓ Update mental models explicitly
✓ Build on previous learnings
✓ Question assumptions that haven't been tested recently
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/retro [experiment]` | Full retrospective |
| `/retro success [experiment]` | Success analysis |
| `/retro failure [experiment]` | Failure root cause |
| `/retro model [belief]` | Mental model update |
| `/retro log` | Experiment log template |
| `/retro monthly` | Monthly learning review |
