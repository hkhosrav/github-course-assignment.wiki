# Wiki Home - GitHub Course Assignment

## Prerequisites
1. A GitHub organisation account.
2. [An API token](../Creating-an-API-token) (either from the organisation account or one with read/write permissions to the organisation).
3. Install the required libraries listed in `requirements.txt`



## Notes
### Execution
All administration methods are contained within the `GitHubLink` class. To reduce the amount of API calls to GitHub the package needs to only be initialised once as shown below. This is handled in the Jupyter Notebooks.

``` python
from ghca.gitlink import GitHubLink
ghl = GitHubLink('config/TEST000_2018_S1.json')
```
Note that only one instance of the `GitHubLink` should be used to modify objects as objects can become desynchronised.
