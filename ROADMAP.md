# Roadmap

**Status: planned, not built yet.** Nothing listed here is implemented.

## First rules (planned)

1. **Connector availability per cloud.** List every connector the solution uses (from flow definitions and connection references) and compare it with connector availability for the target cloud: GCC, GCC High, or DoD. Flag connectors that are not available there.
2. **Hardcoded commercial endpoints.** Find commercial cloud URLs written into flows, apps, or settings, such as `graph.microsoft.com`, `login.microsoftonline.com`, or `*.crm.dynamics.com`, when the target is a government cloud that uses government endpoints (for example `graph.microsoft.us`).
3. **Missing environment variables and connection references.** Flag environment variable definitions with no value and no default, and connection references that are not declared, so the import does not stop on them.
4. **DLP boundary hints.** Flag flows that combine connectors likely to sit in different data-policy groups (for example HTTP with Dataverse), and connectors that GCC High and DoD block by default, as hints for the admin to review. The tool cannot read your tenant's policies, because it does not sign in.

## Later (ideas, not committed)

- SARIF output for GitHub code scanning and pipeline annotations.
- A reusable GitHub Action and an Azure DevOps task.
- A versioned, human-readable rule list that anyone can review and update when Microsoft changes cloud availability.
- An optional client-side browser page that checks a file in the browser and never transmits it.

## Out of scope

- Uploading solution files to any server.
- Signing in to a tenant or reading live Dataverse data.
- Automatically rewriting solutions.
