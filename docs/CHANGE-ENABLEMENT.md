# Change Enablement policy

## Change record minimum fields

Every production-affecting change must have a traceable record containing:

- unique identifier and linked issue/PR;
- reason, scope, affected service/configuration items and customer impact;
- change type: standard, normal or emergency (project-defined criteria);
- risk assessment covering security, privacy, availability, data loss, compatibility and supplier dependencies;
- implementation, test, communication and rollback/recovery plans;
- proposed window, dependencies and conflicts;
- approver and authorization timestamp;
- outcome, actual start/end, verification and follow-up actions.

## Risk-based authorization

Low-risk repeatable changes may be pre-authorized only when the procedure is documented, tested, bounded and monitored. Normal changes require review and authorization proportionate to risk. Emergency changes require an explicit emergency authority and retrospective review. A PR approval is not automatically a production change authorization.

## Decision rule

Do not deploy when material risks are unknown, required evidence is missing, rollback/recovery is unworkable, or the approving authority is unclear. Record accepted residual risk and its owner.
