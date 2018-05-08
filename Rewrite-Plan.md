# Plan

## Initial Commit Structure
* add service
* add tests for service
* ensure only legal abilities can be set, added lodash dependency
* use map/reduce to determine legal abilities instead
* add abilities list to hero detail component
* fix typo in service [strenth => strength]

## Reorganisation

-- squash first two commits together, taking the opportunity to rename them "add service for managing hero abilities"

* add service for managing hero abilities
* ensure only legal abilities can be set, added lodash dependency
* use map/reduce to determine legal abilities instead
* add abilities list to hero detail component
* fix typo in service

-- split second commit apart

* add service for managing hero abilities
* added lodash@4.17.5 dependency
* ensure only legal abilities can be set
* use map/reduce to determine legal abilities instead
* add abilities list to hero detail component
* fix typo in service

-- move dependency commit to be the first commit. Say this is a rule on the team.

* added lodash@4.17.5 dependency
* add service for managing hero abilities
* ensure only legal abilities can be set
* use map/reduce to determine legal abilities instead
* add abilities list to hero detail component
* fix typo in service

-- drop the lodash commit because we don't need it anymore (can I drop the first commit as well). We can also squash everything down into the first commit.

* add service for managing hero abilities
* add abilities list to hero detail component
* fix typo in service [strenth => strength]

-- move typo commit back into first commit via fixup [strenth => strength]

* add service for managing hero abilities
* add abilities list to hero detail component 

-- amend the last commit: this is a special kind of squash/fixup
-- add extra test: use commit --amend (like a squash of previous)
-- add extra test: use commit --amend --no-edit (like a fixup of previous)