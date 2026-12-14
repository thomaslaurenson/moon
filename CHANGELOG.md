# Changelog

## 0.9.0 - 2026-12-15

### Added

- Add a colour rule for command line output, in interactive mode only
- Add help text rules for Go commands

### Changed

- Rewrite the README rules around a length ceiling, leaving commands and flags to the help
- Limit the docs voice to docs sites, and stop it over-explaining

### Removed

- Remove the docs-readme bundle, now that every full-project bundle carries the README rules

## 0.8.0 - 2026-12-02

### Added

- Add docs bundles for writing READMEs, docs site pages and research pages

### Changed

- Point a public C++ library's README at its docs site
- List the unformatted files when the Go format check fails
- Link the prerelease notes to the commit they were built from

### Fixed

- Require the Go exit code error type only where a command returns one

## 0.7.5 - 2026-11-20

### Changed

- Pin actions from the repository's own owner, such as gpipe, to a major version again

## 0.7.4 - 2026-11-20

### Changed

- Pin actions from the repository's own owner, such as gpipe, to a commit SHA
- Resolve the newest Go patch in setup-go rather than one cached on the runner

### Fixed

- Name the workflow when watching the main and tag runs
- Describe gpipe setting up its own Go rather than using the runner's

## 0.7.3 - 2026-11-18

### Added

- Add the pull request flow from push to release: empty body, checks, squash merge, signed tag
- Add folding Dependabot pull requests into one update branch

### Changed

- Source changelog entries from the commits rather than the pull request description
- Fix a standard library vulnerability by cutting a new release rather than editing the go directive

### Updated

- Build release binaries with Go 1.27.4

## 0.7.2 - 2026-10-23

### Updated

- Build release binaries with the newest Go 1.27 patch release
- Update dependencies

## 0.7.1 - 2026-10-05

### Added

- Add C++ rules for dependencies shared with a sibling library and overriding a vendored configuration
- Add 32-bit and MinGW cross builds for C++ libraries, with their Makefile targets and CI jobs
- Add a project macro that tells a C++ test UBSan is on

### Changed

- Make UBSan findings fail C++ sanitizer and fuzz runs, with a per-target opt-out for vendored code
- Move C++ submodules by hand to upstream releases rather than through Dependabot
- Cap bash lines at 80 characters

## 0.7.0 - 2026-09-15

### Added

- Add a GENERATE section for Makefile targets that rewrite checked-in files
- Add an include ordering tier for a library's own public headers

### Changed

- Say where a modular library declares each module's error type
- Describe the aggregate include path as redundant rather than forbidden

### Fixed

- Correct the error accessor names to the method casing the C++ fragments enforce
- Add the examples directory to the C++ paths filter
- Spell workflow_call consistently across the workflow fragments

## 0.6.0 - 2026-09-13

### Added

- Add git branch and commit conventions to every bundle
- Add a command line output fragment for the marker vocabulary, shipped to CLI bundles only
- Add a Docker Compose fragment, a shared changelog extraction recipe, and Bash Makefile and badge fragments
- Add the C++ embedded completion check and an alias for the application core

### Changed

- Split pull request titles from the commit conventions, state the action pin notation once
- Require every workflow caller to declare read permissions at the top
- Pass GitHub context through the environment and drop the tag step from the rolling prerelease
- Align the PowerShell output helpers with the marker vocabulary
- Bring the moon repository in line with its own Go bundle
- Refer to fragments by name without the markdown extension, in bundles, the CLI and the prose

### Fixed

- Correct the Docker rules for non-root users, healthchecks and the ADD example on scratch images
- Fix the GCC install directory detection and the integration and fuzz examples in the C++ fragments
- Resolve the contradictions between the shared rules and the C++, Go and Bash fragments
- Add the flat style to every badge row, and use British spelling and code fence hints throughout

### Removed

- Remove the WoW fragments and bundles
- Remove cross-language references an agent reading one bundle cannot see

## 0.5.0 - 2026-09-11

### Added

- Add C++ fragments for output, CLI scaffolding, tooling, interrupts, make, Docker and library releases
- Add C++ coverage, sanitizer and version targets, and the CI jobs that run them
- Add a Dependabot entry for Docker base images

### Changed

- Restructure the C++ bundles around one project placeholder, ordered so each fragment follows what it assumes
- Move the C++ release workflows and Makefile targets into fragments of their own
- Test C++ under both compilers and both build types, building each platform in one job
- Require every C++ CLI to ship shell completion
- Take file paths as std::filesystem::path throughout the C++ examples

### Fixed

- Resolve the contradictions across the C++ CMake, testing and workflow fragments
- Fix the C++ library version header, warning bar, fuzz harness wiring and member naming rule
- Make every C++ make target runnable from a clean checkout

### Removed

- Remove macOS from the C++ release path

## 0.4.2 - 2026-09-10

### Added

- Add a shared output marker vocabulary for messages a command line tool prints

### Removed

- Remove the binary name prefix from fatal error lines in the Go and bash fragments

## 0.4.1 - 2026-08-25

### Added

- Add a review-findings bundle for running a review and reporting what it found
- Add a review-fixes bundle for working through findings one at a time

## 0.4.0 - 2026-08-24

### Added

- Add a bundle expand subcommand, replacing the bundle show list flag

### Changed

- Make a bare invocation print usage to stderr and exit non-zero
- Render make help with section headings, ordered by everyday use
- Require the debug flag only for CLIs that emit diagnostics
- Quote the failing input in error messages

### Fixed

- Fix version reporting for go install builds and local builds near the dev tag
- Fix the dev release check to treat API failures as failures

## 0.3.0 - 2026-08-11

### Added

- Add comment conventions covering history, earned length, and pre-empting wrong fixes
- Add C++ portability rules for include hygiene, binary I/O, and path types
- Add container image labels and ghcr publishing to the C++ application tier
- Expand the bash workflow, testing, and style fragments, add bash-project badges

### Changed

- Tie C++ CI depth to the trigger, test under both GCC and clang
- Define the C++ library workflow set, make build and prerelease depend on the tier
- Split the C++ build directory by configuration, define the warning bar once

### Fixed

- Configure clang-tidy against clang so its lint output stops being fiction
- Correct the fetch-depth, GH_REPO, gpipe Go, and get_changelog header rules

### Removed

- Remove install_clang_tools, resolving clang tool paths per platform instead

## 0.2.6 - 2026-08-06

### Updated

- Move to new gpipe action

## 0.2.5 - 2026-07-25

### Fixed

- Parallel build for cpp
- Tidied cpp testing approach

## 0.2.4 - 2026-07-22

### Added

- Add a non-ASCII character check to the check command

### Changed

- Make the third-party include example in the cpp fragments generic

### Removed

- Remove the branches fragment

## 0.2.3 - 2026-07-21

### Changed

- Made CPP testing generic

## 0.2.2 - 2026-07-20

### Added

- Add a get_changelog target and document the v-prefixed tag versus bare changelog header
- Make PyPI publishing optional over a GitHub-release baseline for Python libraries
- Default the Python version badge to a static requires-python badge
- Clarify dependency groups versus extras across the Python fragments

### Changed

- Rename the python-app bundle to python-tools and restructure it around domain-named script directories
- Use standard-library logging across all Python tiers
- Print the full coverage table in test_coverage and document the total line as the badge source

### Removed

- Remove the Python structlog logging fragment

## 0.2.1 - 2026-07-17

### Added

- Add the cpp-lib-cli and cpp-lib-cli-code bundles for a library that ships a CLI binary
- Add cpp fragments for error handling, Doxygen, integration testing, and fuzz testing

### Changed

- Restructure the cpp tiers around a public API in include and a shipped binary in app
- Move main into app so src always builds a library target that tests link
- Restructure cpp testing around unit, integration, functional, and fuzz layers
- Give the cpp code bundles per-tier rules, matching the Python tiers
- Add warning, sanitizer, and multi-module library conventions to the cpp cmake fragments
- Split the git conventions fragment into separate commits and branches fragments

### Fixed

- Fix path, variable scope, testing option, and target naming issues across the cpp cmake fragments
- Fix ctest layer selection and skip handling in the cpp testing fragments
- Harden the Go dev prerelease delete against a flaky GitHub API

## 0.2.0 - 2026-07-14

### Added

- Add fragment list and fragment show commands for discovering and printing individual fragments
- Add shell completion for bundle and fragment names via the completion command

### Changed

- Restructure the CLI around two nouns, fragment and bundle, each with list and show subcommands
- Rename list to bundle list, and show to bundle show
- Fold the recipe command into bundle show --list
- Move fragments to src/fragments and bundle definitions to src/bundles

### Removed

- Remove the build command

## 0.1.2 - 2026-07-13

### Added

- Detect Python library and CLI tiers from pyproject build-system and scripts
- Add AssembleMany with fragment deduplication for multi-bundle init
- Add recipe validation to CI

### Changed

- Move build output to dist/bundles, reject unknown directives
- Adopt PEP 735 dependency groups, expand structlog and CI workflow fragments

### Fixed

- Fix cmake, SavedVariables, and fmt_check recipe issues across language fragments

## 0.1.1 - 2026-07-06

### Changed

- Refactor Python modules to better support lib and app projects

### Updated

- Improve Dependabot configuration for security-only updates

## 0.1.0 - 2026-07-06

### Added

- Initial release
