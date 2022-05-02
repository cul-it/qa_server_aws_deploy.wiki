## Configure the new linked data authority

**References:**
* [Configuring access to a Linked Data authority](https://github.com/samvera/questioning_authority/wiki/Configuring-access-to-a-Linked-Data-authority)
* [Writing Tests for an Authority](https://github.com/LD4P/qa_server/wiki/Writing-Tests-for-an-Authority)

Steps
* create QA authority config and put it in [/configs/authorities/linked_data](https://github.com/cul-it/qa_server_aws_deploy/tree/dev/config/authorities/linked_data) using the `dev` branch as the base 
* create connection and validation tests and put test file in [/configs/authorities/linked_data/scenarios](https://github.com/cul-it/qa_server_aws_deploy/tree/dev/config/authorities/linked_data/scenarios) using the `dev` branch as the base
* create a PR for the files to go into the `dev` branch

_CAUTION: This repository is a fork.  It will attempt to send PRs to the source repository, but you want to commit all changes to this repository.  When you create the PR, change `base repository` to be this repository._

## Add to the application

There are several GitHub Actions that perform the required steps.  For integration and staging, these will run automatically when the `dev` and `main` branches, respectively, are updated in the `/configs/authorities/linked_data` directory.  The production machine is always manually updated.  All of the scripts can be run manually if needed.

The following describe how to run each of the GitHub Actions related to adding new authorities to the application.

_NOTE: The instructions are for the production machine (`-prod`).  The same instructions can be used to update the integration and staging machines by changing `-prod` to `-int` and `-stg`, respectively.

### Sync with S3

* [cul-it/qa_server_aws_deploy -> Actions](https://github.com/cul-it/qa_server_aws_deploy/actions)  (tab)
* click: `sync-s3-prod` (in the left side bar)
* click: `Run workflow` (above table of recently run workflows)
* select: `main` branch (keep as default `dev` branch for integration; use `main` for staging and production)
* click button: Run workflow

### Reload authorities

Authorities are not loaded in the application when new configurations are added.  There is a GitHub action that will reload the authorities in the application.  For integration and staging, these actions should automatically run.

_NOTE: There is a 1 hour delay between the completion of the Sync action and the running of the Reload action.  There are additional processes that have to complete in AWS once the files are in the S3 storage.  For integration and staging, this delay happens automatically.  For production, you will need to wait an hour before kicking off the reload authorities action._

_WAIT: You have to wait one hour for the synchronization process to fully complete._

* [cul-it/qa_server_aws_deploy -> Actions](https://github.com/cul-it/qa_server_aws_deploy/actions)  (tab)
* click: `reload-auths-prod` (in the left side bar)
* click: `Run workflow` (above table of recently run workflows)
* select: `dev` branch (branch doesn't really matter because this kicks off a process in the application)
* click button: Run workflow
 