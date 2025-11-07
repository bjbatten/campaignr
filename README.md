# Campaignr - Multi-Tenant SaaS Boilerplate

## Architecture Decisions

### Multi-Tenancy Strategy
- **Shared Schema with Discriminator**: Chosen for simplicity and cost-efficiency
- **Row-Level Security**: Postgres policies provide defense-in-depth
- **Trade-offs**: Considered schema-per-tenant (better isolation) vs shared 
  (easier maintenance). Chose shared for typical B2B SaaS workload.

### Security Layers
1. Application-level scoping (ActiveRecord default_scope)
2. Authorization policies (Pundit)
3. Database constraints (RLS policies)
4. Request middleware (tenant context injection)

### Key Patterns
- **Service Objects**: Keep controllers thin, business logic testable
- **Result Monad**: Explicit success/failure handling
- **Current Context**: Thread-safe tenant scoping
- **Policy Objects**: Centralized authorization logic
```

---
