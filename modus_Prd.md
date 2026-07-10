1\. Product Requirement Document (PRD)

Project Name: Modus (The Custom Schema Event Logger)

Author: UX/Product Strategist



Target Audience: Single-user (Self)



Platform: Web App (Responsive Desktop \& Mobile, Password Protected)



1.1 Product Overview \& Goals

Modus is an online, password-protected event logging platform that allows the user to dynamically define data structures ("Trackers") nested inside overarching categories ("Projects"). It transforms highly varied real-world events (e.g., agricultural yields, athletic metrics, project milestones) into clean, structured data sets that automatically generate time-series visualizations.



1.2 Core Features \& Scope

Phase 1: Authentication \& Security

Secure Gateway: A single, clean login wall preventing public access to data.



Session Management: Persistent login cookie on trusted devices (so you don't have to log in every time you open it on your phone), with a secure logout option.



Phase 2: Hierarchy \& Project Management

Projects Workspace: Top-level containers (e.g., "Garden", "Fitness", "Work").



Tracker Definitions (The Schemas): Within a project, users can create specific trackers (e.g., "Mango Tree A", "Pushups").



When creating/editing a tracker, the user explicitly defines custom fields.



Supported Field Types:



Number (with an optional custom unit label, like lbs, reps, miles)



Text (for short notes or descriptions)



Date/Timestamp (defaults to current time, but fully editable)



Boolean (Toggle for yes/no events, like "Trimmed?")



Phase 3: The Event Log Engine

Data Entry Form: Dynamically rendered based on the tracker's defined schema.



Historical Log Table: A clean, reverse-chronological list of all entries for that specific tracker, with the ability to edit or delete past mistakes.



Phase 4: Visualization Layer

Automated Charting: Any field defined as a Number automatically generates a line or bar chart mapping the value against the entry Date.



Goal Setting: Ability to overlay a static horizontal "Goal Line" on the chart (e.g., a line at 50 for a pushup goal, or 100 for a harvest weight goal) to visually measure progress against data points.



1.3 Out of Scope (For Now)

Smart natural language parsing (we are sticking to clean forms).



Multi-user permissions or sharing.



Complex multi-variable mathematical charting (only mapping single parameters over time).



2\. Information Architecture \& UX Map

The system relies on a strict, predictable 3-tier hierarchy: Project ➔ Tracker (Schema) ➔ Event Log.



\[ Login Screen ]

&#x20;      │

&#x20;      ▼

\[ Dashboard / Projects Directory ] ─── (Action: Create New Project)

&#x20;      │

&#x20;      └───► \[ Single Project View ] (e.g., "Garden")

&#x20;                  │

&#x20;                  ├─── (Action: Create/Edit Tracker Schema)

&#x20;                  │

&#x20;                  └───► \[ Single Tracker View ] (e.g., "Mango Tree A")

&#x20;                              │

&#x20;                              ├───► \[ Visualization Tab ] (Time-series Line/Bar Chart + Goal Line)

&#x20;                              │

&#x20;                              ├───► \[ Log Entry Form ] (Dynamic fields based on schema)

&#x20;                              │

&#x20;                              └───► \[ Data Table ] (Historical ledger rows, editable)

Screen-by-Screen UX Specifications

Dashboard: A highly scannable grid of Projects. Clean typography, no clutter.



Project View: Lists all trackers within it. Includes a structural button to Add New Tracker where you name it and add your typed rows (e.g., "Add Field: Weight, Type: Number").



Tracker View (50/50 Desktop/Mobile Optimization):



Desktop: Splits the screen. Left side holds the Data Entry Form and the historical data table; Right side displays the large, interactive chart.



Mobile: Tabbed navigation or vertical stacking. Chart pins to the top, data entry form expands comfortably below it for single-handed typing.



3\. Recommended Technical Stack

To build this quickly, securely, and with minimum maintenance overhead while ensuring it looks incredibly polished, I recommend a modern JavaScript/TypeScript stack:



Frontend Framework: Next.js (React) or Vite + React. React is perfect here because the data forms need to change dynamically depending on the schema you select.



Styling: Tailwind CSS. It makes building custom responsive layouts (collapsing from desktop split-screen to mobile stacks) incredibly fast.



Database \& Auth: Supabase or Firebase.



Why Supabase? It gives you PostgreSQL out of the box. PostgreSQL handles structured relational data (Projects -> Trackers -> Logs) effortlessly, includes built-in secure user authentication with a few lines of code, and is free for personal projects.



Charting Library: Recharts or Chart.js. Recharts integrates seamlessly with React and handles chronological X-axes (dates) and target goal lines beautifully with minimal configuration.



4\. Step-by-Step Implementation Map

If you want to build this systematically, break the execution down into these four logical tracking milestones:



Milestone 1: The Core Database Architecture (The "Brain")

Set up your database tables to support the dynamic schema structure. You only need three core tables:



projects: id, user\_id, name, created\_at



trackers: id, project\_id, name, schema\_definition (stored as a JSON object describing the fields, e.g., {"weight": "number", "notes": "string"}), goal\_value



logs: id, tracker\_id, inserted\_at, data\_values (stored as a JSON object matching the schema, e.g., {"weight": 42.5, "notes": "First harvest"})



Milestone 2: Auth \& Layout Shell

Implement the login wall.



Build the responsive layout shell with a navigation header that works cleanly on both your phone and desktop.



Build the simple CRUD (Create, Read, Update, Delete) UI for Projects and Trackers.



Milestone 3: Dynamic Forms \& Ledger (The Working Core)

Write a function that reads the schema\_definition JSON and loops through it to render native HTML form elements (<input type="number">, <input type="text">).



Build the event logging submission pipeline.



Display the submissions in a clean, scrollable tabular ledger under the form.



Milestone 4: The Analytics Engine

Pull the log data and map it into a format your charting library expects (an array of dates and values).



Implement the line graph, ensuring the X-axis scales cleanly whether entries are daily (pushups) or months apart (mango trimming).



Add an input field for "Goal" that renders as a distinct dashed reference line across the chart.

