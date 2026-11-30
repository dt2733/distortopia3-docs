# Native stage tools on Linux and WSL2

The reporting and calibrated-model entry points run with the Python dependencies alone. For an analysis from reads, `distortopia3 check` and `distortopia3 plan` list the tools selected for that donor, the version each executable reports and its SHA-256 where its file is accessible. The native pipeline uses the same selectors at execution. A declared competitive alignment also receives a header-only program, version and option check before assembly or mapping starts. Its full reference, molecule, partition and content checks run when it is imported.

| Operation | Program and selection | When needed |
| --- | --- | --- |
| Assemble donor leaf | hifiasm, `DISTORTOPIA3_HIFIASM` | Leaf route without supplied primary contigs |
| Assign primary contigs against parental references (`asm10`) | minimap2, `DISTORTOPIA3_MINIMAP2_SORT` | Leaf route, including supplied primary contigs |
| Align haplotypes to each other (two `asm20` passes) | minimap2, `DISTORTOPIA3_MINIMAP2_REFERENCE` | Native reference preparation |
| Build the competitive `map-hifi` index, map native and control reads, evaluate leaf support for assembly joins | minimap2, `DISTORTOPIA3_MINIMAP2` | Native analysis. Imported competitive reads must name this read build in their original SAM/BAM program header. |
| Sample pollen lengths | SeqKit, `DISTORTOPIA3_SEQKIT` | Pollen profiles without registered length samples |
| Decompress gzip FASTA and FASTQ reads | pigz, `DISTORTOPIA3_PIGZ` | Optional. pigz runs in its own process and can speed up parsing; without it, Python's gzip module gives the same reads. |
| Decompress gzip FASTA and FASTQ reads on several CPUs | rapidgzip, `DISTORTOPIA3_RAPIDGZIP` | Optional (`fast` extra), preferred over pigz when installed; the same bytes. |
| Archive and restore saved results | zstd, `DISTORTOPIA3_ZSTD`; samtools, `DISTORTOPIA3_SAMTOOLS`, and pysam for alignments | Storage after a run, `storage CONFIG apply` and `restore`. Without samtools or pysam, alignments are archived with zstd. |
| Count canonical 21-mers | `DISTORTOPIA3_WORD_COUNTER`, `DISTORTOPIA3_KMC`, `DISTORTOPIA3_KMC_TOOLS` | `auto` uses both KMC programs for assigned haplotypes of at least 10 million total bases when available. Otherwise it uses NumPy. Explicit `kmc` requires both programs. |
| Read BAM inputs and generate new control sources | Python `pysam`, including its embedded samtools | Install the package with the `bam` extra. FASTA/FASTQ analyses can reach the early leaf checks without it. |
| Convert a raw BAM passed directly to the assembly Python API | samtools, `DISTORTOPIA3_SAMTOOLS` | The analysis CLI already registers native BAM with pysam and gives the assembler the resulting FASTA. |

Default analyses select `minimap2` on PATH. Setting the read selector alone also selects that executable for both assembly-alignment roles. A specific reference or sort selector takes precedence for its own operation. Reference generations separately record the `asm20` and read/index builds.

For a newly mapped molecular SAM, compressed SAM or BAM, the minimap2 program header retains the actual build, biological alignment flags and logical identifiers for the reference index and registered reads. Its description identifies that representation. The adjacent mapping log preserves the exact executed argument list and original minimap2 program line for that attempt. Use `distortopia3 attempt-observation` to locate or export a specific executed command log after a rebuild. Relocating inputs or changing the worker count can then reproduce identical alignment bytes when the mapped records agree. Imported alignments retain their independently verified source program headers, molecule tags, read and reference bindings, and the existing partition-specific header disambiguation.

## Reproduce the stage-specific tool builds

The two explicit package locks contain published Linux x86-64 archive URLs and their MD5 checksums. Use a Linux environment under WSL2 for the same installation. The tools run in separate prefixes from the Python package. The first prefix supplies minimap2 2.31-r1302, hifiasm 0.25.0-r726, SeqKit 2.14.0, KMC 3.2.4 and samtools 1.25. The second supplies the 2.30-r1287 ancestry sorter.

Run these commands at the source checkout or point `locks` to the installed `share/distortopia3/environments` directory. Choose a location for the two tool environments that is outside the scientific inputs.

```sh
locks="$PWD/environments"
tools_root="$PWD/tool-prefixes"
conda create -y -p "$tools_root/native" --file "$locks/native-tools-linux64.explicit"
conda create -y -p "$tools_root/ancestry" --file "$locks/ancestry-sort-linux64.explicit"
export PATH="$tools_root/native/bin:$PATH"
export DISTORTOPIA3_MINIMAP2="$tools_root/native/bin/minimap2"
export DISTORTOPIA3_MINIMAP2_REFERENCE="$tools_root/native/bin/minimap2"
export DISTORTOPIA3_MINIMAP2_SORT="$tools_root/ancestry/bin/minimap2"
distortopia3 check config.toml
```

The check records the version and checksum of each selected build and accepts other builds. Set `DISTORTOPIA3_WORD_COUNTER=kmc` to require KMC even on a tiny fixture or when a KMC binary is missing. The [single-prefix environment](bioinformatics.yml) selects minimap2 2.30 for all mapper roles.
