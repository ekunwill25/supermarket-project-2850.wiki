---
# 【Design thought】
---
## Design of the Home page
---
| Section Name | Design rationale |
|------|----------------------|
| Project Overview | We designed this section to introduce the purpose and target audience of our project. It also explains that it has different uses for customers, warehouse staff and management teams. This can help users have a general understanding of our products. |
| Team Members | This section is designed to introduce the members of our group and showcase all the responsibilities each person is responsible for, while also explaining the differences between each responsibility.This can showcase everyone's work achievements and also remind us of what to do. |
| Tech Stack | This section is designed to showcase all the technologies we use and the purposes for which different technologies are applied. This can enable users to have a more intuitive understanding of our project and production process. |

---


## Design of Tech Stack
---
| Technical names | Justification |
|------|----------------------|
| Kotlin | Kotlin was the primary language taught in this module for the year, meaning the whole team is already familiar with its syntax, reducing onboarding time and keeping the codebase consistent |
| Ktor | Ktor is Kotlin native and lightweight, making it ideal for building a focused REST API without the overhead of heavier frameworks like Spring, its clear documentation also makes it easier for the team to troubleshoot independently |
| React | React is the industry standard for building modern web interfaces, with a massive ecosystem of community support and libraries. Its architecture is particularly well suited to a supermarket platform, where you have multiple distinct user portals, such as customer, staff and warehouse worker that can each be built as reusable components, keeping the codebase modular and easier to divide across team members |
| TypeScript | In a group project where multiple people are working on the same codebase, TypeScript's static typing catches errors at compile time rather than at runtime, preventing a whole class of bugs before they reach the browser.A member of the group can look at a function signature and immediately understand what data it expects and returns, which significantly improves maintainability as the project grows |
| HTML | HTML is the foundational language of the web and an unavoidable part of any frontend project. It integrates seamlessly with React, meaning no additional tooling or abstraction is needed, including it explicitly signals that the team understands the full stack they are working with |
| Tailwind CSS | Tailwind's utility-first approach allows the group to style components directly in the markup without writing separate CSS files, which reduces context switching and keeps styles located with the components they affect. For a team project, this is important because it enforces visual consistency through defined design tokens, such as spacing, colour and typography, rather than relying on each person having the same CSS conventions |
| JDBC + SQLite | JDBC provides a standardised API for connecting the Kotlin backend to the SQLite database, acting as the bridge between the Ktor REST API and the data layer. Any team member can clone the repo and run the project immediately without configuring a database server, this makes JDBC + SQLite a pragmatic choice for a project where development speed and ease of collaboration are prioritised |


---

# 【Weekly planning and execution】
---
## 




