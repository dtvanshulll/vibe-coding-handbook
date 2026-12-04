# Resources: Architecture & Folder Structures

## Uncle Bob: The Clean Architecture

[blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

The original blog post defining Clean Architecture — business rules at the center, dependencies pointing inward toward them, frameworks and databases kept as replaceable details.

**Why useful:** This is the source most other Clean Architecture explanations (including Microsoft's) point back to. Short enough to read in one sitting.

**When to use:** Deciding whether Clean Architecture's extra boilerplate is worth it for your project, before committing to it.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, content matches description.

**Recommendation:** Recommended — the primary source nearly every other explanation of Clean Architecture points back to.

**Verification:** Verified through documentation.

---

## Microsoft Learn: Common Web Application Architectures

[learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

Walks through monolithic, N-Layer, and Clean Architecture side by side, with diagrams of how dependencies flow in each, and when a team typically moves from one to the next.

**Why useful:** Framework-agnostic despite the .NET framing — the layering concepts and trade-offs apply to any stack. Useful for seeing the patterns compared directly instead of in isolation.

**When to use:** When you're choosing between Layered and Clean Architecture and want to see the actual dependency diagrams, not just descriptions.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, covers monolithic/layered/Clean Architecture as described.

**Recommendation:** Recommended — the clearest side-by-side comparison of the three patterns, despite the .NET framing.

**Verification:** Verified through documentation.

---

## Martin Fowler: Domain-Driven Design

[martinfowler.com/bliki/DomainDrivenDesign.html](https://martinfowler.com/bliki/DomainDrivenDesign.html)

A short overview of Domain-Driven Design — building the software model around the business domain and its rules — with links deeper into Fowler's other DDD-related writing.

**Why useful:** DDD vocabulary (bounded context, aggregate, ubiquitous language) shows up constantly in discussions of Feature-Based and Modular Monolith structures. This is a fast way to get oriented before those terms get confusing.

**When to use:** Before structuring a Modular Monolith or Feature-Based codebase around business concepts rather than technical layers.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, content matches description.

**Recommendation:** Recommended — fast way to get the vocabulary straight before it gets confusing elsewhere.

**Verification:** Verified through documentation.

---

## Next.js: Project Structure and Organization

[nextjs.org/docs/app/getting-started/project-structure](https://nextjs.org/docs/app/getting-started/project-structure)

Official documentation on Next.js App Router folder and file conventions, plus several organizing strategies (colocate everything in `app/`, keep project files outside `app/`, split by feature) with no single strategy declared mandatory.

**Why useful:** Straight from the framework maintainers, so it stays current with the router's actual conventions instead of going stale like a third-party blog post would.

**When to use:** Setting up a new Next.js App Router project, or deciding where non-route files (components, lib code) should live relative to `app/`.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, content matches description.

**Recommendation:** Recommended — straight from the framework maintainers, stays current with actual router conventions.

**Verification:** Verified through documentation.

---

## Python Packaging Authority: Packaging Python Projects

[packaging.python.org/en/latest/tutorials/packaging-projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

The official tutorial for structuring and packaging a Python project, including the `src/` layout it demonstrates. This repo's Python example tree in `examples/example-folder-trees.md` uses the simpler flat layout instead — see that file for when each one fits.

**Why useful:** Authoritative source for the Python packaging ecosystem, kept current by the people who maintain `pip` and `pyproject.toml` tooling.

**When to use:** Starting a Python project you expect to eventually install, publish, or run as a package rather than a one-off script.

**Setup:** Read directly, no signup.

**Cost:** Free.

**Last checked:** 2026-12-04 — page loads, confirms the `src` layout recommendation.

**Recommendation:** Recommended — authoritative and kept current by the people maintaining the actual tooling.

**Verification:** Verified through documentation.
