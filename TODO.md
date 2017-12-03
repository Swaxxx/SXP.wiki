* Fix dependencies conflict of bouncycastle when importing Web3j library.

JXTA library (used to establish peer-to-peer connection) is imported by the package ```com.kenai.jxse:jxse:2.7``` and depends of package ```bouncycastle:bcprov-jdk15:140```.

Web3j library (used to establish a connection with the Ethereum client Geth) is imported by the package ```org.web3j:core:3.1.1``` and depends of package ```org.bouncycastle:bcprov-jdk15on:1.54 -> 1.58```.

It can be verify by typing ```gradle dependencies --configuration runtime``` command, that gives the dependencies tree of the project (```gradle``` is replaced by ```gradlew``` on Windows).