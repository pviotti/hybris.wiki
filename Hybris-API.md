In this page is the pseudocode (written in a Python-like syntax) of the main Hybris APIs.  
For more accurate information we recommend you to have a look at the code.

**NB: this is a simplified and outdated representation of the algorithms used in Hybris (e.g. it does not take into account caching, erasure coding, encryption, etc).  
For more updated and accurate information, please examine the code.**

### put(key, value)
```python

def put(key, value):
    stat = Stat()
    md = MDS.tsRead(key, stat)
    if md == null:
        new_ts = Timestamp(0, get_client_id())
    else:
        new_ts = md.ts
        new_ts.inc(get_client_id())

    replicas = []
    for provider in KVS.providers:    # parallel execution, using Java's Callables and Futures
        try:
            KVS.put(provider, concat(key, new_ts), value)
            replicas.add(provider)
        except:
            pass
    
    if len(replicas) < t+1:
        # async. mark on MDS the "orphans" replicas for garbage collection
        raise Exception
    
    new_md = Metadata(new_ts, hash(value), replicas)
    try:
        znode_modified = MDS.tsWrite(key, new_md, stat.getVersion())
    except:                                     # concurrent write, or ZK failure
        # async. mark on MDS the "orphan" replicas for garbage collection
        raise Exception
    
    # if (znode_modified) async. mark on MDS "stale" replicas for garbage collection

```

### get(key)
```python

def get(key):
    md = MDS.tsRead(key)
    if md == null:
        return null
    
    for provider in KVS.providers:
    
        if provider not in md.replicas:
            continue;
        
        value = KVS.get(provider, concat(key, md.ts))

        if value != null:
            if hash(value) == md.hash:
                return value
            else:                    # hashes don't match, byzantine fault: let's try with other replicas
                continue
        else:                        # this could be due to a) byzantine replica or b) concurrent gc
            new_md = MDS.tsRead(key)
            if new_md != null:
                if new_md.ts > md.ts:   # it's because of concurrent gc
                    return read(key)    # trigger recursive read
                else:
                    continue            # it's because of a byzantine fault: let's try with other replicas
            else:
                return null             # the value does not exist anymore (concurrent gc)

    return null;                        # could not retrieve the value
```

### delete(key)
```python

def delete(key):
    md = MDS.tsRead(key)
    if md == null:
        return
    
    for provider in KVS.providers:
    
        if provider not in md.replicas:
            continue;

        KVS.delete(provider, concat(key, md.ts))

    MDS.delete(key)
```

----------

### MDS main APIs

 * ```boolean tsWrite(String key, Metadata md, int zkVersion)```
 * ```Metadata tsRead(String key, Stat stat)```
 * ```void delete(String key)```
 * ```List<String> list()```

### KVS main APIs

 * ```void put(CloudProvider provider, String kvsKey, byte[] value)```
 * ```byte[] get(CloudProvider provider, String kvsKey)```
 * ```void delete(CloudProvider provider, String kvsKey)```