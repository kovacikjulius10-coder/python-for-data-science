# Plan: Implement the MedHouseVal Count Histogram

## Problem and approach

Implement `plot_price_histogram(frame, bins=20)` in the notebook's DEMO FUNCTION cell. Convert `MedHouseVal` from the dataset's USD 100,000 units into dollars, then use Matplotlib to render a count histogram and return its figure and axes. Reject non-positive and non-integer bin counts with a clear `ValueError`, and keep the input DataFrame unchanged.

## Todos

1. Inspect the existing demo cell and confirm the expected input column.
2. Implement the histogram with dollar-scaled values, count-based bins, and clear axis labels; return `(figure, axes)`.
3. Validate bin counts, including booleans and non-integral values.
4. Verify with a small frame that the bars account for every input row and the frame is unchanged.

## Notes and considerations

- Keep the requested default of 20 bins.
- Reject booleans as well as other non-integer values; although `bool` is an `int` subtype in Python, it is not a meaningful bin count.
- The repository worktree already reports `assignment7.ipynb` as modified. Preserve its current changes and inspect/integrate them before any future edit to that file.
- Preserve the notebook's pre-existing execution output and avoid changing unrelated cells.
