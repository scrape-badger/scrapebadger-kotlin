
# GitHubRepositoryResponse

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **repository** | [**GitHubRepositoryIdentity**](GitHubRepositoryIdentity.md) |  |  |
| **latestCommit** | [**GitHubLatestCommit**](GitHubLatestCommit.md) |  |  [optional] |
| **readme** | [**GitHubRepositoryReadme**](GitHubRepositoryReadme.md) |  |  [optional] |
| **files** | [**kotlin.collections.List&lt;GitHubRepositoryFile&gt;**](GitHubRepositoryFile.md) |  |  [optional] |
| **languages** | [**kotlin.collections.List&lt;GitHubRepositoryLanguage&gt;**](GitHubRepositoryLanguage.md) |  |  [optional] |
| **latestRelease** | [**GitHubRepositoryRelease**](GitHubRepositoryRelease.md) |  |  [optional] |
| **contributors** | [**kotlin.collections.List&lt;GitHubRepositoryAccount&gt;**](GitHubRepositoryAccount.md) |  |  [optional] |
| **contributorsTruncated** | **kotlin.Boolean** |  |  [optional] |
| **dependents** | [**kotlin.collections.List&lt;GitHubRepositoryAccount&gt;**](GitHubRepositoryAccount.md) | Dependent owner account preview; not a repository or dependency tree. |  [optional] |
| **dependentsTruncated** | **kotlin.Boolean** |  |  [optional] |
| **funding** | [**GitHubRepositoryFunding**](GitHubRepositoryFunding.md) |  |  [optional] |
| **communityFiles** | [**kotlin.collections.List&lt;GitHubCommunityFile&gt;**](GitHubCommunityFile.md) |  |  [optional] |
| **metadataAvailable** | **kotlin.Boolean** | Whether supplemental public REST metadata was available. |  [optional] |



