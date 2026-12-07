# Fabric data agent - Demo

The feature previously called **AI skill** is now **Fabric data agent**. A data
agent lets users ask natural-language questions about selected Fabric data.
It is generally available, but integrations and individual capabilities can
have different availability and prerequisites. Review generated queries and
answers; accuracy is not guaranteed.

## Prerequisites

- A paid Fabric F2 or higher capacity, or Power BI Premium per capacity P1 or
  higher with Fabric enabled, according to the current
  [data agent documentation](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent).
- Configure the applicable [AI tenant and cross-geo settings](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-tenant-settings)
  after reviewing your organization's data residency requirements.
- A supported source containing data, such as a lakehouse, warehouse, semantic
  model, KQL database, mirrored database, or ontology, with appropriate access.

## Try it

1. Follow [Microsoft's current creation guide](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)
   to create the agent in an eligible workspace and select supported data.
2. Provide clear business instructions and representative examples. Review
   permissions on both the agent and its underlying data sources.
3. Test representative questions using non-sensitive sample data, checking
   generated queries, answers, and access boundaries before sharing.
4. Publish and share only after identifying an owner, support process, and
   appropriate governance controls.

Screens and integration availability can change; consult Microsoft Learn for
current limitations and costs.
