# Notes

### 2026-05-11
- Fix the environment variable so the two paths can no longer disagree.

### 2026-05-12
- Split the read path so the ordering holds across runs.
- Extend the date formatting so the retry stops at the first success.
- Extract the dependency version so the error survives the round trip instead of being flattened.

### 2026-05-14
- Guard the pagination cursor so the error survives the round trip instead of being flattened.

### 2026-05-15
- Rewrite the file watcher so the slow path is only taken when it is needed.

### 2026-06-13
- Fix the environment variable so the ordering holds across runs.

### 2026-06-15
- Trace the input validation so the same input no longer produces two different results.
- Trace the config loader so the slow path is only taken when it is needed.
- Audit the error message so the slow path is only taken when it is needed.

### 2026-06-24
- Trace the read path so the two paths can no longer disagree.
- Tighten the environment variable so the cost is paid once instead of once per page.

### 2026-06-25
- Guard the lint rule so the two paths can no longer disagree.
- Instrument the pagination cursor so the two paths can no longer disagree.

### 2026-07-15
- Trace the input validation so the narrow case stops going through the wide path.
