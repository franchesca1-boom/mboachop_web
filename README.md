# MboaChop Web

A web development project for **RIA 305 (Theory)** and **RIA 306 (Practical)**. This repository brings together the work completed across Units 1, 2 and 3, covering web application architecture, TypeScript development, DOM manipulation and accessibility.

## Project Versions

| Version | Unit | Description |
|---|---|---|
| v0.1.0 | Unit 1 | Web platform fundamentals and application architecture |
| v0.2.0 | Unit 2 | TypeScript, data validation and application logic |
| v0.3.0 | Unit 3 | DOM interaction, events and accessibility |

All units are maintained in one project. The folders under `course_materials/` contain the original course reference materials, while the implementation and tests are organized within the main project.

## Project Structure

```text
mboachop_web/
├── public/
├── src/
│   ├── checkpoints/
│   │   ├── unit1/
│   │   ├── unit2/
│   │   └── unit3/
│   └── main.ts
├── scripts/
├── exercises/
├── pitfalls/
├── steps/
├── index.html
├── package.json
├── tsconfig.json
└── README.md
```

## Getting Started

### Requirements

- Node.js
- npm

### Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/franchesca1-boom/mboachop_web.git
cd mboachop_web
npm install
```

### Available Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the application |
| `npm run typecheck` | Checks TypeScript types |
| `npm run seed` | Runs the project seed script |
| `npm test` | Runs the complete test suite |

To run tests for a particular unit:

```bash
npm test -- unit1/ex
npm test -- unit2/ex
npm test -- unit3/ex
```

## Unit 1 – Web Platform and Architecture

This unit introduces the fundamentals of how web applications operate and how browsers process web content.

### Main Topics

- Web application architecture
- Multi-Page Applications (MPA)
- Single-Page Applications (SPA)
- Server-Side Rendering (SSR)
- Critical Rendering Path (CRP)
- JavaScript Event Loop
- Long-running tasks
- HTTP caching and local storage

### Practical Exercises

- **Exercise 01:** Working with opening hours.
- **Exercise 02:** Understanding JavaScript execution order.
- **Exercise 03:** Using browser local storage.
- **Exercise 04:** Handling HTTP ETag validation.
- **Exercise 05:** Creating an HTTP server for server-side rendering.

## Unit 2 – TypeScript for the Browser

This unit focuses on using TypeScript to write structured, maintainable and reliable browser applications.

### Main Topics

- TypeScript interfaces and types
- Data models
- Runtime validation with Zod
- Fetching data from APIs
- Generic functions
- Immutable data structures
- Basket calculations and price management

### Practical Exercises

- Filtering data using type predicates.
- Creating and validating vendor schemas.
- Working with optional properties and discriminated unions.
- Grouping elements using generic functions.
- Managing product prices and order data.

## Unit 3 – DOM, Events and Accessibility

This unit explores how JavaScript interacts with HTML elements and how to create accessible and interactive interfaces.

### Main Topics

- DOM manipulation
- Browser events and event propagation
- Event delegation
- Custom events
- Keyboard navigation
- Focus management
- Accessible interface components
- Status messages and screen-reader support

### Practical Exercises

- Evaluating colour contrast.
- Checking alternative text on images.
- Resetting quantities with the Escape key.
- Removing basket items with the Delete key.
- Displaying status messages with debouncing.

## Testing and Quality Checks

The project includes automated tests and TypeScript checks to verify that the implementation behaves as expected.

Run the following commands before submitting changes:

```bash
npm run typecheck
npm test
npm run build
```

## Technologies Used

- HTML5
- CSS3
- JavaScript
- TypeScript
- Node.js
- npm
- Zod
- Vitest

## Project Goal

The goal of this project is to put the concepts studied during the RIA 305 and RIA 306 courses into practice by developing and testing web application features progressively across the three units.
:::