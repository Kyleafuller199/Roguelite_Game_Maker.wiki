This page records key design and technical decisions made during the project.
Each entry captures the context, options considered, final decision, and rationale.

---

## Decision: Frontend Framework Selection
**Date:** xxx xx, 2025 
**Owner:** Team CS 462 – Roguelite Game Maker  

**Question:**  
What framework should be used for the frontend UI?

**Options Considered:**  
- React  
- Vanilla JavaScript  
- Other frontend frameworks (e.g., Vue)

**Decision:**  
Use React for frontend development.

**Rationale:**  
React supports modular UI development, aligns with team experience, and
integrates well with a component-based architecture needed for the
Create–Test–Play workflow.

---

## Decision: Frontend Tools
**Date:** Jan 15th, 2026
**Owner:** Xavier Ashkar 

**Question:**  
What is the list of tools that will be used for the frontend UI?

**Decision:**  
Frontend Stack as of Progress Report #1
* Core: React + Vite
* Routing: React Router
* Styling: Tailwind CSS
* Animations: Framer Motion
* UI Primitives: Radix UI (when needed)

**Rationale:**  
React supports modular UI development and integrates well with a component-based architecture.
Vite supports fast iteration with hot reloads for quick implementation.
React Router is standard for routing between frontend pages.
Tailwind CSS to simplify project structure and link styling to components.
Framer Motion to easily convert Figma design to real animated pages
Radix UI to create UI components without reinventing the wheel.

---

## Decision: Editor State Architecture (Frontend)
**Date:** Jan 20th, 2026
**Owner:** Xavier Ashkar 

**Question:**  
How will the editor handle so many components on one screen?

**Decision:**  
Split the editor into states
* Asset Mode vs. Project Mode
* Inspector switching state based on the selected entity
* Character configuration model within Project Mode

**Rationale:**  
Simplify the frontend UI of the editor screen by splitting separate tasks into separate states, which are used to control content generated onto the page.

---

