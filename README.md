# 🎬 UGC Ad Content Pack — Minimalist Skincare

> **Prompt Engineering Task 2 (2026)** · AI Content Marketing using UGC Ads  
> Built for Future Interns · [futureinterns.com](https://futureinterns.com)

---

## 📌 What This Is

A complete, agency-ready **UGC (User Generated Content) Ad Content Pack** built using AI prompt engineering.  
This pack generates authentic, high-converting ad content that looks and sounds like real customer videos — not polished brand ads.

**Brand chosen:** [Minimalist](https://beminimalist.co) — a real Indian D2C skincare brand  
**Hero product:** 10% Niacinamide + Zinc Serum · ₹599  
**Target platforms:** Instagram Reels · YouTube Shorts · TikTok  
**Target audience:** 18–32 y/o urban women with oily / acne-prone skin

---

## 🗂️ Repository Structure

```
ugc-ad-content-pack/
│
├── README.md                        ← You are here
├── ugc_ad_content_pack.html         ← Full interactive app (open in browser)
│
├── prompts/
│   ├── hook-generator.md            ← Prompt to generate UGC hooks
│   ├── script-generator.md          ← Prompt to generate full ad scripts
│   └── caption-generator.md         ← Prompt to generate Instagram captions
│
└── outputs/
    ├── hooks.md                     ← 6 pre-generated hooks
    ├── scripts.md                   ← 3 full ad scripts
    ├── ctas.md                      ← 8 call-to-action lines
    └── captions.md                  ← 3 Instagram captions with hashtags
```

---

## 🚀 How to Use

### Option 1 — Open the HTML App (Recommended)
1. Download `ugc_ad_content_pack.html`
2. Open it in any browser (Chrome, Firefox, Safari)
3. Browse the **Content Pack** tab for all pre-built content
4. Switch to **AI Generator** to create fresh content using Claude
5. Switch to **Prompt Library** to copy reusable prompts for any brand

### Option 2 — Copy Prompts Directly
Go to the `prompts/` folder, copy any prompt, replace the `{variables}`, and paste into Claude / ChatGPT / Gemini.

---

## 🧠 Prompt System

All prompts follow a consistent structure built around 3 core frameworks:

### Framework 1 — Hook Generator
Generates 5–6 hooks per product across 6 hook types:

| Hook Type | What it does |
|-----------|-------------|
| Problem Hook | Opens with a pain the viewer instantly relates to |
| Curiosity Hook | Teases information the viewer doesn't know |
| Transformation Hook | Leads with a before/after result |
| Social Proof Hook | Uses numbers or community to build trust |
| Controversy Hook | Challenges a common belief or price assumption |
| Story Hook | Starts mid-story to create emotional pull |

### Framework 2 — Script Generator (Problem → Solution → CTA)
Every script follows this 5-part structure:

```
HOOK      → Attention-grabbing first line (under 10 words)
PROBLEM   → Relatable pain the viewer feels
SOLUTION  → Natural product introduction (not salesy)
RESULT    → Specific, believable transformation
CTA       → One casual, clear call to action
```

### Framework 3 — Caption Generator
Captions are built to feel organic:
- Start with emotion or relatable pain
- Include a soft CTA (save, link in bio)
- End with 5 targeted hashtags
- No corporate language

---

## 📦 Content Included

### Hooks (6)
| # | Type | Hook |
|---|------|------|
| 1 | Problem | POV: You've tried 10 serums and your pores still look like craters 😭 |
| 2 | Curiosity | Dermatologists use ONE ingredient for oily skin — and it's not what you think. |
| 3 | Transformation | My skin looked the same for 3 years. Then I used this for 21 days. |
| 4 | Social Proof | 1.2 million people in India switched to this serum. Here's why I finally tried it. |
| 5 | Controversy | I'm sorry but your ₹3,000 serum is doing the exact same thing as this ₹599 one. |
| 6 | Story | I started using this during my exams when my skin completely broke out… this is week 3. |

### Ad Scripts (3)
1. **Pores & Oil — The 60-sec Reel** · Instagram Reels · ~55 sec
2. **Acne Marks — The Honest Review Format** · Instagram Reels / YouTube Shorts · ~60 sec
3. **The Dupe Culture Angle — Trending Format** · Instagram Reels · ~50 sec

### CTAs (8)
- Link in bio — grab yours before it sells out again.
- Under ₹600. Free shipping. No excuses.
- DM me 'SKIN' and I'll send you the exact routine.
- Save this post for the next time you're about to overpay for skincare.
- Use code GLOW10 for 10% off — link in bio.
- Comment 'PORES' below and I'll reply with my full routine.
- This is your sign to finally try it. Link in bio.
- Tag someone who needs to see this.

### Instagram Captions (3)
Three full captions with hashtags targeting the skincare/beauty niche in India.

---

## 🔁 Reusable Prompt Variables

To adapt any prompt for a different brand, replace these variables:

| Variable | Replace with |
|----------|-------------|
| `{product}` | Product name (e.g. Niacinamide 10% Serum) |
| `{brand}` | Brand name |
| `{category}` | Category (skincare, cafe, SaaS, gym…) |
| `{price}` | Price point |
| `{audience}` | Target audience description |
| `{pain}` | Core pain point the product solves |
| `{usp}` | Unique selling proposition |
| `{platform}` | Instagram Reels / YouTube Shorts / TikTok |

---

## 🤖 AI Tools Used

| Tool | Used for |
|------|----------|
| **Claude (Anthropic)** | Script writing, hook generation, caption drafting |
| **ChatGPT (OpenAI)** | Prompt iteration and tone testing |
| **Google Gemini** | Platform-specific content adaptation |

---

## ⚙️ AI Generator — Setup

The HTML app includes a live AI Generator powered by the Anthropic Claude API.

1. Get your API key from [console.anthropic.com](https://console.anthropic.com)
2. Open `ugc_ad_content_pack.html` in a browser
3. Click the **AI Generator** tab
4. Paste your API key (`sk-ant-...`) in the key field
5. Select content type (Hooks / Script / Captions)
6. Choose a platform and optional custom angle
7. Click **Generate ↗**

> **Model used:** `claude-sonnet-4-20250514`  
> **Max tokens:** 1000 per generation

---

## 🎯 Key Features

- ✅ Authentic UGC tone — sounds like a real customer, not a brand
- ✅ 6 hook variations per product for A/B testing
- ✅ Proven ad framework (Hook → Problem → Solution → Result → CTA)
- ✅ Platform-specific content (Reels, Shorts, TikTok)
- ✅ Reusable prompt structure — plug any brand in
- ✅ Live AI generation inside the app
- ✅ One-click copy for every piece of content
- ✅ Zero dependencies — single HTML file, runs in any browser

---

## 📋 Use Cases

This content pack is ready to send directly to:

- **Marketing agencies** — as a deliverable template system
- **Brand founders** — as ready-to-use ad scripts
- **Content creators** — as hooks and captions for Reels
- **Paid media buyers** — as ad copy for Meta / YouTube campaigns
- **Freelancers** — as a replicable workflow for UGC clients

---

## 📄 License

This project is submitted as part of the **Future Interns Prompt Engineering Task 2 (2026)**.  
Free to use, adapt, and extend for educational and professional purposes.

---

*Made with Claude · Minimalist Skincare · Prompt Engineering Task 2 (2026)*
