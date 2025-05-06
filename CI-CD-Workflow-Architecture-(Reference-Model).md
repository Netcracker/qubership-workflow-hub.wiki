
This page outlines a conceptual model of a CI/CD workflow. It serves as a reference for designing structured, modular GitHub Actions pipelines.

## 🚀 **Workflow Overview**
The diagram is a **reference model** — not a concrete implementation, but a visual guide showing how workflows *can* be structured using job dependencies, output passing, and logical segmentation.

“Stages” like `Prepare`, `Build`, and `Integration` are **nominal**: they group jobs by purpose, not by any formal CI/CD engine concept. They help understand intent and flow, not control execution.

## 🔑 Key Elements
- **Jobs:** Independent or dependent tasks (e.g., Job A → Job B/C → Job D → Job E)
- **Dependencies:** Defined using `needs:` to enforce order
- **Outputs:** Passed between jobs via `outputs`
- **Reusable workflows:** Included via `uses: org/repo/.github/workflows/...`

## ⭐ **Workflow Schema**
<a href="images/cicd_architecture.png">
  <img src="images/cicd_architecture.png" alt="CI/CD Workflow schema" style="max-width: 900px; width: 100%;" />
</a>

## 🔗 Useful Links, Info & Patterns
Here are some commonly used elements you can include in your workflows:

- <a href="https://github.com/Netcracker/qubership-workflow-hub/tree/main/docs" target="_blank">Qubership Actions Hub</a> – Qubership Actions Hub.
- <a href="https://github.com/Netcracker/.github/tree/main/workflow-templates" target="_blank">Qubership Templates Hub</a> – Qubership Templates Hub.
- <a href="https://docs.github.com/en/actions/using-workflows/reusing-workflows" target="_blank">Reusable workflows</a> – Reuse logic between multiple workflows.
- <a href="https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/using-jobs-in-a-workflow" target="_blank">Jobs into workflows</a> – Use workflows to run multiple jobs.
- <a href="https://docs.github.com/en/actions/learn-github-actions/contexts#needs-context" target="_blank">Needs -workflow context</a> – Use outputs from previous jobs.
- <a href="https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions" target="_blank">GitHub Actions syntax</a> – Full syntax reference for workflows.

## ✅ Conclusion
This workflow model helps teams create scalable, clear pipelines in GitHub Actions. It promotes separation of concerns and supports output reuse, better debugging, and logical job grouping.
Using jobs in a workflow
