# Indonesian Public Perception of AI in the Job Market (Power BI)

Portfolio Power BI dashboard analyzing **2,246** YouTube comments (`id_ai_job_perception_clean_v3.csv`) across **5 Indonesian creators**, built around methodological transparency, honest skew handling, and clear visual trade-offs.

## Dashboard Preview

- **Page 1 — Executive Overview:** `assets/page1_executive_overview.png`
- **Page 2 — Source, Diagnostics & Qualitative Evidence:** `assets/page2_diagnostics_evidence.png`
- **Page 3 — Exploratory Relations, Trends & Breakdown:** `assets/page3_exploratory_relations.png`

## Page Architecture

### Page 1 — Executive Overview
- **KPI Strip:** `Total Comments` (`2,246`), `Negative Share` (`66.38%`), `Unassigned Topic` (`59.57%`), `Opini Tegas Share` (`89.63%`), and `Zero Likes` (`68.39%`).
- **Core Visuals:** `topic_v3` × `sentiment_label` 100% stacked bar, `Total Comments` by `creator`, `Zero Likes` by `sentiment_label`, and an engagement asymmetry table (`Total Comments` & `Median Likes` per sentiment).
- **Canvas Caveat:** *Opini Umum / Lainnya* (59.57%) serves as a transparency bucket for implicit, slang, or philosophical remarks. IndoBERT may face domain shift on Indonesian sarcasm; 40-sample manual audit is scheduled post-release.

### Page 2 — Source, Diagnostics & Qualitative Evidence
- **Core Visuals:** Temporal volume (`video_year` × `Total Comments` by `sentiment_label`), tier friction (`tier` × `Negative Share`), and `source_angle` volume.
- **Qualitative Evidence:** Top-liked comments table (`comment_clean`, `creator`, `sentiment_label`, `topic_v3`, `likes`).
- **Canvas Caveat:** Likes are zero-inflated (68.39% zero-like comments, keeping median at 0), while viral outliers skew averages—making medians and zero-shares safer than means. YouTube sampling carries creator/audience bias across tiers and years; 40-sample manual audit is scheduled post-release.

### Page 3 — Exploratory Relations, Trends & Breakdown
- **Core Visuals:** Experimental scatter plot (`char_len` vs `sentiment_score`), `video_year` line trend (`Negative Share`), and a `tier`-restricted pie chart (`Total Comments`).
- **Canvas Caveat:** The pie chart is restricted to `tier` (not multi-topic composition), and scatter views on skewed engagement or text length are intended for rough pattern spotting rather than final correlation claims.

## Methodology, Skew & Audit Status

- **Sentiment Labeling:** IndoBERT-based sentiment predictions; sensitive to Indonesian sarcasm, irony, slang, and creator framing.
- **Topic Transparency Bucket:** `topic_v3` leaves **59.57%** under *Opini Umum / Lainnya* rather than forcing noisy keyword matches.
- **Zero-Inflated Engagement:** With **68.39%** zero-like comments and viral outliers, medians and zero-shares are prioritized over means.
- **Sampling & Temporal Context:** YouTube comment sampling reflects creator/audience bias and period gaps (e.g., 2022 legacy vs. 2025–2026), not a national survey.
- **Manual Audit (n = 40):** Scheduled post-release using a blind Google Colab/Sheets workflow (`audit/sentiment_audit_40_sample.csv`). Once completed, update the Page 1–2 text boxes and this README with the observed agreement percentage and top error mode (e.g., *showed X% agreement (top error: sarcasm/irony)*).

## Repository Structure

```text
id-ai-job-perception-powerbi/
├── README.md
├── powerbi/
│   └── AI.pbix
├── assets/
│   ├── page1_executive_overview.png
│   ├── page2_diagnostics_evidence.png
│   └── page3_exploratory_relations.png
└── audit/
    └── sentiment_audit_40_sample.csv