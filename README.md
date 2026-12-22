# Azure Blob Storage High Availability & Data Protection

**AZ-104 Portfolio Project #2 | Rollin Francois | December 2026**

## Overview
Designed an Azure StorageV2 environment for website assets using RA-GRS, Microsoft Entra RBAC, blob versioning, and 21-day blob/container soft delete. Tested anonymous HTTPS blob access before switching the container to Private for security.

## Resources
- Resource group: `rg-public-website`
- Storage account: `publicwebsite2027`
- Redundancy: RA-GRS, primary East US, secondary West US; read access enabled
- Containers: `public` (currently **Private**) and `retention-test` (Private, restored after deletion)
- Protection: blob soft delete 21 days; container soft delete 21 days; blob versioning enabled

## Architecture
Subscription → resource group → StorageV2 account → blob container. RA-GRS secondary is Azure-managed, not a second resource-group storage account.

Add the existing `AZ104-Blob-High-Availability.drawio` and a PNG export under `architecture/` before publication.

## Implementation and tests
| Test | Result |
| --- | --- |
| RA-GRS | Configuration verified; no failover test |
| Anonymous HTTPS blob access | Passed before container made Private |
| Microsoft Entra RBAC | Resolved 403 by assigning Storage Blob Data Contributor at container scope |
| Blob overwrite/versioning | Passed; previous versions observed |
| Restore prior blob version | Passed for PNG and text file |
| Container soft delete | Passed: deleted `retention-test`, observed Deleted, restored with 24-byte test file |
| 21-day blob/container soft-delete settings | Verified configured; full expiry not tested |
| Independent blob soft-delete recovery | Not separately tested from versioning |

## Security note
A personal resume was inadvertently uploaded during testing and retained as a previous blob version. To mitigate potential exposure, the public container was changed to Private, disabling anonymous access. On December 22, 2026, the rg-public-website resource group and its storage account were deleted after validation. Azure Portal confirmed that the resource group was no longer listed. Permanent erasure from provider-managed retention systems was not independently verified.

## Lessons learned
- Azure Owner does not inherently grant Microsoft Entra blob data-plane operations.
- Blob versioning and soft delete are distinct recovery mechanisms.
- A dash in the retention column for a previous version does not disprove the configured 21-day soft-delete policy.
- Test recovery with disposable content, then verify the restored file itself.

## Before publishing
- [X] AZ104-Blob-High-Availability.drawio.png (architecture image)
- [X] AZ104-Blob-High-Availability.drawio (editable diagram)
- [X] Resolve retained personal data and document cleanup.
- [X] Record final resource status.

## Resource Cleanup
- Date: December 22, 2026
- Resource group: rg-public-website
- Storage account: publicwebsite2027
- Result: Azure Portal displayed zero resource groups after deletion.

*Evidence: Azure Portal screenshots and hands-on lab observations, December 2026.*
