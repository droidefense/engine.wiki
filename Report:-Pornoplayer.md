Here, you have all the information provided by the scan for **pornoplayer** sample:
Keep in mind that used version is under continuous development.

## Download sample

Analyzed sample is available for download at: 

[https://github.com/droidefense/test-apps/raw/master/pornoplayer2.apk](https://github.com/droidefense/test-apps/raw/master/pornoplayer2.apk).

Be aware that this sample is categorized as malware, so use it at your own risk.

## JSON report

Take into consideration the dynamic analysis, rule analysis and machine learning analysis results 
**are excluded** from json report due to the high amount number of lines of resulting file.

```json
{
  "scanTime": {
    "unitsName": "miliseconds",
    "units": "ms",
    "start": 1512486525500,
    "end": 1512486527090,
    "duration": 1590,
    "time": "00:00:01"
  },
  "sample": {
    "unpackingTechnique": "ZIP",
    "filename": "pornoplayer2.apk",
    "filesize": 12866,
    "crc32": "647ED5B4",
    "md5": "46A53F4A6637E2807D79102A6A937C2E",
    "sha1": "17144B0E95A07FFD5BD7C8E3BF95004FE5FE2305",
    "sha256": "4C558CD94B2EACFDCF973262721F3872842C4F53DB5D522375A19A05A521EDA0",
    "sha512": "98873E6D497477079F34B02742B59A79891BEF4AFA81F683EC8788507D15E2F34D5E9DFF2B8CD3AF2E9398A30E0E4A2E83A074FE0909E098A5233DA75FFFA841",
    "ssdeep": "192:OnFM7NeL9oAaaJ7SlKY14x1ldsF94z1zwTqlfGywE2wR8PuhQbelFuA:iM0horaLsFCzZwqgEjuGhQbc9",
    "beautyFilesize": "12,6 KB",
    "suspiciousWin32File": false,
    "androidDefaultFile": false,
    "extensionMatches": true,
    "extensionFromHeader": "ZIP",
    "extensionFromFilename": "APK",
    "mimetype": "application/zip",
    "description": "Zip archive data, at least v2.0 to extract"
  },
  "usedAnalyzers": [
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526317,
        "end": 1512486527087,
        "duration": 770,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "Droidefense scanner"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526318,
        "end": 1512486526330,
        "duration": 12,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "In-memory .apk unpacker"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526332,
        "end": 1512486526346,
        "duration": 14,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "In-memory .apk decoder"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526347,
        "end": 1512486526624,
        "duration": 277,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "Android static analysis"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526626,
        "end": 1512486526627,
        "duration": 1,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Android static plugin analysis"
    },
    {
      "risk": 0.0,
      "comms": 1,
      "steal": 0,
      "initialPermissionCount": 1,
      "interestingCount": 1,
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526628,
        "end": 1512486526630,
        "duration": 2,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "Droidefense privacy scan"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526631,
        "end": 1512486526631,
        "duration": 0,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Social Analysis"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486526632,
        "end": 1512486527058,
        "duration": 426,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": true,
      "name": "Android dynamic analysis"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486527058,
        "end": 1512486527059,
        "duration": 1,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Android dynamic plugin analysis"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486527059,
        "end": 1512486527061,
        "duration": 2,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "PSCout analysis"
    },
    {
      "ruleDir": {
        "path": "/home/sergio/Proyectos/data/engine/target/./lib/data/rules"
      },
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486527062,
        "end": 1512486527063,
        "duration": 1,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Droidefense rule engine"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486527063,
        "end": 1512486527086,
        "duration": 23,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Machine learning analysis"
    },
    {
      "timeStamp": {
        "unitsName": "miliseconds",
        "units": "ms",
        "start": 1512486527087,
        "end": 1512486527087,
        "duration": 0,
        "time": "00:00:00"
      },
      "status": "FINISHED",
      "executionSuccessful": false,
      "name": "Event Trigger Analysis"
    }
  ],
  "staticInfo": {
    "assetFiles": [],
    "libFiles": [],
    "rawFiles": [],
    "otherFiles": [
      {
        "filename": "icon.png",
        "filesize": 6417,
        "crc32": "DBB440B4",
        "md5": "48B484EFDA15439C01D7622F6DEC1CA8",
        "sha1": "4CA65904C1C8FFA244773242060D2C660711A832",
        "sha256": "AA09E9603947604C32B1EAC2E6CB6AA049617E1D3B99E84CFCE1CA0354EEED06",
        "sha512": "D0B4598FC4A35F9C152B2AE6AAE23680BAB0C6955B54E8779D09EB1BF13337D64933F1889E02EC07899752D906444615C2F2B2C4064A5306F93AB875E908B0A8",
        "ssdeep": "96:SxHO/kNraHnOn4F7hIqOd1N2Rs8/EJqcRfTaGIKZsGY551eSyyZ01pXDiLO:Sxum+On4F7zCtMOfTyhOyZ0XuLO",
        "beautyFilesize": "6,3 KB",
        "suspiciousWin32File": false,
        "androidDefaultFile": false,
        "extensionMatches": true,
        "extensionFromHeader": "PNG",
        "extensionFromFilename": "PNG",
        "mimetype": "image/png",
        "description": "PNG image, 72 x 72, 8-bit/color RGBA, non-interlaced"
      },
      {
        "filename": "main.xml",
        "filesize": 346,
        "crc32": "2B412E57",
        "md5": "9CA5B5D8507991542C35F1A42C17772D",
        "sha1": "26CAB1A9C5D387D1ED029D77E7059EF20326C853",
        "sha256": "1C8FAF2A76D5E67404133D2B81FC3580F6A3271539F6631E7ACB7BAB978E6AEB",
        "sha512": "BC54BF2162211D58C1D411760D8A37DFE9C99870CA71F603F012E95D10FA255C6AFC6014522B5569DE93FE2CCF59812FC9F16C2D9DC62F5742D93DC626809507",
        "ssdeep": "6:TMVBdLEXKXzAyiUzA7WpBd1XREeRvg4RvgW+1yAJhvgoE1hvgW+DhOhaEqmAy/K8:TMHdLrAyvASpBd1hNvggvgf1yALvgLhH",
        "beautyFilesize": "346,0 B",
        "suspiciousWin32File": false,
        "androidDefaultFile": false,
        "extensionMatches": true,
        "extensionFromHeader": "XML",
        "extensionFromFilename": "XML",
        "mimetype": "application/xml",
        "description": "XML 1 document text"
      },
      {
        "filename": "resources.arsc",
        "filesize": 952,
        "crc32": "68AAE2F9",
        "md5": "17669EEAA8156EC3BD00FAFE072A67FB",
        "sha1": "A54668B58EB5D3F064FF29249B7608AF7E590801",
        "sha256": "B02834DDA56D408B9C207214ABF213516BDE68A2BBC5E2C59C2A7C4F3042A82A",
        "sha512": "D65E00A7A1C02CB03E2271F8ABC8FD7AEF8E2BE044C0C3CE249ACAAB122638B0381DE9C183FA629CADC210E3F1561FBF969CE361F81BFA40EC4D7AF4FA8EC568",
        "ssdeep": "12:N6zZpl+0yhipSK16lJyAp1oYdY0MEQ0X2PcBdKE8mkXhPWt:sDlZy0ObsYd80XV",
        "beautyFilesize": "952,0 B",
        "suspiciousWin32File": false,
        "androidDefaultFile": false,
        "extensionMatches": false,
        "extensionFromFilename": "ARSC"
      },
      {
        "filename": "MANIFEST.MF",
        "filesize": 401,
        "crc32": "D613BA26",
        "md5": "6ED102E14F327B18D3D04F12EE3E3E99",
        "sha1": "8A97DFBC61AC585A7BDA130A5E1D9A1313B0D7E1",
        "sha256": "9DDA1EACCEF32BDC38EC7B6CD6BCAA31B1713E168A80CF8F08F8C16F3B97228C",
        "sha512": "5B727D9E6A2BE06826E07993E2C257BE4B970C0C92FBCCFEC6D4A7F4E676AEF5696D47D132978C175AF5322C0553214C6EFCECAC8DF7DB1B4A096F3C109C4007",
        "ssdeep": "12:1TtMTEMeHIAivDr4QIgBZskuj6YHOG4v2Hp9K9s:/MTEGnW+ZskumY+voX0s",
        "beautyFilesize": "401,0 B",
        "suspiciousWin32File": false,
        "androidDefaultFile": false,
        "extensionMatches": false,
        "extensionFromFilename": "MF"
      },
      {
        "filename": "CERT.SF",
        "filesize": 454,
        "crc32": "F23382BD",
        "md5": "DD489B84D60BAF7DB7E6DBF86124DB4F",
        "sha1": "269AD2559AAB27FE4999E72DEC13B1D8D87CC022",
        "sha256": "785B181A12D7E9896F1AC6AEF2BA6BFE1CE58ECFC00AF754928FA70847A366CB",
        "sha512": "4A1E8120558A270D560C954C4E0EE69378E682DE1BDC3B405F5F0504FD6203F14C64E7E4EAFDE9C2BBD5BDF3F48EBB033B3AC5497396A0AC1A643DF78C22FCC5",
        "ssdeep": "12:WMTErELfGsjHIw+qr4QIP3E/Xo96oU8caHImyn:WMTErELlk1qWP3E/NoWkImy",
        "beautyFilesize": "454,0 B",
        "suspiciousWin32File": false,
        "androidDefaultFile": false,
        "extensionMatches": false,
        "extensionFromFilename": "SF"
      }
    ],
    "defaultFiles": [],
    "certFile": {
      "filename": "CERT.RSA",
      "filesize": 776,
      "crc32": "A32D6A34",
      "md5": "EA052CD0EE52D1DE6E9EBE97D6B06CC8",
      "sha1": "63940C2D53A266517372157DAD4BEB35AAAB0098",
      "sha256": "60ECD7A5B2AAAB3FE6390970F7F502AFC52E400DEF2959DFD34FAD1BACFBAA3C",
      "sha512": "16DEF8952FBFCB12A324D22CF621FF4D6D74EF5EFB66F4CD0DF57966867C6BB1DDEBD5AA459675A23AC966912CEBD34C9E1EA8B63F37D59007181EEE4AFD3096",
      "ssdeep": "24:BHND03+SQNLLhtszy7DGoIV6CYQEr7sB7oRl:FN0O/Zd17Do4r7sB7o7",
      "beautyFilesize": "776,0 B",
      "suspiciousWin32File": false,
      "androidDefaultFile": false,
      "extensionMatches": false,
      "extensionFromFilename": "RSA"
    },
    "mainClassName": ".MoviePlayer",
    "numberOfDexFiles": 1,
    "certNumber": 1,
    "certificates": [
      {
        "seemsDebugCertificate": false,
        "version": 3,
        "subject": {
          "commonName": "Android Debug",
          "organizationalUnit": "",
          "organization": "Android",
          "locality": "",
          "stateOrProvinceName": "",
          "countryName": "US"
        },
        "subjectPrincipal": {
          "commonName": "Android Debug",
          "organizationalUnit": "",
          "organization": "Android",
          "locality": "",
          "stateOrProvinceName": "",
          "countryName": "US"
        },
        "signatureAlgorithm": "SHA1withRSA",
        "oid": "1.2.840.113549.1.1.5",
        "type": "X.509",
        "publicKeyAlgorithm": "RSA",
        "certType": "RSA Public key",
        "modulus": "104803838617344460585984569096388715612786606633785577430571547968422869072170457498903767527941071944868503492334086188342427873281653754292674206749744012081583380361204909393554589602448724777459731415271661896171456526578552054477984135600041527651615352980697716858831665888569890090080699935212208125667",
        "exponent": "65537",
        "validity": "365 DAYS",
        "issuer": {
          "commonName": "Android Debug",
          "organizationalUnit": "",
          "organization": "Android",
          "locality": "",
          "stateOrProvinceName": "",
          "countryName": "US"
        },
        "serialNumber": "1280143514",
        "beautifierString": "[\n[\n  Version: V3\n  Subject: CN\u003dAndroid Debug, O\u003dAndroid, C\u003dUS\n  Signature Algorithm: SHA1withRSA, OID \u003d 1.2.840.113549.1.1.5\n\n  Key:  Sun RSA public key, 1024 bits\n  modulus: 104803838617344460585984569096388715612786606633785577430571547968422869072170457498903767527941071944868503492334086188342427873281653754292674206749744012081583380361204909393554589602448724777459731415271661896171456526578552054477984135600041527651615352980697716858831665888569890090080699935212208125667\n  public exponent: 65537\n  Validity: [From: Mon Jul 26 12:25:14 WEST 2010,\n               To: Tue Jul 26 12:25:14 WEST 2011]\n  Issuer: CN\u003dAndroid Debug, O\u003dAndroid, C\u003dUS\n  SerialNumber: [    4c4d709a]\n\n]\n  Algorithm: [SHA1withRSA]\n  Signature:\n0000: 25 E4 C1 07 F4 F2 C0 4F   AB 2A 56 8E 90 DA 4A 8F  %......O.*V...J.\n0010: 06 A2 24 A8 5D CD 8C 5D   66 21 A3 BC 0B 37 8A F9  ..$.]..]f!...7..\n0020: DE 46 D9 8B C5 7F 7B 0A   7B 0F 75 C0 59 85 2E D4  .F........u.Y...\n0030: 5B 79 52 7A 33 45 2D 0D   52 56 4C 9D E6 63 13 8A  [yRz3E-.RVL..c..\n0040: F9 16 2D 5A 88 2F A2 22   A0 58 23 A9 89 7A 2C 11  ..-Z./.\".X#..z,.\n0050: 6D FA 00 95 2B 8E 9C C9   14 D7 65 2E 95 E3 06 67  m...+.....e....g\n0060: 63 C9 F4 36 68 02 56 F3   8A E2 34 DF 74 17 A3 98  c..6h.V...4.t...\n0070: 70 E5 93 02 E6 7D 37 5C   74 97 FB 40 23 0D FB A5  p.....7\\t..@#...\n\n]",
        "start": 1280143514000,
        "end": 1311679514000,
        "validtime": 31536000000,
        "startDate": "Jul 26, 2010 12:25:14 PM",
        "endDate": "Jul 26, 2011 12:25:14 PM"
      }
    ],
    "manifestInfo": {
      "notMapped": {
        "Xmlns": "http://schemas.android.com/apk/res/android"
      },
      "allFilters": [
        {
          "priority": 0,
          "action": [
            {
              "name": "android.intent.action.MAIN"
            }
          ],
          "categories": [
            {
              "name": "android.intent.category.LAUNCHER"
            }
          ],
          "data": []
        }
      ],
      "allMetadata": [],
      "packageName": "org.me.androidapplication1",
      "versionCode": 0,
      "platformBuildVersionCode": 0,
      "application": {
        "allowTaskReparenting": false,
        "allowBackup": false,
        "debuggable": false,
        "enabled": false,
        "hasCode": false,
        "hardwareAccelerated": false,
        "icon": "@7F020000",
        "isGame": false,
        "killAfterRestore": false,
        "largeHeap": false,
        "persistent": false,
        "restoreAnyVersion": false,
        "supportsRtl": false,
        "testOnly": false,
        "usesCleartextTraffic": false,
        "vmSafeMode": false,
        "activities": [
          {
            "allowEmbebbed": false,
            "allowTaskReparenting": false,
            "alwaysRetainTaskState": false,
            "autoRemoveFromRecents": false,
            "clearTaskOnLaunch": false,
            "configChanges": [],
            "enabled": false,
            "excludeFromRecents": false,
            "exported": false,
            "finishOnTaskLaunch": false,
            "hardwareAccelerated": false,
            "label": "PornoPlayer",
            "maxRecents": 0,
            "multiprocess": false,
            "noHistory": false,
            "relinquishTaskIdentity": false,
            "stateNotNeeded": false,
            "intentFilter": [
              {
                "priority": 0,
                "action": [
                  {
                    "name": "android.intent.action.MAIN"
                  }
                ],
                "categories": [
                  {
                    "name": "android.intent.category.LAUNCHER"
                  }
                ],
                "data": []
              }
            ],
            "metadata": [],
            "name": ".MoviePlayer"
          }
        ],
        "alias": [],
        "metadata": [],
        "services": [],
        "receivers": [],
        "providers": [],
        "libraries": []
      },
      "compatibleScreensList": [],
      "instrumentationList": [],
      "permissionList": [],
      "permissionGroupList": [],
      "permissionTreeList": [],
      "supportsGlTextureList": [],
      "supportsScreensList": [],
      "usesConfigurationList": [],
      "usesFeatureList": [],
      "usesPermissionList": [
        {
          "maxSdkVersion": 0,
          "name": "android.permission.SEND_SMS"
        }
      ],
      "usesPermissionSdk23List": [],
      "usesSdkList": []
    },
    "classNameWithPkgName": false,
    "filesNumber": 8,
    "foldersNumber": 0,
    "manifestFile": {
      "filename": "AndroidManifest.xml",
      "filesize": 617,
      "crc32": "51DBF76C",
      "md5": "F4C69704D8B4ADC5E266CECA7055FC73",
      "sha1": "5292A06704F4936257F9431FD6DBB0B9D77FC119",
      "sha256": "9FB8022DB859454D2C06568838F20E187B9F0781644A3FC709B41CCCEE76C8CF",
      "sha512": "BC3760DA38171BF6AB8B49AE89C2A2B430C9049996964AE158BC3C04C505F97AEE663997D5B1C3A8AE78C60C1E042FE5CF0072C45161282919A088AB6C9042CF",
      "ssdeep": "12:TMHdXRAyvASpBFc10AEUvrPBD5fxzgTsqvsBN60QGeFrNzJugEQGeyfFN0gYZcQE:2dXT/IQUjBpx0h4qnF/hyz0gYZH21",
      "beautyFilesize": "617,0 B",
      "suspiciousWin32File": false,
      "androidDefaultFile": false,
      "extensionMatches": true,
      "extensionFromHeader": "XML",
      "extensionFromFilename": "XML",
      "mimetype": "application/xml",
      "description": "XML 1 document text"
    },
    "dexFileReaded": true,
    "compatibilityWindow": {}
  },
  "staticInfoPlugins": [],
  "dynamicInfoPlugins": [],
  "internalInfo": {
    "entryPoints": [
      {
        "allowEmbebbed": false,
        "allowTaskReparenting": false,
        "alwaysRetainTaskState": false,
        "autoRemoveFromRecents": false,
        "clearTaskOnLaunch": false,
        "configChanges": [],
        "enabled": false,
        "excludeFromRecents": false,
        "exported": false,
        "finishOnTaskLaunch": false,
        "hardwareAccelerated": false,
        "label": "PornoPlayer",
        "maxRecents": 0,
        "multiprocess": false,
        "noHistory": false,
        "relinquishTaskIdentity": false,
        "stateNotNeeded": false,
        "intentFilter": [
          {
            "priority": 0,
            "action": [
              {
                "name": "android.intent.action.MAIN"
              }
            ],
            "categories": [
              {
                "name": "android.intent.category.LAUNCHER"
              }
            ],
            "data": []
          }
        ],
        "metadata": [],
        "name": ".MoviePlayer"
      }
    ],
    "dexContentList": {
      "strings": [
        "4161",
        "7132",
        "844858",
        "845785",
        "846006",
        "846978",
        "\u003cinit\u003e",
        "CREATE TABLE table1(was TEXT PRIMARY KEY)",
        "ContentURI",
        "DATABASE_NAME",
        "DATABASE_VERSION",
        "DROP TABLE IF EXISTS table1",
        "DataHelper.java",
        "Example",
        "I",
        "ILL",
        "INSERT",
        "J",
        "L",
        "LI",
        "LL",
        "LLLLLLLL",
        "Landroid/app/Activity;",
        "Landroid/app/PendingIntent;",
        "Landroid/content/Context;",
        "Landroid/database/Cursor;",
        "Landroid/database/sqlite/SQLiteDatabase$CursorFactory;",
        "Landroid/database/sqlite/SQLiteDatabase;",
        "Landroid/database/sqlite/SQLiteOpenHelper;",
        "Landroid/database/sqlite/SQLiteStatement;",
        "Landroid/os/Bundle;",
        "Landroid/telephony/SmsManager;",
        "Landroid/util/Log;",
        "Landroid/view/View;",
        "Landroid/widget/TextView;",
        "Ldalvik/annotation/EnclosingClass;",
        "Ldalvik/annotation/InnerClass;",
        "Ldalvik/annotation/MemberClasses;",
        "Ljava/lang/CharSequence;",
        "Ljava/lang/Object;",
        "Ljava/lang/String;",
        "Lorg/me/androidapplication1/DataHelper$OpenHelper;",
        "Lorg/me/androidapplication1/DataHelper;",
        "Lorg/me/androidapplication1/MoviePlayer;",
        "Lorg/me/androidapplication1/R$attr;",
        "Lorg/me/androidapplication1/R$drawable;",
        "Lorg/me/androidapplication1/R$layout;",
        "Lorg/me/androidapplication1/R$string;",
        "Lorg/me/androidapplication1/R;",
        "Lorg/media/player/DataHelper$OpenHelper;",
        "Lorg/media/player/DataHelper;",
        "Lorg/media/player/MoviePlayer;",
        "Lorg/media/player/R$attr;",
        "Lorg/media/player/R$drawable;",
        "Lorg/media/player/R$layout;",
        "Lorg/media/player/R$string;",
        "Lorg/media/player/R;",
        "MoviePlayer.java",
        "OpenHelper",
        "R.java",
        "TABLE_NAME",
        "Upgrading database, this will drop tables and recreate.",
        "V",
        "VL",
        "VLII",
        "VLLLI",
        "VLLLLL",
        "Z",
        "ZL",
        "[Ljava/lang/String;",
        "accessFlags",
        "app_name",
        "attr",
        "canwe",
        "close",
        "compileStatement",
        "context",
        "cursor",
        "db",
        "dh",
        "drawable",
        "dx427123",
        "equals",
        "execSQL",
        "executeInsert",
        "finish",
        "getDefault",
        "getString",
        "getWritableDatabase",
        "i",
        "icicle",
        "icon",
        "insert into table1(was) values (\u0027was\u0027)",
        "insertStmt",
        "isClosed",
        "layout",
        "m",
        "main",
        "mobimovie.db",
        "moveToFirst",
        "moveToNext",
        "name",
        "newVersion",
        "no",
        "oldVersion",
        "onCreate",
        "onUpgrade",
        "openHelper",
        "query",
        "result",
        "sendTextMessage",
        "setContentView",
        "setText",
        "string",
        "table1",
        "this",
        "tv",
        "value",
        "w",
        "was",
        "Подождите..."
      ],
      "types": [
        "I",
        "J",
        "Landroid/app/Activity;",
        "Landroid/app/PendingIntent;",
        "Landroid/content/Context;",
        "Landroid/database/Cursor;",
        "Landroid/database/sqlite/SQLiteDatabase$CursorFactory;",
        "Landroid/database/sqlite/SQLiteDatabase;",
        "Landroid/database/sqlite/SQLiteOpenHelper;",
        "Landroid/database/sqlite/SQLiteStatement;",
        "Landroid/os/Bundle;",
        "Landroid/telephony/SmsManager;",
        "Landroid/util/Log;",
        "Landroid/view/View;",
        "Landroid/widget/TextView;",
        "Ldalvik/annotation/EnclosingClass;",
        "Ldalvik/annotation/InnerClass;",
        "Ldalvik/annotation/MemberClasses;",
        "Ljava/lang/CharSequence;",
        "Ljava/lang/Object;",
        "Ljava/lang/String;",
        "Lorg/me/androidapplication1/DataHelper$OpenHelper;",
        "Lorg/me/androidapplication1/DataHelper;",
        "Lorg/me/androidapplication1/MoviePlayer;",
        "Lorg/me/androidapplication1/R$attr;",
        "Lorg/me/androidapplication1/R$drawable;",
        "Lorg/me/androidapplication1/R$layout;",
        "Lorg/me/androidapplication1/R$string;",
        "Lorg/me/androidapplication1/R;",
        "Lorg/media/player/DataHelper$OpenHelper;",
        "Lorg/media/player/DataHelper;",
        "Lorg/media/player/MoviePlayer;",
        "Lorg/media/player/R$attr;",
        "Lorg/media/player/R$drawable;",
        "Lorg/media/player/R$layout;",
        "Lorg/media/player/R$string;",
        "Lorg/media/player/R;",
        "V",
        "Z",
        "[Ljava/lang/String;"
      ],
      "descriptors": [
        "()J",
        "()Landroid/database/sqlite/SQLiteDatabase;",
        "()Landroid/telephony/SmsManager;",
        "()V",
        "()Z",
        "(I)Ljava/lang/String;",
        "(Landroid/content/Context;)V",
        "(Landroid/content/Context;Ljava/lang/String;Landroid/database/sqlite/SQLiteDatabase$CursorFactory;I)V",
        "(Landroid/database/sqlite/SQLiteDatabase;)V",
        "(Landroid/database/sqlite/SQLiteDatabase;II)V",
        "(Landroid/os/Bundle;)V",
        "(Landroid/view/View;)V",
        "(Ljava/lang/CharSequence;)V",
        "(Ljava/lang/Object;)Z",
        "(Ljava/lang/String;)Landroid/database/sqlite/SQLiteStatement;",
        "(Ljava/lang/String;)V",
        "(Ljava/lang/String;Ljava/lang/String;)I",
        "(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Landroid/app/PendingIntent;Landroid/app/PendingIntent;)V",
        "(Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;"
      ],
      "fieldClasses": [
        "org/me/androidapplication1/DataHelper",
        "org/me/androidapplication1/R$drawable",
        "org/me/androidapplication1/R$layout",
        "org/me/androidapplication1/R$string",
        "org/media/player/DataHelper",
        "org/media/player/MoviePlayer",
        "org/media/player/R$drawable",
        "org/media/player/R$layout",
        "org/media/player/R$string"
      ],
      "fieldTypes": [
        "I",
        "Landroid/content/Context;",
        "Landroid/database/sqlite/SQLiteDatabase;",
        "Landroid/database/sqlite/SQLiteStatement;",
        "Ljava/lang/Object;",
        "Ljava/lang/String;"
      ],
      "fieldNames": [
        "ContentURI",
        "DATABASE_NAME",
        "DATABASE_VERSION",
        "INSERT",
        "TABLE_NAME",
        "app_name",
        "context",
        "db",
        "icon",
        "insertStmt",
        "main"
      ],
      "methodClasses": [
        "android/app/Activity",
        "android/database/Cursor",
        "android/database/sqlite/SQLiteDatabase",
        "android/database/sqlite/SQLiteOpenHelper",
        "android/database/sqlite/SQLiteStatement",
        "android/telephony/SmsManager",
        "android/util/Log",
        "android/widget/TextView",
        "java/lang/Object",
        "java/lang/String",
        "org/me/androidapplication1/DataHelper",
        "org/me/androidapplication1/DataHelper$OpenHelper",
        "org/me/androidapplication1/MoviePlayer",
        "org/me/androidapplication1/R",
        "org/me/androidapplication1/R$attr",
        "org/me/androidapplication1/R$drawable",
        "org/me/androidapplication1/R$layout",
        "org/me/androidapplication1/R$string",
        "org/media/player/DataHelper",
        "org/media/player/DataHelper$OpenHelper",
        "org/media/player/MoviePlayer",
        "org/media/player/R",
        "org/media/player/R$attr",
        "org/media/player/R$drawable",
        "org/media/player/R$layout",
        "org/media/player/R$string"
      ],
      "methodTypes": [
        "()J",
        "()Landroid/database/sqlite/SQLiteDatabase;",
        "()Landroid/telephony/SmsManager;",
        "()V",
        "()Z",
        "(I)Ljava/lang/String;",
        "(Landroid/content/Context;)V",
        "(Landroid/content/Context;Ljava/lang/String;Landroid/database/sqlite/SQLiteDatabase$CursorFactory;I)V",
        "(Landroid/database/sqlite/SQLiteDatabase;)V",
        "(Landroid/database/sqlite/SQLiteDatabase;II)V",
        "(Landroid/os/Bundle;)V",
        "(Landroid/view/View;)V",
        "(Ljava/lang/CharSequence;)V",
        "(Ljava/lang/Object;)Z",
        "(Ljava/lang/String;)Landroid/database/sqlite/SQLiteStatement;",
        "(Ljava/lang/String;)V",
        "(Ljava/lang/String;Ljava/lang/String;)I",
        "(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Landroid/app/PendingIntent;Landroid/app/PendingIntent;)V",
        "(Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;"
      ],
      "methodNames": [
        "\u003cinit\u003e",
        "canwe",
        "close",
        "compileStatement",
        "equals",
        "execSQL",
        "executeInsert",
        "finish",
        "getDefault",
        "getString",
        "getWritableDatabase",
        "isClosed",
        "moveToFirst",
        "moveToNext",
        "onCreate",
        "onUpgrade",
        "query",
        "sendTextMessage",
        "setContentView",
        "setText",
        "w",
        "was"
      ]
    }
  },
  "dynamicInfo": {
    "matchedRules": []
  },
  "malwareResult": "UNKNOWN",
  "privacyResult": "SAFE",
  "overallResult": "UNKNOWN",
  "successfullDecompilation": false,
  "statistics": {
    "developerPackages": [
      "org.me.androidapplication1",
      "org.media.player"
    ],
    "realDeveloperPackages": [
      "org.me.androidapplication1",
      "org.media.player"
    ],
    "totalPackageCount": 2,
    "realDeveloperPackagesCount": 2,
    "developerClassList": [
      "org.media.player.DataHelper$OpenHelper",
      "org.media.player.R",
      "org.me.androidapplication1.R$string",
      "org.media.player.MoviePlayer",
      "org.media.player.R$layout",
      "org.media.player.DataHelper",
      "org.media.player.R$drawable",
      "org.media.player.R$attr",
      "org.me.androidapplication1.R$attr",
      "org.me.androidapplication1.DataHelper$OpenHelper",
      "org.me.androidapplication1.R",
      "org.media.player.R$string",
      "org.me.androidapplication1.R$drawable",
      "org.me.androidapplication1.R$layout",
      "org.me.androidapplication1.MoviePlayer",
      "org.me.androidapplication1.DataHelper"
    ],
    "realDeveloperClassList": [
      "org.media.player.MoviePlayer",
      "org.me.androidapplication1.MoviePlayer",
      "org.media.player.DataHelper",
      "org.me.androidapplication1.DataHelper"
    ],
    "realDeveloperInnerClassList": [
      "org.media.player.DataHelper$OpenHelper",
      "org.me.androidapplication1.DataHelper$OpenHelper"
    ],
    "totalClassCount": 16,
    "developerClassCount": 16,
    "realDeveloperClassCount": 4,
    "realDeveloperInnerClassCount": 2,
    "environment": {}
  },
  "summary": "No summary created yet!",
  "headerReaded": true,
  "correctUnpacked": true,
  "correctDecoded": true,
  "staticAnalysisDone": true,
  "dynamicAnalysisDone": true
}
```

## Flow diagram

Sample flow diagram is shown below:

![Pornoplayer Call Graph](https://user-images.githubusercontent.com/6706342/33611518-8b05a572-d9c6-11e7-8aba-9490ab27b241.png)

