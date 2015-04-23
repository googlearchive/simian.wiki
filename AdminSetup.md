# Introduction

Building Simian requires Xcode, Xcode Command Line Tools, PackageMaker, python2.5 and setuptools.  You will build Simian on a local workstation, deploy it to App Engine, and install a package on client machines.

(TODO: Add table of contents.)

# Configure Your Workstation
Estimated Time: **10-60 minutes**
## Download and Install XCode


Xcode, a free download from Apple, is required to build Simian. Simian has been tested with v4.1, v4.2, and v4.3, the latest of which is available here:
  * AppStore: http://itunes.apple.com/us/app/xcode/id497799835?mt=12
  * Manual Download: http://developer.apple.com/tools/xcode/

## Download and Install Command Line Tools

Starting with 4.3 Apple has removed the Command Line Tools and PackageMaker from Xcode, therefore they now must be installed manually. They're available from the Apple Developer Tools site, which requires a (free) Apple developer account:
  * https://developer.apple.com/downloads/index.action

Alternatively, the Command Line Tools may be installed within Xcode via  [Xcode -> Preferences -> Downloads](https://developer.apple.com/library/ios/#documentation/DeveloperTools/Conceptual/WhatsNewXcode/Articles/xcode_4_3.html).

If using Xcode 4.3.2 or later you will also need to download the "Auxiliary Tools for Xcode" package from the Apple Developer site. This package includes PackageMaker. See the next section.

## Download and Install PackageMaker
  1. Visit https://developer.apple.com/downloads/index.action
  1. Search for 'packagemaker'
  1. Download Auxiliary Tools for Xcode, which includes PackageMaker
  1. Copy PackageMaker (it's an app bundle) to ` /Applications/ `

# Download Simian

Estimated Time: **1 minute**

Simian is available for download via Git:
  * Open Terminal and execute, ` git clone https://github.com/google/simian.git `

In the future, to update to newer releases in Git, run "git pull"

# Build and Test

Estimated Time: **1-5 minutes**

Change directory to the Git clone (e.g. ` cd simian `), where ` Makefile ` is present, and run:

> ` make test `

to build and run tests. Dependency problems will be shaken out in the beginning and should be automatically satisfied.

Your build is unlikely to work until ` make test ` completes with all tests passing.  When all the tests pass, your Python installation is OK and you can proceed.

For more on testing, please see the [Testing wiki](Testing).

# Obtain an App Engine instance

Estimated Time: **3-5 minutes**

  1. Download and install the latest App Engine SDK: http://code.google.com/appengine/downloads.html
    * If you're on a Mac, this will download a "launcher" bundle; make sure to install the command-line utilities when prompted on the first execution of the .app. If you skipped this and would like to later install the command-line utilities, you can click "GoogleAppEngineLauncher" -> "Make Symlnks..." in the OS X menu bar.
    * If you've recently updated your GoogleAppEngineLauncher you may need to do "Make Symlinks..." again.
  1. Visit http://appengine.google.com and click **Create Application** to create a new application, taking note of the Application Identifier and appid you chose.
    * It's highly recommended that you restrict access to your Google Apps domain under **Authentication Options**.
        * If you do this, then you must authorize the application by following [Configuring Google Apps to Authenticate on Appspot](https://cloud.google.com/appengine/articles/auth).
    * It's highly recommended that you keep the default of **High Replication** in **Storage Options**. For increased stability and uptime **do not** change this setting to the Master/Slave option.

# Configuration and App Engine deployment

Estimated Time: **5 minutes**

  1. Make configuration modifications in ` PWD/etc/simian ` per the [Configuration](Configuration) Wiki.
    * This includes editing ` PWD/etc/simian/settings.cfg `.
  1. To deploy to App Engine, run ` make release ` or ` make release_with_oauth `, which:
    * creates a bundle to upload to App Engine.
    * symlinks various Python dependencies in the bundle.
    * generates an application ID from ` PWD/etc/simian/settings.cfg ` `  domain  ` and `  subdomain  ` values, and updates ` gae_bundle/app.yaml ` accordingly.
    * compiles the JavaScript source using the Closure Compiler Service.
    * runs ` appcfg.py update gae_bundle/ ` to upload the bundle to App Engine.


## Setup Simian RSA Private Key and Public Cert

Estimated Time: **10-60 minutes**

It is critical that you populate your server with a RSA private key and its paired public cert for Simian to function.  This only needs to be done once, or whenever you wish to change certificates, not every time you deploy a server.

See the wiki section SimianAndCertificates for more information about certificates use and creation.

After creating your private key and certificates, visit the Admin Tools -> Config section of your Simian web UI to upload them to the server.  e.g. if your site is example.appspot.com: https://example.appspot.com/admin/config

If you need to re-populate a new Simian server certificate and key onto your Simian server see our [tips and tricks](TipsAndTricks#I_need_to_delete_my_server's_public_cert_and_private_key._I) wiki for more information.

# Packaging a Deployable Client

Estimated Time: **5 minutes**

If you've completed the above, you're ready to package a client for deployment.  Please see [PackagingDeployableClient](PackagingDeployableClient) for more information.
