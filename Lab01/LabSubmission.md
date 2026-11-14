Q1
We should run the tests during the Continuous Integration (CI) phase immediately after dependency installation and before deployment. They should also be executed again as a deployment gate against rendered policies and templates, where failed validations prevent changes from reaching production.
The purpose of these tests is to verify that security controls remain in place. For example, they can confirm that port 22 is not exposed and that MFA requirements continue to be enforced.
Their limitation is that they only validate expected behavior. They cannot detect a stolen credential being used by an attacker or determine whether a service outage is occurring within AWS.
Policy-as-code tools address a different part of the problem. Tools such as IAM Access Analyzer validate permission structures and governance requirements before deployment, while secret-scanning tools focus on identifying exposed credentials.
The credential check within create_repo.sh helps identify leaked secrets, but it cannot validate IAM authorization behavior or determine whether systems remain secure at runtime. Each control addresses a different layer of risk, which is why testing, policy validation, and secret scanning should all be implemented as part of a defense-in-depth strategy (Amazon Web Services, n.d.-a).

Q2
Nimbus-RequireMFA uses BoolIfExists because the policy must check for requests where aws:MultiFactorAuthPresent is not included in the request context.
When BoolIfExists evaluates the condition, the request is denied if MFA is explicitly false or if the key is missing. This prevents unsupported authentication methods from bypassing MFA enforcement. A standard Bool condition only evaluates when the key is present, creating the possibility that requests without MFA context could avoid the restriction.

Q3
The explicit Deny remains valuable even though no corresponding Allow grants IAM access because IAM evaluation always prioritizes a deny over an allow.
The policy acts as a safeguard against future changes. If a new policy, group membership, resource policy, or administrative action later introduces IAM permissions, the deny statement continues to block those actions. This provides defense in depth and reduces the likelihood of privilege escalation resulting from future configuration changes.

Q4
The TechTeam group would be the most valuable target because it provides direct access to development resources, including development S3 storage, DynamoDB tables, and Lambda functions. A compromised onboarding service could create a user with permissions to modify development resources and application data.
A permissions boundary can limit the maximum permissions available to the onboarding role, but it does not prevent assignment to the wrong group. A group-name condition is the most direct solution because it restricts onboarding to approved groups. An SCP can also help by blocking access to privileged groups across the organization, but it is broader and less specific to the application.
The preferred solution is a group-name restriction on the onboarding role supported by an SCP as an additional safeguard (Amazon Web Services, n.d.-b).

Q5
Without Secrets Manager, the administrative password could have appeared in several places that are harder to protect.
One possibility is an environment variable or user-data script. In that case, the password could potentially be exposed through system inspection or console access.
A second possibility is shell history or terminal output. Passwords stored there can easily be copied, shared, or included in troubleshooting logs.
A third possibility is a source-control repository, configuration file, or container image. Once a password reaches one of these locations, it can spread to multiple systems and become difficult to completely remove.
Secrets Manager reduces these risks by storing the password separately, encrypting it, controlling access to it, and providing auditing.

Q6
Block Public Access and the TLS-only bucket policy protect against different risks.
Block Public Access prevents public ACLs and bucket policies from exposing data to the internet.
The TLS-only policy protects data while it is being transmitted by rejecting requests that use HTTP or unsupported TLS versions, even if the user would otherwise have access.
Block Public Access protects exposure, while the TLS-only policy protects transport security.

Q7
Customer-managed KMS keys provide more control than the default encryption options. They allow organizations to define their own key policies, manage access, support cross-account usage, and maintain detailed audit records.
They also support separation of duties. For example, security administrators can manage the key while application roles are only allowed to encrypt and decrypt data. This prevents the people managing the key from automatically gaining access to the protected data itself.
The tradeoff is increased cost and management effort. A disabled key, incorrect policy, or accidental deletion could interrupt access to encrypted data. The additional control is useful, but it also creates more responsibility for the organization (Amazon Web Services, n.d.-c).

Q8
I didn’t completely understand this question

Q9
The hop limit of 2 allows requests from a container to reach the EC2 metadata service through the host. Because all containers share the same instance role, a compromised container could potentially obtain credentials that allow access to other services.
Using one EC2 instance per service provides the best isolation because each application runs separately, but it is also the most expensive option. Kubernetes pod identity provides strong separation as well, but it requires more setup and management. ECS task roles are usually the most practical option because each service receives its own credentials without requiring separate servers.
For most organizations, ECS task roles provide the best balance between security, cost, and operational effort (Amazon Web Services, n.d.-d).

Q10
The rules alert on risky IAM changes and successful sign-ins without MFA.
Alerting is important because storing logs alone does not provide timely detection. The alerts allow administrators to investigate and respond while suspicious activity is still occurring.

Q11
The EventBridge rules only monitor a small number of IAM activities. An attacker could still perform actions such as adding a user to a privileged group or creating a login profile for an existing account without triggering the current alerts.
A rule could be created to monitor those actions, but alerting on every IAM event often creates too much noise. When there are too many alerts, important events are easier to miss.
Services such as GuardDuty help solve this problem by looking for unusual or suspicious behavior rather than treating every event as equally important (Amazon Web Services, n.d.-e).

Q12
SSH access and key pairs were removed to eliminate a direct administrative access path.
The server can still be investigated through CloudWatch logs, EC2 console output, Docker logs, application health endpoints, and AWS management tools. This reduces the attack surface while still allowing troubleshooting when needed.

Q13
Egress filtering blocks outbound connections except approved traffic such as TCP 80 and 443.
It does not stop data exfiltration over HTTPS or abuse of valid instance-role credentials. Egress filtering reduces risk, but it is not a complete solution.

Q14
Fingerprint verification protects against a man-in-the-middle attack. By comparing the certificate fingerprint to a trusted value, a user can confirm that the server is presenting the expected certificate.
Most users skip this step because obtaining a trusted fingerprint separately is inconvenient.
AWS Certificate Manager simplifies this process by automatically managing trusted certificates. Public certificate authorities provide browser-trusted certificates through external validation. HSTS strengthens security by forcing HTTPS connections, while Certificate Transparency helps identify certificates that were issued unexpectedly or without authorization (RFC Editor, 2012).

Q15
Encryption in Transit
•	HTTPS access
•	TLS-only S3 bucket policy
Reduced Attack Surface
•	No SSH access
•	Port 8443 only
•	Restricted outbound traffic
•	Flow logging
Protection Against Password Guessing
•	MFA
•	Login lockout and rate limiting

Q16
The action is denied when MFA is not present because the explicit Deny condition matches the request.
When MFA is enabled, the condition no longer matches and normal permission evaluation continues.
Condition Key: aws:MultiFactorAuthPresent

Q17
The account mallory was created directly through IAM rather than through the onboarding application. Because the account was created outside the normal onboarding process, there was no matching registry record.
The dashboard identified the account as untracked by comparing IAM users against the registry and finding a mismatch. The S3 audit trail did not contain evidence of the account creation because only application actions are recorded there. Direct IAM activity is logged in CloudTrail instead.

Q18
If the company used IAM Identity Center with an external identity provider, many of the user-management tasks from this lab would no longer be necessary. User creation, password management, and login profile management would be handled by the identity provider instead of individual IAM users.
Some controls would still remain important. MFA, monitoring, least-privilege access, drift detection, and emergency controls such as the kill switch continue to provide value regardless of how users authenticate.
New risks would also be introduced. For example, if the identity provider is compromised or misconfigured, users could receive access they should not have. Federation failures could also prevent legitimate users from signing in (Amazon Web Services, n.d.-f).

Q19
Token rotation is safe because services can use both the current and previous secret versions during the transition period.
Without that overlap, systems using cached credentials could fail after a rotation because some services would still be using the old value while others had already moved to the new one.

Q20
MFA enforcement would have prevented a password-only compromise from succeeding.
The kill switch would not have prevented the incident, but it could reduce the impact after the activity was detected.
One additional free control would be EventBridge alerts for high-risk IAM actions such as account creation or group membership changes.

Q21
The incident drill can be mapped to the MITRE ATT&CK Cloud Matrix by comparing each response action to a known attacker technique or defensive activity. For example, identifying an unexpected IAM user aligns with cloud account discovery, while disabling access and applying containment controls aligns with account-removal and containment activities.
Several controls from this lab also align with common security frameworks. CloudTrail supports auditing requirements, MFA supports identity-verification controls, and least-privilege roles support access-control requirements.
One area the lab does not fully address is long-term protection of security logs. A larger environment would typically require centralized and immutable log storage, along with formal testing of incident-response procedures (MITRE Corporation, n.d.).

Q22
As the environment grows, operational management becomes a larger challenge than AWS service limits.
Improvements such as ECS, centralized secrets management, IAM Identity Center, lifecycle policies, and dedicated logging infrastructure can reduce administrative effort and make the environment easier to manage over time.

Q23
Service Control Policies (SCPs) can protect important security controls by preventing changes even when an account administrator has sufficient permissions. Examples include protecting CloudTrail logging, Block Public Access settings, and emergency containment controls.
SCPs do not protect against application bugs, misuse of already approved permissions, or compromise of the management account. Because the management account is treated differently, it requires additional monitoring and security controls.
SCPs work best as a guardrail that supports other security controls rather than replacing them (Amazon Web Services, n.d.-g).

Q24
CloudTrail log validation helps prove that log files have not been altered after they were created. Digest files contain hashes and signatures that can be checked using the aws cloudtrail validate-logs command to verify log integrity.
However, validation only detects tampering. An administrator could still disable logging, delete logs, or modify permissions before an investigation takes place.
Using a separate log archive account, S3 Object Lock, and MFA Delete provides stronger protection because those controls make it much harder for administrators or attackers to remove or modify existing evidence (Amazon Web Services, n.d.-h).

References
Amazon Web Services. (n.d.-a). Validate policies with IAM Access Analyzer. AWS Identity and Access Management User Guide. https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html
Amazon Web Services. (n.d.-b). Permissions boundaries for IAM entities. AWS Identity and Access Management User Guide. https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html
Amazon Web Services. (n.d.-c). Key policies in AWS KMS. AWS Key Management Service Developer Guide. https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html
Amazon Web Services. (n.d.-d). Amazon ECS task IAM role. Amazon ECS Developer Guide. https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html
Amazon Web Services. (n.d.-e). Amazon GuardDuty documentation overview. https://aws.amazon.com/documentation-overview/guardduty/
Amazon Web Services. (n.d.-f). Getting started with IAM Identity Center. AWS IAM Identity Center User Guide. https://docs.aws.amazon.com/singlesignon/latest/userguide/getting-started.html
Amazon Web Services. (n.d.-g). Service control policies (SCPs). AWS Organizations User Guide. https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
Amazon Web Services. (n.d.-h). Validating CloudTrail log file integrity. AWS CloudTrail User Guide. https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
MITRE Corporation. (n.d.). ATT&CK enterprise matrix for cloud. https://attack.mitre.org/matrices/enterprise/cloud/
RFC Editor. (2012). RFC 6797: HTTP Strict Transport Security (HSTS). https://www.rfc-editor.org/info/rfc6797
