# Eclipse ADT bundle builder

This project builds Eclipse including the [ADT plugin](https://tools.hana.ondemand.com/#abap). The result is a portable version of Eclipse including the ABAP development tools. This portable Version can be used by SAP developers to run their own Eclipse version from a folder, USB drive, or by Citrix admins to provide ADT in a Citrix environment.

## Current Eclipse release

![Eclipse 2026-9](images/R/splash.png)

## Build

The short version to get your version of Eclipse + ADT:

```sh
npm i
npm start
```

The resulting zip file eclipse-dist.zip in the folder ./dist is your (portable) Eclipse + ADT.

## Use case

SAP developers need as an IDE Eclipse with ADT to be able to develop (modern) SAP applications. Features like CDS or RAP are only available in ADT. The installation of ADT is, however, a manual task. Many times, this task is directed to the SAP developers. Meaning: the SAP developer is responsible of building his own IDE. In managed scenarios, where ADT is provided as a package and installed automtically on the developers laptop, the installations are many times outdated. The same holds true for Citrix environments. The bundling of Eclipse with ADT is a manual task. The people charged with this task do this not regularly, resulting in errors during builds and a long time between shipped ADT versions to the SAP developers. Too often, SAP developers have then work with an outdated ADT in Citrix or on their corporate computer. While Eclipse can be used to update ADT automatically, this often does not work due to proxy restrictions, specially in Citrix environments.

### Solution

The goal of this project is provide a tool that builds a ADT bundle on top of Eclipse. This should ereduce the manual work involved and allow companies to ship the latest ADT version fast to their SAP developers.

#### Scenario 1

Have a (automatic) build of Eclipse with ADT included that can be used by SAP developers. The resulting ADT bundle is mainly intended to be used on Citrix. It can also provided as an all-in-one bundle to SAP developers for their computers (laptops). With this, SAP developers do not need to build their own ADT via the "official" way of downloading Eclipse and adding ADT manually.
Windows Teams do not have to build their own ADT bundle manually and distribute it to SAP developer laptops. They can use this bundle; either as-is or as a starting point to add additional plugins.

#### Scenario 2

For Citrix environments, this bundle can be used to easily build a new ADT and provide it to SAP developers working on Citrix.

## Target platform

The target platform of the ADT bundle is: Windows

## Pre-requisites

The latest LTS release from Node.js should be used. As the build is for Windows, a node version manager (nvm) is recommended to install Node.js. Here are some information on how to install Node.js on Windows:

- https://learn.microsoft.com/de-de/windows/dev-environment/javascript/nodejs-on-windows
- https://github.com/coreybutler/nvm-windows#installation--upgrades

## Build information

The target is a Windows version of Eclipse and ADT. Therefore, a Windows computer is required to run the build. The build is done by the Eclipse P2 Director. The Eclipse Platform Runtime Binary is used as the foundation for the build.

- [P2 Director](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fp2_director.html)
- [Eclipse Download](https://www.eclipse.org/downloads/packages/)

The build is done by running a set of [GruntJS](https://www.gruntjs.com) plugins. The starting point of the build process is the downloaded Eclipse ZIP. As Eclipse is not offering a default download URL to get the latest version, the URL needs to be provided manually.

An example URL:

https://mirror1.hs-esslingen.de/Mirrors/eclipse//eclipse/downloads/drops4/R-4.41-202608281142/eclipse-platform-4.41-win32-win32-x86_64.zip

From the [download page of Eclipse](https://download.eclipse.org/eclipse/downloads/) select the latest released Eclipse version. Then select the Platform Runtime Binary for Windows.

![Example: Eclipse Platform Runtime Binary for Windows x84 64bit](images/Eclipse_Platform_Runtime_Binary.png)

Right click on the link to get the direct download link (for instance: https://www.eclipse.org/downloads/download.php?file=/eclipse/downloads/drops4/R-4.41-202608281142/eclipse-platform-4.41-win32-win32-x86_64.zip&mirror_id=1324)

![Download from mirror](images/download_link_mirror.png)

## Configuration

The project is delivered with the intention that no additional configuration is needed. Starting the build process will result in a portable Eclipse version ready to be used by SAP developers.

The build configuration can be adjusted by changing the used Eclipse version, or by changing the list of the installed plugins.

### Eclipse

The Eclipse download URL needs to be added as a parameter to the download task in the file Gruntfile.ks

```json
downloadfile: {
  options: {
    dest: './downloads',
    overwriteEverytime: true
  },
  files: {
    'eclipse.zip': 'https://mirror1.hs-esslingen.de/Mirrors/eclipse//eclipse/downloads/drops4/R-4.41-202608281142/eclipse-platform-4.41-win32-win32-x86_64.zip'
  }
},
```

### Plugins

The build will only add the ADT plugins. All available ADT plugins will be added, including e.g. the ones for WebDynpro ABAP development. The plugins to be installed are povided in the exec parameter:

```json
exec: {
  eclipse: {
    command: 'build\\eclipse\\eclipse.exe -application org.eclipse.equinox.p2.director -repository https://download.eclipse.org/releases/2026-09,https://tools.hana.ondemand.com/latest,https://sap.github.io/abap-cleaner/updatesite,https://fidley.github.io/ADTPluginsUpdateSite/UpdateSite/,https://leuc.de/abapquickfixs4c,https://download.eclipse.org/justj/jres/25/updates/release/latest,https://download.eclipse.org/mylyn/updates/release/latest -installIU com.sap.adt.tools.bopf.devedition.feature.group,com.sap.adt.core.devedition.feature.group,com.sap.adt.tools.hana.devedition.feature.group,com.sap.adt.wda.core.devedition.feature.group,com.sap.adt.pitools.tlf.devedition.feature.group,com.sap.adt.abapcleaner.feature.feature.group,com.abapblog.adt.quickfix.feature.feature.group,com.abapblog.adt.extension.feature.feature.group,de.leuc.adt.quickfix.feature.group,org.eclipse.justj.openjdk.hotspot.jre.minimal.stripped.feature.group,org.eclipse.mylyn.tasks.feature.feature.group,org.eclipse.mylyn.context.feature.feature.group,org.eclipse.mylyn.ide.feature.feature.group,org.eclipse.mylyn.wikitext.feature.feature.group -tag AddADT -destination .\\build\\eclipse -profile SDKProfile',
    stdout: true,
    stderr: true
  },
},
```

## Run build

The build is started by running:

```sh
npm i
npm start
```

The resulting file eclipse-dist.zip is stored in the folder dist.

## Detailed build information

The ADT bundle is created using the [Eclipse P2 Director application](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Fp2_director.html). The build process will instruct the p2 director appplication to connect to the Eclipse update site and to the ADT toooling site to resolve dependencies.

A latest Eclipse Platform Runtime Binary is used as the source for building the ADT bundle.
Eclipse Downloads: https://download.eclipse.org/eclipse/downloads/. Only the needed software as indicated by the plugins will be installed.

- Platform features:

![Installed platform features](images/Installed_platform_features.png)

- Installation details (example from 2026-09 release)

![Installation details](images/intallation_details.png)

### Eclipse installation

- Eclipse Update site: 2026-09 - https://download.eclipse.org/releases/2026-09
- Update site ADT https://tools.hana.ondemand.com/latest
- Update site ABAP Cleaner https://sap.github.io/abap-cleaner/updatesite
- Update site ABAP Quick Fix, Favorites, Commands https://fidley.github.io/ADTPluginsUpdateSite/UpdateSite/
- Update site Additional Quick Fixes S4 Conversion https://leuc.de/abapquickfixs4c
- Update site JustJ https://download.eclipse.org/justj/jres/25/updates/release/latest
- Update site Mylyn https://download.eclipse.org/mylyn/updates/release/latest

### ADT feature IDs

The following ADT tools / features will be installed:

- com.sap.adt.tools.bopf.devedition.feature.group
- com.sap.adt.core.devedition.feature.group
- com.sap.adt.tools.hana.devedition.feature.group
- com.sap.adt.wda.core.devedition.feature.group
- com.sap.adt.pitools.tlf.devedition.feature.group

## Java JRE

- org.eclipse.justj.openjdk.hotspot.jre.full.feature.group

## Additional ADT Plugins

The [DSAG ADT Guide / Leitfaden](https://1dsag.github.io/ADT-Leitfaden/plug-ins/open-source-adt-plugins/#eingabefeld-zur-ausf%C3%BChrung-von-transaktions-codes) lists several ADT plugins worth using. Some of those are added automatically to the ADT build. These are the plugins: ABAP Cleaner, ADT Extensions, Quick Fixes and Quick Fixes for S4 Conversion

### ABAP Cleaner

- com.sap.adt.abapcleaner.feature.feature.group

### ABAP Quick Fix

- com.abapblog.adt.quickfix.feature.feature.group

### ADT Extensions - Commands

- com.abapblog.adt.extension.feature.feature.group

### ABAP Quick Fixes S4 Conversion

- de.leuc.adt.quickfix.feature.group

### ABAP Favorites

- ABAP_Favorites_Feature_Project.feature.group

### Mylyn

See Mylyn [release page](https://download.eclipse.org/mylyn/updates/release/latest/index.html) for information about the features.

- Task List: org.eclipse.mylyn.tasks.feature.feature.group
- Task-Focused interface: org.eclipse.mylyn.context.feature.feature.group
- Connector Eclipse IDE: org.eclipse.mylyn.ide.feature.feature.group
- WikiText: org.eclipse.mylyn.wikitext.feature.feature.group

### (to be added)

(further add-ons)

- Further add-ons can be added manually. If you have a request to get an add-on added to the build process of the ADT bundle builder, please open an issue on the GitHub project page: https://github.com/tobiashofmann/adt-bundle-builder

The command to run Eclipse and install ADT is not run by GruntJS. Npm will run the command in a shell. This is because running the command from GruntJS resulted in performance problems or even crashed.

## Run individual build steps

The build runs several Grunt tasks.

```json
grunt.registerTask('1', ['clean:all']);
grunt.registerTask('2', ['mkdir:build']);
grunt.registerTask('3', ['downloadfile']);
grunt.registerTask('4', ['unzip']);
grunt.registerTask('5', ['zip']);
grunt.registerTask('6', ['clean:build']);
```

You can run them individually. Either by running npx grunt [[taskid]] like npx grunt 1 or using npm. Please note that Grunt is _not_ used to run the Eclipse packaging step. The shell is used for this.

```sh
npm run clean
npm run prepare
npm run download
npm run unzip
npm run shell
npm run zip
npm run cleanup
```

The time needed to install ADT on the Eclipse Platform Runtime Binary is only a few seconds.

![adt bundle build time](images/adt_bundle_build_time.png)

## Standalone command

Running the complete build process is not necessary. Given that an Eclipse version is available, the P2 director application can be run separately. The command used to add ADT to the Eclipse installation is given here. This is the same command used by the npm task.

p2 Director Application: **eclipsec.exe**

Command:

```sh
build\eclipse\eclipsec.exe -application org.eclipse.equinox.p2.director -repository https://download.eclipse.org/releases/2026-09,https://tools.hana.ondemand.com/latest,https://sap.github.io/abap-cleaner/updatesite,https://fidley.github.io/ADTPluginsUpdateSite/UpdateSite/,https://leuc.de/abapquickfixs4c,https://download.eclipse.org/justj/jres/25/updates/release/latest,https://download.eclipse.org/mylyn/updates/release/latest -installIU com.sap.adt.tools.bopf.devedition.feature.group,com.sap.adt.core.devedition.feature.group,com.sap.adt.tools.hana.devedition.feature.group,com.sap.adt.wda.core.devedition.feature.group,com.sap.adt.pitools.tlf.devedition.feature.group,com.sap.adt.abapcleaner.feature.feature.group,com.abapblog.adt.quickfix.feature.feature.group,com.abapblog.adt.extension.feature.feature.group,de.leuc.adt.quickfix.feature.group,ABAP_Favorites_Feature_Project.feature.group,org.eclipse.justj.openjdk.hotspot.jre.minimal.stripped.feature.group,org.eclipse.mylyn.tasks.feature.feature.group,org.eclipse.mylyn.context.feature.feature.group,org.eclipse.mylyn.ide.feature.feature.group,org.eclipse.mylyn.wikitext.feature.feature.group -tag AddADTBundle -destination .\\build\\eclipse -profile SDKProfile -destination .\\build\\eclipse -profile SDKProfile
```

## Eclipse Profiles

A profile can be provided to eclipsec.exe via parameter -profile: eclipsec.exe -profile SDKProfile. To get a list of available profiles that can be used for eclipsec.exe:

- Go to folder: eclipse\p2\org.eclipse.equinox.p2.engine\profileRegistry
- Each folder name is a profile.
- ![available eclipse profiles](images/eclipse_profiles.png)

Example: the available profile for a bare Eclipse Platform edition is SDKProfile