1. Write release notes and assign github tag
2. Increase version number

  ```bash
  $ npm version minor
  ```
3. Push code to github and push tags

  ```bash
  $ git push github master
  $ git push --tags github
  ```

4. Publish release notes in github
5. Publish npm package

  ```bash
  $ npm login
  Username: your_npm_username
  Password:
  Email: (this IS public) your_email@example.com
  $ npm publish
  ```

6. Update the documentation site
  1. Checkout the `gh-pages` branch and pull the latest from GitHub
  2. Checkout `master`
  3. Generate the documentation using `npm run docs`
  4. If you're releasing a minor or major version (but not a patch version):
    1. Update `_data/navs.yml` with the navigation for the new version at the top of the file. (This populates the sidebar nav for that version, includes the version in the version switcher dropdown, and redirects the homepage to the new version's docs.)
    2. Copy the other documentation pages from the previous version's docs (aside from the auto-generated `api` folder) into the new version's docs. These pages should correspond with the pages in `_data/navs.yml`. Make sure the content is still accurate.
  5. Commit the changes to the `gh-pages` branch
  6. Push the `gh-pages` branch to GitHub, which publishes the new documentation.
7. Send a tweet
8. Add a comment on Ember's slack (#announcements)
9. Add a comment to each released PR from people that are not maintainers