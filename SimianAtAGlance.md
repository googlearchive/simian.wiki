(TODO: Add table of contents.)

# Web-based Package Management

Admins can see what catalogs and manifest packages are in with a glance, quickly view pkginfo plists, download package DMGs, etc.

> <img src='https:///github.com/google/simian/wiki/img/package_admin.png' />

To upload a new package, use HTML forms to upload a pkginfo directly copied/pasted from makepkginfo, and a DMG associated with the pkginfo.

> <img src='https://github.com/google/simian/wiki-history/r63/img/new_pkginfo.png' />

Then common HTML form controls to change the details of the meta-data; set install\_types, unattended\_install mode, display\_name, description, and more.  Below you’ll see Photoshop is not in any base manifest, as we’ll only want to deploy it to specific users or hosts.

> <img src='https://github.com/google/simian/wiki/img/package_editor.png' />

Optionally, edit the raw XML plist, if you wish to edit values that are not exposed in the HTML form above

> <img src='https://github.com/google/simian/wiki/img/pkginfo_plist_editor.png' />

Optionally, use Manifest Modifications to push the package to a set of Users, Hosts, Sites, OS Versions, or Tags (see below for more).

> <img src='https://github.com/google/simian/wiki/img/manifest_modifications.png' />

All Package changes are logged, and pkginfo plist diffs make it very easy to see what changed.

> <img src='https://github.com/google/simian/wiki-history/r67/img/package_log.png' />

# Host Report

Admins can get an in-depth view of a single host in their fleet, containing plenty of relevant metadata about the machine, the Munki client, etc.

> <img src='https://github.com/google/simian/wiki/img/host_report.png' />

The host report also includes Client Logs, which allows admins to request clients upload several log files, as well as Managed Software Update GUI interaction logs.

> <img src='https://github.com/google/simian/wiki/img/host_report_client_logs.png' />

# Summary, Active Clients, Patch Compliance Dashboard

Admins can see the number of 30, 14, 7, and 1 day active clients, as well as the Munki and Apple Update patch compliance within each of these buckets.  This report is available for all clients managed by Simian, as well as any search result set; that is, admins can see patch compliance for any search of a given OS Version, Site, User, etc.

> <img src='https://github.com/google/simian/wiki/img/active_clients_and_patch_compliance.png' />

> <img src='https://github.com/google/simian/wiki/img/summary_charts.png' />

# Apple Updates Admin

The Apple Updates UI allows admins to select which groups of computers various Apple Updates are made available to. Updates will auto-promote from unstable to testing a few days after Apple releases them, then testing to stable 7 days after testing (or the following Wednesday).

We hope to soon add functionality here allowing admins to choose if a particular update should install in the background, similar to unattended\_install, or forcefully install and reboot the computer, similar to force\_install\_after\_date.

<img src='https://github.com/google/simian/wiki/img/apple_updates_admin.png' />

Furthermore, all Apple Update changes, include auto-promotions, are displayed in a log.

<img src='https://github.com/google/simian/wiki/img/apple_updates_log.png' />

# Install Reports

View all incoming Munki or Apple Update installs, optionally filtered by package or host.

> <img src='https://github.com/google/simian/wiki/img/installs_list.png' />

# Tags

Admins can assign arbitrary string "tags" to hosts, which can be used to track various types of clients.  Manifest Modifications also allows for pushing (or removing) a particular package to all hosts with a given Tag.

> <img src='https://github.com/google/simian/wiki/img/tags.png' />
