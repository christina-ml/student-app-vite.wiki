# Welcome to the student-app-vite wiki!

Before starting: Build the Student App backend, test all endpoints.

# Learning Objectives
The goal of this app is to build a Student App frontend using Vite and TypeScript. To be able to connect the backend to the frontend for a Full Stack Web Application.

## Documentation
- [Vite](https://vitejs.dev/)
- [TypeScript](https://www.typescriptlang.org/)

# 1. Project Setup

# 2. StudentList Component

# 3. StudentCard Component

# 4. Fonts and Colors

# 5. SearchBar Component
- Add SearchBar component to StudentList component
## Testing
- [Vitest](https://vitest.dev/)

# 6. StudentCard Component: Grades
- [React-Icons](https://react-icons.github.io/react-icons/)
- Toggle button to show/hide grades

# 7. React Routing, Student Details Page Component
- Add routes to show all students, and students by their ID
- Show details for each student

# 8. Re‐organize code, remove SearchBar, add SingleTextInput, Add Tags
- Delete `SearchBar.tsx` component.
- Add `SingleTextInput.tsx` component: This is similar to the existing `SearchBar.tsx` component that was just deleted.
- Add scss from `SearchBar.scss` to `SingleTextInput.scss`, removing `width: 93%`
- Move test folder and rename `SearchBar.test.tsx` to `SingleTextInput.test.tsx`. File renamed without changes.
- In `StudentCard.tsx` import `SingleTextInput.test.tsx`:
  - Add `grades = []` to deconstructed props
  - Add state for `tags, setTags`
  - Add state for `tag, setTag`
  - Show `tags` in TSX
  - Add `SingleTextInput` in a div underneath the tags
- In `StudentCard.scss`
  - Add SCSS styling for `tagCollection` and `tag`
- In `StudentList.tsx`
  - Replace import for `SearchBar` with `SingleTextInput`
  - Add `SingleTextInput` inside the TSX above the `filteredStudents.map()`
- In `designUtils/_colors.scss`
  - Update colors for `$background-gray` and `$tab-background`