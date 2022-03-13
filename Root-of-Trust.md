## Summary

| RoT Tech | Hardware | Included device (CPU) | OS |
| --- | --- |  --- |   --- |
| SE: Secure Element |  | Android smartphones | 
| Intel ME/CSME | Intel Quark x86-based (32bit) | Intel CPU (chipset) | MINIX |
| AMD PSP | Arm Cortex-A5 (32bit) | AMD CPU (main die) | 
| [Open Titan](https://opentitan.org/) | Ibex (RV32IMC/EMC) M/U Mode |  | [Tock OS](https://github.com/google/tock-on-titan) |
| Rambus RISC-V CryptoManager | Custom (RV32IMC) M/S/U Mode |  | Zephyr |
| Silex Insight eSecure | Andes N22 (RV32IMAC/EMAC) M or M/U mode |  | 
| Microsoft Pluton | Mediatek MT3620 (Arm Cortex-A7) |  | 
| Apple Secure Enclave | ARMv7a “Kingfisher” core | iPhone, iPad, Mac, Apple TV, Apple Watch | SEPOS (L4 Micro Kernel) |



## Technology 
### SE: Secure Element, defined by [GlobalPlatform](https://globalplatform.org/)
Specification
* [GlobalPlatform's Specification Library](https://globalplatform.org/specs-library/)
* [Secure Element Protection Profile v1.0 | GPC_SPE_174](https://globalplatform.org/specs-library/secure-element-protection-profile/)

Paper
* [Security on IoT Devices with Secure Elements [Embedded World'19]](https://digitalcollection.zhaw.ch/bitstream/11475/16297/1/Security_on_IoT_Devices_with_Secure_Elements.pdf)
* [Securing the IoT:introducing an evaluation platform for secure elements [2019]](https://digitalcollection.zhaw.ch/bitstream/11475/18794/3/2019_Zimmerli_Securing%20the%20IoT.pdf)
* [Implementing Secure Applications thanks to an Integrated Secure Element[7th International Conference on Information Systems Security and
Privacy, ICISSP'21]](https://hal.telecom-paris.fr/hal-03084250v3/document)

### Intel ME(Management Engine)/CSME(Converged Security and Management Engine)
Hardware
* Intel Quark x86-based (32bit)

Paper

[On-Die Certificate Authority (ODCA)](https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/default.htm?turl=WordDocuments%2FODCA.htm)

### AMD PSP(Platform Security Processor)
Hardware
* Arm Cortex-A5 (32bit)

Paper

### Apple Secure Enclave
Hardware
* ARMv7a “Kingfisher” core 

Paper
* [Demystifying the secure enclave processor[BlackHat'16]](https://papers.put.as/papers/ios/2016/us-16-Mandt-Demystifying-The-Secure-Enclave-Processor.pdf)

### Google Titan / [Open Titan](https://docs.opentitan.org/)
Hardware
* Titan for Google server [Article: Google reveals details about Titan, its server security chip](https://www.datacenterdynamics.com/en/news/google-reveals-details-about-titan-its-server-security-chip/)
* Ibex RISC-V32 Core for Open Titan
* RISC-V Core for Titan M2 used by Pixel 6

Paper
* [A Side Journey To Titan[USENIX Sec'21]](https://www.usenix.org/system/files/sec21-roche.pdf)
* [Reversing and Fuzzing the Google Titan M Chip [ROOT'21]](https://dl.acm.org/doi/pdf/10.1145/3503921.3503922)
* [A Vendor-Agnostic Root of Trust for Measurement [2017, Google]](https://storage.googleapis.com/pub-tools-public-publication-data/pdf/70427606dc6c91dd80b9a021216286864da05603.pdf)　This paper shows the Titan is set between boot-firmware flash chip and Intel PCH(Platform Controller Hub).

### Microsoft Pluton
Hardware
* Mediatek MT3620 (Arm Cortex-A7)

### AWS Nitro Security Chip

