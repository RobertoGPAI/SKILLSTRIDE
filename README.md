---
name: stride-threat-model
description: Performs a systematic STRIDE threat modeling assessment on the current project's codebase and architecture, including LLM-specific vulnerabilities like Prompt Injection. Must be executed before starting a new implementation phase or when reviewing critical system components.
---

# STRIDE Threat Modeling Skill

## Goal
Perform a rigorous security analysis of the workspace architecture, data flows, and LLM boundaries. Produce a deterministic and actionable `threat_model.md` document that includes infrastructure vulnerabilities, prompt injection vectors, risk ratings, and required mitigations.

## Execution Steps

1. **Information Gathering & Boundary Mapping:**
   - Scan configuration files, API endpoints, authentication middlewares, and data storage definitions.
   - Identify Trust Boundaries (where data moves between different privilege levels).
   - Identify LLM Execution Boundaries (where untrusted user input is concatenated with system prompts or passed to tool-calling functions).

2. **STRIDE Evaluation (Infrastructure):**
   Analyze the system against the six STRIDE categories.
   - **Spoofing**: Are caller identities explicitly verified?
   - **Tampering**: Can data in transit or at rest be altered? Are input parameters sanitized?
   - **Repudiation**: Is there an immutable audit trail for state-changing operations?
   - **Information Disclosure**: Is sensitive data exposed in logs or error responses?
   - **Denial of Service**: Are rate limits, timeouts, and resource constraints enforced?
   - **Elevation of Privilege**: Can authorization checks be bypassed?

3. **LLM & Prompt Security Evaluation:**
   Analyze the system for vulnerabilities specific to generative AI:
   - **Direct Prompt Injection**: Can user input override system instructions to execute unauthorized actions or output inappropriate content?
   - **Indirect Prompt Injection**: Can external data sources (e.g., a retrieved webpage or file) manipulate the agent's behavior?
   - **Tool/Function Calling Abuse**: Can an injection payload trick the agent into executing a privileged tool (e.g., deleting files, sending emails) without explicit user authorization?

4. **Risk Assessment & Mitigation:**
   - Assign a Risk Level (High, Medium, Low) to each identified threat.
   - Propose specific, actionable architectural, code-level, or prompt-level mitigations.

## Output Requirements
Generate a file named `threat_model.md` in the workspace root exactly following this template:

# STRIDE & LLM Threat Model Assessment

## 1. System Overview & Boundaries
* Brief description of the analyzed scope.
* Identified Trust Boundaries.
* Identified LLM Execution Boundaries.
* Out-of-scope components/Assumptions.

## 2. Infrastructure Threats (STRIDE)

### [Category: e.g., Spoofing]
* **Threat:** [Description of the vulnerability]
* **Component:** [File/Module affected]
* **Risk Level:** [High/Medium/Low]
* **Mitigation:** [Actionable steps to resolve the issue]

## 3. LLM & Prompt Injection Vectors

* **Threat Vector:** [e.g., Indirect Prompt Injection via URL retrieval]
* **Target Boundary:** [e.g., web_scraper_tool]
* **Exploit Scenario:** [How the payload overrides the system prompt]
* **Risk Level:** [High/Medium/Low]
* **Containment/Mitigation:** [e.g., Input sanitization, human-in-the-loop requirement, privilege reduction for the specific tool]

## 4. Action Plan
* Summary of High-risk items that block deployment.
