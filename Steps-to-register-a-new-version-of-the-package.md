* Branch off of develop to make a feature_branch and add features/changes
* Open PR: develop <- [feature_branch]
* Have at least one reviewer approve the PR
* Delete the feature_branch once it's been merged into develop
* Open PR: master <- develop - put the new version # (following [Semantic Versioning rules](https://semver.org)) in the name of the PR. In the description, link to the relevant (and now closed) PR(s) of develop <- [feature branch].
* Update `CHANGELOG.md` with changes. Use new version # as header.
* Important! Change the REopt version # manually in `Project.toml` 
* If you've added a new dependency, the Julia Pkg manager won’t manually update the [compat] section of `Project.toml` (you will see the new dependency under [deps] but not [compat]). You must manually update [compat] with packages and version #(s). [See guidance here](https://pkgdocs.julialang.org/dev/compatibility/#Compatibility). 
* Once merged into master, go to repo landing page → go to last merge commit → comment at bottom: @JuliaRegistrator register. 
* Go to Releases → draft new release → create new tag → title and summary
  - Summary can be from the Changelog; title can be same as PR title
  - Tag = version #
  - This creates a GitHub tag; doesn’t affect Julia pkg version (the @JuliaRegistrator register command does this)
* Note: If you changed or added inputs or outputs, you'll need to update/add the linkages between the REopt API and REopt.jl by creating a new branch of the API and integrating these changes (also see the step below)
* If you just made changes that do not include updates/additions to the inputs or outputs, but you want the API to use the most up-to-date Julia package version, first make a new branch of REopt_API, then go to REopt_API, Julia terminal:
  - julia> cd("julia_src")
  - (@v1.7) pkg> activate .
  - (julia_src) pkg> update REopt
  - Make sure this update doesn't break tests, then add a PR for develop <- [feature_branch]
  - Once merged, deploy the develop branch to the development server to make sure it doesn't break deployment and for UI testing
  - Then create a PR for merging develop into master




