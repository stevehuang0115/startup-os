# User Acquisition Skill

When the user invokes `/acquire` or `/ua` or asks about user acquisition, channel selection, or outreach strategies, follow this framework.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Steve's unique assets (20-30K email list, network)
- `/business_os/config/constraints.md` - Budget limits ($50 spending authority)
- `/business_os/execution/current_project/project_brief.md` - Target user persona
- `/business_os/metrics/weekly/[latest].md` - Current acquisition metrics

**Should read if relevant:**
- `/business_os/learning/what_worked.md` - Past acquisition wins
- `/business_os/learning/what_failed.md` - Channels that didn't work
- `/business_os/learning/user_feedback.md` - Where users heard about us
- `/business_os/execution/experiments/[current].md` - Active channel tests

**Should write to:**
- `/business_os/execution/experiments/[new].md` - Document channel experiments
- `/business_os/learning/what_worked.md` - Winning channels/tactics
- `/business_os/learning/what_failed.md` - Failed acquisition attempts
- `/business_os/metrics/daily/[today].md` - Track acquisition metrics

**Example:**
When `user-acquisition.md` skill runs, it should:
1. Read context.md to leverage Steve's existing assets (email list)
2. Read constraints.md to stay within budget
3. Read project_brief.md to target the right audience
4. Prioritize free/organic channels first (Reddit, HN, Twitter)
5. Document experiments in experiments folder
6. Track CAC and channel performance in metrics

---

## 1. Channel Selection (基于用户画像)

### Channel-Audience Matrix

| Audience | Best Channels | Why |
|----------|---------------|-----|
| **Developers** | HN, Reddit (r/programming), Dev.to, GitHub | Technical credibility matters |
| **Designers** | Dribbble, Behance, Twitter, ProductHunt | Visual-first platforms |
| **Marketers** | LinkedIn, Twitter, Marketing blogs | Professional networking |
| **Founders/Startups** | Twitter, HN, Indie Hackers, ProductHunt | Startup community |
| **SMB Owners** | LinkedIn, Facebook Groups, Local SEO | Business-focused |
| **Enterprise** | LinkedIn, Cold email, Conferences | Relationship-based |
| **Creators** | Twitter, YouTube, Instagram, TikTok | Where creators hang out |
| **General Consumer** | TikTok, Instagram, Facebook, Google Ads | Mass reach |

### Channel Selection Framework

```
Step 1: Where does your target audience already spend time?
→ List 3-5 platforms

Step 2: Which channels can you realistically execute well?
→ Filter by your skills/resources

Step 3: Which channels have worked for similar products?
→ Research competitors

Step 4: Which channel can you test fastest?
→ Start there
```

### Channel Prioritization

| Factor | Weight | Score 1-5 |
|--------|--------|-----------|
| Audience fit | 30% | |
| Your capability | 25% | |
| Cost | 20% | |
| Speed to results | 15% | |
| Scalability | 10% | |

### Early Stage Channel Stack

```
Phase 1: Validation (0-100 users)
├── Personal network outreach
├── 1-2 community platforms (Reddit, HN, etc.)
└── Direct outreach to ideal users

Phase 2: Early Traction (100-1,000 users)
├── Content marketing (SEO, social)
├── Community engagement
└── Referral program

Phase 3: Growth (1,000+ users)
├── Paid acquisition (if unit economics work)
├── Partnerships
└── PR/Media
```

---

## 2. Reddit Strategy

### Finding the Right Subreddits

```
Search Strategy:
1. Search "[your topic] reddit" on Google
2. Look at r/findareddit
3. Check competitor mentions on Reddit
4. Browse related subreddits sidebar links
```

### Subreddit Analysis Template

| Subreddit | Members | Activity | Self-promo Rules | Fit Score |
|-----------|---------|----------|------------------|-----------|
| r/[name] | [X]k | [High/Med/Low] | [Strict/Moderate/Relaxed] | [1-5] |

### Reddit Posting Best Practices

**DO:**
```
✅ Lurk first (2-4 weeks minimum)
✅ Provide value before promoting
✅ Be genuine and transparent
✅ Engage in comments
✅ Share story, not pitch
✅ Ask for feedback, not sales
✅ Follow subreddit rules exactly
```

**DON'T:**
```
❌ Post and disappear
❌ Use marketing speak
❌ Spam multiple subreddits
❌ Create fake engagement
❌ Ignore community norms
❌ Be defensive about feedback
```

### Reddit Post Templates

**Launch Post (Share What I Built):**
```
Title: I built [product] to solve [problem]. Here's what I learned.

Hey [subreddit],

I've been dealing with [problem] for [time]. I tried [solutions] but
they didn't work because [reasons].

So I built [product] that [unique approach].

Here's what I learned building it:
- [Learning 1]
- [Learning 2]
- [Learning 3]

You can check it out at [link] - it's free to try.

Would love your feedback, especially on [specific aspect].

---
Happy to answer any questions!
```

**Feedback Request:**
```
Title: Looking for feedback on my [category] tool for [audience]

I've been working on [product] for [time] and wanted to get some
honest feedback from this community.

The problem I'm solving: [problem]

My approach: [unique angle]

Current features:
- [Feature 1]
- [Feature 2]

I'm specifically wondering:
1. Does this solve a real problem for you?
2. What's missing that would make you use it?
3. Is the [specific element] clear?

Here's the link: [url]

Thanks in advance for any feedback!
```

**Value-First Post (Problem Discussion):**
```
Title: How do you handle [problem]? Here's my approach

I've been thinking about [problem] a lot lately, especially
after [personal experience].

Here's what I've tried:
- [Approach 1] - worked for [X] but not [Y]
- [Approach 2] - too [limitation]
- [Approach 3] - finally found something that works

The key insight was [insight].

I actually ended up building a tool around this approach
if anyone's interested: [link]. But I'm more curious how
others here handle this.

What's worked for you?
```

---

## 3. Hacker News Strategy

### What Works on HN

```
✅ Show HN posts (genuine launches)
✅ Technical deep-dives
✅ Transparent journey posts
✅ Unique technical approaches
✅ Solo founder stories
✅ Open source projects
```

### What Doesn't Work on HN

```
❌ Marketing speak
❌ Anything that feels like an ad
❌ "Revolutionary" claims
❌ Engagement bait titles
❌ Duplicate content
❌ Asking for upvotes
```

### HN Post Templates

**Show HN Launch:**
```
Title: Show HN: [Product] – [Brief description in ~60 chars]

Hi HN,

I built [product] because [genuine reason].

The problem: [explain the pain point]

My solution: [technical approach]

Tech stack: [what you used]

Interesting challenges:
- [Challenge 1 and how you solved it]
- [Challenge 2]

What's next: [roadmap]

Try it here: [url]

Would love feedback, especially from anyone who's dealt
with [specific problem].
```

**Ask HN (for discussion):**
```
Title: Ask HN: How do you handle [problem]?

I've been working on [context] and struggling with [specific issue].

I've tried:
- [Approach 1]
- [Approach 2]

But neither felt right because [reasons].

Has anyone found a good solution for this?
```

### HN Timing

```
Best times to post (Pacific Time):
- Weekday mornings: 6-9 AM PT
- Avoid: Weekends, late evenings

Engagement:
- Respond to EVERY comment quickly
- Be humble and accept feedback
- Don't be defensive
- Upvote thoughtful comments
```

---

## 4. Twitter/X Strategy

### Building in Public Playbook

**Content Types:**
```
Progress updates: "Just shipped [feature]. Here's why..."
Learnings: "I was wrong about [X]. Here's what I learned..."
Behind the scenes: "Here's how I built [feature]..."
Numbers: "Week 4: X users, $Y revenue. Here's what's working..."
Wins & losses: "Almost gave up today. Here's why I didn't..."
```

**Thread Framework:**
```
Tweet 1: Hook (problem or bold claim)
Tweet 2-4: The story/insight
Tweet 5: Key takeaway
Tweet 6: CTA (soft, not salesy)
```

### Twitter Post Templates

**Launch Tweet:**
```
Just launched [Product] 🚀

[One sentence: what it does]

Built this because [personal reason].

3 things that make it different:
• [Differentiator 1]
• [Differentiator 2]
• [Differentiator 3]

Try it free: [link]

Would love your feedback 🙏
```

**Progress Update:**
```
[Product] Week [N] update:

📊 Numbers:
• [X] signups (up Y%)
• [X] active users
• $[X] revenue

🎯 What worked:
• [Thing 1]
• [Thing 2]

🤔 What didn't:
• [Thing 1]

Next week: [Focus]

Building in public, AMA 👇
```

**Learning Thread:**
```
I spent [X] hours/weeks on [thing] and here's what I learned:

🧵 Thread:

1/ [Key insight]

[Explanation]

2/ [Second insight]

[Explanation]

3/ [Third insight]

[Explanation]

TL;DR: [Summary]

[Soft CTA if relevant]
```

### Hashtags & Engagement

```
Relevant hashtags:
#buildinpublic
#indiehackers
#startups
#saas
#[your niche]

Engagement strategy:
- Reply to similar accounts
- Quote tweet with insights
- Engage with your repliers
- Consistency > virality
```

---

## 5. Cold Outreach Templates

### Cold Email Framework

```
Subject: Quick question about [their specific challenge]

Hi [Name],

I noticed [specific observation about them/their company].

I'm building [product] that helps [audience] with [problem].
[One sentence on unique approach].

Would you be open to a quick look? I'd love your feedback
as someone who [relevant to them].

No pitch, just genuinely curious if this solves a real problem.

[Your name]

P.S. [Optional: specific thing you admire about their work]
```

### Cold DM Framework (Twitter/LinkedIn)

```
Hey [Name],

Been following your work on [specific thing]. Really liked
[specific piece of content/project].

Quick question: do you ever struggle with [problem your
product solves]?

I'm building something in this space and would love a
quick gut check from someone like you.

No worries if you're too busy - just thought I'd ask!
```

### Follow-up Sequence

```
Day 0: Initial outreach
Day 3: Follow-up #1 (if no response)
Day 7: Follow-up #2 (final)

Follow-up #1:
"Hey [Name], just floating this back up. Any thoughts on
[product/problem]? Happy to answer any questions."

Follow-up #2:
"Last ping on this! If [problem] isn't on your radar right
now, totally get it. Feel free to reach out if that changes.
Here's the link if you want to bookmark it: [url]"
```

### Personalization Checklist

Before sending:
```
- [ ] Used their name correctly
- [ ] Referenced something specific about them
- [ ] Made it relevant to their situation
- [ ] Kept it short (< 100 words)
- [ ] Clear ask (feedback, not sale)
- [ ] No attachments or multiple links
- [ ] Checked for typos
```

---

## 6. Channel Tracking Template

```markdown
## User Acquisition Tracking

### Weekly Summary
| Channel | Visitors | Signups | Conv % | Cost | CAC |
|---------|----------|---------|--------|------|-----|
| Reddit | | | | $0 | |
| HN | | | | $0 | |
| Twitter | | | | $0 | |
| Cold Email | | | | $0 | |
| Organic | | | | $0 | |
| **Total** | | | | | |

### Channel Performance
| Channel | Effort (hrs/wk) | Results | ROI | Keep/Drop |
|---------|-----------------|---------|-----|-----------|
| Reddit | | | | |
| HN | | | | |
| Twitter | | | | |

### Experiments This Week
| Experiment | Hypothesis | Result | Learning |
|------------|------------|--------|----------|
| [What you tried] | [Why] | [Outcome] | [Insight] |

### Next Week Plan
- [ ] [Action 1]
- [ ] [Action 2]
- [ ] [Action 3]
```

---

## 7. Acquisition Checklist by Stage

### Pre-Launch
```
- [ ] Build waitlist landing page
- [ ] Identify 5-10 target communities
- [ ] Start engaging in communities (no promo)
- [ ] Collect 10-20 email addresses from ideal users
- [ ] Prepare launch content for each channel
```

### Launch Week
```
- [ ] Personal outreach to waitlist
- [ ] Post on 2-3 relevant communities
- [ ] Share on Twitter (if active)
- [ ] Submit to ProductHunt (if applicable)
- [ ] Email direct contacts for feedback
```

### Post-Launch
```
- [ ] Follow up with early users
- [ ] Double down on working channels
- [ ] Set up referral program
- [ ] Start content marketing
- [ ] Optimize based on CAC data
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/acquire [audience]` | Channel strategy for audience |
| `/ua reddit` | Reddit posting strategy |
| `/ua hn` | Hacker News strategy |
| `/ua twitter` | Twitter/X strategy |
| `/ua email` | Cold email templates |
| `/ua track` | Acquisition tracking template |
