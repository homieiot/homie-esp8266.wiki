Overview of tasks to be done to clean up the project and improve versioning/releasing:

# Current Branches

| Branch       | Description                       | What to do                              |
|--------------|-----------------------------------|-----------------------------------------|
| `master`     | Master branch                     |                                         |
| `gh-pages`   | Branch of website                 | updated automatically by build process  |
| `develop`    | Development branch of version 2.x | **should be default dev branch**        |
| `develop-v3` | Development branch of version 3.x |                                         |
| `v2.1`       | version 2.1                       |                                         |
| `v2.2`       | version 2.2                       |                                         |
| `fix-docs`   | Branch of @marvinroger            | TODO: could this be merged to `develop`?  |
| `circleci`   | Branch of @marvinroger            | TODO: shall we delete or merge?         |


# Strategies

* Merge `develop`, `V2.1`, and any relevant PRs into a `V2.2` branch
* Move `develop-V3` to `develop` and rebase it over `V3.0`