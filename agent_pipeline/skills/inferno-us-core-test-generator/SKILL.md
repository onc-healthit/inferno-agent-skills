---
name: inferno-us-core-test-generator
description: Generate Inferno server or client test suites from one specified US Core FHIR Implementation Guide package. Use for standalone US Core test generation or when the user opts into Step 0 of the Inferno IG-change workflow.
---

# Generate Inferno tests for a US Core version

Run generation when the user requests it, either directly or as Step 0 before the IG-change workflow. If the user skips Step 0, start with the IG comparison. A standalone generation request ends after reporting the result.

## Resolve inputs

- Use the exact target US Core version, including any ballot suffix. Resolve a local FHIR package `.tgz` or a version-specific URL from the user or HL7. Use a FHIR package for generation and the IG narrative inputs for the comparison step.
- Read `package/package.json` from the archive and verify the package name is `hl7.fhir.us.core`, the version matches the request, and the package targets FHIR R4. Resolve any mismatch before running. Use the manifest version as the source of truth for the run report because the generator can normalize it in output paths.
- Identify the US Core Test Kit source checkout or revision and a fresh candidate output path. Default to server generation and include client generation when requested.

## Generate the candidate

1. Create an isolated copy of the source kit at the candidate path or stage it in a temporary directory for later delivery. Preserve the original checkout and any existing candidate. Record the source path and revision if available. Keep any package-specific supplemental JSON resources next to their `.tgz` in the matching same-stem directory, as expected by the kit's loader.
2. Inspect the selected revision's `Rakefile`, generators, and Ruby and Bundler requirements. Use the kit's locked dependencies. Check where the selected generator writes the requested version and move any pre-existing output for that version and suite scope aside within the isolated workspace so stale files cannot pass verification. If the generator's normalized output version collides with another IG release, resolve the output scope before running.
3. Run the selected revision's single-package entry point from the isolated kit root. In revisions with the `new(package_path).generate` interface, use these commands with `package_path` set to the verified archive's absolute path. The stock `bundle exec rake us_core:generate` processes all `.tgz` files in `lib/us_core_test_kit/igs/` and generates both suite types.

   Server:

   ```sh
   BUNDLE_FROZEN=true bundle exec ruby -rlogger -r./lib/us_core_test_kit/generator \
     -e 'USCoreTestKit::Generator.new(ARGV.fetch(0)).generate' -- "$package_path"
   ```

   Client, when requested:

   ```sh
   BUNDLE_FROZEN=true bundle exec ruby -rlogger -r./lib/us_core_test_kit/generator \
     -r./lib/us_core_test_kit/client/generator \
     -e 'USCoreTestKit::Client::Generator.new(ARGV.fetch(0)).generate' -- "$package_path"
   ```

## Verify and hand off

- Confirm each requested generator succeeded and produced the expected versioned suite file and test files. In the checkout layout above, look under `lib/us_core_test_kit/generated/` for server and `lib/us_core_test_kit/client/generated/` for client. Check the generated Ruby syntax and attempt to load the target suite using the kit's test bootstrap and an isolated test database if needed. Check whether the kit entry point registers that suite.
- Deliver the generated candidate at the requested destination. Report the package source and exact version, kit source and revision, generated paths, suite IDs when available, and the generation, syntax, and suite-loading results. Report missing custom groups, suite registration, or validator configuration as integration work for the updater. For a generator failure, include the failing stage, error, and any partial output. Report each requested suite scope as complete only when its generator finishes and produces the expected files.
- During a combined run, compare the original and target IGs and inventory the original kit as the baseline. Give the generated candidate path to the updater as the target for approved changes. If generation fails, surface the blocker and use an existing kit only when the user has authorized that fallback.
