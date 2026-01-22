<!-- 
SYNC IMPACT REPORT
=================
Version Change: 1.0.0 → 1.1.0 (MINOR - Authentication reinforcement + shipping partner update)

Modified Principles:
- V. Security & Data Protection: ENHANCED - authentication hardening (MFA mandatory for staff, OAuth2 option for users, session security)

Removed Items:
- Removed: FEDEX DZ from shipping partners (replaced with local-only partners: CCP, DPD)

Templates Requiring Updates:
- ✅ plan-template.md (Authentication Check section aligns with reinforced Principle V)
- ✅ tasks-template.md (Auth tasks now include MFA, OAuth2 integration tests)

Follow-up TODOs: None
-->

# Ecommerce DZ Constitution
An enterprise-grade ecommerce platform designed for the Algerian market, prioritizing test-driven development, mobile responsivity, scalability, and local market compliance.

## Core Principles

### I. Test-First Development (NON-NEGOTIABLE)
Every feature must follow Test-Driven Development (TDD): test specification written and approved first → implementation follows → tests pass. This applies to unit tests (>85% coverage), integration tests (all APIs), and end-to-end tests (critical user journeys). Test failures block PRs. Performance and accessibility tests are mandatory for frontend features.

**Rationale**: Ensures reliability, reduces production bugs, enables confident refactoring, and creates executable documentation.

### II. Mobile-First Responsive Design
All UI must be designed mobile-first (starting from 375px viewport), then progressively enhanced for tablets (768px) and desktops (1920px). Touch targets ≥48px. All features must work on 4G and 3G networks (simulated in tests). Support Arabic/French text rendering with proper RTL/LTR handling.

**Rationale**: 70%+ of Algerian users access via mobile. Critical for market penetration and user retention.

### III. Scalability & Performance Standards
- Frontend: Lighthouse score ≥85. Core Web Vitals: LCP <2.5s, FID <100ms, CLS <0.1
- Backend: Response time <200ms p95 (cached), <500ms p95 (uncached). Support 10K concurrent users
- Database: Query response <100ms p99. Automatic scaling with load balancing required
- CDN required for static assets and image optimization (WebP + AVIF formats)

**Rationale**: Ensures platform remains responsive during peak traffic (holidays, sales events) and delivers excellent UX across network conditions.

### IV. Algerian Market Compliance
- **Payment**: Support local payment methods (Edahabia, CCP transfer, cash-on-delivery). DZD currency primary
- **Language**: Full support for Arabic (Darja dialect), French, and English with context-aware UI
- **Localization**: VAT rules per Algerian law, local shipping zones, local customer support hours (UTC+1)
- **Data**: All customer data must reside in Algeria (CNAS compliance). GDPR not required but CCPA-style privacy controls mandatory
- **Contact**: Include WhatsApp/Viber in addition to email for customer support

**Rationale**: Legal compliance and market adaptation for maximum user trust and conversion rates.

### V. Security & Data Protection (Enhanced Authentication Focus)
- HTTPS mandatory for all endpoints. TLS 1.2+
- **Authentication**: Passwords hashed with bcrypt (12+ rounds). No plaintext storage. OWASP password rules enforced (min 12 chars, mixed case, number, symbol)
- **Session Management**: JWT tokens with 1-hour expiry + refresh tokens (7 days). Secure HttpOnly cookies for tokens (CSRF protection via SameSite=Strict). Session invalidation on logout across all devices
- **Multi-Factor Authentication**: MFA mandatory for admin/staff accounts (TOTP or U2F key). Optional 2FA for customer accounts with sensitive transactions (high-value orders)
- **OAuth2 Integration**: Support OAuth2 login (Google, Facebook) as optional convenience, but require email verification. Never skip password setup entirely
- **Rate Limiting**: 100 requests/minute per IP (API), 5 failed logins per 15 min (locks account 30 min), 10 MFA failures = account lockdown
- **PCI-DSS Compliance**: For payment flows (third-party processor only). Zero card storage on own infrastructure
- **API Security**: API keys issued per integration, rotated every 90 days. IP whitelist for admin APIs. Request signing for sensitive operations
- **Audit & Monitoring**: Weekly automated vulnerability scans (Snyk/npm audit). Monthly penetration testing. Real-time alert on failed auth attempts >20/hour

**Rationale**: Protects customer data and financial information. Builds trust in emerging market.

### VI. Observability & Monitoring
Structured logging (JSON format) with fields: timestamp, level, service, userId, requestId, message. Error tracking (Sentry or similar) for all exceptions. Performance monitoring (New Relic/Datadog) for critical paths. Uptime monitoring with 99.5% SLA target. Daily logs retention 30 days, audit logs 1 year.

**Rationale**: Enables rapid incident response and data-driven optimization.

### VII. API-First Architecture
Backend exposes REST/GraphQL APIs (not tightly coupled to frontend). API versioning (v1, v2...). All APIs documented (OpenAPI/Swagger). Clear contracts (request/response schemas). Frontend consumes via standardized SDK. Mobile apps, web, and admin dashboards all use same APIs.

**Rationale**: Enables independent scaling, third-party integrations, and future multi-platform expansion.

## Algerian Market Compliance & Localization

**Payment Methods**:
- Edahabia (card payments): Primary. Integrate via local provider (e.g., SATIM)
- CCP Transfer: For bank customers. Auto-confirmation via IBAN
- Cash-on-Delivery (COD): Supported in all wilayas. Default shipping method
- Digital wallets: WhatsApp Pay (when available in DZ)

**Shipping & Logistics**:
- Cover all 58 wilayas. Zone-based pricing (coastal vs. interior)
- Partner with local couriers (CCP, DPD)
- Real-time tracking integration. SMS/WhatsApp notifications

**Language & Cultural Adaptation**:
- Primary: French (80% of users). Arabic (20%) and English (expat option)
- Darja (Algerian Arabic) support for chat/support (not formal Arabic)
- Date format: DD/MM/YYYY. Number format: . as thousands, , as decimal (European)
- No imagery with pork, alcohol, or non-halal food prominently featured

**Legal & Regulatory**:
- VAT (18% standard, 9% reduced) calculated per Algerian tax code
- Refund window: 14 days max (consumer protection law). Restocking fee: 5%
- Data residency: All databases and backups must stay in Algeria (CNAS requirement)
- Terms of Service: Comply with Algerian e-commerce regulations (CNAS guidelines)

## Performance & Scalability Standards

| Metric | Target | Testing |
|--------|--------|---------|
| Page Load (LCP) | <2.5s | Lighthouse, 4G throttle |
| API Response (p95) | <200ms cached, <500ms live | Load test 10K users |
| Database Query (p99) | <100ms | Query analysis, indexing review |
| Lighthouse Score | ≥85 | Every deployment |
| Mobile Lighthouse | ≥80 | Every deployment |
| Uptime | 99.5% | Hourly monitoring |
| Image Optimization | WebP/AVIF fallback | Automated compression |
| Bundle Size (JS) | <200KB gzip | Build analysis tools |

**Scaling Approach**:
- Horizontal scaling: Stateless API servers behind load balancer
- Database: Read replicas for reporting, write master for transactions
- Caching: Redis for sessions/carts, CDN for static assets
- Auto-scaling: Trigger at 70% CPU, cool down 5 min

## Security & Data Protection Requirements

**Authentication & Authorization**:
- JWT tokens with 1-hour expiry + refresh tokens (7 days)
- CORS restricted to known domains only
- Role-based access: Admin, Vendor, Customer, Guest
- 2FA optional for high-value accounts (future)

**Data Encryption**:
- HTTPS/TLS 1.2+ for all traffic
- Password hashing: bcrypt (12+ rounds)
- Sensitive fields (SSN if collected, full card number): Never stored, encrypted in transit
- API keys: Rotated every 90 days

**Compliance Monitoring**:
- Weekly automated vulnerability scans (Snyk/npm audit)
- Monthly penetration testing (security agency)
- GDPR-style privacy controls (even if not required)
- Audit logs for admin actions (1-year retention)

## Testing Strategy & Coverage

**Unit Tests** (Target: >85% coverage):
- All business logic (calculations, validation, transformations)
- Error handling and edge cases
- Framework: Jest (Node.js/React), pytest (Python backend)

**Integration Tests**:
- API endpoint contracts (request → response validation)
- Database operations (CRUD cycles)
- Third-party integrations (payment, shipping APIs)
- Framework: Supertest (API), database fixtures

**End-to-End Tests** (Critical journeys only):
- User registration & login
- Product search & filtering
- Cart operations & checkout
- Payment processing (sandbox)
- Order confirmation & tracking
- Framework: Playwright (cross-browser, mobile emulation)

**Performance Tests**:
- Load testing: 10K concurrent users, 30-minute duration
- Soak testing: Gradual ramp-up to detect memory leaks
- Tools: K6, Apache JMeter

**Accessibility Tests**:
- WCAG 2.1 AA compliance (all UI)
- Screen reader compatibility (NVDA/JAWS)
- Keyboard navigation (Tab, Enter, Escape)
- Color contrast ≥4.5:1

**Browser & Device Coverage**:
- Desktop: Chrome, Firefox, Safari (latest 2 versions)
- Mobile: iOS 14+, Android 8+ (Chrome/Samsung Internet)
- Tablet: iPad (iOS 14+), Android tablets

## Development Workflow & Quality Gates

**PR Requirements** (No merge without all checks):
1. Tests pass (unit, integration, E2E for changed features)
2. Code review approval (2 reviewers for backend, 1 for frontend)
3. Lighthouse score unchanged or improved
4. Zero security vulnerabilities (Snyk report)
5. Test coverage >85%

**Deployment Checklist**:
- [ ] All tests passing in CI
- [ ] Performance benchmarks met
- [ ] Security audit cleared
- [ ] Rollback plan documented
- [ ] Monitoring alerts configured

**Versioning**: Semantic versioning (MAJOR.MINOR.PATCH)
- MAJOR: Breaking API changes, major features
- MINOR: New features, backward-compatible additions
- PATCH: Bug fixes, security patches

## Governance

**Constitution Authority**: This document supersedes all other guidelines. Any conflict must be escalated to the project lead.

**Amendment Process**:
1. Propose change with rationale (GitHub issue)
2. Technical review (team discussion)
3. Update constitution with new version
4. Update dependent templates (plan, spec, tasks templates)
5. Communicate change in release notes

**Compliance Verification**:
- Every PR must reference which principle(s) it addresses
- Weekly checklist review (automated if possible)
- Quarterly full audit of compliance

**Guidance Files**:
- Development: See `.specify/templates/` for plan, spec, tasks templates
- Runtime: See root documentation (README.md) for setup and deployment

**Version**: 1.1.0 | **Ratified**: 2026-01-22 | **Last Amended**: 2026-01-22
