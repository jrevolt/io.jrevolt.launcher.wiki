# Install

Follow [Installation](Installation).

# First run

```
$ ~/.jrevolt/jrevolt.sh
```

A help screen like this should be printed:

```
Usage:
  java -jar jrevolt.jar [launcher-options] <artifact> [application-arguments]
  java -jar jrevolt.jar [launcher-options] <tool> [tool-options]
Artifact:
  <groupId>:<artifactId>:<version>[:<packaging>[:<classifier>[:<mainclass>]]]
  <file-path>
Tool:
  repository --id=<alias> --url=<URL> --username=<username>
  encrypt    --key --value
  decrypt    --key
  config             : Show configuration
  version            : Show version
Launcher Options:
  apphome            : Application home directory
  appname            : Application name
  defaults           : Comma-separated list of URLs specifying hierarchy of MvnLauncher
                       configuration files (*.properties)
  debug              : Enables debug output
  quiet              : Suppresses any output but errors
  statusLine         : Enables status line feedback. Use if the autodetection fails.
  cache              : Directory where all cached files are stored.
  showClasspath      : Dump actual classpath information when constructed.
  offline            : Switches to offline mode. No repository operations are performed
                       and the process relies on cache only.
  updateInterval     : Remote repostitory update interval [seconds]
  verify             : Set this to false to disable downloaded artifact SHA1 verification.
  ignoreCache        : When enabled, cache content is ignored and
                       all artifacts are downloaded again.
  failOnError        : Disable this if you want to try execution despite the errors.
  cacheFileProtocol  : Disable this to use the file-based repository directly
                       (instead of caching them)
  updateReleases     : Enable this to check for updates to released
                       (usually one-time download) artifacts.
  updateSnapshots    : Disable this to ignore snapshot updates.
  execute            : Disable this to only update the application and skip its execution.
  update             : Enable this to ignore cache expiration flags
                       and force updates checking.
  repository         : Name of the repository to use. Such repository must have
                       corresponding entry in your vault (created previously using
                       --MvnLauncher.save=true)
  url                : Maven repository URL
  username           : Maven repository authentication: username
  password           : Maven repository authentication: password
  save               : true
  artifact           : Artifact URI (group:artifact:version)
See:
  https://github.com/jrevolt/io.jrevolt.launcher/wiki/About
  https://github.com/jrevolt/io.jrevolt.launcher/wiki/Getting-Started
  https://github.com/jrevolt/io.jrevolt.launcher/wiki/Reference
Generate Certificate and Private Key for sensitive data encryption:
  $ mkdir ~/.jrevolt
  $ openssl genrsa | openssl pkcs8 -topk8 -nocrypt -out ~/.jrevolt/vault.key
  $ subject="/CN=$(whoami)@$(hostname)/OU=MyDepartment/O=MyOrganization/L=MyLocation/C=US"
  $ openssl req -new -x509 -days 1095 -subj "$subject" -key ~/.jrevolt/vault.key -out ~/.jrevolt/vault.crt
```

# Checking Version

```
$ ~/.jrevolt/jrevolt.sh version
```

Output:

```
JRevolt Launcher (0.1.0.RELEASE, Fri Oct 30 10:49:54 CET 2015)
```

# Updating

```
$ ~/.jrevolt/update.sh
```

Output:

```
Updating scripts  ... OK
Updating binaries ... OK
Current version   ... JRevolt Launcher (0.1.0.RELEASE, Fri Oct 30 10:49:54 CET 2015)
```

# Checking Configuration

```
$ ~/.jrevolt/jrevolt.sh config
```

Output:

```
[INF] JRevolt Launcher (0.1.0.RELEASE, Fri Oct 30 10:49:54 CET 2015)
[DBG] JRevolt Launcher configuration:
[DBG] - jrevolt.launcher.apphome         : /usr/java/jdk1.8.0_66/jre
[DBG] - jrevolt.launcher.appname         : JavaApp
[DBG] - jrevolt.launcher.defaults        : file:jrevolt.properties,file:///${jrevolt.launcher.apphome}/${jrevolt.launcher.appname}.properties,file:///${jrevolt.launcher.apphome}/jrevolt.properties,file:////home/patrik/.jrevolt/defaults.properties,file:///etc/jrevolt/defaults.properties,classpath:META-INF/jrevolt/defaults.properties,classpath:META-INF/io.jrevolt.launcher/defaults.properties
[DBG] - jrevolt.launcher.repositories    : central,jrevolt
[DBG] - jrevolt.launcher.cache           : /home/patrik/.jrevolt/cache
[DBG] - jrevolt.launcher.delegate        : false
[DBG] - jrevolt.launcher.debug           : true
[DBG] - jrevolt.launcher.quiet           : false
[DBG] - jrevolt.launcher.ansi            : true
[DBG] - jrevolt.launcher.offline         : false
[DBG] - jrevolt.launcher.verify          : false
[DBG] - jrevolt.launcher.ignoreCache     : false
[DBG] - jrevolt.launcher.failOnError     : true
[DBG] - jrevolt.launcher.updateReleases  : false
[DBG] - jrevolt.launcher.updateSnapshots : true
[DBG] - jrevolt.launcher.execute         : true
[DBG] - jrevolt.launcher.update          : true
[DBG] - jrevolt.launcher.updateInterval  : P1D
[DBG] - jrevolt.launcher.skipDownload    : false
[DBG] - jrevolt.launcher.resolvers       : 4
[DBG] - jrevolt.launcher.downloaders     : 3
[DBG] - jrevolt.launcher.retries         : 3
```

# TODO
 - run simple app (springboot+jrevolt)
 - run legacy app (executable springboot app)
 - configuring repositories
 - using vault for repository passwords
 - ...

