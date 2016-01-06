# Introduction

Simian crons perform a number of duties:
* detect, download and auto-promote Apple Updates
* generate and cache reports for the web UI
* maintain the Datastore (i.e. remove cruft)
* and more

They are configured in the [cron.yaml file](https://github.com/google/simian/blob/master/src/simian/mac/cron.yaml) and executed by the [App Engine Cron Service](https://cloud.google.com/appengine/docs/python/config/cron).

# Frequency Configuration Suggestions

Coming soon!