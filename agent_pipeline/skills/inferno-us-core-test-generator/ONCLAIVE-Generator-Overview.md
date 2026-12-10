# The Inferno US Core Test Kit generator

The generator reads a versioned US Core Implementation Guide (IG) package from [`lib/us_core_test_kit/igs/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/igs). Run `bundle exec rake us_core:generate` from the repository root to generate the server and client suites for every package in that directory.

## Where the generator and templates live

| | Generator code | ERB templates |
|---|---|---|
| Server | [`lib/us_core_test_kit/generator/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generator) | [`generator/templates/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generator/templates) |
| Client | [`lib/us_core_test_kit/client/generator/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/client/generator) | [`client/generator/templates/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/client/generator/templates) |

The Ruby generator extracts metadata from the IG package. The ERB templates use that metadata to render Ruby tests for each applicable profile.

## What gets generated

- **Server** output goes into `lib/us_core_test_kit/generated/<version>/`. It includes Ruby suites, groups, and tests, plus `metadata.yml` files for the suite and individual profiles. As an example, the [v8 AllergyIntolerance folder](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generated/v8.0.0/allergy_intolerance) has search, read, and Must Support tests alongside its metadata.
- **Client** output goes into [`lib/us_core_test_kit/client/generated/<version>/`](https://github.com/inferno-framework/us-core-test-kit/tree/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/client/generated/v8.0.0). It includes a Ruby suite, groups, and tests.

## What a new IG package can pick up

Changes to structured IG requirements can flow through when the generator already knows how to read them. For example, the [AllergyIntolerance `metadata.yml`](https://github.com/inferno-framework/us-core-test-kit/blob/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generated/v8.0.0/allergy_intolerance/metadata.yml#L76) captures Must Support elements such as `clinicalStatus`, `verificationStatus`, `code`, and `patient`, along with mandatory elements, terminology bindings, and search parameters. A change to those definitions can update the metadata and the tests that use it on the next run.

## What still needs a code change

New test behavior and requirements expressed only in IG prose need review. For example, the [server search template](https://github.com/inferno-framework/us-core-test-kit/blob/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generator/templates/search.rb.erb#L33) adds an optional implantable device type code input to Device tests. The template supplies that input explicitly, so a package update alone would leave that behavior as written. A change to when the input appears belongs in the template. Version-specific rules, such as which profiles to exclude, may require a change in the [generator’s special cases](https://github.com/inferno-framework/us-core-test-kit/blob/5e01e4eb0f3f3c2e57ad5f05862b4ce7cf9e5b80/lib/us_core_test_kit/generator/special_cases.rb).
