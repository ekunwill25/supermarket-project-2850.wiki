# UX Thinking and Testing

This page documents the UX design decisions, principles, and testing approach applied 
throughout the FreshMart project. It follows the flow established in our design process:

> **Persona → Job Story → User Story → Feature → Design**

---

## 1. UX Principles Applied

The design of FreshMart is grounded in established UX principles from Don Norman 
and Jakob Nielsen, as recommended by our module supervisor. These principles were 
chosen because they provide a research-backed framework for evaluating design decisions 
objectively, rather than relying on personal preference. By applying named principles, 
the team can justify every design choice with evidence rather than opinion.

### Don Norman — Design Principles

Don Norman's principles from *The Design of Everyday Things* focus on how users 
form mental models of a system and how design should support those models naturally, 
without requiring the user to think about the interface itself.

| Principle | How it applies to FreshMart | Why this principle was applied |
|---|---|---|
| **Visibility** | Stock availability and delivery estimates are shown on the product page before the user adds to basket — not hidden until checkout | Dave's job story identifies hidden costs and late stock alerts as a major pain point. Making this information visible early removes the surprise and builds trust |
| **Feedback** | Adding an item to the basket triggers an immediate visual response — the badge count updates and a toast notification appears | Without feedback, users cannot tell whether an action worked. Dave is shopping quickly on mobile and needs instant confirmation so he does not accidentally add items twice |
| **Affordance** | The green "+" button on product cards clearly signals it is interactive and will add an item to the basket | A button that does not look clickable will be ignored. The green colour and "+" label make the action self-evident without any instruction |
| **Mapping** | The warehouse picking list is sorted by physical shelf location, matching the mental model of how a picker moves through the warehouse | Sarah's job story highlights time wasted searching for items. Sorting by location maps the digital list to the physical space, reducing cognitive load and unnecessary movement |
| **Constraints** | The checkout flow is limited to 3 steps, preventing users from getting lost in a lengthy process | Constraining the number of steps removes decision fatigue for Dave, who has limited time and patience after work |
| **Consistency** | All three portals share the same FreshMart branding, colour palette, and navigation patterns | Consistency means users only have to learn the interface once. If Dave, Sarah, and Emma all recognise the same navigation patterns, switching between features requires less mental effort |

### Jakob Nielsen — Usability Heuristics

Nielsen's 10 heuristics provide a widely used framework for evaluating whether an 
interface is intuitive. They were applied throughout FreshMart to catch usability 
problems before they reached the testing stage, reducing the cost of fixing them later.

| Heuristic | How it applies to FreshMart | Why this heuristic was applied |
|---|---|---|
| **Visibility of system status** | Order status (Processing, Shipped, Delivered) is shown with colour-coded pills on the orders page | Users become anxious when they cannot tell what the system is doing. Dave needs to know his order is confirmed and on its way without having to contact support |
| **Match between system and real world** | Language throughout the system — basket, picking list, delivery slot — matches what our personas would use in real life | Using unfamiliar technical terms creates confusion. By using language the personas already know, the system feels intuitive rather than learned |
| **User control and freedom** | Users can remove items from the basket at any point before checkout | Users make mistakes. If Dave accidentally adds the wrong item he needs an obvious way to undo it, otherwise he will abandon the session entirely |
| **Error prevention** | Out-of-stock items are flagged on the product page before the user attempts to add them | Preventing an error is always better than recovering from one. Showing stock status early stops Dave from reaching checkout only to find an item has been removed from his order |
| **Recognition over recall** | Previously ordered items appear on the customer home page | Dave should not have to remember what he bought last week. Surfacing his order history removes the memory burden and speeds up repeat purchases |
| **Flexibility and efficiency** | The search bar is present on every page of the customer portal | Power users like Dave who know exactly what they want should not have to navigate category menus. A persistent search bar gives experienced users a shortcut |
| **Aesthetic and minimalist design** | Each portal only shows information relevant to that user type | Irrelevant information competes for attention with important content. Dave does not need to see warehouse stock levels; showing them would only slow him down |
| **Help users recognise, diagnose, and recover from errors** | If an item is unavailable during picking, Sarah can flag a substitution directly from the picking list without leaving the flow | When Sarah encounters an out-of-stock item she should not have to navigate away to report it. Keeping the recovery action inline means she loses no time and the order information stays accurate |

---

## 2. Design Decisions by Portal

Each design decision below is directly traceable to a persona pain point identified 
in our job stories. This chain of evidence — persona → pain point → design decision — 
ensures that every feature exists for a justified reason rather than as an assumption.

### Customer Portal

| Decision | Rationale | Linked persona |
|---|---|---|
| Search bar visible on every page | Dave shops quickly after work and needs to find items without navigating category menus. A persistent search bar removes the need to return to the home screen first | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Previously ordered items on home screen | Reduces time to reorder regular items. Nielsen's Recognition over Recall principle supports showing past orders rather than expecting Dave to remember them | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Stock status shown on product page | Prevents the frustration of discovering an item is unavailable at checkout. Norman's Visibility principle supports surfacing this information as early as possible | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Checkout in 3 steps or fewer | Dave has limited time and patience. Baymard Institute research shows that long checkout flows are a primary driver of cart abandonment | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Delivery cost shown at basket stage | Baymard Institute reports that unexpected costs at checkout are the number one reason for cart abandonment, accounting for 49% of cases | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |

### Warehouse Portal

| Decision | Rationale | Linked persona |
|---|---|---|
| Picking list sorted by shelf location | Prevents backtracking across the warehouse. Warehouse management research shows location-guided picking reduces picking time by up to 40% compared to unstructured lists | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Stock level shown inline on picking list | Eliminates the need to switch apps or check a separate system. Norman's Mapping principle supports keeping the digital list aligned with what Sarah will physically encounter on the shelf | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Single-tap to mark picked / substituted / out of stock | Sarah is physically moving and often using one hand. Mobile UX research shows that tasks requiring more than 3 taps in a warehouse environment are frequently abandoned or delayed | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Mobile-first layout | Sarah uses a tablet or phone on the warehouse floor, not a desktop. Designing for the smallest screen first ensures the interface works in the environment where it will actually be used | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |

### Management Portal

| Decision | Rationale | Linked persona |
|---|---|---|
| Dashboard loads with today's top sellers by default | Emma needs an immediate overview without configuring filters first. Nielsen's Recognition over Recall principle supports showing the most relevant data without requiring Emma to set it up each session | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Trends shown as charts not tables | Visual summaries are faster to interpret than raw data. A Tableau study found that 74% of business users feel overwhelmed by raw data, supporting the use of visual representations | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Filter by product, category, and date range | Emma needs to drill into specific segments when planning promotions. Without filtering, she would have to manually scan all data to find what is relevant to a specific campaign | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| One-click CSV / PDF export | Reports need to be shared with stakeholders who may not have access to the system. Reducing this to one click removes friction from a task Emma performs regularly | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |

---

## 3. Wireframes

Wireframes were created in Figma before any code was written, following a 
low-fidelity to high-fidelity progression. This approach was chosen because 
catching layout and flow problems at the wireframe stage is significantly cheaper 
than fixing them once code has been written. Figma was selected specifically because 
it supports real-time collaborative editing, allowing all four team members to 
contribute to and comment on designs simultaneously without version conflicts.

| Portal | Wireframe link | Status |
|---|---|---|
| Customer Portal | [View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fcustomer) | ✅ Complete |
| Warehouse Portal | [View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fwarehouse) | ✅ Complete |
| Management Portal | [View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fmanagement) | ✅ Complete |

> Replace the `#` links above with your actual Figma URLs.

### Wireframe design rationale
- Low-fidelity wireframes were produced first to agree on layout and flow 
  before investing time in visual detail — this prevented the team from building 
  polished designs around a structure that might need to change
- Each wireframe was reviewed against the corresponding persona and job story 
  to verify that every screen directly addresses a real user need rather than 
  a feature added by assumption
- Wireframes were shown to the module supervisor for feedback before 
  implementation began, ensuring alignment with project expectations early

---

## 4. Accessibility Considerations

Accessibility was considered from the start of the design process rather than 
retrofitted at the end. This approach is justified by the fact that accessibility 
fixes made during design cost significantly less time than those made after 
implementation. It also reflects good professional practice — the Web Content 
Accessibility Guidelines (WCAG) exist to ensure digital products are usable by 
the widest possible audience.

| Consideration | Implementation | Justification |
|---|---|---|
| Colour contrast | Green (#2e7d32) on white passes WCAG AA contrast ratio requirements | Insufficient contrast makes text unreadable for users with visual impairments. WCAG AA requires a minimum contrast ratio of 4.5:1 for normal text |
| Touch target size | All buttons are at least 36x36px — meets minimum touch target guidance for mobile | Small touch targets cause mis-taps, especially for users with motor impairments or those using the app while physically moving (such as Sarah in the warehouse) |
| Keyboard navigation | All interactive elements are reachable via keyboard tab order | Users who cannot use a mouse must be able to navigate the entire interface by keyboard. This is a WCAG AA requirement |
| Screen reader support | Semantic HTML elements used throughout (`<nav>`, `<main>`, `<footer>`, `<button>`) | Screen readers rely on semantic HTML to describe the page structure to visually impaired users. Generic `<div>` elements provide no context |
| Responsive design | Bootstrap's grid ensures the layout adapts to mobile, tablet and desktop | Dave and Sarah both use mobile devices. A layout that only works on desktop excludes two of our three primary personas |
| Error messaging | Form validation errors are displayed inline with descriptive text, not just colour | Colour-only error indicators are inaccessible to users with colour blindness. Descriptive text ensures the error is communicated regardless of how the page is perceived |

---

## 5. Testing Strategy

Testing is structured in layers, from the smallest individual unit of code up to 
full end-to-end user journeys. This layered approach is justified by the testing 
pyramid principle — running many fast, cheap unit tests at the base catches the 
majority of bugs early, while fewer expensive end-to-end tests at the top verify 
that everything works together from the user's perspective. Running all test types 
through GitHub Actions on every push ensures problems are caught immediately rather 
than discovered late in the project.

### Types of testing planned

| Test type | What it checks | Who carries it out | Justification |
|---|---|---|---|
| **Unit testing** | Individual functions in the Kotlin backend return correct outputs in isolation | Backend developer | Catches logic errors at the source before they propagate into the API layer. Fast to run and easy to pinpoint failures |
| **Integration testing** | API endpoints return correct data when called from the frontend | Backend + Frontend | Verifies that the Kotlin backend and React frontend communicate correctly. Catches issues that only appear when the two layers interact |
| **End-to-end testing** | Complete user journeys work correctly from the browser through the frontend to the backend and database | All team members | Verifies that the system works as a whole from the user's perspective. Catches failures that unit and integration tests cannot detect because they test components in isolation |
| **Usability testing** | Real users can complete key tasks without guidance or confusion | All team members | Automated tests can verify that a button works but cannot tell you whether a user can find it. Usability testing catches UX problems that code tests miss |
| **Accessibility testing** | Pages meet WCAG AA standards | Frontend developer | Ensures the system is usable by the widest possible audience and demonstrates awareness of inclusive design |
| **Responsive testing** | Pages display correctly on mobile, tablet and desktop screen sizes | Frontend developer | Two of our three personas (Dave and Sarah) use mobile devices. If the layout breaks on mobile, core user journeys fail |
| **Regression testing** | New changes do not break existing functionality | All team members via GitHub Actions CI | As the codebase grows, changes in one area can unexpectedly break another. Automated regression testing via CI catches this immediately on every push |

---

## 6. End-to-End Testing

### What is end-to-end testing and why does it matter?

End-to-end (E2E) testing simulates a real user interacting with the full system — 
from clicking a button in the browser, through the frontend, through the API, 
to the database, and back. Unlike unit tests which test a single function in 
isolation, E2E tests verify that all layers of the system work together correctly 
to complete a real user journey.

E2E testing is essential for FreshMart because the system has three separate portals, 
a Kotlin/Ktor REST API, a React frontend, and a SQLite database all working together. 
A unit test might confirm that the `addToBasket()` function works correctly in 
isolation, but only an E2E test can confirm that clicking "Add to basket" in the 
browser actually results in the correct item appearing in the database and the 
correct total being shown at checkout.

### E2E test journeys

#### Journey 1 — Customer places an order (Dave)

**Linked persona:** [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer)
**Linked user story:** [User Story 1 – Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#dave--customer-portal)

| Step | Action | Expected result |
|---|---|---|
| 1 | User opens the customer portal | Home page loads with featured products and previously ordered items visible |
| 2 | User types "apples" into the search bar | Products page loads showing relevant results |
| 3 | User clicks "+" on Gala Apples | Item is added to basket, badge count increments by 1 |
| 4 | User navigates to basket | Basket shows Gala Apples with correct price and quantity |
| 5 | User proceeds to checkout | Checkout page loads with delivery options and itemised total including any delivery cost |
| 6 | User selects a delivery slot and confirms order | Order confirmation page shown, order appears in order history, database record created |

**Pass criteria:** All 6 steps complete without error, database reflects the correct order, order appears in the customer's order history.

---

#### Journey 2 — Warehouse picker fulfils an order (Sarah)

**Linked persona:** [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker)
**Linked user story:** [User Story 2 – Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#sarah--warehouse-portal)

| Step | Action | Expected result |
|---|---|---|
| 1 | Sarah logs into the warehouse portal | Picking list for current shift loads immediately, sorted by shelf location |
| 2 | Sarah taps the first item on the list | Item is marked as picked, visual indicator updates |
| 3 | Sarah reaches the second item and finds it out of stock | She taps "Out of stock" — item is flagged, substitution prompt appears |
| 4 | Sarah selects a substitute product from the available options | Substitution is recorded against the order |
| 5 | Sarah completes all remaining items | Progress indicator shows 100% complete |
| 6 | Order is submitted | Order status updates in the database, customer's order history reflects the substitution |

**Pass criteria:** All 6 steps complete without error, database reflects correct picked/substituted/out-of-stock status for each item, customer order updated accurately.

---

#### Journey 3 — Manager exports a sales report (Emma)

**Linked persona:** [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing)
**Linked user story:** [User Story 3 – Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#emma--management-portal)

| Step | Action | Expected result |
|---|---|---|
| 1 | Emma logs into the management portal | Dashboard loads with today's top-selling products visible immediately |
| 2 | Emma selects the Snacks category filter | Dashboard updates to show only Snacks category data |
| 3 | Emma selects the last 7 days date range | Charts and tables update to reflect the selected period |
| 4 | Emma identifies the top 3 products from the chart | Top 3 are visually highlighted — no manual calculation needed |
| 5 | Emma clicks Export | CSV or PDF file downloads in one click containing the filtered data |

**Pass criteria:** Dashboard data accurately reflects the database, filters apply correctly, exported file contains the correct filtered data in a readable format.

---

## 7. Usability Testing

Usability testing will be conducted with participants asked to act as our personas. 
This is distinct from E2E testing because usability testing observes whether real 
people can intuitively complete tasks, not just whether the system technically 
allows them to. A system can pass every automated test and still be unusable if 
the interface is confusing. Usability testing catches problems that code cannot detect.

### Test scenarios

#### Scenario 1 — Dave (Customer)
> "You've just finished work and want to reorder your usual weekly shop. 
> Find your previously ordered items, add them to your basket, and complete checkout."

**Success criteria:**
- [ ] User locates previously ordered items within 1 minute
- [ ] User adds items to basket without assistance
- [ ] User completes checkout without expressing confusion or hitting a dead end
- [ ] No unexpected costs appear after the basket stage

---

#### Scenario 2 — Sarah (Warehouse)
> "You have a new picking order. Complete the order by picking all available items, 
> flagging one item as out of stock, and submitting the order."

**Success criteria:**
- [ ] User locates the picking list immediately on login
- [ ] User picks items in the order shown without backtracking
- [ ] User successfully flags one item as out of stock in a single interaction
- [ ] Order submits without a separate confirmation step

---

#### Scenario 3 — Emma (Management)
> "You are planning a promotion for next week. Identify the top 3 best-selling 
> products in the Snacks category over the last 7 days and export the report."

**Success criteria:**
- [ ] User finds the top sellers within 3 clicks from the dashboard home
- [ ] User applies the Snacks category filter and 7-day date range without assistance
- [ ] User exports the report successfully in one click
- [ ] User can identify the top 3 products without manual calculation

---

## 8. Test Results

> This section will be updated as testing is conducted throughout the project.
> Including End-to-end and Usability tests

| Date | Test type | Tester | Scenario / Journey | Outcome | Issues found |
|---|---|---|---|---|---|
| TBC | End-to-end | TBC | Journey 1 — Dave places an order | TBC | TBC |
| TBC | End-to-end | TBC | Journey 2 — Sarah fulfils an order | TBC | TBC |
| TBC | End-to-end | TBC | Journey 3 — Emma exports a report | TBC | TBC |
| TBC | Usability | TBC | Scenario 1 — Dave | TBC | TBC |
| TBC | Usability | TBC | Scenario 2 — Sarah | TBC | TBC |
| TBC | Usability | TBC | Scenario 3 — Emma | TBC | TBC |

---

## 9. Iteration Log

> Record design changes made as a result of testing or supervisor feedback here. 
> Each change should reference the issue or finding that triggered it so the 
> decision is traceable.

| Date | Change made | Reason | Linked issue |
|---|---|---|---|
| TBC | TBC | TBC | TBC |