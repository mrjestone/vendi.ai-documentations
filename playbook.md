This document is the single source of truth for the *implementation* of Vendi. It is designed for our two-person development team. The goal is to follow these instructions precisely to ensure consistency, quality, and seamless integration, enabling us to meet our aggressive 5-week timeline.

---

### **Project Playbook: Vendi MVP**

**Version:** 1.0

**Core Principles:**
*   **The API Contract is Law:** All frontend-backend communication must adhere strictly to the `api-contract.md` document.
*   **AI-Assisted Development:** Leverage AI coding assistants at every step to accelerate development.
*   **Test As You Go:** Each task includes a "Verification" section. Do not move on to the next task until the current one is verified.
*   **Commit Frequently:** After each successfully verified task, commit your code with a clear, conventional commit message (e.g., `feat(auth): implement provider login api`).

---

### **Part 1: The Foundation (Setup & Standards)**

**Objective:** To establish a consistent and functional development environment for the entire project. These tasks are mandatory and must be completed before any feature work begins.

**List of Foundational Tasks:**
*   **[GENERAL] F-01:** GitHub Repository & Project Structure Setup
*   **[GENERAL] F-02:** Next.js Project Initialization with Shadcn UI
*   **[DATABASE] F-03:** MongoDB Atlas Setup
*   **[GENERAL] F-04:** Environment Variable Configuration

---

### **Task ID: [GENERAL] F-01**
**Title:** GitHub Repository & Project Structure Setup
*(Same as previously discussed, but crucial for starting)*

### **Task ID: [GENERAL] F-02**
**Title:** Next.js Project Initialization with Shadcn UI
*(Same as previously discussed, but crucial for starting)*

### **Task ID: [DATABASE] F-03**
**Title:** MongoDB Atlas Setup
**Objective:** To create and configure a cloud-hosted MongoDB database that our application will connect to.
**Instructions:**
1.  Sign up for a free MongoDB Atlas account.
2.  Create a new project.
3.  Build a new Database, selecting the free `M0` cluster. Choose a cloud provider and region geographically close to your user base.
4.  Create a database user with a secure password. Go to `Database Access` and add a new user.
5.  Configure network access. Go to `Network Access` and add an IP address. For development, add `0.0.0.0/0` (allows access from anywhere). **For production, this should be restricted.**
6.  Go back to your database cluster view, click "Connect", choose "Drivers", and copy the **Connection String**. You will need this for the next step.

### **Task ID: [GENERAL] F-04**
**Title:** Environment Variable Configuration
**Objective:** To securely manage all secrets and configuration variables.
**Instructions:**
1.  In the root of your `vendi-platform` project, create a file named `.env.local`.
2.  Add the following variables to this file, replacing the placeholder values:
    ```
    # Database
    MONGO_URI=<YOUR_MONGODB_ATLAS_CONNECTION_STRING>

    # NextAuth
    # Generate a secret: openssl rand -base64 32
    NEXTAUTH_SECRET=<YOUR_GENERATED_SECRET>
    NEXTAUTH_URL=http://localhost:3000

    # Cloudinary
    CLOUDINARY_CLOUD_NAME=<YOUR_CLOUDINARY_CLOUD_NAME>
    CLOUDINARY_API_KEY=<YOUR_CLOUDINARY_API_KEY>
    CLOUDINARY_API_SECRET=<YOUR_CLOUDINARY_API_SECRET>

    # ClickPesa
    CLICKPESA_API_KEY=<YOUR_CLICKPESA_API_KEY>
    CLICKPESA_API_SECRET=<YOUR_CLICKPESA_API_SECRET>

    # Gemini AI
    GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>

    # Other Services (Add as needed)
    WHATSAPP_API_TOKEN=<YOUR_WHATSAPP_TOKEN>
    ```
3.  **Crucially:** Add `.env.local` to your `.gitignore` file to ensure you never commit secrets to version control.

---

### **Part 2: Milestones & Sprints**

### **Milestone 1 / Week 1: Foundation & Authentication**

**Objective:** To build a working API with a database and implement the core Provider authentication system.

**List of Tasks:**
*   **[BACKEND] BE-01:** Define Core Mongoose Schemas
*   **[BACKEND] BE-02:** Implement NextAuth Configuration
*   **[BACKEND] BE-03:** Implement Provider Registration API
*   **[FRONTEND] FE-01:** Create Global AuthContext
*   **[FRONTEND] FE-02:** Build the Registration & Login Page UI
*   **[FRONTEND] FE-03:** Implement Frontend Authentication Logic
*   **[FRONTEND] FE-04:** Implement Protected Routes
*   **[TESTING] M1-T1:** Milestone 1 Feature Test

---

### **Task ID: [BACKEND] BE-01**
**Title:** Define Core Mongoose Schemas
**Objective:** To define the data structures for `Provider` and `Listing` in Mongoose, which will create the collections in our MongoDB database.
**Instructions:**
1.  Create a `lib/models` directory in the root of your project.
2.  Create `Provider.js` and `Listing.js` inside this directory.
3.  Add the schema definitions.
    *   **`Provider.js`**:
        ```javascript
        import mongoose from 'mongoose';
        // ... (schema definition for Provider with businessName, email, password, plan, etc.)
        ```
    *   **`Listing.js`**:
        ```javascript
        import mongoose from 'mongoose';
        // ... (schema definition for Listing, including listingType, and all product/service fields)
        ```
**Verification (Task-Level Testing):**
*   The code compiles without errors. The defined schemas accurately reflect the fields specified in the API contract.

### **Task ID: [BACKEND] BE-02**
**Title:** Implement NextAuth Configuration
**Objective:** To set up the core NextAuth API route to handle session management and credential-based login.
**Instructions:**
1.  Install NextAuth: `npm install next-auth`.
2.  Create the file `app/api/auth/[...nextauth]/route.js`.
3.  Configure NextAuth with a `CredentialsProvider` for email/password login.
4.  In the `authorize` function of the provider, you will:
    *   Find the provider in the database by email.
    *   Use `bcrypt` to compare the provided password with the stored hash.
    *   If successful, return the user object.
5.  Configure the `jwt` and `session` callbacks to include the provider's `id` and `plan` in the session token.
**Verification (Task-Level Testing):**
*   The application runs without NextAuth configuration errors.

### **Task ID: [BACKEND] BE-03**
**Title:** Implement Provider Registration API
**Objective:** To create a public API endpoint for new providers to register.
**Instructions:**
1.  Create the file `app/api/v1/auth/register/route.js`.
2.  In the `POST` handler, read the `businessName`, `email`, and `password` from the request body.
3.  Check if a provider with the email already exists in the database. If so, return a `409 Conflict`.
4.  Use `bcrypt` to hash the password before saving.
5.  Create a new `Provider` document in MongoDB.
6.  Return a `201 Created` response with the new provider's data (excluding the password).
**Verification (Task-Level Testing):**
1.  **Test successful registration:**
    ```bash
    curl -X POST http://localhost:3000/api/v1/auth/register \
    -H "Content-Type: application/json" \
    -d '{"businessName": "Test Biz", "email": "test@example.com", "password": "password123"}'
    ```
    *   **Expected:** `21 Created` with the new provider's JSON object.
2.  **Test duplicate registration:** Run the same command again.
    *   **Expected:** `409 Conflict` with an error message.

*(...The playbook would continue in this detailed, task-by-task format for every feature...)*

### **Task ID: [FRONTEND] FE-04**
**Title:** Implement Protected Routes
**Objective:** To create a component that guards routes from unauthenticated access.
**Instructions:**
1.  Create a component `components/auth/ProtectedRoute.js`.
2.  Inside, use the `useSession` hook from `next-auth/react`.
3.  If `status === 'loading'`, render a loading spinner.
4.  If `status === 'unauthenticated'`, use the `useRouter` hook to redirect to `/login`.
5.  If `status === 'authenticated'`, render the `{children}` prop.
**Verification (Task-Level Testing):**
1.  Create a temporary test page at `app/dashboard/page.js` and wrap its content with `<ProtectedRoute>`.
2.  Log out and try to access `/dashboard`. You should be redirected to `/login`.
3.  Log in. You should be able to access `/dashboard`.

---

### **[TESTING] M1-T1: Milestone 1 Feature Test (Authentication)**

**Objective:** To perform an end-to-end test of the entire authentication flow.

**Test Cases:**
1.  **Full Registration & Login Flow:**
    *   [ ] Go to the `/register` page.
    *   [ ] Fill out the form and submit. **Expected:** Redirected to `/login` with a success message.
    *   [ ] Log in with the new credentials. **Expected:** Redirected to the Provider dashboard (`/dashboard`).
2.  **Protected Route Access:**
    *   [ ] While logged out, attempt to access `/dashboard` directly. **Expected:** Redirected to `/login`.
    *   [ ] Log in. Refresh the `/dashboard` page. **Expected:** Remain on the dashboard.
3.  **Invalid Input:**
    *   [ ] Attempt to register with an existing email. **Expected:** A clear error message is shown on the registration page.
    *   [ ] Attempt to log in with an incorrect password. **Expected:** A clear error message is shown on the login page.

---




Of course. Let's proceed with the playbook for Milestone 2.

---

### **Milestone 2 / Week 2: The Provider Experience**

**Objective:** To build the core PWA interface that allows a Provider to log in, manage their offerings (both products and services), and configure their payment options.

**List of Tasks:**
*   **[PWA] FE-05:** Configure Next-PWA
*   **[FRONTEND] FE-06:** Build the Provider Dashboard Layout
*   **[BACKEND] BE-04:** Implement Cloudinary Image Upload API
*   **[BACKEND] BE-05:** Implement Listing Management API (CRUD)
*   **[FRONTEND] FE-07:** Build the Listing Management Page UI
*   **[FRONTEND] FE-08:** Implement Listing Management Logic
*   **[TESTING] M2-T1:** Milestone 2 Feature Test

---

### **Task ID: [PWA] FE-05**
**Title:** Configure Next-PWA
**Objective:** To integrate the `next-pwa` package to enable core Progressive Web App features like service worker generation, a web manifest, and offline capabilities.
**Instructions:**
1.  Install the package: `npm install @ducanh2912/next-pwa`.
2.  In the root of your project, create `next.config.mjs`.
3.  Configure the `next.config.mjs` file to wrap the Next.js config with the PWA plugin. Define the `dest` (destination) as `public` and set `register` to `true`.
    ```javascript
    import withPWA from '@ducanh2912/next-pwa';
    const pwa = withPWA({ dest: 'public', register: true });
    export default pwa({ /* your next.js config */ });
    ```
4.  Create a `public/manifest.json` file to define your app's name, icons, and theme colors.
5.  In your root `app/layout.js`, add the manifest link and theme color meta tags to the `<head>` section.
**Verification (Task-Level Testing):**
*   Build the production version of the app: `npm run build`.
*   Start the production server: `npm start`.
*   Open Chrome DevTools -> Application tab.
*   Under "Manifest," you should see your app's details.
*   Under "Service Workers," you should see an active service worker for your domain.
*   You should see an "Install" icon in the browser's address bar.

---

### **Task ID: [FRONTEND] FE-06**
**Title:** Build the Provider Dashboard Layout
**Objective:** To create a reusable layout for the provider's authenticated section, including a sidebar for navigation.
**Instructions:**
1.  Create a route group folder `app/(provider)`.
2.  Move your existing `app/dashboard` folder inside `app/(provider)`.
3.  Create a `layout.js` file inside `app/(provider)`.
4.  This layout will be wrapped in the `<ProtectedRoute>` component.
5.  Build a sidebar using Shadcn UI components with links to "Dashboard," "Listings," and "Settings."
6.  The layout should have a main content area where the page `{children}` will be rendered.
**Verification (Task-Level Testing):**
*   Log in as a Provider. You should be redirected to the dashboard.
*   The dashboard page content should now appear within the new layout, with the sidebar visible.
*   The links in the sidebar should point to the correct (though not yet created) pages.

---

### **Task ID: [BACKEND] BE-04**
**Title:** Implement Cloudinary Image Upload API
**Objective:** To create a secure API endpoint that allows an authenticated provider to get a signature for direct image uploads to Cloudinary.
**Context:** For security and performance, we will not handle file uploads on our server. The frontend will ask our backend for a "signed token." The backend will use the Cloudinary secret key to generate this token and send it back. The frontend can then upload a file *directly* to Cloudinary using this one-time token.
**Instructions:**
1.  Install the Cloudinary Node.js SDK: `npm install cloudinary`.
2.  Create a new API route at `app/api/v1/uploads/sign/route.js`.
3.  This endpoint must be protected using NextAuth session checks.
4.  In the `POST` handler, use the `cloudinary.utils.api_sign_request` method to generate a signature based on the upload parameters (e.g., a folder name for the provider).
5.  Return the signature and timestamp to the frontend.
**Verification (Task-Level Testing):**
1.  Log in as a provider and get the JWT.
2.  Use the token to make a POST request to the new endpoint.
    ```bash
    curl -X POST http://localhost:3000/api/v1/uploads/sign \
    -H "Authorization: Bearer <YOUR_PROVIDER_JWT>" \
    -H "Content-Type: application/json" \
    -d '{}' 
    ```
    *   **Expected:** `200 OK` with a JSON response containing a `signature`, `timestamp`, and your Cloudinary `apiKey`.

---

### **Task ID: [BACKEND] BE-05**
**Title:** Implement Listing Management API (CRUD)
**Objective:** To build the secure API endpoints for creating, reading, updating, and deleting listings.
**Instructions:**
1.  Create the API route directory `app/api/v1/listings/[listingId]/route.js` and `app/api/v1/listings/route.js`.
2.  Implement the `POST` handler in `listings/route.js` to create a new listing. It must associate the listing with the `providerId` from the authenticated session.
3.  Implement the `GET` handler in `listings/route.js` to fetch all listings belonging to the authenticated provider.
4.  In `[listingId]/route.js`, implement `GET`, `PUT`, and `DELETE` handlers. For each, you must first fetch the listing and verify that its `providerId` matches the ID from the session to prevent a provider from editing another's listings.
**Verification (Task-Level Testing):**
*   Perform a full CRUD cycle using cURL commands, an authenticated provider JWT, and valid JSON payloads as defined in the API Contract.
*   **Test Authorization:** Attempt to `GET` or `DELETE` a listing using a JWT from a *different* provider. **Expected:** `403 Forbidden` or `404 Not Found`.

---

*(The playbook would continue with the frontend tasks FE-07 and FE-08, which would detail building the UI and then wiring it up to these new backend endpoints.)*

---

### **[TESTING] M2-T1: Milestone 2 Feature Test (Provider Experience)**

**Objective:** To conduct an end-to-end test of the entire provider workflow, from login to managing their business offerings.

**Prerequisites:**
*   A clean database.
*   Two separate Provider accounts registered.

**Test Cases:**
1.  **Full Listing CRUD Flow (Product):**
    *   [ ] Log in as Provider A.
    *   [ ] Navigate to the "Listings" page. **Expected:** The page should show an empty state.
    *   [ ] Click "Add Listing" and select "Product."
    *   [ ] Fill out the form, including an image upload. **Expected:** The image should upload to Cloudinary, and upon saving, the new product appears in the list.
    *   [ ] Click "Edit" on the new product. **Expected:** The form opens with the product's data pre-filled.
    *   [ ] Update the price and save. **Expected:** The list updates with the new price.
    *   [ ] Click "Delete" and confirm. **Expected:** The product is removed from the list.
2.  **Full Listing CRUD Flow (Service):**
    *   [ ] Repeat the entire CRUD flow above, but this time for a "Service" listing.
3.  **Data Isolation Test:**
    *   [ ] Log in as Provider A and create a listing.
    *   [ ] Log out and log in as **Provider B**.
    *   [ ] Navigate to the "Listings" page. **Expected:** The listing created by Provider A should **not** be visible.
4.  **PWA Functionality:**
    *   [ ] On a mobile device (or using Chrome DevTools), access the provider dashboard.
    *   [ ] An "Install to Home Screen" prompt should appear.
    *   [ ] Install the PWA. **Expected:** An app icon for Vendi appears on the home screen.
    *   [ ] Launch the app from the icon. **Expected:** It opens in a chromeless, app-like window.


    Of course. Here is the detailed playbook for Milestone 3.

---

### **Milestone 3 / Week 3: The Customer Experience & AI Engine**

**Objective:** To build the customer-facing chat interface and the core AI engine that allows customers to discover provider listings through natural language.

**List of Tasks:**
*   **[FRONTEND] FE-09:** Build the Vendi.ai Web Chatbot UI
*   **[AI] BE-06:** Implement the Core AI Engine & `findListing` Tool
*   **[AI] BE-07:** Implement the Foundational RAG System
*   **[TESTING] M3-T1:** Milestone 3 Feature Test

---

### **Task ID: [FRONTEND] FE-09**
**Title:** Build the Vendi.ai Web Chatbot UI
**Objective:** To create a clean, intuitive, and mobile-friendly chat interface for the Vendi.ai homepage.
**Instructions:**
1.  In `app/page.js`, build the main landing page. This will serve as the container for the chat widget.
2.  Create a new component `components/chat/ChatWidget.js`.
3.  The `ChatWidget` will manage the state of the conversation, including the list of messages (from user and bot) and the current input text.
4.  Use Shadcn UI components (`Input`, `Button`, `ScrollArea`, `Avatar`) to style the chat interface.
5.  When a user sends a message, the component will add the user's message to the message list and show a "Vendi is typing..." indicator. It will then call a function to send the message to the backend.
6.  When a response is received from the backend, the "typing" indicator will be replaced with the bot's message.
**Verification (Task-Level Testing):**
*   The Vendi.ai homepage (`/`) renders the chat widget correctly on both desktop and mobile.
*   Typing a message and hitting send adds the message to the chat history and clears the input field.
*   The component correctly displays messages from both `user` and `bot` roles, styled differently for clarity.

---

### **Task ID: [AI] BE-06 (Revised)**
**Title:** Implement the Context-Aware AI Engine & `findListing` Tool
**Objective:** To create the central AI API endpoint that can operate in two modes: "Marketplace Mode" and "Provider Mode," understanding its context to search either all listings or a specific provider's listings.
**Instructions:**
1.  ... (Install SDKs as before) ...
2.  Create the API route at `app/api/v1/marketplace/chat/route.js`.
3.  **[Revised]** The `POST` handler will now accept an optional `providerId` in the request body, as defined in the updated API Contract.
4.  Configure the Gemini model with Function Calling for the `findListing` tool.
5.  ... (Send message to Gemini as before) ...
6.  When you receive a function call request for `findListing`:
    *   Parse the arguments from the AI.
    *   **[Revised]** Check if a `providerId` was included in the initial request.
        *   **If `providerId` is present (Provider Mode):** Your MongoDB query must be modified to search *only* within that provider's listings. The query will look like: `db.listings.find({ providerId: providerId, ...searchFilters })`.
        *   **If `providerId` is null (Marketplace Mode):** Your query will search across all listings: `db.listings.find({ ...searchFilters })`.
7.  ... (Send results back to Gemini and stream the final response as before) ...

**Verification (Revised Task-Level Testing):**
*   **Test Marketplace Mode:** Run a cURL command without a `providerId`.
    ```bash
    curl -X POST http://localhost:3000/api/v1/marketplace/chat \
    -H "Content-Type: application/json" \
    -d '{"message": "show me all handbags"}'
    ```
    *   **Expected:** It should return handbags from multiple providers if they exist.
*   **Test Provider Mode:**
    ```bash
    curl -X POST http://localhost:3000/api/v1/marketplace/chat \
    -H "Content-Type: application/json" \
    -d '{"message": "show me all handbags", "providerId": "PROVIDER_A_ID"}'
    ```
    *   **Expected:** It should **only** return handbags from Provider A, even if Provider B also sells them.

---

### **Task ID: [AI] BE-07**
**Title:** Implement the Foundational RAG System
**Objective:** To enhance the AI's accuracy by providing it with real-time, local context.
**Instructions:**
1.  Create a simple JSON file or a new MongoDB collection to act as our "knowledge base."
2.  Populate it with key Tanzanian terms and their definitions (e.g., `{"term": "bodaboda", "definition": "A motorcycle taxi common in Tanzania."}`, `{"term": "Kariakoo", "definition": "A large, busy market in Dar es Salaam known for..."}`).
3.  Modify the `chat` API endpoint from the previous task.
4.  Before sending the user's message to Gemini, perform a quick keyword search of your knowledge base against the user's text.
5.  If any keywords are found, prepend them to the system prompt you send to Gemini.
    *   **Example prompt:** `"System: You are a helpful assistant for Vendi in Tanzania. Use the following context to help you understand the user's request. Context: 'bodaboda' is a motorcycle taxi. User: I need a bodaboda to take me to Kariakoo."`
**Verification (Task-Level Testing):**
*   **Test a query with a local term:**
    ```bash
    curl -X POST http://localhost:3000/api/v1/marketplace/chat \
    -H "Content-Type: application/json" \
    -d '{"message": "how much for a bodaboda ride to kariakoo"}'
    ```
    *   **Expected:** The AI's response should be more contextually aware, possibly acknowledging that it's a motorcycle taxi ride to a specific market, demonstrating that it used the augmented context.

---


### **[TESTING] M3-T1: Milestone 3 Feature Test (Customer Discovery - Revised)**

**Objective:** To conduct an end-to-end test of the customer's discovery journey in both modes.

**Prerequisites:**
*   Provider A has a "Plumbing" service and a "Wrench" product.
*   Provider B has a "Legal Consultation" service and a "Wrench" product.

**Test Cases:**
1.  **Marketplace Mode Discovery:**
    *   [ ] Go to `http://localhost:3000` (the main Vendi.ai chat).
    *   [ ] Type: `"show me all services"`. **Expected:** Bot returns both "Plumbing" and "Legal Consultation".
    *   [ ] Type: `"I need a wrench"`. **Expected:** Bot returns the "Wrench" product from both Provider A and Provider B.
2.  **Provider Mode Discovery:**
    *   [ ] Create a test page that simulates a direct link to Provider A's bot. This page's chat widget will **always include `providerId: "PROVIDER_A_ID"`** in its calls to the chat API.
    *   [ ] On this test page, type: `"show me everything you offer"`. **Expected:** Bot returns only "Plumbing" and the "Wrench" from Provider A. It should **not** show "Legal Consultation".
    *   [ ] Type: `"do you offer legal services?"`. **Expected:** Bot correctly responds "No" or "I couldn't find that service."

Excellent. Let's proceed with the detailed playbook for the penultimate week.

---

### **Milestone 4 / Week 4: The Transaction Loop & Monetization**

**Objective:** To close the core business loop by allowing customers to initiate transactions, notifying providers instantly, and implementing the full payment and subscription lifecycle for the Vendi platform itself.

**List of Tasks:**
*   **[BACKEND] BE-08:** Implement the Inquiry & Notification System
*   **[FRONTEND] FE-10:** Implement the Provider Inquiry Hub UI & Logic
*   **[BACKEND] BE-09:** Integrate ClickPesa for Payments & Subscriptions
*   **[FRONTEND] FE-11:** Implement Frontend Payment & Subscription Flows
*   **[TESTING] M4-T1:** Milestone 4 Feature Test

---

### **Task ID: [BACKEND] BE-08**
**Title:** Implement the Inquiry & Notification System
**Objective:** To create the API for initiating an inquiry and to set up the backend for sending PWA push notifications to providers.
**Instructions:**
1.  **Create Inquiry Schema:** In `lib/models`, create `Inquiry.js`. The schema should include references (`ObjectId`) to `listingId` and `providerId`, a `customerInfo` object, a `status` field (defaulting to `'PENDING'`), and timestamps.
2.  **Create Inquiry API:** In `app/api/v1/inquiries/route.js`, create the `POST` handler as per the API contract. When a new inquiry is created, associate it with the correct provider based on the `listingId`.
3.  **Set up Push Notifications:**
    *   Install the `web-push` package: `npm install web-push`.
    *   Add `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY` to your `.env.local` file. You can generate these once using the `web-push` CLI.
    *   Add a new field to your `Provider` schema to store the `pushSubscription` object.
    *   Create a new API route `app/api/v1/notifications/subscribe/route.js`. This protected `POST` endpoint will receive the `pushSubscription` object from the PWA and save it to the authenticated provider's record.
4.  **Trigger Notifications:** In the `POST /inquiries` endpoint, after successfully saving a new inquiry, retrieve the associated provider's saved `pushSubscription`. If it exists, use `webpush.sendNotification()` to send a payload (e.g., `{ title: 'New Vendi Inquiry!', body: 'A customer is interested in your listing...' }`).
**Verification (Task-Level Testing):**
*   **Test Inquiry Creation:**
    ```bash
    curl -X POST http://localhost:3000/api/v1/inquiries \
    -H "Content-Type: application/json" \
    -d '{"listingId": "SOME_LISTING_ID", "customerInfo": {"channel": "WEB", "channelId": "session123"}}'
    ```
    *   **Expected:** `201 Created` with the new inquiry object. A document should exist in the `inquiries` collection.
*   **Push Subscription:** We will verify the notification part in the corresponding frontend task (`FE-10`).

---

### **Task ID: [FRONTEND] FE-10**
**Title:** Implement the Provider Inquiry Hub UI & Logic
**Objective:** To build the "Inquiry Hub" in the Provider PWA where they can see incoming customer requests and to enable push notifications.
**Instructions:**
1.  Create a new page at `app/(provider)/inquiries/page.js`. Add a link to it in the provider layout sidebar.
2.  The page will fetch data from `GET /api/v1/inquiries` and display the inquiries in a list or table, showing listing name, customer info, and status.
3.  **Implement Push Subscription Logic:**
    *   Create a utility function `lib/push-notifications.js`.
    *   This function will check for `Notification.permission`, request it if necessary, and use `serviceWorkerRegistration.pushManager.subscribe()` to get the subscription object.
    *   In your main provider layout (`app/(provider)/layout.js`), use a `useEffect` hook to call this utility function.
    *   When the subscription object is retrieved, send it to your backend `POST /api/v1/notifications/subscribe` endpoint to be saved. This should only run once.
**Verification (Task-Level Testing):**
*   Log in as a provider. Navigate to the "Inquiries" page. **Expected:** The page lists all inquiries created in the previous task's test.
*   **Test Push Notification:** The first time a provider logs in on a new device/browser, a permission prompt for notifications should appear. After accepting, there should be no errors in the console. Trigger a new inquiry via cURL. **Expected:** The provider's device should receive a system push notification.

---

### **Task ID: [BACKEND] BE-09**
**Title:** Integrate ClickPesa for Payments & Subscriptions
**Objective:** To build the backend logic for both customer-to-provider payments and provider-to-Vendi subscriptions.
**Instructions:**
1.  **Implement Subscription Initiation:** Create the `POST /api/v1/billing/upgrade-pro` endpoint. This will call the ClickPesa API (using your API key from `.env.local`) to generate a payment link for the Vendi Pro subscription fee. Pass the `providerId` and `planType` in a `customReference` field. Return the `paymentRedirectUrl` from ClickPesa's response.
2.  **Implement Webhook Handler:** Create the `POST /api/v1/billing/webhook/clickpesa` endpoint. This is a public route.
3.  **Secure the Webhook:** The handler *must* first verify the signature of the incoming request from ClickPesa to ensure it's authentic. This process will be detailed in their documentation.
4.  **Implement Webhook Logic:**
    *   Parse the webhook payload. Identify if it's a `subscription` or `listing` payment based on the `customReference`.
    *   If `subscription`: Update the corresponding `Provider` document in the database, setting their `plan` to `'PRO'` and calculating the `subscriptionEndDate`.
    *   If `listing` payment (for future use): Update the corresponding `Inquiry` status to `'PAID'`.
5.  Return a `200 OK` response to acknowledge receipt.
**Verification (Task-Level Testing):**
*   **Test Subscription Initiation (cURL):**
    ```bash
    curl -X POST http://localhost:3000/api/v1/billing/upgrade-pro \
    -H "Authorization: Bearer <YOUR_PROVIDER_JWT>" \
    -H "Content-Type: application/json" \
    -d '{"planType": "MONTHLY"}'
    ```
    *   **Expected:** `200 OK` with a JSON object containing a `paymentRedirectUrl`.
*   **Test Webhook:** Use Postman or cURL to send a mock (but correctly structured and signed) webhook payload to your `/webhook/clickpesa` endpoint. **Expected:** The corresponding `Provider` document in the database should be updated to the "PRO" plan.

---

### **Task ID: [FRONTEND] FE-11**
**Title:** Implement Frontend Payment & Subscription Flows
**Objective:** To build the UI in the PWA that allows a provider to upgrade to the Pro plan.
**Instructions:**
1.  Create a new page at `app/(provider)/billing/page.js`. Add a link to it in the provider sidebar.
2.  On this page, display the provider's current plan (fetched from the session or a `GET /billing/status` endpoint).
3.  Display the features and benefits of the "Vendi Pro" plan.
4.  Include an "Upgrade to Pro" button.
5.  When clicked, this button will call the `POST /api/v1/billing/upgrade-pro` endpoint on the backend.
6.  Upon receiving the `paymentRedirectUrl` in the response, use `window.location.href` to redirect the provider to the ClickPesa checkout page to complete their payment.
**Verification (Task-Level Testing):**
*   Log in as a `STARTER` provider and navigate to the "Billing" page.
*   Click "Upgrade to Pro". **Expected:** You are redirected away from the Vendi PWA to the ClickPesa sandbox payment page.
*   After simulating a successful payment, manually check the database to confirm the webhook (from `BE-09`) worked and the provider's plan is now "PRO". Refreshing the PWA should ideally show the new "PRO" status.

---

### **[TESTING] M4-T1: Milestone 4 Feature Test (Transactions & Monetization)**

**Objective:** To test the full transaction and payment lifecycle from end-to-end.

**Test Cases:**
1.  **Full Inquiry and Notification Flow:**
    *   [ ] With the Provider PWA open on one device (e.g., your phone), use another device to go to the Vendi.ai website as a customer.
    *   [ ] Find one of the provider's listings and initiate an inquiry via the chat.
    *   **Expected:** The provider's device should receive a PWA push notification within seconds. The new inquiry should appear in real-time at the top of their Inquiry Hub in the PWA.
2.  **Full Subscription Payment Flow:**
    *   [ ] Register a brand new Provider. Their plan should be `STARTER`.
    *   [ ] Log in as this new provider and navigate to the "Billing" page.
    *   [ ] Initiate the "Upgrade to Pro" process. **Expected:** A successful redirect to ClickPesa.
    *   [ ] Simulate a successful payment in the ClickPesa sandbox.
    *   [ ] Wait a few moments for the webhook to be processed.
    *   [ ] Refresh the Billing page in the PWA. **Expected:** The page should now reflect that the provider is on the "PRO" plan. The user's session data should also reflect this change upon next login.





    