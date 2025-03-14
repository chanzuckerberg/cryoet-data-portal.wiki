We currently have two environments that have automated deployments: staging and production. Staging deployments happen once a PR has been merged in to `main` and production deployments happen once a Release PR has been merged in. This page is a quick overview of how our release process works. For more info, take a look at the [CryoET Data Portal Release Process document](https://docs.google.com/document/d/1CWNj2DtJ1QgFoQQ5XMzDseRKHvcpRDnIa2mUtI83P-0/edit#heading=h.ai5xa4ryjus9).

The `cryoet-data-portal` repo is now running on [Argus](https://chanzuckerberg.github.io/argus/)


## Staging

Key domain mappings

* argus - https://famous-redfish.staging-cryoet.staging.czi.team/
* primary - https://frontend.cryoet.staging.si.czi.technology/

Deployments to staging happen automatically for every PR that has been merged into `main`. This is beneficial because it allows us to test new features in a production-like environment before it hits production. The staging deployment workflow is defined in [argus-stack-staging-upsert.yaml](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/argus-stack-staging-upsert.yaml). After staging has been deployed, our E2E test suite will run to verify that everything is still working correctly.

### Release PR

Every PR merged into `main` also kicks off the [release please workflow](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/release-please.yml). This job uses [release-please](https://github.com/googleapis/release-please) to automatically create a release PR that does several things:

1. Bumps the version in `frontend/package.json`
1. Bumps the version in `release-please.manifest.json`
1. Updates the `frontend/CHANGELOG.md` file

The changelog is created using the PR titles for every merged PR after the last release. We use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) for categorizing each PR:

<img width="924" alt="image" src="https://github.com/user-attachments/assets/2d09c170-be47-4ced-8f61-0986b3865db0">

We currently support the following conventional commit prefixes:

| Type     | Description                  |
| -------- | ---------------------------- |
| Feat     | ✨ Features                  |
| Fix      | 🐞 Bug Fixes                 |
| Perf     | ⚡️ Performance Improvements |
| Revert   | ↩️ Reverts                   |
| Docs     | 📝 Documentation             |
| Style    | 💅 Styles                    |
| Chore    | 🧹 Miscellaneous Chores      |
| Refactor | ♻️ Code Refactoring          |
| Test     | 🧪 Tests                     |
| Build    | 🛠️ Build System              |
| Ci       | ⚙ Continuous Integration     |

## Production

Key domain mappings

* argus - https://genuine-sloth.prod-cryoet.prod.czi.team/
* primary - https://cryoetdataportal.czscience.com/

Deployments to production happen on demand upon merge of the Release PR. Prior to a deployment, make sure that the Release PR is approved before the deployment workflow starts. For production deployments, there are several components that make up the entire process defined in [argus-stack-prod-upsert.yaml](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/argus-stack-prod-upsert.yaml):

1. Deploys to production
1. Run prod E2E tests
1. Notify #proj-sci-cryoet-data-portal on slack if deployment succeeded or failed

### Rdev
To spin up an `rdev` (remote dev) environment on your PR, add stack label to trigger rdev creation - that will add an argus generated url that you will be able to use/share for preview for the lifespan of the PR and will be gone once the PR has been merged in.
