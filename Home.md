# Welcome to the student-app-vite wiki!

Before starting: Build the Student App backend, test all endpoints.

# Learning Objectives
The goal of this app is to build a Student App frontend using Vite and TypeScript. To be able to connect the backend to the frontend for a Full Stack Web Application.

## Documentation
- [Vite](https://vitejs.dev/)
- [TypeScript](https://www.typescriptlang.org/)

## Imports
To keep imports organized, it will be in this format:
```node
// react
// components
// Material UI
// React-Icons
// styling
```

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

# 12. Material UI, Dialog Box, Student Update Form
- Install Material UI
- Create `DialogBox.tsx` component to confirm delete student
- Student Update Form
- Material UI: Alert and Snackbar

# 13. Navigation and new pages
- Create `AddStudentPage.tsx` page
- In `App.tsx` add routes for these pages
  - `AddStudentPage`
  - About/Contact/Home pages
- Add `NavigationButton.tsx` component, `NavigationButton.scss` for SCSS styling
- `StudentUpdateForm.tsx`
  - Can be renamed to `StudentForm.tsx`, test file can be renamed to `StudentForm.test.tsx`
    - Fix import for `StudentForm.tsx` on `StudentDetailPage.tsx`
  - PUT request for updating a student
  - SCSS styling
- Minor changes to `StudentList.scss`
- Add Link tag to logo `Navbar.tsx`, SCSS styling

- Create Pages for About, Contact, Home
  - `About.tsx` Page
  - `Contact.tsx` Page
  - `Home.tsx` Page