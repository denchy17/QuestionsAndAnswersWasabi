# Technical Architecture: AI-Powered Personalised Children's Book Generator

---

## 1. Technology Stack

### Visual Engine — Nano Banana 2

Nano Banana 2 (released 2026) supports **character consistency across up to 5 faces**, which makes it the right choice here over older models that struggled to keep characters recognisable from page to page.

The implementation uses **Image-to-Image** generation. The user uploads 1–3 reference photos of the child, mother, and father. A "Cartoon Stylizer" prompt is applied to each, and the same face embeddings are reused throughout the book — ensuring the characters look the same on page 1 and page 15.

Output is rendered at **2K resolution** (~$0.10 per image), keeping the PDF crisp whether viewed on a tablet or sent to a print service.

### Narrative Engine — Fine-Tuned LLM

A base model alone tends to produce generic results. A fine-tuned model (e.g., GPT-4.1 Mini or Gemini 3.1 Flash) trained on award-winning children's literature ensures the story follows a **Hero's Journey** structure appropriate for the target age group.

The LLM generates both the **story text** and the **visual prompts for Nano Banana 2** in a single pass, so the written narrative and the images are tightly aligned rather than produced independently and stitched together.

---

## 2. Information Architecture — Onboarding

The landing page collects four things:

| Input | Details |
|-------|---------|
| **The Cast** | 3 high-quality photos — child, mother, father — with clear face visibility |
| **The Setting** | Child's name, age, and favourite things (dinosaurs, space, unicorns, etc.) |
| **The Moral** | Parent selects a lesson to ground the story: sharing, bravery, kindness |
| **Privacy Notice** | Clear banner: *"Photos are processed in a volatile memory environment and purged immediately after the 10-minute generation window."* |

---

## 3. Timeline and Delivery

**Processing time:** 5–10 minutes per book.

During generation, display a *"Crafting your story..."* progress bar. Research on the **Labor Illusion** shows users assign more value to AI-generated output when they see the work being done — even if the underlying process is faster than the displayed timer suggests.

### MVP Development Schedule

| Day | Focus |
|-----|-------|
| Day 1 | API integrations (Nano Banana 2 / LLM) + basic webhook |
| Day 2 | Image-to-Image character consistency tuning |
| Day 3 | PDF generation engine + payment gateway |

---

## 4. Unit Cost Estimation — 15-Page Book (Worst Case)

| Item | Calculation | Cost (USD) |
|------|-------------|------------|
| Story generation | ~5,000 tokens (input + 15 pages output) | $0.02 |
| Image generation | 15 pages × $0.15 (4K resolution API) | $2.25 |
| Character training | Face-embedding processing (one-time per order) | $0.20 |
| PDF rendering | Serverless compute (AWS Lambda / Vercel) | $0.01 |
| **Total per book** | | **$2.48** |

**Batch API option:** Enabling 24-hour delivery drops the cost to approximately **$1.30 per book**.

At a retail price of **$19.99** (discounted from $29.99), the gross margin sits at roughly **85–90%**.
