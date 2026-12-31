Secure AWS Infrastructure Deployment with Terraform and GitHub Actions

Overview

This project implements secure AWS infrastructure deployment through Terraform and an automated GitHub Actions CI/CD pipeline.

The pipeline uses OpenID Connect (OIDC) authentication, separate IAM roles, infrastructure security scanning, environment-based deployment controls, and scheduled drift detection.

Security Problem

Granting a third-party CI/CD platform access to AWS introduces security risks, particularly when long-lived credentials are stored outside AWS.

This project addresses these risks through temporary AWS credentials, restricted IAM trust policies, least-privilege permissions, automated security validation, and controlled infrastructure deployments.

Technologies Used

* Terraform
* GitHub Actions
* OpenID Connect (OIDC)
* Checkov
* AWS IAM
* AWS STS
* Amazon S3
* Amazon VPC
* AWS KMS
* AWS CloudTrail
* Amazon CloudWatch

CI/CD Pipeline

Pull Request Pipeline

Pull requests targeting the main branch trigger infrastructure validation before changes are merged.

The workflow:

1. Detects changes to DEV, PROD, and shared Terraform modules.
2. Authenticates with AWS through OIDC using the Plan Role.
3. Performs Terraform formatting, initialization, and validation.
4. Scans Terraform configurations for security misconfigurations using Checkov.
5. Generates Terraform plans for affected environments.

This allows infrastructure changes to be reviewed before deployment.

Post-Merge Pipeline

When changes are merged into main, the workflow evaluates the affected environments again.

Terraform plans are generated using the Plan Role and saved for deployment. When infrastructure changes are required, the Apply Role provides the additional permissions necessary to modify AWS resources.

Changes to shared modules are processed through DEV before proceeding to PROD. Deployment verification and version markers help ensure that changes have been processed through DEV before promotion.

Scheduled Drift Detection

The workflow runs daily at 15:00 UTC to identify differences between the desired Terraform configuration and existing AWS infrastructure.

Drift is reported without automatically applying infrastructure changes.

Manual Workflow Execution

The workflow supports manually initiated planning and deployment operations:

* plan-dev
* apply-dev
* plan-prod
* apply-prod

OIDC Authentication

GitHub Actions authenticates with AWS without storing long-lived AWS access keys in GitHub.

1. The GitHub Actions runner requests an OIDC identity token.
2. The AWS credentials action submits the token to AWS STS using AssumeRoleWithWebIdentity.
3. AWS validates the token and evaluates the IAM role’s trust policy.
4. AWS STS issues temporary credentials for the permitted IAM role.
5. Terraform uses those credentials to perform authorized AWS operations.

Security Controls

Control	Purpose
OIDC federation	Eliminates the need for long-lived AWS access keys in GitHub
Restricted IAM trust policies	Restricts which GitHub identities can assume AWS roles
Plan and Apply role separation	Separates infrastructure inspection from deployment permissions
Least-privilege IAM	Limits permissions to required AWS operations
Checkov security scanning	Detects infrastructure security misconfigurations
Pull request validation	Validates infrastructure changes before merging
Environment-based deployments	Separates DEV and PROD deployment operations
Saved Terraform plans	Deploys previously generated infrastructure plans
Scheduled drift detection	Identifies unexpected infrastructure differences
State locking	Prevents conflicting Terraform state operations

AWS Infrastructure

Networking

* Virtual Private Cloud (VPC)
* Public and private subnets
* Internet Gateway and route tables
* Security groups
* Disabled automatic public IP assignment
* Restricted default security group
* VPC Flow Logs with KMS encryption
* 365-day CloudWatch log retention

Storage

* S3 Block Public Access
* S3 bucket versioning
* Customer-managed KMS encryption for primary storage
* Automatic KMS key rotation
* Dedicated S3 access-logging bucket
* SSE-S3 encryption for the access-logging bucket
* Lifecycle management and incomplete multipart upload cleanup

Terraform State Management

Terraform state is stored remotely in an S3 backend, with separate state objects for DEV and PROD.

* DEV: dev/terraform.tfstate
* PROD: prod/terraform.tfstate

The backend uses encryption and native S3 state locking. The state bucket is provisioned separately through a Terraform bootstrap configuration and includes versioning, encryption, and public access restrictions.

Infrastructure Security Scanning

Checkov is integrated into the CI/CD pipeline to detect security misconfigurations before deployment.

Security remediations include improvements to:

* S3 encryption and access logging
* S3 lifecycle management
* VPC Flow Logs
* CloudWatch encryption and retention
* Network security configurations

Intentional exceptions are documented for security controls outside the project’s infrastructure requirements.

See Checkov Scanning and Remediation.

Security Testing and Validation

Security controls were tested by intentionally introducing configuration errors and verifying that the pipeline rejected unauthorized or insecure operations.

Tests include:

* Incorrect IAM OIDC trust conditions
* Missing IAM permissions
* Insecure Terraform configurations
* Terraform formatting violations

Remediations and subsequent successful executions were documented.

See Security Testing Evidence.

Limitations

* Supports AWS only.
* Deploys a limited set of infrastructure resources.
* Does not deploy an application workload.
* Demonstrates secure infrastructure deployment patterns in a portfolio environment rather than a complete enterprise production platform.

Future Improvements

* Automated infrastructure cost estimation
* AWS Config compliance monitoring
* Deployment notifications
* Additional policy-as-code enforcement
* Rollback and disaster recovery documentation

Additional Documentation

* Technical Walkthrough
* Security Testing Evidence
* Checkov Scanning and Remediation
* GitHub Actions Workflow
