# JM Working Group GitHub Organization Structure

This document outlines the recommended folder structure for the public documentation repository at `github.com/SPRFMO/JM_SCW_prep`.

## Overall Structure

```
JM_SCW_prep/
├── Benchmark_2026/
│   ├── Papers/
│   ├── Meeting_Preparation/
│   ├── Reports/
│   └── Templates/
├── MSE_2026/
│   ├── Papers/
│   ├── Meeting_Preparation/
│   ├── Reports/
│   └── Templates/
├── WorkingGroup_General/
│   ├── Terms_of_Reference/
│   ├── Templates/
│   └── Guidelines/
├── Dashboard/
│   └── submission_tracking.qmd
└── README.md
```

## Folder Descriptions

### `Benchmark_2026/`
Main folder for the May 2026 benchmark workshop in Lima, Peru.

**Papers/**
- BM-01_Base_Model/ (subdirectory for each paper)
- BM-02_RTMB_Implementation/
- BM-03_Indices_Review/
- BM-04_Projections_Scenarios/
- Supporting_Papers/ (for additional analyses or technical notes)

Naming convention: `BM-XX_Topic_Author(s)_YYYY-MM-DD_vX.qmd` or `.md`

**Meeting_Preparation/**
- Agendas/ (preparation meeting agendas)
- Reports/ (post-meeting summaries)
- Discussion_Documents/ (working documents for meetings)

**Reports/**
- Post-workshop summary
- Key decisions and action items
- Recommendations to SC

**Templates/**
- Paper_template.qmd
- Agenda_template.qmd
- Report_template.qmd

### `MSE_2026/`
Parallel structure for June 2026 MSE workshop.

**Papers/**
- MSE_01_OperatingModels/
- MSE_02_ProcedureEvaluation/
- Supporting_Papers/

**Meeting_Preparation/**
- Agendas/
- Reports/

### `WorkingGroup_General/`
Persistent working group materials.

**Terms_of_Reference/**
- Benchmark_ToR.qmd
- MSE_ToR.qmd
- JM_WG_ToR.qmd

**Templates/**
- Shared templates used across workshops

**Guidelines/**
- Paper preparation guidelines
- Naming conventions
- Version control practices

### `Dashboard/`
Quarto dashboard for tracking paper submissions and status.

## File Naming Conventions

### Papers
```
[Type]-[Number]_[Topic]_[Author(s)]_[YYYY-MM-DD]_v[X].qmd
```

Examples:
- `BM-01_BaseAssessment_Ianelli_2026-04-15_v1.qmd`
- `BM-03_IndicesReview_PeruChile_EU_2026-04-20_v2.qmd`
- `Supporting_AcousticSampling_NorthArea_2026-04-18_v1.qmd`

### Meeting Documents
```
[Type]_[Workshop]_[Date]_v[X].qmd
```

Examples:
- `Agenda_Benchmark_2026-04-12_v1.qmd`
- `Report_PrepMeeting_2026-04-15_v1.qmd`

## Workflow

### Paper Submission Process
1. Author creates draft in local workspace
2. Submits to chair (Jim Ianelli)
3. Chair adds to appropriate `Papers/` folder in GitHub
4. Dashboard automatically tracks submission
5. Author updates with version number as revisions come in
6. Final version marked in dashboard

### Meeting Preparation
1. Chair creates agenda from template
2. Circulates to working group 2 days before meeting
3. After meeting, report drafted from template
4. Report shared with group within 48 hours
5. Stored in appropriate `Meeting_Preparation/Reports/` folder

### Synchronization
- Private repo (`github.com/sprfmo/jjm`) is source of truth for analysis/code
- Public repo (`github.com/SPRFMO/JM_SCW_prep`) syncs documentation only
- Use `.gitignore` to exclude sensitive analysis files
- Regular syncs maintain consistency (weekly recommended)

## GitHub Best Practices for This Project

- **Commit messages**: `Add [type] [topic] by [author]` or `Update [document] v[X]`
- **Branches**: Main branch only (no feature branches needed)
- **Issues**: Use for tracking paper revisions, missing materials, action items
- **Releases**: Tag major milestones (e.g., `benchmark-papers-final`, `workshop-conclusions`)

## Local Workspace

Mirror this structure locally in `~/Downloads/SPRFMO/JMWG/JM_Prep_Benchmark_MSE` for drafting.

When ready to finalize:
1. Review and clean up files
2. Push to GitHub
3. Update dashboard
4. Notify working group

This keeps GitHub clean and authoritative.
