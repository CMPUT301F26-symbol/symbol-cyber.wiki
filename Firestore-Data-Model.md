<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Firestore Data Model</span></h1><h2><span>1. Overview</span></h2><p><span>Symbol Campsite uses Google Firebase Cloud Firestore, a NoSQL document database, to store application data. Firestore organizes information into collections containing documents, with each document storing fields and values.</span></p><p><span>The database structure is based on the project's CRC cards and Kotlin classes.</span></p><h3><span>Firebase Configuration</span></h3>
Property | Value
-- | --
Firebase Project | symbol-campsite
Database | Cloud Firestore
Edition | Standard
Database ID | (default)
Location | Toronto, Canada
Android Package | com.example.code
Firebase Plan | Spark

<h3><span>Example Document</span></h3><p><strong><span>Document ID:</span></strong><span> </span><code><span>owner_001</span></code></p><pre><code><span>{
  "userId": "user_002",
  "deviceId": "device_002",
  "campsiteIds": ["camp_001"],
  "lotteryIds": []
}</span></code></pre><p><span>The </span><code><span>campsiteIds</span></code><span> and </span><code><span>lotteryIds</span></code><span> arrays are additional persistence fields. They are not directly declared as properties in the current Kotlin class.</span></p><p><span>The CampsiteOwner class references the </span><code><span>User</span></code><span> class and verifies whether the associated user can access the </span><code><span>CAMPSITE_OWNER</span></code><span> role.</span></p><p><span>The class also defines methods for registering campsites, creating lotteries, managing winner counts, rejecting reservations, and communicating with entrants. Most of these methods currently contain commented-out implementation</span></p></body></html><!--EndFragment-->
</body>
</html>