# ReturnIQ - AI-Powered Returns Management Platform

ReturnIQ is an enterprise-grade returns management system that combines advanced AI, computer vision, and natural language processing to intelligently process product returns, detect fraud, and maximize profitability through smart exchange recommendations and resale opportunities.

## Overview

ReturnIQ processes thousands of returns daily by running 6 sophisticated AI analysis modules in parallel, delivering fraud scores, actionable recommendations, and financial impact estimates in under 3 seconds. The platform serves multiple stakeholders through dedicated interfaces: customers initiating returns, sellers managing return workflows, and kirana partners handling physical logistics.

## Architecture

ReturnIQ is organized as a monorepo consisting of three interdependent Next.js applications:

### 1. ReturnIQ Core Platform (`/returniq`)
The main customer-facing platform and AI engine that powers all return analysis.

**Key Responsibilities:**
- Customer return submission interface with photo/video uploads
- AI-powered fraud detection and analysis
- Real-time return tracking and status updates
- Exchange recommendations engine
- Resale opportunity identification
- Multi-tenant kirana partner integration
- Analytics and insights for brands and sellers

**Technology Stack:**
- Next.js 16.1.6 with React 19
- TypeScript for type safety
- Supabase for backend services and real-time database
- OpenAI API for NLP analysis
- TensorFlow.js/Vision models for image classification
- Framer Motion for UI animations
- Leaflet for logistics mapping
- QR code generation for physical return tracking

**Port:** 3000 (default)

### 2. Seller Dashboard (`/seller_dashboard`)
Real-time operations dashboard for sellers to manage and track all returns.

**Key Responsibilities:**
- Real-time return request monitoring
- Return request approval/rejection workflow
- Return status lifecycle management
- Store performance analytics and KPIs
- Multi-location store management
- Trust score and fraud risk visualization
- Notification system for critical return events
- Settings and configuration management
- Integration with ReturnIQ AI engine

**Technology Stack:**
- Next.js 16.1.6 with React 19
- Real-time event synchronization via Supabase
- Custom hooks for return state management
- Framer Motion for analytics visualizations
- Port-killing for clean development environment

**Port:** 3001

**Features:**
- Dashboard with real-time returns feed
- Advanced filtering and search capabilities
- Bulk return processing
- Analytics dashboard with charts and trends
- Settings for store preferences
- Notification center for return events

### 3. Dropoff Store Manager (`/dropoff_store`)
Partner interface for kirana shops and local fulfillment centers to manage physical returns.

**Key Responsibilities:**
- QR code based return verification and check-in
- Store inventory and return logistics
- Physical return handoff management
- Local store operations dashboard
- Return tracking from store perspective
- Integration with seller fulfillment

**Technology Stack:**
- Next.js 16.1.6 with React 19
- QR code scanning and generation
- Leaflet mapping for store locations
- Real-time store status updates

**Port:** 3002

## AI Engine Capabilities

ReturnIQ's proprietary AI engine analyzes returns across 6 independent modules:

### 1. Return Frequency Analysis
Analyzes customer return history to identify serial returners and establish baseline risk levels. Returns are tracked and analyzed to establish patterns indicating potential fraud or legitimate customer behavior.

### 2. NLP Sentiment Analysis
Processes return reason text through natural language processing to detect:
- Hostile or threatening language
- Urgency manipulation tactics
- Vague or inconsistent claims
- Grammar and spelling patterns typical of fraudulent returns

### 3. Visual Intelligence
Analyzes uploaded photos and videos using computer vision to:
- Detect physical damage and wear patterns
- Verify product condition claims
- Identify tampered or altered products
- Classify items into condition tiers (Like New, Good, Fair, Damaged)

### 4. Reason-Image Mismatch Detection
Cross-references stated return reason with visual evidence to catch inconsistencies:
- Claimed damage with pristine product condition
- Claimed defect with no visible issues
- False condition claims based on image analysis

### 5. Exchange Intelligence
Recommends alternatives to refunds using:
- Size and variant matching
- Product alternatives based on return reason
- Store credit optimization
- Customer retention scoring

### 6. Financial Loss Prevention
Calculates exact rupee amount saved per return by recommending exchanges, resale, or smart refund strategies.

## Data Models

### Core Return Schema
All applications share a unified return data structure defined in `seller_dashboard/src/types/index.ts`:

```typescript
interface ReturnItem {
  return_id: string;
  order_id: string;
  user_id: string;
  seller_id: string;
  product_id: string;
  product_name: string;
  product_price: number;
  product_image?: string;
  dropoff_store_id: string;
  dropoff_store_name: string;
  status: ReturnStatusType;
  trust_score: number; // 0-100 fraud detection score
  condition_status: ConditionStatusType;
  refund_status: RefundStatusType;
  return_reason: string;
  user_comment?: string;
  // ... additional fields
}
```

### Return Status Lifecycle
- INITIATED: Customer starts return process
- DROPOFF_SELECTED: Customer selects physical return location
- COLLECTED: Kirana partner collects item
- IN_TRANSIT: Item in transit to seller
- SELLER_RECEIVED: Seller receives physical item
- VERIFIED: Item condition verified by AI and seller
- REFUND_APPROVED / REFUND_REJECTED: Return decision made
- FRAUD_FLAGGED: High-risk fraud case identified
- COMPLETED: Return fully processed and refund issued

## Getting Started

### Prerequisites
- Node.js 18+ and npm/yarn
- Supabase account and connection credentials
- OpenAI API key for NLP features
- Environment variables configured for each application

### Environment Setup

Create `.env.local` files in each application directory:

**returniq/.env.local**
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_KEY=your_service_key
OPENAI_API_KEY=your_openai_key
```

**seller_dashboard/.env.local**
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_KEY=your_service_key
```

**dropoff_store/.env.local**
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
```

### Installation

```bash
# Install dependencies for all applications
cd returniq && npm install
cd ../seller_dashboard && npm install
cd ../dropoff_store && npm install
cd ..
```

### Development

#### Option 1: Run All Services Simultaneously

From the workspace root:
```bash
# Terminal 1: ReturnIQ Main Platform
cd returniq && npm run dev

# Terminal 2: Seller Dashboard
cd seller_dashboard && npm run dev

# Terminal 3: Dropoff Store
cd dropoff_store && npm run dev
```

#### Option 2: Run Individual Services

```bash
# ReturnIQ Main Platform (port 3000)
cd returniq && npm run dev

# Seller Dashboard (port 3001)
cd seller_dashboard && npm run dev

# Dropoff Store (port 3002)
cd dropoff_store && npm run dev
```

The Seller Dashboard includes a predev script that automatically clears ports to prevent conflicts:
```bash
npm run dev  # Automatically kills existing processes on port 3001
```

### Building for Production

```bash
# Build ReturnIQ
cd returniq && npm run build && npm start

# Build Seller Dashboard
cd seller_dashboard && npm run build && npm start

# Build Dropoff Store
cd dropoff_store && npm run build && npm start
```

## Project Structure

```
ReturnIQ/
├── returniq/                    # Main platform and AI engine
│   ├── src/
│   │   ├── app/                # Next.js pages and layouts
│   │   ├── components/         # React UI components
│   │   ├── lib/
│   │   │   ├── ai-engine.ts    # Core fraud detection AI
│   │   │   ├── ai-vision.ts    # Computer vision analysis
│   │   │   ├── resale-engine.ts# Resale pricing logic
│   │   │   ├── swap-matcher.ts # Exchange recommendation
│   │   │   └── utils.ts        # Helper utilities
│   │   └── types/              # TypeScript interfaces
│   └── package.json
│
├── seller_dashboard/            # Seller operations dashboard
│   ├── src/
│   │   ├── app/                # Dashboard pages
│   │   ├── components/         # UI components
│   │   ├── services/           # Business logic
│   │   ├── hooks/              # Custom React hooks
│   │   ├── data/               # Mock data and fixtures
│   │   └── types/              # Shared type definitions
│   └── package.json
│
├── dropoff_store/               # Kirana partner interface
│   ├── src/
│   │   ├── app/                # Store management pages
│   │   ├── components/         # UI components
│   │   ├── lib/                # Utilities
│   │   └── types/              # Type definitions
│   └── package.json
│
└── README.md                    # This file
```

## Key Features

### Real-Time Analytics
All platforms feature real-time data synchronization using Supabase, enabling live updates across dashboards, notifications, and status changes.

### Fraud Detection
Multi-signal fraud detection combining:
- Statistical analysis of return patterns
- Sentiment analysis of return reasons
- Computer vision damage assessment
- Behavioral pattern matching
- Trust scoring and risky customer flagging

### Smart Exchange Engine
Intelligent alternatives to refunds:
- Size and variant matching based on product catalogs
- Product recommendations based on purchase history
- Store credit optimization
- Customer satisfaction optimization

### Resale Opportunity Detection
Identifies items suitable for secondary market resale:
- Automatically classifies condition tiers
- Calculates resale pricing with platform fees
- Tracks sustainability metrics
- Generates resale listings

### Multi-Tenant Kirana Integration
Support for partner-based return collection:
- QR code based return verification
- Distributed return points across geographies
- Local fulfillment center management
- Real-time store status and inventory

## API Routes

### ReturnIQ Main Platform

**Analysis Endpoints:**
- `POST /api/ai/verify-photo` - AI photo analysis and damage classification
- `POST /api/predictions` - Return fraud prediction and scoring
- `POST /api/analytics` - Return analytics aggregation

**Brand/Seller Integration:**
- `POST /api/brands` - Brand management and configuration
- `POST /api/returns` - Return submission and tracking
- `GET /api/orders` - Order history retrieval

**Partner Integration:**
- `POST /api/kirana` - Kirana partner management
- `POST /api/kirana/scan` - QR code scanning and verification
- `POST /api/resale` - Resale listing generation
- `POST /api/swaps` - Product exchange matching

### Seller Dashboard
- `GET /api/returns` - Fetch all returns with pagination
- `POST /api/returns/[id]/approve` - Approve return request
- `POST /api/returns/[id]/reject` - Reject return request
- `POST /api/returns/[id]/update` - Update return status
- `GET /api/analytics` - Dashboard analytics data
- `POST /api/notifications` - Event notification system

### Dropoff Store
- `POST /api/scan` - QR code verification and check-in
- `GET /api/store-status` - Store operational status
- `POST /api/returns/handoff` - Return handoff to logistics

## Technology Stack

**Frontend:**
- React 19.2.3 - UI framework
- Next.js 16.1.6 - React framework with routing
- TypeScript - Static type checking
- Tailwind CSS - Utility-first CSS
- Framer Motion - Animation library
- React Leaflet - Maps integration

**Backend:**
- Next.js API Routes - Serverless backend
- Supabase - Real-time database and auth
- OpenAI API - NLP and embedding models
- node.js runtime - Server-side execution

**Development:**
- ESLint - Code quality
- PostCSS - CSS processing
- Tailwind CSS - Design system

## Performance Optimizations

- Real-time updates via Supabase subscriptions
- Parallel AI module execution for faster analysis
- Image and video compression before upload
- QR code scanning with instant verification
- Database indexing on high-query operations
- Caching strategies for analytics data

## Security Considerations

- Supabase authentication and authorization
- Role-based access control (RBAC) for sellers
- Input validation on all API endpoints
- HTTPS enforcement in production
- Environment variable protection for API keys
- Secure file upload validation
- CSRF protection on state-changing operations

## Deployment

The platform is designed for flexible deployment:

### Vercel Deployment (Recommended)
Each Next.js application can be deployed independently to Vercel:

```bash
# From each application directory
npm run build
vercel
```

### Docker Deployment
Each application includes containerization support:

```bash
# Build individual containers
docker build -t returniq ./returniq
docker build -t seller-dashboard ./seller_dashboard
docker build -t dropoff-store ./dropoff_store

# Run with docker-compose
docker-compose up
```

### Environment-Specific Configuration
Support for multiple deployment environments:
- Development (localhost:3000, 3001, 3002)
- Staging (AWS/GCP resources)
- Production (Vercel or self-hosted)

## Contributing

When contributing to ReturnIQ:

1. Ensure all applications start successfully with `npm run dev`
2. Follow TypeScript strict mode
3. Add types for all new functions
4. Test changes across all three applications
5. Update this README if adding major features
6. Use descriptive commit messages

## License

Proprietary - ReturnIQ Is proprietary software. All rights reserved.

## Support

For support, feature requests, or bug reports, contact the development team at support@returniq.io

## Roadmap

**Planned Features:**
- Mobile app for customers and kirana partners
- Advanced ML model training with historical return data
- Integration with major payment gateways
- Blockchain-based return verification for high-value items
- GraphQL API alongside REST endpoints
- Advanced analytics dashboards with predictive modeling
- Reverse logistics optimization with route tracking
- Multi-language support for global expansion

## Version History

**v0.1.0** (Current)
- Initial public release
- Core AI engine with 6 analysis modules
- Seller dashboard with real-time tracking
- Kirana partner integration
- Resale engine and exchange recommendations

## Acknowledgments

ReturnIQ is built with modern web technologies and leverages cutting-edge AI models from OpenAI and computer vision libraries for intelligent return processing at scale.

---

**Last Updated:** February 24, 2026
