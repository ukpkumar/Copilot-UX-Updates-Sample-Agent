# Copilot update record contract

This sample maps Microsoft Copilot update examples into a structured change-management record used by the native Copilot UX component. It does not connect to ServiceNow or any other external system.

| Copilot update field | Component field | Purpose |
|---|---|---|
| Source item ID | `sysId` | Stable record identity |
| Roadmap ID | `number` | Human-readable `CHG` number |
| Title | `shortDescription` | Work-queue title |
| Description | `description` | Full change detail |
| Product | `product` | Product filter |
| Source | `source` | Provenance |
| Rollout status | `status` | In development, Rolling out, or Generally available |
| Derived impact | `priority` | P1-P5 display priority |
| Assessment phase | `state` | Assess, Plan, Implement, Monitor, or Closed |
| Owning team | `assignedTo` | Change owner |
| Source modified date | `modifiedOn` | Time-window filtering |
| Source link | `sourceUrl` | Open the authoritative Microsoft source |

The native Copilot component accepts an optional `records` array matching this contract. When no array is passed, the bundled sample records are used so the component can be tested immediately in Copilot Workbench.

Names such as `sysId`, `ServiceNowUpdateRecord`, and `connectorName` are retained from the original UI prototype for source compatibility. They are local schema and display identifiers, not proof of a ServiceNow connector, API, or MCP integration.
