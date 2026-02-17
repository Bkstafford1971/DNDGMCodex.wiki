# Customization & Extending

## Adding More Local Data

Follow the `feats.json` pattern:

1. Create `new-data.json` (same structure: array of objects with `name`, `benefits`, etc.)
2. In `script.js` → modify `fetchData()` to serve local file when `target === 'new-data'`
3. Update `renderResults()` and `viewDetails()` to handle the new route

## Improving Search

Current search → monsters only. Extend `handleSearch()`:

```js
// Example: add spells
if (currentCategory === 'spells') {
    fetch(`${API_BASE}/spells/?search=${query}&limit=50`)
}