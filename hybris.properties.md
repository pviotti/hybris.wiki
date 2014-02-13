
This page lists and explains the various configuration options available in ``hybris.properties``.  

Property | Type | Meaning
--- | --- | --- 
``hybris.f`` | integer | number of faulty clouds to tolerate
``hybris.clientid``| string| ID of the client; if omitted it will randomly generate one
``hybris.timeoutwrite``| integer| timeout for write operations [s]
``hybris.timeoutread``| integer| timeout for read operations [s]
``hybris.gc``| boolean ("false" or "true")| enables the garbage collection mechanisms
``hybris.cache``| boolean ("false" or "true")| enables caching
``hybris.cache.address``| string (e.g. "127.0.0.1:11211")| memcached server address
``hybris.cache.exp``| integer| expriring timeout for memcached objects [s]
``hybris.cache.policy``| string (i.e. "onwrite" or "onread")| caching policy  
``hybris.crypto``| boolean ("false" or "true")| enables data encryption
``hybris.mds.address``| string (e.g. "127.0.0.1:2181")| ZooKeeper address
``hybris.mds.root``| string| ZooKeeper Hybris' root container (automatically created if it doesn't exist)
``hybris.kvs.root``| string| clouds Hybris' root container (automatically created if it doesn't exist)
``hybris.kvs.latencytestonstartup``| boolean ("false" or "true")| enables latency tests and ranking on startup
``hybris.kvs.accountsfile``| string (e.g. "accounts.properties")| clouds accounts settings file