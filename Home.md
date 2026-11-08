# SpringGraph

**Write Spring. Catch wiring mistakes before startup.**

SpringGraph is an annotation processor that checks a supported subset of Spring constructor injection while your code
compiles. Spring keeps constructing your beans; SpringGraph adds nothing to the runtime.

```text
error: SG001: No static binding found for com.example.PaymentGateway.

  Dependency path:
    com.example.OrderController
      -> com.example.OrderService
        -> com.example.PaymentGateway
```

## Where the project is

| | |
|---|---|
| Status | Experimental. `0.1.0-rc.1` published to GitHub Packages; `0.1.0-rc.2` tagged |
| Current phase | Phase 5 (experimental release) finishing; Phase 7 (expansion) started |
| Validation gate (A) | Passed: useful diagnostics on four pilot applications, no remaining known false positives |
| Construction gate (B) | Open: integration works, benefit never measured |

See **[Milestones](Milestones)** for every phase, what was delivered, and what is left.

## Wiki pages

- [Milestones](Milestones): all project phases and their status
- [Release Criteria](Release-Criteria): what each release level requires, and where we stand
- [Gates](Gates): the two go/no-go decisions
- [Pilot Results](Pilot-Results): what the tool found on real applications
- [Engineering Milestones](Engineering-Milestones): CI, formatting, and the release pipeline
- [Release History](Release-History)

## Documentation (in the repository)

- [Getting started](https://github.com/MrSluffy/spring-graph/blob/development/docs/getting-started.md)
- [Diagnostics reference](https://github.com/MrSluffy/spring-graph/blob/development/docs/reference/diagnostics.md)
- [Support matrix](https://github.com/MrSluffy/spring-graph/blob/development/docs/reference/support-matrix.md)
- [Graph boundaries](https://github.com/MrSluffy/spring-graph/blob/development/docs/architecture/graph-boundaries.md)
- [Changelog](https://github.com/MrSluffy/spring-graph/blob/development/CHANGELOG.md)

## Principle

> Ordinary Spring application code should remain ordinary Spring application code.

No business-code changes, no duplicated Boot configuration, no second container. When SpringGraph cannot tell what
Spring would do, it says "not validated" instead of guessing.
