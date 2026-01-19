# Multimedia Generation Skill

When Claude needs to create visual or video assets for marketing, landing pages, social media, or product demos.

**Updated:** 2026-01-14

---

## Available Tools

### Image Generation: Nano Banana
**Use for:**
- Landing page graphics
- Social media posts
- Product screenshots/mockups
- Marketing materials
- Icons and illustrations

**How to access:**
- Via API (if key provided)
- Or request Steve to generate specific images

### Video Generation: Veo3 + Nano Banana
**Use for:**
- Product demo videos
- TikTok/Reels content
- Explainer videos
- Social proof/testimonial style content
- "How it works" walkthroughs

**How to access:**
- Via Flow (Steve logs in)
- Request with specific script/storyboard

### Text Generation
**Use for:**
- Landing page copy
- Email sequences
- Social media captions
- Documentation
- Blog posts

**How to access:**
- Claude handles directly
- Or use Gemini API for alternative perspectives

---

## Workflow for Creating Assets

### 1. Image Assets
```
1. Define the need (what, where, dimensions)
2. Write a clear prompt describing the image
3. Request generation via Nano Banana
4. Review and iterate if needed
5. Deploy to landing page/social media
```

### 2. Video Assets
```
1. Write script (keep under 60 seconds for social)
2. Create storyboard/shot list
3. Request Veo3 generation via Flow
4. Add captions/text overlays if needed
5. Publish to TikTok/YouTube/landing page
```

### 3. Text Assets
```
1. Define audience and goal
2. Generate first draft
3. A/B test variations if possible
4. Measure performance (CTR, conversions)
5. Iterate based on data
```

---

## Asset Request Template

When requesting multimedia assets from Steve:

```markdown
## Asset Request

**Type:** [Image / Video / Both]
**Purpose:** [Landing page / Social media / Email / Other]
**Dimensions:** [1080x1080 / 1920x1080 / 9:16 vertical / etc.]

**Description:**
[Detailed description of what the asset should show]

**Script (for video):**
[Scene-by-scene breakdown if applicable]

**Reference style:**
[Links to similar assets or style description]

**Deadline:** [When needed]
```

---

## Building Custom Tools

If frequent multimedia generation is needed, Claude can build tools using provided API keys:

### Potential Automations
1. **Auto-generate social posts** - Text + image for scheduled posting
2. **Landing page asset pipeline** - Generate hero images, feature graphics
3. **Video thumbnail generator** - Create thumbnails for demo videos
4. **A/B test asset variants** - Generate multiple versions for testing

### Implementation
- Use Gemini API for text generation
- Use Nano Banana API for image generation
- Store assets in DO Spaces
- Integrate with landing page deployment

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/asset image [description]` | Request image generation |
| `/asset video [script]` | Request video generation |
| `/asset social [platform] [topic]` | Generate social media content |
| `/asset landing [product]` | Generate landing page assets |
