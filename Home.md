1. TD -> Send to Review -> CHG Set -> CHG (Pending Review) -> Fields (Pending)
2. If file is updated, sys_sync_change's state changes to New if file is in (Review Pending, Review Failed, Review Completed). And CHG in the CHG Set will be in Review Cancelled State.
3. If CHG is accepted ( means the fields are accepted ) then CHG is in Review Completed and file is in Review Completed bucket. User has to go to the Review Completed tab and click on the CHG Set to push it to parent instance.



