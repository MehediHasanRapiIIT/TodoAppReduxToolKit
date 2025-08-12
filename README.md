# Redux Toolkit Todo App

A modern Todo application built with React, Redux Toolkit, and Vite. This project demonstrates state management using Redux Toolkit with a clean and responsive UI styled with Tailwind CSS.

## What This Project Does

This is a simple yet functional Todo application that allows users to:
- Add new todo items with descriptive text
- View a list of all todos
- Delete todos individually
- Maintain todo state across the application using Redux

## Features

- **Add Todos**: Create new todo items using a form input
- **Display Todos**: View all todos in a clean, organized list
- **Delete Todos**: Remove individual todos with a delete button
- **State Management**: Uses Redux Toolkit for predictable state management
- **Responsive Design**: Clean UI with Tailwind CSS styling
- **Hot Reload**: Fast development with Vite's HMR

## How It Works - Application Flow

### 1. **Redux Store Setup** (`src/app/store.js`)
```
Redux Store
├── todoReducer (from todoSlice)
└── Initial State: { todos: [{ id: 1, text: "Learn React" }] }
```

### 2. **State Management** (`src/features/todo/todoSlice.js`)
- **Initial State**: Contains a default todo item
- **Actions**:
  - `addTodo`: Adds new todo with unique ID (using nanoid)
  - `removeTodo`: Removes todo by filtering out the specified ID

### 3. **Component Flow**

#### **App Component** (`src/App.jsx`)
```
App
├── AddTodo Component
└── Todos Component
```

#### **AddTodo Component** (`src/components/AddTodo.jsx`)
```
User Input → Form Submission → Dispatch addTodo Action → Update Redux Store
```
1. User types in the input field
2. Form submission prevents default behavior
3. Dispatches `addTodo` action with input text
4. Input field clears after submission
5. Redux store updates with new todo

#### **Todos Component** (`src/components/Todos.jsx`)
```
Redux Store → useSelector → Render Todo List → User Clicks Delete → Dispatch removeTodo
```
1. `useSelector` subscribes to todos from Redux store
2. Maps over todos array to render each item
3. Each todo displays text and a delete button
4. Delete button dispatches `removeTodo` action with todo ID
5. Redux store updates by filtering out the deleted todo

### 4. **Data Flow Diagram**
```
User Action
    ↓
Component (AddTodo/Todos)
    ↓
Dispatch Action (addTodo/removeTodo)
    ↓
Redux Store (todoSlice reducer)
    ↓
State Update
    ↓
Component Re-render (via useSelector)
    ↓
UI Update
```

## Technology Stack

- **React 19** - UI library
- **Redux Toolkit** - State management
- **React-Redux** - React bindings for Redux
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **ESLint** - Code linting

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

4. Run linting:
```bash
npm run lint
```

## Project Structure

```
src/
├── app/
│   └── store.js          # Redux store configuration
├── components/
│   ├── AddTodo.jsx       # Add todo form component
│   └── Todos.jsx         # Todo list display component
├── features/
│   └── todo/
│       └── todoSlice.js  # Redux slice for todo state
├── App.jsx               # Main app component
└── main.jsx             # App entry point
```
