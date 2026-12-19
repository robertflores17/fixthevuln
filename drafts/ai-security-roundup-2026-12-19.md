## Framework Advisories

Security advisories for AI serving and agent frameworks, each sourced from the project's own GitHub Security Advisory.

- **langchain-ai/langgraph: [GHSA-p437-qqcj-92cc](https://github.com/langchain-ai/langgraph/security/advisories/GHSA-p437-qqcj-92cc):** `JsonPlusSerializer` in `langgraph-checkpoint` applied the `allowed_json_modules` allowlist to newer JSON constructors but not to legacy ones, so a crafted checkpoint payload using a legacy constructor could build a class the allowlist was meant to block. The serializer constructs the object without invoking it, and the advisory states code execution was not demonstrated. CVSS v4.0 2.1 (Low), CWE-502/CWE-693, no CVE assigned; affects `langgraph-checkpoint` >= 4.0.1, <= 4.4.0, fixed in 4.4.1.
