# EDUVANCE manual verification checklist

Run the static site with `python -m http.server 8000`, then open `http://localhost:8000`.

- [ ] Landing page links scroll to their sections.
- [ ] Workspace opens and closes; Escape closes it.
- [ ] Mobile section menu opens and navigation changes views.
- [ ] Sample dataset loads and is labeled synthetic.
- [ ] CSV import rejects non-CSV files and malformed/empty data.
- [ ] Search, sorting, and pagination update the table.
- [ ] Missing-value fill/remove operations update a working copy.
- [ ] Duplicate removal updates counts.
- [ ] Numeric type conversion and outlier review work.
- [ ] Charts redraw from selected dataset columns.
- [ ] Cleaned CSV and project report download.
- [ ] Theme toggle works.
- [ ] Reduced-motion preference is respected.
- [ ] Browser console has no uncaught errors.

There is no automated browser-test harness in this static repository yet. Do not treat this checklist as evidence that checks have passed.
