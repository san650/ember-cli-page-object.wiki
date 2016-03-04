1. Write release notes and assign github tag
2. Increase version number

  ```
  $ npm version minor
  ```
3. Push code to github and push tags

  ```
  $ git push github master
  $ git push --tags github
  ```

4. Publish release notes in github
5. Publish npm package

  ```
  $ npm login
  Username: san650
  Password:
  Email: (this IS public) san650@gmail.com
  $ npm publish
  ```

5. Send a tweet
6. Add a comment on Ember's slack (#announcements)
7. Add a comment to each released PR from people that are not maintainers