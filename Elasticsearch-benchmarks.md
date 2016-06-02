### Summary 
Performed some benchmark tests on injecting FWJR data into an Elasticsearch instance hosted on a VM on the UNL cluster.

Specs:

- 8 Intel Haswell cores in 2 sockets, 4 MB L2 cache per core
- 58 GB memory
- Elasticsearch configured with one node, 5 shards per index, one replica


### Injection tests

Two different payloads were tested, either reading real fwjr samples from a copy of the mongodb, or generating dummy data from a sample by randomizing the time stamp and some of the string fields (see below for a code example). The data was read (or generated) before starting the injection to measure only the actual injection time without the time needed for reading or randomization. Chunk size for `helpers.bulk` is 1000, i.e. a bulk size of about 3–5 MB.

Some observations/results:

- Injection of 'real' data from mongodb ran at a rate of about 1000 docs/second (batches of 50'000 docs)
- Using `helpers.parallel_bulk` can speed this up further (up to about 1800 docs/second), depending on the number of threads (tried 4 or 8) and chunk sizes (tried 500, 1000, 2000)
- Injecting dummy data seems to run a bit faster, about 1600 docs/second on average (batches of 100'000 docs)
- Injection rate does not seem to diminish with the size of the index (tested up to about 1 million docs)
- Index size for 500'000 dummy documents is about 2.3 GB, almost exactly the size of the raw (formatted) json files used for injection (~4.5 kB/doc). Non-formatted json is about 3.6 kB per doc.
- During and immediately after injection, the index is about twice that size, but gets reduced within a few minutes
- CPU and memory usage of elasticsearch process did not increase significantly during the test, however there were other tasks running concurrently so this is to be taken with a grain of salt. Could repeat the tests in isolation to get more meaningful numbers.
- Data seemed to appear immediately indexed in the Kibana interface during injection. I.e. the data can be searched and visualized almost immediately after injection.


***

### Some code examples

Using `helpers.bulk` for injection:

```python
def helpers_bulk_syntax(doc, index_=_g_index_name,
                        type_='fwjr', action='index'):
    """See: http://elasticsearch-py.readthedocs.org/en/
            master/helpers.html#elasticsearch.helpers.bulk"""

    if _g_index_name is None:
        print "ERROR: create index first!"
        return None

    # Need to remove MongoDB '_id' field to avoid duplicate fields
    _id = doc.pop('_id', None)
    action = {
        '_op_type' : action, # 'index', 'update', 'create', 'delete'
        '_index'   : index_, # index name
        '_type'    : type_,
        '_source'  : doc # the actual document
    }
    # Add _id back in:
    if _id:
        action['_id'] = str(_id)

    return action

def inject_from_list(docs, es_handle):
    actions = (helpers_bulk_syntax(d, index_=_g_index_name) for d in docs)

    start_time = time.time()
    res = helpers.bulk(es_handle, actions, chunk_size=1000,
                       raise_on_error=False,
                       raise_on_exception=False)

    elapsed = time.time()-start_time
    print ("injected %d docs to elastic in %f seconds (%.2f docs/s)" % (
             res[0], elapsed, res[0]/elapsed))

    return res
``` 

Generating randomized dummy data:

```python
def random_string(length=100):
    chars =  'abcdefghijklmnopqrstuvwxyz'
    return ''.join(choice(chars) for _ in range(length))

def make_dummy(seed, day=date.today()):
    from copy import deepcopy
    from datetime import date, datetime, timedelta
    """
    Generates a dummy report from a seed (dict)
    Randomizes the LFN, timestamp, _id, and all error string
    in the steps array
    """
    dummy = deepcopy(seed)

    # Set timestamp to a random time of 'day'
    randtoday = (datetime(day.year, day.month, day.day) +
                 timedelta(seconds=randint(0, 60*60*24-1)))
    # Convert to unix time
    randts = time.mktime(randtoday.timetuple())
    dummy['meta_data']['ts'] = int(randts)

    # Remove _id to let ES create a new one
    dummy.pop('_id', None)

    # Randomize LFN field
    dummy['LFNArray'] = 'RAND'+ random_string(200)

    # Randomize string error fields
    for step in dummy['steps']:
        for ei, err in enumerate(step['errors']):
            for key,val in err.iteritems():
                if isinstance(val, basestring):
                    step['errors'][ei][key] = 'RAND'+random_string(len(val))
            break # one random field is enough

    return dummy
```