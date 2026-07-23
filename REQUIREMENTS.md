# Requirements: E-Commerce Storefront

This is the main requirements document for the project. Use it when you write your CLAUDE.md, your component plan, and your component specs, and hand it to Claude when you plan the build. It covers what needs to be built. Your CLAUDE.md covers how you want to work.

---

## 1. Product overview

This is a small e-commerce storefront. People should be able to browse featured products on the home page, look through a product listing filtered by category, open product details, and manage a cart. All product data comes from the DummyJSON API. Each developer builds their own version in their own repository and deploys it to their own Vercel URL.

User journey (MVP): Home -> Product Listing -> Product Detail -> Cart

Training scope: Home and Product Listing are built during the training week. Product Detail and Cart are optional follow-up work. They are included here so the full journey can be planned from the start.

## 2. Technical requirements

| Layer | Choice | Constraint notes |
|---|---|---|
| Front end | React + Vite | Use JavaScript, not TypeScript |
| State management | Zustand | Use Zustand, not Redux, and name it clearly |
| Components and styling | Ply CSS | No other UI libraries |
| Data source | DummyJSON API | This is the only product data source; no custom product database |
| Database | Firestore | Only for cart persistence if you reach the Cart phase |
| Auth | Firebase Auth | Stretch only; skip it unless you have already covered it |
| Deployment | Vercel | Auto-deploy from GitHub; production tracks main |

## 3. Functional requirements

### FR-1: Home screen (training week)

- FR-1.1 - The home page is the entry point for the app.
- FR-1.2 - The page shows featured products from DummyJSON.
- FR-1.3 - The page includes navigation to the product listing.
- FR-1.4 - Featured products link to their detail pages.

### FR-2: Product listing (training week)

- FR-2.1 - The page shows a browsable catalog from DummyJSON.
- FR-2.2 - The catalog can be filtered by product category using DummyJSON's built-in categories.
- FR-2.3 - Product cards show at least an image, a name, and a price.
- FR-2.4 - Selecting a product takes the user to its detail page.
- FR-2.5 - The page shows a loading state while data is fetched and a friendly error state if the fetch fails.

### FR-3: Product detail (beyond the training week)

- FR-3.1 - The detail page shows the image or images, name, description, price, and category.
- FR-3.2 - The page includes an Add to Cart action.
- FR-3.3 - Adding an item again increases the quantity instead of creating duplicate line items.
- FR-3.4 - The user sees some confirmation when an item is added, either with a toast or a cart badge update.

### FR-4: Cart (beyond the training week)

- FR-4.1 - The cart shows each item with its name, image, unit price, quantity, and line subtotal.
- FR-4.2 - Quantity can be increased or decreased for each item.
- FR-4.3 - Items can be removed.
- FR-4.4 - The running total updates right away when anything changes.
- FR-4.5 - The cart persists across refreshes and sessions through Firestore.
- FR-4.6 - The empty-cart state includes a way back to the catalog.

### FR-5: Navigation and global UI

- FR-5.1 - The app has persistent global navigation across all screens.
- FR-5.2 - The cart indicator shows the current item count once Cart exists.
- FR-5.3 - Client state is managed with Zustand.
- FR-5.4 - The UI uses Ply CSS for consistent styling.

### FR-6: Data and integration

- FR-6.1 - All product data comes from DummyJSON; there is no custom product database.
- FR-6.2 - API failures are handled gracefully so users do not see unhandled rejections.

### FR-7: Deployment

- FR-7.1 - The repository is connected to Vercel through GitHub integration.
- FR-7.2 - Pull requests generate preview deploys.
- FR-7.3 - The main branch auto-deploys to a public production URL.

## 4. Workflow requirements

These rules cover how development happens and belong in every CLAUDE.md.

- WR-1 - A CLAUDE.md exists at the repo root before any code is generated.
- WR-2 - No code is generated before a written plan and, for each component, a written spec.
- WR-3 - Plan mode is used for every component. The developer reviews and either approves or revises the agent's proposed approach before any code is written.
- WR-4 - Agents get one component's requirements at a time, not the full design.
- WR-5 - Agent work happens on branches in worktrees, never directly on main. Changes reach main only through a pull request.
- WR-6 - The developer reads all agent-generated code before committing. Code the developer cannot explain does not ship.
- WR-7 - An AI review log entry is written for each component.

## 5. Out of scope

This project does not include search, checkout and payment even in a mocked form, user accounts or order history beyond the Firebase Auth stretch, admin or inventory management, or any custom product database.

## 6. Reference: DummyJSON categories

Product data uses DummyJSON's built-in categories, including smartphones, laptops, fragrances, skincare, groceries, home-decoration, furniture, tops, womens-dresses, womens-shoes, mens-shirts, mens-shoes, mens-watches, womens-watches, womens-bags, womens-jewellery, sunglasses, automotive, motorcycle, and lighting.

Your store's theme, including its name, look, personality, and which categories you feature, is up to you. The data underneath is always DummyJSON's.