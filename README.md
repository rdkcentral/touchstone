# touchstone

Touchstone is an integration between [go.uber.org/fx](https://pkg.go.dev/go.uber.org/fx) and [prometheus](https://prometheus.io/).

[![Build Status](https://github.com/rdkcentral/touchstone/actions/workflows/ci.yml/badge.svg)](https://github.com/rdkcentral/touchstone/actions/workflows/ci.yml)
[![Apache V2 License](http://img.shields.io/badge/license-Apache%20V2-blue.svg)](https://github.com/rdkcentral/touchstone/blob/main/LICENSE)
[![GitHub Release](https://img.shields.io/github/release/rdkcentral/touchstone.svg)](https://github.com/rdkcentral/touchstone/releases)
[![GoDoc](https://pkg.go.dev/badge/github.com/rdkcentral/touchstone)](https://pkg.go.dev/github.com/rdkcentral/touchstone)

> [!NOTE]
> This repository moved from [xmidt-org/touchstone](https://github.com/xmidt-org/touchstone).
> The Go module path is now `github.com/rdkcentral/touchstone`. To migrate, change
> imports of `github.com/xmidt-org/touchstone` to `github.com/rdkcentral/touchstone`.

## Summary

Touchstone provides easy bootstrapping of a prometheus client environment within a
go.uber.org/fx application container.  Key features include:

- External configuration that drives how the `prometheus.Registerer` and `prometheus.Gatherer` are initialized
- Simple constructors (`Counter`, `GaugeVec`, `Histogram`, etc.) that allow individual metrics to fully participate in dependency injection
- A `Factory` for creating metrics dynamically, with helpers for handling `prometheus.AlreadyRegisteredError`
- Optional `zap.Logger` integration for diagnostic output

### Packages

| Package | Purpose |
|---------|---------|
| `touchstone` | Core fx bootstrapping for the prometheus `Registerer` and `Gatherer`, plus metric constructors |
| `touchhttp` | HTTP metrics handler configuration and prebundled server and client instrumentation that is simpler and more efficient than `promhttp` |
| `touchbundle` | Declarative bundles of metrics driven by struct tags, usable for both creating application metrics and verifying them in tests |
| `touchkit` | Adapters that let code written against [go-kit metrics](https://pkg.go.dev/github.com/go-kit/kit/metrics) participate in touchstone dependency injection |
| `touchtest` | Testing assertions and utilities for prometheus metrics |

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Install](#install)
- [Examples](#examples)
- [Releases](#releases)
- [Contributing](#contributing)

## Code of Conduct

This project and everyone participating in it are governed by the [XMiDT Code Of Conduct](https://xmidt.io/code_of_conduct/).
By participating, you agree to this Code.

## Install

```
go get github.com/rdkcentral/touchstone
```

## Examples

Runnable examples for each package are available in the [GoDoc](https://pkg.go.dev/github.com/rdkcentral/touchstone).

## Releases

Releases are produced automatically by [goreleaser](https://goreleaser.com/).  Release notes are generated
from the commit history and published on the [GitHub Releases](https://github.com/rdkcentral/touchstone/releases) page.

## Contributing

Refer to [CONTRIBUTING.md](CONTRIBUTING.md).
