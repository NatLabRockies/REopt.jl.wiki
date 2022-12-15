* Branch off of develop to make a feature_branch and add features/changes
* Open PR: develop <- [feature_branch]
* Have at least one reviewer approve the PR
* Delete the feature_branch once it's been merged into develop
* Open PR: master <- develop - put the new version # in the name of the PR. In the description, link to the relevant (and now closed) PR(s) of develop <- [feature branch].
* Update changelog with changes and new version #
* Change version # manually in Project.toml! Compat section of Project.toml → if you add a new dependency, Julia Pkg manager won’t manually update [compat] section. Need to manually update this with packages and version!
  - Will get a response from registrator bot 
* Once merged into master, come to landing page → go to last merge commit → comment at bottom: @JuliaRegistrator register. 
* Go to Releases → draft new release → create new tag → title and summary
  - Summary can be from the Changelog; title can be same as PR title
  - Tag = version #
  - This creates a GitHub tag; doesn’t affect Julia pkg version (the @JuliaRegistrator register command does this)
* If you changed or added inputs or outputs which affect the REopt API, you'll need to update/add the linkages between the API and REopt.jl by creating a new branch of the API and integrating these changes (also see the step below)
* If you just made changes that do not include updates/additions to the inputs or outputs, but you want the API to use the most up-to-date Julia package version, first make a new branch, then go to REopt_API, Julia terminal:
  - julia> cd("julia_src")
  - (@v1.7) pkg> activate .
  - (julia_src) pkg> update REopt
  - Make sure this update doesn't break tests, then add a PR for merging into develop.
  - Deploy the develop branch to the development server to make sure it doesn't break deployment and for UI testing
  - Then create a PR for merging into master




