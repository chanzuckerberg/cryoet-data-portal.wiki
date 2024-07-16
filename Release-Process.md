We currently have two environments that have automated deployments: staging and production. Staging deployments happen for every PR and production deployments happen every day. This page is a quick overview of how our release process works. For more info, take a look at the [CryoET Data Portal Release Process document](https://docs.google.com/document/d/1CWNj2DtJ1QgFoQQ5XMzDseRKHvcpRDnIa2mUtI83P-0/edit#heading=h.ai5xa4ryjus9).

## Staging

https://frontend.cryoet.staging.si.czi.technology

Deployments to staging happen for every PR that is merged into `main`. This is beneficial because it allows us to test new features in a production-like environment before it hits production. The staging deployment workflow is defined in [staging-deploy.yml](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/staging-deploy.yml).After staging has been deployed, our E2E test suite is run to verify that everything is still working correctly.

### Release PR

Every PR merged into `main` also kicks off the [release notes workflow](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/create-frontend-release-pr.yml). This job uses [release-please](https://github.com/googleapis/release-please) to automatically create a release PR that does several things:

1. Bumps the version in `frontend/package.json`
1. Bumps the version in `release-please.manifest.json`
1. Updates the `frontend/CHANGELOG.md` file

The changelog is created using the PR titles for every merged PR after the last release. We use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) for categorizing each PR:

<img width="924" alt="image" src="https://github.com/user-attachments/assets/2d09c170-be47-4ced-8f61-0986b3865db0">

At the moment, release PRs require manual approvals before the workflow runs in order for the release to go through. This is a limitation in GitHub actions because it's not capable of approving PRs, so we would eventually need to create a GitHub bot that has permission to approve PRs for our repo.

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

https://cryoetdataportal.czscience.com

Deployments to production happen daily at 10am / 11am PST depending on daylight savings. Prior to a deployment, make sure that release PR is approved before the deployment workflow starts. For production deployments, there are several components that make up the entire process defined in [prod-deploy.yml](https://github.com/chanzuckerberg/cryoet-data-portal/blob/main/.github/workflows/prod-deploy.yml):

1. Run staging E2E tests
1. Merge release PR
1. Push release tag in format `web-v{version}`
1. Update release PR label to `autorelease: tagged`
1. Deploys to production
1. Run prod E2E tests
1. Notify #team-sci-imaging-data-portal on slack if deployment succeeded or failed

### Manual deployments

Manual deployments to production can be accomplished by using `Run workflow` button on the workflow page:

https://github.com/chanzuckerberg/cryoet-data-portal/actions/workflows/prod-deploy.yml

<img width="367" alt="image" src="https://github.com/user-attachments/assets/008002db-8950-4b72-b0e2-6850ada05edd">
