For now it's still a very "raw" client, we need below tasks to be done:
1. Exception handling according to TiKV behavior and more specific Exception with code if needed. For now only two kinds of two Exceptions. Also might consider some error to be checked exception.
	- [ ] gRPC Exception code mapping to different behavior.
	- [ ] Consider more specific Exception types if needed.
	- [ ] Lock Resolve

2. More types to be added: finish Long / String with tests. And finish all other types. This involves encoding and decoding details and you might need to read TiDB's code (mostly in util/codec/codec.go)
	- [ ] Other integer types
	- [ ] Floatings
	- [ ] Date / Time / Timestamp
	- [ ] Binary / Blob / Set / Enum

3. Coprocessor pushdown. Actually most of the reading/writing task from TiDB involves Coprocessor. It allows you to pushdown complicated query down to KV and reduce the amount of data to be transferred.
	- [ ] Index Support
	- [ ] Filter support with Expression Constructions
	- [ ] More Range support for other types (for now only integer)
	- [ ] Aggregations / Distinct
	- [ ] Order By
	- [ ] Limit

4. Catalog
	- [ ] Need cache layer for meta data

5. Raw Put / Get support for users who use TiKV directly without TiDB involves.

The project uses a lot of [Guava](https://github.com/google/guava) stuff and it will heavily change the coding style sometimes. It's preferred to keep the same.