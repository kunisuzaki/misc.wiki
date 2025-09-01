### Survey paper
* [Firmware Integrity Protection: A Survey [arXiv23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10196361)
* [CRC: Fully General Model of Confidential Remote Computing [arXiv23]](https://arxiv.org/abs/2104.03868)
* [Attestation Mechanisms for Trusted Execution Environments Demystified [arXiv22]](https://arxiv.org/pdf/2206.03780.pdf)
* [An Exploratory Study of Attestation Mechanisms for Trusted Execution Environments [SysTEX'22]](https://systex22.github.io/papers/systex22-final79.pdf) Survey for attestations of Intel SGX, Arm TrustZone, AMD SEV, RISC-V.
* [Towards Interoperable Enclave Attestation: Learnings from Decades of Academic Work [FRUCT'22]](https://arxiv.org/pdf/2206.03780.pdf)
* [Principles of remote attestation[International Journal of Information Security 2011]](https://link.springer.com/content/pdf/10.1007/s10207-011-0124-7.pdf)
* [A Taxonomy and Review of Remote Attestation Schemes in Embedded Systems [arXiv21]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9565863)
* [Remote Attestation: A Literature Review[arXiv'21]](https://arxiv.org/pdf/2105.02466.pdf) Survey for  singular attestation and swarm Attestation.
* [A Survey of Remote Attestation in Internet of Things: Attacks, Countermeasures, and Prospects [Computers & Security21]](https://www.sciencedirect.com/science/article/pii/S0167404821003229)
* [A Survey on Hardware Approaches for Remote Attestation in Network Infrastructures[arXiv 20]](https://arxiv.org/pdf/2005.12453.pdf) Survey for hardware-based attestation, sostware-based attestation, and hybrid attestation.


### Tutorial
* [Remote Attestation ---Building trust in things you can’t see--- [Asia CCS'17]](https://asokan.org/asokan/research/AsiaCCS-Attestation_Tutorial_v7.pdf)
* []()

### Imprtant paper
* [Towards an Attestation Architecture for Vlockchain Networks [WWW'21]](https://arxiv.org/pdf/2005.04293.pdf) shows 2 types of attestation flows: passport flow and background flow.

### TPM (Trusted Platform Module)
* [A Comprehensive Survey of TPM for Defense Systems[KSII Transactions on Internet and Information Systems2024]](https://itiis.org/digital-library/100960)
* [tpm2-software community, Remote Attestation](https://tpm2-software.github.io/tpm2-tss/getting-started/2019/12/18/Remote-Attestation.html) Good explanation.
* [TCG Trusted Attestation Protocol (TAP) Information Model for TPM Families 1.2 and 2.0 and DICE Family 1.0](https://trustedcomputinggroup.org/wp-content/uploads/TNC_TAP_Information_Model_v1.00_r0.29A_publicreview.pdf)
* [TPM 2.0 Keys for Device Identity and Attestation](https://trustedcomputinggroup.org/wp-content/uploads/TPM-2p0-Keys-for-Device-Identity-and-Attestation_v1_r12_pub10082021.pdf) introduces IDevID(Initial Device ID)/IAK(Initial Attestation Key) and LDevID(Local Device ID)/LAK(Local Attestation Key)
* [Remote attestation of confidential VMs using ephemeral vTPMs [ACSAC2023]](https://research.ibm.com/publications/remote-attestation-of-confidential-vms-using-ephemeral-vtpms)

### FIDO (Fast IDentity Online)
* (Article) [FIDO TechNotes: The Truth about Attestation](https://fidoalliance.org/fido-technotes-the-truth-about-attestation/)
* [FIDO ECDAA Algorithm](https://fidoalliance.org/specs/fido-uaf-v1.2-rd-20171128/fido-ecdaa-algorithm-v1.2-rd-20171128.html)

### Intel SGX
* [SGX101 Attestaion](https://sgx101.gitbook.io/sgx101/sgx-bootstrap/attestation) Good expanation of Intel SGX Remote Attestation (Keys, Platform Provisioning, Remote Attestation Process)
* [Intel SGX Remote Attestation is not sufficient [BlackHat'17]](https://www.blackhat.com/us-17/briefings/schedule/#intel-sgx-remote-attestation-is-not-sufficient-7235) Paper(https://eprint.iacr.org/2017/736.pdf)
* DCAP
* [Opera: Open remote attestation for intel's secure enclaves [CCS'19]](https://dl.acm.org/doi/pdf/10.1145/3319535.3354220)
* [AMI TreE](https://www.ami.com/attestation/)

### AMD SEV
* [Insecure until proven updated: analyzing AMD SEV's remote attestation[CCS'19]](https://dl.acm.org/doi/pdf/10.1145/3319535.3354216?casa_token=_vzI-oSroM8AAAAA:rA4Z50bxvlaHwotkJ8ysKct0DGhi2_lEY_2jqvg7Gy3IQAlYj0Gx20TC4p0KY2Em7uuAtpXiy_l0rQE)
* [VirTEE/SEV](https://www.amd.com/ja/developer/sev.html)
* [SNP-Guard](https://github.com/SNPGuard/snp-guard), [SNPGuard: Remote Attestation of SEV-SNP VMs Using Open Source Tools [SysTex24]](https://arxiv.org/pdf/2406.01186)


### Open Source Tool
* [Gooogle Project Oak](https://github.com/project-oak/oak)
* [SNP-Guard](https://github.com/SNPGuard/snp-guard)
* [Fraunhofer-AISEC/CMC (Connector Measurement Component)](https://github.com/Fraunhofer-AISEC/cmc)
* [TickTock, Trustless Attestation Verification With Zero-Knowledge Proofs](https://github.com/tiktok-privacy-innovation/trustless-attestation-verification)
* [JANUS Remote Attestation](https://sites.google.com/view/janus-ra)
* [Trsutee Attestation Service](https://github.com/confidential-containers/trustee/tree/main/attestation-service)
* [TrustFlow Attestation](https://github.com/asterinas/trustflow/tree/main/trustflow/attestation)
* [IBM, ACE(Assured Confidential Execution)-RISCV](https://github.com/IBM/ACE-RISCV)
* [Veraison Arm CCA Attestation](https://github.com/veraison/cca-realm-measurements)

### Arm CCA (Confidential Computing Architecure)

### AWS Nitro
* [CRYPTOGRAPHIC ATTESTATION](https://nitro-enclaves.workshop.aws/en/my-first-enclave/cryptographic-attestation.html)

### DAA (Direct Anonymous Attestaion)
* [Enhanced Privacy ID from Bilinear Pairing [ePrint'09]](https://eprint.iacr.org/2009/095)
* [A Symbolic Analysis of ECC-based Direct Anonymous Attestation[ EuroS&P'19]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8806715)

### Formal Verification
* [VRASED: A Verified Hardware/Software Co-Design for Remote Attestation [USENIX Sec'19]](https://www.usenix.org/conference/usenixsecurity19/presentation/de-oliveira-nunes)
* [Advancing remote attestation via computer-aided formal verification of designs and synthesis of executables: opinion [WiSec'19]](https://dl.acm.org/doi/pdf/10.1145/3317549.3323403)
* [Formal foundations for intel SGX data center attestation primitives[ICFEM'20]](https://www.researchgate.net/publication/343826554_Formal_Foundations_for_Intel_SGX_Data_Center_Attestation_Primitives)
* [Demystifying attestation in intel trust domain extensions via formal verification[IEEE Access'21]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9448036)
* [Towards formalization of enhanced privacy ID (epid)-based remote attestation in intel SGX [DSD'20]](https://csdl-downloads.ieeecomputer.org/proceedings/dsd/2020/9535/00/09217791.pdf?Expires=1646520872&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2RzZC8yMDIwLzk1MzUvMDAvMDkyMTc3OTEucGRmIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNjQ2NTIwODcyfX19XX0_&Signature=imsJDEgNwq1WD8o6hGJPoCaipmTTRlIS6gHBx3d14hr2O9xsHeB5~GeosFSHWBnEQX3lpa17Ea-EfT0dS6cd6NZK8DBDd6Utb1kaQ4-Am~U-qNql3vAS8l6nQwLgejHInVE9w73rJ6Ai0fsKfcofuSF9am-UmuqCr3LEQzkCnox8unmeJ5ZZrwFEcaxJMyAuZWpf-EclUFNI-shjSqLhapVTfLIjQv-qz7pJDUDS64-hoWjwPxXZjnGbPOEdtY1TmvGv7m9BlsuPio0uqziB62Km39lGiZmgJ8VIN3TGM8hQ0QklCsuEvVyVQ-u6ghiOsqkyrMRBZsQWCXTU4DV4PQ__&Key-Pair-Id=K12PMWTCQBDMDT)

### IETF RATS (Remote ATtestation procedureS)
* [Remote Attestation Procedures Architecture](https://datatracker.ietf.org/doc/draft-ietf-rats-architecture/)
* [The Entity Attestation Token (EAT)](https://datatracker.ietf.org/doc/draft-ietf-rats-eat/)
* [Direct Anonymous Attestation for the Remote Attestation Procedures Architecture](https://datatracker.ietf.org/doc/draft-ietf-rats-daa/)

### Application
* Androd
    * [Attestation](https://source.android.com/security/keystore/attestation) 
        * [Key Attestation](https://source.android.com/security/keystore/attestation#key-attestation) from  Android 7.1
        * [ID Attestation](https://source.android.com/security/keystore/attestation#id-attestation) from Android 8.0

### CCC(Confidential Computing Consortium)
* [Tech: Attestation](https://lists.confidentialcomputing.io/g/attestation/)
* [Veraison](https://github.com/veraison/veraison) Open souce software
* [Gramine](https://gramine.readthedocs.io/en/v1.1/attestation.html) Open souce software
* [Veracruz](https://veracruz-project.com) Open souce software

### Key Research Person 
* [Prof. N. Asokan (Aalto University)](https://asokan.org/asokan/research/)
* [Dr. Jan Camenisch (DFINITY)](https://jan.camenisch.org/) for DAA
* [Prof. Christof Fetzer (Technische Universität Dresden)](https://www.ics.uci.edu/~gts/)
* [Prof. Thomas Hardjono (MIT)](https://hardjono.mit.edu/)
* [Prof. Ahmad-Reza Sadeghi (Technische Universität Darmstadt)](https://www.informatik.tu-darmstadt.de/systemsecurity/people_sys/people_details_sys_45184.en.jsp)
* [Prof. Gene Tsudik (UC,Irvine)](https://www.ics.uci.edu/~gts/)