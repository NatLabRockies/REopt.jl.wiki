# Steps for REopt.jl
* Branch off of REopt.jl develop to make a feature_branch and add features/changes
* Open PR: develop <- [feature_branch]
  - Have at least one reviewer approve the PR. Delete the feature_branch once it's been merged into develop
* Open PR: master <- develop. Put the new version # (following [Semantic Versioning rules](https://semver.org)) in the name of the PR. In the description, link to the relevant (and now closed) PR(s) of develop <- [feature branch].
  - Update the develop branch `CHANGELOG.md` with changes. Use new REopt version # as the header.
  - Important! Change the REopt version # manually in `Project.toml` 
  - If you've added a new dependency, the Julia Pkg manager won’t manually update the [compat] section of `Project.toml` (you will see the new dependency under [deps] but not [compat]). You must manually update [compat] with packages and version #(s). [See guidance here](https://pkgdocs.julialang.org/dev/compatibility/#Compatibility). 
* Once merged into master, go to repo landing page → go to last merge commit → comment at bottom: @JuliaRegistrator register. 
* Go to [Releases](https://github.com/NREL/REopt.jl/releases) → Draft new release 
  - Tag = version #  
  - Target = master
  - Summary can be from the Changelog (or can use "Generate release notes" functionality); title can be same as PR title
  - This creates a GitHub tag; doesn’t affect Julia pkg version (the @JuliaRegistrator register command does this)
* Important Note: The [REopt_API](https://github.com/NREL/REopt_API) calls a specified version of this REopt.jl package ([see here](https://github.com/NREL/REopt_API/blob/589e9f40e5eee74efe7f9c52d867069034826aef/julia_src/Manifest.toml#L693)), typically the officially-registered version. If you change or add inputs or outputs to REopt.jl, you'll need to update/add the linkages between the REopt_API and REopt.jl before updating the REopt.jl version used by the API. (See steps below)

# Steps for REopt_API
* Branch off of REopt_API develop to make a feature_branch. Add or modify any inputs or outputs to align with the newly registered version of REopt.jl (see steps above). Create a draft PR for develop <- [feature_branch] (so that you can use GitHub's Actions to run tests). 
* To ensure that new changes don't break any tests, go to REopt_API, open a Julia terminal and do:
  - `julia> cd("julia_src")`
  - `(@v1.7) pkg> activate .`
  - `(julia_src) pkg> update REopt` <-- this will update the version called by the API to the officially registered version. If your changes to REopt.jl are not yet registered, you can temporarily run: `(julia_src) pkg> add REopt#branchname` for testing, but ensure you "`update REopt`" prior to merging into develop.
  - If any inputs or outputs are modified, make sure to make database migrations (`python manage.py makemigrations`, `python manage.py migrate`). 
  - Make sure updates doesn't break tests by pushing a commit to your Pull Request or running the `job.test.test_job_endpoint` file.
  - If all tests pass and PR is approved, merge develop <- [feature_branch] and deploy the develop branch to the development server to make sure it doesn't break deployment and for UI testing.
* Create a PR for master <- develop
  - Update CHANGELOG with changes, make the header the new REopt_API version (this is distinct from the REopt.jl version)
* Once merged, publish a new [release](https://github.com/NREL/REopt_API/releases) of the API with a description of the changes