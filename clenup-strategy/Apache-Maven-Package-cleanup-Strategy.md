## 2. Version Categorization

### Snapshot Versions (`1.2.3-SNAPSHOT`)
- Temporary builds for internal testing.
- Retain for no longer than 30 days or a fixed number of the most recent builds (e.g., 10).

### Release Versions (`1.2.3`)
- Stable packages for end users.
- Retain all versions, or under strict constraints, only the last *N* versions of each major release.

## 3. Retention Policy

| Version Type       | Retention Criteria                                        | Duration / Quantity                     |
|--------------------|-----------------------------------------------------------|-----------------------------------------|
| **SNAPSHOT**       | Delete if older than *X* days or if there are > *N* items | 30 days or last 10 builds               |
| **Minor Releases** | Keep the last *M* versions in each major release          | *M* = 5                                 |
| **Major Releases** | Keep all, or archive (move to a separate repository)      | Permanent, or move to a dedicated archive repo |
