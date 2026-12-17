# AGENTS.md

Mule Health Check API is a single-module XML SDK connector that Mule applications
embed to report runtime statistics, application health, and external-system connectivity.

## Build and verification

- Use the checked-in Maven 3.9.12 wrapper with JDK 17. `.sdkmanrc` specifies Temurin,
  and `.github/workflows/build.yml` builds with Java 17 and enables the Mule EE repository.
- From the repo root, run the CI build steps: `./mvnw --no-transfer-progress compile`
  and `./mvnw --no-transfer-progress --batch-mode verify`.
- For a clean build, run `./mvnw -B clean verify`. It runs the inherited Spotless check
  and builds and validates the Mule extension.
- Generated extension docs go to `target/docs/`. Verify can also refresh the timestamp
  in `docs/3.2.x/avio-health-check-documentation.html`; keep timestamp-only churn out of fixes.
- To try a local snapshot in a consumer app, run `./mvnw -B install` and use the POM
  version with the `mule-plugin` classifier in the consumer dependency.
- The POM has MUnit extension support, but no MUnit suites or Java tests are checked in.
  A successful Maven build does not exercise the endpoints in a running Mule app.
- For behavior changes, verify the affected request in a minimal consumer app. Check
  the response body and HTTP status; for external-system fixes, stub the relevant flow
  and capture the result for the applicable success and failure cases.

## Where to change what

- `src/main/resources/org/mule/extensions/smart/connector/module-health-check.xml`: XML SDK config, `health-check` operation, route handling, and inline DataWeave.
- `src/main/resources/api/health-check-api.raml`: HTTP contract; `src/main/resources/api/` also holds the included datatypes, examples, and traits.
- `src/main/resources/module_health_check/dw/error.dwl`: shared error mapping exported by the Mule artifact descriptor.
- `src/main/java/com/avioconsulting/mule/health/`: JVM and OS statistics helpers invoked by the XML module.
- `src/main/resources/META-INF/mule-artifact/mule-artifact.json`: module entry point, package and resource exports, and runtime requirements.
- `Readme.md` and `exchange-docs/home.md`: consumer setup and usage. `docs/3.2.x/` contains the versioned connector reference.

## Downstream compatibility

- The public surface includes `module-health-check:config`, `module-health-check:health-check`,
  the HTTP paths and response schemas in RAML, and the exports in the Mule artifact descriptor.
- Ask before renaming configuration properties or exports, changing defaults, removing
  response fields, or changing HTTP status behavior. Keep the XML implementation, RAML
  examples, and consumer docs aligned when behavior changes.
- The artifact requires Mule EE 4.9.4 or later running on Java 17. The connector POM
  sets the Java compiler release to 17.
- When advising consumers on Mule EE 4.4.0–4.9.3 or Java 8 or 11, recommend Health Check API
  3.1.1 with a Java version supported by their Mule runtime. For Mule versions below 4.4.0,
  check older connector release requirements. See [consumer setup](Readme.md#setup).
- The sample consumer listener mounts the RAML paths at `/monitor/*`; the module routes
  by `rawRequestPath` suffix. Capture both the listener mapping and the full request path.
- Compare `src/main/resources/api/datatypes/system-check.raml` with the actual flow payload
  before changing external-system response handling: RAML uses `name`, while the README
  mentions `systemName` and shows both spellings. Preserve compatibility with existing flows.

## AI issue triage

- Use `bug` for observed regressions or broken behavior, `enhancement` for a requested
  capability, and `question` for usage or configuration help. For docs-only issues,
  use `documentation` if the workflow allows it. Preserve existing labels.
- For a bug, ask for the connector version, Mule runtime and Java versions, and
  deployment type. Ask which endpoint and HTTP method failed, what was expected,
  and what status, body, or error was observed.
- Request a minimal, sanitized consumer POM excerpt plus Mule XML showing the
  listener, response status mapping, and `module-health-check` config and operation.
  For external checks, ask for a stub of the failing named flow and its expected
  and actual payloads or errors.
- For runtime-stat discrepancies, ask for the affected field and OS or container
  context. For build failures, ask for the first Maven error and whether the Mule
  EE repository is configured; omit the Maven settings file and credentials.
- Ask for only the details needed for the next step. Replace tokens, credentials,
  internal hostnames and addresses, connection strings, and customer data in config,
  health responses, and logs. Use consistent placeholders to correlate the reproduction.

## CI and review

- The build runs for PRs targeting `main` and for pushes to `main`, `chore/**`, `feat/**`,
  and `fix/**`. For a proposed fix, report the local Maven results and check that the PR
  ran the `Build-Maven` job; report a missing run explicitly.
- Include the reproduction or manual check used for connector behavior changes and state which runtime and Java versions were exercised.
- `CODEOWNERS` names `@avioconsulting/avio-mulesoft-frameworks` for repo-wide review.
- `.github/workflows/build.yml` also wires Maven Central release and post-release versioning. Use the local build and consumer-app checks above for fixes.
