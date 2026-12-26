---
title: "Hardwood 1.1 Evolves the AI-Native Parquet Reader Into a Parallel Writer for Local and S3 Storage"
date: 2026-12-26 09:55:46
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Hardwood, the lightweight Apache Parquet library for the JVM founded by Gunnar Morling(https://de.li"
source_url: "https://www.infoq.com/news/2026/12/java-parquet-writer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-25T06:06:00.000Z　|　采集：2026-12-26 09:55:46

## 正文

Hardwood, the lightweight Apache Parquet library for the JVM founded by [Gunnar Morling](https://de.linkedin.com/in/gunnar-morling), has reached version 1.1, evolving from [a read-only parser](https://www.infoq.com/news/2026/07/hardwood-java-parquet/) into a full [bidirectional read and write engine](https://www.morling.dev/blog/now-it-writes-too-hardwood-1-1/) with zero mandatory dependencies. When InfoQ first covered Hardwood in July 2026, the project was strictly focused on fast, multi-threaded reading, with write support noted as a future roadmap item. Across four preview releases and more than 550 resolved issues between August and December 2026, Hardwood 1.1 delivers parallel local and S3 writing, substantial read-engine speedups, and new Parquet format extensions, all while continuing to serve as a real-world testbed for the AI-native development practices.

The central architectural shift in Hardwood 1.1 is introducing a multi-threaded writer that preserves the library's minimal-dependency stance. Mirroring the existing reader design, the writer exposes two APIs: a stable, record-oriented [RowWriter](https://github.com/hardwood-hq/hardwood/blob/main/core/src/main/java/dev/hardwood/writer/RowWriter.java) suited for nested structs, lists, and maps, and an experimental, batch-oriented [ColumnWriter](https://github.com/hardwood-hq/hardwood/blob/main/core/src/main/java/dev/hardwood/writer/ColumnWriter.java) optimised for high-throughput compaction and rewrite pipelines. After landing as a single-threaded local preview in [1.1.0.Beta1](https://www.morling.dev/blog/parquet-file-write-support-bloom-filters-improved-performance-hardwood-1-1-0-beta1/), the writer gained explicit row-group boundary control via endRowGroup(), non-fatal rejection handling through tryWriteRow(), column and offset indexes, and Bloom filter emission in [1.1.0.Beta2](https://www.morling.dev/blog/row-group-control-faster-s3-reads-footer-caching-hardwood-1-1-0-beta2/\)). [Version 1.1.0.CR1](https://www.morling.dev/blog/s3-writes-parallel-encoding-alp-hardwood-1-1-0-cr1/) completed the core write architecture by parallelising column-chunk encoding and compression across the HardwoodContext thread pool and enabling direct output to S3 and S3-compatible object stores via S3Source.outputFile(), streaming larger files as background multipart uploads with an 8 MiB default part size and up to four uploads in flight.

For data lake workflows, the writer supports per-column [Bloom filters](https://en.wikipedia.org/wiki/Bloom_filter) with a default 1 per cent false positive rate, configurable ZSTD compression levels, DATA\_PAGE\_V2 page output, declared sortingColumns() verified at write time, and field identifiers used by Apache Iceberg, Delta Lake, and DuckLake. Schema construction was streamlined in [1.1.0.CR2](https://www.morling.dev/blog/vector-columns-faster-nested-reads-hardwood-1-1-0-cr2/) so logical types imply their corresponding physical types unless explicitly overridden.

```
FileSchema schema = FileSchema.builder("person")
    .primitive("id", INT64, REQUIRED)
    .primitive("name", string(), REQUIRED)
    .list("phones", OPTIONAL, e -> e.primitive(string(), REQUIRED))
    .build();
WriterConfig config = WriterConfig.builder()
    .compression(Compression.zstd().level(9))
    .sortingColumns(SortingColumn.ascending("id", NULLS_LAST))
    .bloomFilter("name")
    .build();
```

[Morling explained that building Hardwood AI-natively](https://www.infoq.com/podcasts/chasing-efficient-java-development/) moved smoothly largely because Apache Parquet's format specification is well documented, yet emphasised that human involvement remains essential to preserve clean design, maintain a minimal public API, and guard against regressions. He noted that while automated tests offered a solid safety net for functional correctness, catching performance regressions in AI-assisted development remained an open question.

Hardwood 1.1 directly answers that concern in production engineering terms. The project established an automated nightly benchmark suite running on both an Intel N300 and a 16-core AMD Ryzen 9 9950X, tracking wall-clock time, CPU time, allocations, and peak live set with Apache Otava change-point detection. That pipeline caught a wide-schema regression before release where scanning 10,000 columns spiked from 101 ms to 16.8 seconds and ballooned allocations from 222 MiB to 127 GiB. Combined with a reworked job scheduler that runs remote S3 byte-range fetches on virtual threads and decoding on the HardwoodContext pool, Hardwood 1.1 achieved an 8.5x speedup on deeply nested column scans (from 4,232 ms down to 497 ms), an 18x speedup across 12 emulated S3 files, and a 50x speedup for dictionary-encoded IN filters compared to 1.0.

Beyond throughput gains, Hardwood 1.1 adds read and write support for FINITE\_VECTOR embedding columns in FLOAT and FLOAT16, Adaptive Lossless Floating-Point (ALP) encoding, FILE logical types, wide-range nanosecond timestamps, and experimental footer caching and dictionary-ID access. The reader also hardens untrusted-file handling with strict bounds validation and Jazzer fuzzing.

Engineering teams upgrading from 1.0 should account for breaking changes: exhaustive switch statements over LogicalType and Encoding must handle new variants, and index-based accessors on projected reads now follow projection order rather than schema order. Because ALP remains a preview feature in the Parquet specification and ColumnWriter is still marked experimental, teams should benchmark encodings per column and verify downstream consumer compatibility before rolling them out across shared data lakes. For Hardwood 1.2 in the first half of 2027, maintainers plan modular encryption reads, full VARIANT write and filter support, copy-and-transform APIs, and ongoing community explorations into Apache Arrow and GPU-accelerated decoding.

## About the Author

#### **Olimpiu Pop**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/java-parquet-writer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。