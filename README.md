# Redux Toolkit Todo App

A simple and efficient Todo Application built using React and Redux Toolkit for state management.

## Features

- Add new todos
- Delete todos
- View all todos
- Centralized state management using Redux Toolkit
- Clean and scalable project structure
- Beginner-friendly implementation

## Technologies Used

- React.js
- Redux Toolkit
- React Redux
- JavaScript (ES6+)
- Vite

## Redux Toolkit Concepts Implemented

### Store

A centralized Redux store is created using `configureStore()`.

### Slice

State logic is organized using `createSlice()`.

### Actions

Actions are automatically generated from reducers.

### Reducers

Reducers handle state updates in an immutable way.

### useSelector

Used to access data from the Redux store.

const todos = useSelector((state) => state.todos);

### useDispatch

Used to dispatch actions to the Redux store.

const dispatch = useDispatch();
dispatch(addTodo(todo));

## Project Structure

src/
│
├── app/
│ └── store.js
│
├── features/
│ └── todo/
│ └── todoSlice.js
│
├── components/
│ ├── AddTodo.jsx
│ └── Todos.jsx
│
├── App.jsx
└── main.jsx

## Installation

Clone the repository:
git clone https://github.com/Sumit-nahire/Redux_Toolkit_todo.git

Navigate to project directory:
cd your-repository-name

Install dependencies:
npm install

Run the application:
npm run dev

## Screenshots

### Home Page

![Home](./screenshots/home.png)

## Key Learning Outcomes

- Redux Toolkit Fundamentals
- State Management
- createSlice()
- configureStore()
- useSelector()
- useDispatch()
- Component-Based Architecture
- React Hooks

## Future Improvements

- Edit Todo
- Mark Todo as Completed
- Local Storage Persistence
- Dark Mode
- Filter Todos

## Author

Sumit Nahire
