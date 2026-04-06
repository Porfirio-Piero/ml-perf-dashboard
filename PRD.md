# PRD: ModelPerf - AI PM Dashboard for Model Evaluation

## Quick Summary

**What**: Dashboard for AI product managers to evaluate model predictions and generate stakeholder reports

**Target Users**: AI PMs, ML leads, data scientists

**Build Time**: 6 hours

---

## Problem

AI product managers manually evaluate model performance by uploading to labeling tools, filtering classes, counting TP/FP, and creating Confluence docs. This takes 2-4 hours per model.

**Solution**: Single-purpose dashboard for reviewing predictions, marking results, and generating reports in minutes.

---

## P0 Features (MVP)

### 1. Prediction Upload (1.5 hours)
- Accept CSV file with predictions
- Display in sortable table
- Show summary stats (total predictions, class distribution)

### 2. Smart Filtering (1 hour)
- Filter by class name
- Filter by confidence threshold (slider)
- Instant table update
- Show filtered count

### 3. TP/FP Marking (2 hours)
- Click row to select
- Press T for True Positive, F for False Positive
- Green/Red visual indicators
- Running precision/recall/F1 stats
- Undo key (U)
- Progress bar (% reviewed)

### 4. Report Export (1 hour)
- Generate Markdown report
- Include: date, model version, class breakdown, metrics
- One-click copy to clipboard
- Download as .md file

### 5. Session Save/Load (0.5 hours)
- Export current session as JSON
- Import saved session
- Browser storage backup

---

## Tech Stack

- **Frontend**: React + Vite + Tailwind CSS
- **Data Flow**: Client-side state only
- **Storage**: Browser localStorage + file export/import
- **Deploy**: Vercel static site

---

## Data Format

```typescript
// Input CSV
image_id, predicted_class, confidence, bbox
img001, cat, 0.95, [10,20,50,60]
img002, dog, 0.72, [30,40,80,90]

// Internal
interface Prediction {
  id: string;
  imageId: string;
  predictedClass: string;
  confidence: number;
  bbox?: number[];
  mark?: 'TP' | 'FP';
}
```

---

## Definition of Done

- [ ] Upload CSV and see predictions in table
- [ ] Filter by class and confidence
- [ ] Mark TP/FP with keyboard shortcuts
- [ ] See precision/recall/F1 update live
- [ ] Generate and download Markdown report
- [ ] Save and load review sessions
- [ ] Deployed to Vercel
- [ ] Works in Chrome

---

## Success Metric

**Before**: 2-4 hours per model evaluation
**After**: 30 minutes

---

## Build Order

1. Hour 1-2: Project setup, CSV upload, table view
2. Hour 3-4: TP/FP marking, keyboard shortcuts, metrics
3. Hour 5: Filtering, progress tracking
4. Hour 6: Report generation, export, deploy