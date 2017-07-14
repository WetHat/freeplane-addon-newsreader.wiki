For bugs not addressed in the _Known Issues_ section below please create a new [Issue](https://github.com/WetHat/freeplane-addon-newsreader/issues). 

If a particular channel causes a problem, please also attach following items to the issue:
* a copy of the failing channel's node (title, note) 
* the Freeplane log file:
  1. In Freeplane execute `Tools->Open user directory`
  2. In the _Explorer_ window that just opened, browse to the _logs_ directory
  3. attach the file _log.0_

If the error occured deep down in a hierachy of channel group nodes, you can locate
the failing channel by its special formatting and note text:

![Failing Channel](https://github.com/WetHat/freeplane-addon-newsreader/wiki/images/FailingChannel.png)

# Known Restrictions

* Currently supported formats: RSS, ATOM with utf-8 character encoded.
* Not redirection supported. Feed urls must directly point to the feed source.
* No authentication supported. Feeds must be publicly accessible

# Known Issues

## javax.net.ssl.SSLHandshakeException: Received fatal alert: handshake_failure on updating a news channel

> Most likely you do not have the _Java Cryptography Extension (JCE)_ installed. Please see [[Add-On Installation]]
> on how to install that and why it is needed after all.