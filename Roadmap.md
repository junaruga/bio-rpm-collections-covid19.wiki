## Big picture

First, see [this PDF](https://github.com/junaruga/bio-rpm-collections-covid19/blob/master/doc/roadmap.pdf).

There are 2 project targets.

1. Enabling the bio tools RPM packages on x86_64, ppc64le and aarch64, optionally other CPU architectures for Fedora and Extra Packages for Enterprise Linux (EPEL) 7 and 8. The RPM packages are maintained on Fedora dist-git repositories, and listed up on the Fedora Koschei biology tag group [1] linked from Fedora Medical Special Interest Group (SIG) page [2].
2. Enabling the nf-core pipelines on ppc64le and aarch64 based HPCs, benchmarking it. 

We use the following nf-core pipelines. First 3 pipelines are essential. Others are certainly relevant.
We repeat the first  and second target for each pipeline in order in an agile manner.

* [nf-core/nanoseq](https://nf-co.re/nanoseq): Nanopore sequencing analysis
* [nf-core/artic](https://nf-co.re/artic): COVID-19 analysis
* [nf-core/viralrecon](https://nf-co.re/viralrecon): COVID-19 analysis
* [nf-core/scrnaseq](https://nf-co.re/scrnaseq): Single-cell analysis
* [nf-core/smartseq2](https://nf-co.re/smartseq2): Single-cell analysis
* [nf-core/sarek](https://nf-co.re/sarek): Whole-genome analysis
* [nf-core/mag](https://nf-co.re/mag): Meta-genomics analysis
* [nf-core/bcellmagic](https://nf-co.re/bcellmagic): Immune response analysis

## Working status

WIP means Working In Progress.

### 1. Prepare

* 1.1. List up the dependency software of nf-core pipelines. [DONE]
* 1.2. Release existing used bio tools RPM packages to RHEL 8 and 7. [DONE]
* 1.3. Try to run [this tutorial](https://github.com/virtual-biohackathons/covid-19-bh20/wiki/Home-Learning) for COVID-19 analysis. [WIP]

### 2. Support nf-core piplines on ppc64le and aarch64

* 2.1. nf-core/nanoseq
  * 2.1.1. Run nf-core/nanoseq on local.

## References

* [1] https://koschei.fedoraproject.org/groups/biology?untracked=1
* [2] https://fedoraproject.org/wiki/SIGs/Medical

