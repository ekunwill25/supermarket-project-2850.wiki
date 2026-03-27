# UX Thinking and Testing

This page documents the UX design decisions, principles, and testing approach applied 
throughout the FreshMart project. It follows the flow established in our design process:

> **Persona → Job Story → User Story → Feature → Design**

---

## 1. UX Principles Applied

The design of FreshMart is grounded in established UX principles from Don Norman 
and Jakob Nielsen, as recommended by our module supervisor.

### Don Norman — Design Principles
| Principle | How it applies to FreshMart |
|---|---|
| **Visibility** | Stock availability and delivery estimates are shown on the product page before the user adds to basket — not hidden until checkout |
| **Feedback** | Adding an item to the basket triggers an immediate visual response (badge count updates, toast notification) so the user knows the action worked |
| **Affordance** | The green "+" button on product cards clearly signals it is clickable and will add an item |
| **Mapping** | The warehouse picking list is sorted by physical shelf location, matching the mental model of how a picker moves through the warehouse |
| **Constraints** | The checkout flow is limited to 3 steps, preventing users from getting lost in a lengthy process |
| **Consistency** | All three portals (Customer, Warehouse, Management) share the same FreshMart branding, colour palette, and navigation patterns |

### Jakob Nielsen — Usability Heuristics
| Heuristic | How it applies to FreshMart |
|---|---|
| **Visibility of system status** | Order status (Processing, Shipped, Delivered) is shown with colour-coded pills on the orders page |
| **Match between system and real world** | Language used throughout the system (basket, picking list, delivery slot) matches what our personas would say in real life |
| **User control and freedom** | Users can remove items from the basket at any point before checkout |
| **Error prevention** | Out-of-stock items are flagged on the product page before the user attempts to add them |
| **Recognition over recall** | Previously ordered items appear on the customer home page so users do not have to remember what they bought |
| **Flexibility and efficiency** | The search bar is present on every page of the customer portal for quick access |
| **Aesthetic and minimalist design** | Each portal only shows information relevant to that user type — customers do not see warehouse data, warehouse staff do not see analytics |
| **Help users recognise, diagnose, and recover from errors** | If an item is unavailable during picking, Sarah can flag a substitution directly from the picking list without leaving the flow |

---

## 2. Design Decisions by Portal

### Customer Portal
| Decision | Rationale | Linked persona |
|---|---|---|
| Search bar visible on every page | Dave shops quickly after work and needs to find items without navigating menus | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Previously ordered items on home screen | Reduces time to reorder regular items | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Stock status shown on product page | Prevents the frustration of discovering an item is unavailable at checkout | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Checkout in 3 steps or fewer | Dave has limited time and patience for lengthy checkout flows | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |
| Delivery cost shown at basket stage | Baymard Institute research shows hidden costs are the #1 reason for cart abandonment | [Dave](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-1--customer) |

### Warehouse Portal
| Decision | Rationale | Linked persona |
|---|---|---|
| Picking list sorted by shelf location | Prevents backtracking across the warehouse, reducing picking time | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Stock level shown inline on picking list | Eliminates the need to switch apps or check a separate system | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Single-tap to mark picked / substituted / out of stock | Sarah works with one hand while physically picking items | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |
| Mobile-first layout | Sarah uses a tablet or phone on the warehouse floor, not a desktop | [Sarah](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-2--warehouse-worker) |

### Management Portal
| Decision | Rationale | Linked persona |
|---|---|---|
| Dashboard loads with today's top sellers by default | Emma needs an immediate overview without configuring filters first | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Trends shown as charts not tables | Visual summaries are faster to interpret than raw data, especially for non-technical users | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| Filter by product, category, and date range | Emma needs to drill into specific segments when planning promotions | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |
| One-click CSV / PDF export | Reports need to be shared with stakeholders who may not have access to the system | [Emma](https://github.com/ekunwill25/supermarket-project-2850/wiki/Personas#persona-3--management--marketing) |

---

## 3. Wireframes

Wireframes were created in Figma before any code was written, following a 
low-fidelity to high-fidelity progression.

| Portal | Wireframe link | Status |
|---|---|---|
| Customer Portal | [View in Figma](#) | ✅ Complete |
| Warehouse Portal | [View in Figma](#) | ✅ Complete |
| Management Portal | [View in Figma](#) | ✅ Complete |

> Replace the `#` links above with your actual Figma URLs.

### Wireframe design rationale
- Wireframes were built in Figma as it supports collaborative editing, 
  allowing all team members to contribute to and comment on designs before implementation
- Low-fidelity wireframes were produced first to agree on layout and flow 
  before investing time in visual detail
- Wireframes were reviewed against our personas and job stories to ensure 
  every screen directly addresses a real user need

---

## 4. Accessibility Considerations

| Consideration | Implementation |
|---|---|
| Colour contrast | Green (#2e7d32) on white passes WCAG contrast ratio requirements |
| Touch target size | All buttons are at least 36x36px — meets minimum touch target guidance for mobile |
| Keyboard navigation | All interactive elements are reachable via keyboard tab order |
| Screen reader support | Semantic HTML elements used throughout (`<nav>`, `<main>`, `<footer>`, `<button>`) |
| Responsive design | Bootstrap's grid ensures the layout adapts to mobile, tablet and desktop |
| Error messaging | Form validation errors are displayed inline with descriptive text, not just colour |

---

## 5. Testing Strategy

### Types of testing planned

| Test type | What it checks | Who carries it out |
|---|---|---|
| **Unit testing** | Individual functions in the Kotlin backend return correct outputs | Backend developer |
| **Integration testing** | API endpoints return correct data when called by the frontend | Backend + Frontend |
| **Usability testing** | Real users can complete key tasks without assistance | All team members |
| **Accessibility testing** | Pages meet WCAG AA standards | Frontend developer |
| **Responsive testing** | Pages display correctly on mobile, tablet and desktop | Frontend developer |
| **Regression testing** | New changes do not break existing functionality | All team members (via CI/Actions) |

---

## 6. Usability Testing

Usability testing will be conducted by people acting out as our personas.

### Test scenarios

#### Scenario 1 — Dave (Customer)
> "You've just finished work and want to reorder your usual weekly shop. 
> Find your previously ordered items, add them to your basket, and complete checkout."

**Success criteria:**
- [ ] User locates items within 1 minute
- [ ] User adds items to basket without assistance
- [ ] User completes checkout without being confused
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

## 7. Test Results

> This section will be updated as testing is conducted.

| Date | Test type | Tester | Scenario | Outcome | Issues found |
|---|---|---|---|---|---|
| TBC | Usability | TBC | Scenario 1 — Dave | TBC | TBC |
| TBC | Usability | TBC | Scenario 2 — Sarah | TBC | TBC |
| TBC | Usability | TBC | Scenario 3 — Emma | TBC | TBC |

---

## 8. Iteration Log

> Record design changes made as a result of testing or feedback here.

| Date | Change made | Reason | Linked issue |
|---|---|---|---|
| TBC | TBC | TBC | TBC |