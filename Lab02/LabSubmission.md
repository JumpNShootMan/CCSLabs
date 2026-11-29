Lab02: Identity Management as Code

Q1

Terraform state contains the Cognito administrator password, the internal service token, and the internal CA private key. Terraform stores these values because it must provide them when creating resources and maintain them for future plans and updates.
The state bucket uses Block Public Access, bucket-owner ownership, versioning, AES-256 encryption, HTTPS enforcement, and expiration of older object versions. The S3 lock file prevents multiple Terraform operations from modifying the same state simultaneously, reducing the risk of conflicting updates.

Q2

A subnet is public when its route table contains a route to an Internet Gateway. A subnet is private when its outbound traffic reaches the internet through a NAT device instead of directly through an Internet Gateway.
Adding an Internet Gateway route to the private route table would remove the NAT path and effectively make the route table public. The instances would still require public IPs and permissive security rules before becoming directly reachable.
A NAT instance allows outbound internet access without accepting unsolicited inbound traffic. Compared to a NAT Gateway, it is cheaper but requires maintenance and can become a bottleneck or single point of failure. Interface endpoints provide private access to AWS services without internet exposure but can be more expensive when many endpoints are required.

Q3

The deny rule is required because port 8443 falls within the allowed ephemeral port range. Since NACLs process rules in order, the deny ensures that only the administrator's approved IP reaches port 8443 before the broader allow rule is evaluated.
NACLs are stateless, so they require separate inbound and outbound rules for request and response traffic. Security groups are stateful and automatically allow return traffic for approved connections.
A NACL can explicitly deny traffic and protect an entire subnet. A security group can reference another security group as a traffic source, which a NACL cannot do.

Q4

Using a separate IAM role for each service reduces the blast radius of a compromise. If one service is compromised, the attacker only gains the permissions assigned to that role rather than permissions shared across multiple workloads.
The onboarding policy uses an “ArnEquals” condition on “iam:PolicyARN” to allow only the “Nimbus-RequireMFA” policy to be attached. A poorly designed policy could still allow privilege escalation if the service can create users and place them into a privileged group.

Q5

Network rules stop unsolicited connections from unauthorized sources but do not stop requests originating from a compromised web server.
Mutual TLS stops unauthorized clients and server impersonation but does not stop abuse of a stolen certificate and private key.
The internal token stops requests from callers that do not know the shared secret but does not stop replay of a stolen token until its expiration.
The admin JWT proves identity and authorization but does not stop use of a stolen valid JWT before expiration.
Certificates are limited to 72 hours to reduce the useful lifetime of a compromised private key.

Q6

SSM Parameter Store “SecureString” provides encrypted storage with IAM-based access control and low cost but does not include built-in credential rotation. AWS Secrets Manager adds automatic rotation, versioning, auditing, and fine-grained secret management at additional cost. HashiCorp Vault provides dynamic secrets and flexible policy controls but requires additional operational effort unless a managed deployment is used (Amazon Web Services, n.d.a).
Terraform-generated secrets still appear in state because Terraform must track resource attributes to manage future deployments. Marking a value as sensitive only hides it from normal output and does not remove it from state.
Two approaches are generating secrets outside Terraform and storing only references or using provider-supported write-only values that allow the secret to be supplied without being persisted in state.

Q7

A JWT contains a header, payload, and signature. None of these sections are encrypted in this lab. The header and payload are readable after decoding, while the signature is used to verify integrity.
“verify_jwt” validates the RS256 signature, restricts the allowed algorithm to RS256, requires the exp, iat, iss, and sub claims, verifies the Cognito issuer, requires “token_use” to be “access”, validates the “client_id”, and checks membership in the admins group.
Issuer validation prevents accepting a correctly signed token from another user pool. The “token_use” check prevents an ID token from being used where an access token is required.

Q8

JWT revocation is difficult because services validate tokens locally and do not contact Cognito for every request. A removed administrator may still have a valid token until it expires. The 30-minute token lifetime in the lab reduces this exposure window by limiting how long a revoked token remains usable.
USER_PASSWORD_AUTH requires the application to collect user credentials directly. Authorization Code Flow with Proof Key for Code Exchange (PKCE) redirects users to Cognito for authentication and exchanges a short-lived authorization code for tokens. This reduces credential exposure and provides stronger protection against intercepted authorization codes (Amazon Web Services, n.d.b).
For production, it’s a good idea to use Authorization Code Flow with PKCE and the Cognito hosted UI because the application never handles user passwords directly.

Q9

"terraform state list" reported 151 managed resources, although this might be different since I had to change some permissions to get the lab running for the previous questions.
In a Terraform plan, + means create, ~ means update in place, and -/+ means destroy and recreate.
Changing application code changes the artifact hash and rendered user data. Because “user_data_replace_on_change = true” is enabled, Terraform replaces the affected EC2 instances instead of patching them in place.
Terraform detected drift by refreshing managed resources from AWS and comparing their current state against configuration and stored state.
A security-group rule added manually may not appear because Terraform only manages resources defined in configuration and tracked in state. Unmanaged rules are not automatically adopted.

Q10

For this question, I’m partially assuming that I was meant to observe some errors for how permissions work. I hope this is correct or at least that this can be considered as part of the work.

A request without a client certificate failed during the mutual TLS handshake. A request with a valid certificate but no internal token returned HTTP 401 from the token validation layer. A request with a certificate and token but no JWT also returned HTTP 401 because JWT validation failed.
From the web server, “sts:GetCallerIdentity” succeeded, “iam:ListUsers” was denied, and S3 bucket listing was denied because those permissions were not granted to the role. An IMDSv1 metadata request returned HTTP 401, while an IMDSv2 request succeeded with HTTP 200.
IMDSv2 reduces SSRF-based credential theft by requiring a session token before metadata access. A hop limit of 1 further restricts metadata responses from reaching downstream workloads (Amazon Web Services, n.d.c).
Session Manager can centrally record session activity, commands, and output when configured, while SSH does not provide centralized auditing by default.

References

Amazon Web Services. (n.d.a). What is AWS Secrets Manager? Retrieved from https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html

Amazon Web Services. (n.d.b). Using PKCE in authorization code grants. Retrieved from https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html

Amazon Web Services. (n.d.c). Configure the Instance Metadata Service options. Retrieved from https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html
