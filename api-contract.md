
This API Contract will be the definitive source of truth for all communication between the Vendi frontend (PWA, web chatbot) and the backend (Next.js API Routes). Adherence to this contract is critical for enabling parallel development and ensuring seamless integration.

---

### **API Contract: Vendi Platform**

**Version:** 1.0
**Base URL:** `/api/v1`

#### **General Principles:**

1.  **Format:** All request and response bodies will be in JSON format (`Content-Type: application/json`).
2.  **Casing:** All JSON properties will use `camelCase` (e.g., `businessName`).
3.  **Authentication:** All protected endpoints require a JWT Bearer token. Once a Provider logs in, every subsequent request must include an `Authorization` header with the value `Bearer <your_jwt_token>`.
4.  **IDs:** All system-generated unique identifiers (for Providers, Listings, etc.) will be MongoDB ObjectId strings.
5.  **HTTP Status Codes:**
    *   `200 OK`: For successful `GET` or `PUT` requests.
    *   `201 Created`: For successful `POST` requests that create a new resource.
    *   `204 No Content`: For successful `DELETE` requests.
    *   `400 Bad Request`: For client-side errors like missing required fields or invalid data formats.
    *   `401 Unauthorized`: If authentication is required but is missing or invalid.
    *   `403 Forbidden`: If the authenticated user does not have permission to perform the action.
    *   `404 Not Found`: If the requested resource does not exist.
    *   `409 Conflict`: If the request would create a resource that conflicts with an existing one (e.g., duplicate email).
6.  **Standard Error Response Structure:**
    ```json
    {
      "message": "A clear, developer-friendly error message."
    }
    ```

---

### **Module 1: Provider Authentication (`/auth`)**

This module handles the registration, login, and profile management for our clients ("Providers").

#### **1.1 Register a New Provider**

*   **Endpoint:** `POST /api/v1/auth/register`
*   **Access:** Public
*   **Purpose:** Creates a new Provider account. All new accounts default to the `STARTER` plan.

**Request Body:**
```json
{
  "businessName": "string (required, max 100 chars)",
  "email": "string (required, valid email format, unique)",
  "password": "string (required, min 8 chars)"
}
```

**Success Response (`201 Created`):**
Returns the created Provider's data, excluding the password.
```json
{
  "id": "60c72b2f9b1d8c001f8e4c6a",
  "businessName": "Pendeza Crafts",
  "email": "contact@pendeza.co.tz",
  "plan": "STARTER"
}
```

**Error Responses:**
*   `400 Bad Request`: If any required fields are missing, the password is too short, or the email format is invalid.
*   `409 Conflict`: If a Provider with the given `email` already exists.

---

#### **1.2 Authenticate a Provider (Login)**

*   **Endpoint:** `POST /api/v1/auth/login`
*   **Access:** Public
*   **Purpose:** Authenticates a Provider and returns a JWT for session management.

**Request Body:**```json
{
  "email": "string (required)",
  "password": "string (required)"
}```

**Success Response (`200 OK`):**
Returns the JWT and essential Provider data for the frontend to build its initial state. The frontend must store this token securely.
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2MGM3MmIyZjliMWQ4YzAwMWY4ZTRjNmEiLCJpYXQiOjE3NTU4MzkwMDALCJleHAiOjE3NTU5MjU0MDB9.SomeVeryLongTokenSignature",
  "provider": {
    "id": "60c72b2f9b1d8c001f8e4c6a",
    "businessName": "Pendeza Crafts",
    "plan": "STARTER"
  }
}
```

**Error Response (`401 Unauthorized`):**
If the email does not exist or the password is incorrect. The message is generic to prevent user enumeration.
```json
{
  "message": "Invalid email or password."
}
```

---

#### **1.3 Get Current Provider Profile**

*   **Endpoint:** `GET /api/v1/auth/me`
*   **Access:** Authenticated (Requires Provider's Bearer Token)
*   **Purpose:** Fetches the complete profile of the currently authenticated Provider. This is crucial for the AuthContext to re-verify a user on page load.

**Request Body:**
(None)

**Success Response (`200 OK`):**
Returns the full Provider object, excluding sensitive information.
```json
{
  "id": "60c72b2f9b1d8c001f8e4c6a",
  "businessName": "Pendeza Crafts",
  "email": "contact@pendeza.co.tz",
  "plan": "STARTER",
  "createdAt": "2025-08-22T10:00:00.000Z"
}
```

**Error Response (`401 Unauthorized`):**
If the token is missing, invalid, or expired.


Excellent. Here is the next logical and critical module for the Vendi API Contract.

---

### **Module 2: Listing Management (`/listings`)**

This module handles the creation and management of a Provider's offerings. All endpoints in this module are protected and require an authenticated Provider's Bearer Token. The system will enforce authorization, ensuring a Provider can only manage their own listings.

A **Listing** can be of type `PRODUCT` or `SERVICE`. The required fields in the request body will change based on the `listingType`.

#### **2.1 Create a New Listing**

*   **Endpoint:** `POST /api/v1/listings`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To create a new product or service offering for the authenticated Provider.

**Request Body:**
```json
{
  "listingType": "string (required, must be 'PRODUCT' or 'SERVICE')",
  "name": "string (required, max 100 chars)",
  "description": "string (required, max 500 chars)",
  "price": "number (required)",

  // ---- Product-specific fields ----
  "stockQuantity": "integer (required if listingType is 'PRODUCT')",
  "category": "string (optional, e.g., 'Apparel', 'Electronics')",
  "images": "[string] (optional, array of Cloudinary URLs)",

  // ---- Service-specific fields ----
  "pricingModel": "string (required if listingType is 'SERVICE', e.g., 'perHour', 'fixedProject')",
  "locationServed": "string (optional, e.g., 'Dar es Salaam', 'Remote')"
}
```

**Success Response (`201 Created`):**
Returns the complete object of the newly created listing.

*Example for a PRODUCT:*
```json
{
  "id": "60c72b3f9b1d8c001f8e4c6b",
  "providerId": "60c72b2f9b1d8c001f8e4c6a",
  "listingType": "PRODUCT",
  "name": "Handmade Leather Bag",
  "description": "A beautiful, durable leather bag made locally.",
  "price": 75000,
  "stockQuantity": 15,
  "category": "Fashion",
  "images": ["https://res.cloudinary.com/demo/image/upload/v1626880000/bag.jpg"],
  "createdAt": "2025-08-22T10:30:00.000Z"
}
```

**Error Responses:**
*   `400 Bad Request`: If any required fields are missing based on the `listingType`.
*   `401 Unauthorized`: If the user is not authenticated.

---

#### **2.2 Get Listings for Current Provider**

*   **Endpoint:** `GET /api/v1/listings`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To retrieve a list of all listings created by the currently authenticated Provider.

**Request Body:**
(None)

**Success Response (`200 OK`):**
Returns an array of listing objects. The array will be empty `[]` if the Provider has no listings.
```json
[
  {
    "id": "60c72b3f9b1d8c001f8e4c6b",
    "listingType": "PRODUCT",
    "name": "Handmade Leather Bag",
    "price": 75000,
    "stockQuantity": 15
  },
  {
    "id": "60c72b4f9b1d8c001f8e4c6c",
    "listingType": "SERVICE",
    "name": "Legal Consultation",
    "price": 100000,
    "pricingModel": "perHour"
  }
]
```

---

#### **2.3 Get a Single Listing by ID**

*   **Endpoint:** `GET /api/v1/listings/{listingId}`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To fetch the full details of one specific listing.

**URL Parameters:**
*   `listingId` (string, Mongo ObjectId): The unique identifier of the listing.

**Success Response (`200 OK`):**
Returns the complete listing object.
```json
{
  "id": "60c72b3f9b1d8c001f8e4c6b",
  "providerId": "60c72b2f9b1d8c001f8e4c6a",
  "listingType": "PRODUCT",
  "name": "Handmade Leather Bag",
  "description": "A beautiful, durable leather bag made locally.",
  "price": 75000,
  "stockQuantity": 15,
  "category": "Fashion",
  "images": ["https://res.cloudinary.com/demo/image/upload/v1626880000/bag.jpg"],
  "createdAt": "2025-08-22T10:30:00.000Z"
}
```

**Error Responses:**
*   `404 Not Found`: If no listing exists with the provided `listingId` OR if the listing does not belong to the authenticated Provider.

---

#### **2.4 Update an Existing Listing**

*   **Endpoint:** `PUT /api/v1/listings/{listingId}`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To modify the details of an existing listing.

**URL Parameters:**
*   `listingId` (string, Mongo ObjectId): The unique identifier of the listing to update.

**Request Body:**
The full listing object with the new values. The structure must match the `POST /api/v1/listings` request body.

**Success Response (`200 OK`):**
Returns the complete, updated listing object.

**Error Responses:**
*   `400 Bad Request`: If the request body is invalid.
*   `404 Not Found`: If no listing exists with the provided `listingId` OR if the listing does not belong to the authenticated Provider.

---

#### **2.5 Delete a Listing**

*   **Endpoint:** `DELETE /api/v1/listings/{listingId}`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To permanently remove a listing.

**URL Parameters:**
*   `listingId` (string, Mongo ObjectId): The unique identifier of the listing to delete.

**Success Response (`204 No Content`):**
An empty response body with a `204` status code indicates successful deletion.

**Error Responses:**
*   `404 Not Found`: If no listing exists with the provided `listingId` OR if the listing does not belong to the authenticated Provider.



---

### **Module 3: Marketplace & Discovery (`/marketplace`)**

This module contains the public-facing endpoints that power the central Vendi Marketplace. These endpoints do not require authentication and are used by the AI to find relevant listings based on a customer's natural language query.

#### **3.1 Search for Listings (Revised)**

This is the primary endpoint that the `findListing` AI tool will call. It can operate in two modes:
*   **Marketplace Mode:** When no `providerId` is sent, it searches across all providers.
*   **Provider Mode:** When a `providerId` is sent, it searches *only* within that provider's listings.

*   **Endpoint:** `POST /api/v1/marketplace/search`
*   **Access:** Public
*   **Purpose:** To perform a filtered search across listings.

**Request Body (Revised):**
```json
{
  "query": "string (optional)",
  "listingType": "string (optional, 'PRODUCT' or 'SERVICE')",
  "providerId": "string (optional, Mongo ObjectId of a specific provider to scope the search)",
  "filters": { ... },
  "pagination": { ... }
}
```

**Success Response (`200 OK`):**
Returns a paginated list of matching listings. The data is structured to be rich enough for the AI to generate a helpful, detailed response to the customer. It includes basic information about the provider for transparency.
```json
{
  "data": [
    {
      "id": "60c72b4f9b1d8c001f8e4c6c",
      "listingType": "SERVICE",
      "name": "Emergency Plumbing Services",
      "description": "24/7 plumbing services for leaks and blockages.",
      "price": 50000,
      "pricingModel": "fixedProject",
      "provider": {
        "id": "60c72b2f9b1d8c001f8e4c6d",
        "businessName": "Fundi Bomba DSM"
      }
    },
    {
      "id": "60c72b3f9b1d8c001f8e4c6b",
      "listingType": "PRODUCT",
      "name": "Handmade Leather Bag",
      "price": 75000,
      "images": ["https://res.cloudinary.com/demo/image/upload/v1626880000/bag.jpg"],
      "provider": {
        "id": "60c72b2f9b1d8c001f8e4c6a",
        "businessName": "Pendeza Crafts"
      }
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 5,
    "totalResults": 48
  }
}
```

---

### **Module 4: Inquiry Management (`/inquiries`)**

This module handles the initiation of a transaction between a customer and a provider. When a customer expresses interest in a specific listing, the AI will use an endpoint in this module to create a formal "Inquiry." This action is what triggers the PWA push notification to the provider.

#### **4.1 Create a New Inquiry**

*   **Endpoint:** `POST /api/v1/inquiries`
*   **Access:** Public
*   **Purpose:** To log a customer's interest in a specific listing and notify the provider.

**Request Body:**
```json
{
  "listingId": "string (required, Mongo ObjectId of the target listing)",
  "customerInfo": {
    "channel": "string (required, e.g., 'WEB' or 'WHATSAPP')",
    "channelId": "string (required, e.g., a session ID for web or a phone number for WhatsApp)",
    "name": "string (optional)"
  },
  "message": "string (optional, the customer's initial message that triggered the inquiry)"
}
```

**Success Response (`201 Created`):**
Returns the created inquiry object, confirming that the request was logged and the provider will be notified.
```json
{
  "id": "60c72b5f9b1d8c001f8e4c6d",
  "listingId": "60c72b4f9b1d8c001f8e4c6c",
  "providerId": "60c72b2f9b1d8c001f8e4c6d",
  "status": "PENDING",
  "customerInfo": {
    "channel": "WHATSAPP",
    "channelId": "+255712345678"
  },
  "createdAt": "2025-08-22T11:00:00.000Z"
}
```

---

#### **4.2 Get Inquiries for Current Provider**

*   **Endpoint:** `GET /api/v1/inquiries`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To retrieve a list of all inquiries received by the currently authenticated Provider for their Inquiry Hub.

**Success Response (`200 OK`):**
Returns a paginated array of inquiry objects, likely sorted by most recent.
```json
{
  "data": [
    {
      "id": "60c72b5f9b1d8c001f8e4c6d",
      "status": "PENDING",
      "listing": {
        "name": "Emergency Plumbing Services"
      },
      "customerInfo": {
        "channel": "WHATSAPP"
      },
      "createdAt": "2025-08-22T11:00:00.000Z"
    }
  ],
  "pagination": { ... }
}
```

---

#### **4.3 Update Inquiry Status**

*   **Endpoint:** `PUT /api/v1/inquiries/{inquiryId}`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To allow a provider to update the status of an inquiry (e.g., from `PENDING` to `CONFIRMED` or `COMPLETED`).

**URL Parameters:**
*   `inquiryId` (string, Mongo ObjectId): The unique identifier of the inquiry.

**Request Body:**
```json
{
  "status": "string (required, e.g., 'CONFIRMED', 'COMPLETED', 'CANCELLED')"
}```

**Success Response (`200 OK`):**
Returns the updated inquiry object.




---

### **Module 5: Subscription & Payment Configuration (`/billing`)**

This module handles two distinct but related payment flows:
1.  **Provider-to-Vendi:** Managing a Provider's subscription to the "Vendi Pro" plan.
2.  **Customer-to-Provider:** Allowing a Provider to configure their accepted payment methods, which the frontend then uses to display the correct checkout options.

All endpoints in this module are protected and require an authenticated Provider's Bearer Token.

#### **5.1 Get Current Provider's Billing Status**

*   **Endpoint:** `GET /api/v1/billing/status`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To retrieve the current subscription status and payment settings for the authenticated Provider.

**Success Response (`200 OK`):**
Returns an object detailing the provider's current plan and their configured payment options.
```json
{
  "plan": "STARTER",
  "subscriptionEndDate": null,
  "paymentSettings": {
    "acceptsOnlinePayment": true,
    "acceptsManualPayment": true,
    "acceptsPayOnDelivery": false,
    "manualPaymentInstructions": "Please send payment via M-Pesa to 0712 345 678 and reference your order."
  }
}
```

---

#### **5.2 Update Provider's Payment Settings**

*   **Endpoint:** `PUT /api/v1/billing/payment-settings`
*   **Access:** Authenticated (Provider only)
*   **Purpose:** To allow a Provider to update their accepted payment methods and instructions.

**Request Body:**
```json
{
  "acceptsOnlinePayment": "boolean (required)",
  "acceptsManualPayment": "boolean (required)",
  "acceptsPayOnDelivery": "boolean (required)",
  "manualPaymentInstructions": "string (optional, max 500 chars)"
}
```

**Success Response (`200 OK`):**
Returns the updated payment settings object.
```json
{
  "acceptsOnlinePayment": true,
  "acceptsManualPayment": false,
  "acceptsPayOnDelivery": true,
  "manualPaymentInstructions": null
}
```

---

#### **5.3 Initiate "Upgrade to Pro" Subscription**

This endpoint starts the process for a Provider to upgrade their plan. The backend generates a payment request with ClickPesa and returns the necessary information for the frontend to redirect the user to the payment page.

*   **Endpoint:** `POST /api/v1/billing/upgrade-pro`
*   **Access:** Authenticated (Provider on `STARTER` plan only)
*   **Purpose:** To initiate a subscription payment from the Provider to Vendi.

**Request Body:**
```json
{
  "planType": "string (required, e.g., 'MONTHLY' or 'ANNUAL')"
}
```

**Success Response (`200 OK`):**
The backend communicates with ClickPesa to get a payment URL. The frontend's only job is to redirect the user to this URL.
```json
{
  "paymentRedirectUrl": "https://live.clickpesa.com/checkout/some_unique_transaction_token"
}
```

**Error Responses:**
*   `409 Conflict`: If the user is already on the Pro plan.
*   `502 Bad Gateway`: If the backend fails to communicate with the ClickPesa API.

---

#### **5.4 ClickPesa Webhook for Subscription Confirmation**

This is not a client-facing endpoint. This is a special endpoint that **ClickPesa will call** after a Provider successfully completes their subscription payment. It is crucial for automating the upgrade process.

*   **Endpoint:** `POST /api/v1/billing/webhook/clickpesa`
*   **Access:** Public (but secured with a signature verification mechanism from ClickPesa)
*   **Purpose:** To receive payment confirmation from ClickPesa and update the Provider's plan in the database.

**Request Body (Example - Structure defined by ClickPesa):**
```json
{
  "transactionId": "CP_123456789",
  "status": "SUCCESSFUL",
  "amount": 30000,
  "customReference": "providerId:60c72b2f9b1d8c001f8e4c6a,plan:MONTHLY",
  // ... other data from ClickPesa
}
```

**Backend Logic:**
1.  Verify the authenticity of the webhook request (using a secret key shared with ClickPesa).
2.  Parse the `customReference` to identify which Provider and which plan the payment is for.
3.  Update the Provider's record in the MongoDB database:
    *   Set `plan` to `"PRO"`.
    *   Set `subscriptionEndDate` to the appropriate future date.
4.  Return a `200 OK` response to ClickPesa to acknowledge receipt of the webhook.

**Success Response (`200 OK`):**
```json
{
  "status": "received"
}
```
This concludes the essential modules for the Vendi MVP API Contract.