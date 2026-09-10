1. Expected behavior and additional investigation
Being unable to create an IAM user is expected due to AWS academy Learner lab has certain restrictions. It possible for the
budget not to update automatically after stopping a resource.

2. Evidence to document before escalation
The Intern should document AWS Region, an error message, what resource stopped, when I stopped it, the current status
and state if the the budget actually changed. I would check the Learner Lab instructions to see if the action is restricted.

3. Escalation note
The Learner Lab starts successfully in us-west-2, but while creating an IAM user is blocked by the lab's access restrictions,
and the budget changed only slightly after a compute resource was stopped. I verified the resource status, recorded the IAM
error and budget values and reviewed the Learner Lab restrictions
