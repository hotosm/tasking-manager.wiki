Deployment to tasks.hotosm.org is a matter of pushing 'develop' to 'master'. This will trigger a deployment via CircleCI. There are a few steps needed to ensure a smooth update. 

### Before merge
- inform team and project managers minimum 12 hours beforehand
- check user activity (mapathons calendar, piwik, active user stats)
- create snapshot of production DB on AWS RDS
- Note if a database migration is necessary (should be in the alembic files)

### During merge
- watch CircleCI
- Watch AWS EB deployment events

### After Merge (successful)
- create release on GitHub
- Inform community (slack, write a blog post)

If a merge is unsuccessful, check the AWS EB events, check that the database migration occurred successfully, and rollback/redeploy as necessary. 

#### Versioning
Tasking manager 3 is versioned using [Semantic Versioning](https://semver.org/) which, in summary:

Given a version number MAJOR.MINOR.PATCH, increment the:

1. MAJOR version when you make incompatible API changes,
2. MINOR version when you add functionality in a backwards-compatible manner, and
3. PATCH version when you make backwards-compatible bug fixes.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

