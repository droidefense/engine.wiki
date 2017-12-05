# Sample execution logs

Checkout sample execution logs

```
--input /home/sergio/Descargas/pornoplayer2.apk -v --show


________               .__    .___      _____                            
\______ \_______  ____ |__| __| _/_____/ ____\____   ____   ______ ____  
 |    |  \_  __ \/  _ \|  |/ __ |/ __ \   __\/ __ \ /    \ /  ___// __ \ 
 |    `   \  | \(  <_> )  / /_/ \  ___/|  | \  ___/|   |  \\___ \\  ___/ 
/_______  /__|   \____/|__\____ |\___  >__|  \___  >___|  /____  >\___  >
        \/                     \/    \/          \/     \/     \/     \/ 


2017-12-05 15:34:34 TRACE [main] TRACE:13 - Loading Droidefense data structs...
2017-12-05 15:34:34 INFO  [main] INFO:27 - Execution base path is: ./engine/target
2017-12-05 15:34:34 INFO  [main] INFO:27 - System detected is Unix
2017-12-05 15:34:34 DEBUG [main] DEBUG:20 - Reading config file: ./engine/target/config/config.linux.json
2017-12-05 15:34:34 TRACE [main] TRACE:13 - Java whitelisted dataset length: 7716
2017-12-05 15:34:34 TRACE [main] TRACE:13 - Android whitelisted dataset length: 11261
2017-12-05 15:34:34 TRACE [main] TRACE:13 - Android support whitelisted dataset length: 436
2017-12-05 15:34:34 TRACE [main] TRACE:13 - Droidefense environment loaded!!
2017-12-05 15:34:34 TRACE [main] TRACE:13 - Building project
ERROR StatusLogger Log4j2 could not find a logging implementation. Please add log4j-core to the classpath. Using SimpleLogger to log to the console...
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Project ID:	4C558CD94B2EACFDCF973262721F3872842C4F53DB5D522375A19A05A521EDA0
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Droidefense general scan ---


2017-12-05 15:34:35 INFO  [main] INFO:27 - Unpacking .apk...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - [START] Unpacking...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	classes.dex
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	AndroidManifest.xml
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	res/drawable/icon.png
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	res/layout/main.xml
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	resources.arsc
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	META-INF/MANIFEST.MF
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	META-INF/CERT.SF
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 	META-INF/CERT.RSA
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Virtual file system created
2017-12-05 15:34:35 INFO  [main] INFO:27 - In-memory .apk decoder...
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /classes.dex
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Decoding file /AndroidManifest.xml
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /res/drawable/icon.png
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Decoding file /res/layout/main.xml
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /resources.arsc
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /META-INF/MANIFEST.MF
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /META-INF/CERT.SF
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Skipping /META-INF/CERT.RSA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Android static analysis ---


2017-12-05 15:34:35 INFO  [main] INFO:27 - 

Reading app metadata...

2017-12-05 15:34:35 ERROR [main] ERROR:40 - No content information is present for resources.arsc
2017-12-05 15:34:35 ERROR [main] ERROR:40 - No content information is present for MANIFEST.MF
2017-12-05 15:34:35 ERROR [main] ERROR:40 - No content information is present for CERT.SF
2017-12-05 15:34:35 ERROR [main] ERROR:40 - No content information is present for CERT.RSA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Android Manifest Parser ---


2017-12-05 15:34:35 INFO  [main] INFO:27 - 

Parsing AndroidManifest.xml...

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Running ManifestParser...
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Compiled with JAVA SDK v1.8
2017-12-05 15:34:35 TRACE [main] TRACE:13 - Max AndroidManifest.xml version supported: 23
droidefense.sdk.manifest.Manifest.setXmlns(java.lang.String)
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Android .so analysis ---


2017-12-05 15:34:35 INFO  [main] INFO:27 - [OK] Skipping native .so files analysis cause no native code found inside
2017-12-05 15:34:35 INFO  [main] INFO:27 - 

Parsing Android Certificate...

[
[
  Version: V3
  Subject: CN=Android Debug, O=Android, C=US
  Signature Algorithm: SHA1withRSA, OID = 1.2.840.113549.1.1.5

  Key:  Sun RSA public key, 1024 bits
  modulus: 104803838617344460585984569096388715612786606633785577430571547968422869072170457498903767527941071944868503492334086188342427873281653754292674206749744012081583380361204909393554589602448724777459731415271661896171456526578552054477984135600041527651615352980697716858831665888569890090080699935212208125667
  public exponent: 65537
  Validity: [From: Mon Jul 26 12:25:14 WEST 2010,
               To: Tue Jul 26 12:25:14 WEST 2011]
  Issuer: CN=Android Debug, O=Android, C=US
  SerialNumber: [    4c4d709a]

]
  Algorithm: [SHA1withRSA]
  Signature:
0000: 25 E4 C1 07 F4 F2 C0 4F   AB 2A 56 8E 90 DA 4A 8F  %......O.*V...J.
0010: 06 A2 24 A8 5D CD 8C 5D   66 21 A3 BC 0B 37 8A F9  ..$.]..]f!...7..
0020: DE 46 D9 8B C5 7F 7B 0A   7B 0F 75 C0 59 85 2E D4  .F........u.Y...
0030: 5B 79 52 7A 33 45 2D 0D   52 56 4C 9D E6 63 13 8A  [yRz3E-.RVL..c..
0040: F9 16 2D 5A 88 2F A2 22   A0 58 23 A9 89 7A 2C 11  ..-Z./.".X#..z,.
0050: 6D FA 00 95 2B 8E 9C C9   14 D7 65 2E 95 E3 06 67  m...+.....e....g
0060: 63 C9 F4 36 68 02 56 F3   8A E2 34 DF 74 17 A3 98  c..6h.V...4.t...
0070: 70 E5 93 02 E6 7D 37 5C   74 97 FB 40 23 0D FB A5  p.....7\t..@#...

]
2017-12-05 15:34:35 INFO  [main] INFO:27 - [OK] Skipping resource analysis
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Android static plugin analysis ---



2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:35 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/sttc/ManifestCheckerPlugin.class
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Executing external.plugins.collection.sttc.ManifestCheckerPlugin

2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:35 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/sttc/InsideAPKDetector.class
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Executing external.plugins.collection.sttc.InsideAPKDetector
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  InsideAPKDetector plugin FINISHED
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  InsideAPKDetector DETECTED 0 .apk files

2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:35 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/sttc/ELFDetectorPlugin.class
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Executing external.plugins.collection.sttc.ELFDetectorPlugin
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ELFDetectorPlugin plugin FINISHED
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ELFDetectorPlugin DETECTED 0 hidden (plain-text) ELF files

2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:35 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/sttc/SystemUIDDetectorPlugin.class
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Executing external.plugins.collection.sttc.SystemUIDDetectorPlugin
2017-12-05 15:34:35 TRACE [main] TRACE:13 -  SystemUIDDetectorPlugin plugin finished
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- RUNNING PLUGINS (DONE)---

2017-12-05 15:34:35 TRACE [main] TRACE:13 - 	Total permissions detected: 1
android.permission.SEND_SMS
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 	Total permissions detected: 1
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 		Communication: 1
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 		Data: 0
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 			Risk index: 0.0
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running social analysis ---


2017-12-05 15:34:35 TRACE [main] TRACE:13 - 

 --- Running Droidefense dynamic analysis ---


2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading DEX file header...
Checking Magic Number...
Magic Number appears to be valid!
Checking Header Adler32...
Header Adler32 appears to be valid!
Checking File signature...
File signature appears to be valid!
Checking File size...
File size appears to be valid!
Checking Header size...
Header size appears to be valid!
Checking Endian tag...
Endian tag appears to be valid!
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading DEX file data...
2017-12-05 15:34:35 INFO  [main] INFO:27 - Loading .dex contents...
2017-12-05 15:34:35 TRACE [main] TRACE:13 - .dex statistics done
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- SIMULATION START ---

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - WORKER: OpCodeCheckerWorker
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$string/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$layout/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/canwe()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/was()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$attr/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/canwe()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/was()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/onCreate()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/onUpgrade()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/onCreate()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/onUpgrade()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$attr/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$drawable/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/MoviePlayer/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/MoviePlayer/onCreate()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$drawable/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$string/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$layout/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/MoviePlayer/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/MoviePlayer/onCreate()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - WORKER: OpCodeCheckerWorker FINISHED!
2017-12-05 15:34:35 TRACE [main] TRACE:13 - OpCodeCheckerWorker execution time:	00:00:00 ( 1 ms )
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- SIMULATION FINISHED ---

2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- SIMULATION START ---

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Estimated node count: 
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 10 R nodes
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - WORKER: ReferencesResolverWorker
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$string/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/media/player/R$string
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$layout/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/media/player/R$layout
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$attr/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/media/player/R$attr
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$attr/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/me/androidapplication1/R$attr
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/media/player/R
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/me/androidapplication1/R
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/R$drawable/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/media/player/R$drawable
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$drawable/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/me/androidapplication1/R$drawable
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$string/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/me/androidapplication1/R$string
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/R$layout/<init>()

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Reading Android R references...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Class name detected as: org/me/androidapplication1/R$layout
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Android R references resolved!
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Number of references resolved: 6
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Remapping old files...
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Updating content of /AndroidManifest.xml
2017-12-05 15:34:35 TRACE [main] TRACE:13 - <?xml version="1.0" encoding="UTF-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="org.me.androidapplication1">
	<application android:icon="@drawable/icon">
		<activity android:label="PornoPlayer" android:name=".MoviePlayer">
			<intent-filter>
				<action android:name="android.intent.action.MAIN">
				</action>
				<category android:name="android.intent.category.LAUNCHER">
				</category>
			</intent-filter>
		</activity>
	</application>
	<uses-permission android:name="android.permission.SEND_SMS">
	</uses-permission>
</manifest>

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Updating content of /res/layout/main.xml
2017-12-05 15:34:35 TRACE [main] TRACE:13 - <?xml version="1.0" encoding="UTF-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android" android:orientation="portrait" android:layout_width="-1" android:layout_height="-1">
	" 
	<TextView android:layout_width="-1" android:layout_height="wrap_content" android:text="Hello Android from NetBeans">
	</TextView>
</LinearLayout>

2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - Remapping [OK]
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- SIMULATION FINISHED ---

2017-12-05 15:34:35 TRACE [main] TRACE:13 - 
--- SIMULATION START ---

2017-12-05 15:34:35 TRACE [main] TRACE:13 - Estimated node count: 
2017-12-05 15:34:35 TRACE [main] TRACE:13 - 16 developer nodes
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - WORKER: BasicControlFlowGraphWorker
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/<init>()

2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 ERROR [main] ERROR:40 - Could not find class on java SDK org/media/player/DataHelper
2017-12-05 15:34:35 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: org.media.player.DataHelper
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:35 ERROR [main] ERROR:40 - Could not find class on java SDK org/media/player/DataHelper$OpenHelper
2017-12-05 15:34:35 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: org.media.player.DataHelper$OpenHelper
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/canwe()

2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x23 new-array vA, vB, type@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x4D aput-object vAA, vBB, vCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x39 if-nez vAA, +BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x39 if-nez vAA, +BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1 move vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xF return vAA
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper/was()

2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/<init>()

2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 ERROR [main] ERROR:40 - Could not find class on java SDK org/me/androidapplication1/DataHelper
2017-12-05 15:34:35 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: org.me.androidapplication1.DataHelper
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:35 ERROR [main] ERROR:40 - Could not find class on java SDK org/me/androidapplication1/DataHelper$OpenHelper
2017-12-05 15:34:35 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: org.me.androidapplication1.DataHelper$OpenHelper
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x5B iput-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:35 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/canwe()

2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x23 new-array vA, vB, type@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x4D aput-object vAA, vBB, vCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:35 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x39 if-nez vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x39 if-nez vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x72 invoke-interface {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1 move vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xF return vAA
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper/was()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x54 iget-object vA, vB, field@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/<init>()

2017-12-05 15:34:36 ERROR [main] ERROR:40 - Could not find class on java SDK android/database/sqlite/SQLiteOpenHelper
2017-12-05 15:34:36 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: android.database.sqlite.SQLiteOpenHelper
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/onCreate()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/DataHelper$OpenHelper/onUpgrade()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x71 invoke-static {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/<init>()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/onCreate()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/DataHelper$OpenHelper/onUpgrade()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x71 invoke-static {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/MoviePlayer/<init>()

2017-12-05 15:34:36 ERROR [main] ERROR:40 - Could not find class on java SDK android/app/Activity
2017-12-05 15:34:36 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: android.app.Activity
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/media/player/MoviePlayer/onCreate()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6F invoke-super {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:36 ERROR [main] ERROR:40 - Could not find class on java SDK android/widget/TextView
2017-12-05 15:34:36 ERROR [main] ERROR:40 - java.lang.ClassNotFoundException: android.widget.TextView
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x71 invoke-static {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x35 if-ge vA, vB, +CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xD8 add-int/lit8 vx,vy,lit8
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x28 goto +AA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/MoviePlayer/<init>()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - 

Simulating behaviour of org/me/androidapplication1/MoviePlayer/onCreate()

2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x12 const/4 vA, #+B
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6F invoke-super {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xA move-result vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x38 if-eqz vAA, +BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x22 new-instance vAA, type@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x70 invoke-direct {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x71 invoke-static {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xC move-result-object vAA
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x1A const-string vAA, string@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x7 move-object vA, vB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x74 invoke-virtual/range {vCCCC .. vNNNN}, meth@BBBB
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0x6E invoke-virtual {vD, vE, vF, vG, vA}, meth@CCCC
2017-12-05 15:34:36 TRACE [main] TRACE:13 - DALVIK_0xE return-void
2017-12-05 15:34:36 DEBUG [main] DEBUG:20 - WORKER: BasicControlFlowGraphWorker FINISHED!
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 
--- SIMULATION FINISHED ---

2017-12-05 15:34:36 TRACE [main] TRACE:13 - 

 --- Running Droidefense dynamic plugin analysis ---


2017-12-05 15:34:36 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/dynmc/CryptoUsageDetectionPlugin.class
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Executing external.plugins.collection.dynmc.CryptoUsageDetectionPlugin

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Crypto API Usage Detection Plugin
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Looking for java crypto API usage descriptors...
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: javax/crypto/
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Found: 0.0
2017-12-05 15:34:36 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/dynmc/StringAnalyzerPlugin.class
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Executing external.plugins.collection.dynmc.StringAnalyzerPlugin

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:36 TRACE [main] TRACE:13 - String analyzer plugin
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########

	String analysis finish
2017-12-05 15:34:36 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/dynmc/UnusedOpcodePlugin.class
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Executing external.plugins.collection.dynmc.UnusedOpcodePlugin

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Unused Opcode Plugin
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Current DalvikInstruction set has 38 unused instructions
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Looking for unused instructions
2017-12-05 15:34:36 TRACE [main] TRACE:13 - ./engine/target/../lib/data/plugins/collection/dynmc/ReflectionUsageDetectionPlugin.class
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Executing external.plugins.collection.dynmc.ReflectionUsageDetectionPlugin

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########
2017-12-05 15:34:36 TRACE [main] TRACE:13 - Reflection usage detection plugin
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  ######## PLUGIN ########

2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Looking for reflection usage descriptors...
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: java/lang/ClassLoader
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: java/lang/Class
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: java/lang/reflect/Field
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: java/lang/reflect/Method
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Searching descriptor: java/lang/reflect/Constructor
2017-12-05 15:34:36 TRACE [main] TRACE:13 -  Found: 0
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 
--- RUNNING PLUGINS (DONE)---

2017-12-05 15:34:36 TRACE [main] TRACE:13 - 

 --- Running Droidefense psocut analysis ---


2017-12-05 15:34:36 TRACE [main] TRACE:13 - ---- Mapping method calls with permissions -----
android.permission.DUMP	android/database/sqlite/SQLiteDatabase.compileStatement
android.permission.DUMP	android/app/Activity.<init>
android.permission.INTERACT_ACROSS_USERS_FULL	android/app/Activity.onCreate
android.permission.INTERACT_ACROSS_USERS_FULL	android/widget/TextView.<init>
android.permission.DUMP	android/database/sqlite/SQLiteDatabase.query
android.permission.INTERACT_ACROSS_USERS_FULL	android/widget/TextView.setText
android.permission.DUMP	android/telephony/SmsManager.sendTextMessage
android.permission.DUMP	android/database/sqlite/SQLiteStatement.executeInsert
android.permission.DUMP	android/database/sqlite/SQLiteDatabase.execSQL
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 

 --- Running Droidefense rule droidefense.droidefense.om analysis ---


2017-12-05 15:34:36 TRACE [main] TRACE:13 - loading droidefense rules
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 	Current rules: 41
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 	Preparing to scan...
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 		Scanning...
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 	Collecting results...
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 	Rule scan done
2017-12-05 15:34:36 TRACE [main] TRACE:13 - 

 --- Running Droidefense ML analysis ---


2017-12-05 15:34:36 TRACE [main] TRACE:13 - Starting WEKA classifier...
2017-12-05 15:34:37 TRACE [main] TRACE:13 - WEKA classification done!
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Saving report file...
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Droidefense project finished
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Generating report template...
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Saving scan results...
2017-12-05 15:34:37 ERROR [main] ERROR:40 - IO Exception when saving file
2017-12-05 15:34:37 ERROR [main] ERROR:40 - droidefense.reporting.BeautifiedJSONReporter
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Generating .dot graph...
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Graph generated!!
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Sample analysis done.
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Droidefense scan finished
2017-12-05 15:34:37 TRACE [main] TRACE:13 - Exiting...

Process finished with exit code 0
```