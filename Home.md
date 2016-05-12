Notes related to learning and understanding [ZAP's extension][ext] API.

An [add-on][addon] can contain an extension. It seems a standard JAR (w/ a .zap) extension should suffice, assuming it contains a [ZapAddOn.xml][addxml] file is at its top-level. This XML file declares the extension.

OK.

Now can I include the ZAP extension API as a Maven dep? [Not yet.][zap2091]. Hmm, so there's no clean way to refer to the API without building at least. The built ZAP API jar could be used...

[ext]: https://github.com/zaproxy/zaproxy/wiki/ZapExtensions
[addon]: https://github.com/zaproxy/zaproxy/wiki/ZapAddOns
[addwiki]: https://github.com/zaproxy/zap-extensions/wiki/AddOnDevelopment
[addxml]: https://github.com/zaproxy/zap-extensions/blob/master/src/org/zaproxy/zap/extension/ZapAddOn.xml
[zap2091]: https://github.com/zaproxy/zaproxy/issues/2091