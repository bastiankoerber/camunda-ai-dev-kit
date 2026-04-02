---
name: new-process
description: Generate a deployable Camunda 8 BPMN process file. Use when creating or modifying BPMN workflows.
argument-hint: "[process description]"
---

Generate a deployable Camunda 8 BPMN file. Find and read `camunda-dev-guide.md` for Zeebe-specific patterns. For agentic processes with AI agents and ad-hoc sub-processes, use `/new-agent` instead.

If the process uses non-REST connectors (Slack, Kafka, SendGrid, etc.), look up their **element template JSON** from `https://github.com/camunda/connectors/tree/main/connectors/` to get the exact input target names, required fields, and conditional properties. Fall back to Camunda Docs MCP or https://docs.camunda.io/docs/components/connectors/out-of-the-box-connectors/

## Element Templates — IMPORTANT

Do NOT manually add `zeebe:modelerTemplate` attributes or `elementTemplateId`/`elementTemplateVersion` task headers in generated BPMN XML. These cause "Template Not found" errors in Web Modeler.

Instead:
- Generate BPMN with correct `zeebe:taskDefinition`, `zeebe:ioMapping`, and `zeebe:taskHeaders` matching the template's property bindings
- Use the official element template JSON to determine correct input target names (they differ per connector — some use flat names, others use `data.*` or `authentication.*` prefixes)
- After uploading to Web Modeler, the user applies the connector template from the Modeler UI

$ARGUMENTS

Save to resources/. Deploy with c8ctl. If deployment fails, fix based on the error and retry.
