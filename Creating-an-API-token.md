# API tokens - GitHub Course Assignment

## Notes
All commits automatically made by GitHub Course Assignment will be under the guise of the user who created the API token. For security reasons it's recommended that each administrator generates their own API token. If this is not a concern, a shared API token can be used to keep commits consistent with the organisation name.

## Generating an API token
1. Navigate to [Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Generate a new API token by selecting "Generate new API token" located at the top right.
3. Assign a name to identify this API token, e.g. GitHubCourseAssignment
4. Select the following permissions:
```
repo
    repo:status
    repo_deployment
    public_repo
    repo:invite

admin:org
    read:org
```

5. Select "Create Token" and write this down, you will need it later.