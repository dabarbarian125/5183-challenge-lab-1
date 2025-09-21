# Challenge Lab 1 — Storage Security & VNets

- **No immutability** in this challenge (unlike Lab 1).
- **Region fallback:** East US 2 → Central US → East US → West Europe → North Europe.
- **Cost guardrails:** Standard LRS only.
- **Cleanup required:** Delete the RG when finished and **commit your exported ARM JSON** to GitHub.

Students will:
1. Deploy this ARM to create the baseline RG + Storage Account (public blob access disabled).
2. In Portal: enable **Versioning + Soft delete**, create **logs-<initials>** container, add a lifecycle rule for **`logs/<initials>/` → Cool after 30 days**.
3. Create **container-level SAS (Read+List)**, validate anonymous fail vs SAS success with **Cloud Shell + AzCopy**.
4. Export final ARM/parameters from the Portal and **commit JSON to your repo**.

