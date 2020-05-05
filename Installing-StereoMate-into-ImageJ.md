# Installing StereoMate into ImageJ

StereoMate can be installed into ImageJ either through the FIJI/ImageJ Update Site (recommended), or by building from the GitHub source code.


## Installing StereoMate through FIJI/ImageJ Update Site

Here are instructions to install the StereoMate plugin suite directly into FIJI/ImageJ via the Update Site mechanism.  This is the recommended route for users/non-developers, as this involves no compilation or dependency handling.


### 1. Install & Open FIJI/ImageJ

First ensure you have a working install of FIJI/ImageJ - follow the download instructions on its [homepage](https://fiji.sc).  Only FIJI/ImageJ hosts the Update Site mechanism for plugin installation.

Once installed, open FIJI/ImageJ.


### 2. Update FIJI/ImageJ

Before installing StereoMate, it is advised to update to the latest FIJI/ImageJ build.

1. Navigate to `Help > Update...` in the FIJI/ImageJ menu.
2. In the `ImageJ Updater` window, press `Apply changes` to update FIJI/ImageJ and all plugins.
3. The update will now run, followed by a prompt to restart FIJI/ImageJ, which should be followed.


### 3. Install StereoMate from its Update Site

To install the StereoMate suite, its Update Site must be added to the FIJI/ImageJ Updater, which then allows the plugin and all its dependencies to be downloaded.

1. Navigate to `Help > Update...` in the FIJI/ImageJ menu.  This should prompt that ImageJ is up to date.  Press OK.
2. Press `Manage update sites`.
3. Add update site... [need to figure this out after I have uploaded the TESTED StereoMate suite to ImageJ update site]


## Building from GitHub Source Code

StereoMate is built using Maven, and uses the parent POM for ImageJ plugins.  Therefore to build from source Maven should be installed.

To build from source:

1. Clone the GitHub repository to a suitable location on your system: `git clone https://github.com/stevenjwest/StereoMate.git`
2. Build using Maven - from Bash command line:
  1. CD into StereoMate repository: `cd /Path/to/git/StereoMate`
  2. Build with Maven using the clean and package goals: `mvn clean package`
  3. Once the build has complete, it should indicate success with:
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
3. The Maven Artefact is written to `StereoMate/target/stereo_mate-0.1.0.jar`, to install into FIJI/ImageJ this should be copied to the FIJI/plugins directory.

StereoMate has several external dependencies that must also be added to FIJI/ImageJ to run.  These dependencies are downloaded from Maven Central when StereoMate is built using the `mvn clean package` command.  In Linux-based systems, the dependencies are saved into the hidden `.m2` directory in the home directory.  The following JARs should be copied from the `.m2` directory into the `FIJI/plugins` directory:

```
AMDJ-1.0.1.jar				arpack_combined_all-0.1.jar		junit-4.12.jar
BTFJ-1.0.1.jar				core-lapack-0.1.jar			optimization-1.0.jar
COLAMDJ-1.0.1.jar			csparsej-1.1.1.jar			parallelcolt-0.10.0.jar
JKLU-1.0.0.jar				hamcrest-core-1.3.jar			stereo_mate-0.1.0-SNAPSHOT.jar
ParallelIterativeDeconvolution-1.11.jar	imagescience-3.0.0.jar			stereo_mate_settings
TransformJ_-4.0.0.jar			jplasma-1.2.0.jar
```

Note: The JARs will be located in sub-directories in `.m2`.

To keep these in one place, they may be put with the `stereo_mate.jar` file into a suitably named sub-directory in `FIJI/plugins` - such as `FIJI/plugins/stereomate`.