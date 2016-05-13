Notes related to learning and understanding [ZAP's extension][ext] API.

## Setup

* Created a new Eclipse environment via Oomph (zap-mars)
* Followed the directions on how to [build ZAP][zapbuild]
* Set the default JRE to 1.7

[zapbuild]: https://github.com/zaproxy/zaproxy/wiki/Building#eclipse---quick-set-up

## Approach

An [add-on][addon] can contain an extension. It seems a standard JAR (w/ a .zap) extension should suffice, assuming it contains a [ZapAddOn.xml][addxml] file is at its top-level. This XML file declares the extension.

OK.

Now can I include the ZAP extension API as a Maven dep? [Not yet.][zap2091]. Hmm, so there's no clean way to refer to the API without building at least. The built ZAP API jar could be used...

## Build API

### Try 1: fail

* Right-click on `zaproxy/build/build.xml` &rarr; `Run As` &rarr; `2 Ant Build...`
* Select only `generate-apis` build target and click `Run` results in:

```
     [java] Generating /Users/jonpasski/git/zaproxy/php/api/zapv2/src/Zap/ForcedUser.php
     [java] Generating /Users/jonpasski/git/zaproxy/php/api/zapv2/src/Zap/Script.php
     [java] Generating /Users/jonpasski/git/zaproxy/php/api/zapv2/src/Zap/Stats.php
     [java] Generating /Users/jonpasski/git/zaproxy/../zap-api-go/zap/acsrf.go
     [java] Exception in thread "main" java.io.FileNotFoundException: ../zap-api-go/zap/acsrf.go (No such file or directory)
     [java] 	at java.io.FileOutputStream.open0(Native Method)
     [java] 	at java.io.FileOutputStream.open(FileOutputStream.java:270)
     [java] 	at java.io.FileOutputStream.<init>(FileOutputStream.java:213)
     [java] 	at java.io.FileOutputStream.<init>(FileOutputStream.java:162)
     [java] 	at java.io.FileWriter.<init>(FileWriter.java:90)
     [java] 	at org.zaproxy.zap.extension.api.GoAPIGenerator.generateGoComponent(GoAPIGenerator.java:79)
     [java] 	at org.zaproxy.zap.extension.api.GoAPIGenerator.generateGoFiles(GoAPIGenerator.java:69)
     [java] 	at org.zaproxy.zap.extension.api.GoAPIGenerator.main(GoAPIGenerator.java:291)
     [java] Java Result: 1
BUILD SUCCESSFUL
Total time: 2 seconds
```
OK, so it seems the API repositories need to be included? Well, what the bloody fuck? Looking at [that repo][zapapigo] doesn't show any files whatsoever. 

### Try 2: master vs. develop works

ZAP has a `master` branch that contains the latest shipped release (yay!). Switching to that branch and redoing the steps doesn't help (boo!). However, the `compile` target works (didn't in `develop`). Cool! Alright, tried `dist` and `dist-with-source`. These worked too. I now see a ZAP API jar (build/zap/zap-api-2.4-v7.jar). I see dead jars...

Re-running w/ just `dist` recreates the API jar, FYI. But, use `dist-with-source` for Eclipse :)

## Local Maven Project: In progress...

Rough idea:
* Create a skeleton Maven project.
* ["Install"][sorepo] the ZAP API jar into a local repo within the skeleton Maven project.
* Copy / create a `ZapAddOn.xml` file and put into `src/main/resources`.
* Build the add-on and [rename it][somvnrename] to `blahblah.zap`.
* Copy the add-on to my locally installed ZAP `plugin` directory and test.

Note: there doesn't seem to be any way to dynamically include the add-on via the GUI. (It can be uninstalled.) So we'll see what the copy does :-/

### Create the Skeleton

* `File` &rarr; `New` &rarr; `Other...` &rarr; `Git` &rarr; `Git repository`: ~/git/jonpasski/zap-tutorial
* `File` &rarr; `New` &rarr; `Other...` &rarr; `Maven` &rarr; `Maven Project` ... point to above directory

### Install ZAP API into Project

* `mvn install:install-file -DlocalRepositoryPath=repo -DcreateChecksum=true -Dpackaging=jar -Dfile=/Users/jonpasski/git/zaproxy/build/zap/zap-api-2.4-v7.jar -DgroupId=org.owasp.zap -DartifactId=zap-api -Dversion=2.4.7`
* Updated pom.xml:

```xml
  <repositories>
    <repository>
      <id>repo</id>
      <url>file://${project.basedir}/repo</url>
    </repository>
  </repositories>
  <dependencies>
    <dependency>
      <groupId>org.owasp.zap</groupId>
      <artifactId>zap-api</artifactId>
      <version>2.4.7</version>
    </dependency>
  </dependencies>
```

### Create Extension

* Created a class and extended... wait! I don't see the abstract extension class...

**UGH** This zap-client-api is not the jar I seek...

OH LOL:

```
copy-source-to-build:
     [copy] Copying 1052 files to /Users/jonpasski/git/zaproxy/build/build
      [jar] Building jar: /Users/jonpasski/git/zaproxy/build/zap/${zap.jar}
...
      [jar] Building jar: /Users/jonpasski/git/zaproxy/build/zap/zap-api-2.4-v7.jar
```

* Renamed `${zap.jar}` to zap.jar
* Deleted the previous repo directory
* Installed it via the maven command: `mvn install:install-file -DlocalRepositoryPath=repo -DcreateChecksum=true -Dpackaging=jar -Dfile=/Users/jonpasski/git/zaproxy/build/zap/zap.jar -DgroupId=org.owasp.zap -DartifactId=zap-api -Dversion=2.4.3`
* Updated `pom.xml`

OK, I can now see `org.parosproxy.paros.extension.ExtensionAdaptor` in my build path, schweet.

* Created a class that extends the `ExtensionAdaptor` abstract class.

### XML

* Copied `zap-extensions/src/org/zaproxy/zap/extension/ZapAddOn.xml` to `src/main/resources` and edited:

```xml
<zapaddon>
	<name>ZAP tutorial</name>
	<version>1</version>
	<semver>0.0.1</semver>
	<description>Super long ZAP tutorial description</description>
	<author>Jon Passki</author>
	<url>https://github.com/jonpasski/zap-tutorial</url>
	<extensions>
		<extension>us.passki.tutorial.zap.TutorialExtension</extension>
	</extensions>
</zapaddon>
```

### Rename Artifact

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <version>2.6</version>
  <configuration>
      <!-- https://github.com/zaproxy/zaproxy/wiki/ZapAddOns
      <id>-<status>-<version>.zap
      <id> is a unique identifier which should match the package the add-on is implemented in
      <status> is an indication of how mature the add-on is: alpha, beta or release
      <version> is an integer which increments with each new released version
       -->
    <finalName>tutorial-alpha-1.zap</finalName>
  </configuration>
</plugin>
```

### Build

```
[INFO] Building jar: /Users/jonpasski/git/jonpasski/zap-tutorial/target/tutorial-alpha-1.zap.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```

Hmm, it's ending in `.jar` not `.zap`. Manually renaming for now.

### Install

OK, copied to my ZAP plugin directory (along w/ the other `.zap` files). Managing the Add-ons didn't show the plugin. Hmm, restarting didn't seem to do anything either :(

Well, what the fuck?

```
grep tutorial ~/Library/Application\ Support/ZAP/zap.log
2016-05-12 19:08:28,824 [ZAP-BootstrapGUI] DEBUG AddOnCollection - Found addon tutorial version 1
2016-05-12 19:08:28,864 [ZAP-BootstrapGUI] DEBUG AddOnLoader - Can't load add-on ZAP tutorial because of ZAP version constraints; Not before= Not from= Current Version=2.4.3
```

Well, that explains things :)

* Added `<not-before-version>2.4.0</not-before-version>` to the ZAP XML file...
* Re-ran and saw this in the log:

```
2016-05-12 19:15:29,826 [ZAP-BootstrapGUI] DEBUG AddOnCollection - Found addon tutorial version 1
2016-05-12 19:15:30,266 [ZAP-BootstrapGUI] DEBUG ExtensionFactory - Unordered extension us.passki.tutorial.zap.TutorialExtension
2016-05-12 19:15:35,074 [ZAP-BootstrapGUI] INFO  ExtensionLoader - Initializing us.passki.tutorial.zap.TutorialExtension
```

And was able to view it in the UI via the Manage Add-on button, whoop!

## Other Lessons Learned

* The ZAP download comes with a suitable JAR file, so no need for the source.

# Summary

OK, got dirty with ZAP extensions by creating a stand-alone maven project that could be deployed to ZAP. There are some minor quirks still, but all in all, the add-on seems doable. Sadly, it seems ZAP needs to be restarted for it to work, so unit test the fuck out of the add-on / extension. But at least I don't need to fork the repo and hook the extension into their build system :D


[ext]: https://github.com/zaproxy/zaproxy/wiki/ZapExtensions
[addon]: https://github.com/zaproxy/zaproxy/wiki/ZapAddOns
[addwiki]: https://github.com/zaproxy/zap-extensions/wiki/AddOnDevelopment
[addxml]: https://github.com/zaproxy/zap-extensions/blob/master/src/org/zaproxy/zap/extension/ZapAddOn.xml
[zap2091]: https://github.com/zaproxy/zaproxy/issues/2091
[zapapigo]: https://github.com/zaproxy/zap-api-go
[sorepo]: http://stackoverflow.com/a/7623805
[somvnrename]: http://stackoverflow.com/a/14490656