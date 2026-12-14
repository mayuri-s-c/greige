# GREIGE — Product Proposal & Technical Specification

**Product:** GREIGE  
**Category:** B2B Textile Marketplace  
**Tagline:** *From the loom, before the finish.*  
**Origin:** Humanity Founders Hackathon

**Live link:** [Greige - B2B Textile Marketplace](https://greige-b4rji4cdn-mayuri8.vercel.app/)

---

## 1. Executive Summary

GREIGE is a B2B textile marketplace prototype designed to simplify how textile buyers discover, evaluate, compare, and source fabrics from suppliers.

Traditional textile sourcing is highly dependent on fabric specifications, supplier relationships, manual communication, and fragmented discovery processes. GREIGE aims to bring these activities into a unified digital marketplace supported by AI-assisted product discovery.

Unlike conventional product marketplaces, GREIGE is designed around the actual textile sourcing experience.

The platform introduces:

- **Greige Floor:** A material-first fabric discovery experience.
- **Warp AI:** A textile-focused AI assistant for natural-language search, recommendations, and product discovery.
- **Cloth Passport:** A structured fabric profile presenting technical specifications and product information.
- **Collection Boards:** A workspace for organizing and shortlisting fabrics.
- **Compare Loom:** Side-by-side fabric comparison with AI-assisted insights.
- **Mill Console:** A supplier workspace for managing inventory and order workflows.

The prototype follows a MERN-based architecture with Hugging Face AI integration, JWT authentication, and role-based access control.

The objective is to demonstrate how domain-specific product thinking, full-stack engineering, and purposeful AI integration can improve traditional textile sourcing workflows.

---

## 2. Problem Statement

B2B textile sourcing involves more than browsing products.

Buyers evaluate fabrics using multiple technical and commercial attributes, including:

- Fabric composition.
- GSM (Grams per Square Meter).
- Weave and texture.
- Colorways.
- Minimum Order Quantity (MOQ).
- Pricing.
- Availability and lead time.

Traditional sourcing workflows can make it difficult to discover suitable fabrics, compare specifications, organize shortlisted materials, and communicate with suppliers efficiently.

Generic e-commerce interfaces do not always reflect these domain-specific requirements.

### Proposed Solution

GREIGE provides a centralized textile marketplace where buyers can discover and compare fabrics, organize collections, and interact with suppliers through structured workflows.

AI enhances the discovery experience through textile-aware natural-language interactions while conventional search, browsing, and filtering remain available.

---

## 3. Product Vision & Differentiation

GREIGE treats textile sourcing as a specification-driven discovery experience rather than a conventional shopping workflow.

| Traditional Marketplace | GREIGE Approach |
|---|---|
| Standard product grids | Greige Floor – material-first discovery |
| Generic chatbot | Warp – textile-focused AI assistant |
| Keyword-based search | Natural-language and semantic search |
| Lengthy onboarding forms | Conversational and voice-assisted onboarding |
| Cart-only shopping | Collection Boards → Cart → Checkout |
| Basic product details | Cloth Passport with structured specifications |
| Manual product comparison | Compare Loom with AI-assisted insights |
| Generic supplier dashboard | Mill Console with inventory and order management |

### Product Philosophy

The product is built around three principles:

1. **Domain-first design:** Reflect how textile professionals actually evaluate and source fabrics.
2. **AI as an enhancement:** Make discovery more intuitive without making the marketplace dependent on AI availability.
3. **Buyer-supplier collaboration:** Provide structured workflows for both sides of the marketplace.

---

## 4. Brand & User Experience Direction

### Brand Identity

| Attribute | Description |
|---|---|
| Name | GREIGE |
| Pronunciation | Grayzh |
| Meaning | Unfinished fabric as it leaves the loom, before dyeing or finishing |
| Tagline | From the loom, before the finish |
| Personality | Mill-true, precise, modern, specification-led |
| Visual Direction | Raw greige/stone linen, warm charcoal, indigo accents |
| Typography | Expressive serif wordmark with clean sans-serif UI typography |

The visual identity draws inspiration from raw textile materials and the transformation of fabric through finishing processes.

### Signature Product Experiences

**1. Greige Floor**

The primary fabric discovery experience featuring:
- Large fabric photography.
- Texture-focused product presentation.
- Colorway selection.
- Category-based discovery.
- Search and filtering.

**2. Warp AI**

A persistent AI assistant designed to support:
- Conversational product discovery.
- Natural-language search.
- Fabric recommendations.
- Similar product suggestions.
- Product comparisons.
- Textile-related questions.
- Voice interactions.

**3. Cloth Passport**

A detailed fabric profile presenting:
- Fabric name and images.
- Category and description.
- Composition and technical specifications.
- GSM and weave information.
- Available colors.
- Stock and pricing.
- Cart and collection-board actions.

**4. Collection Boards**

A visual workspace where buyers can:
- Save interesting fabrics.
- Organize shortlisted materials.
- Review potential sourcing options.
- Move selected fabrics into the cart.

**5. Compare Loom**

A comparison experience supporting:
- Side-by-side fabric specifications.
- Attribute-based comparison.
- AI-generated commentary grounded in marketplace data.

**6. Mill Console**

A supplier workspace for:
- Inventory management.
- Product management.
- Order tracking.
- Stock alerts.
- Order status updates.

**7. Conversational Onboarding**

A guided onboarding experience using chat or voice to collect buyer and supplier information, with forms available as a fallback.

### Motion and Interaction Design

The proposed interface uses intentional motion for:
- Fabric reveal during homepage scrolling.
- Texture hover interactions.
- Warp assistant panel transitions.
- Supplier Kanban status transitions.

---

## 5. Functional Requirements & Application Modules

The application is organized around two primary user roles: Buyer and Supplier.

### Module 1: Buyer Experience

| Requirement | Proposed Implementation |
|---|---|
| Landing Page | Greige Floor homepage with featured fabrics and categories |
| Product Discovery | Search, filters, categories and product grids |
| AI Assistant | Warp AI with chat, voice, recommendations and natural-language search |
| Product Details | Cloth Passport with technical specifications |
| Authentication | Registration, login and logout using JWT |
| Onboarding | Conversational collection of business and fabric preferences |
| Cart | Add, update quantity and remove products |
| Checkout | Shipping information, order summary and confirmation |
| Buyer Dashboard | Profile, previous orders and current order status |
| Collection Management | Collection Boards for saving and organizing fabrics |
| Product Comparison | Compare Loom for comparing shortlisted fabrics |

### Buyer Onboarding Information

The onboarding workflow is designed to collect:

- Business type.
- Industry.
- Preferred fabric categories.
- Fabric preferences.
- Typical order quantities.
- Budget range.

### Module 2: Supplier Experience

| Requirement | Proposed Implementation |
|---|---|
| Supplier Onboarding | Conversational collection of business details |
| Supplier Dashboard | Product statistics, orders and inventory alerts |
| Inventory Management | Add, edit, delete and update stock |
| Product Availability | Available and out-of-stock status |
| Order Management | View incoming orders and order details |
| Order Tracking | Update order status through a defined pipeline |
| Supplier Profile | Business name, contact details, address and operating hours |

### Supplier Order Lifecycle

The proposed order workflow follows:

`Pending → Accepted → Preparing → Ready for Dispatch → Completed`

### Explicitly Out of Scope

The prototype intentionally excludes:

- Payment processing.
- Escrow services.
- Logistics and delivery management.
- Administrative super-dashboards.

### Additional Product Enhancements

Potential enhancements beyond the core marketplace workflows include:

- Collection Boards.
- Compare Loom.
- Match My Sample using optional image-based similarity.
- Personalized Greige Floor recommendations.
- Accessibility and performance improvements.
- Skeleton loaders and optimistic cart interactions.

---

## 6. Technical Architecture

### Technology Stack

The proposed system follows the MERN architecture with AI integration.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React + Vite | User interface and application rendering |
| Routing | React Router | Application navigation |
| Styling | Tailwind CSS | Responsive UI and styling |
| State Management | Zustand | Frontend state management |
| Animations | Framer Motion | UI transitions and interactions |
| Backend | Node.js + Express | REST API and business logic |
| Database | MongoDB | Application data persistence |
| Authentication | JWT | User authentication |
| Authorization | RBAC | Buyer and supplier access control |
| File Handling | Multer | Image upload handling |
| AI Integration | Hugging Face Inference | LLM-powered assistant |
| Voice | Web Speech API | Speech-to-text and text-to-speech |
| Deployment | Vercel, Railway/Render, MongoDB Atlas | Application hosting and database |

### High-Level Architecture

```text
GREIGE APPLICATION
│
├── CLIENT
│   ├── React Application
│   ├── Buyer Interface
│   ├── Supplier Interface
│   ├── Shared Components
│   ├── State Management (Zustand)
│   └── API Integration
│
├── SERVER
│   ├── Express REST API
│   │
│   ├── Routes
│   │   ├── Authentication
│   │   ├── Products
│   │   ├── Cart
│   │   ├── Orders
│   │   ├── Collection Boards
│   │   ├── AI
│   │   └── Profiles
│   │
│   ├── Controllers
│   ├── Models
│   ├── Middleware
│   │   ├── Authentication
│   │   ├── RBAC
│   │   └── Validation
│   │
│   └── Services
│       ├── Warp AI
│       ├── Embeddings
│       └── Recommendations
│
├── DATABASE
│   └── MongoDB
│
└── EXTERNAL INTEGRATIONS
    ├── Hugging Face Inference
    └── Web Speech API
```

### Backend Architectural Responsibilities

The backend is designed around separate functional domains:

- **Routes:** Define API endpoints.
- **Controllers:** Handle incoming requests and responses.
- **Models:** Define database schemas.
- **Middleware:** Handle authentication, authorization and validation.
- **Services:** Encapsulate AI integration, recommendations and other business logic.

This separation supports maintainability and clearer application responsibilities.

---

## 7. Database Design

The proposed MongoDB data model consists of the following collections.

| Collection | Purpose |
|---|---|
| `users` | User credentials and assigned roles |
| `buyerProfiles` | Buyer preferences and onboarding information |
| `supplierProfiles` | Supplier business details, MOQ and operating hours |
| `products` | Fabric catalog, specifications, stock and image URLs |
| `carts` | Buyer cart items |
| `boards` | Buyer collection boards and saved fabrics |
| `orders` | Order details, status pipeline and shipping information |
| `aiSessions` | Optional Warp assistant conversation continuity |

### Product Data Model

The product collection is designed to accommodate:

- Fabric name.
- Category.
- Description.
- Composition.
- GSM.
- Weave.
- Colorways.
- Price.
- Minimum order quantity.
- Available stock.
- Product images.
- Embedding vector for similarity-based discovery.

The embedding field supports the proposed semantic search and product similarity functionality.

---

## 8. API Design

The application is organized around REST API domains.

The following endpoints represent the proposed API structure.

| Domain | Method | Endpoint | Responsibility |
|---|---|---|---|
| Authentication | POST | `/auth/register` | Register a user |
| Authentication | POST | `/auth/login` | Authenticate a user |
| Authentication | POST | `/auth/logout` | Client-side token clearance |
| Products | GET | `/products` | Browse and filter products |
| Products | CRUD | `/products` | Supplier-owned product management |
| Cart | GET/POST | `/cart` | Retrieve and manage cart |
| Orders | POST | `/orders` | Create an order |
| Orders | GET | `/orders` | Retrieve orders |
| Orders | PATCH | `/orders/:id/status` | Update order status |
| Profiles | GET/PUT | `/profiles/buyer` | Manage buyer profile |
| Profiles | GET/PUT | `/profiles/supplier` | Manage supplier profile |
| AI | POST | `/ai/chat` | Warp conversational assistant |
| AI | POST | `/ai/search` | Natural-language product discovery |
| AI | POST | `/ai/compare` | Product comparison |
| AI | POST | `/ai/similar` | Similar fabric discovery |

*Note: These endpoints describe the proposed API domains and are not necessarily a complete inventory of implemented routes.*

---

## 9. Warp AI – AI-Powered Textile Discovery

Warp is the AI assistant designed specifically for the textile sourcing domain.

Rather than functioning as a generic chatbot, it is intended to interpret textile-related queries and provide contextual assistance using marketplace information.

### AI Architecture

The proposed AI workflow uses Hugging Face Inference with marketplace data as context.

**1. Context Grounding**

- Retrieve relevant products and profiles from MongoDB.
- Use filtering and embeddings to identify relevant records.
- Pass selected marketplace information to the LLM as context.

**2. Natural-Language Search**

Convert user queries into structured search attributes, including:

- Fabric category.
- GSM range.
- Composition.
- Color.
- Price range.

Combine structured filtering with vector similarity for relevant product discovery.

**3. Recommendations and Similarity**

Use product embeddings and fabric attributes to identify similar products and recommendations.

**4. Comparison and Product Q&A**

Generate comparison insights using selected product records as the information source.

**5. Voice Interaction**

Use browser speech recognition and speech synthesis to support voice input and output through Warp.

**6. Conversational Onboarding**

Use multi-turn conversations to collect buyer and supplier information and map responses to structured profile fields.

Forms remain available as a fallback.

### AI Reliability and Fallback Strategy

A key architectural principle is that AI must enhance the marketplace without becoming a single point of failure.

Traditional product browsing, search and filtering should remain functional when Hugging Face Inference is unavailable or slow.

This ensures that users can continue using the core marketplace functionality without depending entirely on an external AI service.

### Hugging Face Integration

The proposed integration uses:

- A hosted Hugging Face Inference API.
- An instruction-following chat model.
- A sentence-embedding model for semantic search.

The implemented prototype uses the configured Hugging Face chat model with catalog-grounded fallback responses.

---

## 10. End-to-End User Journey

The primary demonstration scenario follows a complete buyer-to-supplier workflow.

### Buyer Journey

1. Buyer registers and authenticates.
2. Buyer completes conversational or voice-assisted onboarding.
3. Personalized fabric discovery experience is presented.
4. Buyer browses products or searches using Warp.
5. Buyer opens a Cloth Passport to review fabric specifications.
6. Buyer compares fabrics and saves selections to a Collection Board.
7. Buyer adds selected fabrics to the cart.
8. Buyer completes the prototype checkout process.
9. Buyer receives order confirmation.

### Supplier Journey

10. Supplier authenticates and opens the Mill Console.
11. Supplier views incoming orders.
12. Supplier accepts and processes the order.
13. Supplier updates the order status.
14. Buyer dashboard reflects the updated order status.
15. Supplier updates inventory and stock availability.

### Validation Scenarios

The proposed demonstration should validate:

- Both buyer and supplier authentication flows.
- Role-based access restrictions.
- Product discovery and filtering.
- Cart and checkout workflows.
- Order lifecycle transitions.
- Inventory updates.
- AI availability and fallback behavior.
- Responsive layouts on mobile viewports.

---

## 11. Development Roadmap

The development strategy prioritizes core marketplace functionality before advanced AI and visual enhancements.

| Phase | Focus | Completion Criteria |
|---|---|---|
| Phase 1 | Foundations | Authentication, RBAC, database schemas and application shells |
| Phase 2 | Marketplace Core | Product catalog, product details, cart, checkout and orders |
| Phase 3 | Supplier Operations | Supplier onboarding, dashboard, inventory and order management |
| Phase 4 | Warp AI | Chat, voice, natural-language search and recommendations |
| Phase 5 | Product Polish | Collection Boards, animations, accessibility, deployment and demo preparation |

### Seed Data Strategy

The proposed seed dataset includes 30–50 realistic fabrics across categories such as:

- Cotton.
- Linen.
- Silk.
- Wool.
- Synthetic fabrics.
- Fabric blends.

Each product should include technical specifications, colorways and stock information to support marketplace discovery and AI interactions.

---

## 12. Engineering and Product Design Principles

GREIGE is designed around the following engineering principles.

### Product Thinking

Build workflows around real textile sourcing requirements rather than generic e-commerce conventions.

### Modular Architecture

Separate frontend, backend, database and AI responsibilities to make the application easier to maintain and extend.

### Role-Based Security

Keep buyer and supplier capabilities separated through authentication and role-based authorization.

### AI Reliability

Ensure that core marketplace features remain accessible when external AI services are unavailable.

### Data-Grounded AI

Use marketplace information as context for recommendations and product-related answers.

### Responsive User Experience

Design for desktop and mobile interactions, with particular attention to product discovery and supplier operations.

### Scope Discipline

Prioritize the core buyer-supplier order lifecycle instead of adding unnecessary enterprise features to the prototype.

---

## 13. Hackathon Evaluation Strategy

The product direction is aligned with key evaluation dimensions.

| Evaluation Area | GREIGE Differentiator |
|---|---|
| Product Thinking | Greige Floor, Collection Boards and Mill Console |
| User Experience | Material-first discovery and specification-led design |
| Engineering | Modular MERN architecture, JWT and RBAC |
| Scalability | Domain-oriented APIs and embedding-ready product data |
| Creativity | Warp AI and Compare Loom |
| Reliability | Traditional search and browsing as AI fallbacks |
| Scope Management | Focus on the essential buyer-supplier workflows |

The objective is to demonstrate a purposeful product experience rather than a generic CRUD application with an added chatbot.

---

## 14. Submission and Demonstration Plan

The proposed hackathon submission includes:

1. **Live Application:** Deployed buyer and supplier experiences.
2. **Demo Accounts:** Separate credentials for buyer and supplier workflows.
3. **Demonstration Video:** Walkthrough of the core buyer-to-supplier journey.
4. **Responsive Demonstration:** Desktop and mobile application views.
5. **Source Repository:** Organized project code and supporting documentation.

### Demo Accounts

| Role | Email |
|---|---|
| Buyer | `buyer@greige.demo` |
| Supplier | `mill@greige.demo` |

*Demo credentials are intended for local or controlled demonstration environments.*

---

## 15. Success Criteria

GREIGE succeeds as a product prototype when users can experience a textile-specific marketplace rather than a generic e-commerce application.

The key success criteria are:

- A visually distinctive, material-first fabric discovery experience.
- A functional buyer and supplier workflow.
- Structured fabric specifications and product comparison.
- AI assistance grounded in marketplace information.
- Reliable browsing and filtering independent of AI availability.
- A clear end-to-end order lifecycle.

The intended product impression:

> "This doesn't feel like a hackathon CRUD app — it feels like a textile product."

---

## 16. Future Product Opportunities

Potential future directions include:

- Advanced semantic fabric search.
- Image-based fabric similarity and sample matching.
- Personalized product recommendations.
- Improved buyer-supplier communication.
- Marketplace analytics.
- Advanced inventory insights.
- Expanded textile specification support.
- More comprehensive AI evaluation and reliability mechanisms.

These opportunities can extend the marketplace beyond its initial prototype scope.

---

**Document:** GREIGE Product Proposal  
**Product Category:** B2B Textile Marketplace  
**Architecture:** MERN + Hugging Face AI  
**Origin:** Humanity Founders Hackathon  
**Recognition:** Distinction
