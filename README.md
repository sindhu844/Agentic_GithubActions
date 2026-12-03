Agentic AI Development for Pipeline 

# 1. Project Overview 

This Proof of Concept demonstrates how Agentic AI can be integrated into a GitHub Actions CI pipeline to automatically investigate application build failures and generate a detailed troubleshooting report. 

In a traditional CI pipeline, when an application build fails, a developer or DevOps engineer must manually inspect the pipeline logs, identify the error, investigate the possible root cause, and determine the appropriate corrective action. 

This POC introduces an AI-powered failure analysis mechanism. When the CI pipeline encounters a failure, a Python-based AI agent is triggered. The agent collects the failure logs and sends the relevant information to Google's Gemini model for analysis. 

The agent can also request additional project configuration information through a restricted Python inspection tool. 

Finally, the AI generates a Markdown report containing the failure details, likely root cause, recommended solution, and verification steps. The report is uploaded as a GitHub Actions artifact. 

# 2. Project Objectives 

The primary objectives are: 

Integrate Agentic AI capabilities into an existing GitHub Actions CI pipeline. 

Automatically detect CI failures and initiate AI-based investigation. 

Capture application installation and build logs for analysis. 

Integrate the Google Gemini API with a Python script. 

Enable the AI agent to inspect selected project configuration files through a controlled tool. 

Generate a structured failure analysis report. 

Publish the generated report as a downloadable GitHub Actions artifact. 

Reduce manual effort involved in initial CI failure investigation. 

# 3. Technology Stack 

React, GitHub Actions, Python 3.12 , Google Gemini API , Google GenAI Python SDK 

# 4. High-Level Architecture 

The solution follows an event-driven workflow. 

A developer pushes code to the GitHub repository. 

GitHub Actions automatically triggers the CI workflow. 

The workflow checks out the source code and configures Node.js. 

Dependencies are installed and the React application is built. 

If a CI step fails, the failure logs are captured. 

The Python-based AI agent is triggered. 

The agent reads the CI logs and connects to the Gemini API. 

Gemini analyses the error and can request additional information using the Python file-inspection tool. 

The agent generates an AI analysis report. 

GitHub Actions uploads the report as an artifact. 

Architecture Flow 

Developer Push → GitHub Repository → GitHub Actions CI → React Build 

If CI succeeds: 

The pipeline completes successfully without invoking the AI analysis steps. 

If CI fails: 

CI Failure → Log Collection → Python AI Agent → Gemini API Analysis → Optional File Inspection → Report Generation → Artifact Upload 

# 5. Project Implementation 

# 5.1 React Application and CI Pipeline 

A sample React application was created and pushed to GitHub. 

A GitHub Actions workflow was configured to execute the following operations: 

Checkout the source code. 

Set up Node.js version 22. 

Install project dependencies using npm ci. 

Build the React application using npm run build. 

# 5.2 CI Log Collection 

The installation and build steps were configured to capture their command output in a file named ci.log. 

Example: 

- name: Build React application 
  run: | 
    set -o pipefail 
    npm run build 2>&1 | tee -a ci.log 
  shell: bash 

Explanation: 

npm run build: Executes the React application build. 

2>&1: Redirects standard error to standard output. 

tee -a ci.log: Displays the output in GitHub Actions and appends it to the log file. 

set -o pipefail: Ensures that a failure in the npm command is not hidden by the logging pipeline. 

The captured log file provides the AI agent with the information required to investigate the failure. 

# 5.3 Gemini API Integration 

A Gemini API key was generated and stored securely in the GitHub repository under: 

Settings → Secrets and variables → Actions 

Secret name: 

GEMINI_API_KEY 

The workflow passes this secret to the Python agent through an environment variable. 

env: 
  GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }} 

The Python script accesses the key using: 

client = genai.Client( 
    api_key=os.environ["GEMINI_API_KEY"] 
) 

This approach avoids hardcoding the API key in the source code or workflow file. 

# 5.4 Python AI Agent 

A Python script named agent.py was created inside the scripts directory. 

Its main responsibilities are: 

Establish a connection with the Gemini API. 

Read the captured CI logs. 

Prepare the failure information for AI analysis. 

Provide Gemini with a tool to inspect selected project files. 

Receive the AI-generated analysis. 

Save the final output as agent-report.md. 

The Python agent uses the Google GenAI SDK. 

# 5.5 Agent Tool Calling and Project Inspection 

One important capability demonstrated in this POC is tool calling. 

Instead of providing only the CI logs, the agent gives Gemini access to a Python function called: 

inspect_project_file() 

This function allows Gemini to request additional project configuration information when needed. 

The allowed files are restricted to: 

package.json 

package-lock.json 

Dockerfile 

The function checks whether the requested file is allowed and exists before reading it. 

This enables the following interaction: 

Gemini analyses the CI logs. 

Gemini determines whether additional project information is needed. 

Gemini requests the Python inspection tool. 

Python executes the permitted file-reading operation. 

The requested information is returned to Gemini. 

Gemini continues its investigation and prepares its findings. 

The Python SDK's automatic function-calling capability handles the tool interaction through the Gemini chat session. 

This tool-based interaction is the key Agentic AI element demonstrated in this POC. 

# 5.6 AI Failure Analysis Report 

After Gemini completes its analysis, the Python script saves the response into: 

agent-report.md 

The report includes: 

Failed stage. 

Actual error. 

Likely root cause. 

Supporting evidence from the logs. 

Recommended fix. 

Verification steps. 

This provides developers and DevOps engineers with an initial troubleshooting guide without requiring them to manually analyse the entire CI log. 

# 6. GitHub Actions Workflow Behaviour 

The workflow uses GitHub Actions conditional execution. 

The AI-related steps are configured with: 

if: ${{ failure() }} 

This ensures that the AI analysis steps are attempted when an earlier step in the job fails. 

The artifact upload step uses: 

The artifact contains: 

ci.log 

agent-report.md (when successfully generated) 

The artifact can be downloaded from the corresponding GitHub Actions workflow run. 

# 7. End-to-End Execution Scenarios 

Scenario 1: Successful CI Build 

Developer pushes code to GitHub. 

GitHub Actions starts the workflow. 

Dependencies are installed successfully. 

React application builds successfully. 

AI failure analysis steps are skipped. 

Artifact upload is attempted. 

Expected result: The CI pipeline completes successfully without invoking Gemini. 

Scenario 2: Failed CI Build 

Developer pushes code to GitHub. 

GitHub Actions starts the workflow. 

Dependency installation or React build encounters an error. 

Failure logs are captured in ci.log. 

Python and the Gemini SDK are installed. 

The Python AI agent executes. 

Gemini analyses the failure. 

Gemini can request project file inspection if required. 

The AI report is generated. 

The report is uploaded as a GitHub Actions artifact. 

Expected result: The CI job is marked as failed, but the AI analysis steps run and provide a troubleshooting report when the API call succeeds. 

# 8. POC Validation and Results 

The POC was implemented, pushed to GitHub, and executed through GitHub Actions. 

![React Application Output](screenshots/AIanalysis_ss.png)
![React Application Output](screenshots/report_md_ss.png)


Outcome: The POC successfully generated an AI-based CI failure analysis report containing the identified error, suggested corrective action, and verification steps. 

9. Security Considerations 

The following security practices were incorporated: 

Gemini API credentials are stored in GitHub Repository Secrets. 

API keys are accessed through environment variables. 

Credentials are not hardcoded in the Python script. 

Project file inspection is restricted to an allowlist. 

The agent has read-only project inspection capabilities. 

The agent is instructed to treat logs and file contents as untrusted data. 

The agent is not authorized to execute arbitrary commands or modify application code. 

Additional production considerations: 

Avoid including passwords, tokens, or other sensitive information in CI logs. 

Review what application and configuration data is sent to the external AI service. 

Use appropriate API access controls and monitor API usage. 

Consider masking sensitive log values before sending logs for analysis. 

Ensure that repository secrets are not exposed to untrusted pull-request workflows, particularly workflows triggered by forks. 

10. Current Scope and Limitations 

This is a Proof of Concept, not a production-ready autonomous remediation system. 

Current capabilities: 

CI failure detection. 

Log collection. 

AI-powered error analysis. 

Restricted project file inspection. 

Automated report generation. 

Artifact publication. 

Current limitations: 

The agent provides recommendations but does not automatically fix application code. 

The agent analyses only the captured logs and the permitted project files. 

AI analysis depends on Gemini API availability, model access, network connectivity, and API quota. 

The quality of the report depends on the available logs and project context. 

The current workflow captures installation and build command output; failures in other steps may require additional logging configuration. 

11. Future Enhancements 

The following improvements can be considered in future iterations: 

Expanded log collection: Capture logs from additional CI stages, such as testing, linting, and security scanning. 

More project context: Allow controlled inspection of additional configuration files. 

Test failure analysis: Extend the agent to investigate unit-test and integration-test failures. 

AI report improvements: Include error classification, severity, and confidence levels. 

Notification integration: Send the AI-generated report to a team communication platform. 

Human-approved remediation: Allow the agent to prepare a proposed code fix or pull request for human review. 

Monitoring and observability: Track analysis execution, API failures, and report-generation success. 

Production security: Add stronger file-access restrictions, data masking, and API usage controls. 

12. Conclusion 

This POC demonstrates how Agentic AI can enhance traditional CI/CD workflows by introducing automated investigation and contextual failure analysis. 

By integrating GitHub Actions, Python, and the Google Gemini API, the solution can automatically analyse CI failures, inspect selected project configuration files through a controlled tool, and generate a structured troubleshooting report. 

The implementation demonstrates the practical application of AI-assisted DevOps automation and provides a foundation for further exploration of agent-based CI/CD workflows. 

Key takeaway: Instead of requiring engineers to manually investigate every CI failure from the beginning, the pipeline can automatically generate an initial AI-assisted analysis with evidence, recommendations, and verification steps. 

 

Project Status: POC Completed and pushed to GitHub. 

Deliverable: AI-generated CI failure analysis report (agent-report.md), available as a GitHub Actions artifact. 

 