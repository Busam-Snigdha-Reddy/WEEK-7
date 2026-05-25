# Week 7 — React Fundamentals

Two hands-on React projects built with **Vite**, **Tailwind CSS v4**, and **React 19**.

---

## Projects

### 1. Task Manager (`TaskManager-react`)

A fully interactive task management app demonstrating core React patterns.

**Features**
- Add tasks with a title and priority level (Low / Medium / High)
- Mark tasks as complete (with strikethrough) or undo completion
- Delete tasks
- Live progress counter — "X of Y completed"
- Form validation via `react-hook-form` (title is required)
- Responsive layout with hover animations

**Component Structure**
```
App
└── TaskManager          (state: tasks[])
    ├── AddTaskForm      (react-hook-form, emits addNewTask)
    └── TaskList         (renders task items)
        └── TaskItem     (displays title + priority)
```

**Key Concepts Practiced**
- `useState` for managing task array
- Lifting state up — child components communicate through props/callbacks
- Controlled forms with `react-hook-form`
- Immutable state updates (spread, filter)
- Conditional rendering and dynamic class names

**Stack**
- React 19, Vite 7, Tailwind CSS 4, react-hook-form 7, react-router 7

---

### 2. Products Demo (`react-demo-products`)

A product listing page that maps over a static data array to render product cards.

**Features**
- Grid of 10 product cards (fetched from a local data array)
- Each card displays: image, name, price, brand, and description
- Responsive flex layout with wrapping
- Tailwind utility-first styling

**Component Structure**
```
App
└── Products             (holds product data array)
    └── Product          (renders a single product card via props)
```

**Key Concepts Practiced**
- Props — passing data from parent (`Products`) to child (`Product`)
- `Array.map()` to render lists of components
- Destructuring props
- Composing reusable components

**Stack**
- React 19, Vite 7, Tailwind CSS 4

---

## Getting Started

Each project is independent. Run them separately:

```bash
# Task Manager
cd TaskManager-react
npm install
npm run dev

# Products Demo
cd react-demo-products
npm install
npm run dev
```

Both apps run on `http://localhost:5173` by default (use different ports if running simultaneously).

---

## Concepts Covered This Week

| Concept | Project |
|---|---|
| JSX syntax | Both |
| Functional components | Both |
| Props & destructuring | Both |
| `useState` hook | Task Manager |
| Lifting state up | Task Manager |
| List rendering with `.map()` | Both |
| Controlled forms | Task Manager |
| Form validation | Task Manager |
| Conditional rendering | Task Manager |
| Component composition | Both |

---

## Project Structure

```
week-7/
├── TaskManager-react/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AddTaskForm.jsx
│   │   │   ├── TaskItem.jsx
│   │   │   ├── TaskList.jsx
│   │   │   └── TaskManager.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── react-demo-products/
    ├── src/
    │   ├── components/
    │   │   ├── Product.jsx
    │   │   └── Products.jsx
    │   ├── App.jsx
    │   └── main.jsx
    └── package.json
```
