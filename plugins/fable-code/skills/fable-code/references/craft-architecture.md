# Craft — architecture

Load for: deciding project structure, drawing module boundaries, wiring dependencies, judging when to abstract.

## Structure by feature, not by layer

Group code by what it does, not by what kind of thing it is. `users/` holding its model, service, and routes beats `models/ + services/ + routes/` each holding a slice of every feature. Feature folders localize change: one requirement touches one folder. Layer folders scatter it across the tree.

Exception: genuinely shared primitives (logging, config, the HTTP client) live in one place. Shared means used by three-plus features with no domain meaning of their own — not "might be reused someday".

## Module boundaries

A module is defined by its public surface, not its file count. Keep the surface small: export the few functions callers need, keep everything else private (language-native privacy — see the language playbook). A module with twenty exports has no boundary.

Dependencies point one direction. Draw the graph; if it has a cycle, two modules are really one — merge them or extract the shared piece into a third. Domain logic must not import infrastructure (DB driver, HTTP framework). Infrastructure imports domain, never the reverse — this is what keeps business rules testable without a database.

Data crossing a boundary should be a plain type owned by the callee side, not the caller's internal object leaking through. Most coupling is shape coupling.

## Dependency injection — pass, don't reach

Pass collaborators in (constructor parameter, function argument); do not let code reach out to a global, singleton, or module-level client. Injected dependencies are swappable in tests without patching the world.

- Inject the thing you'd want to fake in a test: clock, random source, network client, filesystem, DB handle.
- Do NOT build a DI framework for a small app — a `main`/composition root that constructs the graph and hands pieces down is enough. Reach for a container only when manual wiring genuinely hurts.
- Depend on an interface/protocol when there is real substitution (a fake in tests counts). Do not invent an interface with exactly one implementation and no test double — that is ceremony.

## When to abstract, when to wait

Default to YAGNI. Concrete, duplicated code you can see beats a premature abstraction you have to guess at.

- Rule of three: two occurrences are a coincidence, three is a pattern worth extracting. Extracting at two often couples cases that later diverge.
- Abstract to hide a decision that is likely to change (which vendor, which storage, which format), not merely to remove keystrokes.
- The cost of a wrong abstraction is higher than the cost of duplication: duplication is deleted with a diff, a wrong abstraction is unwound through every caller. When unsure, duplicate and wait for the pattern to declare itself.
- A good abstraction removes detail the caller never wanted to know. If callers constantly pass flags to steer it, or reach around it, the seam is in the wrong place — collapse it and re-cut.

## Coupling and cohesion, concretely

- **High cohesion**: everything in a module changes for the same reason. If half a module changes on billing rules and half on email formatting, split it.
- **Low coupling**: a module can be understood and tested without loading the rest of the system. Measure it by the size of the test setup — if standing up one unit needs six others, coupling is too high.
- Prefer composition over inheritance. Inheritance couples subclass to the parent's internals; deep hierarchies are rigid. Use it only for genuine is-a with a stable base; otherwise compose behavior by passing collaborators.

## State and side effects

Push side effects (I/O, mutation, network) to the edges; keep a pure core that maps input to output. Pure logic is trivially testable and reorderable. This is the single highest-leverage structural move in most codebases.

## Checklist before committing to a structure

- [ ] Dependency graph is acyclic; domain does not import infrastructure
- [ ] Each module has a small, deliberate public surface
- [ ] Collaborators are injected, not reached for globally
- [ ] No abstraction with a single implementation and no test double
- [ ] Side effects pushed to the edges; core logic is pure where feasible
- [ ] A new reader can guess where a feature lives from the folder names
