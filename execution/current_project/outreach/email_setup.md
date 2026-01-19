# Email Setup for Cold Outreach

**Goal:** Set up steve@enrich.careerengine.us for cold email validation

---

## Option 1: AWS SES (Already Have It)

You already have AWS SES set up for careerengine.us. Quickest path:

### Steps:
1. **Add email identity in SES:**
   - Go to AWS SES → Verified Identities
   - careerengine.us is already verified
   - Create email address: steve@enrich.careerengine.us

2. **Set up receiving:**
   - Option A: Forward to your personal email
   - Option B: Use AWS WorkMail ($4/user/month)
   - Option C: Just send outbound, use Formspree for replies

3. **For sending cold emails:**
   - Use SES SMTP credentials
   - Or integrate with a cold email tool

---

## Option 2: Google Workspace (Simple but $6/mo)

If you want proper inbox management:
1. Add enrich.careerengine.us as a domain in Google Workspace
2. Create steve@enrich.careerengine.us
3. Full Gmail interface for sending/receiving

---

## Option 3: Free/Cheap Cold Email Tools

For actual cold email campaigns (tracking, sequences):

| Tool | Free Tier | Notes |
|------|-----------|-------|
| **Instantly.ai** | No free, $37/mo | Best deliverability |
| **Lemlist** | No free, $59/mo | Good for personalization |
| **Apollo.io** | 100 emails/mo free | Ironic but works |
| **Mailshake** | No free, $58/mo | Simple UI |
| **GMass** | 50 emails/day free | Gmail-based |

**Recommendation for validation:** Start with GMass (free) connected to a new Gmail, or just send manually from AWS SES to test messaging before paying for tools.

---

## Minimum Viable Setup

For quick validation, you don't need fancy tools:

1. **Set up SES to send from steve@enrich.careerengine.us**
2. **Forward replies to your personal email**
3. **Manually send 10-20 emails per day**
4. **Track in a simple spreadsheet**

If response rate is good, then invest in a proper cold email tool.

---

## Email Warming (Important)

New email addresses have low reputation. Before sending cold emails:

1. **Week 1:** Send to friends/colleagues, have them reply
2. **Week 2:** Start with 5-10 cold emails/day
3. **Week 3:** Scale to 20-30/day if no issues
4. **Week 4+:** Scale based on bounce rates

Never send 100 cold emails from a fresh address - it'll get blacklisted.

---

## DNS Records Needed

For good deliverability, ensure these are set up:
- SPF record (probably already done for careerengine.us)
- DKIM record (SES provides this)
- DMARC record (optional but helps)

---

## Next Steps

1. [ ] Decide: SES simple setup vs Google Workspace vs Cold email tool
2. [ ] Create steve@enrich.careerengine.us
3. [ ] Test send/receive works
4. [ ] Warm the address for 1-2 weeks
5. [ ] Start outreach with 5-10 emails/day
