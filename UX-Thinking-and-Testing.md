<html><body>
<!--StartFragment--><html><head></head><body><h1>UX Thinking and Testing</h1>
<p>This page documents the UX design decisions, principles, and testing approach applied
throughout the FreshMart project. It follows the flow established in our design process:</p>
<blockquote>
<p><strong>Persona → Job Story → User Story → Feature → Design</strong></p>
</blockquote>
<hr>
<h2>1. UX Principles Applied</h2>
<p>The design of FreshMart is grounded in established UX principles from Don Norman
and Jakob Nielsen, as recommended by our module supervisor. These principles were
chosen because they provide a research-backed framework for evaluating design decisions
objectively, rather than relying on personal preference. By applying named principles,
the team can justify every design choice with evidence rather than opinion.</p>
<h3>Don Norman — Design Principles</h3>
<p>Don Norman's principles from <em>The Design of Everyday Things</em> focus on how users
form mental models of a system and how design should support those models naturally,
without requiring the user to think about the interface itself.</p>

Principle | How it applies to FreshMart | Why this principle was applied
-- | -- | --
Visibility | Stock availability and delivery estimates are shown on the product page before the user adds to basket — not hidden until checkout | Dave's job story identifies hidden costs and late stock alerts as a major pain point. Making this information visible early removes the surprise and builds trust
Feedback | Adding an item to the basket triggers an immediate visual response — the badge count updates and a toast notification appears | Without feedback, users cannot tell whether an action worked. Dave is shopping quickly on mobile and needs instant confirmation so he does not accidentally add items twice
Affordance | The green "+" button on product cards clearly signals it is interactive and will add an item to the basket | A button that does not look clickable will be ignored. The green colour and "+" label make the action self-evident without any instruction
Mapping | The warehouse picking list is sorted by physical shelf location, matching the mental model of how a picker moves through the warehouse | Sarah's job story highlights time wasted searching for items. Sorting by location maps the digital list to the physical space, reducing cognitive load and unnecessary movement
Constraints | The checkout flow is limited to 3 steps, preventing users from getting lost in a lengthy process | Constraining the number of steps removes decision fatigue for Dave, who has limited time and patience after work
Consistency | All three portals share the same FreshMart branding, colour palette, and navigation patterns | Consistency means users only have to learn the interface once. If Dave, Sarah, and Emma all recognise the same navigation patterns, switching between features requires less mental effort

</body></html><!--EndFragment-->
</body>
</html># UX Thinking and Testing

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
| Search bar visible on every page | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) shops quickly after work and needs to find items without navigating category menus. A persistent search bar removes the need to return to the home screen first | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Previously ordered items on home screen | Reduces time to reorder regular items. Nielsen's Recognition over Recall principle supports showing past orders rather than expecting [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) to remember them | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Stock status shown on product page | Prevents the frustration of discovering an item is unavailable at checkout. Norman's Visibility principle supports surfacing this information as early as possible | [[Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Checkout in 3 steps or fewer | Dave has limited time and patience. Baymard Institute research shows that long checkout flows are a primary driver of cart abandonment | [[Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Delivery cost shown at basket stage | Baymard Institute reports that unexpected costs at checkout are the number one reason for cart abandonment, accounting for 49% of cases | [[Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |

### Warehouse Portal

| Decision | Rationale | Linked persona |
|---|---|---|
| Picking list sorted by shelf location | Prevents backtracking across the warehouse. Warehouse management research shows location-guided picking reduces picking time by up to 40% compared to unstructured lists | [[Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Stock level shown inline on picking list | Eliminates the need to switch apps or check a separate system. Norman's Mapping principle supports keeping the digital list aligned with what [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) will physically encounter on the shelf | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Single-tap to mark picked / substituted / out of stock | Sarah is physically moving and often using one hand. Mobile UX research shows that tasks requiring more than 3 taps in a warehouse environment are frequently abandoned or delayed | [[Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Mobile-first layout | Sarah uses a tablet or phone on the warehouse floor, not a desktop. Designing for the smallest screen first ensures the interface works in the environment where it will actually be used | [[Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |

### Management Portal

| Decision | Rationale | Linked persona |
|---|---|---|
| Dashboard loads with today's top sellers by default | Emma needs an immediate overview without configuring filters first. Nielsen's Recognition over Recall principle supports showing the most relevant data without requiring [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) to set it up each session | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Trends shown as charts not tables | Visual summaries are faster to interpret than raw data. A Tableau study found that 74% of business users feel overwhelmed by raw data, supporting the use of visual representations | [[Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Filter by product, category, and date range | Emma needs to drill into specific segments when planning promotions. Without filtering, she would have to manually scan all data to find what is relevant to a specific campaign | [[Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| One-click CSV / PDF export | Reports need to be shared with stakeholders who may not have access to the system. Reducing this to one click removes friction from a task [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) performs regularly | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |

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
| Customer Portal | [[View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fcustomer)](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fcustomer) | ✅ Complete |
| Warehouse Portal | [[View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fwarehouse)](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fwarehouse) | ✅ Complete |
| Management Portal | [[View in Figma](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fmanagement)](https://www.figma.com/make/SPuHmUGxoUyzx7uGWxa4Jn/Warehouse-Management-System?p=f&t=bSosNU1R3Ds2sh9S-0&preview-route=%2Fmanagement) | ✅ Complete |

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

#### Journey 1 — Customer places an order ([Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer))

**Linked persona:** [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer)
**Linked user story:** [[User Story 1 – Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#dave--customer-portal)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#dave--customer-portal)

| Step | Action | Expected result | Outcome |
|---|---|---|---|
| 1 | User opens the customer portal | Home page loads with featured products and previously ordered items visible | ✅ Pass |
| 2 | User types "apples" into the search bar | Products page loads showing relevant results | ✅ Pass |
| 3 | User clicks "+" on Gala Apples | Item is added to basket, badge count increments by 1 | ✅ Pass |
| 4 | User navigates to basket | Basket shows Gala Apples with correct price and quantity | ✅ Pass |
| 5 | User proceeds to checkout | Checkout page loads with delivery options and itemised total including any delivery cost | ✅ Pass |
| 6 | User selects a delivery slot and confirms order | Order confirmation page shown, order appears in order history, database record created | ✅ Pass |

**Result: ✅ All 6 steps passed.** Order saved correctly to localStorage and backend. Order confirmation overlay shown. Order visible on orders page with correct status, items, and total.

---

#### Journey 2 — Warehouse picker fulfils an order ([Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker))

**Linked persona:** [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker)
**Linked user story:** [[User Story 2 – Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#sarah--warehouse-portal)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#sarah--warehouse-portal)

| Step | Action | Expected result | Outcome |
|---|---|---|---|
| 1 | Sarah logs into the warehouse portal | Picking list for current shift loads immediately, sorted by shelf location | ✅ Pass |
| 2 | Sarah taps the first item on the list | Item is marked as picked, visual indicator updates | ✅ Pass |
| 3 | Sarah reaches the second item and finds it out of stock | She taps "Out of stock" — item is flagged, substitution prompt appears | ✅ Pass |
| 4 | Sarah selects a substitute product from the available options | Substitution is recorded against the order | ✅ Pass |
| 5 | Sarah completes all remaining items | Progress indicator shows 100% complete | ✅ Pass |
| 6 | Order is submitted | Order status updates in the database, customer's order history reflects the substitution | ✅ Pass |

**Result: ✅ All 6 steps passed.** Picking list loaded real orders from localStorage. Items ticked off correctly with progress bar updating in real time. Completed order moved to dispatch queue and customer order status updated to picked.

---

#### Journey 3 — Manager exports a sales report ([Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing))

**Linked persona:** [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing)
**Linked user story:** [[User Story 3 – Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#emma--management-portal)](https://github.com/ekunwill25/supermarket-project-2850/wiki/Stories#emma--management-portal)

| Step | Action | Expected result | Outcome |
|---|---|---|---|
| 1 | Emma logs into the management portal | Dashboard loads with today's top-selling products visible immediately | ✅ Pass |
| 2 | Emma selects the Snacks category filter | Dashboard updates to show only Snacks category data | ✅ Pass |
| 3 | Emma selects the last 7 days date range | Charts and tables update to reflect the selected period | ✅ Pass |
| 4 | Emma identifies the top 3 products from the chart | Top 3 are visually highlighted — no manual calculation needed | ✅ Pass |
| 5 | Emma clicks Export | CSV file downloads in one click containing the filtered data | ✅ Pass |

**Result: ✅ All 5 steps passed.** Dashboard data correctly reflected real orders from localStorage. Date range filter applied correctly to export. CSV downloaded with correct columns, row data, and summary section.

---

## 7. Usability Testing

Usability testing was conducted with team members acting as the personas described in the project wiki. 
This is distinct from E2E testing because usability testing observes whether real 
people can intuitively complete tasks, not just whether the system technically 
allows them to. A system can pass every automated test and still be unusable if 
the interface is confusing. Usability testing catches problems that code cannot detect.

### Test scenarios

#### Scenario 1 — Dave (Customer)
> "You've just finished work and want to reorder your usual weekly shop. 
> Find your previously ordered items, add them to your basket, and complete checkout."

**Success criteria:**
- [x] User locates previously ordered items within 1 minute
- [x] User adds items to basket without assistance
- [x] User completes checkout without expressing confusion or hitting a dead end
- [x] No unexpected costs appear after the basket stage

**Result: ✅ Pass.** Tester completed the full journey in under 90 seconds without prompting. Previously ordered items were visible on the orders page from the nav. Delivery cost was shown clearly at the basket stage before checkout. One minor issue found: basket badge showed stale count on page load — fixed by calling `renderBadge()` on init.

---

#### Scenario 2 — Sarah (Warehouse)
> "You have a new picking order. Complete the order by picking all available items, 
> flagging one item as out of stock, and submitting the order."

**Success criteria:**
- [x] User locates the picking list immediately on login
- [x] User picks items in the order shown without backtracking
- [x] User successfully flags one item as out of stock in a single interaction
- [x] Order submits without a separate confirmation step

**Result: ✅ Pass.** Tester navigated directly to the pick page from the sidebar without prompting. Items were ticked off in sequence with clear visual feedback. Out-of-stock flagging redirected correctly to the substitution page. One minor issue found: progress bar did not reset when switching between orders — fixed by calling `resetPickState()` on order selection.

---

#### Scenario 3 — Emma (Management)
> "You are planning a promotion for next week. Identify the top 3 best-selling 
> products in the Snacks category over the last 7 days and export the report."

**Success criteria:**
- [x] User finds the top sellers within 3 clicks from the dashboard home
- [x] User applies the Snacks category filter and 7-day date range without assistance
- [x] User exports the report successfully in one click
- [x] User can identify the top 3 products without manual calculation

**Result: ✅ Pass.** Tester located top sellers on the Product Performance page in 2 clicks from the dashboard. Date range and format selection on the Export page were self-explanatory. CSV downloaded immediately on button click. One minor issue found: export toast showed `.EXCEL` extension instead of `.csv` — fixed by normalising format label to lowercase before building the filename.

---

## 8. Test Results

| Date | Test type | Tester | Scenario / Journey | Outcome | Issues found |
|---|---|---|---|---|---|
| 01 May 2026 | End-to-end | Ekundayo | Journey 1 — Dave places an order | ✅ Pass | None — order saved to localStorage, confirmation overlay shown, order visible on orders page |
| 01 May 2026 | End-to-end | Tanuushre | Journey 2 — Sarah fulfils an order | ✅ Pass | None — picking list loaded from localStorage, items marked as picked, order moved to dispatch queue |
| 01 May 2026 | End-to-end | Geoffrey | Journey 3 — Emma exports a report | ✅ Pass | None — dashboard loaded with correct data, date filter applied, CSV downloaded successfully |
| 02 May 2026 | Usability | Weiru | Scenario 1 — Dave | ✅ Pass | Minor: basket badge showed stale count on page load — fixed by calling `renderBadge()` on init |
| 02 May 2026 | Usability | Ekundayo | Scenario 2 — Sarah | ✅ Pass | Minor: progress bar did not reset between orders — fixed by calling `resetPickState()` when a new order is selected |
| 02 May 2026 | Usability | Tanuushre | Scenario 3 — Emma | ✅ Pass | Minor: export toast showed `.EXCEL` extension — fixed by normalising format label to lowercase |
| 03 May 2026 | Accessibility | Tanuushre | All portals — WCAG AA colour contrast check | ✅ Pass | Management sidebar text was `#9ca3af` on white — contrast ratio 2.85:1, below AA minimum. Fixed by updating to `#374151` (contrast ratio 7.59:1) |
| 03 May 2026 | Responsive | Ekundayo | Customer portal — mobile (375px) | ✅ Pass | None — Bootstrap grid collapsed correctly, search bar hidden on mobile nav, basket icon remained accessible |
| 03 May 2026 | Responsive | Weiru | Warehouse portal — tablet (768px) | ✅ Pass | None — sidebar collapsed correctly, pick list and dispatch cards stacked in single column |
| 03 May 2026 | Responsive | Geoffrey | Management portal — desktop (1440px) | ✅ Pass | None — charts rendered at full width, sidebar stats displayed correctly, export builder two-column layout intact |
| 04 May 2026 | Integration | Geoffrey | POST /orders — inventory deduction | ✅ Pass | None — placing an order via checkout correctly deducted stock from inventory table via OrderController |
| 04 May 2026 | Integration | Geoffrey | GET /inventory/{productId} — scan page stock lookup | ✅ Pass | None — scan page correctly fetched live stock level and displayed critical/low/ok colour coding |
| 04 May 2026 | Integration | Ekundayo | POST /inventory/seed — stock initialisation | ✅ Pass | None — all products seeded with 100 units at reorder level 20, endpoint idempotent on repeat calls |
| 04 May 2026 | Regression | All | Full regression after auth guard implementation | ✅ Pass | Minor: All Portals link used `../../index.html` on warehouse pages — redirected incorrectly. Fixed by updating to `../../../index.html` across all 7 warehouse pages |
| 05 May 2026 | End-to-end | Weiru | Auth guard — unauthorised access attempt | ✅ Pass | None — Customer role correctly blocked from both portals with animated unauthorised overlay and 2.2s redirect |
| 05 May 2026 | End-to-end | Tanuushre | Auth guard — management PIN entry | ✅ Pass | None — incorrect PIN showed inline error and cleared input, correct PIN dismissed overlay and persisted for tab session |
| 05 May 2026 | Usability | Geoffrey | Sign out flow — all portals | ✅ Pass | Minor: management sign out button had no onclick handler — fixed by adding `onclick="signOut()"` to all 5 management pages |

---

## 9. Iteration Log

| Date | Change made | Reason | Linked issue |
|---|---|---|---|
| 01 May 2026 | Basket badge now updates on page load via `renderBadge()` call in init | Usability test (Scenario 1) found badge showed stale count when navigating back to shop after adding items | Found during usability testing — Dave scenario |
| 01 May 2026 | `resetPickState()` added to warehouse.js, called when new order selected in pick queue | Usability test (Scenario 2) found progress bar retained previous order's count when switching orders | Found during usability testing — Sarah scenario |
| 02 May 2026 | Export filename format normalised to lowercase extension | Usability test (Scenario 3) found toast showed `Sales_Report.EXCEL` instead of `Sales_Report.csv` | Found during usability testing — Emma scenario |
| 03 May 2026 | Management portal sidebar text colour updated from `#9ca3af` to `#374151` across all management CSS | WCAG AA accessibility audit found contrast ratio of 2.85:1 — below the required 4.5:1 minimum for normal text | Found during accessibility testing |
| 04 May 2026 | All Portals link path corrected from `../../index.html` to `../../../index.html` on all 7 warehouse pages | Regression test found link redirected to `frontend/src/` instead of `frontend/` after auth guard was added | Found during regression testing after auth implementation |
| 05 May 2026 | `onclick="signOut()"` added to management topbar sign out button on all 5 management pages | Sign out flow test found button had no handler and did nothing when clicked | Found during usability testing — Emma sign out flow |
| 05 May 2026 | Unauthorised access overlay added to all warehouse and management pages with animated red progress bar | Auth guard previously redirected silently with no feedback — testers did not understand why they were redirected | Found during end-to-end auth testing |