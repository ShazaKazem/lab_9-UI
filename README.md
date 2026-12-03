# SW302 - Lab 9 (React)

This project implements all six tasks from the SW302 Lab 9 handout.

## Requirements
- Node.js (LTS recommended)
- npm

## Run the project
1. Extract the ZIP file.
2. Open the extracted `lab9-react` folder in VS Code.
3. Open the terminal in that folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Build check
Run `npm run build` to create a production build in the `dist` folder.

## Project structure
- `src/App.jsx` - renders all six tasks and owns the parent counter state.
- `src/components/WelcomeTask.jsx` - Task 1: conditional rendering.
- `src/components/ControlledInputTask.jsx` - Task 2: controlled input.
- `src/components/RegisterTask.jsx` - Task 3: form handling and validation.
- `src/components/CounterButton.jsx` - Task 4: child-to-parent function prop.
- `src/components/UserCardTask.jsx` - Task 5: multiple state values and conditional rendering.
- `src/components/TodoListTask.jsx` - Task 6: rendering a list with `.map()` and unique keys.
