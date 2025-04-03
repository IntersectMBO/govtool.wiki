# Overview
GovTool consists of pillars that are exported as react packages to npm.
Versioning of these packages is automated using the GitHub action.
This wiki page instructs how to bump the package and push to the main GovTool codebase.

# Step by step
1. To bump the package go to the github actions page and search for the [Update @intersect.mbo Package](https://github.com/IntersectMBO/govtool/actions/workflows/update-intersect-package.yml) github action.
2. Then click on the `Run workflow` button.
![run workflow](https://github.com/user-attachments/assets/c044a4a8-ab6e-4852-b2d9-986446b88cd8)
3. It should open the option to select the package and bump the version of that
![Zrzut ekranu z 2025-04-03 11-49-15](https://github.com/user-attachments/assets/cf9aabc3-5657-4992-be00-47556296410a)
4. The branch in most of the cases should stay as `develop`.
5. Select the package you want to update on the second option.
6. Provide new version of the package that you want to install.
7. Run workflow.
8. Once the workflow succeeds, a new pull request should be opened to develop with the updated package version:
![Zrzut ekranu z 2025-04-03 11-53-02](https://github.com/user-attachments/assets/ee66ceec-c9a5-4d8a-920c-68dfe60b5e16)
9. Approve and merge dependency to `develop`.

:tada: Updated package is now on the develop, to update it through the branches, follow the [Development process](https://github.com/IntersectMBO/govtool/blob/develop/CONTRIBUTING.md#development-processes) guide.