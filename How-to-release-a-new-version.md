1. Publish
    1. Write release notes and assign github tag
    2. Increase version number (make sure you do it from the `addon/` folder)
    
        ```bash
        $ cd addon && npm version minor
        ```

    3. Push code to github and push tags
     
        ```bash
        $ git push origin master --follow-tags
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

        If we are publishing an _alpha_ or _beta_ version, we have to set the appropriate tag on publish

        ```
        $ npm publish --tag beta
        ```

2. Update the documentation site
    1. Checkout the `gh-pages` branch and pull the latest from GitHub
    2. Checkout `master`
    3. Make sure you do the next steps from the `docs/` folder
       ```bash
       $ cd docs/
       ```
    3. Generate the documentation using `npm run build`
    4. If you're releasing a minor or major version (but not a patch version) you have to update `_data/navs.yml` with the navigation for the new version at the top of the file. (This populates the sidebar nav for that version, includes the version in the version switcher dropdown, and redirects the homepage to the new version's docs.)
    5. Commit the changes to the `gh-pages` branch
    6. Push the `gh-pages` branch to GitHub, which publishes the new documentation.
7. Send a tweet
8. Add a comment on Ember's Discord (#addon-announcements)
9. Add a comment to each released PR from people that are not maintainers