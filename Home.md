Notes related to learning and understanding [ZAP's extension][ext] API.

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

Re-running w/ just `dist` recreates the API jar, FYI.

[ext]: https://github.com/zaproxy/zaproxy/wiki/ZapExtensions
[addon]: https://github.com/zaproxy/zaproxy/wiki/ZapAddOns
[addwiki]: https://github.com/zaproxy/zap-extensions/wiki/AddOnDevelopment
[addxml]: https://github.com/zaproxy/zap-extensions/blob/master/src/org/zaproxy/zap/extension/ZapAddOn.xml
[zap2091]: https://github.com/zaproxy/zaproxy/issues/2091
[zapapigo]: https://github.com/zaproxy/zap-api-go
