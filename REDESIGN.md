# Task Tracker Redesign

## Files Changed
- `client/index.html`: Added the Plus Jakarta Sans Google Font and updated the page title.
- `client/src/App.css`: Created an external stylesheet with the new layout, spacing, and colour palette (`#F4F5F9` background, `#FFFFFF` cards, `#5B4BDB` primary accent, `#1F2430` text, `#6B7280` muted text, and pale-tinted priority badges).
- `client/src/App.jsx`: Connected `App.css` (`import "./App.css";`), removed all inline `style={{ ... }}` attributes and the old `border="1"` table attribute, and replaced them with semantic CSS classes. Other changes:
  - The form and table are now cards.
  - The filter buttons sit in a `filter-bar`, and the active one is highlighted.
  - Priority is shown as a coloured badge, and tasks with no due date show "—".
  - Edit, Save, Cancel and Delete are styled buttons.
  - A blank-title check was added to add and edit.
- The server and the app logic (state, fetch calls, filtering) were not changed.

## AI Tools and Prompts Used
- **Claude (Anthropic)**: used to plan the work step by step and to suggest the design I took to my group.
  1. "They haven't met yet, what can I decide, then I show them and we can make the adjustment, please step by step." Claude suggested the layout, the colour palette (`#F4F5F9` background, `#FFFFFF` cards, `#5B4BDB` accent, tinted priority badges), fonts and spacing.
  2. "I want to change the font to something simple." I picked Plus Jakarta Sans.
- **Google AI Studio**: I took Claude's design suggestion to AI Studio, which generated the code.
  1. "Move the inline styles in App.jsx into an App.css file."
  2. "Apply a light grey-lavender background (`#F4F5F9`), white cards (`#FFFFFF`), indigo buttons/active filter (`#5B4BDB`), and tinted priority badges (`#DC2626`, `#F59E0B`, `#16A34A`)."
  3. "Keep the App.jsx changes minimal without adding extra features that complicate the code."

## How I Checked AI's Code
- Compared the new `App.jsx` with the original to confirm that only class names, the CSS import and the blank-title check changed.
- Tested adding a task, toggling the checkbox, editing a title (Save and Cancel), deleting a task, and filtering between All, Active, and Done.
- Refreshed the browser to confirm all changes persisted in `server/data/tasks.db`.

## One Thing AI Got Wrong
- AI Studio initially added extra features (search bar, sorting, overdue labels, and undo banners) and left an inline style on the Save button. I asked it to remove the unnecessary features and move the button styling into `App.css` so the code stayed clean and easy to follow.