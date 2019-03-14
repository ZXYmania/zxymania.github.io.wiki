# AWS
## IAM
Is used for any kind of user interaction. 
Inspector
Is an agent you install on your machines and it inspects them for security reporting.
Certificate Manager
Gives you free ssl certifacates for your domain
Directory Service
A way of using active directories with aws.
## WAF
Web application firewall. Gives application level firewalls to your programs. Helps prevent sql injection etc.
## Artifacts
These are your reports on your certifications, compliance documents etc.


# Versent
The current security process is, input the credentials. Send the credentials to keycloak. Keycloak resolves the credentials with Cognito (amazons security) and returns a juut.
From there the juut is sent to sts and a secret is made which is used to perform actions.