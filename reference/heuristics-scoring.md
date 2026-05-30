# Nielsen's 10 Usability Heuristics: Scoring Framework

Evaluate interfaces against Nielsen's principles. Each heuristic scored 0–4 (4 = genuine excellence, not mere adequacy).

## The 10 Heuristics

1. **System Feedback**: Keep users informed about what's happening through timely, appropriate feedback.
2. **User Language**: Use terminology and conventions familiar to the target audience.
3. **User Control**: Clear paths to exit unwanted states without extended processes.
4. **Consistency**: Predictable behavior across the interface reduces cognitive load.
5. **Error Prevention**: Proactive design that prevents problems outweighs reactive error messages.
6. **Recognition Over Recall**: Visible options minimize memory demands.
7. **Flexibility**: Shortcuts and customization serve expert users without complicating basics.
8. **Minimalist Design**: Every element should serve a purpose.
9. **Error Recovery**: Messages must be plain-language, specific, and actionable.
10. **Help Access**: Documentation should be contextual and task-focused.

## Scoring Scale (per heuristic)

- **4**: Genuinely excellent — proactive, delightful, sets the standard
- **3**: Solid — meets expectations, minor room for improvement
- **2**: Adequate — noticeable gaps, some friction
- **1**: Poor — consistent failures, significant user impact
- **0**: Missing — heuristic not addressed at all

## Cumulative Score Interpretation (0–40)

| Score | Status |
|-------|--------|
| 36–40 | Ship-ready with minor refinements |
| 28–35 | Solid foundation; address weak areas |
| 20–27 | Significant improvements needed |
| 12–19 | Major overhaul required |
| 0–11 | Complete redesign necessary |

## Issue Tagging

Tag individual findings P0–P3 based on user impact severity:
- **P0**: Blocks task completion
- **P1**: Violates standards
- **P2**: Causes friction
- **P3**: Polish opportunity

Use this framework as part of `/impeccable critique` — Assessment A scores each heuristic, Assessment B (detector) surfaces anti-patterns, and both are synthesized in the final report.
