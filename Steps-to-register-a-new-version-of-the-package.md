* Open PR: master <- develop 
* Update changelog with changes and version
* Change version # manually in Project.toml! Compat section of Project.toml → if you add a new dependency, Julia Pkg manager won’t manually update [compat] section. Need to manually update this with packages and version!
  - Will get a response from registrator bot 
* Once merged into master, come to landing page → go to last merge commit → comment at bottom: @JuliaRegistrator register. 
* Go to Releases → draft new release → create new tag → title and summary
  - Summary can be from the Changelog; title can be same as PR title
  - Tag = version #
  - This creates a GitHub tag; doesn’t affect Julia pkg version (the @JuliaRegistrator register command does this)
* To ensure the API is using the most up-to-date Julia package version, first make a new branch, then go to REopt_API, Julia terminal:
  - julia> cd("julia_src")
  - (@v1.7) pkg> activate .
  - (julia_src) pkg> update REopt
  - Make sure this update doesn't break tests, then add a PR for merging into develop and eventually master



