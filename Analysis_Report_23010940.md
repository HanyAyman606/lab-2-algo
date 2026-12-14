# Assignment 2 Analysis Report

**Student:** Hany Ayman Mahmoud  
**Academic ID:** 23010940  
**Course:** CSE321 - Analysis and Design of Algorithms

## Method

The Huffman archive ratio is `archive bytes / original bytes * 100`. The two
input files were the extracted `gbbct10_old.seq` and the Greedy Algorithms
lecture PDF. The 7-Zip comparison used 7-Zip 26.06, `.7z` format, maximum
compression (`-mx=9`) and multithreading (`-mmt=on`).

## File 1: Genetic sequence

Original size: **496,612,972 bytes**.

| Method | n | Archive (bytes) | Ratio | Huffman compression time |
|---|---:|---:|---:|---:|
| Huffman | 1 | 251,609,372 | 50.67% | 2.285 s |
| Huffman | 2 | 208,464,566 | 41.98% | 1.929 s |
| Huffman | 3 | 186,550,006 | 37.56% | 4.964 s |
| Huffman | 4 | 174,163,145 | 35.07% | 5.610 s |
| Huffman | 5 | 170,394,567 | 34.31% | 16.547 s |
| 7-Zip 26.06 (`-mx=9`) | - | 109,741,456 | 22.10% | 203.531 s |

The best Huffman result in the required range is n = 5. 7-Zip's archive is
60,653,111 bytes smaller, with a ratio 12.21 percentage points lower. 7-Zip
uses LZMA2, which can exploit repeated sequences across the input; this is a
different compression approach from Huffman's fixed-size symbol frequencies.

## File 2: Greedy Algorithms lecture PDF

Original size: **726,100 bytes**.

| Method | n | Archive (bytes) | Ratio | Huffman compression time |
|---|---:|---:|---:|---:|
| Huffman | 1 | 685,734 | 94.44% | 0.090 s |
| Huffman | 2 | 704,574 | 97.04% | 0.350 s |
| Huffman | 3 | 748,474 | 103.08% | 0.672 s |
| Huffman | 4 | 703,977 | 96.95% | 0.637 s |
| Huffman | 5 | 665,851 | 91.70% | 0.594 s |
| 7-Zip 26.06 (`-mx=9`) | - | 508,628 | 70.05% | 0.072 s |

The best Huffman result in the required n = 1..5 range is n = 5. The archive
at n = 3 is larger than the PDF because its Huffman dictionary overhead
outweighs the savings in its encoded payload. The best Huffman result among
the additional values tested, n = 1..10, was 646,668 bytes at n = 10 (89.06%).
7-Zip is smaller because its LZMA2 method finds longer repeated patterns;
Huffman is encoding the byte-group frequency codes and is not expected to
match a general-purpose LZMA2 compressor on a PDF.

## Correctness checks

- The PDF round-tripped for n = 1..10, with matching SHA-256 hashes.
- The genetic sequence round-tripped at n = 5, with matching SHA-256 hashes.
- The Q1 sample input produced the expected maximum weight of 8.
- The submission JARs were checked for their entry points and embedded source
  files. The Huffman JAR also contains the fastutil dependency.

7-Zip archive sizes and times are machine- and settings-dependent. The
comparison reports the local run and the exact compression options above.
