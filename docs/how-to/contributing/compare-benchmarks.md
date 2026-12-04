# How to compare benchmarks with another commit

This guide measures a change in `src/` against an earlier commit, with the same benchmarks and in one sitting. Numbers from different sessions are not comparable; see [Tooling](../../reference/contributing/tooling.md#phpbench).

1. Export the `src/` of the commit to compare with. `<sha>` is that commit, for example `HEAD` before you commit your change:

   ```sh
   mkdir -p cache/bench/<sha> && git archive <sha> src | tar -x -C cache/bench/<sha>
   ```

2. Run the benchmarks on that copy and tag the run:

   ```sh
   make bench BENCH_SRC=cache/bench/<sha>/src ARGS="--tag=base"
   ```

3. Run them on the working tree and compare with the tag:

   ```sh
   make bench ARGS="--ref=base"
   ```

To measure one benchmark class only, add `--filter=<class>` to both runs, such as `--filter=UnionMemberFailureBench`. The classes are the files in `benchmarks/`.
