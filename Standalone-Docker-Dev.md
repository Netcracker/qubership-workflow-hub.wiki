 🐳 **Standalone Docker Dev Workflow**

This GitHub Actions workflow automates the process of building a development Docker image whenever a pull request is opened, synchronized, or reopened. It can also be manually triggered using the `workflow_dispatch` event, where users can input custom tags or perform a dry run.


## 🚀 **Workflow Overview**

The Dev Build workflow is broken into three main jobs:

1. **Load Docker Build Components**
   Loads and validates the Docker build configuration.

2. **Perform Versioning**
   Generates metadata, prepares version tags, and manages versioning logic.

3. **Docker Build**
   Executes the actual Docker build process, using the components and versioning information from the previous jobs.

---



## ⭐ **Workflof schema**
<a href="images/self-contained-docker-dev-build.png">
  <img src="images/self-contained-docker-dev-build.png" alt="Docker Dev Build schema" width="4800"/>
</a>

#### Permissions
This workflow requires specific permissions:
- **contents:** Write access to the repository contents.
- **pull-requests:** Write access to manage pull request statuses.
- **statuses:** Write access to set the status of the workflow.
- **actions:** Write access to trigger actions in the workflow.

