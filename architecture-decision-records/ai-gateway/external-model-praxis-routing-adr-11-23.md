# Open Data Hub - Architecture Decision Record: Routing External Models through Praxis

|                |            |
| -------------- | ---------- |
| Date           | 2026-11-23 |
| Scope          | Models-as-a-Service (MaaS), AI Gateway, External Models |
| Status         | Draft |
| Authors        | TBD |
| Supersedes     | N/A (amends [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/165) — control-plane / ExtProc split; see the amendment note under What) |
| Superseded by: | N/A |
| Tickets        | N/A |
| Other docs:    | Companion: [Routing MaaS-published KServe models through Praxis](https://bartoszmajsak.github.io/kserve-praxis-integration/) (Approved, 2026-11-20); [ai-gateway-controller DESIGN.md](https://github.com/opendatahub-io/ai-gateway-controller/blob/main/DESIGN.md); [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/165) (control-plane / ExtProc split — amended by this ADR, see What) |

## What

The data plane moves from Gateway API on Istio to Praxis. This decision covers how an `ExternalModel` that maps to one or more `ExternalProvider`s is served in that setup: what the control plane publishes about the model, which component writes its routing, and what users write. What the control plane publishes is a model-keyed routing entry in the tenant's Praxis `Proxy`, matched by the request's `model` field and carrying the model's provider bindings; its semantics are specified under How, and the Praxis schema that carries them is an open question.

Users keep writing `ExternalModel` and `ExternalProvider`. `ai-gateway-controller` remains the control-plane owner (reconciler) of those objects. The per-model `HTTPRoute` and Envoy route-reselection path go away. Routing (including multi-provider selection and credential injection) moves into the tenant's Praxis `Proxy` configuration. The `ModelProvider` API can be adopted later without a user-facing change [unverified — see Open Questions].

**API ownership, per object.** `ExternalModel` is served under the `maas.opendatahub.io/v1alpha1` API group; its types are defined in the MaaS repository (`maas-controller/api/maas/v1alpha1`, per that repository's CRD inventory). This ADR keeps `ai-gateway-controller` as the reconciler of `ExternalModel`: the API type is defined in the MaaS repository while the reconciler is `ai-gateway-controller` — a split carried over from the seed draft [unverified]. `ExternalProvider` does not appear in that CRD inventory; its API group is not established by the sources available to this draft [unverified].

**HTTPRoute removal and provider egress (SE/DR) are separate.** Today Istio `ServiceEntry` / `DestinationRule` own TLS origination, SNI, optional CA, and mesh-external allowlisting for third-party providers. If Praxis dials those providers itself, **Praxis must own TLS / SNI / CA / egress** — a larger dependency than dropping the HTTPRoute. That requirement is called out explicitly below; it is not assumed to be free.

**Amends [ODH-ADR-MS-0005](https://github.com/opendatahub-io/architecture-decision-records/pull/165) (control-plane / ExtProc split).** This ADR does not supersede MS-0005 wholesale; it amends the following provisions as they apply to external models:

* Per-model `HTTPRoute` creation (`external-model-<name>`) parented to the tenant Gateway — removed, replaced by model-field routing in the tenant Praxis `Proxy`.
* The Envoy route-reselection duty — `praxis-extproc` clearing the Envoy route cache so Envoy reselects the per-model `HTTPRoute` — removed for external models.
* Contingent: the content-addressed routing overlay and the tenant-local ExtProc duties (`intelligent_route`, `credential_inject`) — their fate is an open question; if they are removed, this amendment extends to those provisions as well.
* Not amended here: the provider-egress provisions (provider `Service`, `ServiceEntry` / `DestinationRule`) — their fate is a separate decision (see Open Questions).

## Why

The move to Praxis removes the per-model HTTPRoute. The companion KServe / MaaS ADR defines what MaaS and KServe do once it is gone: MaaS writes routing into the tenant Proxy. External models still create an HTTPRoute (`external-model-<name>`) today and rely on Envoy to reselect that route after ExtProc chooses a provider (details and provenance under "Today" below). Leaving them on Gateway API while KServe models move to Praxis would split the tenant dataplane: one front door, two routing systems, and policies that still attach to routes for only half the models.

[`gateway-controller`](https://github.com/praxis-proxy/gateway-controller) is not an ingress controller. It configures a Praxis proxy behind the platform's existing ingress. A Gateway can still be the entry point and forward all traffic to Praxis. **The per-model HTTPRoute is removed.** Praxis routes on the `model` field of the request body, and ["no route is ever written"](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md?plain=1#L311).

### Today: who does what, and why

> **Provenance.** The seed draft this ADR was restructured from was truncated partway through its "Today" section (see Open Questions); everything after that point was unavailable. The current-behavior claims below are carried over from the available seed material and could not be confirmed against the linked sources while revising this draft, so each is marked **[unverified]**. The one claim confirmable from a source available to this revision — the API group of `ExternalModel` — is noted inline.

- The user writes `ExternalModel` and `ExternalProvider` in the tenant namespace. `ExternalModel` names the client-facing model and binds providers (`targetModel`, `apiFormat`, `path`, weights, optional auth overrides) [unverified]. Backend facts live on those specs (`ExternalProvider.spec.endpoint`, etc.) [unverified] — there is no KServe-like status contract to discover them.
- **API groups.** `ExternalModel` is served under `maas.opendatahub.io/v1alpha1`, with types in `maas-controller/api/maas/v1alpha1` — confirmed against the MaaS repository's CRD inventory (the ownership statement is under What). `ExternalProvider` is absent from that inventory, and its API group is [unverified].
- **`ai-gateway-controller`** watches those CRs (plus Secrets, Services, `AITenant`) [unverified]. For a Praxis-selected, Active tenant [unverified] it:
  - Publishes a content-addressed **routing overlay** consumed by tenant-local ExtProc (`intelligent_route`, `credential_inject`) [unverified].
  - Creates a per-model **HTTPRoute** (`external-model-<name>`) parented to the tenant Gateway from `AITenant.status.gatewayRef` [unverified].
  - Creates provider **Service** + Istio **ServiceEntry** / **DestinationRule** for the external HTTPS hop (TLS `SIMPLE`, SNI = provider hostname, optional CA, per-tenant DR isolation in a shared Gateway namespace) [unverified].
  - Writes `status.httpRouteName` (intended for consumers — MaaS; see Open Questions) [unverified].
- **`praxis-extproc`** runs as ExtProc on the Gateway: reads the body model name, selects a provider, injects credentials from projected Secrets, sets selection headers, and clears the Envoy route cache so Envoy reselects the per-model `HTTPRoute` [unverified].

## Goals

* Serve `ExternalModel`s on the tenant's Praxis data plane, so KServe-published and external models share one front door and one routing system.
* Keep the user-facing API unchanged: users continue to write `ExternalModel` and `ExternalProvider` in the tenant namespace.
* Keep `ai-gateway-controller` as the control-plane owner (reconciler) of `ExternalModel` / `ExternalProvider`; see the API-ownership note under What.
* Move routing for external models — including multi-provider selection and credential injection — into the tenant's Praxis `Proxy` configuration.
* Remove the per-model `HTTPRoute` (`external-model-<name>`) and the Envoy route-reselection path for external models.
* Keep `ModelProvider` API adoption deferred and decoupled from this routing move (timing and compatibility evidence: Open Questions).

## Non-Goals

* Deciding provider egress — the fate of the Istio `ServiceEntry` / `DestinationRule` path (TLS origination, SNI, optional CA, mesh-external allowlisting). HTTPRoute removal and provider egress are separate decisions; this ADR only calls out the dependency.
* Deciding what MaaS and KServe do once the per-model `HTTPRoute` is gone — that is the companion ADR's scope.
* Adopting the `ModelProvider` API now — it can be adopted later without a user-facing change [unverified]; see Open Questions.
* Replacing the platform ingress, or turning `gateway-controller` into an ingress controller — a Gateway can remain the entry point and forward all traffic to Praxis.
* Changing the user-facing API — users keep writing the same objects.

## How

`ai-gateway-controller` remains the control-plane owner of `ExternalModel` and `ExternalProvider` and writes their routing — including multi-provider selection and credential injection — into the tenant's Praxis `Proxy` configuration, the same `Proxy` into which MaaS writes KServe-model routing per the companion ADR. The platform Gateway remains the entry point and forwards all traffic to the tenant's Praxis proxy; `gateway-controller` configures that proxy behind the existing ingress, and no route is ever written. Praxis routes on the `model` field of the request body. The per-model `HTTPRoute` (`external-model-<name>`) and the Envoy route-reselection path go away; what users write does not change.

### What is written into the Proxy for an external model

For each `ExternalModel`, `ai-gateway-controller` writes one model-keyed routing entry into the tenant `Proxy`, derived from the `ExternalModel`'s provider bindings and the bound providers' backend facts as described under Today:

* **Selection.** The entry is selected when the request body's `model` field matches the `ExternalModel`'s client-facing model name — the same field Praxis routes on.
* **Provider set.** The entry enumerates the bound providers, each with its per-provider binding: backend endpoint, `path`, `targetModel`, `apiFormat`, weight, and optional auth override.
* **Multi-provider selection.** Selection among the bound providers follows the weights.
* **Credential injection.** Credentials are injected for the selected provider (sourcing and scoping are Open Questions).

The precise Praxis `Proxy` schema that carries these semantics — in particular whether it can express weighted multi-provider selection and per-provider credential injection — is not established by any source cited in this draft and is tracked as an open question (see Open Questions).

### Proxy ownership: two writers, one object

The tenant `Proxy` has two writers: MaaS writes the routing entries for the KServe-published models it publishes (companion ADR), and `ai-gateway-controller` writes the entries for external models (this ADR). Ownership is per routing entry, keyed by the model the entry serves: each writer owns the entries for its own model class and does not modify the other writer's entries. The two entry sets are disjoint unless a KServe-published model and an external model claim the same client-facing model name.

How that partition is enforced — the RBAC that scopes each writer to its owned entries, how conflicts on concurrent writes are detected and resolved, and how a key collision between the two entry sets is handled — is an open question (see Open Questions).

### Target-state topology

```mermaid
flowchart TB
    subgraph CP["Control plane"]
        AGC["ai-gateway-controller<br/>(reconciler of ExternalModel / ExternalProvider)"]
        MAAS["MaaS (maas-controller)"]
        GC["gateway-controller"]
    end

    subgraph TN["Tenant namespace"]
        CR["ExternalModel + ExternalProvider<br/>(written by the tenant user; API unchanged)"]
    end

    subgraph DP["Tenant Praxis data plane"]
        PROXY["Tenant Proxy configuration<br/>(model-keyed routing entries)"]
        PP["Praxis proxy<br/>(routes on the request body model field)"]
    end

    USER["Tenant user"] --> CR
    CR -->|"watched by"| AGC
    AGC -->|"write path 1: external-model routing entries<br/>(multi-provider selection, credential injection)"| PROXY
    MAAS -->|"write path 2: KServe-model routing entries (companion ADR)"| PROXY
    GC -->|"configures the proxy behind the existing ingress;<br/>no route is ever written"| PP
    PROXY -.->|"carries the routing the proxy serves"| PP
    CLIENT["API client"] --> GW["Platform Gateway (entry point)"]
    GW -->|"forwards all traffic"| PP
    PP -->|"provider egress: TLS / SNI / CA owner - Open Question 1"| PROV["External providers"]
```

Not shown: `praxis-extproc` (runs as ExtProc on the Gateway today; its target-state role is Open Question 4) and the per-model `HTTPRoute` (removed by this decision). Provider egress — TLS / SNI / CA / allowlisting currently owned by Istio `ServiceEntry` / `DestinationRule` — is labeled on the provider edge because its target-state owner is Open Question 1.

### Rollout, rollback, and cleanup

* **Migration is per tenant.** A tenant's external models move to the Praxis dataplane only when that tenant is served by Praxis — the tenant-level gate the controller is described as using today (see Today; provenance flagged there). Switchover is therefore per tenant, not all-or-nothing. Whether that gate is per-tenant opt-in or changed by upgrade is an open question.
* **Rollback is per tenant.** A tenant whose Praxis routing falls short must be restorable to the Gateway API path — the per-model `HTTPRoute` and Envoy route reselection — for that tenant. Whether the legacy path is retained in the controller until Praxis routing is proven, and for how long, is an open question.
* **Cleanup has a named owner per object.** The per-model `HTTPRoute` (`external-model-<name>`) is created by `ai-gateway-controller` today, so its deletion at switchover is owned by the same controller. Cleanup of the routing overlay and `praxis-extproc` follows their fate (Open Questions). Cleanup of the provider `Service` / `ServiceEntry` / `DestinationRule` follows the separate egress decision (Open Questions).

## Open Questions

Status is Draft. These questions are carried explicitly, each with the owner who should answer it; they must be resolved (or the ADR revised accordingly) before this record moves to Accepted.

1. **Provider egress and TLS ownership.** If Praxis dials third-party providers itself, it must own TLS origination, SNI, optional CA, and mesh-external allowlisting that Istio `ServiceEntry` / `DestinationRule` own today — a larger dependency than dropping the `HTTPRoute`. Which component owns external-provider egress in the Praxis setup, and where is that decided? *(Owner: AI Gateway and gateway-controller owners.)*
2. **`status.httpRouteName` replacement.** The controller writes `status.httpRouteName` today, intended for consumers (MaaS). What replaces it for those consumers once the per-model `HTTPRoute` is removed? *(Owner: MaaS / maas-controller owner.)*
3. **Credential injection mechanism.** Today `praxis-extproc` injects provider credentials from projected Secrets. How are credentials sourced and scoped once credential injection moves into the Praxis `Proxy` routing? *(Owners: AI Gateway and Praxis owners.)*
4. **Routing overlay and ExtProc fate.** Does the content-addressed routing overlay (consumed by tenant-local ExtProc for `intelligent_route` and `credential_inject`) remain in any form once routing moves into the `Proxy`, or is it fully replaced — and does `praxis-extproc` keep any role? This also sets the final scope of the ODH-ADR-MS-0005 amendment. *(Owner: ai-gateway-controller owner.)*
5. **Praxis capability gap.** Does the Praxis `Proxy` (gateway-controller API) support weighted multi-provider selection and per-provider credential injection for a single model entry? No source cited in this draft establishes this, and the companion ADR's KServe case does not cover it; if these are roadmap rather than current capabilities, external-model serving on the Praxis dataplane depends on them landing. *(Owner: gateway-controller owners.)*
6. **Proxy multi-writer enforcement.** How is the per-entry ownership partition (see How) enforced — what RBAC scopes each writer to its owned entries, how are concurrent-write conflicts detected, and how is a key collision between a KServe-published model and an external model with the same client-facing name handled? *(Owners: MaaS, gateway-controller, and AI Gateway owners.)*
7. **`ModelProvider` adoption timing and compatibility.** When, and whether, to adopt the `ModelProvider` API — and what evidence supports the claim that it can be adopted later without a user-facing change (currently [unverified]). *(Owner: AI Gateway API owner.)*
8. **Target release.** Which release does this land in? *(Owner: MaaS / AI Gateway component owner.)*
9. **Rollout mechanics.** Is per-tenant switchover opt-in or upgrade-changing? Is the Gateway API path (per-model `HTTPRoute`, Envoy reselection, overlay) retained in the controller so a tenant can be rolled back, and for how long? *(Owner: AI Gateway component owner.)*
10. **Stakeholder sign-off and author attribution.** Authors, key contacts, and sign-off dates for the Stakeholder Impacts table (and this record's Authors / Tickets fields, currently TBD). *(Owner: ADR author.)*
11. **Completeness of this restructuring.** The seed draft this ADR was restructured from was truncated partway through its "Today" section, and everything after that point was unavailable — including the explicit provider-egress callout, the MaaS consumer details, and the elaboration of what the control plane publishes about the model, which the seed says appear "below". Can the author supply the complete seed draft so this ADR can be reconciled against it? *(Owner: ADR author.)*

## Alternatives

**Chosen — write external-model routing into the tenant's Praxis `Proxy`** (see How). The whole tenant dataplane — KServe-published and external models — gets one front door and one routing system. Tradeoff: external-model serving now depends on Praxis providing weighted multi-provider selection and per-provider credential injection — capabilities not established by any source cited in this draft (the companion ADR's KServe case does not cover them; tracked as an open question) — and on a specified ownership partition between the two `Proxy` writers, and on resolving the provider-egress question.

**Do nothing — keep external models on Gateway API** (per-model `HTTPRoute`, Envoy route reselection, ExtProc provider selection) while KServe models move to Praxis. The tradeoff rules it out: a split tenant dataplane — one front door, two routing systems, and policies that still attach to routes for only half the models.

**Make Praxis the ingress** — replace the platform Gateway with the Praxis proxy as the front door. Ruled out: `gateway-controller` is not an ingress controller; it configures a Praxis proxy behind the platform's existing ingress. The Gateway stays the entry point and forwards all traffic to Praxis.

**Adopt the `ModelProvider` API now**, instead of keeping `ExternalModel` / `ExternalProvider`. Deferred rather than rejected: the API is claimed to be adoptable later without a user-facing change [unverified]; if that claim holds, adopting now is not required to move the data plane, and coupling an API migration to the routing move adds avoidable risk. If it does not hold, the deferral rationale weakens and adoption should be revisited (see Open Questions).

## Security and Privacy Considerations

* **Provider credentials.** Today `praxis-extproc` injects provider credentials from projected Secrets on the Gateway. Under this decision, credential injection moves into the tenant's Praxis `Proxy` routing; how Praxis sources and scopes those credentials is not specified in the seed draft and is recorded as an Open Question.
* **TLS / SNI / CA and egress for provider traffic.** Today Istio `ServiceEntry` / `DestinationRule` own TLS origination (TLS `SIMPLE`), SNI = provider hostname, optional CA, mesh-external allowlisting, and per-tenant `DestinationRule` isolation in a shared Gateway namespace for the external HTTPS hop. If Praxis dials providers itself, it must own TLS / SNI / CA / egress — that must be designed explicitly; it is not assumed to be free.
* **Proxy write paths.** Two controllers write the tenant `Proxy` (MaaS and `ai-gateway-controller`). The per-entry ownership partition under How bounds what each writer can affect; the RBAC that enforces it and the handling of concurrent writes are an Open Question.

## Risks

* **Provider egress / TLS dependency.** Praxis owning TLS / SNI / CA / egress is a larger dependency than dropping the `HTTPRoute`; if egress ownership is left unresolved it can block external-model serving on the Praxis dataplane.
* **Capability gap.** No source cited in this draft establishes that the Praxis `Proxy` supports weighted multi-provider selection or per-provider credential injection. Multi-provider selection, credential injection, and selection-header handling that `praxis-extproc` performs today must be equivalently provided by the routing written into the `Proxy`; if they are roadmap items, external-model serving is blocked until they land.
* **Proxy multi-writer conflicts.** MaaS and `ai-gateway-controller` both write the tenant `Proxy`; if the per-entry ownership partition is not enforced (RBAC, conflict detection), concurrent writes can drop or corrupt routing.
* **Rollout and rollback.** Per-tenant switchover mechanics (opt-in vs upgrade), retention of the legacy Gateway API path for rollback, and cleanup of removed routes are unresolved (see How — Rollout, rollback, and cleanup).
* **Split dataplane.** Leaving external models on Gateway API while KServe models move to Praxis leaves one front door with two routing systems and policies attached to routes for only half the models.
* **Consumer breakage.** Consumers of `status.httpRouteName` (MaaS) lose their handle when the per-model `HTTPRoute` goes away; no replacement is specified in this draft.

## Stakeholder Impacts

| Group | Key Contacts | Date | Impacted? |
| ----- | ------------ | ---- | --------- |
| AI Gateway (`ai-gateway-controller`, `praxis-extproc`) | TBD | TBD | Yes — control-plane owner (reconciler) of `ExternalModel` / `ExternalProvider`; `HTTPRoute` / Envoy-reselection path goes away; becomes one of two writers of the tenant `Proxy` |
| MaaS (`maas-controller`) | TBD | TBD | Yes — consumer of `status.httpRouteName`; writes KServe-model routing into the same tenant `Proxy` per the companion ADR (co-writer; see How — Proxy ownership) |
| Praxis / `gateway-controller` | TBD | TBD | Yes — configures the tenant proxy that external-model routing is written into; the capability gap (weighted multi-provider selection, per-provider credentials) lands on this component |
| External model users (tenant users) | TBD | TBD | Yes — API unchanged (`ExternalModel` / `ExternalProvider`); serving moves to the Praxis dataplane |

## References

* [Routing MaaS-published KServe models through Praxis](https://bartoszmajsak.github.io/kserve-praxis-integration/) — companion ADR (Approved, 2026-11-20)
* [ai-gateway-controller DESIGN.md](https://github.com/opendatahub-io/ai-gateway-controller/blob/main/DESIGN.md)
* [ODH-ADR-MS-0005 — control-plane / ExtProc split](https://github.com/opendatahub-io/architecture-decision-records/pull/165) — amended by this ADR; see What
* [praxis-proxy/gateway-controller](https://github.com/praxis-proxy/gateway-controller)
* [gateway-controller API design — "no route is ever written"](https://github.com/praxis-proxy/gateway-controller/blob/f6a12554d9294130010ed16abea775657914bb6f/docs/design/api.md?plain=1#L311)
* MaaS repository CRD inventory (`maas-controller/api/maas/v1alpha1`) — defines `ExternalModel` under `maas.opendatahub.io/v1alpha1`