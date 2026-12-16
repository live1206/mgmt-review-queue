## Management AutoPR review queues

Checked: 2026-12-16T11:40:38+00:00 · Azure/azure-sdk-for-net

Groups are exclusive; each qualifying PR appears in exactly one section.

### 1. net - pullrequest passed + unresolved review threads (16)

| PR | Package | Review threads |
| --- | --- | --- |
| https://github.com/Azure/azure-sdk-for-net/pull/62453 | Azure.ResourceManager.Migrate | 60 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/62882 | Azure.ResourceManager.DeviceRegistry | 16 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63014 | Azure.ResourceManager.AppService.SreAgent | 8 resolved, 3 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63239 | Azure.ResourceManager.DeviceRegistry.SoftwareUpdate | 13 resolved, 2 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63545 | Azure.ResourceManager.AppService | 20 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63698 | Azure.ResourceManager.EventGrid | 10 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63703 | Azure.ResourceManager.AIGateway | 16 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63843 | Azure.ResourceManager.CarbonOptimization | 12 resolved, 2 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64094 | Azure.ResourceManager.ProviderHub | 11 resolved, 2 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64341 | Azure.ResourceManager.Anyscale | 38 resolved, 2 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64647 | Azure.ResourceManager.DataTransfer | 37 resolved, 2 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64745 | Azure.ResourceManager.PureStorageBlock | 9 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65175 | Azure.ResourceManager.Marketplace.Saas | 18 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65239 | Azure.ResourceManager.GuestConfiguration.Inventory | 12 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65545 | Azure.ResourceManager.ContainerService | 4 resolved, 1 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65701 | Azure.ResourceManager.CognitiveServices | 0 resolved, 1 unresolved |

### 2. net - pullrequest passed + no unresolved review threads (12)

| PR | Package | Review threads |
| --- | --- | --- |
| https://github.com/Azure/azure-sdk-for-net/pull/62296 | Azure.ResourceManager.Quota | 14 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/62758 | Azure.ResourceManager.Elastic | 4 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/62960 | Azure.ResourceManager.FrontDoor | 8 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63025 | Azure.ResourceManager.WorkloadOrchestration | 25 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63581 | Azure.ResourceManager.IotOperations | 7 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63750 | Azure.ResourceManager.Advisor | 15 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64492 | Azure.ResourceManager.ResilienceManagement | 15 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65059 | Azure.ResourceManager.CostManagement.PriceEstimation | 13 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65176 | Azure.ResourceManager.Marketplace.ProfessionalService | 17 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65343 | Azure.ResourceManager.Sql | 14 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65656 | Azure.ResourceManager.NetApp | 22 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65692 | Azure.ResourceManager.Dell.Storage | 3 resolved, 0 unresolved |

### 3. Ready to merge: approved + no unresolved review threads (6)

| PR | Package | Review threads |
| --- | --- | --- |
| https://github.com/Azure/azure-sdk-for-net/pull/62376 | Azure.ResourceManager.Playwright | 1 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/63809 | Azure.ResourceManager.FileShares | 10 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/64491 | Azure.ResourceManager.PaloAltoNetworks.Ngfw | 23 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65042 | Azure.ResourceManager.SecurityCenter | 19 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65107 | Azure.ResourceManager.Enclave | 11 resolved, 0 unresolved |
| https://github.com/Azure/azure-sdk-for-net/pull/65506 | Azure.ResourceManager.ContainerRegistry | 22 resolved, 0 unresolved |

All groups: open, non-draft management AutoPR; the current head's exact `net - pullrequest` check must complete successfully.

Group 1 requires at least one unresolved review thread, even if approved. Group 2 requires no unresolved review threads and a review decision other than APPROVED. Group 3 requires APPROVED and no unresolved review threads. Outdated unresolved threads still count; PRs with no threads qualify for group 2 or 3, depending on approval.

Other CI checks are optional and do not affect any group. A missing, pending, failed, skipped, or neutral required check does not qualify. This is a review queue, not merge approval. Ready to merge means review is complete under these criteria; branch rules, conflicts, and other merge restrictions are not evaluated. GitHub search may lag, and PRs can change after this snapshot.
