## Project Overview
This project is an online supermarket web application. 
The system is designed for customers, warehouse workers, and management staff, 
providing each group with their own interface. Customers can browse products, 
manage a shopping basket, and place orders with scheduled delivery.

Warehouse staff: 
View and action picking lists, manage stock, and process incoming deliveries. 

Management and marketing teams:
Have access to a dedicated analytics portal displaying sales metrics and trends.

---

## Team Members
| Name | Primary Responsibility | Secondary Responsibility | Third Responsibility | Fourth Responsibility |
|------|------------------------|--------------------------|----------------------|-----------------------|
| Tanuushre Vejayan | Frontend | Backend | Database | Documentation |
| Geoffrey Tong | Database | Backend | Frontend | Documentation |
| Weiru Chen | Documentation | Database | Frontend | Backend |
| Ekundayo William Ladepo | Backend | Documentation | Frontend | Database |

Primary Responsiblity: The main bulk of the specific members role, this should be their main focus and if there are any problems or bugs, it should come through to this person.

Secondary Responsibility: This is part of the main bulk of a specific members role, however they are called upon if the first person (with the job as a primary responsibility) is out of touch or unavailable. This is a role where, when they have no current issues with their primary responsibility, they can proceed to work on the secondary.

Third Responsibility: Like the secondary, it works the exact same, just a step down.

Fourth Responsibility: The person should not switch their focus from any of their previous responsibilities to work on this specific chunk of the project. They can provide support when asked upon, however there are 2 people ahead of them when it comes to this specific chunk. Only help when desperately needed to preserve focus on the role that you have been given.

---

<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/7/74/Kotlin_Icon.png" width="80" style="margin: 10px"/>
  <img src="https://help.jaicf.com/assets/images/env/ktor.png" width="80" style="margin: 10px"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/React-icon.svg/3840px-React-icon.svg.png" width="80" style="margin: 10px"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Typescript_logo_2020.svg/960px-Typescript_logo_2020.svg.png" width="80" style="margin: 10px"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/61/HTML5_logo_and_wordmark.svg/500px-HTML5_logo_and_wordmark.svg.png" width="80" style="margin: 10px"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Tailwind_CSS_Logo.svg/1280px-Tailwind_CSS_Logo.svg.png" width="80" style="margin: 10px"/>
  <img src="https://nehajain216.github.io/img/jdbc.png" width="80" style="margin: 10px"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/SQLite370.svg/500px-SQLite370.svg.png" width=80 style="margin: 10px"/>
</div>

## Tech Stack
| Technology | Purpose | Reason |
|------------|---------|--------|
| Kotlin + Ktor | Backend REST API | Aligns with module Kotlin standards; lightweight and well-documented |
| React | Frontend UI framework | Industry-standard; component-based architecture suits multiple user portals |
| TypeScript | Frontend type safety | Superset of JavaScript that catches errors at compile time; improves code reliability and maintainability in larger team projects |
| HTML | Frontend markup structure | Standard language for structuring web content; works seamlessly with React components |
| Tailwind CSS | Styling and UI components | Enables polished, accessible, and customisable UI without heavy CSS overhead |
| Kotlin + JDBC| Backend database setting |Kotlin can create a modern, clean code, it is a more concise and safer version of Java. It can make the code finished in ffewer lines . And it also built-in features like null safety and better collections. JDBC is the official Java API for databases. It works with many databases like SQLite and MySQL. Which means my code is portable, I can switch databases without rewriting everything |
| SQLite | Database storage | File-based and serverless, requiring no additional setup or configuration for smooth development |

### Justification

Kotlin: Kotlin was the primary language taught in this module for the year, meaning the whole team is already familiar with its syntax, reducing onboarding time and keeping the codebase consistent.

Ktor: Ktor is Kotlin native and lightweight, making it ideal for building a focused REST API without the overhead of heavier frameworks like Spring, its clear documentation also makes it easier for the team to troubleshoot independently.

React: React is the industry standard for building modern web interfaces, with a massive ecosystem of community support and libraries. Its architecture is particularly well suited to a supermarket platform, where you have multiple distinct user portals, such as customer, staff and warehouse worker that can each be built as reusable components, keeping the codebase modular and easier to divide across team members.

TypeScript: In a group project where multiple people are working on the same codebase, TypeScript's static typing catches errors at compile time rather than at runtime, preventing a whole class of bugs before they reach the browser.A member of the group can look at a function signature and immediately understand what data it expects and returns, which significantly improves maintainability as the project grows.

HTML: HTML is the foundational language of the web and an unavoidable part of any frontend project. It integrates seamlessly with React, meaning no additional tooling or abstraction is needed, including it explicitly signals that the team understands the full stack they are working with.

Tailwind CSS: Tailwind's utility-first approach allows the group to style components directly in the markup without writing separate CSS files, which reduces context switching and keeps styles located with the components they affect. For a team project, this is important because it enforces visual consistency through defined design tokens, such as spacing, colour and typography, rather than relying on each person having the same CSS conventions.

JDBC + SQLite: JDBC provides a standardised API for connecting the Kotlin backend to the SQLite database, acting as the bridge between the Ktor REST API and the data layer. Any team member can clone the repo and run the project immediately without configuring a database server, this makes JDBC + SQLite a pragmatic choice for a project where development speed and ease of collaboration are prioritised.

---


