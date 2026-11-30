# Contributing to NFDI4Energy

Thank you for your interest in contributing to NFDI4Energy! 🎉

NFDI4Energy is a community-driven initiative that builds an open ecosystem for FAIR research artefacts in energy systems research. Our repositories contain software for our services, metadata schemas, ontologies, requirement collections, recommendations and teaching material, and all of them benefit from input by the community.

These guidelines apply to all repositories in the [NFDI4Energy GitHub organization](https://github.com/NFDI4Energy). If a repository has its own `CONTRIBUTING.md`, that file takes precedence.

By participating, you agree to follow our [Code of Conduct](https://github.com/NFDI4Energy/.github/blob/main/CODE_OF_CONDUCT.md).

---

## Table of Contents

- [Ways to contribute](#ways-to-contribute)
- [Before you start](#before-you-start)
- [Reporting bugs and suggesting features](#reporting-bugs-and-suggesting-features)
- [Contributing changes](#contributing-changes)
- [Contributing to schemas, ontologies and recommendations](#contributing-to-schemas-ontologies-and-recommendations)
- [Review process](#review-process)
- [Licensing](#licensing)
- [Recognition](#recognition)
- [Getting help](#getting-help)

---

## Ways to contribute

You don't need to be a software developer to contribute. We welcome:

- **Feedback and bug reports.** Tell us what doesn't work or what is unclear.
- **Feature ideas and requirements.** Describe what you need for your research.
- **Documentation.** Fix typos, improve explanations, add tutorials or examples.
- **Code.** Fix bugs, implement features, add tests.
- **Domain expertise.** Propose metadata elements, ontology terms, crosswalks or recommendations.
- **Use cases and showcases.** Share how you use NFDI4Energy services in your research ([Showcases](https://nfdi4energy.uol.de/services-and-resources/showcases/)).

Looking for a place to start? Look for issues labelled
[`good first issue`](https://github.com/search?q=org%3ANFDI4Energy+label%3A%22good+first+issue%22+is%3Aopen&type=issues)
or [`help wanted`](https://github.com/search?q=org%3ANFDI4Energy+label%3A%22help+wanted%22+is%3Aopen&type=issues).

## Before you start

- **Search existing issues and discussions.** Your topic may already be under discussion.
- **Open an issue before larger changes.** For anything beyond small fixes, please describe your idea first. This way we can agree on the approach before you invest time, and avoid duplicate work.
- **Read the repository's README.** It explains the purpose of the repository, how to set it up and any project-specific conventions.

## Reporting bugs and suggesting features

Please open an issue in the respective repository. Use an issue template if one is provided.

**For bug reports**, please include:

- what you did (steps to reproduce),
- what you expected to happen,
- what actually happened (error messages, screenshots, logs),
- your environment (operating system, browser, software version) where relevant.

**For feature requests and requirements**, please describe:

- the problem or research task you want to solve,
- who would benefit from it,
- possible solutions or examples from other tools, if you know any.

> ⚠️ Please do not report security vulnerabilities in public issues. Contact us at [info@nfdi4energy.org](mailto:info@nfdi4energy.org) instead.
<!-- TODO: optionally add a SECURITY.md with a dedicated contact -->

## Contributing changes

We use the standard GitHub workflow:

1. **Fork** the repository and clone your fork.
2. **Create a branch** for your change, with a descriptive name (e.g. `fix-export-error` or `add-crosswalk-datacite`).
3. **Make your changes.**
   - Follow the existing code style and project structure.
   - Add or update tests if the repository has them.
   - Update the documentation if your change affects usage.
   - Keep changes focused: one topic per pull request.
4. **Commit** with clear messages that explain *what* changed and *why*.
5. **Open a pull request** against the default branch.
   - Describe your change and link the related issue (e.g. `Closes #42`).
   - Make sure automated checks (CI) pass.
   - Mark the pull request as *draft* if it is still work in progress; early feedback is welcome.

## Contributing to schemas, ontologies and recommendations

Several of our repositories contain community standards rather than software, for example [ERSmeta](https://github.com/NFDI4Energy/ERSmeta) and the [ERSE Recommendations](https://github.com/NFDI4Energy/ERSE_Recommendations). Changes there can affect many users, so we ask you to:

- **Start with an issue or discussion** that explains the motivation for the change, ideally with a concrete use case from energy research.
- **Reuse existing vocabularies** where possible (e.g. CodeMeta, schema.org, the [Open Energy Ontology](https://github.com/OpenEnergyPlatform/ontology)) and reference them.
- **Keep all formats consistent.** If a schema is provided in several formats (e.g. SHACL and JSON schema), update all of them, as well as the documentation and crosswalks.
- **Consider backwards compatibility** and mention breaking changes explicitly.

Contributions to the [Simulation Scenario Ontology](https://github.com/NFDI4Energy/simulation-scenario-ontology) are made directly in the [Open Energy Ontology](https://github.com/OpenEnergyPlatform/ontology). Please follow the contribution guidelines there.

## Review process

- Each repository is maintained by the NFDI4Energy team responsible for it. A maintainer will review your issue or pull request and give feedback.
- We aim to give a first response within a week. As a consortium of researchers, our capacity is limited, so please be patient and feel free to send a friendly reminder.
- Reviews are a conversation: we may ask questions or suggest changes before merging.
- A pull request is merged once it has been approved by at least one maintainer and all checks pass.

## Licensing

Each repository states its license in its `LICENSE` file (e.g. MIT, AGPL-3.0, CC0-1.0, CC BY 4.0). By submitting a contribution, you agree that it will be released under the same license as the repository.

Please only contribute content that you have the right to share, and credit any sources you reuse.

## Recognition

We value every contribution:

- Contributors are visible in the repository's contributor list and are mentioned in release notes.
- Where a repository provides a `CITATION.cff`, significant contributors can be added as authors. Feel free to ask!
- Releases of our software and standards are archived in the [NFDI4Energy Zenodo community](https://zenodo.org/communities/nfdi4energy), which makes them citable.

## Getting help

- **Questions about a repository:** open an issue or discussion in that repository.
- **Questions about research data management in energy research:** use the [NFDI4Energy Helpdesk](https://nfdi4energy.uol.de/services-and-resources/helpdesk/).
- **General questions:** contact us at [info@nfdi4energy.org](mailto:info@nfdi4energy.org).
- **Stay up to date:** subscribe to our [quarterly newsletter](https://nfdi4energy.uol.de/community-and-updates/newsletter/) or follow us on [LinkedIn](https://www.linkedin.com/company/nfdi4energy/) and [Mastodon](https://nfdi.social/@nfdi4energy/).

Thank you for helping to make energy research more FAIR! 💡
