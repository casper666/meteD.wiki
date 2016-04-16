#Welcome to the meteD wiki!

## Development Workflow using Git
* `git clone https://github.com/noelzhang/meteD.git`
* `git branch local_br`: Create a local branch for development
* `git checkout local_br`: Checkout the local branch
* **_do some code changes_**
* `git add -A`: Stage changes
* `git commit -m "commit message"`: Commit changes locally
* `git checkout master`: Checkout back to master
* `git pull`: Make sure the master branch is up to date
* `git checkout local_br`: Checkout out to local branch
* `git rebase master -i`: [Rebase](https://git-scm.com/docs/git-rebase)
* `git checkout master`
* `git merge local_br`: Merge to master branch
* `git push`: Push

## Entity Design
```
{
  "key": "string(Longitude)+string(Latitude)",
  "properties": {
    "Longitude": "float",
    "Latitude": "float",
    **(optional)** "StreetName": "string",
    "DailyFreeParkingStartTime": "java.util.Date",
    "DailyFreeParkingEndTime": "java.util.Date",
    **(optional)** "HourlyFee": "float",
    **(optional)** "FreeDays": "java.lang.String",
    "IsOccupied": "boolean",
    "OccupiedStartTime": "java.util.Date",
    "OccupiedEndTime": "java.util.Date"
  }
}
```