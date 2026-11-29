# Contributing

Thanks for helping improve awesome-hacker-news!

## Adding or updating a project

[`src/sources.js`](src/sources.js) is the source of truth for the list and is also
published in the npm package. `README.md` is generated from it, so **don't edit the
README alone**: those changes will be overwritten the next time it is generated.

1. Add or update the project in the appropriate category in `src/sources.js`.
   Follow the format of the existing entries, including the project name, URL,
   and author details where available.
2. With Node.js and npm installed, regenerate the README from the repository root:

   ```sh
   npm run generate-md
   ```

   The generator sorts categories and projects alphabetically.
3. Review the generated `README.md` and include both `src/sources.js` and
   `README.md` in your pull request.

To change the README's introductory text or formatting, edit
[`src/generate-md.js`](src/generate-md.js) and run the same command rather than
editing the generated file directly.

### Browser extensions

We only add browser extensions that are open source, have a substantial user
base, and have positive reviews.

## Publishing to npm

To release, bump the version in `package.json` and merge the change to `main`.
The **Publish to npm** workflow runs the release checks and publishes that exact
version, skipping it if it is already on npm. To publish a pending version or
retry a failed release, open the workflow in GitHub Actions and choose **Run
workflow** on `main`. This uses the version currently on `main`.

### One-time npm setup

Once [`.github/workflows/publish.yml`](.github/workflows/publish.yml) is on the
repository's default branch, an npm package maintainer must add a GitHub Actions
trusted publisher in the `awesome-hacker-news` package settings on npm:

- Organization or user: `phil-r`
- Repository: `awesome-hacker-news`
- Workflow filename: `publish.yml`
- Environment: `npm-publish` (restricted to `main` in the repository's
  GitHub environment settings)
- Allowed actions: enable direct `npm publish`

No npm token or GitHub Actions secret is needed. After saving the trusted
publisher, run the workflow manually on `main` within two days to activate the
connection and publish the pending version.
