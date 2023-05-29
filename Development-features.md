Documentation of **Development** features (as intended) of The Nextdoor Nature Hub.

* The code is stored in a shared version control system (currently github)
* There is documentation about how to work with this codebase, including how to:
  * spin up dev server
  * use tooling for formatting, linting & testing
  * implement styles and layout using a component based system (`elm-css`)
  * build a release bundle with css, js and static assets
* There are automated tests (currently they do not run on release)
* When a Pull Request is generated, the site is deployed to a preview url
* When a Pull Request is merged to `main`, the site is deployed to [current production url](https://team-wilder-proto.pages.dev/)
* There are templates for using to create `bug`, `feature`, and `task` issues
* There is a template for using to create a pull request
* Non-elm files are linted automatically by prettier with a pre-commit hook
* There are tests to assert markdown is being parsed correctly
* Only one canonical `<h1>` per page
* `/guides` is a resource with index and nested show routes
* "resources" renamed to "guides" in page copy
* `/stories/:slug` URL is used for reading stories
* "case studies" are now "stories" in page copy