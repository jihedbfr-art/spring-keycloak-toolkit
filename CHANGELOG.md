# Changelog

## 0.1.2

First version meant for Maven Central under `io.github.jihedbfr-art`. Since 0.1.1:

- `KeycloakRealmRoleConverter` ignores `realm_access` and `resource_access` claims that are not objects, and role values that are not non-blank strings, instead of failing or turning them into authorities.
- `ProblemDetailAuthenticationEntryPoint` adds `WWW-Authenticate: Bearer` to its 401 answers when no such header is present yet.
- CI: GitHub Actions pinned by commit, a compatibility matrix (Spring Boot 4.1.0, 4.0.7 and 3.5.16 on Java 17 and 21 against Keycloak 26.7.1), a consumer lab with JWT boundary tests (`examples/resource-server`), and a release workflow for Central.

JitPack coordinates (`com.github.jihedbfr-art`, tag `v0.1.1`) keep working; the Central coordinates are the ones to use from now on, once 0.1.2 is published.

## 0.1.1 — 2026-09-08

Re-tagged release: the `v0.1.0` git tag was cut before the package rename from
`com.jihedapps.keycloak` to `io.github.jihedbfr_art.keycloak`, so JitPack was still serving the
old package under that tag. No functional changes — `v0.1.1` points at the current `main`, with
the correct package name, the license text fix, and the Maven coordinates clarification.

## 0.1.0 — 2026-07-17

First release.

- `KeycloakRealmRoleConverter`: maps `realm_access.roles` and `resource_access.<clientId>.roles`
  from a Keycloak JWT into `SimpleGrantedAuthority`, configurable prefix (default `ROLE_`).
- Auto-configuration registering a `JwtAuthenticationConverter` wired to the converter — zero
  config needed in the common case.
- `ProblemDetailAuthenticationEntryPoint` and `ProblemDetailAccessDeniedHandler`: RFC 7807 bodies
  for 401/403, exposed as beans, not auto-wired into the filter chain.
