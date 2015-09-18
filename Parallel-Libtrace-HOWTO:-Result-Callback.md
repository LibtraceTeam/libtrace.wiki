The result callback is invoked for each result that reaches the reporter thread. In our example, this should collate all of the results together, using the counters contained in our thread local storage.

```
static void per_result(libtrace_t *trace, libtrace_thread_t *sender,
        void *global, void *tls, libtrace_result_t *result) {

    struct udpresult *u;
    uint64_t key;
    struct counters *collated;

    /* We only want to handle results containing our user-defined
     * structure. Check result->type to see what type of result this is.
     */
    if (result->type != RESULT_USER)
        return;

    /* The key is the same as the key value that was passed into 
     * trace_publish_result() when the processing thread published this
     * result. In our case, the key should always be zero!
     */
    key = result->key;
    assert(key == 0);

    /* result->value is a libtrace_generic_t that was passed into
     * trace_publish_result() when the processing thread published this
     * result. In our case, we know that it is a pointer to a struct
     * udpresult so we can cast it to the right type.
     */
    u = (struct udpresult *)result->value.ptr;

    collated = (struct counters *)tls;
    collated->packets += u->packets;
    collated->payload += u->payload;

    free(u);

}