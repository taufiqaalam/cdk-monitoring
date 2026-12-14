# AWS CDK CloudWatch dashboard prototype

An early TypeScript experiment exploring how AWS CloudWatch dashboards can be defined using infrastructure as code.

## Scope and status

The stack in [lib/cloudwatch-dashboard-stack.ts](lib/cloudwatch-dashboard-stack.ts) creates a CloudWatch dashboard and a graph widget. Metric definitions and production monitoring controls are not yet implemented.

**Status: legacy learning prototype, not production-ready.** The project uses AWS CDK v1 and older dependencies. The dependency manifest does not currently declare the CloudWatch package imported by the stack. Build and deployment have not been verified against a supported toolchain.

## Next steps

- Migrate to a supported AWS CDK v2 release and Node.js toolchain.
- Add synthetic example metrics, alarms and automated infrastructure tests.
- Review dependency security and validate the synthesised CloudFormation template.
- Document deployment and cleanup in an isolated sandbox account.

Do not deploy this legacy example into a production account. No customer environment or credentials are required to review the source.
