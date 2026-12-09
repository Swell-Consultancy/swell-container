<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/swell-container-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/swell-container-logo.svg">
    <img alt="Swell Container" src="./assets/brand/swell-container-logo.svg" width="320">
  </picture>
</h1>

[![npm version](https://badge.fury.io/js/@swell-consultancy%2Fcontainer.svg)](https://badge.fury.io/js/@swell-consultancy%2Fcontainer)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> ⚠ This package is in **active development** and should not be used in production yet. Expect breaking changes until
> v1.0.0.

Swell Container is a lightweight, decorator-free, strictly-typed Object-Oriented Dependency Injection container for
TypeScript.

This package is the foundational DI layer of the **Swell Enterprise Ecosystem**, designed to help teams implement robust
Domain-Driven Design (DDD), CQRS and Event Sourcing patterns in TypeScript with minimal framework lock-in.

The Swell Container is framework-agnostic and can be used in any TypeScript project, including Node.js, Deno, and
browser environments. It provides a simple and intuitive API for managing dependencies, promoting code reusability, and
improving testability.

---

## Installation

```bash
pnpm i @swell-consultancy/container
```

## Usage

Initialize the container and register your dependencies somewhere in your application startup code:

```typescript
import { SwellContainer } from '@swell-consultancy/container';

const registry = {
  // Default scope (implicit singleton)
  'Desired.Namespace.DefaultSingleton': {
    factory: () => new ClassA('Default Singleton'),
  },
  // Explicit singleton scope
  'AnotherDesired.Namespace.ExplicitSingleton': {
    scope: 'singleton',
    factory: () => new ClassA('Explicit Singleton'),
  },
  // Transient scope
  'YetAnotherDesired.Namespace.Transient': {
    scope: 'transient',
    factory: () => new ClassB('Transient'),
  },
} as const;

const container = SwellContainer.init(registry);
```

By default, the container uses a singleton scope for all dependencies. When you need a new instance of a dependency each
time it is requested, you can specify the `transient` scope.

You can retrieve instances of your dependencies using the `resolve` method:

```typescript
const defaultSingleton = container.resolve('Desired.Namespace.DefaultSingleton');
const explicitSingleton = container.resolve('AnotherDesired.Namespace.ExplicitSingleton');
const transient = container.resolve('YetAnotherDesired.Namespace.Transient');
```

## Use Swell Container for Dependency Injection in Nuxt

In Nuxt, you can initialize the Swell Container in a Util:

```typescript
// utils/container.ts
import { SwellContainer } from '@swell-consultancy/container';

const registry = {
  'Desired.Namespace.DefaultSingleton': {
    factory: () => new ClassA('Default Singleton'),
  },
  'AnotherDesired.Namespace.ExplicitSingleton': {
    scope: 'singleton',
    factory: () => new ClassA('Explicit Singleton'),
  },
  'YetAnotherDesired.Namespace.Transient': {
    scope: 'transient',
    factory: () => new ClassB('Transient'),
  },
};

export const container = SwellContainer.init(registry);
```

## Documentation

Read the complete [Swell Container documentation](https://keith-mifsud.me/projects/swell-container/).

## Contributing

Please open an issue on GitHub if you encounter any problems or have questions about using the Swell Container. We
welcome contributions and feedback from the community to help improve the package.

## Enterprise Support

Swell Container is an open-source package within the Swell Enterprise ecosystem
by [Swell Consultancy Limited](https://swell-consultancy.com/).

The package can be used independently without consultancy services.
For professional architecture and engineering assistance, contact
[Keith Mifsud](https://keith-mifsud.me/collaborate/) or
[Swell Consultancy](https://swell-consultancy.com/).

## License

Swell Container is licensed under the [Apache License 2.0](./LICENSE).

## Releases

Merging a PR into `main` publishes a patch by default. Use `release:minor` or `release:major` for a larger bump.
The workflow versions the package in CI, publishes to npm with provenance, then publishes the matching GitHub Release and tag.
If a run stops after drafting, check npm and the draft's target commit before retrying. If npm already has the intended
artifact, finalize its matching draft. If npm has no such version, remove the stale draft and rerun the failed workflow.
