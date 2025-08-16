
## Deployement Summary

#### CloudFormation (AWS Only)

- Infrastructure as Code (IaC)
- Works with almost all AWS resources
- By using JSON and YAML files we create templates and use them to create infrastructures on AWS
- Templates can be used on different regions & accounts, no need to create new template everytime

#### BeanStalk (AWS Only)

- Platform as a Service (PaaS)
- Deploy code consistently with a known architectures (ALB + EC2 + RDS)
#### CodeDeploy (Hybrid)

- Used to deploy & upgrade any application onto servers
- Can be used with EC2 instances and On-premises servers

#### Systems Manager

- It's used to manage, monitor and run codes without connecting EC2 instances directly


---

## Development Summary

#### CodeCommit

- It can be thought as replacement of Github, private repository in AWS

#### CodeBuild

- Build & test code in AWS
- Compiles code, makes tests and deploys
- Build & test & create 

#### CodePipeline

- Orchestration of pipeline (from build to deploy)
- Used on CI/CD processes

#### CodeArtifact

- Store software packages / dependencies on AWS
- Works with npmjs, Maven, PyPI and common package managers
- Used to create private company repository which includes only safe and secure packages

### AWS CDK

- Define your cloud infrastructure as code
- These codes are converted to JSON and YAML files and used by CloudFormation to create AWS infrastructures
- 

