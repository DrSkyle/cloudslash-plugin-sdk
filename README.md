# CloudSlash Plugin SDK

[![Go](https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go)](https://go.dev/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](LICENSE)

The Go SDK for building integrations that plug into [CloudSlash Horizon](https://cloudslash.dev).

CloudSlash Core works with generic resource identifiers, properties, and relationships. Provider-specific discovery and enrichment live in plugins, so an AWS, Kubernetes, database, Docker, or internal-platform integration can be developed independently of the core engine.

This repository contains the shared contracts and utilities used by CloudSlash plugins:

- Canonical Resource Names (CRNs) and an in-memory resource graph.
- Plugin manifest parsing and validation.
- Scan helpers for bounded concurrent enrichment and batched node/edge streaming.
- Capability and presentation contracts.
- Privacy checks for public scan data.
- Local gRPC plugin compatibility types and the hosted-plugin gRPC contract.

## Install

Requires **Go 1.26 or newer**.

```bash
go get github.com/DrSkyle/cloudslash-plugin-sdk@latest
```

To scaffold a complete local plugin, install CloudSlash and use its plugin creator:

```bash
cs plugin create my-platform
cd cloudslash-plugin-my-platform
```

The generated project includes a buildable Go module, a plugin manifest, a starter implementation, tests, and an agent-oriented `AGENTS.md` guide. See the [CloudSlash plugin guide](https://docs.cloudslash.dev/) and the [core repository](https://github.com/wearedevilabs/CloudSlash-Core).

## Quick example: build a resource graph

The `shared/crn` package constructs and validates canonical resource identifiers. `shared/scangraph` collects resources and their relationships while a plugin performs discovery.

```go
package main

import (
	"fmt"
	"log"

	"github.com/DrSkyle/cloudslash-plugin-sdk/shared/crn"
	"github.com/DrSkyle/cloudslash-plugin-sdk/shared/scangraph"
)

func main() {
	g := scangraph.New()

	vpc, err := crn.NewChecked(
		"aws", "us-east-1", "ec2", "vpc",
		"123456789012", "vpc-0123456789abcdef0",
	)
	if err != nil {
		log.Fatal(err)
	}

	subnet, err := crn.NewChecked(
		"aws", "us-east-1", "ec2", "subnet",
		"123456789012", "subnet-0123456789abcdef0",
	)
	if err != nil {
		log.Fatal(err)
	}

	if err := g.AddNode(vpc, map[string]interface{}{"Name": "production"}); err != nil {
		log.Fatal(err)
	}
	if err := g.AddNode(subnet, map[string]interface{}{"AvailabilityZone": "us-east-1a"}); err != nil {
		log.Fatal(err)
	}
	if err := g.AddEdge(vpc, subnet); err != nil {
		log.Fatal(err)
	}

	fmt.Printf("resources: %d, relationships: %d\n", g.NodeCount(), len(g.Edges()))
}
```

The graph collector is an in-process convenience for plugin implementations. The resource records are streamed to CloudSlash Core using the protobuf scan contract; the Go graph itself does not cross the process boundary.

## Packages

| Package | Purpose |
| --- | --- |
| `shared/crn` | Parse, validate, and serialize canonical resource names. |
| `shared/scangraph` | Thread-safe in-memory nodes and relationship edges for a scan. |
| `shared/scankit` | Bounded background enrichment, panic recovery, cancellation, and batched scan streaming. |
| `manifest` | Parse and validate `plugin.json` manifest v2, including auth, settings, assets, permissions, and signed policy-profile metadata. |
| `shared/v3` | Declarative capability contracts for source, enrichment, analysis, policy, pricing, import, export, and notification roles. |
| `shared/v3` presentation types | Data-only labels and metric/series hints for resource detail views. |
| `shared/privacy` | Reject credential-shaped fields and common secret dumps at public-data boundaries. |
| `shared/remote` | Hosted-plugin gRPC contract with short-lived Ed25519-signed bearer-token verification. |
| `shared/proto` and `shared` | Generated protobuf types and the local gRPC plugin compatibility surface. |

## Plugin manifest

A plugin publishes a `plugin.json` alongside its release assets. The SDK validates the manifest schema, semantic version, declared capabilities, runtime entrypoint, auth/environment allowlist, assets, and policy-profile metadata.

```go
m, err := manifest.ParseFile("plugin.json")
if err != nil {
	log.Fatal(err)
}

fmt.Printf("%s %s (%s)\n", m.Name, m.Version, m.Type)
```

The manifest is intentionally provider-neutral. A plugin can describe its connection methods, settings, required permissions, capabilities, and platform-specific release assets without adding provider-specific code to CloudSlash Core.

## Safe plugin boundaries

New capability declarations use `shared/v3`. Each capability identifies its role, effect, supported environments, input/output schemas, and finite execution limits. The v3 effect model distinguishes **read**, **compute**, and explicitly declared **egress**; it does not grant infrastructure-mutation authority.

For hosted plugins, `shared/remote` provides the gRPC request contract and token verification helper. Hosted calls are scoped to a plugin and capability and use Ed25519-signed bearer tokens. Follow the [hosted plugin documentation](https://docs.cloudslash.dev/) before exposing an endpoint.

For public scan output, use `shared/privacy` as defense in depth. It does not replace careful secret handling: never put credentials, tokens, or secret leases in resource properties, diagnostics, or logs.

The older `shared.Provider` / protobuf surface remains in this module for compatibility with the local plugin runtime. Check the CloudSlash core plugin template for the runtime contract used by the version of Core you target.

## Scan helpers

Use `scankit.Group` rather than untracked goroutines for metric/detail enrichment. It bounds concurrency, stops scheduling work after cancellation, recovers panics as errors, and lets the scan wait for all enrichment before emitting results.

Use `scankit.StreamNodes` and `scankit.StreamEdges` to send scan results in batches over the generated scan stream.

## Development

Run the SDK tests from the repository root:

```bash
go test ./...
go vet ./...
```

The SDK is designed to be used independently, while the canonical end-to-end plugin example and release workflow live alongside CloudSlash Core and its plugin ecosystem.

## Related projects

- [CloudSlash Horizon](https://github.com/wearedevilabs/CloudSlash-Core) — the local-first graph engine, CLI, TUI, policies, and remediation workflow.
- [CloudSlash documentation](https://docs.cloudslash.dev/)
- [Plugin registry](https://registry.cloudslash.dev/)

## License

Apache License 2.0. See [LICENSE](LICENSE).
