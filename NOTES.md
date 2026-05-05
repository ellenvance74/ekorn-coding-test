## Thought Process

I approached this task by breaking it into clear stages:

Fetch data → Transform data → Render UI → Enhance UX

---

## Data Handling

I first inspected the API response in `src/lib/data.ts` to understand the raw structure.

This included:
- Combining first and last names
- Calculating age from the birthdate
- Calculating the average score
- Converting booleans into "Yes"/"No" labels
- Deriving pass status from the average score

All calculations are performed once during transformation rather than in the UI.

---

## Implementation Approach

I implemented data fetching inside `onMount`, handling loading and error states to ensure the UI responds appropriately in all scenarios.

I validated the transformation logic on a single item before applying it across the dataset using `.map()`.

The UI was built incrementally:
- First rendering raw data
- Then structuring the layout
- Finally applying styling to match the Figma design

---

## UI & Styling

The layout uses CSS Grid for the card layout and Flexbox for aligning content within each card.

I matched the Figma design as closely as possible, refining spacing, typography, and alignment using visual comparison.

The layout is responsive:
- 3 columns on larger screens
- 1 column on mobile

Conditional styling is applied to highlight "No" values in red.

---

## Additional Features

To demonstrate attention to detail, I added:
- Search (case-insensitive)
- Filter to show only active students
- Sorting by name and average score
- Loading and error states

These features are implemented using derived state, keeping the original dataset unchanged.

---

## Assumptions

- The Figma design did not include controls, so search, filter, and sort were added above the grid as enhancements.
- Minor spacing adjustments were made to account for differences between Figma and browser rendering
- Sorting by score is descending by default

---

## LLM Usage

I used ChatGPT as a support tool during development, mainly for:
- clarifying Svelte patterns
- troubleshooting CSS layout and alignment issues
- sanity-checking my approach and implementation choices

---

## Future Improvements

- Add unit tests for data transformation logic (e.g. age and average score calculations)
- Extract reusable components (e.g. StudentCard) as the UI grows
- Improve accessibility (e.g. keyboard navigation and ARIA attributes)


