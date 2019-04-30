**This API was added in libtrace 4.0.7**

On this page, we attempt to explain how libtrace can be used to explore meta-data that is either attached to packets or included in the packet stream as separate records.

Note that only a handful of formats support this type of meta-data (most notably pcap-ng and ERF).

### What is meta-data?
In the packet capture context, meta-data is often used to record information about the process that was used to conduct the packet capture which may either provide useful insight to help interpret certain observed behaviours in the capture or simply act as a form of historical documentation. Meta-data can also be used to annotate packet traces to add extra context to particular events or tag interesting packets with extra notes. While this data exists alongside the conventional captured packets in a trace, it does not make sense to read, write, or extend the meta-data using the existing libtrace API functions -- instead, we need new methods and approaches to allow users to interact with this information (which may or may not be valuable for their particular analysis needs).

### Meta-data within Libtrace
Firstly, there is an important distinction to make with regard to meta-data. Some meta-data is directly attached to a specific captured packet itself, i.e. it is included within the capture formatting the encapsulates the captured packet. This type of meta-data is currently not supported by our API, although this will probably be added in the near future. The more common type of meta-data is stored within separate records alongside the captured packets and this is what the current API is engineered towards.

To simplify things for downstream developers using the libtrace API, the separate meta-data records are delivered to users as instances of the `libtrace_packet_t` structure. This means that the user doesn't need to worry when writing code if the next item read from an input source is a packet or a meta-data record; you can call packet-level operations on a meta-data record and have it return an appropriate NULL result and vice-versa for calling meta-data analysis functions on a captured packet. As long as you have good error detection in your code (which you should have regardless) then the appearance of meta-data records in your packet stream should cause no problems.

### Disabling meta-data
Having said that, there may be situations where you never need or want to have a meta-data record be returned to you by a libtrace read function such as `trace_read_packet()`. If this is the case, we have added a `trace_config()` option called `TRACE_OPTION_DISCARD_META` which, if set to a non-zero value prior to calling `trace_start()`, will cause all meta-data records to be automatically discarded.

### Meta-data in parallel libtrace
In parallel libtrace, we decided to deal with meta-data slightly differently. In single-threaded libtrace, meta-data records and captured packets are read and provided to the user via the same function (i.e. `trace_read_packet()`). In parallel libtrace, the callback model that we use allows us to separate the processing into two distinct callbacks: one for [[conventional packets | Parallel-Libtrace-HOWTO:-Packet-Callback]] and one for [[meta-data records | Parallel-Libtrace-HOWTO:-Meta-Packet-Callback]]. This means that you should never receive a meta-data record in your regular packet callback; the meta packet callback will be invoked instead, so your callback code ends up being a bit simpler and tidier.

