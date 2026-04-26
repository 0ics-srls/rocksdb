# SCIP indexing for rocksdb

This branch ships a pre-built `compile_commands.json` (~351 entries)
captured with `bear -- make static_lib -j8 DEBUG_LEVEL=0 USE_RTTI=1`.

The standard scip-indexer-cpp container detects the compdb at root and
runs scip-clang directly — no make/cmake needed at indexing time.
