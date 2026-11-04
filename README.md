# CloudSlash Plugin SDK

The official Go SDK for building universal plugins for [CloudSlash](https://cloudslash.dev).

CloudSlash plugins act as read-only visibility lenses that inspect target systems (bare-metal Linux fleets, PostgreSQL databases, Kubernetes clusters, Git pipelines, cloud accounts) and emit typed vertices and dependency edges over a loopback gRPC protocol.

## Architecture

In CloudSlash, plugins never mutate or delete infrastructure. A plugin’s sole responsibility is discovery and inspection.

- **Loopback gRPC Protocol:** Isolated out-of-process binaries communicating over UNIX domain sockets.
- **Canonical CRN Addressing:** Discovered assets are normalized to `crn:devi:<provider>:<scope>:<type>:<id>`.
- **Zero SDK Bloat:** The CloudSlash core engine imports zero provider SDKs; all provider logic lives in plugins.
- **Apache 2.0 Licensed:** Build and distribute proprietary, internal, or open-source plugins without copyleft obligations.

## Installation

```bash
go get github.com/DrSkyle/cloudslash-plugin-sdk
```

## Plugin Manifest (`manifest.yaml`)

Every plugin declares its capabilities and least-privilege permission requirements:

```yaml
name: custom-scanner
version: 1.0.0
type: plugin
author: YourName
description: Custom system scanner for CloudSlash
tags: [custom, infrastructure]
cloudslash_min_version: 2.0.0

permissions:
  custom:
    read:
      - metrics:Read
      - resources:List
```

## Implementing a Plugin

```go
package main

import (
	"context"
	"github.com/DrSkyle/cloudslash-plugin-sdk/manifest"
	"github.com/DrSkyle/cloudslash-plugin-sdk/shared"
	"github.com/hashicorp/go-plugin"
)

type CustomPlugin struct{}

func (p *CustomPlugin) Manifest() (*manifest.PluginManifest, error) {
	return manifest.LoadManifest("manifest.yaml")
}

func (p *CustomPlugin) Scan(ctx context.Context, req *shared.ScanRequest) (*shared.ScanResponse, error) {
	// Discover resources and emit typed vertices and directed edges
	return &shared.ScanResponse{
		Nodes: []*shared.ResourceNode{
			{
				ID:          "crn:devi:custom:prod:worker:01",
				Type:        "custom_worker",
				Name:        "worker-01",
				MonthlyCost: 120.00,
			},
		},
	}, nil
}

func main() {
	plugin.Serve(&plugin.ServeConfig{
		HandshakeConfig: shared.HandshakeConfig,
		Plugins: map[string]plugin.Plugin{
			"scanner": &shared.ScannerGRPCPlugin{Impl: &CustomPlugin{}},
		},
		GRPCServer: plugin.DefaultGRPCServer,
	})
}
```

## License

Apache License 2.0 — see [LICENSE](LICENSE) for details.
