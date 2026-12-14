# GREIGE – AI-Assisted B2B Textile Marketplace [[Live project link](https://greige-b4rji4cdn-mayuri8.vercel.app/)]

*A B2B textile marketplace prototype — From the loom, before the finish.*

Greige is a full-stack B2B textile marketplace prototype designed to connect textile buyers and suppliers through a digital platform.

The application provides role-based buyer and supplier experiences, product catalog interactions, and an AI-powered Warp assistant that helps users explore the catalog.

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?logo=react&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?logo=framer&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black)

## Key Features

- **B2B Textile Marketplace:** A digital marketplace prototype for textile buyers and suppliers.
- **Role-Based Access Control:** Separate buyer and supplier experiences supported by JWT-based authentication and role-based authorization.
- **Product Catalog:** Browse textile catalog information through the marketplace.
- **AI-Powered Warp Assistant:** An integrated AI assistant powered by Hugging Face Inference.
- **Offline AI Fallback:** Catalog-grounded fallback responses when a Hugging Face API token is unavailable.
- **State Management:** Zustand for managing frontend application state.
- **Responsive UI:** Built using React, Tailwind CSS and reusable frontend patterns.
- **Interactive Experience:** Framer Motion for UI animations and transitions.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite |
| Styling | Tailwind CSS |
| State Management | Zustand |
| Animations | Framer Motion |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT |
| Authorization | Role-Based Access Control (RBAC) |
| AI Integration | Hugging Face Inference |
| AI Model | Qwen2.5-7B-Instruct |
| AI Fallback | Catalog-grounded offline responses |

## Application Architecture

Greige follows a client-server architecture with separate frontend and backend responsibilities.

### Frontend – React + Vite

Responsible for:
- Buyer and supplier interfaces.
- Marketplace interactions.
- UI state management using Zustand.
- Responsive styling with Tailwind CSS.
- Interactive animations using Framer Motion.

### Backend – Node.js + Express

Responsible for:
- REST API handling.
- Authentication and authorization.
- Buyer and supplier role management.
- Database communication.
- AI assistant integration.

### Database – MongoDB

MongoDB is used for application data storage, with local MongoDB or MongoDB Atlas supported through environment configuration.

### AI Integration – Warp Assistant

The Warp assistant integrates with Hugging Face Inference to provide AI-powered assistance.

- Uses the configured Hugging Face chat model.
- Supports catalog-grounded fallback responses.
- Can operate without an API token using the offline fallback mechanism.

## Getting Started

### Prerequisites

- Node.js and npm.
- MongoDB installed locally or a MongoDB Atlas connection.
- Hugging Face API token (optional).

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>

cd GREIGE
```

### 2. Install Dependencies

Install dependencies for the project:

```bash
npm run install:all
npm install
```

### 3. Configure Environment Variables

Configure the MongoDB connection in `server/.env`.

For a local MongoDB instance:

```env
MONGODB_URI=mongodb://localhost:27017/greige
```

Alternatively, configure your MongoDB Atlas connection string.

### 4. Seed Demo Data

Populate the database with demo data:

```bash
npm run seed
```

### 5. Start the Application

Run the frontend and backend together:

```bash
npm run dev
```

The application will be available at:

| Service | URL |
|---|---|
| Frontend Application | http://localhost:5173 |
| Backend API | http://localhost:5001 |

## Demo Accounts

Use the following credentials to explore the buyer and supplier experiences.

| Role | Email | Password |
|---|---|---|
| Buyer | `buyer@greige.demo` | `password123` |
| Supplier | `mill@greige.demo` | `password123` |

These credentials are intended for local demonstration only.

## AI Assistant Configuration

Greige includes a Warp assistant powered by Hugging Face Inference.

AI integration is optional. Without an API token, the assistant continues to respond using catalog-grounded fallback responses.

### Configure Hugging Face

Add the following variables to `server/.env`:

```env
HF_TOKEN=hf_xxx
HF_CHAT_MODEL=Qwen/Qwen2.5-7B-Instruct
```

Replace `hf_xxx` with your actual Hugging Face access token.

**Note:** Keep API credentials private and never commit environment files containing secrets to GitHub.

## Environment Configuration

| Variable | Description |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `HF_TOKEN` | Hugging Face API access token (optional) |
| `HF_CHAT_MODEL` | Hugging Face chat model identifier |

## Engineering Highlights

Greige demonstrates several full-stack engineering concepts:

- **Full-Stack Development:** Building a React frontend integrated with a Node.js and Express backend.
- **Authentication and Authorization:** Implementing JWT-based authentication and role-based access control.
- **Database Integration:** Working with MongoDB for application data.
- **State Management:** Managing frontend application state using Zustand.
- **AI Integration:** Connecting an external LLM inference service through Hugging Face.
- **Fallback Handling:** Maintaining assistant functionality through catalog-grounded responses when external AI access is unavailable.
- **Interactive UI Development:** Creating animated user experiences using Framer Motion.

## Project Status

Greige is a B2B textile marketplace prototype developed as part of a hackathon project.

The implementation demonstrates marketplace workflows, full-stack development, role-based access and AI-assisted catalog interactions.

## Future Enhancements

Potential areas for further development:

- Advanced textile search and filtering.
- Product recommendations.
- Enhanced buyer-supplier communication.
- Marketplace analytics dashboard.
- Improved AI-powered product discovery.
- Additional authentication and security enhancements.
- Order and transaction management workflows.

## Acknowledgements

Developed as a hackathon project at Humanity Founders, where it received a Distinction.

## License

License information to be added.
