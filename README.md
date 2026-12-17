# RazorPath | Interactive Degree Explorer

Developed by **Cat Millwood**, Computer Science student at the University of Arkansas.

[Launch RazorPath](https://arla-mp4.github.io/RazorPath/)

RazorPath is an independent academic exploration tool for University of Arkansas students. It brings course descriptions, prerequisites, course sequences, and degree requirements together in an interactive catalog.

## Explore the catalog

| Page | What you can do |
| --- | --- |
| Course Map | Browse courses by subject or department, search by code or title, and inspect connected courses. |
| Course Progression | Explore how courses build on one another within a subject, including prerequisite paths from other subjects. |
| Degree Requirements | Review available degree requirements and academic categories. |
| Degree Planner | Organize potential coursework and track planning progress locally in your browser. |

### Course map layouts

- **Subject Layout:** Compact, collapsible subject groups organized by course-number level, including Honors courses and support laboratories.
- **Catalog Layout:** Searchable, sortable course index for browsing larger catalogs.
- **Dependency Diagram:** Interactive course cards, academic regions, prerequisite arrows, and adjustable connection visibility. Save a personal arrangement in your browser.

In the Dependency Diagram, select a course in **Smart View** to reveal its earlier course paths. Change the dependency focus to see future courses or both directions. You can also show all connections, nearby connections, or hide lines.

### Understanding connections

| Connection | Meaning |
| --- | --- |
| Prerequisite arrow | A recorded course requirement; AND/OR junctions distinguish required groups and alternatives. |
| Dashed blue arrow | A catalog prerequisite option, such as a course that may substitute for a placement assessment or another major-specific requirement. |
| Dotted purple arrow | A course permitted before or concurrently with another course. |
| Corequisite / support-lab line | A required or conditional concurrent relationship, depending on the catalog wording. |
| Orange dash-dot arrow | Recommended course sequence; advisory, not a mandatory prerequisite. |
| Teal dashed line | Equivalent or cross-listed courses. |
| Dotted progression line | Informational course-number or named-series progression. |

Course details preserve official wording for minimum grades, placement scores, honors or graduate standing, departmental consent, and other conditions. Cross-subject options connect to catalog courses when the referenced course is available for the same catalog year. A connection by itself does not establish eligibility to enroll.

## Catalog coverage

RazorPath is under active development. The published catalog as of December 17, 2026 contains **161 courses** for the 2026–2027 catalog year.

| Subject | Courses |
| --- | ---: |
| Mathematics (MATH) | 105 |
| Accounting (ACCT) | 46 |
| University (UNIV) | 6 |
| Computer Science and Computer Engineering (CSCE) | 4 |
| Total | 161 |

Coverage expands as additional subjects and degree requirements are reviewed and imported. Variable-credit courses display their minimum hours and retain their catalog credit range.

## Technology and publication

RazorPath is built with React, TypeScript, Vite and React Flow. This repository hosts the generated public site on GitHub Pages. Catalog administration and source development are maintained in a separate private repository. GitHub Actions publishes approved updates; the public site does not require a running development server or Codespace.

The public catalog is read-only. Student planning and personal diagram arrangements are stored locally in the browser.

## Disclaimer

RazorPath is an independent student-developed project, not an official University of Arkansas product, registration system, or degree audit. Course descriptions and requirements may be incomplete or change over time. Verify course eligibility, availability, degree requirements, and graduation plans with the [official university catalog](https://catalog.uark.edu/) and an academic advisor.

## Developer

Cat Millwood | Computer Science | University of Arkansas
