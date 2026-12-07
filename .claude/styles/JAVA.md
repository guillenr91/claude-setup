# Java Style Guide

Apply the global `# Context` brevity and formatting rules to this file.

Use these rules when generating or reviewing Java code. Apply a rule only when its trigger matches. Prefer existing
project patterns when they conflict with a rule here.

## Contents

- [Simplicity](#simplicity)
- [Reuse existing helpers first](#reuse-existing-helpers-first)
- [Null handling](#null-handling)
- [Runtime entrypoints and config](#runtime-entrypoints-and-config)
- [Helpers and comments](#helpers-and-comments)
- [Mockito unit tests](#mockito-unit-tests)
- [External calls and resources](#external-calls-and-resources)
- [Streams and collection results](#streams-and-collection-results)
- [Unit and magic-number conversions](#unit-and-magic-number-conversions)

## Simplicity

### Rule: prefer instance methods over static methods

Trigger: adding or modifying a Java method.

Do: use an instance method and pass dependencies explicitly so behavior can be tested and extended through object contracts.

Do not: introduce static methods for application behavior or helpers.

Exception: retain a static method when a runtime or framework contract requires it, such as `main`. This rule does not prohibit calling existing library utilities or declaring constants.

### Rule: reuse class-owned helper instances

Trigger: a class creates a helper or collaborator only to call its methods, and the instance can safely serve the owning object's lifetime.

Do: retain one `private final` instance and initialize it in the owning constructor using explicit dependencies. A field initializer is suitable for a dependency-free helper. Inject Spring-managed collaborators through the constructor so their lifecycle and proxies are preserved.

Do not: repeatedly call `new Helper(...).operation(...)` or return a newly constructed reusable helper from a per-call factory. Do not replace instance ownership with static state, lazy initialization, setters, or application-context lookups.

Exception: keep per-call construction for request/entity/result objects, builders, closeable resources, stateful or thread-confined objects, and helpers whose dependencies or callbacks capture invocation-specific state. Preserve fresh identity and resource ownership when reuse would change behavior.

### Rule: avoid reflection

Trigger: accessing fields, invoking methods, constructing objects, or inspecting types in application or test code.

Do: use typed APIs, interfaces, constructors, and explicit accessors.

Do not: use reflection to discover or invoke members, bypass visibility, or access private state in tests.

### Rule: choose the simplest readable shape

Trigger: multiple valid ways to express the same Java behavior.

Do: choose the version with the fewest moving parts that still names the project concept clearly.

Do not: add helpers, constants, comments, records, abstractions, or extra line breaks unless they remove real
complexity or protect a real invariant.

Exception: accept a slightly longer shape when it makes failure behavior, resource ownership, or externally
visible validation clearer.

### Rule: avoid ceremony around one clear validation rule

Trigger: validation reads as one rule (e.g. "required and non-empty", "present and parseable").

Do: express it as one direct chain or expression when the error is the same for all invalid states.

Do not: introduce temporary variables, separate null checks, or small helper methods that only restate the rule.

Use the `Optional` pattern in "derive required values from optional helpers" when starting from an existing optional
helper.

### Rule: consolidate common branch post-processing

Trigger: two branches select between values of the same type, then perform the same post-processing.

Do: assign the selected value to a `final` local using a conditional expression and perform the shared work once.

Do not: duplicate an identical side effect or return structure in both branches.

Exception: keep explicit branches when the branches have distinct side effects, exception handling, logging, or
multi-step logic that a conditional expression would obscure.

### Rule: keep formatting compact when it stays readable

Trigger: formatting method calls, lambdas, builders, or exceptions.

Do: keep short related arguments together; wrap only at boundaries that improve scanning.

Do not: add vertical space or line breaks just because an expression has multiple parts.

Exception: wrap aggressively when the line hides a condition, repeats long expressions, or exceeds the project's
formatter conventions.

### Rule: import types used in declarations

Trigger: a declaration uses a type outside the current package.

Do: import the type and use its simple name in the declaration.

Do not: use a fully qualified type name in a parameter, return type, field, local, or generic signature when an import expresses the dependency clearly.

Exception: use a fully qualified name when two required types share the same simple name and an import would make the declaration ambiguous.

### Rule: omit unused checked exceptions

Trigger: a method signature declares a checked exception.

Do: declare the exception only when the method body or its contract can throw it to callers.

Do not: retain `throws Exception` after the throwing operation has been removed or handled.

Exception: preserve an inherited, implemented, or externally specified method contract.

### Rule: use switch expressions for value dispatch

Trigger: Java 17+ code selects a value from a finite set of keys and each branch returns or yields a value.

Do: use a switch expression with arrow cases; use a block and `yield` only when a case has required side effects before its value.

Do not: use statement-style switch fall-through or mutable temporary values solely to return one selected value.

Exception: use an `if` chain when predicates are ranges, type tests, or other non-discrete conditions.

### Rule: name non-trivial intermediate results once

Trigger: an expression performs a non-trivial lookup, transformation, or selection and its result feeds later decisions, logging, or assembly.

Do: assign the result to a descriptively named local before consuming it. Keep the declaration adjacent to the stage that produces it.

Do not: repeat or nest the expression in later operations when a named value makes the data flow clearer.

Exception: keep a single clear projection inline when naming it adds no information beyond the surrounding method or variable names.

```java
LatestStatuses latestStatuses = testRunDao.loadLatestStatuses(request);
Map<Id, Status> selectedStatuses = selectStatuses(latestStatuses, request);
result.putAll(selectedStatuses);
```

### Rule: prefer batch external lookups over per-element calls

Trigger: code resolves data for a collection by calling a DAO, service, client, or stored procedure once per element.

Do: use or add a bulk API that accepts the complete set of identifiers when the result can be resolved set-wise. Build an in-memory lookup from the batch result, then map it back to the caller's required order.

Do not: hide an N+1 external-call pattern inside a loop or stream when one set-based request can preserve the same result contract.

Exception: retain a per-element call when each call has required side effects, must observe mutations from earlier elements, or no batch contract can preserve the required semantics.

### Rule: isolate feature-flagged behavior at the selection boundary

Trigger: a feature flag selects between a new implementation and an established fallback.

Do: keep the fallback path behaviorally intact and select the complete result at one boundary. Put new helpers, transformations, and side effects behind the enabled branch. When the flag measures or rolls out a performance change, give both paths comparable DEBUG duration and input/result-count diagnostics.

Do not: partially rewrite the fallback while introducing the flag, or scatter flag checks through shared post-processing. That makes rollback incomplete and prevents an apples-to-apples comparison.

Exception: share code after the selection only when it is demonstrably identical post-processing for both results; use "Rule: consolidate common branch post-processing".

## Reuse existing helpers first

### Rule: scan for existing utilities before writing new logic

Trigger: about to write null-safety plumbing, iteration+filter boilerplate, a projection, a small validation, or any short piece of logic that "feels generic enough someone probably wrote it already."

Do: before writing it, scan the project's shared utility packages (`.../utils/`, `.../common/`, `.../helper/`, and analogous libjava modules). Grep for the noun or verb at the center of what you're about to write — collection, stream, non-null, non-empty, optional, retry, parse, validate. If a helper exists, use it directly and take the null-safety, empty-safety, and formatting choices it encodes.

Do not: reimplement the same shape inline. Repeated ad-hoc `Optional.ofNullable(list).orElse(emptyList()).stream()`, `if (x == null) continue`, or `list.stream().filter(Objects::nonNull)` around every call are signs a shared helper was skipped.

Exception: build a new helper only when the existing one does not fit. When you introduce one, put it in the shared utility package so the next scan finds it.

```java
// Do
Utils.nonNullNonEmptyStream(locations).forEach(location -> ...);
Utils.nonNullNonEmptyStream(location.getPlans()).map(PlanModel::getPlanCode)...

// Do not
for (Location location : locations) {
    if (location == null || CollectionUtils.isEmpty(location.getPlans())) {
        continue;
    }
    location.getPlans().stream().filter(Objects::nonNull)...
}
```

A "before you write" habit, not post-hoc cleanup. A quick grep is cheaper than a code review round.

## Null handling

### Rule: prefer `Optional` chaining over cascading null checks

Trigger: a method threads a value through nullable lookups, transformations, or filters, or returns a value derived from a nullable source.

Do: express the flow as one `Optional` chain when readable. Covers single-transform-and-return — prefer `Optional.ofNullable(source).map(...).orElse(null)` over imperative `T x = source; if (x == null) return null; return f(x);` and over ternary `source == null ? null : f(source)`.

Do not: write `if (x == null) return ...;` guards in series. Do not introduce a temporary variable + separate null check to transform-and-return a nullable value.

Exceptions (write the imperative form instead):
- Trivial identity return: `return x;` after a `null` check with no transformation.
- Tight loop where allocation pressure has been measured and matters.
- Steps that must throw distinct exceptions on absence — the chain hides which step produced it.
- Multiple independent guards on different sources that don't compose into one chain.

```java
return Optional.ofNullable(index.get(key))
        .map(Entry::createdAt)
        .map(this::toMillis)
        .orElse(null);
```

The extended chaining example (multiple nullable lookups and filters) still applies:

```java
return findUserId(request)
        .map(userRepository::find)
        .filter(User::isActive)
        .filter(user -> user.lastLogin() != null)
        .map(this::toDto)
        .orElse(null);
```

### Rule: use `Optional.orElseThrow` when a single null check must throw

Trigger: a call may return `null` and the reaction is log-and-throw a runtime exception.

Do: write `Optional.ofNullable(call(...)).orElseThrow(() -> ...)`. Use a block-body lambda so the exception factory can log context before returning.

Do not: introduce a local variable followed by `if (value == null) { log(...); throw new ...; }`. That splits one guard across three statements and separates the log message from the throw.

Exception: keep the imperative form when several distinct null/state checks apply to the same value and lifting one into `Optional` would leave the others in imperative form.

```java
private Response fetchThing(final String id) {
    try {
        return Optional.ofNullable(client.get(id))
                .orElseThrow(() -> {
                    log.error("Client returned null for id: {} - treating as service failure", id);
                    return new IllegalStateException("Client returned null for id: " + id);
                });
    } catch (RuntimeException e) {
        log.error("Client call failed for id: {} - downstream service error", id, e);
        throw e;
    }
}
```

The surrounding `try/catch (RuntimeException e)` still handles thrown exceptions; the `Optional` chain handles
the `null` return.

Related: "Rule: prefer `Optional` chaining over cascading null checks" — the exception there for "Single null
check with an immediate return" applies only when the reaction is to *return* a value, not to throw.

### Rule: collapse a nullable fetch and its empty-default into a fetch helper

Trigger: a caller pattern that (1) invokes a nullable fetch, (2) short-circuits when the result is `null` or
empty, and (3) then streams / transforms the value. Especially common when the empty short-circuit returns a
default like `Collections.emptyList()`.

Do: extract the fetch into a helper whose entire body is
`Optional.ofNullable(nullableCall(...)).orElse(<empty default>)`. Let the calling method be a single fluent
expression that starts from that helper.

Do not: keep a local variable, a separate `CollectionUtils.isEmpty(...) return Collections.emptyList()` guard,
and then a stream in the same method. It splits a single "load-or-empty" concept across four statements when a
one-liner helper expresses it directly.

Exception: when the caller needs to distinguish "null response" from "empty result" (different logs, different
metrics, different downstream behavior), keep the guards imperative in the caller so each case can act
distinctly.

```java
// Do
private List<Item> getItems(final String key) {
    try {
        return Optional.ofNullable(client.fetch(key))
                .orElse(Collections.emptyList());
    } catch (RuntimeException e) {
        log.error("Failed to fetch items for key: {} - downstream error", key, e);
        throw e;
    }
}

private List<Item> getActiveItems(final String key) {
    return getItems(key)
            .stream()
            .filter(Objects::nonNull)
            .filter(Item::isActive)
            .collect(Collectors.toList());
}

// Do not
private List<Item> getActiveItems(final String key) {
    List<Item> items;
    try {
        items = client.fetch(key);
    } catch (RuntimeException e) {
        log.error("Failed to fetch items for key: {} - downstream error", key, e);
        throw e;
    }
    if (CollectionUtils.isEmpty(items)) {
        return Collections.emptyList();
    }
    return items.stream()
            .filter(Objects::nonNull)
            .filter(Item::isActive)
            .collect(Collectors.toList());
}
```

This is the sibling of the "`Optional.orElseThrow` when a single null check must throw" rule: same
`Optional.ofNullable(nullableCall()).<terminal>(...)` shape, but the terminal is a default value instead of an
exception. Use `orElse` for a cheap literal like `Collections.emptyList()` or `""`; use `orElseGet` when the
default construction is not free.

### Rule: helpers return `Optional<T>`, not `null`

Trigger: writing or modifying a helper that performs extraction or lookup and may have no result.

Do: declare the return type as `Optional<T>`.

Exception: keep `null` when a public API, framework contract, downstream service, or persisted schema already
defines `null` semantics. Do not change those contracts without coordination.

### Rule: terminate the chain only at a non-`Optional` boundary

Do:
- Return `Optional<T>` from helpers so callers can keep chaining.
- Use `.orElse(...)` / `.orElseThrow(...)` / `.orElseGet(...)` only in methods whose return type is fixed and
  non-`Optional`.

Do not: end a helper's chain with `.orElse(null)` and force every caller to re-wrap with `Optional.ofNullable(...)`.

```java
public Optional<User> findActiveUser(Request request) {
    return findUserId(request)
            .map(userRepository::find)
            .filter(User::isActive);
}

public UserDto getUser(Request request) {
    return findActiveUser(request)
            .map(this::toDto)
            .orElse(null);
}
```

### Rule: derive required values from optional helpers

Trigger: a required value is the non-empty form of an existing `Optional<T>` helper, and absence should produce
one clear validation error.

Do: use the optional helper, filter invalid values, terminate with `.orElseThrow(...)`.

Do not: repeat the raw lookup with separate null and empty checks.

Exception: use imperative checks when each invalid case needs a distinct error or side effect.

```java
private String required(String name) {
    return optional(name)
            .filter(value -> !value.isEmpty())
            .orElseThrow(() -> new IllegalArgumentException("Missing required environment variable: '" + name + "'"));
}
```

## Runtime entrypoints and config

### Rule: keep process exits at the entrypoint

Trigger: writing a Java helper, CLI, hook, Job runner, or other executable class.

Do: let `main` translate failures into logs and exit codes. Let lower-level methods return values or throw
focused exceptions.

Do not: call `System.exit(...)` from parsing, retry, database, or business helpers. It makes code harder to test
and hides which layer owns failure handling.

### Rule: parse runtime configuration once

Trigger: code reads environment variables, system properties, command-line values, or external configuration in
more than one method.

Do: validate configuration near the entrypoint and pass a small immutable object (e.g. a `record`) to the code
that needs it.

Do not: read `System.getenv(...)`, parse numbers, or validate required settings inside every helper that needs
a value.

Exception: read directly when the method is the only consumer and creating a config object adds no clarity.

## Helpers and comments

Use comments to explain project contracts and non-obvious intent in the fewest useful words. The fluent-pipeline
rules apply to `Optional` and `Stream` chains, including `.filter`, `.map`, `.flatMap`, `.reduce`, `.collect`,
`.sorted`, and `.takeWhile`.

### Rule: bind class loggers to their declaring type

Trigger: declaring an SLF4J logger in a class.

Do: declare `private static final Logger log = LoggerFactory.getLogger(CurrentClass.class);` as the first field in the class.

Do not: bind a class logger to another type, derive the logger name indirectly, or place it after constants and instance state.

Exception: retain a framework-required logger declaration when the framework supplies or requires it.

### Rule: name domain callback contracts

Trigger: a constructor collaborator is represented by `Consumer`, `BiConsumer`, `Function`, or another generic functional type and its operation has stable domain meaning.

Do: reuse or create a narrow named interface whose method names the domain operation and whose parameters name the values it accepts. Pass that contract directly to the constructor.

Do not: use generic functional types for domain collaborators, especially when same-erasure callback types would obscure roles or prevent unambiguous Mockito constructor injection.

Exception: retain generic functional types for local transformations, collection pipelines, and one-use adapters whose operation has no reusable domain contract.

### Rule: a helper's name and return type must match a single responsibility

Trigger: writing or refactoring a private helper that fetches / loads / builds a value.

Do: stop the helper at the raw returned type. If callers need a projection (flattening, defaulting, filtering,
unwrapping), let each caller do it at the call site.

Do not: bake a caller-specific reshape (e.g. flattening a response to one of its inner lists, or defaulting a
nested field) into the helper. It hides the raw value from other callers, forces a second helper when a caller
needs it, and produces a name that describes only the last transformation.

Exception: keep the reshape inside the helper when every call site needs the same one AND the raw form has no
other useful reader. In that case, name the helper after the reshape (`loadEnabledUserIds`, not `loadUsers`).

### Rule: name a method for the check it actually performs

Trigger: naming or renaming a method that returns a filtered / validated / selected value.

Do: pick a name that matches exactly the filter(s) the method applies. If it selects by one attribute, name it
after that attribute. If a qualifier in the name implies a check the method does not perform, remove the
qualifier or add the check.

Do not: use qualifiers like `Active`, `Valid`, `Enabled`, `Live`, `Current` when the method does not enforce
that state. A future reader will assume the guarantee holds and skip re-adding it upstream, silently reintroducing
a bug.

```java
// Do — name matches behavior
private List<Subscription> getPlanSubscriptions(final String userId) {
    return getUserSubscriptions(userId)
            .stream()
            .filter(sub -> PlanCatalog.isPlan(sub.getPlanCode()))
            .collect(Collectors.toList());
}

// Do not — name promises "active" but method only filters by plan code
private List<Subscription> getActivePlanSubscriptions(final String userId) {
    return getUserSubscriptions(userId)
            .stream()
            .filter(sub -> PlanCatalog.isPlan(sub.getPlanCode()))
            .collect(Collectors.toList());
}
```

If the qualifier is load-bearing (a caller genuinely depends on it), add the check the name promises; do not
remove the qualifier and leave the semantic gap.

### Rule: split orchestration from per-item transformation

Trigger: a method (a) fetches / precomputes shared state, (b) iterates a collection, and (c) does non-trivial
work per item (nested loops, multi-step filtering, per-item state). It reads like two responsibilities layered
together — one method's worth of orchestration, one method's worth of per-item logic.

Do: keep the orchestrator short — fetch inputs, precompute lookups, then loop and delegate each item to a
per-item helper whose signature makes the inputs it needs explicit. The orchestrator's for-loop should be one
or two lines.

Do not: keep 30+ lines of nested per-item work inline in the orchestrator. It hides which state is shared
across items vs. scoped to one item, and it makes each responsibility harder to test in isolation.

```java
// Do
private List<Entry> buildEntries(final String key, final List<Item> items) {
    Map<String, Set<String>> indexByGroup = buildIndex(loadGroups(key));
    Set<String> supersededGroups = findSupersededGroups(loadGroups(key), key);

    List<Entry> result = new ArrayList<>();
    for (Item item : items) {
        result.addAll(buildEntriesForItem(key, item, indexByGroup, supersededGroups));
    }
    return result;
}

private List<Entry> buildEntriesForItem(final String key,
                                        final Item item,
                                        final Map<String, Set<String>> indexByGroup,
                                        final Set<String> supersededGroups) {
    // Per-item logic — filter groups, apply validators, emit entries.
    ...
}

// Do not
private List<Entry> buildEntries(final String key, final List<Item> items) {
    Map<String, Set<String>> indexByGroup = buildIndex(loadGroups(key));
    Set<String> supersededGroups = findSupersededGroups(loadGroups(key), key);

    List<Entry> result = new ArrayList<>();
    for (Item item : items) {
        // 30+ lines of nested filter/emit logic here.
        ...
    }
    return result;
}
```

Exception: keep the work inline when the per-item block is genuinely a handful of lines with no nested loops
and no independent responsibility — a for-loop that only appends one derived value per item is not two
responsibilities.

Prefer a per-item helper that returns a `List<Entry>` (or `Collection<Entry>`) and let the orchestrator use
`result.addAll(...)`. A helper that mutates a shared accumulator passed by reference is harder to test and
reads as a side-effecting procedure.

### Rule: extract non-trivial stream lambdas into named helpers

Trigger: a `map`, `filter`, `flatMap`, or other stream lambda contains local variables, branches, fallback logic, or more than one meaningful operation.

Do: extract the lambda body into a helper whose name describes the per-element decision. Keep the stream pipeline as a method reference or a short lambda that supplies the current element's identifier.

Do not: hide a lookup, validation, and fallback policy inside a block lambda. It prevents readers from scanning the collection flow and makes the per-element contract difficult to find or test.

For an object-copy mapping, name the helper after the copy invariant and use a method reference in the stream.

```java
return sources.stream()
        .map(this::copyWithoutOwner)
        .collect(Collectors.toSet());
```

Exception: keep a lambda inline when it is a single clear projection, predicate, or method call with no branch or local state.

```java
return entries.stream()
        .map(entry -> resolveEntryValue(key, entry.id(), overrides))
        .filter(Objects::nonNull)
        .toList();
```

### Rule: separate method stages with purposeful vertical whitespace

Trigger: a method coordinates multiple stages, such as preparation, a database or service lookup, result selection, logging, timing, and return.

Do: separate each logical stage with one blank line. Add one brief comment before a non-obvious stage when it explains the stage's purpose or a preserved business behavior. Keep related statements together, such as a lookup and its immediate result selection.

Do not: add blank lines between statements that form one operation, or comments that merely narrate syntax. Vertical whitespace and comments must make the method's control flow easier to scan.

```java
LookupPreparation preparation = prepareLookup(request);

// Resolve persisted values while preserving the legacy fallback contract.
Map<Id, Status> resolvedStatuses = loadAndSelectStatuses(preparation);

logger.debug("Resolved {} statuses", resolvedStatuses.size());

return resolvedStatuses;
```

```java
// Do
private LookupResponse loadLookup(final String key) {
    return Optional.ofNullable(client.fetch(key))
            .orElseThrow(() -> {
                log.error("Client returned null for key: {}", key);
                return new IllegalStateException("Client returned null for key: " + key);
            });
}

// Caller: reshape at the call site.
List<Item> items = Optional.ofNullable(loadLookup(key).getItems())
        .orElse(Collections.emptyList());

// Do not: bake the projection into the helper, forcing every caller into that shape.
private List<Item> loadItems(final String key) {
    LookupResponse response = loadLookup(key);
    return Optional.ofNullable(response.getItems()).orElse(Collections.emptyList());
}
```

The compact `Optional.ofNullable(...).orElse(...)` at the call site is the "Rule: avoid ceremony around one clear
validation rule" shape applied to a defaulting projection.

### Rule: inline trivial single-use helpers

Trigger: a private helper has one call site and only wraps a simple expression, pass-through constructor, or
obvious library call.

Do: inline the expression at the call site; add a concise comment there when the reason isn't obvious.

Do not: keep a helper only to name a one-line expression like `Math.min(limit, value)`,
`Optional.ofNullable(value)`, or `super(message, cause)`.

Exception: keep the helper when it names a meaningful project concept, protects a non-obvious invariant, is
likely to gain additional call sites, or keeps a fluent chain readable.

### Rule: prefer Javadoc blocks over line comments for anything a reader might inspect

Trigger: about to attach an explanatory comment to a declaration — class, interface, enum, record, method,
constructor, field, constant, inner type, annotation type, or interface method.

Do: put the explanation in a Javadoc `/** ... */` block placed directly above the declaration. Javadoc renders
in IDE hover tooltips, generated docs, and code-review UIs, and signals the text is part of the contract.

Do not: use `//` line comments above a declaration to carry that explanation, even for one-liners. Line comments
above declarations read as scratch notes and don't surface in tooling.

Reserve `//` line comments for scratch or step-level explanations INSIDE method bodies (a single expression in a
chain, a non-obvious branch, a workaround for upstream data). See "Rule: comment non-obvious steps; do not
comment obvious ones" for what belongs there and what doesn't.

Exception: skip the Javadoc block entirely when the identifier plus type already tell the whole story (e.g.
`MILLIS_PER_SECOND`, `MAX_RETRIES`, a private setter that mirrors its field). In those cases add no comment at
all — an empty Javadoc block is worse than none.

```java
/**
 * Values below 10^<N> are <unit-A> (<M> digits today); values at or above are <unit-B> (<K> digits). Threshold
 * stays unambiguous through ~year <Y>.
 */
private static final long UNIT_BOUNDARY = 1_000_000_000_000L;
```

### Rule: omit obvious class Javadocs

Trigger: adding or modifying a class, interface, enum, record, or implementation.

Do: add class-level Javadoc only when it documents a non-obvious project role, cross-layer contract, lifecycle constraint, or invariant that a reader cannot learn from the type name, implemented contract, constructor dependencies, and method Javadocs.

Do not: add one-line class Javadocs that restate an obvious type name or implementation role. Omit the Javadoc when it adds no material information.

Exception: retain concise class-level Javadoc when it explains a construction boundary, transaction ownership rule, feature-selection rule, or other fact that is essential to use or safely change the type.

### Rule: document non-trivial methods

Trigger: adding or modifying a method with more than three lines.

Do: add concise Javadoc directly above the method that explains its purpose, the essential approach, and the reason the method or its non-obvious behavior is needed.

Do not: make a reader infer an invariant, object-ownership boundary, or intentional omission from the method body alone. Do not use a one-line `/** ... */` Javadoc for a non-trivial method; use a multi-line standard Javadoc block with a summary, required contract tags, and spacing between the summary and tags.

Exception: omit Javadoc for test methods, or for a method of three lines or fewer when its purpose, operation, and reason are obvious from its name, parameters, and body.

### Rule: explain complex test scenarios in code

Trigger: a test needs multi-step setup, uses fakes, proxies, or mocks, or has assertions whose connection to the regression behavior is not immediately obvious.

Do: add concise comments before the relevant setup and assertion stages that explain the scenario being modeled, why it matters, and how the setup or assertion proves the expected behavior.

Do not: add Javadoc solely because a test is complex, or narrate self-evident test syntax.

Exception: omit comments when the setup and assertions already make the scenario, purpose, and proof obvious.

### Rule: name methods with an action and result subject

Trigger: adding or renaming a method.

Do: use a brief action-result name that distinguishes construction from copying and names the produced or affected subject, such as `createPerson` or `createPersonCopy`.

Do not: use vague verbs (`process`, `handle`, `manage`) or names that hide whether a method creates, copies, transforms, loads, validates, or removes its subject.

Exception: preserve established framework callbacks, JavaBean accessors, and interface methods whose names are fixed by their contract.

### Rule: use Javadoc for Java contracts that newcomers must understand

Trigger: writing or modifying a class, constructor, method, record, interface method, or custom exception whose
purpose, inputs, outputs, failure behavior, or project role isn't obvious to someone new to Java or the project.

Do: write a descriptive but concise standard Javadoc block with:

- Short first sentence explaining what the code does in project terms.
- Optional short `<p>` paragraph when runtime conditions, environment variables, or operational context are needed.
- `@param` for every parameter when the method takes arguments.
- `@return` when the method returns a value.
- `@throws` for checked exceptions and for runtime exceptions that are part of the contract.
- `{@link TypeName}` for Java symbols and `{@code literal}` for env vars, values, commands, URL fragments.
- A `javadoc -Xdoclint` verification step when changing non-trivial Javadocs.

Do not: use invalid Javadoc tags like `{@Config}` (use `{@link Config}`). Don't explain Java syntax, restate the
method name, or write Javadoc that says nothing beyond "gets X" / "sets Y". Don't add Javadoc to obvious one-line
wrappers or pass-through constructors (e.g. a method that only returns `Optional.ofNullable(value)`, or a constructor
that only calls `super(message, cause)`). Don't turn Javadoc into a README — move long operational lists to durable
docs unless the class can't be understood without them.

Keep `@param`, `@return`, and `@throws` text short. Explain the project contract, not the Java type or obvious
mechanics.

```java
/**
 * Builds the service endpoint URI from validated configuration.
 *
 * @param config validated preflight settings
 * @return service endpoint URI
 */
private URI serviceUri(Config config) {
    ...
}
```

### Rule: inherit unchanged interface contracts

Trigger: an implementation overrides an interface or superclass method whose Javadoc already defines the complete caller contract.

Do: omit implementation Javadoc when the inherited contract is complete. Use a multi-line `/** ... */` Javadoc block beginning with `{@inheritDoc}` only when the implementation adds a caller-relevant behavior, transaction boundary, failure mode, or invariant not defined by the inherited contract; document that addition after `{@inheritDoc}`.

Do not: repeat the interface method's summary, parameter tags, return tags, or exception tags in every implementation. Do not add a standalone `{@inheritDoc}` block: JavaDoc already inherits the interface contract by default.

Exception: write a complete implementation Javadoc when there is no inherited contract, or when the implementation changes a caller-relevant contract that cannot be expressed as a short addition to `{@inheritDoc}`.

### Rule: document records as contracts

Trigger: a `record` groups validated settings, parsed inputs, or state passed across layers.

Do: add concise record Javadocs and `@param` tags when the fields are part of a project contract.

Do not: document records that only mirror a trivial local tuple, DTO, or test fixture with obvious fields.

### Rule: define each record in its own file

Trigger: creating or moving a Java record.

Do: define the record as a top-level type in a file named after the record. Use package-private visibility when the
record is internal to its package.

Do not: nest a record inside another class or interface.

### Rule: comment non-obvious steps; do not comment obvious ones

Add a comment above the step when any of these are true:

- The predicate or transform encodes a business rule not visible in the expression (authorization, compliance,
  soft-delete behavior, an upstream contract).
- The step works around a quirk of upstream data (legacy values, nulls that "shouldn't" exist, off-by-one units).
- Ordering matters and reordering would break correctness.
- A reducer's identity or combiner does more than it appears (`BigDecimal` scale, non-commutative combine logic, a
  mutating accumulator).

Do not add a comment when:

- It restates the predicate ("only active users", "map to DTO", "sum totals").
- The step is a plain field access or a single-arg method reference whose name already explains it.

Placement: one line above the step it describes. Explain why, not what.

```java
// Optional chain
return findUserId(request)
        .map(userRepository::find)
        // Exclude soft-deleted accounts; the repo still returns them for audit reasons.
        .filter(User::isActive)
        // Authorization: only return data when the requester owns the record or the record is unowned (legacy).
        .filter(user -> user.ownerId() == null || user.ownerId().equals(requesterId))
        .map(this::toDto)
        .orElse(null);
```

```java
// Stream chain
return orders.stream()
        // Drop cancelled orders before pricing; cancelled orders keep their line items for audit but must not bill.
        .filter(order -> order.status() != Status.CANCELLED)
        .flatMap(order -> order.lineItems().stream())
        // Tax-exempt items are flagged at the line level because of multi-jurisdiction orders.
        .filter(line -> !line.isTaxExempt())
        .map(LineItem::subtotal)
        // Identity uses scale=2 so the running total never silently loses cents from a higher-scale addend.
        .reduce(BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP), BigDecimal::add);
```

### Rule: never attribute code to a ticket, reviewer, or review pass

Trigger: writing or editing a comment (line comment or Javadoc) describing why a piece of code exists.

Do: describe the invariant, business rule, upstream contract, or data quirk the code protects against. Present tense, no author.

Do not: name a ticket ID, reviewer, review tool, review pass, or review round in the comment. No `// <TICKET-ID>:`, `// <TICKET-ID> pre-commit review:`, `// (<Reviewer name>):`, `// (<Reviewer name> review):`, `// per <Reviewer name>'s review`, `// <Bot> PR#<N>:`, or similar. That context belongs in the PR description, commit message, and code-review thread — it rots as the codebase evolves.

```java
// Do
// Legacy trials keep locationAccountEligibility unset when userLocationId is blank; fall back to accountEligibility.

// Do not
// BE-1234: Legacy trials keep locationAccountEligibility unset (per Mayank's review, PR #827).
```

Exception: this rule is about comments in the code. Ticket IDs and reviewer references remain welcome in commit messages, PR descriptions, review threads, and other artifacts outside the source tree.

## Mockito unit tests

### Rule: select Mockito injection for the subject's dependency shape

Trigger: a Mockito unit test creates a subject with constructor and/or mutable field dependencies.

Do: inspect the subject's dependency shape before selecting injection. For constructor-only subjects with an unambiguous runtime-type dependency graph, declare every collaborator as a field-level `@Mock` and leave the `@InjectMocks` subject uninitialized so Mockito constructs it. For legacy subjects that also need mutable field injection, initialize constructor collaborators with `mock()`, explicitly construct the `@InjectMocks` subject with them, and let Mockito inject the remaining field mocks. Verify observable behavior, not constructor wiring alone.

Do not: pass `null` merely to satisfy a constructor, use constructor-parameter mocks with a separately constructed subject, or assume Mockito combines constructor injection with subsequent field injection.

Exception: explicitly construct the subject in setup when the test requires a real, delegating, or value collaborator that a mock cannot represent, or when two constructor collaborators have the same erased runtime type (for example, distinct generic callbacks). Retain `@InjectMocks` only when Mockito must inject remaining mutable legacy fields; otherwise do not annotate the explicitly constructed subject.

## External calls and resources

### Rule: keep credentials out of URLs and command text

Trigger: building URLs, connection strings, client configuration, request text, or command arguments with secrets.

Do: pass usernames, passwords, tokens, and similar secrets through the API's supported credential mechanism.

Do not: concatenate passwords or tokens into URLs, command text, logs, or other strings unless the API has no
safer supported path.

### Rule: pass external values as data

Trigger: generated text, requests, queries, or command invocations include values from users, configuration,
environment variables, files, or external systems.

Do: use structured APIs, typed builders, argument arrays, or parameter binding so unusual values stay data.

Do not: concatenate external values into executable text or protocol strings when a structured API exists.

### Rule: close external resources with try-with-resources

Trigger: opening connections, clients, streams, files, sockets, or other closeable resources.

Do: use try-with-resources at the smallest useful scope.

Do not: rely on manual `close()` calls when the resource lifetime fits try-with-resources.

### Rule: make external-call timeouts explicit

Trigger: code connects to a database, network service, subprocess, or filesystem resource that may hang.

Do: set bounded timeouts at the call boundary; let the outer retry or orchestration layer control the total
budget.

Do not: allow one external call to consume the full job, request, or retry budget unless that is intentional and
documented.

## Streams and collection results

### Rule: prefer streams for collection transformations

Trigger: transforming, filtering, projecting, or collecting every element of an in-memory collection.

Do: use a stream pipeline when it expresses the collection result directly. Keep the source order unless the
operation explicitly requires a different order.

Do not: use a mutable accumulator and a `for` loop for a pure map/filter/collect operation.

Exception: retain a loop when it needs early exit, checked-exception handling, resource traversal, or coordinated
mutation of multiple result collections. Do not introduce extra passes, intermediate state, or side-effecting stream
operations merely to avoid a loop. A sequential stream with `forEach` is allowed when preserving an existing mutable
collection's identity and order-dependent duplicate suppression requires mutation during traversal.

```java
return items.stream()
        .map(Item::value)
        .filter(Objects::nonNull)
        .collect(Collectors.toList());
```

### Rule: default terminal collector is `Stream.toList()` (Java 16+)

Do: end pipelines with `.toList()` when the project runs on Java 16+ and callers do not mutate the result.

Why: modern idiom; returns an unmodifiable list.

```java
List<UserDto> dtos = users.stream()
        .filter(User::isActive)
        .map(this::toDto)
        .toList();
```

### Rule: use `Collectors.toCollection(ArrayList::new)` only when callers mutate

Trigger: downstream code calls `.add()`, `.remove()`, sorts in place, or otherwise mutates the list.

Do: collect explicitly into a mutable list.

Do not: use `Collectors.toList()` — its mutability is implementation-defined and not part of the API contract.

```java
List<UserDto> dtos = users.stream()
        .map(this::toDto)
        .collect(Collectors.toCollection(ArrayList::new));
```

### Rule: empty and literal lists

| Need                                   | Use                 |
|----------------------------------------|---------------------|
| Empty immutable                        | `List.of()`         |
| Small immutable literal                | `List.of(a, b, c)`  |
| Empty mutable (legacy API requires it) | `new ArrayList<>()` |

`Collections.emptyList()` is acceptable but predates `List.of()`. On Java 9+, prefer `List.of()`.

## Unit and magic-number conversions

### Rule: name conversion constants

Trigger: writing arithmetic that converts between units (time, currency, bytes, etc.).

Do: declare a named constant so the expression names both units.

Do not: inline literals like `1000L`, `100`, `1024`.

```java
private static final long MILLIS_PER_SECOND = 1000L;

long expiryMillis = record.getExpirySeconds() * MILLIS_PER_SECOND;
```

The constant name documents which side of the boundary uses which unit.
