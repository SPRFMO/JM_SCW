# JM Working Group Organization System - Workflow Guide

This guide explains how to use the organizational system for the Jack Mackerel (JM) Working Group, including the benchmark and MSE workshops.

## Overview

The system has three main components:

1. **GitHub Repository** (`github.com/SPRFMO/JM_SCW_prep`): Official source of truth for documentation
2. **Local Workspace** (`~/Downloads/SPRFMO/JMWG/JM_Prep_Benchmark_MSE`): Where you draft and work
3. **Tracking Dashboard** (`submission_tracking_dashboard.qmd`): Real-time status of papers

### Role of Each Component

| Component | Purpose | Access | Who Uses |
|-----------|---------|--------|----------|
| GitHub (Public) | Official documentation and papers | Read/Write (approved authors) | Working group, SPRFMO, public |
| Local Workspace | Drafting and revision | Local only | You and collaborators |
| Dashboard | Status tracking and visibility | Generated from data | Working group, stakeholders |
| Private Repo (jjm) | Analysis and code | SPRFMO team only | Analysis team |

---

## Paper Submission Workflow

### For Authors Submitting Papers

1. **Receive Assignment**
   - You are assigned to write BM-01, BM-02, BM-03, or BM-04
   - Receive relevant data, templates, and guidelines
   - Deadline: **May 1, 2026**

2. **Draft Phase** (Local workspace)
   - Create folder: `~/Downloads/SPRFMO/JMWG/JM_Prep_Benchmark_MSE/Benchmark_2026/Papers/[Paper_ID]_[Title]/`
   - Use `Paper_template.qmd` as starting point
   - Name drafts: `BM-XX_Topic_Author_YYYY-MM-DD_v1.qmd`
   - Share with co-authors for feedback
   - Track versions (v1, v2, v3, etc.)

3. **Ready for Submission**
   - Clean up file (no internal notes or comments)
   - Verify all figures and tables render correctly
   - Test by running: `quarto render yourfile.qmd --to docx`
   - Notify chair: "Ready for submission"

4. **Chair Receives & Uploads**
   - Chair receives your final draft by May 1
   - Chair uploads to GitHub: `Benchmark_2026/Papers/BM-XX_Topic_Author_YYYY-MM-DD_v1.qmd`
   - Chair updates dashboard with submission date and status
   - Chair notifies you: "Paper received and posted to GitHub"

5. **Pre-Workshop Review** (May 2-5)
   - SC members review and may request minor revisions
   - Authors may submit `v2` with updates
   - Final version posted by May 5

6. **Workshop** (May 18-22)
   - Paper is presented and discussed
   - Notes on workshop feedback recorded

7. **Final Version** (Due June 1)
   - Incorporate workshop feedback
   - Submit final `v3` or later
   - Chair posts to GitHub
   - Included in final submission to SC14

---

## Meeting Preparation Workflow

### Planning a Preparation Meeting

1. **Chair Creates Agenda**
   - Use `Agenda_Template.qmd`
   - Name: `Agenda_PrepMeeting_[YYYY-MM-DD]_v1.qmd`
   - Store in: `Benchmark_2026/Meeting_Preparation/Agendas/`
   - **Timing:** Circulate 2 days before meeting

2. **Sample Agenda (Week Before Meeting)**
   ```
   Preparation Meeting #2 - April 12, 2026
   - Status updates on BM-01, BM-02 (10 min each)
   - Data availability confirmation (15 min)
   - Discussion of index standardization approaches (20 min)
   - Next steps and deadlines (5 min)
   ```

3. **Circulate Agenda**
   - Email to all WG members
   - Link to GitHub version
   - Ask for agenda additions by [date]

### Holding the Meeting

- Record key points and decisions
- Note any blockers or issues
- Track action items with owners and deadlines
- Keep attendance list

### Post-Meeting Report

1. **Chair Drafts Report**
   - Use `Report_Template.qmd`
   - Name: `Report_PrepMeeting_[YYYY-MM-DD]_v1.qmd`
   - Store in: `Benchmark_2026/Meeting_Preparation/Reports/`
   - Complete within 24 hours while discussion is fresh

2. **Report Contents**
   ```
   ✓ Key decisions made
   ✓ Action items with owners
   ✓ Status table showing paper progress
   ✓ Concerns/blockers identified
   ✓ Next meeting date and focus
   ```

3. **Circulate Report**
   - Email to WG with GitHub link
   - Allow time for corrections/additions (24-48 hrs)
   - Finalize and commit to GitHub

---

## Dashboard Management

### Updating the Dashboard

The `submission_tracking_dashboard.qmd` file contains a data table at the top. Update it with:

**For Each Paper:**
- Lead author name
- Current status (Not Started → In Preparation → Submitted → Revised → Final)
- Submission date (when received)
- Recent notes

**Example Update:**

```r
papers <- tibble::tribble(
  ~PaperID, ~Title, ~LeadAuthor, ~Contributors, ~Status, ~Submitted, ~DueDate, ~Notes,
  "BM-01", "Base Assessment Model", "Smith, J.", "Peru, Chile teams", "Submitted", "2026-04-28", "2026-05-01", "Framework complete",
  "BM-02", "RTMB Implementation", "Johnson, K.", "AFSC, Chile", "In Preparation", "Not yet", "2026-05-01", "Testing validation",
  # ... etc
)
```

### Rendering the Dashboard

**To create HTML version:**
```bash
quarto render submission_tracking_dashboard.qmd --to html
```

**To share with group:**
1. Render to HTML
2. Upload to Teams or email as attachment
3. Update monthly or after major milestones

---

## Local Workspace Organization

### Recommended Local Structure

```
~/Downloads/SPRFMO/JMWG/JM_Prep_Benchmark_MSE/
├── Benchmark_2026/
│   ├── Papers/
│   │   ├── BM-01_BaseModel/
│   │   │   ├── BM-01_BaseModel_Smith_2026-04-15_v1.qmd
│   │   │   ├── BM-01_BaseModel_Smith_2026-04-20_v2.qmd
│   │   │   └── figures/
│   │   ├── BM-02_RTMB/
│   │   ├── BM-03_Indices/
│   │   └── BM-04_Projections/
│   ├── Meeting_Prep/
│   │   ├── Agendas/
│   │   ├── Reports/
│   │   └── Discussion_Docs/
│   └── Templates/
├── MSE_2026/
│   ├── Papers/
│   └── Meeting_Prep/
├── Dashboard/
│   └── submission_tracking_dashboard.qmd (master copy)
└── README.md
```

### Workflow: Local → GitHub

1. **Work locally** in your paper folders
2. **When ready**, test render:
   ```bash
   quarto render BM-01_BaseModel_Smith_2026-04-15_v1.qmd
   ```
3. **Notify chair** with the file
4. **Chair reviews** and uploads to GitHub
5. **You pull latest** to stay synced
6. **Repeat** for revisions (v2, v3, etc.)

---

## Key Deadlines

| Deadline | Task |
|----------|------|
| May 1, 2026 | All papers due to chair |
| May 5, 2026 | Papers posted to GitHub, pre-workshop reviews begin |
| May 12-16, 2026 | Benchmark workshop in Lima |
| May 18-22, 2026 | SCW16 workshop (if combined) |
| June 1, 2026 | Final revised papers due |

---

## Communication Protocol

### Paper-Related

**Author → Chair:**
- Draft ready: "Ready for submission - [Paper ID]"
- Revision available: "Revision v2 ready - [Paper ID]"
- Final version: "Final version for June 1 deadline - [Paper ID]"

**Chair → Working Group:**
- Paper received: "[Paper ID] received and posted to GitHub"
- Status update: Monthly dashboard update via email
- Deadline reminder: 1 week before major deadlines

### Meeting-Related

**Chair → Working Group:**
- Agenda: 2 days before meeting
- Report: Within 24 hours of meeting
- Action items: Highlight new assignments/deadlines

---

## Templates Quick Reference

| Document | File | Use When |
|----------|------|----------|
| Paper | `Paper_template.qmd` | Writing BM-01, BM-02, BM-03, or BM-04 |
| Agenda | `Agenda_Template.qmd` | Planning preparation meeting |
| Report | `Report_Template.qmd` | Summarizing meeting outcomes |
| Dashboard | `submission_tracking_dashboard.qmd` | Updating paper status |

---

## Troubleshooting

### "My paper won't render"
- Check for special characters or missing references
- Verify all figures exist in correct paths
- Try: `quarto render file.qmd --to html` for more detail
- Contact: Quarto documentation or chair

### "I don't know the status of paper X"
- Check the latest dashboard render
- Email chair for quick update
- Papers should be posted to GitHub within 24 hours

### "I missed a deadline"
- Contact chair immediately
- Communicate revised timeline
- Update dashboard with new date

---

## Questions?

Contact: **Dr Jim Ianelli** (Chair, JM Working Group)
Email: [jim.ianelli@noaa.gov or equivalent]

---

*Last Updated: April 3, 2026*
*Next Review: May 1, 2026*
