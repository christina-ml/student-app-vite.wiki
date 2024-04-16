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

# 8. Re‐organize code, add SingleTextInput, remove SearchBar, Add Tags,  update components

# 9. Add Loading States
- Fetch student grades, add loading state
- Add loading state for for student view

# 10. Navbar Layout

# 11. Add trash can to `StudentCard.tsx`
In `StudentCard.tsx`:
- Add trash can icon from React-Icons, wrap tags inside of a container with className `studentCard__tagCollectionRow`
- Change className `studentCard__toggleIcons` to `studentCard__actionItems`

In `App.tsx`:
- Add a container div with className `pageContainer`
- SCSS styling for `pageContainer` class in `App.scss`.

In `StudentDetailPage`:
- Add block of comments describing the "delete student" actions