#Repository will have two major branches
##master / main
this branch contains production code. All development code is merged into master in sometime.
##develop
this branch contains pre-production code. When the features are finished then they are merged into develop.

##During the development cycle, a variety of supporting branches are used:
###users/alias_userstory-*
developer specific branches are used for working on sprint deliverables
###feature-* 
feature branches are used to develop new features for the upcoming releases. May branch off from develop and must merge into develop.
###hotfix-* 
hotfix branches are necessary to act immediately upon an undesired status of master. May branch off from master and must merge into master anddevelop.
###release-* 
release branches support preparation of a new production release. They allow many minor bug to be fixed and preparation of meta-data for a release. May branch off from develop and must merge into master anddevelop.