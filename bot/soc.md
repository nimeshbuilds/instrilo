# Instrilo SOC runbook

Instrilo turns guidance, project configuration and evaluation cases into runnable Python and TypeScript agents. The SOC lead should distinguish a defect in the local workbench, a defect distributed in generated code, and an incident in one operator’s deployed agent. A change to a generator can affect multiple frameworks and every later export. A deployed copy has its own identity, credentials, tools and release history. Use the [organization SOC playbook](https://github.com/nimeshbuilds/.github/blob/main/bot/soc.md) for assignment and the [repository security policy](../SECURITY.md) for private reporting and support scope.

## Route the finding

| Surface and first reviewer | Boundary to check | Evidence to retain |
| --- | --- | --- |
| Local workbench · application reviewer | The local HTTP service checks the host, session token and origin for protected requests. Preview, import and export must stay inside the selected workspace, including when paths contain symlinks. | Route name, decision, OS and fixture-relative path. Omit the session URL and token. [Server](../src/server.ts) · [security tests](../tests/security.test.ts) |
| Adapter or provider · runtime reviewer | An installed adapter executes trusted local code. The recorded pin binds the inspected bundle. A worker receives declared credentials, and fixture conformance withholds them. Provider sign-in belongs to the official CLI. | Adapter ID, recorded and reviewed hashes, provider kind and declared environment **names**. [Adapter loader](../src/adapters.ts) · [provider authentication](../docs/AUTHENTICATION.md) |
| Exported runtime or MCP · generator reviewer | Separate the template version from downstream modifications. Generated identity checks validate configured claims and scopes. Tenant-specific data authorization belongs to the tool backend. | Export language, framework, target, generator commit and affected template. [Templates](../src/templates/) · [security policy](../SECURITY.md) |
| Recorded run or release evidence · evidence reviewer | Recorded native and LangGraph runs bind approval to one operation. A changed build or stale approval must stop resume. Evaluation evidence is tied to the guidance, configuration, dataset and judge. | Run state, event position, build fingerprint and synthetic case ID. [Run semantics](../docs/RUNS.md) · [evidence implementation](../src/evidence.ts) |

## Triage and containment

File suspected security defects via the repository’s [private advisory channel](https://github.com/nimeshbuilds/instrilo/security/advisories/new). Establish the affected commit, earliest known distributed package if relevant, and the observed consequence. A refused request or stale-build rejection can be evidence that a control worked. Escalate to the SOC lead when a package contains an affected template, a private export has been shared, or a previously approved tool action has an uncertain outcome. Record who can confirm which exports actually reached a deployment.

For a suspected adapter integrity problem, have the workstation owner suspend builds using that adapter and retain the recorded pin. For an interrupted side effect, have the tool owner reconcile its status before anyone resumes the run. Keep prompts, responses, tool arguments and provider credentials out of shared findings. The default run bundle omits content, and an operator should review a bundle before sharing it. [Recorded run handling](../docs/RUNS.md)

## Fix, verify and close

Use an isolated checkout with Node 22, locked dependencies and synthetic projects. After `npm ci`, run `npm run check` and `npm run build`. Use `node --import tsx --test tests/security.test.ts tests/adapters.test.ts tests/runs.test.ts` for the boundaries above. For generator changes, inspect a freshly generated project for each affected language and framework and run the corresponding fixture checks in [CI](../.github/workflows/ci.yml). Record the exact checks and any skipped framework.

The release reviewer ties the patched source to the GitHub release tarball, checksum and installation verification results. The repository supports fixes on the default branch. Operators of existing exports must regenerate or patch, review their customizations, and redeploy. Track that downstream handoff independently of the source fix. [Release workflow](../.github/workflows/release.yml) · [supported code](../SECURITY.md)
