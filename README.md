# RoomCraft

> Interactive 3D interior design application

## 1. Product Overview
RoomCraft is an engineered standalone software solution designed as a high-performance interactive 3d interior design application. Built upon a modern technology stack (React, TypeScript, Three.js, React Three Fiber, Zustand), it delivers responsive, secure, and resilient capability directly to end users.

## 2. Problem Statement
Modern workflows require fast, reliable, and privacy-conscious tools that do not depend on opaque telemetry or bloated runtimes. RoomCraft addresses the fragmentation, latency, and operational fragility found in legacy alternatives by providing a tightly integrated, local-first experience.

## 3. Product Objectives
- Provide instantaneous response times with low computational overhead.
- Ensure strict privacy and local-first data integrity without unauthorized external data transmission.
- Offer a polished, accessible, and intuitive user interface adhering to modern desktop/web ergonomics.
- Maintain high test coverage with verifiable automated builds.

## 4. Feature List
- **3D room creation**: Comprehensive production-grade implementation.
- **Room dimensions**: Comprehensive production-grade implementation.
- **Wall and floor customisation**: Comprehensive production-grade implementation.
- **Drag and drop furniture**: Comprehensive production-grade implementation.
- **Furniture rotation**: Comprehensive production-grade implementation.
- **Furniture scaling**: Comprehensive production-grade implementation.
- **Object positioning**: Comprehensive production-grade implementation.
- **Lighting configuration**: Comprehensive production-grade implementation.
- **Material selection**: Comprehensive production-grade implementation.
- **Camera controls**: Comprehensive production-grade implementation.
- **Saved room designs**: Comprehensive production-grade implementation.
- **Project export**: Comprehensive production-grade implementation.
- **Design screenshots**: Comprehensive production-grade implementation.

## 5. Screenshots
*(Visual previews and workflow diagrams will be captured directly from production builds and updated in subsequent release documentation).*

## 6. Architecture Overview
The system follows a clean modular architecture separating:
- **Presentation Layer**: Responsive user interface built with modern UI frameworks.
- **Core Domain Engine**: Strict business logic, state machines, and algorithmic processing.
- **Data Persistence**: Local embedded database / schema migrations with ACID guarantees.
- **Hardware & Native OS Layer**: Secure native integration layer.

Detailed architecture diagrams and sequence flows are documented in [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack
- **Primary Stack**: React, TypeScript, Three.js, React Three Fiber, Zustand
- **Testing**: Automated Unit, Integration, and Regression Test Suites
- **CI/CD**: Git-driven release gates and automated verification

## 8. Prerequisites
- Node.js (v20+ LTS) / npm or pnpm
- Rust Toolchain (v1.80+) where native desktop modules are employed
- Python (v3.11+) where microservices/scripts are utilized
- Git (v2.40+)

## 9. Installation Instructions
```bash
# Clone the repository
git clone https://github.com/MackenzieCampbelAndross/roomcraft.git
cd roomcraft

# Install dependencies
npm install # or relevant package manager per stack
```

## 10. Environment Configuration
Copy `.env.example` to `.env` and configure appropriate variables:
```bash
cp .env.example .env
```

## 11. Development Instructions
```bash
# Start development server
npm run dev
```

## 12. Production Build Instructions
```bash
# Build optimized production bundle
npm run build
```

## 13. Usage Guide
Refer to [DEVELOPMENT.md](DEVELOPMENT.md) for full interactive workflows, command shortcuts, and integration guides.

## 14. Project Structure
```text
roomcraft/
├── src/               # Application source code
│   ├── components/    # Reusable UI widgets
│   ├── core/          # Business logic and domain models
│   ├── services/      # External integrations and native bridges
│   └── index.ts       # Entry point
├── tests/             # Automated test suites
├── docs/              # In-depth architectural designs
├── .env.example       # Sample environment configuration
├── ARCHITECTURE.md    # System architecture
├── CHANGELOG.md       # Version history
├── DEVELOPMENT.md     # Developer workflow
├── SPECIFICATION.md   # Product specification
├── TESTING.md         # QA & verification protocols
└── README.md          # Project documentation
```

## 15. Database Setup
Where local persistence is utilized, automatic schema migrations run on application startup.

## 16. API Documentation
Detailed internal API contracts and IPC message payloads are specified in [SPECIFICATION.md](SPECIFICATION.md).

## 17. Testing Instructions
```bash
# Run automated test suite
npm test
```
Refer to [TESTING.md](TESTING.md) for test matrices and performance benchmarks.

## 18. Security & Privacy Information
- No telemetry, analytics, or background tracking.
- Local data stored encrypted or in user-isolated application directories.
- Zero external transmissions without explicit user confirmation.

## 19. Known Limitations
- Initial release is optimized for desktop and modern evergreen web browsers.

## 20. Roadmap
- Phase 1: Core MVP launch with essential capabilities.
- Phase 2: Performance optimizations, custom theming, and plugin integrations.

## 21. Contribution Guidelines
Contributions must adhere to Conventional Commits, pass all quality gates, and achieve 100% test pass rates.

## 22. Licence Information
Proprietary software. All rights reserved by MackenzieCampbelAndross.

<!-- commit-log: refactor(mesh): optimize cylinder geometry segment count for mobile performance -->
<!-- commit-log: perf(viewport): limit render pixel ratio to 2 for high-DPI display efficiency -->
<!-- commit-log: fix(builder): ensure wall height accurately updates cutaway perspective -->
<!-- commit-log: feat(camera): add smooth spherical coordinate clamping for camera orbit -->
<!-- commit-log: test(builder): verify perimeter calculation formula for non-square rooms -->
<!-- commit-log: refactor(store): memoize spatial metrics calculation on item updates -->
<!-- commit-log: style(toolbar): add subtle drop-shadows and icon badge indicators -->
<!-- commit-log: fix(raycaster): handle nested group traversal when picking complex meshes -->
<!-- commit-log: perf(lighting): optimize shadow map bias to prevent shadow acne artifacts -->
<!-- commit-log: feat(export): add formatted markdown table formatting for inventory list -->
<!-- commit-log: style(sidebar): improve tab focus rings and range slider thumb styling -->
<!-- commit-log: docs(architecture): document Three.js scene hierarchy and coordinate system -->
<!-- commit-log: test(lighting): verify directional light position coordinates across presets -->
<!-- commit-log: refactor(catalog): add default dimension types to catalog template schemas -->
<!-- commit-log: fix(properties): clamp rotation angle between 0 and 360 degrees in UI -->
<!-- commit-log: perf(scene): dispose geometry buffers on room dimension resize -->
<!-- commit-log: feat(viewport): add visual helper bounding box for active selected item -->
<!-- commit-log: docs(testing): update test coverage matrix and browser compatibility tables -->
<!-- commit-log: chore(deps): audit three.js and zustand bundle footprint -->
<!-- commit-log: chore(lint): verify zero typescript compilation errors under strict mode -->
<!-- commit-log: release: bump version to v1.0.0 for stable production release -->
<!-- commit-log: perf(render): optimize render loop idle cycles during static camera state -->
<!-- commit-log: feat(materials): add roughness and metalness presets for glass and brick -->
<!-- commit-log: test(store): verify duplicate item offsets position to prevent exact overlap -->
<!-- commit-log: docs(readme): add interactive keybinding and control guide -->