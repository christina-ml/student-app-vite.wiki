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

# 2a. StudentList Component

# 2b. StudentCard Component

# 2c. Fonts and Colors

# 3. SearchBar Component
- Add SearchBar component to StudentList component
## Testing
- [Vitest](https://vitest.dev/)

# 4. StudentCard Component: Grades
- [React-Icons](https://react-icons.github.io/react-icons/)
- Toggle button to show/hide grades

# 5. React Routing, Student Details Page Component
- Add routes to show all students, and students by their ID
- Show details for each student

# 6. Re‐organize code, add SingleTextInput, remove SearchBar, Add Tags,  update components

# 7. Add Loading States
- Fetch student grades, add loading state
- Add loading state for for student view

# 8. Navbar Layout

# 9. Add trash can to `StudentCard.tsx`

# 10. Material UI, Dialog Box, Student Update Form
- Install Material UI
- Create `DialogBox.tsx` component to confirm delete student
- Student Update Form
- Material UI: Alert and Snackbar

# 11. Rename StudentUpdateForm. Create pages for About, Contact, Home. Navigation

# 12. Update Navbar, Add email to `StudentForm.tsx`, Mobile Styling
## Update Navbar
## Add email to `StudentForm.tsx`
## Mobile Styling

# 13. Navbar menu collapse, refactor navigation. Add a new SearchBar.tsx component
- Navbar menu collapse, refactor navigation
- Add a new SearchBar.tsx component

# 14. Contact page
- Build out `Contact.tsx` page.
- Add `Contact.scss`
- Add SCSS styling, make responsive for small screen sizes.

# 15. Email Validation, Tags, Clean up code
## Email Validation
## Tags
## Clean up code

# 16. Types folder - Export/Import Student type
The Student type is used multiple times throughout the app. Avoid repetitive typing of the Student type.
- In `utils` folder, make a `Types.tsx` file
- Export the Student type
- Import the Student type into every file using the Student type, to replace it.

# 17. TO DO
- Fix backend API to have grades
  - Put correct API url into the `.env` file
- Test that it works for all CRUD operations