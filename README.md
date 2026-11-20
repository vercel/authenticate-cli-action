# authenticate-cli-action

GitHub Action to authenticate the [Vercel CLI](https://vercel.com/docs/cli) in
GitHub Workflows by exchanging a GitHub OIDC token for a short-lived Vercel CLI
access token.

This documentation is also available at
[Authenticate Vercel CLI from CI/CD with OIDC](https://vercel.com/docs/cli/oidc).

## Usage

In order to use this action, you need to

1. create a Vercel CLI OIDC policy on your team for the GitHub Workflow(s) you
   want to authenticate
2. add a `VERCEL_ORG_ID` repository variable to your GitHub repository
3. add this action to your GitHub Workflow(s), before calling the Vercel CLI

### 1. Create a Vercel CLI OIDC policy

On vercel.com, go to your team's Settings → Build and Deployment →
[OIDC Policies](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings%2Fbuild-and-deployment%23oidc-cli-policies&title=OIDC+Policies),
and click "Add" next to "Vercel CLI Policies". You can also
[open the add-policy form directly](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fsettings%2Fbuild-and-deployment%3FaddOidcPolicy%3Dvercel-cli&title=Add+a+Vercel+CLI+OIDC+Policy).

Fill out the form, providing a policy name, choosing a GitHub account and
repository. You can optionally restrict to a workflow or branch, and customize
the audience. Then choose the projects and the Vercel CLI commands the policy
allows.

Or, from a machine where you're signed in to the Vercel CLI, create the policy
with [`vercel oidc-policies create`](https://vercel.com/docs/cli/oidc-policies#create).
For example, to let workflows in the `acme/web` repository deploy the `web`
project:

```bash
vercel oidc-policies create --name deploy-web \
  --issuer https://token.actions.githubusercontent.com \
  --claim aud=https://github.com/acme --claim repository=acme/web \
  --command deploy \
  --project web
```

The `aud` claim is the audience of the GitHub OIDC token. By default, it's the
URL of the repository owner, such as `https://github.com/acme`. If you set the
[`audience`](#audience) input, use that value instead.

### 2. Add a `VERCEL_ORG_ID` repository variable

Create a repository variable called `VERCEL_ORG_ID` set to your canonical team
ID (looks like `team_…`), which can be found on your team's General settings
page on vercel.com. A team slug will not work here — the Vercel CLI requires the
ID. With the [GitHub CLI](https://cli.github.com/):

```bash
gh variable set VERCEL_ORG_ID --body "team_your-team-id"
```

Or add it through the GitHub UI under Settings → Secrets and variables → Actions,
on the
[Variables tab](https://docs.github.com/en/actions/learn-github-actions/variables#creating-configuration-variables-for-a-repository).

> Using a repository variable rather than a secret keeps GitHub Actions from
> censoring your team ID in log output.

### 3. Add this action to your GitHub Workflow(s)

First, make sure your workflow has the `id-token: write` permission:

```yaml
permissions:
  contents: read
  id-token: write
```

Then, call the action before invoking the Vercel CLI:

```yaml
- uses: vercel/authenticate-cli-action@v1.0.0
  with:
    team: ${{ vars.VERCEL_ORG_ID }}

- run: vercel pull --yes
```

You can tell it's working if the action succeeds and a subsequent Vercel CLI
command runs without prompting you to log in.

> If more than one of your team's OIDC policies could match this workflow, you
> will receive an error. Pass the policy ID with the `policy` input to
> disambiguate. Run `vercel oidc-policies list --app vercel-cli` to find your
> policies' IDs.

## Inputs

### `team`

**Required.** The canonical Vercel team ID (looks like `team_…`) you want to
authenticate against, found on your team's General settings page. It is exported
as `VERCEL_ORG_ID`, which the Vercel CLI requires to be a team ID — a slug will
not work, and the action fails fast if you pass one.

### `audience`

**Optional.** A custom audience to include in your GitHub OIDC token's `aud`
claim. This must match your Vercel team's Vercel CLI OIDC policy.

### `policy`

**Optional.** The ID of the Vercel CLI OIDC policy to use. Set this when more
than one of your team's policies could match the GitHub OIDC token, so that the
token exchange can pick the intended policy unambiguously.

## How it works

1. You create a Vercel CLI OIDC policy on your team, which recognizes GitHub
   OIDC tokens belonging to your GitHub Workflow(s)
2. Then, this action generates a GitHub OIDC token, exchanges it for a
   short-lived Vercel CLI access token
3. Finally, this action sets the `VERCEL_ORG_ID` and `VERCEL_TOKEN` environment
   variables, so that subsequent calls to the Vercel CLI are authenticated

## License

[MIT](https://github.com/vercel/authenticate-cli-action/blob/main/LICENSE)
