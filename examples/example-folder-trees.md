# Example Folder Trees

Short, real-looking folder trees for common architecture patterns and stacks. None of these is "the right one" — each fits a different kind of project. Picking one is about matching the shape of the problem, not picking a winner.

## Layered Architecture (generic backend)

```
src/
├── presentation/      # controllers, routes, request/response shaping
├── business/           # use cases, business rules
├── data/               # repositories, DB access
└── shared/             # types, config, utilities
```

Code is grouped by technical role (what it does to a request), not by feature.

**When to use:** small-to-medium backends with a simple request → logic → data flow, and a team that already thinks in these layers.

## Clean Architecture

```
src/
├── domain/             # entities, business rules — no framework code
├── application/        # use cases, orchestrates domain objects
├── infrastructure/     # DB, external APIs, framework-specific code
└── interfaces/         # controllers, CLI, web handlers (entry points)
```

Dependencies point inward: infrastructure depends on application, application depends on domain, never the reverse.

**When to use:** systems expected to swap infrastructure (database, framework, API) without rewriting business logic — long-lived apps, not weekend projects.

## Feature-Based (a.k.a. vertical slice)

```
src/
├── users/
│   ├── users.controller.js
│   ├── users.service.js
│   └── users.repository.js
├── orders/
│   ├── orders.controller.js
│   ├── orders.service.js
│   └── orders.repository.js
└── shared/
```

Code is grouped by what it's for (a feature), not by technical layer.

**When to use:** products with many independent features worked on by different people or agents — reduces merge conflicts and makes each feature easy to delete or hand off whole.

## MVC (Model-View-Controller)

```
app/
├── models/             # data and business rules
├── views/              # templates, UI rendering
├── controllers/        # request handling, glue between model and view
└── config/
```

Code is grouped by its role in handling a request: data and rules in models, display in views, request handling in controllers.

**When to use:** server-rendered web apps (Rails, Laravel, Django) where the framework already expects this shape — fighting it costs more than it saves.

## Modular Monolith

```
src/
├── modules/
│   ├── billing/        # self-contained: own models, logic, API
│   ├── catalog/
│   └── shipping/
├── shared-kernel/       # types/utilities genuinely shared across modules
└── main.js              # composes modules into one deployable app
```

One deployable app, but internal module boundaries are enforced (no reaching into another module's internals).

**When to use:** teams that want microservice-style boundaries without the operational cost of running separate services — a common step before (or instead of) microservices.

## React / Next.js App

```
app/
├── (dashboard)/
│   ├── settings/page.tsx
│   └── page.tsx
├── components/
│   ├── ui/              # generic, reusable
│   └── dashboard/        # feature-specific
├── lib/                  # API clients, helpers
└── hooks/
```

Routes come from the folder structure under `app/`, with UI components and shared helpers kept alongside in their own top-level folders.

**When to use:** a common App Router layout — this mirrors the framework's own routing, so it stays close to idiomatic. Next.js doesn't mandate a single strategy, so treat this as a solid default, not the only correct shape.

## Node.js API

```
src/
├── routes/
├── controllers/
├── services/
├── models/
├── middleware/
└── config/
```

Code is grouped by technical role, same idea as Layered above but sized for a focused API rather than a full app.

**When to use:** a small-to-medium REST API where a flat, layer-based split is still easy to navigate and the team isn't ready for feature folders yet.

## Python Project

```
my_project/
├── my_project/
│   ├── __init__.py
│   ├── core/
│   ├── api/
│   └── models.py
├── tests/
├── pyproject.toml
└── README.md
```

The package code sits inside an inner folder matching the project name, separate from tests and project metadata. This is the flat layout — simpler than the `src/` layout the PyPA packaging tutorial demonstrates, but it can let tests accidentally import uninstalled code straight from the working directory instead of the installed package.

**When to use:** small projects or scripts you aren't publishing yet. For anything you expect to package and install, switch to the `src/` layout from the PyPA tutorial instead.
