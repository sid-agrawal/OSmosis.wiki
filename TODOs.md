As we cross off these TODOs, each one should become its page

# Modeling TODOs
## Model Intra-kernel Compartmentalization
To start, we will look at the following papers:

* [LXFI - SOSP 2011](https://people.csail.mit.edu/nickolai/papers/mao-lxfi.pdf)
* [LXD - ATC 2019](https://www.usenix.org/system/files/atc19-narayanan.pdf)
* [LVD - VEE 2020](https://dl.acm.org/doi/pdf/10.1145/3381052.3381328)
* [Readleaf - OSDI 2020](https://www.usenix.org/conference/osdi20/presentation/narayanan-vikram)
* [IskiOS - RAID 2021](https://dl.acm.org/doi/pdf/10.1145/3471621.3471849)
* [KSplit - OSID 2022](https://www.usenix.org/system/files/osdi22-huang-yongzhe.pdf)


## Model intra-address space compartmentalization
To start off, we will model

* MPK
* MD
* MTE
* CHERI

This relates to the previous task, too

## Model multiple VMM types
To start, we will model

* OSmosis's VMM, which is built on top of the microkit VMM
* KVM
* Xen
* Light VM

## Model Devices and drivers
To start, we will model sDDF

## Communication Paragigms

* Pipes: i.e., via a third PD
* Shared Memory: w/o the intervention of a third PD

