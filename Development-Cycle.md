# A typical development cycle
1. Develop new feature on branch. When pushed, this triggers a build at TeamCity without release. Perfect to check if the code _just works on my machine_
2. Merging feature to master will trigger a beta build and release, for more info see [Nuget.org/digipost-api-client-dotnet](https://www.nuget.org/packages/digipost-api-client/) for versions released.
3. If the new version breaks existing API, documentation must be updated, and can be found in the `docs` folder of the project. Do not edit the documentation directly from here if it involves changing code. This must first be done in the [documentation-regression-tests project](https://github.com/digipost/digipost-api-client-dokumentasjon-regresjonstester-dotnet) and copied to the docs. This may seem redundant, but _errare humanum est_.
4. Trigger release build in TeamCity.
5. Create release note for the release!


