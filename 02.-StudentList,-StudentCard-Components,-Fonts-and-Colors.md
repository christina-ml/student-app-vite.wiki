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

# 4. Fonts and Colors
### Fonts
- Add the `Raleway` font to `index.scss`

### Colors
- Add a `designUtils` folder as a child of `src` folder. It will be a sibling of the `components` folder.
- Add file called `_colors.scss` inside `designUtils`
- Add your custom scss variables, to set the colors you will use throughout the app in `_colors.scss`

[SCSS Color Variables](https://htmlcolorcodes.com/tutorials/scss-color-variables/)

- Import `_colors.scss` into `App.scss` and update colors.
- Import `_colors.scss` into `StudentList.scss` and update colors.
- Import `_colors.scss` into `StudentCard.scss` to use later.

# 5. StudentCard update
- Add classNames to `StudentCard.tsx`, Add `.scss` styling