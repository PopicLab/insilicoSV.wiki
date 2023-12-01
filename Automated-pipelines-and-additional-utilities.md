### `generate_synthetic_genome.sh`
To automate the process of generating a synthetic reference and aligned BAM file, `generate_synthetic_genome.sh` can be run with inputs
giving the paths to the simulation config file, source reference fasta file, and output file prefix for the resulting files:
```
sh generate_synthetic_genome.sh {path_to}/simulation_config.yaml {path_to}/ref.fa {output_prefix}
```
The bash script will execute `simulate.py` so will require the environment created with `requirements.txt`, as well as
dwgsim, samtools, and bwa.

### `divergent_repeat_augmentation.sh`
To generate a synthetic reference that includes divergent repeat events, `divergent_repeat_augmentation.sh` automates a
multi-staged simulation procedure by which a source reference is used to generate two edited references, in
which the first is augmented with events of the form A_ $&#8594$ A_A*, and the second is augmented with dispersed
duplications (A_ $&#8594$ A_A) in the same locations. This has the effect of modeling the situation in which the source reference
has repetitive sequences in which the instances of the repetition occur with scattered base flips, but the donor has the 
same repeats but without any base flips. In order to capture the read signal that identifies this phenomenon, reads are
drawn from the second reference (after any additional events have also been added) and aligned to the first. As with
`generate_synthetic_genome.sh`, `divergent_repeat_augmentation.sh` requires dwgsim, samtools, and bwa in addition to the packages given in 
`requirements.txt`.

The bash script requires as input the path to the source reference, paths to the simulation config files to be used for
the two edited references, the file prefix for the simulation's output files, and the config file describing any additional
event that are to be simulated in addition to the divergent repeats. An example call is:
```
sh divergent_repeat_augmentation.sh {path_to}/ref.fa {path_to}/div_repeat_R1.yaml {path_to}/div_repeat_R2.yaml {output_prefix} {path_to}/events.yaml
```
To ensure that the output files of each stage of the process get fed to the next correctly, the three config files must
include specific entries with the proper paths based on what output file prefix is given for the simulation. For example,
a config used to generate the first reference (`div_repeat_R1.yaml` in the example above) should specify div_dDUP as the
SV type:
```yaml
sim_settings:
    max_tries: 200
    prioritize_top: True
SVs:
    - type: "div_dDUP"
      number: 3
      min_length:
        - 500
        - 5000
      max_length:
        - 1000
        - 10000
```
The config used to generate the second reference (`div_repeat_R2.yaml` in the example) then must read in the .vcf generated
by the creation of the first reference in order to have knowledge of where the divergent repeats were placed:
```yaml
SVs:
    - vcf_path: "{path_to_simulation_directory}/{output_prefix}1.vcf"
```
And the config of additional events to be added will be of the normal form but with an entry giving the path to a .vcf
that will be created which specifies the intervals occupied by the divergent repeat events:
```yaml
sim_settings:
    max_tries: 200
    prioritize_top: True
SVs:
    - avoid_intervals: "{path_to_simulation_directory}/{output_prefix}1_decoy_divrepeat_intervals.vcf"
    - type: "DEL"
      number: 3
      min_length: 1000
      max_length: 10000
    - type: "DUP"
      number: 3
    ...
```
After the multi-staged simulation is complete, the alignments will be stored in `{output_prefix}.bwamem.sorted.bam`,
the reference to which they were aligned will be `{output_prefix}1.hapA.fa`, the intervals occupied by divergent repeats
will be stored in `{output_prefix}1_decoy_divrepeat_intervals.vcf`, and the simulated SV will be given in
`{output_prefix}2_EDIT.{vcf/bed}`.

### Additional utils
One of the features of `utils.py` is a function `get_original_base_pos(query_vcf, query_loc, query_chrom)` which takes in a
query position and vcf describing the SVs populating a given mutated genome (e.g., a vcf of the form that is output by insilicoSV
after simulation) and calculates the location of the corresponding base in the original reference. This function can be called
directly from the command line with a call of the form:
```
python utils.py --genome_vcf {path to summary vcf} --query_loc {query genome locus in mutated reference} --query_chrom {corresponding chromosome}
```
This function is currently only amenable to edited references containing DELs, DUPs, and INVs.