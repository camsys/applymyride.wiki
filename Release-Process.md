# NOTE: NEED TO UPDATE FOR FMR

# QA Release Process

Code freeze is COB on the second Tuesday of each sprint. At this point develop is branched into an isolated release branch.  For example, if we are preparing to release version 2.0.2, create a release branch called 2.0.2.

NOTE: You must be set up to deploy to AWS for this to work.

All example below assume a release called 2.0.2 being pushed to a heroku server called oneclick-pa-qa.

1. Alert QA Team

    Ask the QA team politely if you may update the QA servers.

1. Create a release branch

     ```
     git checkout master     # Make that you are on develop
     git pull origin master  # Get the latest code from GitHub
     git checkout -b 2.0.2   # Create a new branch based on develop
     ```

1.  Edit index.html

     change the version number to be `v2.0.2-s.1-rc.1`

    Note: Each time the QA servers are updated, increment the release candidate number.  e.g.,  `v2.0.2-s.1-rc.2`, etc.

1.  Push Changes to GitHub
  
     ```
     git add index.html
     git commit -m "Updating version."
     git push origin 2.0.3
     ```

1.  (Optional) Backup the database of the QA server.

    ```heroku pg:backups capture -a oneclick-pa-qa```

1.  Update QA Server

    ```git push oneclick-pa-qa 1.8.1:master```
    
    (note: sometimes you may need to add the ```--force``` flag)

1.  Run Update Tasks

    ```heroku run rake "update:v1.8.1[<param1,param2,...>]" -a oneclick-pa-qa```

1.  Mark tickets that are ready for QA as "Ready for QA".

   Alert everyone on the team that the QA servers have been updated and the developers are responsible for moving their own tickets.

## Fixing Bugs on QA Release

All bug fixes should be committed to the release branch (e.g. 1.8.1) and pushed to GitHub. Work with QA team to push these fixes back up to QA.