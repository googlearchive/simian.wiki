# <font color='red'>Deprecation Warning</font>

<font color='red'><b>NOTE:</b></font> the Command Line Interface is deprecated with Simian 2.0, which is currently available as a Release Candidate.  All functionality previously provided by this tool has been built directly into the web UI. Starting with Simian 2.0, the ` simianadmin ` CLI tool may fail to operate partially or fully at any point.

# Overview

Simian ships with a command line tool, ` simianadmin `, allowing administrators to manipulate packages on the Simian server.

# Command Line Interface
```
    usage: simian [command] [command options] ...

    commands:

    --upload
        upload a new (or update an existing) software package
    --download
        download a software package
    --delete
        delete a software package
    --edit
        edit an already uploaded software package
    --print_package_metdata
        prints all package metadata of given --install_types and --catalogs, or
        of a given --package filename.
    --print_pkginfo
        print pkginfo for a software package.

    options:

    --package [filename or package name]
        for upload, specify the location.
        for deletion and edit, specify the name.
    --description [str description]
        for upload, specify description of the upload.
    --display_name [str display name]
        for upload, specify the human-readable display name of the upload.
    --edit_pkginfo
        when uploading or editing a package, run an editor on the generated
        package info before submitting it to the Simian server.
    --template_pkginfo [plist filename]
        when uploading or editing a package, overwrite allowable values from
        this incoming template plist into the pkginfo.
    --[no]unattended_install
        when uploading a package, add "unattended_install" bool to package info.
    --[no]unattended_uninstall
        when uploading a package, add "unattended_uninstall" bool to package
        info.
    --catalogs [unstable,testing,stable]
        specify the catalog names to target; comma delimited string
    --manifests [unstable,testing,stable]
        specify the manifest names to target; comma delimited string
        if you supply the string "none" as a value to this option then
        the manifests value will be an empty list, i.e. NO manifests.
    --install_types [managed_installs,managed_updates,type3]
        specify the install types of upload; comma delimited string
    --server [hostname(:port)]
        specify the Simian server location

    --debug
        output debugging information

    --help
        this text
```

  * Required upload params: package, catalogs, install\_types, description.
  * Valid manifests/catalogs are: unstable, testing, stable
  * Valid install\_types are: managed\_installs, managed\_updates, optional\_installs, managed\_uninstalls
  * Any specified manifest must be accompanied by a catalog of the same name; the inverse is not required, however.

# Examples

### Upload update package to the unstable track
```
simianadmin --upload --package foo.dmg --catalogs unstable --manifests unstable --install_types managed_updates \
  --description "Foo Desc"
```

### Set the update package to both the unstable and testing tracks

To modify the tracks of a package you previously uploaded, use the "edit" command.
```
simianadmin --edit --package foo.dmg --catalogs unstable,testing --manifests unstable,testing
```

Alternatively, you can reuse the "upload" command, and if the SHA-256 hash of the package hasn't changed then the package will not be re-uploaded, but any other modifications will still take place.

### Upload new unattended install to the unstable and testing tracks
```
simianadmin --upload --package bar.dmg --catalogs unstable,testing --manifests unstable,testing \
  --install_types managed_installs --description "Bar Desc" --unattended_install
```

For more on Unattended Installs, see the [Munki Unattended Installs and Uninstalls documentation](https://github.com/munki/munki/wiki/Pkginfo-Files#unattended-installs-and-uninstalls).

### Upload new force\_install\_after\_date install to the unstable tracks
```
simianadmin --upload --package force_reboot_install.dmg --catalogs unstable --manifests unstable \
  --install_types managed_installs --description "Bar Desc" --edit_pkginfo
```
and then add something like the following to your pkginfo:
```
<key>force_install_after_date</key>
<date>2011-10-26T13:00:00Z</date>
```

For more on Forced Installs, see the [Munki Forced Installs documentation](https://github.com/munki/munki/wiki/Pkginfo-Files#force-install-after-date).

### Upload package for use with Dynamic Manifests
Notice below that the "--manifests" flag is omitted; this causes the package to be uploaded and available in the specified catalog(s), but not get advertised to any client manifests. The use case here would be to advertise the package to a single or subset of clients using Dynamic Manifests.
```
simianadmin --upload --package foo2.dmg --catalogs unstable --install_types managed_installs --description "Foo Desc"
```

### Delete a package from Simian
```
simianadmin --delete --package filename.dmg
```
