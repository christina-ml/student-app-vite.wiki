# StudentList and StudentCard Components

# 1. Components directory
- Create `components` folder inside `src` folder
- In the `components` folder, make two more folders called `studentList` and `studentCard`

# 2. StudentList
- In the `studentList` folder, create `StudentList.tsx` and `StudentList.scss`
- Add import in the `.tsx` file for `.scss` file

- Fetch data from backend API using the environment variables
- Set students in state in React
- Add TypeScript interface types for `Student`
- `.map()` over `students` that will render a child component called `StudentCard` that will show each student. This component will be built out next.
- Add SCSS styling

# 3. StudentCard
- In the `studentCard` folder, create `StudentCard.tsx` and `StudentCard.scss`
- Add import in the `.tsx` file for `.scss` file

- Add `StudentCard` student details using props from parent component.
- Add interface types for `Student` and `StudentCard`
- Comment out grades for now, since API does not have grades.
- Add SCSS styling