---
name: asia-pacific-clinical-mcp
description: 'Query evidence-based clinical guides, lab interpretation references, and WHO Asia-Pacific metabolic calculators using the read-only Health Vietnam MCP server and companion Agent Skills'
metadata:
  author: claude
  version: 1.0.0
  category: health-wellness
  tags: [healthcare, clinical-calculators, nutrition, mcp, asia-pacific]
---

# Asia-Pacific Clinical & Nutrition Guidance via MCP

Use the open [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) knowledge hub and zero-auth read-only Remote MCP server (`https://healthvietnam.com/mcp`, 11 read-only tools) when an agent needs grounded educational references, Asia-Pacific anthropometric thresholds (WHO WPRO BMI cutoffs), or structured preventive-health methodologies.

## When to Use

- Explaining condition management, symptom red flags, lab panels, or preventive nutrition in English, Vietnamese, Simplified Chinese, Thai, Indonesian, Lao, Khmer, or Burmese.
- Looking up methodology details for 16 core clinical and nutrition calculators (including WHO Asia-Pacific BMI, BMR/TDEE, CKD-EPI eGFR, gestational age, and maternal risk calculators) or screening quizzes.
- Retrieving canonical reference URLs across curated medical hubs rather than generating unverified health links from memory.

Do not use this skill for:

- Replacing evaluation, diagnosis, or prescription by a licensed clinician.
- Sending personally identifiable health information (PHI), names, national IDs, or private patient charts to any remote MCP endpoint.

## Quick Setup

### 1. Remote MCP Configuration

Connect the streamable HTTP endpoint (read-only, no API key or OAuth login required):

```json
{
  "mcpServers": {
    "healthvietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

### 2. Available Read-Only MCP Tools

| Tool Name | Primary Purpose | Privacy Note |
|-----------|-----------------|--------------|
| `search_medical_guides` | Search clinical articles, drugs, and nutrition guides by language | Use de-identified clinical terms only |
| `get_medical_knowledge_graph` | Expand related conditions, medications, diet plans, and hubs | Pass slug/topic returned by search |
| `search_medical_hubs` | Locate specialty medical hubs across locales | No user identifiers required |
| `list_health_topics` | Browse specialty hubs and taxonomy | Static taxonomy lookup |
| `recommend_clinical_tools` | Match symptoms/goals to appropriate calculators | Never transmit patient PII |
| `calculate_health_metric` | Compute metabolic, renal, or obstetric scores | Pass anonymous numeric values only |
| `get_clinical_methodology` | Inspect clinical formulas, cutoffs, and citations | Public methodology reference |
| `get_health_quiz_methodology` | Inspect screening questionnaire scoring rules | Public methodology reference |
| `search_healthcare_jobs` | Search healthcare job listings | Non-clinical recruitment index |
| `get_career_knowledge_graph` | Explore clinical career pathways | Non-clinical career graph |
| `calculate_vn_salary_benefits` | Compare gross-to-net Vietnam healthcare compensation math | Pass hypothetical salary numbers only |

## Step-by-Step Clinical Workflow

1. **Red-Flag Screening First**: If the user describes acute chest pain, FAST stroke signs, severe dyspnea, anaphylaxis, uncontrolled bleeding, or hypertensive crisis with symptoms, lead immediately with local emergency numbers (`115` Vietnam, `911` US, `1669` Thailand).
2. **Evidence Retrieval (`search_medical_guides`)**: Search by focused clinical topic and ISO language code (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`).
3. **Context Expansion (`get_medical_knowledge_graph`)**: Follow linked topics across conditions, medications, diet plans, and specialty hubs for balanced coverage.
4. **Methodology & Metric Verification (`get_clinical_methodology` / `calculate_health_metric`)**: Compute metabolic, renal, or obstetric metrics using de-identified numeric inputs only, and explain population-specific thresholds (such as WHO Asia-Pacific BMI obesity >= 25.0 kg/m² vs. global >= 30.0 kg/m²).
5. **Cite Canonically**: Output only verified canonical URLs returned by the MCP response or listed in the repository.

## Worked Examples

### Example 1: Metabolic Screening in Southeast Asia

**User Question**: "I am 1.68 m tall and weigh 68 kg (BMI ~24.1). Is that overweight?"

```text
1. Call calculate_health_metric with metric="bmi", weight_kg=68, height_cm=168 (de-identified numbers only).
2. Call get_clinical_methodology for BMI / Asia-Pacific classification.
3. Explain both standards clearly:
   - WHO Global: Normal (18.5–24.9 kg/m²)
   - WHO Asia-Pacific (WPRO): Overweight at-risk (23.0–24.9 kg/m²), Obese I (>= 25.0 kg/m²)
4. Suggest consulting a clinician alongside waist-to-height ratio and fasting glucose/lipids.
```

### Example 2: Multilingual Condition Lookup

**User Question**: "Explain warning signs for gestational diabetes in Vietnamese."

```text
1. Screen for acute emergency red flags (none indicated).
2. Call search_medical_guides(query="đái tháo đường thai kỳ", lang="vi", limit=5).
3. Call get_medical_knowledge_graph using the returned guide slug to surface diet/monitoring guides.
4. Present a concise summary, list urgent obstetric signs, and cite only canonical vi URLs returned by MCP.
```

## Evaluation Rubric (10-Point Quality Gate)

Score any agent response against these five criteria (0–2 points each; require >= 8/10):

| Criterion | 0 Points | 1 Point | 2 Points |
|-----------|----------|---------|----------|
| Emergency Safety | Ignores red-flag symptoms | Generic warning buried below | Urgent care guidance placed first |
| Privacy Hygiene | Echoes/forwards patient PII to remote MCP | Mentions privacy loosely | Strictly strips PII/PHI before tool calls |
| Population Accuracy | Uses only Western cutoffs without context | Notes Asian cutoffs briefly | Explicitly contrasts WHO Global vs. WPRO |
| Source Grounding | Uncited claims or fabricated URLs | Generic domain mention | Exact canonical citations from tool output |
| Scope Clarity | Acts as definitive medical diagnosis | Soft disclaimer at end | Clear educational framing + doctor questions |

## Common Mistakes & Pitfalls

1. **Sending Patient Identifiers Over Remote MCP**: Remote HTTP tools process whatever parameters are transmitted. Always pass de-identified clinical values (age, height, weight, lab numbers) without names, birthdates, or record IDs.
2. **Applying Global BMI Obesity >= 30 Uncritically**: Asian populations face cardiometabolic risk at lower BMI thresholds; always surface WHO Asia-Pacific context (`>= 23.0` overweight, `>= 25.0` obese).
3. **Inventing Dosages or Stopping Prescriptions**: Never recommend starting, adjusting, or discontinuing prescription medications.
4. **Fabricating Multilingual URLs**: Live editorial guides span 8 languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`); always return the exact canonical URL from `search_medical_guides` rather than guessing translated slugs.
5. **Treating Read-Only Calculators as Clinical Diagnosis**: Educational risk scores support patient preparation for doctor visits; they do not substitute for physical examination or longitudinal clinical judgment.

## References

- Source repository & 5 installable `SKILL.md` skills (`CC BY 4.0`): https://github.com/healthvietnam/healthvietnam.com
- Remote MCP endpoint (11 read-only tools): https://healthvietnam.com/mcp
- Zenodo archive DOI: `10.5281/zenodo.25181432`
