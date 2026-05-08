# Job Stories
---

## Dave — Busy Office Worker


**Why this persona was chosen :** Dave represents the majority of FreshMart's customer base — people who shop online out of convenience rather than preference. His pain points around slow checkouts and hard-to-find items are widely shared and directly map to core e-commerce problems the system must solve.


**Job Story :**
When I finish work and want to unwind by doing my weekly shop on my phone, I want to quickly find my usual products and complete checkout without friction, so that I can relax without wasting time navigating a slow or confusing interface.

**Situation:** Tired after work, shopping on mobile during evening peak hours

**Motivation:** Get the weekly shop done as fast as possible with minimal effort

**Outcome:** Order placed quickly, with confidence that items are in stock and delivery costs are clear upfront

**Success looks like (after pain points are resolved) :**
- Dave finds his regular items in under 30 seconds using search or a "previously ordered" shortcut
- Checkout completes in 3 steps or fewer with no hidden costs revealed at the end
- Pages load within 2 seconds even during peak hours
- Stock availability and delivery estimates are visible on the product page before adding to basket

**Core tasks :**
1. Search for products by name or category
2. View product details including price, stock status, and delivery estimate
3. Add items to basket and modify quantities
4. Complete checkout with delivery scheduling
5. View order confirmation and history

---

## Sarah — Warehouse Picker

**Why this persona was chosen :** Sarah represents internal operational users whose efficiency directly affects customer satisfaction. Picking errors and delays caused by poor tooling lead to late or incorrect deliveries — making her experience critical to the system's overall quality.

**Job Story :**
When I begin a new picking order at the start of my shift, I want to see a clear prioritised list showing each item's location and current stock level, so that I can move efficiently through the warehouse without wasting time searching for items or cross-referencing systems.

**Situation:** Start of a picking shift in a busy warehouse, using a mobile device

**Motivation:** Complete orders accurately and quickly without needing to look up extra information

**Outcome:** Faster picking, fewer errors, ability to flag issues (substitutions, out-of-stock) without leaving the picking flow

**Success looks like (after pain points are resolved) :**
- Sarah opens a picking list and immediately sees items sorted by warehouse location
- Stock availability is shown inline — no separate lookup needed
- She can mark an item as picked, substituted, or out-of-stock in one tap
- Completed orders are automatically submitted without a separate step


**Core tasks :**
1. View assigned picking list for the current shift
2. See product location and stock level for each item
3. Mark items as picked, substituted, or out of stock
4. Process incoming deliveries and update stock levels
5. Submit completed picking orders

---

## Emma — Marketing Manager

**Why this persona was chosen :** Emma represents the management layer of the business — users who don't interact with products directly but whose decisions affect the entire supermarket's performance. Without clear data tooling, she wastes hours compiling reports manually, delaying decisions that have real commercial impact.

**Job Story :**
When I am preparing a promotional campaign and need to identify which products to feature, I want to access an up-to-date dashboard that shows sales trends, best-sellers by category, and performance over time, so that I can make confident data-backed decisions without spending hours manually pulling together reports.

**Situation:** Planning a promotion or reviewing weekly business performance

**Motivation:** Quickly identify best-performing products and trends without manual data compilation

**Outcome:** Informed decisions made faster, promotions targeted at the right products, reports ready to share with stakeholders

**Success looks like (after pain points are resolved) :**
- Emma opens the dashboard and immediately sees today's top-selling products by category
- She can filter by date range, category, and product in under 3 clicks
- Trends are visualised as charts — no manual calculation required
- Reports can be exported in CSV or PDF format in one click


**Core tasks :**
1. View sales metrics dashboard (daily, weekly, monthly)
2. Filter data by product, category, and time period
3. Identify trending and best-selling products
4. Export reports in standard format (CSV/PDF)
5. Monitor category performance over time

---

## Nami — A busy single mother

**Why this persona was chosen :** Nami was chosen because she represents many people who shop under high pressure, and they usually shop not for enjoyment but to take care of their families.

**Job Story :**
When I'm busy with work and taking care of my children and need to order groceries on my mobile phone, I hope to be able to quickly find essential and frequently used items and complete the orders as easily as possible to ensure that I can focus most of my attention on my family.

**Situation:** Busy throughout the day, often shopping on mobile while multitasking (e.g., breaks or while）

**Motivation:** Get essential groceries quickly and reliably while staying within budget and managing limited attention

**Outcome:** Order is placed efficiently, items are available (or sensibly substituted), and delivery arrives at a convenient and reliable time

**Success looks like (after pain points are resolved) :**
- The search results are highly relevant and give priority to items purchased recently
- She can see the inventory status of the goods. If they are out of stock, the relevant goods will be displayed
- The delivery time is accurate to ensure that someone signs for it immediately

**Core tasks :**

1. Search for or quickly reorder household essentials
2. View product details including price, availability, and substitution options
3. Review basket with clear stock status and substitutions
4. Select a suitable delivery time slot
5. Track order status and receive delivery updates

---

## Jojo — A delivery driver

**Why this persona was chosen :** Jojo represents the core of platform operation and directly affects customer satisfaction. Drivers like Jojo determine whether the service is successfully completed. Designing for Jojo can ensure that the platform not only sells effectively but also fulfills its promises, reducing delivery failures, delays and operational costs.

**Job Story :**
When I use a mobile device to deliver multiple orders on the road, I hope to be able to quickly check my schedule, select the most efficient and correct route, and update the delivery status in the least amount of time so that I can complete all deliveries on time and handle problems smoothly. When my delivery fails, I hope to receive a timely notification.

**Situation :** On the move throughout the day, relying on a mobile device for navigation, scheduling, and real-time updates — often under time pressure and variable network conditions

**Motivation :** Complete deliveries efficiently, stay on schedule, and minimise complications such as delays or failed drop-offs

**Outcome :** Deliveries are completed on time with accurate status updates, navigation is smooth, and any delivery issues are handled quickly and clearly

**Success looks like (after pain points are resolved) :**
- Jojo can view his full delivery schedule and priorities at a glance
- Routes are automatically optimised for efficiency and updated in real time
- Delivery status can be updated in 1–2 taps with minimal interaction
- The app works smoothly even with poor or unstable network (offline support or auto-sync)
- Clear instructions are provided for failed deliveries (e.g., customer not home)

**Core tasks :**
1. View daily delivery schedule and assigned orders
2. Access order details and customer addresses
3. Navigate to delivery locations efficiently
4. Update delivery status in real time
5. Handle failed delivery attempts with proper documentation

---

# User Stories

User stories focus on **what the system should do**.
Format: **As a [user], I want to [action], so that [benefit]**

> These are linked to the job stories above — each user story describes the system behaviour that resolves the situation identified in the corresponding job story.

---

## Dave — Customer Portal

**User Stories:**

- As a customer, I want to search for products and see relevant results instantly, so that I can find what I need without browsing through irrelevant items.
- As a customer, I want to see a list of my previously ordered products on my home screen, so that I can quickly reorder without searching from scratch.
- As a customer, I want to see stock availability and delivery estimates on each product page, so that I can make a confident purchasing decision before adding to my basket.
- As a customer, I want to complete checkout in three steps or fewer with no hidden costs, so that I can place my order quickly without unexpected surprises at the end.
- As a customer, I want the app to load within 2 seconds on mobile, so that I am not frustrated by slow performance during peak evening hours.

**Acceptance criteria:**
- [ ] Search returns relevant results within the top 5 shown
- [ ] Previously ordered items are accessible from the home screen
- [ ] Stock status and delivery estimate are visible on the product page
- [ ] Checkout completes in 3 steps or fewer with no costs introduced after the basket stage
- [ ] Pages load within 2 seconds on a standard mobile connection

---

## Sarah — Warehouse Portal

**User Stories:**

- As a warehouse picker, I want to see a clear picking list sorted by shelf location, so that I can move through the warehouse in one efficient route without backtracking.
- As a warehouse picker, I want each item on the picking list to show its aisle and shelf location, so that I do not have to leave the app to find where a product is stored.
- As a warehouse picker, I want to see live stock levels for each item inline, so that I know immediately whether a product is available before walking to its location.
- As a warehouse picker, I want to mark an item as picked, substituted, or out of stock in a single tap, so that I can keep moving without interrupting my workflow.
- As a warehouse picker, I want completed orders to be submitted automatically once all items are actioned, so that I do not have to perform a separate submission step at the end of each order.

**Acceptance criteria:**
- [ ] Picking list is sorted by warehouse location on load
- [ ] Each item displays aisle/shelf location and current stock count inline
- [ ] Picker can mark each item as picked, substituted, or out of stock in one tap
- [ ] Substitution flow allows selection of an alternative from available stock
- [ ] Order is submitted automatically once all items are actioned

---

## Emma — Management Portal

**User Stories:**

- As a marketing manager, I want to see today's top-selling products by category on the dashboard home screen, so that I can immediately identify what is performing well without navigating through reports.
- As a marketing manager, I want to filter sales data by product, category, and date range, so that I can analyse specific segments of the business relevant to a promotion I am planning.
- As a marketing manager, I want sales trends displayed as charts rather than raw tables, so that I can quickly interpret performance without manual calculation.
- As a marketing manager, I want to export a sales report as a CSV or PDF in one click, so that I can share insights with stakeholders in a format they can open without specialist tools.
- As a marketing manager, I want the dashboard data to be no more than one hour old, so that I can trust the information I am acting on is current.

**Acceptance criteria:**
- [ ] Dashboard shows today's best-selling products on load
- [ ] Data can be filtered by product, category, and date range
- [ ] Trends are displayed as line or bar charts — not raw data tables
- [ ] Reports can be exported as CSV or PDF in one click

---

## Nami — A busy single mother

**User Stories:**

- As a busy parent, I want to quickly access my previously ordered items on the home screen, so that I can reorder essentials without searching.
- As a busy parent, I want search results to prioritise relevant and frequently purchased items, so that I can find what I need with minimal effort.
- As a busy parent, I want to see stock availability and clear substitution options before adding items to my basket, so that I can avoid issues later in checkout.
- As a busy parent, I want to choose clear and flexible delivery time slots, so that I can ensure someone is available to receive the order.
- As a busy parent, I want to complete checkout quickly on my mobile with no hidden costs, so that I can place orders efficiently while multitasking.

**Acceptance criteria :**
- [ ] Previously ordered items are visible and accessible from the home screen within 1 tap
- [ ] Search results prioritise frequently purchased and relevant items within the top results
- [ ] Stock availability and substitution options are clearly displayed before adding to basket
- [ ] Delivery time slots are shown upfront with clear availability and constraints
- [ ] Checkout completes in 3 steps or fewer with no additional costs introduced at the final stage

---

## Jojo — A delivery driver

**User Stories:**

- As a delivery driver, I want to view my delivery schedule and assigned orders in one place, so that I can understand my workload and plan my day efficiently.
- As a delivery driver, I want optimised navigation routes for all deliveries, so that I can reach customer locations quickly and reduce travel time.
- As a delivery driver, I want to see accurate customer locations and instructions, so that I can find addresses بسهولة and avoid delays.
- As a delivery driver, I want to update delivery status in just a few taps, so that I can keep the system updated without slowing down my workflow.
- As a delivery driver, I want the app to function even with poor network connectivity, so that I can continue deliveries without interruptions.
- As a delivery driver, I want clear guidance when a delivery fails (e.g., customer not at home), so that I know the correct next steps without confusion.

**Acceptance criteria:**
- [ ] Delivery schedule and all assigned orders are visible in a single dashboard
- [ ] Routes are automatically optimised and update dynamically based on traffic or changes
- [ ] Customer address includes map integration and clear delivery instructions
- [ ] Delivery status can be updated in 1–2 taps
- [ ] App supports offline mode or auto-sync when connection is restored
- [ ] Navigation loads within 2 seconds and updates smoothly during transit

## User Story Prioritisation

| User Story | Persona | Priority | Sprint | Reason |
|---|---|---|---|---|
| Customer can browse and search products | Dave | Must Have | 1 | Core functionality — nothing else works without a product catalogue |
| Customer can add items to basket | Dave | Must Have | 1 | Required before any order can be placed |
| Customer can complete checkout and place order | Dave | Must Have | 1 | Primary customer journey — highest business value |
| Warehouse picker can view picking list | Sarah | Must Have | 2 | Core staff functionality needed once orders exist |
| Warehouse picker can mark items as picked/substituted/out of stock | Sarah | Must Have | 2 | Without this, orders cannot be fulfilled |
| Manager can view sales dashboard | Emma | Should Have | 2 | Important for management portal but not blocking customer flow |
| Customer can select delivery slot | Dave | Should Have | 2 | Enhances checkout but basic order placement comes first |
| Manager can filter sales data by category and date | Emma | Should Have | 3 | Builds on dashboard — useful but not core |
| Manager can export sales report as CSV | Emma | Could Have | 3 | Adds value but system works without it |
| Auth guards preventing cross-portal access | All | Should Have | 3 | Security feature — added once core portals were functional |

### How priorities evolved

Initially all features were treated with equal weight, which caused the team to spread effort too thinly in Sprint 1. After feedback from the product owner in Meeting 4 — where he told us we were behind and that main features needed to be complete before Easter — we formally prioritised Must Have stories for Sprint 2 and deferred Should Have and Could Have features to Sprint 3. This is reflected in our meeting notes and the weekly planning log in Design And Planning.