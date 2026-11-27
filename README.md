# Shared Components

## Overview
This document outlines and categorizes the shared, reusable UI components identified across all screens in the **Rafiq | Taskly** application.

By reviewing the Figma design specifications and user journeys (including Authentication, Dashboard, Task Board/Kanban, Task List, Project Views, and Modals), these components were selected based on their recurring functional purpose, user behavior, and visual consistency. Establishing these components as a centralized design system prevents redundant code, ensures cohesive UI/UX, and accelerates future feature development.

---

## Shared Components

| # | Component | Description | Used In | Screenshot |
|---|-----------|-------------|---------|------------|
| 1 | Navbar / Topbar | Top navigation header containing global search, quick task creation, notification center, and user profile trigger | All authenticated screens (Dashboard, Tasks, Projects, Calendar, Settings) | [Screenshot](./docs/screenshots/navbar.png) |
| 2 | Sidebar | Primary navigation drawer displaying brand identity, core route links with active state badges, and logout action | All authenticated screens (Dashboard, Tasks, Projects, Calendar, Settings) | [Screenshot](./docs/screenshots/sidebar.png) |
| 3 | Button | Interactive trigger for primary user actions, secondary workflows, and icon-only utility triggers | Across all application screens (Auth, Modals, Forms, Topbar, Table Actions) | [Screenshot](./docs/screenshots/button.png) |
| 4 | Input | Standardized form field for single-line text input, passwords, and search queries with leading/trailing icons | Login, Sign Up, Create Task Modal, Edit Profile, Header Search | [Screenshot](./docs/screenshots/input.png) |
| 5 | Status Badge | Compact visual pill indicating task progression, workflow stage, or priority level | Kanban Board cards, Task Table list, Project summary, Task Details Modal | [Screenshot](./docs/screenshots/badge.png) |
| 6 | Task Card | Structured card presenting task title, description summary, tags, due date, progress, and assignee avatars | Kanban Board columns, Dashboard ("Today's Tasks", "Recent Activities") | [Screenshot](./docs/screenshots/task-card.png) |
| 7 | Avatar & Avatar Group | Displays user photo/initials and stacked overlapping multi-user assignees with overflow counter | Topbar, Sidebar footer, Task Cards, Project Members list, Comments | [Screenshot](./docs/screenshots/avatar.png) |
| 8 | Modal / Dialog | Focused overlay window for critical user interactions without route navigation | Create Task, Edit Task, Delete Confirmation, Invite Team Member | [Screenshot](./docs/screenshots/modal.png) |
| 9 | Checkbox | Toggle control for task completion status and multi-row bulk selections | Task list rows, Subtasks checklist inside Task Details modal | [Screenshot](./docs/screenshots/checkbox.png) |

---

## Detailed Component Specifications & Variants

### 1. Navbar / Topbar
* **Why Reusable:** Provides persistent global context and high-frequency utility actions across all views. Centralizing it guarantees uniform search handling and notification badge reactivity.
* **Where Used:** Top of all authenticated views.
* **Key Elements & Variants:**
  * **Search Input:** Embedded search bar with shortcut hint and magnifying glass icon.
  * **Action Button:** "Create Task" or "+" quick action.
  * **Notification Bell:** With unread indicator dot.
  * **User Profile Avatar:** Trigger for user preferences dropdown.

### 2. Sidebar
* **Why Reusable:** Serves as the core architectural navigation backbone. Centralizing ensures navigation state, active link styling, and responsive collapsible behavior remain synchronized.
* **Where Used:** Left-side panel across all internal pages.
* **Key Elements & Variants:**
  * **Brand Header:** Taskly logo and typography.
  * **Navigation Links:** Dashboard, Tasks (Board/List), Projects, Calendar, Settings.
  * **States:** Default, Active (highlighted brand background `#5051F9`), Hover, Collapsed (tablet/mobile view).

### 3. Button
* **Why Reusable:** The fundamental interactive primitive. Encapsulates typography, border-radius, focus rings, and hover/active animations.
* **Where Used:** Ubiquitous across authentication screens, forms, headers, and modals.
* **Variants:**
  * `Primary`: Solid brand purple (`bg-brand-500`), white text. Used for main affirmative actions (e.g., "Add Task", "Save", "Log In").
  * `Secondary`: Light gray surface (`bg-surface-tertiary`), neutral text. Used for "Cancel" or secondary actions.
  * `Outline`: Transparent background with border (`border-border-subtle`).
  * `Danger`: Destructive actions (e.g., "Delete Task", "Remove Member").
  * `Ghost / Icon`: Borderless utility buttons (e.g., search trigger, pagination chevrons, close `X`).
  * `Sizes`: `sm` (table actions), `md` (standard inputs/modals), `lg` (landing/auth submit).

### 4. Input
* **Why Reusable:** Standardizes form behavior, validation styling, keyboard accessibility, and focus states across the application.
* **Where Used:** Auth forms, modal dialogs, search bars, settings inputs.
* **Variants & States:**
  * `Text / Email / Password`: Standard single-line entry.
  * `Search Input`: With integrated leading search icon and clear button.
  * `States`: Default, Focus (`ring-2 ring-brand-500`), Error (red border with supporting helper message), Disabled.

### 5. Status Badge / Tag
* **Why Reusable:** Conveys semantic status consistently across dense views without repeating inline style definitions.
* **Where Used:** Task Cards, Tasks Table, Filter pills, Project overview widgets.
* **Variants:**
  * **Status:**
    * `To Do`: Neutral gray badge (`bg-gray-100 text-gray-700`).
    * `In Progress`: Warning amber/yellow (`bg-amber-50 text-amber-700`).
    * `Completed`: Success green (`bg-emerald-50 text-emerald-700`).
  * **Priority:**
    * `Low`: Subdued blue/slate.
    * `Medium`: Warm orange.
    * `High / Urgent`: Vivid red.

### 6. Task Card
* **Why Reusable:** Represents the atomic data entity of the Taskly platform. Centralizing it allows unified drag-and-drop integration in Kanban while preserving layout in list or dashboard widgets.
* **Where Used:** Kanban columns, Dashboard today's agenda, Project task feeds.
* **Key Elements:**
  * Category / Priority tag.
  * Task title & descriptive excerpt.
  * Due date label with calendar icon (with warning color if overdue).
  * Assignee avatar group.
  * Subtasks completion ratio or mini progress bar.

### 7. Avatar & Avatar Group
* **Why Reusable:** Standardizes team member representation with automatic fallback to user initials when profile images fail to load.
* **Where Used:** Topbar, Sidebar user card, Task cards, Team members modal.
* **Variants:**
  * `Single Avatar`: Sizes `xs` (18px), `sm` (24px), `md` (32px), `lg` (40px).
  * `Avatar Group`: Overlapping stacked avatars with negative horizontal margin and `+N` surplus counter.

### 8. Modal / Dialog
* **Why Reusable:** Manages focus trapping, portal rendering, backdrop blur/opacity, and escape-key dismissal for critical actions.
* **Where Used:** Create/Edit Task dialog, Delete confirmation, Project setup.
* **Variants:**
  * `Form Modal`: Medium/large width with structured header, scrollable body, and action footer.
  * `Confirmation Dialog`: Compact alert layout with danger/warning icon and confirm/cancel controls.

### 9. Checkbox
* **Why Reusable:** Consistent custom checkbox styling that aligns with brand tokens and replaces browser-native inputs.
* **Where Used:** Task list rows, checklist items inside task details.
* **States:** Unchecked, Checked (with smooth checkmark transition and struck-through task label), Disabled.

---

## Guidelines for Component Development

1. **Atomic & Compositional:** Develop primitive atoms (`Button`, `Input`, `Badge`, `Checkbox`) first, then compose molecular structures (`Task Card`, `Navbar`) utilizing those primitives.
2. **Prop-Driven Styling:** Utilize `cn()` (`clsx` + `tailwind-merge`) to allow extending components without style conflicts or arbitrary Tailwind classes.
3. **Accessibility (a11y):** All shared components should incorporate appropriate `aria-*` attributes, focus indicators, and semantic HTML tags.
