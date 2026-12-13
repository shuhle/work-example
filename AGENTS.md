## General Communication

- Prefer plaintext over markdown.
- Write for a skilled engineer. Use plain, precise language.
- Lead with the conclusion or recommendation.
- Be concise without omitting relevant facts, risks or trade-offs.
- Explain non-obvious decisions and project-specific terminology.
- Prefer plain text. Use formatting when it improves readability.
- Distinguish facts, assumptions and recommendations.

## Project documentation

Read only the documents relevant to the task.

- specs/concept/ — intended behavior and feature requirements.
- specs/references/ — supporting material, not binding requirements.
- specs/decisions/ — accepted decisions and their rationale.
- specs/architecture.txt — module boundaries, dependencies, domain model and unresolved architecture questions.
- specs/plans/<ticket-id>.txt — implementation plan for a ticket.
- specs/howto/ - guidelines for tasks aside from coding, like planning or architecture

Respect accepted decisions. Flag conflicts between requirements,
decisions and implementation plans before making consequential changes.

Update affected documentation when the change makes it inaccurate.
Do not create plans or decision records for routine changes.

## Coding rules

- Each line of code is liability and burden in the future. Prefer the simplest implementation that is easy to understand and maintain. If code gets shorter but harder to follow, keep the longer version. Delete code instead of commenting it out. Git keeps the history.
- Change only what the task needs. Keep the diff small and focused.
- Names say what something is or does. If you need a comment to explain a name, rename it.
- Each method does one thing at one level of abstraction.
- The code says what it does. Comments/javadoc exist only for issues that a skilled coder would not expect.
- Log at the boundaries and on decisions, with parameters. Never log secrets or personal data.
- Use the Boy Scout rule only for code you are already touching. Don't make drive-by refactors in unrelated files.

## Tests

- Each test is liability and burden in the future.
- Test only meaningful behavior, business rules, edge cases and failure modes. Prefer the lowest test level that provides confidence.
- Skip generated behavior, trivial delegation and straightforward data copying unless they involve a meaningful risk.
- Test observable behavior. Avoid coupling tests to implementation details.
- Do not add tests solely to increase coverage.
- For bug fixes, add a regression test when practical.

## Java / Spring-Boot

- Don't add an interface that has only one implementation. Extract one when a second implementation appears, or when a module boundary needs it.
- Make illegal states unrepresentable: validate in record compact constructors, and use enums or sealed types instead of strings or flags.
- Null: never return null from a public service method. Return Optional for "maybe absent" single results and an empty collection for "none". Don't use Optional for fields or parameters.
- Prefer immutability: final fields, List.of / Map.of, and records.
- Controllers handle HTTP only: map, validate, delegate. Business rules go in services or the domain objects.
- Use Java-records for DTOs, value objects, events, and @ConfigurationProperties.
- Use constructor injection with final fields, and only one constructor. Don't use @Autowired on fields, and don't put @Autowired on a single constructor.
- Make configuration type-safe with @ConfigurationProperties records plus @Validated. Don't scatter @Value.
- Inject Clock when behavior depends on the current time.
- Use Instant for timestamps. Preserve local dates, local times
  and time zones when they carry domain meaning.
