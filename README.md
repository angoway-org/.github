<div align="center">
<h1>ZFLEET Fleet Management System</h1>

![ZFLEET Logo](https://github.com/angoway-org/.github-private/blob/main/profile/logo-composed.png)

**Next-Generation Fleet Management for African Markets**

[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-In%20Development-yellow.svg)](https://github.com/ZFLEET)
[![Platform](https://img.shields.io/badge/platform-Web%20%7C%20iOS%20%7C%20Android-blue.svg)]()

[Website](https://ZFLEET.ao) · [Documentation](https://docs.ZFLEET.ao) · [Support](mailto:support@ZFLEET.ao)

</div>

---

## About ZFLEET

ZFLEET is a comprehensive, AI-powered Fleet Management System (FMS) designed to revolutionize vehicle fleet operations in Angola and across emerging African markets. We combine cutting-edge technology with practical, cost-effective solutions tailored to local challenges.

### Our Mission

To empower businesses with intelligent fleet management tools that reduce costs by up to 30%, enhance safety, improve operational efficiency, and promote sustainability through data-driven insights.

### Why ZFLEET?

- **AI-Powered Predictive Maintenance** - Machine learning models predict failures before they happen
- **Cost-Effective** - 40-60% more affordable than international competitors
- **Local Expertise** - Built for African infrastructure with offline capabilities
- **User-Friendly** - Intuitive interfaces designed for fleet managers and drivers
- **Enterprise-Grade Security** - GDPR-compliant with multi-tenant isolation
- **Sustainability Focus** - Emissions tracking and fuel optimization

---

## Key Features

### For Fleet Managers
- **Real-Time Tracking** - Monitor all vehicles on interactive maps with live GPS updates
- **Smart Alerts** - Speeding, unauthorized usage, idling, route deviations
- **Task Management** - Assign, track, and optimize driver tasks with proximity-based suggestions
- **Advanced Analytics** - Fuel consumption analysis, maintenance scheduling, custom reports
- **Vehicle Blocking** - Emergency remote immobilization via FMC devices

### For Drivers
- **Mobile App** - View assigned tasks, navigate routes, report issues
- **Integrated Navigation** - Seamless connection with Waze/Google Maps
- **Digital Proof** - Photo uploads for delivery confirmations
- **Real-Time Communication** - Direct messaging with dispatch

### For Business Intelligence
- **Predictive Maintenance** - ML-based failure prediction reduces downtime
- **Route Optimization** - AI-powered routing saves fuel and time
- **Compliance Reporting** - ELD (Electronic Logging Device) compliance for hours-of-service
- **Custom Dashboards** - Tailored KPIs for different stakeholder needs

---

## Technology Stack

### Frontend
```typescript
Next.js 14         // App Router with TypeScript
React 18           // Component library
Tailwind CSS       // Utility-first styling
Zustand            // State management
React Query        // Server state synchronization
React Leaflet & MapCN      // Interactive maps
```

### Backend
```java
SpringBoot         // API framework (TBD)
Go                 // Telemetry service
PostgreSQL         // Relational database
MongoDB            // Telemetry data
Redis              // Caching layer
Elasticsearch      // Search & analytics
```

### Mobile
```js
React Native  // Cross-platform apps
```

### Infrastructure
```yaml
Kubernetes         # Container orchestration
Docker             # Containerization
GitHub Actions     # CI/CD
Prometheus/Grafana # Monitoring
Jenkins            # CI/CD
```

### Integrations
- **Hardware**: FMC 230 telemetry devices, OBD-II sensors
- **APIs**: Google Maps, HERE Maps
- **Real-Time**: Socket.io for live updates

---

## Project Architecture

```
ZFLEET/
├── admin-web/          # Next.js admin dashboard (FSD architecture)
├── driver-mobile/      # Flutter/React Native driver app
├── backend-api/        # FastAPI/Django REST API
├── ml-services/        # Machine learning microservices
├── telemetry-pipeline/ # Real-time data processing
├── documentation/      # Technical docs & specifications
└── infrastructure/     # Kubernetes configs, CI/CD
```

### Architecture Principles
- **Feature-Sliced Design (FSD)** for frontend modularity
- **Microservices** for scalability
- **Multi-Tenancy** with strict data isolation
- **API-First** approach for third-party integrations

---

## Documentation

- **[Development Guide](docs/DEVELOPMENT.md)** - Setup, conventions, best practices
- **[API Reference](docs/API.md)** - Complete REST API documentation
- **[Architecture Overview](docs/ARCHITECTURE.md)** - System design & decisions
- **[Deployment Guide](docs/DEPLOYMENT.md)** - Production setup instructions

---

## Testing

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm run test:coverage

# E2E tests
pnpm run test:e2e
```

See [TESTING.md](docs/TESTING.md) for detailed testing guidelines.

---

### Future Features
- Electric vehicle support
- Blockchain supply chain integration
- Drone delivery integration
- Carbon footprint tracking

---

## Team

**Core Development Team**
- **Laurentino João** - Project Lead
- **Dário Silva** - Lead Frontend Developer & UX Engineer
- **Fernando Vunge** - Lead Backend Engineer
- **Pedro Capitango** - Full-Stack Developer

---

## Contact & Support

- **Website**: [https://ZFLEET.ao](https://ZFLEET.ao)
- **Email**: support@ZFLEET.ao
- **Technical Support**: dario.silva@ZFLEET.ao
- **Sales**: sales@ZFLEET.ao

---

## License

Copyright © 2026 ZFLEET. All rights reserved.

This project is proprietary software. Unauthorized copying, distribution, or modification is prohibited without explicit written permission from ZFLEET.


</div>
