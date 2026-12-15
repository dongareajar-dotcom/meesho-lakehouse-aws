# AWS Glue CreateWorkflow – AccessDenied Troubleshooting

## 1. Issue Overview

During deployment of the Meesho Fashion Marketplace AWS Lakehouse project, the AWS CloudFormation platform stack failed while creating an AWS Glue Workflow.

**Error message:**

```text
AccessDenied: Account is denied access.
```

The failure occurred during the `glue:CreateWorkflow` API operation.

## 2. AWS Environment

| Property | Value |
|---|---|
| AWS Service | AWS Glue |
| AWS Region | ap-south-1 (Mumbai) |
| CloudFormation Stack | meesho-dev-platform |
| Stack Status | ROLLBACK_COMPLETE |
| Glue Workflow | meesho-dev-workflow |
| API Operation | CreateWorkflow |
| Error Code | AccessDenied |
| Deployment Role | meesho-dev-cloudformation |

## 3. CloudTrail Event Details

| Property | Value |
|---|---|
| Event Name | CreateWorkflow |
| Event Source | glue.amazonaws.com |
| Event Time | 15 December 2026, 12:41:12 PM IST |
| Event ID | Recorded in CloudTrail |
| Request ID | Recorded in CloudTrail |
| User Identity | AssumedRole |
| Invoked By | cloudformation.amazonaws.com |
| Error Code | AccessDenied |

## 4. IAM Permission Investigation

The CloudFormation deployment role already includes the following permission in its inline policy:

```yaml
- Effect: Allow
  Action: 'glue:CreateWorkflow'
  Resource: '*'
```

The bootstrap stack was successfully updated with this permission.

Therefore, adding the same permission again is not an established solution.

Potential causes requiring further investigation:

- Account-level AWS Glue service restrictions.
- AWS Organizations Service Control Policies (SCPs).
- IAM permissions boundaries or other authorization restrictions.
- AWS Glue account or service-side access restrictions.

**Note:** The exact underlying cause has not yet been confirmed by AWS.

## 5. CloudFormation Deployment Failure

CloudFormation attempted to create:

```text
Logical Resource ID: Workflow
Resource Type: AWS::Glue::Workflow
Workflow Name: meesho-dev-workflow
```

The resource creation failed with:

```text
Resource handler returned message:
"Account is denied access.
(Service: Glue, Status Code: 400)"
```

Other resources were cancelled after the Workflow creation failed.

The stack subsequently entered:

```text
ROLLBACK_COMPLETE
```

## 6. Troubleshooting Completed

- [x] Identified the failed CloudFormation resource.
- [x] Reviewed CloudFormation stack events.
- [x] Located the corresponding CloudTrail event.
- [x] Confirmed the AWS region.
- [x] Identified the assumed IAM role.
- [x] Checked the `glue:CreateWorkflow` permission.
- [x] Updated the bootstrap IAM policy.
- [x] Successfully updated the bootstrap stack.
- [x] Confirmed that the pipeline validation stage passed.
- [x] Identified AWS Glue Workflow creation as the deployment failure point.

## 7. AWS Support Investigation

AWS Support needs to investigate why AWS Glue rejects the `CreateWorkflow` request.

Requested investigation:

1. Check whether AWS Glue has any service restrictions.
2. Check whether account-level authorization restrictions are blocking workflow creation.
3. Verify whether organization-level policies or permission boundaries affect the request.
4. Confirm whether AWS needs to restore or enable Glue Workflow creation access.
5. Provide the steps required to resolve the restriction.

### Support Case Summary

**Subject:** AWS Glue CreateWorkflow blocked – AccessDenied in ap-south-1

- Service: AWS Glue
- Region: ap-south-1
- API: CreateWorkflow
- Error: AccessDenied

## 8. Recovery Plan

After AWS confirms the issue is resolved:

1. Verify Glue Workflow creation access.
2. Confirm the bootstrap stack is healthy.
3. Delete only the failed `meesho-dev-platform` stack.
4. Verify that the failed stack has been completely removed.
5. Push any necessary corrected project changes to the `dev` branch.
6. Start a new CodePipeline execution.
7. Monitor the Validate and Deploy stages.
8. Verify that the platform stack reaches `CREATE_COMPLETE`.
9. Confirm successful AWS Glue Workflow creation.
10. Verify the remaining Lakehouse resources.

## 9. Important Safety Notes

- Do not delete the bootstrap stack.
- Do not delete the foundation stack.
- Do not delete S3 source or processed data.
- Do not grant unrestricted AdministratorAccess.
- Do not repeatedly rerun failed deployments.
- Do not assume the issue is resolved until Glue Workflow creation succeeds.

## 10. Current Status

**Status:** Waiting for AWS Support investigation.

**Deployment:** Blocked by AWS Glue `CreateWorkflow` AccessDenied.

**Next Action:** Obtain AWS Support confirmation and resolve the access restriction before retrying deployment.

---

*Documentation for the Meesho Fashion Marketplace AWS Lakehouse project.*
