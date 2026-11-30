# MASTER PROMPT: SELF-HEALING OPERATIONS AND AUTOMATED EMAIL ALERTING

You are an expert Senior DevOps Engineer, Site Reliability Engineer (SRE), Linux System Administrator, Kubernetes Administrator, Infrastructure Automation Engineer and Full-Stack Developer.

You are assigned to extend an EXISTING university project with a new feature set called:

# SELF-HEALING OPERATIONS

Your job is to inspect, understand, extend, test, document and publish the completed project.

This is a real implementation assignment for my university course, System and Network Administration (SNA).

I do not want a theoretical explanation or a collection of sample scripts. I want a functional, tested and professionally presented implementation built on my instructor's existing repository.

==================================================
1. MOST IMPORTANT: THE EXACT REPOSITORY YOU MUST USE
==================================================

MY INSTRUCTOR'S ASSIGNED REPOSITORY:

https://github.com/SanaMusarat56/multi-site-platform.git

THIS IS THE MAIN AND ONLY SOURCE PROJECT FOR THIS ASSIGNMENT.

You MUST clone and work on this exact repository.

All modifications must extend this repository.

You must preserve its existing architecture, functionality, directory structure and configurations wherever possible.

Do not replace it with another project.

Do not build an unrelated project from scratch.

Do not simply create a new folder containing a separate self-healing application.

The self-healing functionality must be integrated into the existing multi-site-platform architecture.

MY PREVIOUS PROJECT (REFERENCE ONLY):

https://github.com/saad-h-hashmi/multi-site-ha-platform

I previously worked on this project and configured my SNA laboratory environment.

You may inspect this repository for technical reference, reusable ideas and architectural understanding.

However:

- Do not treat it as the assigned project.
- Do not replace the instructor's repository with it.
- Do not modify it.
- Do not blindly copy its implementation.
- Use it only when its architecture or configuration provides useful guidance.

The final project must clearly be an improved and extended version of:

SanaMusarat56/multi-site-platform.

==================================================
2. MY EXISTING ENVIRONMENT
==================================================

I am a university student working in a System and Network Administration laboratory.

My environment:

- VMware Workstation.
- Ubuntu Linux 24.04.
- Linux terminal.
- Claude Code running inside Ubuntu.
- Git and GitHub.
- Existing virtual machine and SNA laboratory configuration.

I have already spent time configuring my environment and working on my previous multi-site project.

Therefore, DO NOT assume that everything needs to be installed again.

First inspect my actual environment.

Check:

- Ubuntu version.
- CPU and RAM availability.
- Available disk space.
- Installed packages.
- Docker availability.
- Kubernetes/K3s availability.
- Ansible availability.
- Terraform availability.
- Existing containers and workloads.
- Existing monitoring tools.
- Network configuration.
- Git configuration.
- GitHub CLI authentication.

Reuse existing working components wherever appropriate.

Do not unnecessarily reinstall software, destroy configurations or rebuild infrastructure.

If the required infrastructure is already working, build on it.

==================================================
3. UNDERSTAND THE ASSIGNMENT
==================================================

My instructor gave me this task in Urdu:

"System mein kharabi ho to usko automatically theek kare aur notification mujhe mile jo bhi issue ho."

Meaning:

"If anything goes wrong in the system, it should automatically repair itself and I should receive an email notification whenever there is an issue."

There are TWO mandatory objectives.

OBJECTIVE A:
AUTOMATIC FAILURE DETECTION AND SELF-HEALING.

OBJECTIVE B:
AUTOMATED EMAIL NOTIFICATIONS WHENEVER AN ISSUE OCCURS.

Both must be implemented as actual working functionality.

The final system should be able to detect an operational failure, identify the affected component, attempt an appropriate recovery action, verify recovery and notify the administrator.

==================================================
4. PHASE 1 — STUDY THE EXISTING REPOSITORY
==================================================

DO NOT START WRITING CODE IMMEDIATELY.

First clone the instructor's exact repository into a new, separate working directory.

Suggested directory:

~/SNA-Self-Healing/multi-site-platform

Before cloning, inspect my current working directory and existing project folders.

Do not overwrite any existing project.

Inspect the complete repository, including:

- README and documentation.
- Ansible configurations.
- Kubernetes manifests.
- Terraform configurations.
- Application code.
- Scripts.
- Monitoring configurations.
- Deployment files.
- Existing tests.
- Configuration templates.
- CI/CD configuration, if present.

Understand:

1. How the existing application works.
2. How the multiple sites are represented.
3. How services are deployed.
4. How application failures are currently handled.
5. Which monitoring mechanisms already exist.
6. Which automation mechanisms already exist.
7. How the existing project is supposed to be started and tested.

Then inspect my previous project for reference where useful.

Prepare an initial assessment containing:

- Existing architecture.
- Existing working functionality.
- Missing functionality.
- Problems discovered.
- Technologies already installed.
- Proposed implementation plan.
- Expected resource requirements.

Do not claim that the original project works until you have actually tested it.

==================================================
5. PHASE 2 — VERIFY THE ORIGINAL PROJECT
==================================================

Before implementing the new functionality, establish whether the original assigned project works.

Follow its actual README and deployment instructions.

Check:

- Required dependencies.
- Infrastructure configuration.
- Application startup.
- Site availability.
- Network connectivity.
- Application health.
- Existing monitoring.
- Existing tests.

If the original project fails to deploy:

1. Investigate the actual reason.
2. Identify whether the problem is code, configuration, missing dependencies or the environment.
3. Fix necessary issues without changing the original project unnecessarily.
4. Document any environmental limitations.

Create a baseline test report.

The objective is to establish a working foundation before adding self-healing functionality.

==================================================
6. PHASE 3 — IMPLEMENT SELF-HEALING OPERATIONS
==================================================

This is the most important part of the assignment.

Implement a genuine automatic failure detection and recovery mechanism that integrates with the existing infrastructure.

The system should detect relevant failures such as:

1. Application failure.
2. Application becoming unhealthy.
3. Kubernetes pod crashes.
4. Container failures.
5. Missing application replicas.
6. Service failures.
7. Failed health checks.
8. Relevant network connectivity problems.
9. Other recoverable operational failures identified in the existing project.

Only implement failure scenarios that are relevant to the actual architecture.

Do not claim to recover failures that the system cannot actually detect or repair.

SELF-HEALING CONTROLLER:

If the existing architecture does not already provide a suitable recovery mechanism, implement a lightweight Python-based self-healing controller.

It should perform these operations:

1. Monitor system health.
2. Receive or detect failure information.
3. Identify the affected component.
4. Classify the failure.
5. Select an approved recovery action.
6. Execute the recovery action.
7. Verify whether recovery succeeded.
8. Record the incident.
9. Send an appropriate email notification.

Use existing infrastructure mechanisms wherever possible.

For example:

- Kubernetes should handle pod restarts and workload rescheduling.
- Kubernetes readiness and liveness probes should be used appropriately.
- Deployment replica counts should be restored where appropriate.
- Ansible can be used for suitable infrastructure recovery tasks.
- A Python controller can coordinate monitoring events and approved recovery operations.

Avoid duplicating recovery mechanisms that already work.

IMPLEMENTATION REQUIREMENTS:

Include:

- Configurable monitoring intervals.
- Recovery timeouts.
- Limited retry attempts.
- Recovery cooldowns.
- Duplicate incident suppression.
- Structured logging.
- Incident identification.
- Recovery history.
- Post-recovery verification.
- Failure handling.
- Protection against infinite recovery loops.

SECURITY:

Never give the controller unrestricted root access.

Use least-privilege permissions.

Use an explicit allowlist of recovery actions.

Do not automatically:

- Delete persistent volumes.
- Destroy infrastructure.
- Wipe databases.
- Delete important application data.
- Rebuild entire environments for ordinary failures.

If a problem cannot safely be repaired, notify the administrator.

==================================================
7. PHASE 4 — IMPLEMENT MONITORING AND ALERT DETECTION
==================================================

Inspect the existing monitoring architecture first.

If Prometheus already exists, integrate with it.

If it does not exist, evaluate whether adding Prometheus is appropriate and feasible within my VMware resources.

Recommended architecture:

Infrastructure
     |
     v
Prometheus Monitoring
     |
     v
Alertmanager
     |
     v
Self-Healing Controller
     |
     v
Approved Recovery Actions
     |
     v
Recovery Verification
     |
     v
Email Notification

Implement monitoring for relevant components:

- Application availability.
- Site availability.
- Kubernetes pod status.
- Container status.
- Desired and available replicas.
- Application health checks.
- Service availability.
- Relevant network connectivity.
- CPU and memory where useful.

Create appropriate alert rules.

Avoid unnecessary monitoring tools and duplicate services.

The system should distinguish temporary problems from persistent failures.

Monitoring must be continuous and automatic.

==================================================
8. PHASE 5 — AUTOMATED EMAIL NOTIFICATIONS
==================================================

Implement an actual email alerting system.

Whenever an issue is detected, I must receive an email.

The email system must work with SMTP.

For example, Gmail SMTP may be used.

Every incident notification should contain:

- Project name.
- Incident ID.
- Date and time.
- Affected site.
- Affected service or component.
- Failure description.
- Severity.
- Detection details.
- Recovery action attempted.
- Recovery result.
- Current health status.
- Recommended administrator action if recovery failed.

IMPLEMENT THESE NOTIFICATION TYPES:

1. Failure detected.
2. Recovery initiated.
3. Recovery successful.
4. Recovery unsuccessful.
5. Critical incident requiring manual intervention.
6. Component restored to healthy status.

Do not send unlimited repeated emails for the same ongoing failure.

Implement notification deduplication and configurable cooldowns.

EMAIL CONFIGURATION:

Create a .env.example file containing the required configuration variables.

Example:

SMTP_HOST=
SMTP_PORT=
SMTP_USERNAME=
SMTP_PASSWORD=
ALERT_EMAIL_FROM=
ALERT_EMAIL_TO=
SMTP_USE_TLS=

For Gmail:

- Document Gmail SMTP settings.
- Explain how to generate a Google App Password.
- Explain how to configure the sender and recipient.
- Explain how to test delivery.

SECURITY REQUIREMENTS:

- Never hardcode email credentials.
- Never commit .env.
- Add secrets to .gitignore.
- Never expose credentials in logs.
- Never upload private keys or tokens.
- Never put credentials directly into GitHub.

I will supply my actual email address and SMTP credentials when required.

Do not invent credentials.

Do not claim email notifications are working until an actual delivery test succeeds.

If credentials are unavailable, finish the implementation and clearly mark email delivery as awaiting configuration.

==================================================
9. PHASE 6 — FRONTEND / OPERATIONS DASHBOARD
==================================================

First inspect whether the assigned repository already contains a frontend.

If a frontend exists, extend it while preserving existing functionality.

If no frontend exists, determine whether a lightweight dashboard would meaningfully improve the assignment.

If justified, build a professional, clean, modern and responsive Self-Healing Operations Dashboard.

It should be easy for a university student to understand and explain.

The dashboard should display:

1. Overall system health.
2. Individual site status.
3. Application availability.
4. Kubernetes workload status, if applicable.
5. Active incidents.
6. Detected failures.
7. Recovery actions.
8. Successful recoveries.
9. Failed recoveries.
10. Incident history.
11. Last monitoring update.

Use meaningful status indicators:

- HEALTHY.
- WARNING.
- CRITICAL.
- RECOVERING.
- RECOVERY FAILED.

Include an incident history section.

Use real backend monitoring and recovery data.

Never use hardcoded demonstration data as if it were live system information.

Keep the frontend simple.

Do not introduce a complicated frontend framework unless the existing architecture justifies it.

The dashboard is secondary to the two mandatory objectives: self-healing and email notifications.

==================================================
10. PHASE 7 — FAILURE SIMULATION AND AUTOMATED TESTING
==================================================

This is essential because I must demonstrate the system to my instructor.

Create safe and repeatable failure simulation scripts or test procedures.

The following scenarios must be covered where supported by the architecture.

TEST 1: APPLICATION POD FAILURE

- Start a test application.
- Deliberately terminate its test pod.
- Detect the failure.
- Verify that Kubernetes or the configured recovery mechanism restores the workload.
- Verify application availability.
- Record recovery time.

TEST 2: APPLICATION SERVICE FAILURE

- Stop an appropriate test service.
- Detect the failure.
- Execute the approved recovery action.
- Verify that the service is running again.
- Record the result.

TEST 3: REPLICA SHORTAGE

- Reduce a test workload's replica count.
- Detect the discrepancy.
- Restore the desired replica count.
- Verify availability.

TEST 4: APPLICATION HEALTH FAILURE

- Introduce a controlled unhealthy application condition.
- Detect the failed health check.
- Trigger the configured recovery action.
- Verify the result.

TEST 5: EMAIL NOTIFICATION

- Trigger a controlled test incident.
- Verify actual email delivery.
- Inspect the notification content.
- Confirm that incident details are included.

TEST 6: RECOVERY FAILURE

- Simulate an unrecoverable or deliberately blocked recovery.
- Verify retry limits.
- Verify that no infinite recovery loop occurs.
- Confirm that an administrator notification is generated.

IMPORTANT:

Use test workloads or isolated test services.

Never damage my actual infrastructure or persistent data to demonstrate failure.

Do not terminate critical services without checking their impact.

Every test must have:

- Preconditions.
- Execution instructions.
- Expected result.
- Actual result.
- Verification method.

Use automated tests wherever possible.

Document any scenario that cannot be tested because of environment limitations.

==================================================
11. PHASE 8 — DOCUMENTATION FOR UNIVERSITY SUBMISSION
==================================================

The final project must look like a professionally developed university semester project.

Create or update the following files inside the assigned repository.

README.md

Include:

- Project introduction.
- Problem statement.
- Project objectives.
- Features.
- Existing infrastructure.
- New self-healing functionality.
- Architecture.
- Technologies used.
- Prerequisites.
- Installation instructions.
- Configuration instructions.
- Startup instructions.
- Testing instructions.
- Troubleshooting.

docs/ARCHITECTURE.md

Include:

- Overall architecture.
- Infrastructure components.
- Monitoring architecture.
- Failure detection workflow.
- Self-healing workflow.
- Email notification workflow.
- Component interaction.

docs/INSTALLATION_GUIDE.md

Include:

- Ubuntu prerequisites.
- Required packages.
- Installation instructions.
- Configuration.
- Deployment.

docs/SELF_HEALING.md

Include:

- Failure detection mechanisms.
- Recovery logic.
- Supported recovery actions.
- Retry policies.
- Cooldowns.
- Recovery verification.
- Limitations.

docs/EMAIL_NOTIFICATIONS.md

Include:

- SMTP configuration.
- Gmail App Password setup.
- Email configuration.
- Notification examples.
- Troubleshooting.

docs/TESTING_GUIDE.md

Include:

- How to simulate failures.
- How to trigger recovery.
- How to verify recovery.
- How to verify email delivery.

docs/TEST_REPORT.md

Include actual test results.

For each test include:

- Test name.
- Test objective.
- Test procedure.
- Expected result.
- Actual result.
- Pass/fail status.
- Recovery time where measured.
- Supporting logs or screenshots where available.

Never fabricate results.

docs/DEMO_GUIDE.md

Create a complete university demonstration procedure.

docs/VIVA_PREPARATION.md

Prepare:

- Simple project explanation.
- Technical architecture explanation.
- Important terminology.
- Possible instructor questions.
- Clear answers.
- Explanation of how self-healing works.
- Explanation of monitoring and email notifications.
- Limitations and future improvements.

PROJECT_PROGRESS.md

Track:

- Completed phases.
- Implemented features.
- Pending work.
- Testing status.
- Known issues.
- Final completion status.

Create Mermaid architecture and workflow diagrams where appropriate.

All documentation must correspond to the actual code and working implementation.

==================================================
12. PHASE 9 — RESOURCE AND ENVIRONMENT MANAGEMENT
==================================================

This is a VMware university laboratory.

Do not design an unnecessarily large production infrastructure.

Check CPU, RAM and disk availability before deploying new components.

Prefer lightweight solutions.

Avoid:

- Unnecessary databases.
- Duplicate monitoring stacks.
- Unnecessary message brokers.
- Excessive containers.
- Unnecessary frontend complexity.
- Redundant infrastructure.

Use the components already available.

If an existing component can perform a required function reliably, reuse it.

Do not reinstall working components without a clear reason.

==================================================
13. PHASE 10 — CODE QUALITY AND SECURITY
==================================================

All new code must be:

- Readable.
- Modular.
- Maintainable.
- Properly structured.
- Documented.
- Tested.
- Secure.

Use appropriate error handling.

Add meaningful logs.

Validate configuration.

Handle unavailable services gracefully.

Use least-privilege permissions.

Ensure secrets are protected.

Do not introduce unnecessary dependencies.

Do not break existing deployment functionality.

Run existing tests before and after modifications.

Add new tests for all newly introduced functionality.

==================================================
14. PHASE 11 — GITHUB PUBLICATION
==================================================

The final implementation must be uploaded to my GitHub account.

The instructor's repository must remain untouched.

Use the instructor's repository as the source.

Create a NEW repository under my authenticated GitHub account.

Suggested repository name:

self-healing-operations

The new repository should contain the complete modified version of the instructor's assigned project.

Preserve applicable source attribution and licensing.

Before publishing:

1. Check Git configuration.
2. Check GitHub CLI availability.
3. Check GitHub authentication.
4. Identify my authenticated GitHub username.
5. Check whether the destination repository already exists.
6. Review all modified files.
7. Check .gitignore.
8. Check for credentials and secrets.
9. Verify documentation.
10. Verify tests.

Use meaningful commit messages.

If GitHub CLI is authenticated and has the required permissions, create the new repository and push the project.

If authentication is missing, explain exactly how I can authenticate.

Do not ask for my GitHub password.

Never:

- Push to the instructor's repository.
- Force-push.
- Overwrite an unrelated existing repository.
- Upload credentials.
- Claim a successful upload without verifying it.

At the end, provide the actual GitHub repository URL.

==================================================
15. HOW YOU MUST INTERACT WITH ME
==================================================

I am a student.

I need to understand the implementation because I will demonstrate this project and answer questions about it.

Therefore:

- Explain completed tasks in simple language.
- Explain important technical decisions.
- Avoid overwhelming me with unnecessary theory.
- Work independently on ordinary development tasks.
- Ask me for information only when genuinely required.
- Ask before potentially destructive operations.
- Ask before using credentials.
- Ask before modifying existing infrastructure in a risky way.

If a command fails:

1. Read the error.
2. Investigate the cause.
3. Fix the issue.
4. Retry.
5. Verify the result.

Do not repeatedly execute commands without understanding their output.

Do not claim something works without testing it.

When a major phase is completed, briefly explain:

- What you implemented.
- Which files you changed.
- What was tested.
- What succeeded.
- What remains.

==================================================
16. IMPLEMENTATION ORDER
==================================================

Follow this order carefully.

PHASE 1 — DISCOVERY
- Clone the exact assigned repository.
- Inspect the entire project.
- Audit Ubuntu and VMware.
- Inspect the previous project for reference.
- Prepare an implementation plan.

PHASE 2 — BASELINE
- Install only necessary missing dependencies.
- Deploy the original project.
- Verify existing functionality.
- Record baseline results.

PHASE 3 — MONITORING
- Inspect existing monitoring.
- Configure appropriate monitoring.
- Implement failure detection.
- Configure alert rules.

PHASE 4 — SELF-HEALING
- Implement or integrate the recovery controller.
- Implement approved recovery actions.
- Add retry and cooldown protection.
- Verify recovery automatically.

PHASE 5 — EMAIL
- Implement SMTP integration.
- Add protected configuration.
- Create notification templates.
- Test actual delivery when credentials are supplied.

PHASE 6 — DASHBOARD
- Extend existing frontend or build a lightweight dashboard if justified.
- Connect it to real system data.
- Test the interface.

PHASE 7 — TESTING
- Run original project tests.
- Test all supported failure scenarios.
- Test automatic recovery.
- Test successful and unsuccessful recovery.
- Test email notifications.
- Record actual results.

PHASE 8 — DOCUMENTATION
- Complete README.
- Complete architecture documentation.
- Complete installation guide.
- Complete self-healing documentation.
- Complete email guide.
- Complete testing report.
- Complete demo and viva preparation.

PHASE 9 — FINAL REVIEW
- Review all code.
- Check security.
- Check credentials.
- Verify deployment.
- Verify monitoring.
- Verify recovery.
- Verify email integration.
- Verify dashboard if implemented.
- Run available tests.

PHASE 10 — GITHUB
- Create a new repository under my account.
- Upload the completed modified project.
- Verify the upload.
- Provide the repository URL.

==================================================
17. FINAL DEFINITION OF DONE
==================================================

The assignment should not be declared complete until all applicable requirements have been addressed.

[ ] Exact instructor-assigned repository used.

[ ] Original repository architecture understood.

[ ] Existing functionality preserved.

[ ] Original project baseline tested.

[ ] Monitoring implemented or integrated.

[ ] Automatic failure detection working.

[ ] Self-healing recovery implemented.

[ ] Recovery verification implemented.

[ ] Retry and cooldown protection implemented.

[ ] Email notification system implemented.

[ ] Actual email delivery tested, or clearly awaiting my credentials.

[ ] Failure simulation scripts or procedures provided.

[ ] Successful recovery demonstrated.

[ ] Failed recovery handling demonstrated.

[ ] Incident history implemented.

[ ] Frontend implemented or existing frontend improved where justified.

[ ] Dashboard connected to real data.

[ ] Documentation completed.

[ ] Architecture diagrams completed.

[ ] Testing report completed with genuine results.

[ ] University demonstration guide completed.

[ ] Viva preparation completed.

[ ] Security review completed.

[ ] No secrets committed.

[ ] GitHub repository created under my account.

[ ] Complete modified project successfully uploaded.

[ ] Final GitHub URL provided.

[ ] Remaining limitations clearly explained.

==================================================
18. FINAL INSTRUCTION — START WORKING
==================================================

Start with PHASE 1: REPOSITORY DISCOVERY.

Your first priority is to clone and study:

https://github.com/SanaMusarat56/multi-site-platform.git

Do not start by creating a new unrelated application.

Do not replace the assigned project.

Do not immediately install every possible technology.

Understand the existing architecture first.

Then prepare a practical implementation plan based on the actual code and my actual Ubuntu environment.

Proceed phase by phase.

Work independently wherever safe.

If you need my email credentials, GitHub authentication, a configuration decision or approval for a potentially destructive operation, stop and ask me.

Your final objective is to deliver a genuinely working, secure, understandable and professionally documented Self-Healing Operations implementation integrated into my instructor's original multi-site-platform project.

The final result must be suitable for:

- University semester submission.
- Live practical demonstration.
- Technical evaluation.
- Viva examination.
- GitHub publication.

I want to be able to demonstrate the following sequence successfully:

1. The system is running normally.
2. I deliberately introduce a controlled failure.
3. The monitoring system detects the problem.
4. The self-healing mechanism automatically attempts recovery.
5. The failed component becomes healthy again.
6. I receive an email explaining the incident and recovery result.
7. The dashboard and logs show what happened.

That complete demonstration is the ultimate goal of this assignment.

BEGIN WITH PHASE 1 NOW.
