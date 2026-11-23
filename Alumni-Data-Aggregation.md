**Authors**: Carlycia

How GradPace collects, validates, and aggregates data from submitted Alumni Surveys to update target role skill benchmarks and readiness scoring for current students.

> **Note:** While target role readiness scoring is active in the current GradPace prototype, automated ingestion from the [[Alumni Survey|Alumni-Survey]] is planned alongside the alumni conversion workflow. This document describes the end-to-end data aggregation pipeline connecting alumni responses to student benchmarking.

## Overview
GradPace bridges the gap between academic coursework and real-world hiring expectations by grounding its role benchmarks in alumni outcomes. Rather than relying solely on static job descriptions, the **Alumni Data Aggregation** process compiles verified post-graduation data—job titles, industries, top daily skills, and emerging skill suggestions—and feeds those metrics into [[Career Readiness Benchmarking|Career-Readiness-Benchmarking]].

## Process Workflow

### Stage 1: Submission & Validation
When an alumnus completes [[Submitting the Alumni Survey|Submitting-the-Alumni-Survey]], the system validates the payload before storing it:
- **Account & Uniqueness Check:** Confirms the user holds a verified **Graduated** account and has not previously submitted a survey (`1 submission per alumnus`).
- **Field & Length Validation:** Verifies that all required fields are present and within character limits:
  - `job_title`: Required string, max **150 characters**.
  - `industry`: Must match one of the **11 standardized industry categories** (e.g., *Software / Tech*, *IT services*, *Finance / Banking*, *Healthcare*, etc.).
  - `core_skills`: **1 to 5** valid skill IDs from GradPace's master skill catalog, with duplicates rejected.
  - `preparedness_rating` & `gradpace_helpfulness_rating`: Integers from **1 to 5**.
  - `suggested_skills`: **1 to 5** unique free-text entries, max **100 characters** each (deduplicated case-insensitively).
  - `feedback`: Required text up to **2,000 characters**.

### Stage 2: Anonymization
Before survey records enter the analytical dataset:
- Personally Identifiable Information (PII)—such as the alum's encrypted first/last name, email address, and user ID—is separated from the benchmark calculation pool.
- Aggregated role metrics displayed to students never expose individual alumni identities.

### Stage 3: Role Mapping & Skill Frequency Grouping
Validated responses are grouped by standardized **Target Role** and **Industry**:
1. **Job Title Normalization:** Submitted job titles (e.g., *Junior Software Engineer*, *Software Developer I*) are mapped to standardized Target Roles managed on the [[Admin Dashboard|Admin-Dashboard]].
2. **Core Skill Weighting:** For each Target Role, GradPace calculates how frequently each skill from the master catalog is reported by alumni working in that role. Skills cited by a higher percentage of alumni receive higher relevance weights in that role's benchmark profile.
3. **Emerging Skill Queue:** Free-text entries from the **Suggested Skills** field are normalized (trimmed and deduplicated across submissions) and surfaced on the [[Admin Dashboard|Admin-Dashboard]] so administrators can promote high-demand emerging skills (such as *Rust* or *AI tools*) into the official student skill catalog.

### Stage 4: Readiness Score & Skill Gap Recalculation
Once a Target Role's benchmark profile is updated:
- The role-specific readiness formula recalculates readiness percentages based on how closely a student's self-reported skills and proficiency levels match the updated skill requirements for their chosen role.
- Students who selected that role via [[Choosing a Target Role|Choosing-a-Target-Role]] see updated metrics when [[Viewing Your Readiness Score|Viewing-Your-Readiness-Score]] and [[Reviewing Skill Gaps|Reviewing-Skill-Gaps]].

## Data Flow Summary

| Stage | Input | Processing Action | Output |
| :--- | :--- | :--- | :--- |
| **1. Collection** | Completed [[Alumni Survey|Alumni-Survey]] form | Enforces 1-per-user limit, field lengths, and deduplication | Validated raw survey record |
| **2. Anonymization** | Raw survey record + User account | Strips user ID, name, and email from analytical payload | Anonymized career outcome record |
| **3. Aggregation** | Anonymized records grouped by role | Computes skill citation frequencies and queues suggested skills | Updated Target Role skill weights & admin skill suggestions |
| **4. Benchmarking** | Role skill weights + Student profile skills | Evaluates role-specific readiness formula | Updated Readiness Score & Skill Gaps on student views |

## Good to know
- **Admin Oversight:** Administrators can review aggregated alumni preparation ratings (`1–5` averages), inspect qualitative feedback, and approve suggested skills for addition to the master catalog from the [[Admin Dashboard|Admin-Dashboard]].
- **Role-Specific Scoring:** Readiness scores are never one-size-fits-all; switching your target role via [[Choosing a Target Role|Choosing-a-Target-Role]] evaluates your existing skills against that specific role's aggregated benchmark weights.

## Related Pages
- [[Converting to Alumni|Converting-to-Alumni]]
- [[Alumni Survey|Alumni-Survey]]
- [[Submitting the Alumni Survey|Submitting-the-Alumni-Survey]]
- [[Career Readiness Benchmarking|Career-Readiness-Benchmarking]]
- [[Admin Dashboard|Admin-Dashboard]]