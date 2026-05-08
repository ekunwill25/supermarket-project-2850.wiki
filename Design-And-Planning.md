---
# Design thought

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
| TypeScript | In a group project where multiple people are working on the same codebase, TypeScript's static typing catches errors at compile time rather than at runtime, preventing a whole class of bugs before they reach the browser. A member of the group can look at a function signature and immediately understand what data it expects and returns, which significantly improves maintainability as the project grows |
| HTML | HTML is the foundational language of the web and an unavoidable part of any frontend project. It integrates seamlessly with React, meaning no additional tooling or abstraction is needed, including it explicitly signals that the team understands the full stack they are working with |
| Bootstrap | Bootstrap was recommended by the module supervisor and replaces Tailwind CSS as the styling framework for this project. Unlike Tailwind's utility-first approach which requires composing many small classes together, Bootstrap provides fully pre-built components such as navbars, cards, grids and buttons that can be dropped in directly with minimal configuration. For a group project with varied levels of CSS experience, this significantly reduces the risk of inconsistent styling across team members, as everyone works from the same shared component library rather than writing their own. |
| JDBC + SQLite | JDBC provides a standardised API for connecting the Kotlin backend to the SQLite database, acting as the bridge between the Ktor REST API and the data layer. Any team member can clone the repo and run the project immediately without configuring a database server, this makes JDBC + SQLite a pragmatic choice for a project where development speed and ease of collaboration are prioritised |


---

## Design of Database
---
| Section Name | Design rationale |
|------|----------------------|
| Database Design| This section explains how the database schema was structured, including entities, relationships, and normalization decisions. It ensures data consistency and supports system scalability.|
| API Design | This section describes the API endpoints provided by the backend and explains how they are used by the frontend to retrieve and manage data.|
| Data Seeding | This section explains how initial data was inserted using SQL scripts, allowing the system to be tested with supermarket data. |

---

# Weekly planning and execution

## Week1
| date | What happened |
|------|----------------------|
| February 23rd | Emails were sent out in the first week to introduce ourselves to eachother and learn about the members of the group.After learning about the group members, we quickly created a group on WhatsApp and decided online on a meeting time with the Product Owner, as well as decided to hold a brief offline meeting on the 23rd at Laidlaw to allocate tasks and prepare for the meeting with the Product Owner. |
| February 27th | Before meeting with the advisor, we had already completed all the preparation work, such as staff and customer roles, designing frame diagrams, and creating a GitHub space.During the meeting with the product complexity team, we gained a more comprehensive understanding of this project. Through the Product Owner's explanations and our questions, we learned many important suggestions and shortcomings. The product owner David, had explained to us in depth and gave us a list of suggestions and directed us to what we should be doing next.Suggestions: Read a large lot of books by Don Norman and Jakob Nielsen/The designed persona needs to conform to the public (can represent the majority of groups)/Designing according to principles just incase it fails, we can fix it according to principles/ Shortcomings: We should not assign tasks arbitrarily; they should be allocated based on personal strengths and enthusiasm/We need to schedule two rotating roles each week/We can change the technical structure to gain stronger support. |
| March 1st | Over the weekend, we discussed on WhatsApp our supermarket style and the products we sell. It was decided that the supermarket style that we as a group will follow will be Costco's supermarket style (wholesale). We decided that this would suit the group perfectly as it allows us to include a wide range of products on our website without any product looking "out of place". |

---

## Week2
| date | What happened |
|------|----------------------|
| March 8th | This week we read a large number of books by Dom Norman and Jakob Nielsen, and used the knowledge we learned to refine and improve our framework and pages. In addition, we browsed many supermarket websites to select products suitable for our project.On Thursday, we discussed the issue of personnel rotation through an online meeting. Finally, we decided to carry out the personnel rotation in a clockwise direction. 
| March 9th | Monday evening after the lecture, we decided to host a group meeting about the product research and the current upkeep of the project. We decided the 7 sub-categories for Household and Groceries. We also decided that more will be added to the log of the first week wiki, so we took a break and backtracked the events of week 1.In the meeting we decided that we would continue the wireframes, and we were also discussing what programming languages would be ideal for the project, something that every member in the group can use and something that would make sense for a webpage. We put some languages in the air, such as kotlin, javascript, css and html. 


---

## Week3
| date | What happened |
|------|----------------------|
| March 11th | After the meeting, a research document was created, which contained sample products of the first two parts that we decided to study as a group first. We start with groceries and make sure to add 7 to 10 products in each subcategory. The second draft of the wireframe was completed in the evening. It includes the visual effects of the five front-end pages that we will work on for our project. The wireframes were created on figma because we found that it was easier to create high-quality wireframes using pages that support their creation rather than drawing them on pen and paper. The concept of the wireframe remains consistent with the original draft.|
| March 13th | We had the second meeting with the Product Owner at 1:30 p.m. This meeting might not have been pleasant for any of us, as it made us realize how far behind our GitHub project is and how big the gap is compared with other groups. Fortunately, however, this meeting made us realize the seriousness of the matter and we learned how to set up GitHub correctly. After the meeting, we plan to try our best to catch up with the progress over the weekend. ｜
| March 14th | After realizing that our progress was lagging behind, everyone began to work hard to set up GitHub, such as creating new issues, rewriting the ReadMe, and writing wiki documents in the correct form. When encountering some problems, we will share and discuss them on Whatsapp. ｜

---

## Week4
| date | What happened |
|------|----------------------|
| March 17th | We decided on the Whtsapp through discussion to set a fixed time to merge all pull requests, which can greatly save our time because previously we needed others to comment first and then approve. In addition, we also filled in the main and secondary responsibilities of everyone on the Home page of the Wiki . ｜
| March 20th | We have completed the shopping cart page in the supermarket. Here, you can see the items you have selected and increase or decrease their quantities. The checkout amount displayed will change each time you make a change. We plan to complete the initial development work based on this page. Besides, we also discussed the meeting time with the Product Owner next week. Since some team members have something to do on Wednesday, we have scheduled the meeting for Tuesday. ｜

---

## Week 5

| Date | What happened |
|------|---------------|
| March 22nd | Established frontend structure for all portals starting with a shared landing page. Justification: Building foundations first ensures a consistent visual baseline and design language across teams. Used large clickable cards for portal selection. Justification: Follows Nielsen’s affordance heuristic to make interactive elements obvious and accessible, particularly for mobile users. Developed the customer home page with a green hero banner. Justification: Aligns with Don Norman’s principle of visibility to highlight primary actions. Integrated category grids and curated sections. Justification: Reduces cognitive load and assists users seeking quick discovery over deep browsing. Added a persistent sidebar for filtering. Justification: Maintains user control and freedom by keeping toggles visible during scrolling. |
| March 26th | Built basket, checkout, and orders pages. Used a two,column layout for the basket. Justification: Matches established mental models from major e,commerce sites. Implemented a sticky order summary with transparent VAT breakdowns. Justification: Prevents cart abandonment by avoiding "hidden cost" surprises at checkout. Structured checkout into three chunked sections. Justification: Reduces perceived complexity and guides users through a logical sequence. Employed progressive disclosure for payment fields and inline validation. Justification: Minimizes visual clutter and helps users recover from errors instantly. Added colour,coded status pills and a reorder button to the orders page. Justification: Leverages recognition over recall for faster status scanning and repeat purchases. The initial backend setup was completed using Kotlin and Gradle. The project structure was organised, including the creation of model, repository, and controller packages. Basic configuration files were also set up to ensure the application could run successfully. |
| March 27th | Finalized customer portal and began backend integration. Implemented role,based redirection and demo login buttons. For testing purposes, we did this because it improves efficiency of use by removing repetitive steps and simplifying testing. Added password toggles and "remember me" functionality. Justification: Balances security with mobile usability. Replaced hardcoded data with fetch() calls to the Spring Boot backend, including try/catch blocks. Justification: Ensures the frontend fails gracefully and allows independent development. Configured CorsConfig.kt and structured the SQLite database. We did this because, it resolves browser security blocks and establishes the core entity relationship model. Seeded the database via data.sql. This is because it provides a functional system immediately upon launch without manual setup. The database design was implemented by creating entity classes such as Product, Category, Supplier, and Inventory. Relationships between entities were defined using JPA annotations to ensure proper data linkage. The system was tested to confirm that tables were generated correctly in the database. |
| March 28th | The data.sql file was developed to populate the database with realistic supermarket data. Multiple categories and over 80 products were added, along with corresponding inventory records. This allowed the backend to provide meaningful data for testing and frontend integration. |
| April 11th | REST API endpoints were implemented and connected to the frontend. Issues such as CORS errors and data fetching problems were identified and resolved to ensure smooth communication between frontend and backend. The system was tested end-to-end, confirming that product data could be successfully retrieved and displayed. |
| April 22nd | Big week for bug fixing across the customer portal. Fixed the search bar locking into the "Cleaning" category, it now filters live without touching the active category. Basket items were showing incorrectly (#70) because the basket page was reading from a hardcoded product list — switched it to read from localStorage metadata saved when items are added, with a backend fallback. The + button on the home page wasn't updating properly, fixed by keeping products in memory so the page re-renders without refetching every time. Category cards on the home page now actually filter to the right category, by matching the exact names from the backend. Made the orders page properly responsive, on mobile the layout stacks, items scroll sideways and the filter tabs no longer break. Added a My Favourites section to the sidebar on the products page, clicking heart on a product saves it and it shows up as its own category. Also did a full README update to reflect where the project actually is: correct tech stack, file structure, all pages and API endpoints listed with their current status, and proper setup instructions. |

## Week 6

| Date | What happened |
|------|---------------|
| April 28th | Focused on completing the warehouse portal. Implemented the picking list sorted by shelf location, live stock levels shown inline on each item, and single-tap marking for picked, substituted, or out of stock. Justification: Directly addresses Sarah's pain points identified in her job story — reducing time wasted searching and simplifying order fulfilment. Added progress bar to picking flow to give Sarah real-time feedback on order completion. |
| April 29th | Completed the management portal dashboard with sales charts, category filtering, and date range selection. Implemented CSV export functionality. Justification: Addresses Emma's need for quick, filterable data visualisation without requiring manual calculation. Used Chart.js for visual summaries over raw tables, following research that shows visual data is faster to interpret for business decision-making. |
| April 30th | Began implementing auth guards across all three portals. Justification: Access control was identified in Meeting 6 as a critical issue — warehouse staff were able to access the management portal, which is a security risk. Added animated unauthorised access overlay with redirect. Fixed sign-out function on management portal which had no onclick handler attached. |

---

## Week 7

| Date | What happened |
|------|---------------|
| May 1st | Conducted end-to-end testing for all three persona journeys — Dave placing an order, Sarah fulfilling a picking order, and Emma exporting a sales report. All three journeys passed. Minor issues found and fixed: basket badge showed stale count on page load (fixed by calling renderBadge() on init), and progress bar did not reset between warehouse orders (fixed by calling resetPickState() on order selection). |
| May 2nd | Conducted usability testing with team members acting as each persona. All three scenarios passed. Fixed export toast showing .EXCEL instead of .csv by normalising format label. Ran accessibility audit — found management sidebar text colour #9ca3af had a contrast ratio below WCAG AA minimum of 4.5:1. Fixed by updating to #374151. |
| May 3rd | Ran responsive testing across mobile (375px), tablet (768px), and desktop (1440px) for all three portals. All passed. Completed integration testing — confirmed POST /orders correctly deducts inventory, GET /inventory/{productId} returns correct stock level with colour coding, and POST /inventory/seed is idempotent. |
| May 4th | Full regression test run after auth guard implementation. Found warehouse portal All Portals links used incorrect relative path ../../index.html — fixed to ../../../index.html across all 7 warehouse pages. All regression tests passed. Merged final branches to main ahead of submission deadline. |
| May 5th | Final checks completed. Verified payment validation (expired cards now correctly rejected), confirmed data graph functionality in management portal, and updated README with port setup instructions. Poster finalised for submission. Repository prepared for final push before deadline. |

---

# Product Introduction and Display (Wireframes Design)

##  Main System Selection Page (Customer / Warehouse / Management)

Designed as the entry point to the platform, allowing users to select the customer portal quickly. The layout ensures clear separation between systems to avoid confusion, explaining the contents and usage of the three portals. 

<img width="3839" height="1936" alt="image" src="https://github.com/user-attachments/assets/ac5f8cce-7e41-4257-bbc1-d4d3cf23f43a" />

## Wireframes – Customer Portal (Persona-Based)
These wireframes were developed based on the customer persona (Dave), focusing on speed, ease of use, and a seamless shopping experience across devices.

### **Key Considerations:**

- Mobile-friendly interface with responsive layout
- Fast navigation and minimal steps to complete purchases
- Clear product visibility with search and category filtering
- Smooth checkout and order tracking experience
- Consistent design across all pages

### **Included Screens:**

**Customer Home / Shop Page - Category & Product Listing Page**

Designed to provide an engaging shopping experience with search functionality, categories, featured products, and promotions. Supports quick browsing and discovery of products. Image also displays products based on selected categories, allowing users to browse and filter items efficiently. Designed to reduce time spent searching for specific products.

<img width="3839" height="1940" alt="Image" src="https://github.com/user-attachments/assets/1d680f68-7eef-428f-8447-c3b246b5b563" />

<img width="3839" height="1940" alt="Image" src="https://github.com/user-attachments/assets/479d2375-2c57-4cb5-b752-8423ce99d335" />

**Shopping Cart (Basket)**
Provides a clear summary of selected items, pricing, and totals. Designed to allow users to easily modify quantities and review their order before checkout.

<img width="3839" height="1936" alt="Image" src="https://github.com/user-attachments/assets/25d0ad13-9235-4d23-8844-5b0b4075b7b7" />

<img width="3839" height="1938" alt="Image" src="https://github.com/user-attachments/assets/627abf88-48ea-47ab-8a05-138c06ac2415" />

**Checkout Page**
A structured form interface for entering delivery details, selecting delivery options, and completing payment. Designed for a smooth and secure checkout experience with minimal friction.

<img width="3839" height="1563" alt="Image" src="https://github.com/user-attachments/assets/7e0fa94d-52dc-4a33-846f-8a45d9d65a77" />

<img width="3839" height="1437" alt="Image" src="https://github.com/user-attachments/assets/3849ea37-e8f1-4c7f-bc66-ff29d9142b29" />

**Login / Sign Up Page**
Provides a simple authentication interface for users to create accounts or log in. Designed for quick access with minimal required input.

<img width="3839" height="1944" alt="Image" src="https://github.com/user-attachments/assets/a1da4a50-23aa-4f56-8f8b-0780d8615168" />

<img width="3839" height="1974" alt="Image" src="https://github.com/user-attachments/assets/afbf3a05-8b29-4fb8-ba16-7a7328dda366" />

**Orders & Tracking Page**
Displays a list of past and current orders, including delivery status and tracking updates. Designed to give users clear visibility of their purchases and delivery progress.

<img width="3839" height="1974" alt="Image" src="https://github.com/user-attachments/assets/d2e92749-3915-4716-869e-10b56d1719ea" />

<img width="3839" height="1971" alt="Image" src="https://github.com/user-attachments/assets/6edb14a7-210d-48c5-b8fb-073f47729d03" />

---

## Wireframes – Warehouse System (Persona-Based)

These wireframes were developed based on identified warehouse staff personas, focusing on usability, efficiency, and clarity in high-paced environments.

### Key Considerations:
- Tablet-based interface with large touch targets
- Minimal navigation steps for time-critical tasks
- Clear visual hierarchy for stock and order information
- Consistent layout across all features

### Included Screens:

**Warehouse Dashboard**

Designed to provide a high-level overview of warehouse operations, with key metrics and quick actions accessible at a glance. Supports fast decision-making in a time-sensitive environment.
<img width="3839" height="1943" alt="Image" src="https://github.com/user-attachments/assets/5f22196e-6dd5-4bd5-a2f1-1f2ebe3f7498" />

**Scan Item**

Optimised for rapid barcode input and immediate feedback, allowing staff to quickly retrieve product details and location with minimal interaction.

<img width="3839" height="1936" alt="Image" src="https://github.com/user-attachments/assets/e6922bb3-7581-4881-b164-f737922b59bb" />

Once product is found, product details, stock level and location is presented to the viewer.

<img width="3839" height="1940" alt="Image" src="https://github.com/user-attachments/assets/4cb8dbf0-d564-430e-9d47-0da5b9aa97db" />

**Inventory Management**
Structured to display large volumes of stock data clearly, with emphasis on stock levels and status indicators (good, low, critical) to support efficient monitoring and restocking decisions.

<img width="3839" height="1939" alt="Image" src="https://github.com/user-attachments/assets/e9e032c6-0d4c-4a47-aacb-4390521f65d7" />


**Pick Orders**
A list of current orders are displayed.

<img width="3839" height="1940" alt="Image" src="https://github.com/user-attachments/assets/9f9c3d9f-d314-4acc-a5c2-03777e032837" />

The system displays products which need to be selected for the order to be completed.

<img width="3839" height="1709" alt="Image" src="https://github.com/user-attachments/assets/5a4652ff-5e95-4f13-a14f-51c7fe350184" />

Designed to guide staff through order fulfilment step-by-step, highlighting item locations and progress to improve accuracy and reduce picking time.

<img width="3839" height="1944" alt="Image" src="https://github.com/user-attachments/assets/3c933eca-a5a9-4dd7-9859-bba6b4432f45" />

**Report Substitution/Unavailable Item**
A step-based interface allowing warehouse staff to select an order, choose an item, and report it as out of stock, damaged, or substituted during picking.

<img width="3839" height="1936" alt="Image" src="https://github.com/user-attachments/assets/362e3de3-e0dc-4945-81b5-e2c16c43daa9" />

<img width="3839" height="1940" alt="Image" src="https://github.com/user-attachments/assets/f58cf53d-3af7-4f23-bd67-a8abc6873c38" />

<img width="3839" height="1947" alt="Image" src="https://github.com/user-attachments/assets/ef96b592-aef2-4d81-afb5-cdcd4e3377a9" />


**Dispatch Orders**
A list of orders which need to be displayed are shown.

<img width="3839" height="1937" alt="Image" src="https://github.com/user-attachments/assets/b24c79a1-2829-47e3-a4fa-4390bd6e754f" />

Focused on verification and completion of outgoing orders, with a checklist-based flow to ensure accuracy before dispatch and reduce operational errors.

<img width="3839" height="1939" alt="Image" src="https://github.com/user-attachments/assets/6e3559d4-eaeb-4938-a63b-d19a3de05ff9" />

**Report Issue**
Provides a simple and structured way for staff to log problems quickly, including categorisation and priority levels to support efficient issue tracking and resolution.

<img width="3839" height="1942" alt="Image" src="https://github.com/user-attachments/assets/76221dd7-3cfb-4874-8acc-9c323f4d3b38" />

<img width="3838" height="1941" alt="Image" src="https://github.com/user-attachments/assets/fee387ac-da8c-4414-9bfb-39b72361eae4" />

---

## Wireframes – Management Portal (Persona-Based)
These wireframes were developed based on the management persona (Emma – Marketing Manager), focusing on data visibility, decision-making, and analytical insights.

### **Key Considerations:**

- Clear data visualisation for quick decision-making
- Interactive charts and analytics for deeper insights
- Structured layout for comparing performance metrics
- Easy navigation between analytical sections
- Consistent and professional dashboard design


### **Included Screens:**

**Management Dashboard**
Designed to provide a high-level overview of business performance, including key metrics such as total sales, orders, customer growth, and trends. Supports quick strategic decision-making.

<img width="3839" height="1600" alt="Image" src="https://github.com/user-attachments/assets/24902f03-be06-4269-a867-a87081186d80" />

<img width="3839" height="1098" alt="Image" src="https://github.com/user-attachments/assets/44473149-f1be-4d7a-9ef9-14df369ec003" />

**Sales Analytics**
Displays detailed revenue, order trends, and performance metrics over time. Includes interactive charts (line and bar) with hover functionality for precise data insights.

<img width="3839" height="1602" alt="Image" src="https://github.com/user-attachments/assets/970a32f8-485b-4d91-8896-1cb6da6a6c2e" />

<img width="3839" height="1353" alt="Image" src="https://github.com/user-attachments/assets/a640edb8-dd38-418f-8a18-5aa424987fdb" />

**Product Performance**
Focused on tracking product sales, stock levels, and trends. Highlights top-performing products, low stock alerts, and slow-moving items to support inventory and marketing decisions.

<img width="3839" height="1969" alt="Image" src="https://github.com/user-attachments/assets/f27374fc-58ed-4ccc-8d24-e9626336b522" />

<img width="3839" height="1424" alt="Image" src="https://github.com/user-attachments/assets/350405ab-fd7a-4cc6-bf90-cf878b915d88" />

**Customer Insights**
Provides analysis of customer behaviour, including segmentation, acquisition trends, demographics, and spending patterns. Supports data-driven marketing and customer targeting strategies.

<img width="3839" height="1718" alt="Image" src="https://github.com/user-attachments/assets/4a8f9bcd-8bba-4830-808a-6935fba5ecd6" />

<img width="3838" height="1975" alt="Image" src="https://github.com/user-attachments/assets/bc472329-bde8-4b34-90bf-e192d7e1d3f2" />

<img width="3838" height="746" alt="Image" src="https://github.com/user-attachments/assets/1f4c9bb1-3587-49b6-bd5f-fe96320981b7" />

**Export Reports Functionality (Present on top right corner)**
Allows users to export analytical data and reports for further use. Designed to support business reporting and stakeholder communication.

## Link to high-fidelity figma wireframe

https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=XVCbuT9KT4xoFiRL-0&fullscreen=1
