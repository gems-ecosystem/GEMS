# Contributing to GEMS

GEMS welcomes contributions in all forms: code, documentation, model libraries and examples.

The [developer guidelines](https://gems-energy.readthedocs.io/en/latest/support/dev-guidelines/) define the rules shared by the GEMS repositories: issues, branch names, pull request titles, labels, merge strategy and releases. This page is a summary. The guidelines prevail.

## Where to Contribute

| Contribution | Repository |
|---|---|
| Documentation, model libraries and examples | [GEMS](https://github.com/gems-ecosystem/GEMS) |
| Code of the Python interpreter | [GemsPy](https://github.com/gems-ecosystem/GemsPy) |
| Code of the PyPSA converter | [PyPSA-to-GEMS-Converter](https://github.com/gems-ecosystem/PyPSA-to-GEMS-Converter) |
| Code of the Antares legacy converter | [AntaresLegacyModels-to-GEMS-Converter](https://github.com/gems-ecosystem/AntaresLegacyModels-to-GEMS-Converter) |
| Code of the business view builder | [GEMS-ViewsBuilder](https://github.com/gems-ecosystem/GEMS-ViewsBuilder) |

The code of the interpreter, of the converters and of the view builder is not in the GEMS repository. To contribute code, fork the repository that holds it.

To contribute to Antares Simulator, follow [its contributing guide](https://github.com/AntaresSimulatorTeam/Antares_Simulator/blob/develop/CONTRIBUTING.md).

## Steps

1. **Open an issue** in the repository you want to change. A pull request without an issue is only accepted for a trivial documentation fix or an emergency hotfix.
2. **Fork the repository** and clone your fork: `git clone https://github.com/YOUR_USERNAME/REPOSITORY.git`
3. **Create a branch** from `main`, named after the type of change: `git checkout -b docs/your-change` for documentation, `git checkout -b feature/your-change` for a new feature.
4. **Make your changes.** See the sections below.
5. **Commit your changes** with a clear message and a sign-off. See [Developer Certificate of Origin](#developer-certificate-of-origin).
6. **Push to your fork**: `git push origin docs/your-change`
7. **Open a pull request** that targets `main` and links the issue. Labels and title follow the developer guidelines.

### Code

- Follow the existing code style and conventions.
- Write tests that cover your change.

### Documentation

- Use Markdown and follow the existing structure.
- Build the documentation locally if you can.

### Libraries and Examples

- Put a new library as a `.yml` file in the `libraries` folder.
- Test the library with at least one example study, and add this study to the `resources` folder.

## Review

A pull request is merged when the CI checks pass and a committer has approved it. A committer can also ask for changes or close it. If the discussion does not lead to an agreement, the committers decide.

The roles, the decisions and the votes are described in the `GOVERNANCE.md` file at the root of the GEMS repository.

## License

Contributions are made under the license of the repository, the Mozilla Public License 2.0, in its `LICENSE` file.

Every new source file starts with a license header that contains `SPDX-License-Identifier: MPL-2.0`. Copy the header of another file of the repository.

## Developer Certificate of Origin

Every commit must be signed off. The `Signed-off-by` line gives the name and email of the commit author. It states that you agree to the [Developer Certificate of Origin](https://developercertificate.org/).

Sign off with your real name: the name people in the community know you by, not an anonymous ID. Git takes it from your settings:

```bash
git config user.name "Your Name"
```

Sign off a commit with `-s`:

```bash
git commit -s
```

A coding agent does not sign off its commits. The person who submits them is their author, signs them off and answers for their content. This rule is TO BE CONFIRMED BY THE MAINTAINERS.

To correct the author of your last commit and sign it off:

```bash
git commit --amend --reset-author -s
```

To sign off the commits already on your branch, rebase it, then push it again with `git push --force-with-lease`:

```bash
git rebase --signoff origin/main
```

## License Information

Every file needs a license and a copyright holder, in its header or in `REUSE.toml`. Check it before you open a pull request:

```bash
uvx reuse lint
```

## Security

Do not report a security vulnerability in a public issue. Follow the [security policy](https://github.com/gems-ecosystem/GEMS/security/policy), in the `SECURITY.md` file at the root of the GEMS repository.

## Code of Conduct

Everyone who takes part in the project follows the code of conduct, in the `CODE_OF_CONDUCT.md` file at the root of the GEMS repository.
