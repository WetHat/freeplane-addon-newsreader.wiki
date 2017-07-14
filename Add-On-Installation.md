# To install the _WetHat Newsreader_ add-on:
1. download the latest version from the [Releases](https://github.com/WetHat/freeplane-addon-newsreader/releases) page,
   or the Freeplane [Add-Ons (install)](https://www.freeplane.org/wiki/index.php/Add-ons) page.
2. follow the instructions in the _Installing and Add-On_ section of the [Add-Ons (install)](https://www.freeplane.org/wiki/index.php/Add-ons) page.
3. Since this add-on is still experimental, increase the number of Freeplane backups:
   1. In Freeplane go to `Tools->Preferences`
   2. Locate the _Automatic save_ section
   3. Increase the number of _Kept backup files_ to 5 or higher. This should give you some
      additional protection against data loss in the unlikely case that something dramatic happened.

# Java Cryptography Extension (JCE)

Some newsfeeds serve newsfeeds via SSL with encryption strengths which _out-of-the_ box Java does not handle (for legal reasons). 

To be able to read strongly encrypted feeds, the _Java Cryptography Extension (JCE)_ needs to be installed.
Installation is specific to the version of the Java Platform being used, with downloads available for:

* [Java 6](http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html)
* [Java 7](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)
* [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html)

To install _Java Cryptography Extension (JCE)_:

1. Download the _Java Cryptography Extension (JCE)_ for the Java runtime used to run Freeplane
2. **For Java 6**:
   1. Add below jars into `{JAVA_HOME}/jre/lib/ext`.
      1. bcprov-ext-jdk15on-154.jar
      2. bcprov-jdk15on-154.jar 
   2. Add property into `{JAVA_HOME}/jre/lib/security/java.security`:
      `security.provider.1=org.bouncycastle.jce.provider.BouncyCastleProvider`
   
   **For Java 7 & Java9**: Add all downloaded jars to `{JAVA_HOME}/jre/lib/security`

**Important Note**: Every time the Java runtime is upgraded, the _Java Cryptography Extension (JCE)_ has to be reinstalled
again. Thanks to the bright spark who came up with this legal garbage.