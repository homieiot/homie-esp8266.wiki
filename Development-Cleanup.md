Overview of tasks to be done to clean up the project and improve versioning/releasing:

# Current Branches

| Branch       | Description                            | What to do                                |
|--------------|----------------------------------------|-------------------------------------------|
| `master`     | Master branch                          |                                           |
| `gh-pages`   | Branch of website                      | updated automatically by build process    |
| `develop`    | Development branch of version 2.x      | **should be default dev branch**          |
| `develop-v3` | Development branch of version 3.x      |                                           |
| `v2.1`       | version 2.1                            |                                           |
| `v2.2`       | version 2.2                            |                                           |
| `fix-docs`   | Branch of @timpur & @marvinroger (?)   | TODO: could this be merged to `develop`? **DELETE?!** |
| `circleci`   | Branch of @marvinroger                 | TODO: shall we delete or merge?           |


# Strategies

Strategy to simplify the branches and versions: 

* Merge `develop`, `V2.1`, and any relevant PRs into a `V2.2` branch
* Move `develop-V3` to `develop` and rebase it over `V3.0`

Other proposal:

* For continuing development of V3.0 continue to use `develop-v3`

# Open tasks

* [ ] close discussion about branch/merge strategies
* [ ] assign issues to the corresponding versions
* [ ] move development focus to `V3.0` (only hotfixes on `V2.x`)


# Required Hotfixes

Which issues have to be solved in `V2.x`before focus on `V3.x`?

* https://github.com/homieiot/homie-esp8266/pull/458 
* TBD