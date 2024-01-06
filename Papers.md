2024以降は　https://github.com/kunisuzaki/misc/wiki/Papers2024
に纏めました。

#### 2023/12/30

* [ChamelIoT: a tightly- and loosely-coupled hardware-assisted OS framework for low-end IoT devices [Springer Real Time Systems 2023]](https://link.springer.com/article/10.1007/s11241-023-09412-2)
RISC-VでOS (RIOT、Zephyr、FreeRTOS)のカーネサービスにハードウェアアクセラレーションを提供するフレームワークChamelIoT

* [I Can't Escape Myself: Cloud Inter-Processor Attestation and Sealing using Intel SGX [Pacific Rim International Symposium on Dependable Computing (PRDC2023)]](https://ieeexplore.ieee.org/abstract/document/10356413)
SGXでCPUに依存されないシーリング方式を提供するInter-Processor Attestation and Sealing (IPAS)

* [Remote Software Guard Extensions (RSGX) [Master Thesis, Virginia Tech]](https://vtechworks.lib.vt.edu/server/api/core/bitstreams/4a2754e6-f4f6-44ba-9a48-3648d4e22290/content)
ハードウェアサポートがないCPUでリモートSGXを提供する方式。
きちんと読んでいないけど面白い提案。だが、色々突っ込みどころがありそう。

* [Creating the First Confidential GPUs [ACM Qeue 2023]](https://dl.acm.org/doi/pdf/10.1145/3626827)
Nvidia H100のTEEの解説。
H100のTEEは使ってみたいが、H100は600万もするので手が出ない。
H100を自由に使わせてくれるところないかな。

* [Towards Improving and Integrating Homomorphic Cryptography and Trusted Hardware, [Ph.D Thesis, University of Notre]](https://www.proquest.com/openview/eb6f52f0b659f70d9e4d438ae3e58e5a)
SGXとHomomorphic Encryptionの融合した
hybrid HE/SGX computation

* [Why Should I Trust Your Code?: Confidential computing enables users to authenticate code running in TEEs, but users also need evidence this code is trustworthy. [ACM Qeue 2023]](https://dl.acm.org/doi/10.1145/3623460)
Code Transparency Service (CTS)に惹かれる。

* [Experimental Evaluation and Expansion Suggestion of Digital Signatures Available on OP-TEE [IEEE (DASC/PiCom/CBDCom/CyberSciTech) 2023]](https://ieeexplore.ieee.org/abstract/document/10361374)
Arm TrustZone OSであるOP-TEEにおけるデジタル署名の詳細なパフォーマンス/セキュリティ分析

* [Soteria: A Quantum-Based Device Attestation Technique for the Internet of Things [IEEE Internet of Things Journal 2023]](https://ieeexplore.ieee.org/abstract/document/10373567)
量子物理複製困難関数 (Quantum Physical Unclonable Functions: QPUF) を使用した新しい量子力リモート認証技術である Soteria

* [SGX-USB: Secure USB I/O Path for Secure Enclaves [Hawaii International Conference on System Sciences (HICSS23)]](https://scholarspace.manoa.hawaii.edu/items/7724073a-eec9-418f-94cf-7262fb9aa69d)
SGXでUSBが使える提案は興味あり。

#### 2023/12/23

* [NIST IR 8320 Hardware-enabled Security](https://nvlpubs.nist.gov/nistpubs/ir/2022/NIST.IR.8320.pdf)
AからDの内容

A: Container Platform Security Prototype https://nvlpubs.nist.gov/nistpubs/ir/2021/NIST.IR.8320A.pdf

B: Policy-based Governance In Trusted Container Platforms https://nvlpubs.nist.gov/nistpubs/ir/2022/NIST.IR.8320B.pdf

C: Machine Identity Management And Protection https://nvlpubs.nist.gov/nistpubs/ir/2022/NIST.IR.8320C.ipd.pdf

D: Hardware-Based Confidential Computing https://nvlpubs.nist.gov/nistpubs/ir/2023/NIST.IR.8320D.ipd.pdf

* [QuanShield: Protecting against Side-Channels Attacks using Self-Destructing Enclaves [arXiv23]](https://arxiv.org/pdf/2312.11796.pdf)
Enclave専用のコアに割込のない環境を作成し、割込が発生するとEnclaveが終了するQuanShieldの提案。
SGXでの割込み検知にasynchronous enclave exit (AEX)を使う。実際にはSGXでEnclave専用のコアは作れないが、それを想定して、SGXでの割込み検知にasynchronous enclave exit (AEX)を使う発想は面白い。

* [Attestation with Constrained Relying Party [arixv23]](https://arxiv.org/pdf/2312.08903.pdf)
制約があるRelying Partyによるアテステーション。
プロトコル実装が6 KB のコード サイズ。
Arm Cortex-M33上のZephyrとTinyCrypt libraryのAES-CCM,PRNG,HMACで実装。
ProVerif ツールを使用したモデル チェック。

* [Mayhem: Targeted Corruption of Register and Stack Variables [arXiv23]](https://arxiv.org/pdf/2309.02545.pdf)
RawHammerでスタックを改竄し、SUDO および SSH 認証のバイパスする攻撃。CVE-2023-42465


#### 2023/12/16

* [SoK: Hardware-Supported Cryptographic Protection of Random Access Memory [IACR 22]](https://dl.acm.org/doi/pdf/10.1145/3214292.3214301)
ハードウエアセキュリティフォーラムの峰松さんの話を聞いて探した論文。
Intel SGX, Intel TDX, AMD SEV, Arm CCAで使われているメモリ暗号化のサーベイ論文

* [TrustSoC: Light and Efficient Heterogeneous SoC Architecture, Secure-by-design [AsianHOST 23]](https://bcolombier.fr/assets/publis_PDF/2023/Milan_AsianHOST_2023.pdf)
SoC FPGAではCPUとFPGAが一体になることでAttack Surfaceが増す。この問題に取り組むTrustSoCの提案。
Hardware Security WrapperはSiFive Sheild / WorldGuardを連想

* [DF-TEE: Trusted Execution Environment for Disaggregated Multi-FPGA Cloud Systems [AsianHOST 23]](https://www.asianhost.org/2023/program.htm)
AsianHOSTのProgoramで見つけただけで論文がまだないが、興味がある。

* [Caveat (IoT) Emptor: Towards Transparency of IoT Device Presence (Full Version) [ACM CCS 2023]](https://arxiv.org/abs/2309.03574)
プライバシーにアジャイルなprivacy-agile Rootof-Trust アーキテクチャである
PAISA: Privacy-Agile IoT Sensing and Actuation
の提案。
TrustZoneベースの実装。

* [Anchor: A Library for Building Secure Persistent Memory Systems [ACM on Management of Data Vol. 1, No. 4]](https://dl.acm.org/doi/abs/10.1145/3626718)
コンピュータがシャットダウンしてもTEEのメモリを継続して利用する方法。
Compute Express Link (CXL) + SGXで実装。

* [PARseL: Towards a Verified Root-of-Trust Over seL4 [ IEEE/ACM International Conference on Computer Aided Design (ICCAD)]](https://ieeexplore.ieee.org/abstract/document/10323832)
Remote Attestationの論文。
この論文もGene Tsudik先生だ


#### 2023/12/09

* [Secure and Lightweight ECU Attestations for Resilient Over-the-Air Updates in Connected Vehicles [ACSAC 23]](https://dl.acm.org/doi/pdf/10.1145/3627106.3627202)
コネクテッドビークルでのOTAアップデートのためのECUアテステーション。
TPMやDevice Identifier Composition Engine (DICE) を活用。

* [Secure and Lightweight Over-the-Air Software Update Distribution for Connected Vehicles [ACSAC23]](https://dl.acm.org/doi/pdf/10.1145/3627106.3627135)
同じ著者によるコネクテッドビークルでのOTAアップデートの論文。
先の論文と差分が良く分からない。

* [RandCompile: Removing Forensic Gadgets from the Linux Kernel to Combat its Analysis [ACSAC23]](https://dl.acm.org/doi/pdf/10.1145/3627106.3627197)
LinuxカーネルメモリはLogicMem, Katana, AutoProfileなどのツールでフォレンジックされるが、software diversityの技術で難読化するRandCompileの提案。

* [A Holistic Approach for Trustworthy Distributed Systems with WebAssembly and TEEs [Conference on Principles of Distributed Systems (OPODIS’23)]](https://arxiv.org/pdf/2312.00702.pdf)
pub/subシステムは分散型大規模システムで重要な技術であるが、完全性に欠ける。WebAssemblyとTEEを組合わせた提案

* [Secure MLaaS with Temper: Trusted and Efficient Model Partitioning and Enclave Reuse [ACSAC23]](https://dl.acm.org/doi/pdf/10.1145/3627106.3627145)
SGX Enclaveの分割と再利用ができるTemperの提案。
GitHubによるとSGX v1が対象
https://github.com/tsinghua-ideal/TEMPER-Secure-MLaaS

* [Scrappy: SeCure Rate Assuring Protocol with PrivacY [NDSS 24]](https://arxiv.org/pdf/2312.00989.pdf)
予想以上のオンラインサービスアクセスを正しく、且つプライバーを保護して処理する為にTPMはハードウェアトークンのDAA(Direct Anonymous Attestation)を活用したレート制限システムの提案

* [TeeJam: Sub-Cache-Line Leakages Strike Back [CHES24]](https://tches.iacr.org/index.php/TCHES/article/view/1125)
マイクロアーキテクチャによる 4k-aliasingの脆弱性を活用した、SGXに対するAESに対する効率的なサブキャッシュライン攻撃。

* [Remote Attestation with Constrained Disclosure [ACSAC23]](https://dl.acm.org/doi/pdf/10.1145/3627106.3627118)
TPMにSchnorr署名を備えた非対話型ゼロ知識 (NIZK: non-interactive zero-knowledge) 証明を使用して、測定ログ内のエントリの選択的開示を可能にするRemote 

* [Simulating Page Fault Attacks in User Space [ETH Zurich Master thesis 23]](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/645812/1/Eichenberger_Max.pdf)
Intel SGXやAMD SEVのページフォルト攻撃のシミュレーション

* [Fortress: Securing IoT Peripherals with Trusted Execution Environments [SAC 24]](https://arxiv.org/pdf/2312.02542.pdf)
Arm Cortex-A TrustZoneのOP-TEEを使ったIoTペイリフェラルの隔離

* [Transient execution vulnerabilities in the security context of server hardware [Doctor Thesis, Cambridge 2023]](https://api.repository.cam.ac.uk/server/api/core/bitstreams/35fceac0-f4d4-4451-9d4a-d738891c8439/content)
Spectre型の脆弱性に関する博士論文
Early virtual machinesやEarly capabilitiesを1950年代からサーベイしている。

* [Cache Side-Channel Attacks Through Electromagnetic Emanations of DRAM Accesses [IACR reprint 23]](https://eprint.iacr.org/2023/1864.pdf)
AESのT-Table実装に対するキャッシュ脆弱性を使った攻撃

#### 2023/12/02

* [Remote Attestation of IoT Devices using Physically Unclonable Functions: Recent Advancements and Open Research Challenges [CPSIoTSec '23]](https://dl.acm.org/doi/pdf/10.1145/3605758.3623502)
CCS23併設のワークショップ。
PUFを使ったリモートアテステーションのサーベイ。

* [Compliance with Industrial Security Standards by Implementing Remote Attestation [2023]](https://opendata.uni-halle.de/bitstream/1981185920/113593/1/04_KommA2023_V2-2_Kohnhaeuser%20et%20al..pdf)
Remote Attestationをセキュリティ標準(IEC 62443, NERC CIP, NIST SP 800, ISO/IEC 27002, PCI DSS)との関係を示して興味深い。
ただし、それぞれの記述は短い。
大学の出版？

* [Trust in Lightweight Virtual Machines: Integrating TPMs into Firecracker [Master’s thesis,UNIVERSITY OF GOTHENBURG 2023]](https://odr.chalmers.se/server/api/core/bitstreams/3edd7165-576a-4bf9-83b3-c306f921116b/content)
クラウドで使うVMでTPMベースのRemote Attestationについてまとめられている。TEEもあり。

* [SGX-Step: An Open-Source Framework for Precise Dissection and Practical Exploitation of Intel SGX Enclaves [ACSAC2023]](https://www.acsac.org/2023/program/artifacts_competition/SGX-Step-final.pdf)
 Jo Van Bulck氏の論文。
Intel SGXのサイドチャネル攻撃研究を促進するフレームワークであるSGX-Stepについて。
https://github.com/jovanbulck/sgx-step

* [[Formal verification of software-only mechanisms for live migration of SGX enclaves [International Journal of Information and Computer Security  Vol. 22, No. 2, 2023]](https://www.inderscienceonline.com/doi/pdf/10.1504/IJICS.2023.134965)
SGXエンクレーブのライブマイグレーションの形式検証。
検証ツールにSPIN, PROMELAを使用

* [Connectivity Standards Alliance Matter: State of the art and opportunities [Internet of Things Volume 25, 2024]](https://www.sciencedirect.com/science/article/pii/S2542660523003281)
Matterプロトコルの現状

* [Trustworthy confidential virtual machines for the masses [Middleware '23]](https://dl.acm.org/doi/pdf/10.1145/3590140.3629124)
AMD’s SEV Secure Nested Paging (SEV-SNP)ベースのVMで
1.プロバイダーによる改ざんを許可しない、2. ユーザーが整合性を検証できる、Revelioの提案

* [Ontologising Trustworthy in the Telecommunications Domain [arVix23]](https://arxiv.org/pdf/2311.15839.pdf)
ETSI Network Function Virtualisation (NFV) と
5G（第5世代移動通信）における無線アクセスネットワークOpen Radio Access Network (O-RAN) 
でのTrustについて。
Attestationが深く関係する

* [Microarchitectural Security of AWS Firecracker VMM for Serverless Cloud Platforms [arXiv23]](https://arxiv.org/pdf/2311.15999.pdf)
Spectre や MDS attacks に対してFirecrackerによる隔離

* [Building a Lightweight Trusted Execution Environment for Arm GPUs [IEEE Transactions on Dependable and Secure Computing 2023]](https://www.computer.org/csdl/journal/tq/5555/01/10330747/1SrOAPZxXfa)
Arm Fixed Virtual Platforms (FVP)を活用したGPU+TEEについて。
TF-A (Trusted Firmware)でも解説あり。
https://trustedfirmware-a.readthedocs.io/en/latest/plat/arm/fvp/index.html

#### 2023/11/26

* [SSdetector: Secure and Manageable Host-based IDS with SGX and SMM [TRUSTCOM2023]](https://www.ksl.ci.kyutech.ac.jp/papers/2023/koga-trustcom2023.pdf)
SGXとSMMを使ったホストベースIDSの実装。
BIOS/EFIを変更するのは大変なのでSGX対応のVM(QEMU or KVM)で実装。SGXはCoreシリーズのSGXが対象。
九工大の光来先生の研究室。

* [Formal Specification and Verification of Architecturally-defined Attestation Mechanisms in Arm CCA and Intel TDX [Reseach Gate 2023]](https://www.researchgate.net/profile/Muhammad-Sardar-6/publication/375592777_Formal_Specification_and_Verification_of_Architecturally-defined_Attestation_Mechanisms_in_Arm_CCA_and_Intel_TDX/links/6550e5f0b86a1d521bd82b7c/Formal-Specification-and-Verification-of-Architecturally-defined-Attestation-Mechanisms-in-Arm-CCA-and-Intel-TDX.pdf)
論文のフォーマットからIEEE Accessぽい。
同じ著者がIETFで講演資料を出しています。
https://datatracker.ietf.org/meeting/118/materials/slides-118-rats-formal-specification-of-attestation-in-confidential-computing-01

* [SEmigrate: Optimizing Data Protection with VM Introspection [IEEE Pacific Rim International Symposium on Dependable Computing (PRDC 2023)]](https://www.ksl.ci.kyutech.ac.jp/papers/2023/horio-prdc2023.pdf)
メモリ暗号化されたVMのマイグレーション。
すべてをメモリ暗号化するではなく、機密情報を含む所のみがポイントかな。九工大の光来先生の研究室。

* [LightEMU: Hardware Assisted Fuzzing of Trusted Applications [arXiv 2023]](https://arxiv.org/pdf/2311.09532.pdf)
Cortex-A TrustZoneで実行されるTA(Trusted Application)のバグを検出するためにARM CoreSight と組み合わせたFuzz ツール。
ARM CoreSight を使った類似研究
CROWBAR: Natively Fuzzing Trusted Applications Using ARM CoreSight [Journal of Hardware and Systems Security 2023]

* [SecureQNN: Introducing a Privacy-Preserving Framework for QNNs at the Deep Edge [DSAI 2023: Data Science and Artificial Intelligence]](https://link.springer.com/chapter/10.1007/978-981-99-7969-1_1)
Sandro Pinto研究室。
論文が読めないがCortex-MのTrustZoneを使うらしい。

* [A Large-Scale Study on the Prevalence and Usage of TEE-based Features on Android [arXiv23]](https://arxiv.org/pdf/2311.10511.pdf)
AndroidでのTEE(Cortex-A TrustZone)活用に関する調査論文。
APIとしては
KeyStore, 
Digital Rights Management, 
Biometrics, 
Protected Confirmation

* [Design Rationale for Symbiotically Secure Key Management Systems in IoT and Beyond [ICISSP, 2023]](https://www.scitepress.org/Papers/2023/117269/117269.pdf)
TrustZoneの脆弱性調査がよい。
Trust Dies in Darkness: Shedding Light on Samsung’s TrustZone Keymaster Design [USENIX Sec 22]

* [GraphOS: Towards Oblivious Graph Processing [VLDB 23]](https://seclab.cs.hm.edu/assets/pdf/th-components-2023.pdf)
SGXベースのグラフ処理システム

* [A Comprehensive Trusted Runtime for WebAssembly with Intel SGX [IEEE Transactions on Dependable and Secure Computing 2023]](https://www.computer.org/csdl/journal/tq/5555/01/10323228/1SewYRI4Rd6)
Intel SGXが使えるWebAssembly (Wasm)には惹かれる

* [A Comparison Study of the Compatibility Approaches for SGX Enclaves [IEEE 32nd Asian Test Symposium (ATS), 2023]](https://csdl-downloads.ieeecomputer.org/proceedings/ats/2023/0310/00/10317965.pdf?Expires=1700950918&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2F0cy8yMDIzLzAzMTAvMDAvMTAzMTc5NjUucGRmIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzAwOTUwOTE4fX19XX0_&Signature=N26m31NiEKIW5egxQnzLYuVIOJJlrxgwHC0zoSKTLjUGdPr3u8Qi-q1jTHJc6mcp-HLdEvXCBkuVhIztyOFIRPgWygcW68olXgLjaqvGqI-2WNBsiI3QtdJLB8L5-LcQq60fsILtXaqAshneuFkZMy-QNyiYqG5BPnSI5re5CKZE3f2CWDKQLWloj3EV0gYQZTRU6Ssbr1DA~eKIyEdTYpbacUZPYtG4OpqVcbaD8hW1nh~l8ds9-OSChKKDbrlivpP1b4y74vxqjRpJHtm9DehK~zN1JPwT7rAIWS1Fy3Bf7bna1uSP~zZ8OVdOp6ncMVQYamqeHb9xDFTAMVZPFw__&Key-Pair-Id=K12PMWTCQBDMDT)
クラウドで使うSGXの問題を取り上げて面白そう。
Shared Enclave memory,
Context switch overhead

* [There Is Always a Way Out! Destruction-Resistant Key Management: Formal Definition and Practical Instantiation [Cryptology ePrint Archive, 2023]](https://eprint.iacr.org/2023/1785.pdf)
SGXのRoot Provisioning Key (PRK)の管理法の話は興味深い。

* [SymGX: Detecting Cross-boundary Pointer Vulnerabilities of SGX Applications via Static Symbolic Execution [CCS 23]](https://dl.acm.org/doi/abs/10.1145/3576915.3623213)
SGXのクロスバウンダリーポインター脆弱性を見つけるGlobal State Transition Graph with Context Aware Pointers (GSTG-CAP)の提案

* [Remote attestation of confidential VMs using ephemeral vTPMs [ACSAC2023]](https://research.ibm.com/publications/remote-attestation-of-confidential-vms-using-ephemeral-vtpms)
IBMのHPから。
クラウドTEE(Intel SGX, TDX, AMD SEV))でのRemote Attestationにステートレスな一時的な vTPMを使う話。

* [SHERLOC: Secure and Holistic Control-Flow Violation Detection on Embedded Systems [CCS2023]](https://dl.acm.org/doi/abs/10.1145/3576915.3623077)
Arm Cortex-M TrustZoneでの実現する制御フロー違反の検出システム


* [Secure and Timely GPU Execution in Cyber-physical Systems [CCS 2023]](https://dl.acm.org/doi/abs/10.1145/3576915.3623197)
TEEから使えるGPUの開発。AvaGPU。
実装はJetson AGX Orin platformなのでArm Cortex-AのTrustZoneかな。

* [PANIC: PAN-assisted Intra-process Memory Isolation on ARM [CCS 2023]](https://dl.acm.org/doi/abs/10.1145/3576915.3623206)
Arm AArch64でPrivileged Access Never (PAN) とload/store unprivileged (LSU) instructions を使ったメモリ隔離技術

* [Whole-Program Control-Flow Path Attestation [CCS 2023]](https://dl.acm.org/doi/abs/10.1145/3576915.3616687)
制御フローのアテステーション

* [Capacity: Cryptographically-Enforced In-Process Capabilities for Modern ARM Architectures [CCS 2023]](https://dl.acm.org/doi/abs/10.1145/3576915.3623079)
X86のpage-based memory isolationであるProtection Keys for Userspace (PKU)
に対してArm Pointer Authentication (PA)とMemory Tagging Extension (MTE)の活用

#### 2023/11/18

* [Analyzing the Performance Impact of HPC Workloads with Gramine+SGX on 3rd Generation Xeon Scalable Processors [SC2023 Workshop]](https://dl.acm.org/doi/pdf/10.1145/3624062.3624267)
SC(Super Computing)のワークショップでのSGXパフォーマンスの論文。
松尾先生が共著者のがびっくり。

* [Managing Large Enclaves in a Data Center [arXiv23]](https://arxiv.org/pdf/2311.06991.pdf)
Intel Xeon Scalable ProcessorのSGXで大規模メモリを使う想定のLive Migrationの”OptMig”の提案

* [Triad: Trusted Timestamps in Untrusted Environments [arXiv23]](https://arxiv.org/pdf/2311.06156.pdf)
TU-DresdenのChristof Fetzer 先生の研究室。
TEEのタイムスタンプはIETF RATS(Remote ATtestation procedureS)でもアーキテクチャでも議論がある重要なテーマ。

* [A Last-Level Defense for Application Integrity and Confidentiality [ACM UCC(Conference on Utility and Cloud Computing) ’23]](https://arxiv.org/pdf/2311.06154.pdf)
TEEに対するSybil, Fork, Rollback Attackの耐性。
TU-DresdenのChristof Fetzer 先生の研究室。

* [Formally Verified Remote Attestation Protocols with Strong Authentication [Linköping University, Master thesis 2023]](https://www.diva-portal.org/smash/get/diva2:1811351/FULLTEXT01.pdf)
Background and Related Workが参考になりそう。

* [Hardware Hardened Sandbox Enclaves for Trusted Serverless Computing [ACM Trans. Arch. Code Optim 2023]](https://dl.acm.org/doi/pdf/10.1145/3632954)
KAISTの論文。
Cloisterと呼ぶtrusted serverless computingの提案。

* [Veto: Prohibit Outdated Edge System Software from Booting [ICISSP 2023]](https://www.scitepress.org/Papers/2023/116277/116277.pdf)
Arm TrustZoneベースのRemote Attestationの起動制御。

#### 2023/11/11

* [Unlocking the future: Intel HERACLES and The Dawn of Encrypted Computing [Zero Trust Hardware Architectures Workshop (ZTHA) 2023](https://zerotrustworkshopiccad.github.io/file/ZTHA_2023_Cammarota.pdf)
Intel HERACLESは
Homomorphic Encryption Revolutionary Accelerator
のプロジェクト。CCS22のワークショップCCSW'22での発表された[論文](https://dl.acm.org/doi/pdf/10.1145/3560810.3565290)

* [From CPUs to Peripherals: The Next Frontier of Confidential Computing, Shweta Shinde (ETH Zurich) [Zero Trust Hardware Architectures Workshop (ZTHA) 2023]](https://zerotrustworkshopiccad.github.io/file/ZTHA_2023_Shinde.pdf)
ETHでArm のCCA(Confidential Computing Architecure)の研究をしている！Shweta Shinde (ETH Zurich)のチームは
USENIX Sec24でも
ACAI: Protecting Accelerator Execution with Arm Confidential Computing Architecture
(Supraja Sridhara, Andrin Bertschi, Benedict Schlüter, Mark Kuhne, Fabio Aliberti, Shweta Shinde)
でArm CCAの発表があるらしい。

* [SPDM: Securing the Links between Host and Devices, Guerney Hunt (IBM Research)[Zero Trust Hardware Architectures Workshop (ZTHA) 2023](https://zerotrustworkshopiccad.github.io/file/ZTHA_2023_Hunt.pdf)
DMTF: Distributed Management Task Forceで策定が進む
Security Protocols and Data Models (SPDM) 
の発表。USENIX Sec 23でも
Formal Analysis of {SPDM}: Security Protocol and Data Model version 1.2 [USENIX Sec23]
https://www.usenix.org/system/files/usenixsecurity23-cremers-spdm.pdf
の論文あり。
Securing hard drives with the Security Protocol and Data Model (SPDM) [IEEE I ISVLSI 22]
ではデモ公開
https://github.com/rcaalves/spdm-hd-demo

* [Secure System Firmware and Architecture [Zero Trust Hardware Architectures Workshop (ZTHA) 2023]](https://zerotrustworkshopiccad.github.io/ztha2022/file/ZTHA22-Takken-Slides.pdf)
OpenBMCの話。
BMC TPMとPCH TPM
の２つのTPMがあるアーキテクチャが気になる。
BMC: Baseboard Management Controller
PCH: Platform Control Hub

* [LucidiTEE: Scalable Policy-Based Multiparty Computation with Fairness [International Conference on Cryptology and Network Security, CANS 23]](https://link.springer.com/chapter/10.1007/978-981-99-7563-1_16)
enclave-ledgerである
Ekiden (EuroS &P’19) とFastKitten (Sec’19) 
を基にする
hybridized TEE-blockchain systems

* [Lark: Verified Cross-Domain Access Control for Trusted Execution Environments [ISSRE23]](https://csdl-downloads.ieeecomputer.org/proceedings/issre/2023/1594/00/159400a160.pdf?Expires=1699695370&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2lzc3JlLzIwMjMvMTU5NC8wMC8xNTk0MDBhMTYwLnBkZiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTY5OTY5NTM3MH19fV19&Signature=gmw1Q4o3kodG7V0pQZnIjX1caSsltNbby~kAAUukie2ZIMmIVgZoMbP3p4q0HhxkRw1selm1iyyx5bB5tIAl-oJEBl1O94BhO0TAQNgU4AyU7pOg38-~Hfr5EK4QQPrtmUFh8muNG0RwBm3-ex5CnDJov3IHxLLV9duzKd-QY1RmSlbPxIaBePkfTSAORO2EkC5gKrVXSd6h-J41R4tgRYPP5MGtWXgzQJYlzUDsMcPkG~hwJiVqrCnWjSMTRTluO8yO1DEJF2GJx-OHkXjml8GgJtyHzkkuBcpP~IZIzCZsZTkCTo4980Z~QI8qL-yBKOfS6PaDwP28xED1~XJ13g__&Key-Pair-Id=K12PMWTCQBDMDT)
ArmのURN, UWN, PRN, PWNで16通りの管理。
Privileged Read Never (PRN), 
Unprivileged Read Never (URN), 
Privileged Write Never (PWN), 
Unprivileged Write Never (UWN)

* [Mind Your Enclave Pointers! Detecting Privacy Leaks for SGX Apps via Sparse Taint Analysis [ISSRE23]](https://csdl-downloads.ieeecomputer.org/proceedings/issre/2023/1594/00/159400a024.pdf?Expires=1699695729&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2lzc3JlLzIwMjMvMTU5NC8wMC8xNTk0MDBhMDI0LnBkZiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTY5OTY5NTcyOX19fV19&Signature=HppnC58F9oAF4LImtFEEdorBtbmvtJ9eiZopj8~-YbE~Nz38P~E1MrMfp2z5WjM4nFTHNj6fz-V6TYFKC9TsC-12KnPLvjV2DGb4IMdG1G~eJqvptp1WNzxoTQZURCQyPtuckzY7Zz5tOpRb2-EE5TJiwAtU25hX30u3ardILPzvWkMlo1W2p5r-fwBwU82TLmygw5WpChhzh8Mlu4Ha682FtVII7mYM0j0EhbhH9Q-pgRAd4QR9LDhwEE2gVLYrSdgs9PIqTjqRSJ7ffeIJFFltL6XCQON~C0l-7geMkMrXO5mkM8W3po7itW-Mhmekj9QxU7X9ASHacVdhNbOlYQ__&Key-Pair-Id=K12PMWTCQBDMDT)
SGX Enclaveのポンター脆弱性を見つける
STELLAプロジェクトのGithub
https://github.com/Artisan-Lab/STELLA
 80のSGXアプリの脆弱性を見つけた。

* [SAPPX: Securing COTS Binaries with Automatic Program Partitioning for Intel SGX [ISSRE23]](https://csdl-downloads.ieeecomputer.org/proceedings/issre/2023/1594/00/159400a148.pdf?Expires=1699696185&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2lzc3JlLzIwMjMvMTU5NC8wMC8xNTk0MDBhMTQ4LnBkZiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTY5OTY5NjE4NX19fV19&Signature=RnGF7SNMc7qVoc2NS7~kTbS1s9fywIraeTDrulfOiJK3H3PXW77c1YBRjZtkWqhUQ7Pp2jtkkK5p28rmpHjrrpVUgAbiBkpmiH0Q9MXhFb-tbLEOvQNogxFjS6SWDwqL49ko742LbPmknzttlBuaLbH-TxMkgKiDMA4Fkkvb1tWEfvUkdOvXJJg01zL4f7eIFyBBjZtQDDNTNKPIjAy-hu74N8kIQtr8eFY-Cp0WPpDONtji6COBpW2RbH6EuVncC92ZIkfEHDAOzfiBGAFwqifv1T0~xIqosUHzrow~63VFrY6DipIBE26NgO8509bzbi3vV0TdqfH3~MSm~9mp4Q__&Key-Pair-Id=K12PMWTCQBDMDT)
SGXアプリのAutomatic Program Partitioningに惹かれる。 

* [Analyzing and Improving the Security of Trusted Execution Environments [Ph.D Thesis, TECHNISCHE UNIVERSITÄT MÜNCHEN]](https://mediatum.ub.tum.de/doc/1703082/document.pdf)
ミュンヘン工科大学のTEEのセキュリティ解析の博士論文
Publication章で採択論文に苦労が滲む
EuroSEC18,
CODASPY19,
WETICE19,
WOOT21,
CLOUD 22

* [Accelerating Extra Dimensional Page Walks for Confidential Computing [MICRO 23]](https://ipads.se.sjtu.edu.cn/_media/publications/micro23-du-preprint.pdf)
上海交通大学Haibo Chen & Yubin Xianグループ。
RISC-VでTEEのメモリ管理としてHPMP (Hybrid Physical Memory Protection)を提案。
TEEとしてはPenglaiを使う
https://penglai-enclave.systems/

* [A Systematic Look at Ciphertext Side Channels on AMD SEV-SNP [IEEE SP 22]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9833768)
TEEで使われているハードウェアメモリ暗号化の脆弱性。
Context Switch時のレジスタに残る。
Proof Conceptのgithub https://github.com/UzL-ITS/sev-ciphertext-side-channels/
基になった論文は
CIPHERLEAKS: breaking constant-time cryptography on AMD SEV via the ciphertext side channel [USENIX Sec 21]
[https://usenix.org/conference/usenixsecurity21/presentation/li-mengyuan](https://t.co/V6sbgeV99g)

* [Formal Mechanised Semantics of CHERI C: Capabilities, Undefined Behaviour, and Provenance [ASPLOS24]](https://www.cl.cam.ac.uk/~pes20/asplos24spring-paper110.pdf)
ASPLOS24の論文！
CHERI (Capability Hardware Enhanced RISC Instructions)のCコンパイラ論文。
ベースは
cerberus C https://github.com/rems-project/cerberus

* [SinClave: Hardware-assisted Singletons for TEEs [Middleware 23]](https://arxiv.org/pdf/2311.02697.pdf)
Remote Attestaion bypass攻撃に対するSinClave

* [SoK: Security Below the OS – A Security Analysis of UEFI [arXiv23]](https://arxiv.org/pdf/2311.03809.pdf)
UEFIのセキュリティ解析

#### 2023/11/05

* [Authentication and Authorization of IoT Edge Devices Using Artificial Intelligence [IFIP IoT 2023: Internet of Things. Advances in Information and Communication Technology]](https://link.springer.com/chapter/10.1007/978-3-031-45878-1_32)
AIを活用してエッジ デバイスの認証と認可の課題に対処する新しいアプローチ。
Abstractで内容が分からない。

* [iLeakage: Browser-based Timerless Speculative Execution Attacks on Apple Devices [CCS2023]](https://yuval.yarom.org/pdfs/KimSGY23.pdf)
Appleシリコンでの投機的実行の脆弱性。
AシリーズからMシリーズまでキャッシュを比較した表が教務深い。
AppleシリコンのAシリーズからMシリーズまでセキュリティ機能比較表がAppleから出ている。
[Apple SoCのセキュリティ](https://support.apple.com/ja-jp/guide/security/sec87716a080/web)
CPUでセキュリティ機能が充実している。
カーネル整合性保護、
高速許可制限、
システムコプロセッサ整合性保護、
ポインタ認証コード、
ページ保護レイヤー。
参考文献に
SGXで投機実行の脆弱性を防ぐHyperspace[IEEE S&P 18]が上がっている。
Racing in Hyperspace: Closing Hyper-Threading Side Channels on SGX with Contrived Data Races
これはSpectre/Meltdown以前の論文だが、予想していたような論文。

* [Proving the Absence of Microarchitectural Timing Channels [arXiv23]](https://arxiv.org/pdf/2310.17046.pdf)
SpectreのようなCPUのマイクロアーキテクチャ脆弱性に対して、OS (SeL4)で提供するtime protectionの論文。
time protectionオリジナルは
Time Protection: the Missing OS Abstraction [EuroSys19]

* [CHERIoT: Complete Memory Safety for Embedded Devices [IEEE/ACM MICRO23]](https://cheriot.org/papers/2023-micro-cheriot-uarch.pdf)
fine-grained software compartmentalization に惹かれる。
CHERI-RTOSはMicrosoftのgithubにある！
https://github.com/Microsoft/CHERIoT-RTOS

* [Hardware-Assisted Static and Runtime Attestation for Cloud Deployments [IEEE Transactions on Cloud Computing, 2023]](https://ieeexplore.ieee.org/abstract/document/10294292)
IntelのControl-flow Enforcement Technology (CET)を使ったRuntime AttestationとSGXベースのStatic Attestationは興味深い。

* [Data Processing Unit's Entry into Confidential Computing [HASP 23]](https://dl.acm.org/doi/abs/10.1145/3623652.3623670)
PCI SIGの
TDISP (TEE Device Interface Security Protocol)
https://pcisig.com/trusted-execution-environments-tees-and-responsibilities-secure-device
にある
TEEと外部のCPUであるData Processing Unit (DPU、例: SmartNIC,FPGA,GPU)との連携の話

* [Plug Your Volt: Protecting Intel Processors against Dynamic Voltage Frequency Scaling based Fault Attacks [ePrint Archive 23]](https://eprint.iacr.org/2023/1679.pdf)
TEEで電力制御への攻撃については
Intle SGXの Hertzbleed [USENIX Sec22], Minefield[USENIX Sec22],PLATYPUS[SP20],Plundervolt[SP20],V0LTpwn[Sec20],CLKSCREW[Sec17]、
AMD SEVのPWRLEAK [DIMVA23]、
Arm TrustZoneのVoltJockey[CCS19]

* [Cryonics: Trustworthy Function-as-a-Service using Snapshot-based Enclaves [SoCC23]](https://dl.acm.org/doi/abs/10.1145/3620678.3624789)
SGXのボトルネックについてまとまっている論文。

* [KVSEV: A Secure In-Memory Key-Value Store with Secure Encrypted Virtualization [SoCC23]](https://dl.acm.org/doi/abs/10.1145/3620678.3624658)
AMD SEVのメモリに対するActive DRAM Corruption (ADC) Attackに対する対策のKVSEV

#### 2023/10/29

* [Attesting AMD SEV-SNP Virtual Machines with SPIRE [ACM Latin-American Symposium on Dependable Computing (LADC23)]](https://dl.acm.org/doi/pdf/10.1145/3615366.3615419?casa_token=aP-oQ_lSD08AAAAA:InFwhyVvjR9bUKw9pJTXZQVtnwLaF6mEy1SucNjldHnQt-ZPdyapIJaU7466EQmNe9gwZl_BoheKDlo)
SPIFFE(Secure Production Identity Framework For Everyone ソフトウェアを安全に識別するための標準仕様)を使ったAttestationには興味あり

* [Confidential Consortium Framework: Secure Multiparty Applications with Confidentiality, Integrity, and High Availability [VLDB23]](https://github.com/microsoft/CCF/blob/main/CCF-PAPER-VLDB-2023.pdf)
MicrosoftのプロジェクトCCF (Confidential Consortium Framework)
Github  https://github.com/microsoft/CCF

* [Putting a Padlock on Lambda--Integrating vTPMs into AWS Firecracker [arXiv23] (https://arxiv.org/pdf/2310.03522.pdf)
vTPMをAWS Firecrackerに入れる話は興味深い。

* [Unikernels Motivations, Benefits and Issues: A Multivocal Literature Review [ESAAM 2023]](https://dl.acm.org/doi/pdf/10.1145/3624486.3624492)
Unikernelは興味があるけど手が出せていない。
サーベイ的な論文で興味あり。

* [Unikernels Motivations, Benefits and Issues: A Multivocal Literature Review [ESAAM 2023]](https://dl.acm.org/doi/pdf/10.1145/3624486.3624492)
Unikernelは興味があるけど手が出せていない。
サーベイ的な論文で興味あり。

* [DRoT: A Decentralised Root of Trust for Trusted Networks [Information and Communications Security, ICICS 2023]](https://link.springer.com/chapter/10.1007/978-981-99-7356-9_40)
非中央集権型Root of Trustに興味あり。
Distributed（分散）はリソースを中心に考えるもの。
負荷軽減、耐障害など。
Decentralized（非中央集権）は管理を中心にかんがえるもの。分権、匿名性など。

* [FPGA/AI-Powered Data Security for IoT Edge Computing Platforms: A Survey and Open Issues [ICIT 2023: Intelligence of Things: Technologies and Applications]](https://link.springer.com/chapter/10.1007/978-3-031-46573-4_1)
FPGAのIoT利用的な論文。

* [Design of a Secure Firmware Over-The-Air for Internet of Things System [ICIT 2023: Intelligence of Things: Technologies and Applications]](https://link.springer.com/chapter/10.1007/978-3-031-46749-3_30)
IoTのファームウェアアップデート論文

* [A Quantum Computer Trusted Execution Environment,[IEEE Computer Architecture Letters 2023]](https://ieeexplore.ieee.org/abstract/document/10288020)
量子コンピュータのTEE
ここまでTEEがきたか？
Yale UniversityのJakub Szefer先生だがらTEEは専門ですね。

* [Implementing CRYSTALS Kyber and Dilithium in Intel SGX Secure Enclaves [IEEE International Conference on Cryptography, Informatics, and Cybersecurity (ICoCICs2023)]](https://ieeexplore.ieee.org/abstract/document/10277539)
NIST NIST Post-Quantum Cryptography (PQC) のCRYSTALSをIntel SGXで実装する話

* [Crystalor: Persistent Memory Encryption Mechanism with Optimized Metadata Structure and Fast Crash Recovery [Cryptology ePrint Archive 2023]](https://eprint.iacr.org/2023/1630.pdf)
東北大の上野先生論文。Intel SGXやAMD SEVのメモリ暗号比較あり。
Cache-RandomizationのSCARF [USENIX Sec 23]を連想

* [SecV: Secure Code Partitioning via Multi-Language Secure Values [Middleware ’23]](https://arxiv.org/pdf/2310.15582.pdf)
SGXでコードパーティションする話。

* [The K2 Architecture for Trustworthy Hardware Security Modules [1st Workshop on Kernel Isolation, Safety and Verification]](https://dl.acm.org/doi/pdf/10.1145/3625275.3625402)
SOSP23で併設されたワークショップ。
https://kisv-workshop.github.io/program/
Hardware security modules (HSMs)であるK2アーキテクチャの提案。

#### 2023/10/22

* [Remote attestation of confidential VMs using ephemeral vTPMs [ACSAC2023]](https://mars-research.github.io/doc/2023-acsac-svsm-vtpm.pdf)
ephemeral vTPMってAMD SEVのecure VM service module (SVSM)を使うらしい。
ACSACらしい論文だ。
ephemeral vTPMに惹かれる。

* [SledgeHammer: Amplifying Rowhammer via Bank-level Parallelism [USENIX Sec 2024]](https://yuval.yarom.org/pdfs/KangWKSTGKY24.pdf)
RowHammerの強化版らしい。
もうUSENIX Sec 24か。

* [On the (In)Security of Manufacturer-provided Remote Attestation Frameworks in Android [ESORICS 2023]](https://zhouziyi1.github.io/papers/ESORICS23-MARA.pdf)
AndroidのRemote Attestationには興味あり。
githubもある
https://github.com/zhouziyi1/MARA

* [Revisiting Automotive Attack Surfaces: a Practitioners' Perspective [IEEE S&P 2024]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a080/1RjEaOV6EQE)
もう作者自身でなく、IEEE のHPからIEEE S&P 2024の論文がダウンロードでいる。
そういう時代になったのか。
鬼が笑う、は古い

* [Hardware Root-of-Trust Support for Operational Technology Cybersecurity in Critical Infrastructures [IEEE HPEC 2023]](https://ieee-hpec.org/wp-content/uploads/2023/09/126.pdf)
ざっと見ると
Table I. Hardware RoT Architectures and Mitigated Attacks
がメインかな。

* [Towards a Privacy-preserving Attestation for Virtualized Networks [European Symposium on Research in Computer Security (ESORICS2023)]](https://u-picardie.hal.science/hal-04243661/document)
ここでも
TPM remote attestation
だ。

* [BUSted!!! Microarchitectural Side-Channel Attacks on the MCU Bus Interconnect [IEEE S&P 2024]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a062/1RjEazNfZ5u)
Armv8 Cortex-M MCUs with TrustZone-M への攻撃は興味深い。

#### 2023/10/15

* [What Serverless Computing Is and Should Become: The Next Phase of Cloud Computing [CACM 2021]](https://dl.acm.org/doi/pdf/10.1145/3406011)
サーバーレスコンピューティングの解説。
通信でaggregationとbroadcastに分けているのが面白い。
セキュリティにもかなり言及。

* [Trusted Firmware for a Research Computer [Bachelor’s Thesis ETH 2023]](https://danielschwyn.ch/assets/publications/legnani_bsc_2023.pdf)
Arm Trusted Firmware (ATF)の記述が興味深い。

* [Applying Software-Based Side-Channels to Hardware Vulnerabilities  [Ph.D thesis of University of Michigan 2023]](https://deepblue.lib.umich.edu/handle/2027.42/177981)

* [Accountable Decryption made Formal and Practical [ICAR Eprint 2023]](https://eprint.iacr.org/2023/1519.pdf)
Accountable Decryptionのホームページ。
http://121.41.111.120/ 
サービスでは時間指定した暗号文が、時間経過後に復号できるようだがうまく試せない。
http://121.41.111.120/service.html 

* [Case Study: Securing Embedded Linux Using CHERI [arXiv2023]](https://arxiv.org/pdf/2310.00933.pdf)
CHERI-Linuxのホームページ。
RISC-V QEMUで動くようだ。
https://github.com/cheri-linux Capability Hardware Enhanced RISC Instructions (CHERI)には今日があるので試してみたい。

* [Towards a debuggable kernel design [arXiv 2023]](https://arxiv.org/pdf/2310.05399.pdf)
タイトルに惹かれた。
カーネルデバッグのサーベイに使える

* [No Forking Way: Detecting Cloning Attacks on Intel SGX Applications [arxiv 2023]](https://arxiv.org/pdf/2310.03002.pdf)
Table 1: Summary of our analysis of SGX applications
がよい。
Source codeの有無とRollback と Cloningの脆弱性の有無の一覧。

* [DASICS: Enhancing Memory Protection with Dynamic Compartmentalization [arXiv 2023]](https://arxiv.org/pdf/2310.06435.pdf)
Dynamic Compartmentalizationに惹かれる。
DASICS(Dynamic in-Address-Space Isolation by Code Segments)のgithub
https://github.com/DASICS-ICT

* [ISA Extensions of Shuffling Against Side-channel Attacks [IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems 2023]](https://ieeexplore.ieee.org/abstract/document/10275013)
サイドチャネル攻撃をRISC-Vの命令拡張で行う話。

#### 2023/10/07

* [Trusted Firmware for a Research Computer [ETH Zurich Bachelor’s Thesis 2023]](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/634201/2023-08_BT_Alessandro_Legnani.pdf)
ATF: Arm Trusted Firmwareの記述は興味深い。

* [NIST SPECIAL PUBLICATION 1800-22 Mobile Device Security: Bring Your Own Device (BYOD)](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=956506)
サイバーセキュリティリスクとプライバシーリスクの図
Figure 3-1 Cybersecurity and Privacy Risk Relationship
が興味深い。

* [Galápagos: Developing Verified Low-Level Cryptography on Heterogeneous Hardware [CCS2023]](http://www.contrib.andrew.cmu.edu/~bparno/papers/galapagos.pdf)
CSS’23の論文。

* [TC4SE: A High-performance Trusted Channel Mechanism for Secure Enclave-based Trusted Execution Environments　[Information Security Conference (ISC'23)]](https://lirias.kuleuven.be/4111625?limo=0)
TLSでauthentication primitivesを分けてTEE実行するらしい。

* [Towards An SGX-friendly Java Runtime [IEEE Transactions on Computers 2023]](https://www.computer.org/csdl/journal/tc/5555/01/10268860/1QV8zlMGs36)

* [SEnFuzzer: Detecting SGX Memory Corruption via Information Feedback and Tailored Interface Analysis [RAID23]](https://dl.acm.org/doi/abs/10.1145/3607199.3607215)
SGXのFuzzing

* [PACTA: An IoT Data Privacy Regulation Compliance Scheme Using TEE and Blockchain [IEEE Internet of Things Journal 2023]](https://ieeexplore.ieee.org/abstract/document/10268608)
IoTのSGXってことはIntel CoreシリーズのSGX?

#### 2023/09/30

* [Hardware Specification Aware Timing Side Channel Security Analysis, IEEE International System-on-Chip Conference [SOCC2023]](https://ieeexplore.ieee.org/abstract/document/10256749)
ハードウェア仕様から分かるタイミングサイドチャネル攻撃

* [Lessons Learned in Hardware-Assisted Operating System Security [Ph.D thesis of University of Toronto 2023]](https://security.csl.toronto.edu/wp-content/uploads/2023/09/whuang_phdthesis_2023.pdf)
ハードウェア支援があるOSセキュリティのサーベイ。
目次をみるとTEE関連の記載が多い。

* [Achieving Security and Privacy via Encrypted Architectures [Ph.D thesis of University of Michigan 2023]](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/177814/lbiernac_1.pdf)
暗号アーキテクチャによるセキュリティとプライバシーの実現。博士論文。
これは私の関連プロジェクトで必要かも。
完全性は？Merkle treeが検索してもない。

* [To attest or not to attest, this is the question–Provable attestation in FIDO2 [ePrint 2023]](https://eprint.iacr.org/2023/1398.pdf)
FIDO2のAttestaion論文

* [Memory Safety Acceleration on RISC-V for C Programming Language [Ph.D thesis of University of New South Wales 2023]](https://unsworks.unsw.edu.au/entities/publication/dd7489f5-e512-4c53-ab53-139a88d74b3a)

* [Interface Sanitization and Real-Time Scheduling for Enclaved Execution [Ph.D thesis of KU Leuven 2023]](https://lirias.kuleuven.be/4111233?limo=0)
論文自体は見つからないがTEEのためのInterface Sanitizationは興味がある。
SGXでもECALL/OCALLではedger8rと呼ぶ検証がある。

* [IoTrust - a HW/SW framework supporting security core baseline features for IoT [Conference on Computer Science and Intelligence Systems 2023]](https://annals-csis.org/proceedings/2023/pliks/6946.pdf)
Hardware Root of Trustのサーベイがよい。

* [UnTrustZone: Systematic Accelerated Aging to Expose On-chip Secrets [IEEE S&P 2024]](http://forte-research.com/UnTrustZone/docs/UnTrustZone_version_v0.pdf)
最初はタイトルに惹かれたが中身を見たら面白そうだった。調べたら[IEEE S&P 2024]論文だった。

* [Mitigating Microarchitectural Vulnerabilities to Improve Cloud Security and Reliability [Ph.D thesis of University of Michigan 2023]](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/177731/kevlough_1.pdf)
Spectreなどのマイクロアーキテクチャ脆弱性の博士論文

* [SyzTrust: State-aware Fuzzing on Trusted OS Designed for IoT Devices [IEEE S&P 2024, arXiv2023]](https://arxiv.org/pdf/2309.14742.pdf)
Cortex MのFuzzing。これもIEEE S&P 2024だ。
Githubページ
https://github.com/SyzTrust


#### 2023/09/23

* [ARM Security Technology
Building a Secure System using
TrustZone® Technology
2005-2009]](https://documentation-service.arm.com/static/5f212796500e883ab8e74531)
TrustZoneの歴史的資料ですね。

* [PARseL: Towards a Verified Root-of-Trust over seL4 [IEEE/ACM International Conference on Computer-Aided Design (ICCAD) 2023]](https://arxiv.org/pdf/2308.11921.pdf)

* [A Trial to Embed RAM Encryption Scheme in Cryptographic Programs [Journal of Information Processing Vol.31 700–707 (Sep. 2023)]](https://jstage.jst.go.jp/article/ipsjjip/31/0/31_700/_pdf)
松本先生の論文。
software-based RAM encryption scheme (SBRES) のツールとARMv7, ARMv8, ARMv8-AESでの評価。


* [ChaosINTC: A Secure Interrupt Management Mechanism against Interrupt-based Attacks on TEE [ACM/IEEE Design Automation Conference (DAC23)]](https://ieeexplore.ieee.org/abstract/document/10247744)
公開されているアブストラクトではRISC-Vでの実装とあるがTEEはKeystoneなのか？

* [Comprehensive Specification and Formal Analysis of Attestation Mechanisms in Confidential Computing [ICE 2023 - 16th Interaction and Concurrency Experience]](https://www.discotec.org/2023/ice_2023_preproceedings.pdf#page=90)
タイトルが気になる。GitHubページ(https://github.com/CCC-Attestation/formal-spec-TEE)
下記からスライドがダウンロードできる。
https://www.researchgate.net/publication/371936296_Comprehensive_Specification_and_Formal_Analysis_ofAttestation_Mechanisms_in_Confidential_Computing

* [Evaluating the Security Posture of Real-World FIDO2 Deployments [CCS23]](https://dhruvkuchhal.com/papers/kuchhal2023evaluating.pdf)
FIDO2のセキュリティ評価。

* [Capacity: Cryptographically-Enforced In-Process Capabilities for Modern ARM Architectures (Extended Version) [arXiv23]](https://arxiv.org/pdf/2309.11151.pdf)　ArmのPointer Authentication (PA) とMemory Tagging Extension (MTE)を活用。

* [Formal Specification and Verification of Secure Information Flow for Hardware Platforms [UC Berkeley Electronic Theses and Dissertations 2023]](https://escholarship.org/content/qt48v179tb/qt48v179tb.pdf)

#### 2023/09/16
* [Fortified-Grid: Fortifying Smart Grids through the Integration of the Trusted Platform Module in Internet of Things Devices [Information 2023, 14(9)]](https://www.mdpi.com/2078-2489/14/9/491)
TPMをIoT Smart Gridで使う話。

* [ACM Qeue Volume 21, Issue 4 - Confidential Computing](https://queue.acm.org/issuedetail.cfm?issue=3623393)
コンフィデンシャルコンピューティング特集。
4本の記事が興味深い

Confidential Computing: Elevating Cloud Security and Privacy

Hardware VM Isolation in the Cloud:
Enabling confidential computing with AMD SEV-SNP technology

Why Should I Trust Your Code?:
Confidential computing enables users to authenticate code running in TEEs, but users also need evidence this code is trustworthy.

Creating the First Confidential GPUs:
The team at NVIDIA brings confidentiality and integrity to user code and data for accelerated computing.

* [Memo
Protecting Accelerator Execution with Arm Confidential Computing Architecture [ETH, Master Thesis 2023]](https://abertschi.ch/blog/2023-cca-trusted-peripherals/eth_mthesis_cca.pdf)
Armv9-Aで有効になる仮想化対応TEEのCCAでアクセラレータを使う研究。
Armの
Fixed Virtual Platform (FVP)シミュレータを利用
https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms

* [Assume but Verify: Deductive Verification of Leaked Information in Concurrent Applications [CCS23]
](https://arxiv.org/pdf/2309.03442.pdf)

#### 2023/09/09
* [TEEVseL4: Trusted Execution Environment for Virtualized seL4-based Systems [RTCSA23]](https://mhamad.me/papers/2023-RTCSA23-TEEVseL4.pdf)
Arm TrustZone + 仮想化 + OP-TEE + SeL4 は興味深い。
新潟の朱鷺メッセで行われていたのか Embedded and Real-Time Computing Systems and Applications(RTCSA’23)

* [Crop Enclave Interface for SGX Programs [JCC 23]](https://ieeexplore.ieee.org/abstract/document/10229525)
悪意のあるデータをSGXメモリに注入してメモリ破損を起こす入力を防ぐCropSGXの提案

* [A buffer overflow detection and defense method based on RISC-V instruction set extension [Springer Cybersecurity, 2023]](https://link.springer.com/article/10.1186/s42400-023-00164-x)


#### 2023/09/02

* [Hardware-Software Codesign for Mitigating Spectre [Workshop on Programming Languages for Architecture 2023]](https://hnemati.github.io/paper/plarch23.pdf)
PLDI2023併設をworkshop。実質２ページの論文。
プログラムを見ると中々面白そう。
https://pldi23.sigplan.org/home/plarch-2023#event-overview

* [Container-based Virtualization for Real-Time Industrial Systems–A Systematic Review [ACM Computing Surveys, 2023]](https://dl.acm.org/doi/pdf/10.1145/3617591)
リアルタイム産業システム用の仮想化ベースコンテナとは随分限定したサーベイ論文のようだ。

* [Remote Attestation for Constrained Relying Parties [Aalto University, Master thesis 2023]](https://aaltodoc.aalto.fi/bitstream/handle/123456789/122869/master_Moustafa_Mariam_2023.pdf)
Remote Attestationの修論。120ページ

* [The Alliance of HE and TEE to Enhance their Performance and Security [IEEE International Conference on Cyber Security and Resilience (CSR2023)]](https://ieeexplore.ieee.org/abstract/document/10224999)
タイトルから推測すると
性能とセキュリティのために準同型暗号とTEEが連携する論文？

#### 2023/08/26

* [Open-source RISC-V Input/Output Memory Management Unit (IOMMU) IP, [RISC-V Summit Europe, 2023]](https://riscv-europe.org/media/proceedings/posters/2023-06-07-Manuel-RODR%C3%8DGUEZ-abstract.pdf)
Table 1の IOMMUで出来ること。
Memory-based device context (DC) and process context (PC). 
Address translation caches. 
Hardware Performance Monitor (HPM).

* [MemoSecurity Verification of Low-Trust Architectures [CCS 23]](https://jeannin.github.io/papers/tan2023security.pdf)
Michigan大Todd Austin先生の論文。Sequestered Encryption (SE) architecture。
[Sequestered Encryption: A Hardware Technique for Comprehensive Data Privacy [SEED23]](https://csdl-downloads.ieeecomputer.org/proceedings/seed/2022/8526/00/852600a073.pdf?Expires=1693045507&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL3NlZWQvMjAyMi84NTI2LzAwLzg1MjYwMGEwNzMucGRmIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNjkzMDQ1NTA3fX19XX0_&Signature=WK9dt7MvDPYmg0uzD8nNQikoXhpFHtnJwK-yTbJxPh17nvUwZ2jbnoJWehGXEY01eP5X-0jjVXh0zp3uMWWW2VbjhhtadsoJ9OvcdMIBzztSAS96np3OP19-Doh~65te3ct5kjeCmf0UA9ruwT-WkfLs4fDGp~fKMow0ZO~9HOhNtidFBv~WC5aJG-xKoZ0VGAX4OUtEB0CrlFALp1w4yclay0koBg2q~-gErxQ7gl4TSeWykf0GkzQDSFV6d4uOSoKFaCxqRRuPpgttcwZEMH8fquXbLjxTIzFwSGv-KPDnwplbpQpMkkRv7V3Fw3mJ0dwn-yxKeTBBG7MQd-ltmw__&Key-Pair-Id=K12PMWTCQBDMDT)
がベースかな。

* [Towards a Formally Verified Security Monitor for VM-based Confidential Computing [arXiv23]](https://arxiv.org/pdf/2308.10249.pdf)
IBM Researchの論文。
RISC-VのセキュリティモニタをRustで実装

* [Root-of-Trust Architectures for Low-end Embedded Systems [UC Irvine Electronic Theses and Dissertations 2023]](https://escholarship.org/content/qt05k9t18w/qt05k9t18w.pdf)
かなり量があるがRemote Attestationにもかなり細かく書かれていて、読む必要がありそう。

* [Building Secure Systems Across All Layers [UC Irvine Electronic Theses and Dissertations 2023]](https://escholarship.org/content/qt7jg4t3c7/qt7jg4t3c7.pdf)
こちらもUC Irvine論文。
Minimizing a Smartphone’s TCB for Security-Critical Programs with Exclusively-Used, Physically-Isolated, Statically-Partitioned Hardware [MobiSys2023]の著者。

* [PARseL: Towards a Verified Root-of-Trust over seL4 [arXiv23]](https://arxiv.org/pdf/2308.11921.pdf)
UC IrvineのGene Tsudik先生のところ。
SeL4とRoot-of-Trustに興味あり。


#### 2023/08/19

* [Tailoring and Verification of the Trust Boundaries in a Heterogeneous TEE Landscape [DNS2023 Doctoral Forum]](https://csdl-downloads.ieeecomputer.org/proceedings/dsn-s/2023/2545/00/254500a173.pdf?Expires=1692431269&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2Rzbi1zLzIwMjMvMjU0NS8wMC8yNTQ1MDBhMTczLnBkZiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTY5MjQzMTI2OX19fV19&Signature=YuFH11SNplO6U4s996-~FAoQ53SdD1Y8GpCqXt9m~LMi8ZQhLECiAdWLnQRC1z2FagPnVKvPCdWLqLE1XZ4HSFsHSOiofTIWA4G~UQODKzqrrvRcjYhOMBDr3wkU4vfXUgfFfPZBKfHYjFYkia~EEPJo8C00zT9Kbps60Z12745yohaQKX0bbf62UW6AUzMh6Ytf6xDUQsSNwLb5AiVHdYVf64UalIBQKmeLoqVmeFaFKxVuCkZ-NLGdRT7gmZUI~rlxh7J0fZScyGiqFcZmKxegBulxpxNGT3fQ-pozCJQMwMDMXnnoTKvXHKJ6EgEUV-iCb3K5mTWeEshDAw~oxg__&Key-Pair-Id=K12PMWTCQBDMDT)
面白そうだ。

* [Awesome Trusted Execution Environment[DNS2023 Doctoral Forum]](https://csdl-downloads.ieeecomputer.org/proceedings/dsn-s/2023/2545/00/254500a005.pdf?Expires=1692431028&Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9jc2RsLWRvd25sb2Fkcy5pZWVlY29tcHV0ZXIub3JnL3Byb2NlZWRpbmdzL2Rzbi1zLzIwMjMvMjU0NS8wMC8yNTQ1MDBhMDA1LnBkZiIsIkNvbmRpdGlvbiI6eyJEYXRlTGVzc1RoYW4iOnsiQVdTOkVwb2NoVGltZSI6MTY5MjQzMTAyOH19fV19&Signature=Q2Abu~xujVmJyNPy018~XK2Y-PxD7aTfqdqAoIr6Lmpj5Mo6zm5DZIcIW0jcVPl4pJBrB4Ye5ADuH6r7CLCfj1bN5glf-vAjk2EJpfcBSi6uJxWo-FNzP1BYdq15Lceddy5c4kzQ21Ycya29DU4pTH33vqpmgJ4PAi021jKaN98ydq-fKgdga8NWh4DPxtTmhyYjeFU9MmSbSsXumTlxx~uWrLBsjlFVIKFpe~23aY5EqYL3pnZ5pd-wMDdshfAd80X5yPWsmkI5VXxB02eUFkEOgp6ppQjvxkT-bqQXciLzaUrp5THVmQyXb8U71ta0-tx-yf695lRGv2HPPWwKxw__&Key-Pair-Id=K12PMWTCQBDMDT)

* [A novel architecture to virtualise a hardware-bound trusted platform module [Future Generation Computer Systems 2023]](https://pdf.sciencedirectassets.com/271521/AIP/1-s2.0-S0167739X2300314X/main.pdf?X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJHMEUCIQDyldSO%2FNY%2F9HjCXHjg5%2BFkB6woyp4aVvMsbGyEDyLsEAIgFkEpRIt7EJehJXTdAJb6o7YyW5%2B6l%2FkDSXUlklQ89ksqvAUIof%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAFGgwwNTkwMDM1NDY4NjUiDEzZoS7G5I4xlSj%2FqyqQBZ4o4NS0Jctnxq6t2T%2BUy8%2F6SMS5exJkrVK0ireO9ExB1UcWhIzZ2O31ymUbn46lhbx9FHIO2cdmrsQplbfn55fo1RTVy2BahVXllAHVKXlcizDNrAXawxAFs1e6C0P%2Bfa6mznBFNZOCO7A2bo0kW%2FG%2FlbJeDIlYAlzx4fjiXnwT4rdeQCS6ha6DVHrR%2Ff2Ld86Zzg27dVPB3fPcYn%2Fq00ENbyE9YKYVw31fUeULh4R7fbuf8kSqJB7NLxMKeRWCheBfiUbdXrlqUXPXCraq3YTZ4ST5fBbMcADhY0mGPSMBe49CiE6r4hLcmdO3fK2M5JbaQ8I2Q8NW3wyT2CbpTLiv97yXj6AKClsbuecWoMltR76oP1xsiEi7%2BZLNwZZnoCRvBZhXwAjnnuYocVZOZEbX8%2FhFfEEtNWkBBtb0iR6abeDRy3IFZzHmL%2Bk49QLw7vQo4J3sQ5GFi5jZyc%2B8E1EcPaD9FKvh4382MsNVE%2FD%2FaxN4jA9T8YzLBxhAUGtcWeZDQNzjKN%2FXTrdPp4L3jbbP1cfvuHIJJjXGGMD4cwrv2caCXGCnLQ4irmtw5wW59cNjUnClLVQdetyL%2FMrRO9%2F3X5xJnU%2B5xuR5bGD5PrEeeqhqHbqagjGSQY8qbVxru4OspkrgC2GzPLO%2FNVR0acCWRvjmXMSANl9eKGG9f6LPOAxYhn5gWhBDlz4BCYY1ehEeu2rwoym%2F2GbUwFkABoE4TCpx4reQmE%2Bcm9Emyng2xv2cV9TtXxE9YiLzaGx%2Bsod4gFZ7DplOcHrjABtPpotwp4dSpum9ZocTmfc0Cq%2FdBX%2B866JO0jda%2Bal0MpDxHGebpDXuMNA9bEzS8UwxfJGJfjANS47yJGtxEyQi9XpZMIbdgacGOrEBVRbQVReVfSszNC4TTKSgusWd5KO2%2Fz7JAUvKpJ57CECBrhn%2Fe1NAh2EVKoucKheNwqx5%2FplmtQ35dU9WojvqohZZd86vftUsqm3AxPzZxrO4dVe9dX9v5yTkaDWltOunDTp4%2FY%2FYKLgbqUAOvFjsDo37QYMUEvU4Vz62pxzzhjk7PSUarMcufHLRvOzfBdkE1MgkqXCuhKoSOWCD1%2Bt%2F%2BqPXhWNEMb8mf5kpxBv45ffG&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20230819T074823Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAQ3PHCVTYZLZYDHMK%2F20230819%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=214517329beba12f30e0c056bcc50f982b27ea554045086485677a47386e0625&hash=6f48e0c5551babb58f7d31bf3c282c6e50b646bff01943d130f5f8ffb96d20e7&host=68042c943591013ac2b2430a89b270f6af2c76d8dfd086a07176afe7c76c2c61&pii=S0167739X2300314X&tid=spdf-35208618-fbc5-486c-b22a-15a2c7de3235&sid=5e1d7d792d66884aca18fcf2c63a70378634gxrqa&type=client&tsoh=d3d3LnNjaWVuY2VkaXJlY3QuY29t&ua=101657055d5e040c560356&rr=7f90cb3d4e8be380&cc=jp)
vTPMの記述が気になる。

* [FlexSEE: a Flexible Secure Execution Environment for protecting data-in-use [Invited Paper, ACM Computing Frontiers 2023]](https://dl.acm.org/doi/pdf/10.1145/3587135.3592170)
IBM Thomas J. Watson Research Centerの論文。Hardware Trust Zone (HTZ)がキーワード

* [Decentralized SGX-Based Cloud Key Management [International Conference on Network and System Security, NSS 2023]](https://link.springer.com/chapter/10.1007/978-3-031-39828-5_18)
面白そうだが論文が読めない。

* [Universal Remote Attestation for Cloud and Edge Platforms [ARES '23]](https://dl.acm.org/doi/abs/10.1145/3600160.3600171)
アブストの
We implemented and evaluated the framework for Trusted Platform Modules (TPM), AMD SEV-SNP attestation, and ARM PSA Entity Attestation Tokens (EATs).
が気になる

* [Challenges with Passwordless FIDO2 in an Enterprise Setting: A Usability Study [arXiv23]](https://arxiv.org/pdf/2308.08096.pdf)


#### 2023/08/12

* [PMU-Spill: A New Side Channel for Transient Execution Attacks [EEE Transactions on Circuits and Systems I]](https://ieeexplore.ieee.org/abstract/document/10207022)
Performance Monitor Unit (PMU)の脆弱性を見つけることもすごいが、それからのIntel SGXの攻撃につなげるのも面白い。

* [Decentralized Translator of Trust: Supporting Heterogeneous TEE for Critical Infrastructure Protection [arXiv23だけどBlockchain and Secure Critical Infrastructure 23]](https://arxiv.org/pdf/2308.01474.pdf)
分散したTEEを統合する調整メカニズムである DHTee の提案。ブロックチェーンがベース。
TEE テクノロジーの可能性を最大限に引き出す分散型調整メカニズムである DHTee の提案。DHTee ではブロックチェーンを使用して、異種 TEE 環境における主要な TEE 機能、特に認証サービスをサポートする

* [RV-CURE: A RISC-V Capability Architecture for Full Memory Safety [arXiv23]](https://arxiv.org/pdf/2308.02945.pdf)
RISC-Vメモリセキュリティ。類似研究。
Fat pointerではCHERI capability modelと
Intel Memory Protection Extensions:MPX。
Memory taggingではSPARC Application Data Integrity (ADI)とArm Memory Tagging Extension (MTE) 

* [Integration of the DICE specification into the Keystone framework [Master Thesis 23]](https://webthesis.biblio.polito.it/27657/1/tesi.pdf)
RISC-VのTEEであるKeystoneにTCGのDICE:Device Identifier Composition Engineを適用させる話。
ソースコード　https://github.com/valerio1805/my_keystone

* [Quarantine: Mitigating Transient Execution Attacks with Physical Domain Isolation [RAID23]](https://download.vusec.net/papers/quarantine_raid23.pdf)
Spectre/MeltdownなどのTransient Execution Attackを防ぐため異なるCPUコアで実行するようにするQuarantine.
ソース https://github.com/vusec/quarantine

* [A Security and Usability Analysis of Local Attacks Against FIDO2 [arXiv23]](https://arxiv.org/pdf/2308.02973.pdf)
FIDO2への攻撃は興味あり

* [Enabling Secure and Efficient Data Analytics Pipeline Evolution with Trusted Execution Environment [VLDB23]](https://dl.acm.org/doi/abs/10.14778/3603581.3603589)
SecCask: a TEE-based data analytics pipeline management system.

* [Integration of Remote Attestation into IEC 61850 [IEEE Belgrade PowerTech 23]](https://ieeexplore.ieee.org/abstract/document/10202741)
保護監視制御装置（IED：Inteligent Electoronic Device）の相互運用性確保のための国際規格であるEC 61850にRemote Attestationを適用する

* [Hash-Based Direct Anonymous Attestation [PQCrypto 2023]](https://link.springer.com/chapter/10.1007/978-3-031-40003-2_21)
PQC CryptoでDAAの話がでたのか


#### 2023/08/06

* [Firmware Integrity Protection: A Survey [IEEE Access 23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10196361)
図による用語説明がよい。
FIGURE 5. A taxonomy of secure firmware update mechanisms. 
FIGURE 6. A taxonomy of attestation mechanisms. 
FIGURE 9. A taxonomy of secure boot mechanisms. 

* [SEV-Step A Single-Stepping Framework for AMD-SEV [arXiv23]](https://arxiv.org/pdf/2307.14757.pdf)
AMD-SEVのVM内のホストOSからシングルステップ実行できるようになる。
用途はデバッグかと思ったけどマイクロアーキテクチャ攻撃研究の基礎を築くためらしい。

* [xOS: The End Of The Process-Thread Duo Reign [ApSys23]](https://dl.acm.org/doi/abs/10.1145/3609510.3609817)
プロセスとスレッドの抽象化は曖昧。
xOSでは抽象化を統合し、簡単に使用できるようにする。
xOS では分離コンテキスト (IC: Isolation Context) の概念を導入

* [Hardware-assisted Live Kernel Function Updating on Intel Platforms [IEEE Transactions on Dependable and Secure Computing 23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10197440)
x86 SMMとSGXを使ってLinuxのカーネル関数を更新するKSHOT

* 米国研究予算を管理するNSFのビジョンペーパ
211ページ
List of Attendeesは凄いメンバー [Secure and Trustworthy Computing 2.0 
Vision Statement 
Prepared for the Secure and Trustworthy Computing Program, 
National Science Foundation Date: July 27, 2023](https://arxiv.org/ftp/arxiv/papers/2308/2308.00623.pdf)


#### 2023/07/30

* [On Borrowed Time – Preventing Static Power Side-Channel Analysis [arXiv23]](https://arxiv.org/pdf/2307.09001.pdf)
Yuval Yarom先生がUniversity of Adelaideから
Ruhr University Bochumに移っていた
[https://yuval.yarom.org](https://t.co/DKcBd51fZj)

* [Proling with Trust: System Monitoring from Trusted Execution Environments [2023]](https://assets.researchsquare.com/files/rs-3169665/v1_covered_63751076-8387-429e-8296-3f3cc4c3ed34.pdf)
TEE内からOSのシステムモニタを行う論文

* [Open-Source, End-to-End Auditable Tapeout of Hardware Cryptography Module [IEEE International Symposium on Circuits and Systems (ISCAS23)]](https://ieeexplore.ieee.org/abstract/document/10181702)
暗号化ハードウェアに対する完全に監査可能なチップ設計について。

* [IRIS: An embedded secure boot for IoT devices [Internet of Things, Volume 23]](https://www.sciencedirect.com/science/article/pii/S254266052300197X)
E-LUKSのソースコード(https://github.com/germancq/ELUKS/tree/main/examples/bootloader)

* [Service Caching and Computation Reuse Strategies at the Edge: A Survey [ACM Computing Surveys, 2023]](https://dl.acm.org/doi/pdf/10.1145/3609504)
USNEIXで発表されたCache攻撃を防ぐ
AutoLock: Why Cache Attacks on {ARM} Are Harder than You Think
がないのが気になる

* [On the Creation of a Secure Key Enclave via the Use of Memory Isolation in Systems Management Mode [Conference on Cloud Computing, GRIDs, and Virtualization 2023]](https://rke.abertay.ac.uk/ws/portalfiles/portal/64292991/Ferguson_OnTheCreationSecure_Publsihed_2023.pdf)
SMMからSecure Key Enclaveを作る話？

* [On the Creation of a Secure Key Enclave via the Use of Memory Isolation in Systems Management Modeonference on Cloud Computing, GRIDs, and Virtualization 2023)](https://rke.abertay.ac.uk/ws/portalfiles/portal/64292991/Ferguson_OnTheCreationSecure_Publsihed_2023.pdf)
SMMからSecure Key Enclaveを作る話？

* [SoK: Design, Vulnerabilities and Defense of Cryptocurrency Wallets [arXiv23]](https://arxiv.org/pdf/2307.12874.pdf)
暗号通貨ウォレットの脆弱性と対処の論文

* [Execution at RISC: Stealth JOP Attacks on RISC-V Applications [arXiv23]](https://arxiv.org/pdf/2307.12648.pdf)
RISC-VのJump Oriented Programmingについて.
参考URL　ROPがガジェットがある.
[https://github.com/JonathanSalwan/ROPgadget…](https://t.co/h3PPfiwFSy) 
[https://github.com/radareorg/radare2…](https://t.co/GSbveofNbC)

* [HasTEE: Programming Trusted Execution Environments with Haskell [Haskell ’23]](https://arxiv.org/ftp/arxiv/papers/2307/2307.13172.pdf)
Haskellで書くTEE

* [On Architecting Fully Homomorphic Encryption-based Computing Systems [Springer 23]](https://link.springer.com/book/10.1007/978-3-031-31754-5)
この本買うべきか？完全準同型暗号ベースのコンピュータシステムのアーキテクチャ。
Amazonでもある。

* [Shimware: Toward Practical Security Retrofitting for Monolithic Firmware Images [RAID23]](https://sites.cs.ucsb.edu/~vigna/publications/2023_RAID_Shimware.pdf)
githubにはまだない。
[https://github.com/ucsb-seclab/shimware…](https://t.co/RgXkSoZ9OG)



#### 2023/07/22
* [CGuard: Scalable and Precise Object Bounds Protection for C [(ISSTA ’23]](https://dl.acm.org/doi/abs/10.1145/3597926.3598137)
SGXBounds [EuroSys '17]は境界外保護を提供するが、32 ビットを超えるアドレス空間をサポートできない。これを克服するCGuardの提案。

* [Trusted Heterogeneous Disaggregated Architectures [APSys ’23]](https://dse.in.tum.de/wp-content/uploads/2023/07/tdos_apsys23_rev1.pdf)
virtual TEE (vTEE)!!!
仮想化されたTEEは面白ろそうだけど、実際のハードは
We plan to implement the hardware components upon FPGA-based SmartNICs
なのか？

* [Raft: Hardware-assisted Dynamic Information Flow Tracking for Runtime Protection on RISC-V [RAID 23]] (https://cse.sustech.edu.cn/faculty/~zhangfw/paper/raft-raid23.pdf)
software based DIFT (Dynamic Information Flow Tracking)の代表
Intel PIN,
DynamoRIO,
Dynamic Binary Instrumentation (DBI)

* [Fuzzing SGX Enclaves via Host Program Mutations [EuroSP23]]( https://www.computer.org/csdl/proceedings-article/eurosp/2023/651200a472/1OFthwro2pW)
昨年のUSENIX Sec22の
SGXFuzz: Efficiently Synthesizing Nested Structures for SGX Enclave Fuzzing
との比較が知りたい。

* [Overview of System‐Level Security Technologies based
on ARM TrustZone [Frontiers in Computing and Intelligent Systems 2023]](https://drpress.org/ojs/index.php/fcis/article/view/10304/10026)

TCG TPMとの関係が書かれているので気になる。

* [You Can Hide but You Can't Verify: On Side-channel Countermeasure Verification](http://essay.utwente.nl/96282/1/brattinga_MA_EEMCS.pdf)
タイトルが面白い。

#### 2023/07/18

* [Intel® TDX Module Architecture Specification: TD Migration](https://cdrdv2-public.intel.com/733578/intel-tdx-module-1.5-td-migration-spec-348550002.pdf)
Intel TDXのMigrtaion仕様

* [SoK: Confidential Quartet - Comparison of Platforms for Virtualization-Based Confidential Computing [IEEE Secure and Private Execution Environment Design (SEED'22)]](https://lucris.lub.lu.se/ws/portalfiles/portal/124058517/SoK_confidential_quartet.pdf)
Confidential Computingのサーベイ。
Migrationが参考になった


#### 2023/07/16
* [Arm Morello Programme: Architectural security goals and known limitations [Technical Report, University of Cambridge 2023]](https://cl.cam.ac.uk/techreports/UCAM-CL-TR-982.pdf)
Arm Morelloプログラムと言うのでタイトルに惹かれたが、これは書きかけ

* [A Survey of Recent Developments in Testability, Safety and Security of RISC-V Processors [IEEE European Test Symposium (ETS23)]](https://ieeexplore.ieee.org/abstract/document/10174099)

* [CHEX-MIX: Combining Homomorphic Encryption with Trusted Execution Environments for Oblivious Inference in the Cloud [Euro S&P23]](https://www.computer.org/csdl/proceedings-article/eurosp/2023/651200a073/1OFtheevk7m)
準同型暗号とTEEの融合。この論文はcryptology eprint 2021でもある？
[https://eprint.iacr.org/2021/1603](https://t.co/xMzuBiGo72)

* [DHTee: Decentralized Infrastructure for Heterogeneous TEEs [IEEE International Conference on Blockchain and Cryptocurrency(ICBC23)]](https://ieeexplore.ieee.org/abstract/document/10174906)
非集中なヘテロなTEE

* [A Key to Embedded System Security: Locking and Unlocking Secrets with a Trusted Platform Module [IEEE European Symposium on Security and Privacy Workshops (EuroS&PW23)]](https://www.computer.org/csdl/proceedings-article/eurospw/2023/272000a329/1OFtfwCiWt2)
組込みでTPMを使う話。

* [RIO: Return Instruction Obfuscation for Bare-metal IoT Devices [IEEE Access23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10177731)
Return Oriented Programming (ROP)を防ぐためにReturnを難読化する論文。面白そう。
Retrun Less Kernelが発表されたのがEuroSys10だから13年前。

* [Towards Runtime Customizable Trusted Execution Environment on FPGA-SoC [arXiv23]](https://arxiv.org/ftp/arxiv/papers/2307/2307.04375.pdf)
FPGA-SoCとTEEについては大変興味あり。

* [Memory Analysis Based Estimation of Hook Point by Virtual Machine Monitor [[http://ijnc.org](https://t.co/dGaHtcRIyQ), July 2023]](https://jstage.jst.go.jp/article/ijnc/13/2/13_273/_pdf)
岡山県立大の佐藤先生。
System Call命令一覧が興味深い。
Arm swi
Arm64 svc 
MIPS syscall
RISC-V ecall
x86-32 sysenter
x86-64 syscall

* [Enabling Realms with the Arm Confidential Compute Architecture [USENIX Login; 2023]](https://usenix.org/sites/default/files/login2023_cca_rev.pdf)
Arm CCAに関する論文。コロンビア大のJason Nieh先生

#### 2023/07/08
USENIX Sec23でEnclave論文

Reusable Enclaves for Confidential Serverless Computing 

EnigMap: External-Memory Oblivious Map for Secure Enclaves

AEX-Notify: Thwarting Precise Single-Stepping Attacks through Interrupt Awareness for Intel SGX Enclaves

USENIX Sec23　Arm関連セッション

Oops..! I Glitched It Again! How to Multi-Glitch the Glitching-Protections on ARM TrustZone-M

SHELTER: Extending Arm CCA with Isolation in User Space

Hot Pixels: Frequency, Power, and Temperature Attacks on GPUs and Arm SoCs

* [An OP-TEE Energy-Efficient Task Scheduling Approach Based on Mobile Application Characteristics [IASC 2023]](https://cdn.techscience.cn/files/iasc/2023/TSP_IASC-37-2/TSP_IASC_37898/TSP_IASC_37898.pdf)
OP-TEE上のTA(Trusted Application)のスケジューリングは興味があるが、多くのTAはPassiveだと思うので気になる。

* [Exploiting the DICE specification to ensure strong identity and integrity of IoT devices](https://www.researchgate.net/profile/Enrico-Bravi/publication/371874765_Exploiting_the_DICE_specification_to_ensure_strong_identity_and_integrity_of_IoT_devices/links/649a985cc41fb852dd351463/Exploiting-the-DICE-specification-to-ensure-strong-identity-and-integrity-of-IoT-devices.pdf)
TPM相当の機能を提供するDevice Identifier Composition Engine (DICE)をRISC-V PMP使って実装する。
Initial Device Identifier (IDevID)とLocal Device Identifier (LDevID)も使う。

* [TimeClave: Oblivious In-enclave Time series Processing System [arXiv23]](https://arxiv.org/pdf/2306.16652.pdf)
SGX+ORAMの論文。
SGX+ORAMについては早稲田の岩田さんも作っていた。
https://github.com/cBioLab/BiORAM-SGX

* [Secure storage systems for untrusted cloud environments [The University of Edinburgh, Ph.D. Thesis 2023]](https://era.ed.ac.uk/bitstream/handle/1842/40750/BailleuM_2023.pdf)
SPEICHER[USENIX FAST18],  AVOCADO [USENIX ATC19] 
TEE-Perf[DSN19] を通したMaurice Bailleu氏の博士論文

* [Hardware Security Training, Hands-on! [Springer, 2023]](https://link.springer.com/book/10.1007/978-3-031-31034-8)

#### 2023/07/01
* [A Genetic Algorithm for a Spectre Attack Agnostic to Branch Predictors [CARRV2023]](https://carrv.github.io/2023/papers/CARRV2023_paper_4_Bourgeoisat.pdf)
Branch Precitionを使うSpectreに対して遺伝的アルゴリズムを使う話は興味深い。
テストベットはRISC-V Boom。
このようなテストができるRISC-Vは研究基盤としてよい。
* [A Survey on Hardware Security: Current Trends and Challenges [IEEE Access23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10159361)
ハードウェアセキュリティの分類が参考になる。
Side-channel and covert channel, 
Hardware Trojan, 
IP piracy, 
Counterfeiting, 
Reverse Engineering, 
Snooping, 
DoS, 
Buffer overflow, 
Others

* [FORENSICS FROM TRUSTED COMPUTING AND REMOTE ATTESTATION [Master’sThesis 2023]](http://jultika.oulu.fi/files/nbnfioulu-202306152531.pdf)
TPMのRemote Attestationについて。
Table2.PCR Usageが参考になる。

* [Metal: An Open Architecture for Developing Processor Features [HotOS'23]](https://dl.acm.org/doi/abs/10.1145/3593856.3595915)
今更ながらだが[HotOS XIX](https://sigops.org/s/conferences/hotos/2023/program.html)
のプログラムを眺めるとCPUにまで手を入れる論文が多い。

* [Detecting and Mitigating Cache Side Channel Threats on Intel SGX[26th International Conference on Computer Supported Cooperative Work in Design (CSCWD)]](https://ieeexplore.ieee.org/abstract/document/10152573)
SGXのasynchronous enclave exits (AEX)を使うらしい。
よく考えるなー。

* [Combined Internal Attacks on SoC-FPGAs: Breaking AES with Remote Power Analysis and Frequency-based Covert Channels 
[workshop on the Security of Software/Hardware Interfaces (SLIM)2023]](https://silm-workshop.github.io/2023-papers/silm2023-soc-aes.pdf)
IEEE S&P Europe併設
Zynq-7000SoCFPGAでの評価。

* [CHEX-MIX: Combining Homomorphic Encryption with Trusted Execution Environments for Two-party Oblivious Inference in the Cloud [IEEE S&P Europe 23]](https://ieee-security.org/TC/EuroSP2023/program.html)
準同型暗号とTEEの融合。この論文はcryptology eprint 2021でもある？
[https://eprint.iacr.org/2021/1603](https://t.co/xMzuBiGo72)

* [MISO: Legacy-compatible Privacy-preserving Single Sign-on using Trusted Execution Environments [IEEE S&P Europe 23]](https://arxiv.org/pdf/2305.06833.pdf)
TEEによるシングルサインオンプライバシー保護。

* [CHERI-TrEE: Flexible enclaves on capability machines [IEEE S&P Europe 2023]](http://pure-oai.bham.ac.uk/ws/portalfiles/portal/192263870/eurosp2023_final72.pdf)
capabilityを強化するCHERIとTEE。
RISC-Vで実装

* Shedding Light on Static Partitioning Hypervisors for Arm-based Mixed-Criticality Systems [Real-Time and Embedded Technology and Applications Symposium (RTAS23)](https://arxiv.org/pdf/2303.11186.pdf)
ArmのStatic Partitioning Hypervisorに興味あり。

* [Hardware Compute Partitioning on NVIDIA GPUs[RTAS2023]](https://computer.org/csdl/proceedings-article/rtas/2023/217600a054/1OddxScFKbC)
これはH100のGPU-TEEのことかな？
Secure MIG（Multi-Instance GPU）を使う。

* [Transparent Management of BFT Systems with TEE [SysTEX '23]](https://ieeexplore.ieee.org/xpl/conhome/10155641/proceeding?isnumber=10155676&sortType=vol-only-seq&pageNumber=2)
IIJのPierre-LouisAublinさんの論文。
LinuxのBFTをRISC-V TEEで実装する話

* [SoK: A Systematic Review of TEE Usage for Developing Trusted Applications [arXiv23]](https://arxiv.org/pdf/2306.15025.pdf)
参考文献が223!
私のACSAC2020論文も参照されている！

* What virtualization can do for maintenance: the HSM case [SysTex23]

* [GRAMINER: Fuzz Testing Gramine LibOS to Harden the Trusted Computing Base [SysTex23]](https://dl.acm.org/doi/abs/10.1145/3578359.3593036)
GramineのFuzzing

* [MISO: Legacy-compatible Privacy-preserving Single Sign-on using Trusted Execution Environments [IEEE S&P Europe 23]](https://arxiv.org/pdf/2305.06833.pdf)
TEEによるシングルサインオンプライバシー保護。



* [Evaluating hardware isolation for secure software development in Highly Regulated Environments [2023]](http://kth.diva-portal.org/smash/get/diva2:1752833/FULLTEXT01.pdf)


#### 2023/06/24
* [virtCCA: Virtualized Arm Confidential Compute Architecture with TrustZone [arXiv23]](https://arxiv.org/pdf/2306.11011.pdf) Armの2つのTEEであるCCAとTrustZoneに関する論文
* [Simulation-based evaluation of bit-interaction side-channel leakage on RISC-V: extended version [Journal of Cryptographic Engineering  2023]](https://link.springer.com/article/10.1007/s13389-023-00319-z) 電通大の菅原先生によるRISC-Vサイドチャネル攻撃論文。キャリー伝播によって引き起こされるビット相互作用の漏れ
* [SECURING UEFI: AN UNDERPINNING TECHNOLOGY FOR COMPUTING [CMU SEI 2023]](https://apps.dtic.mil/sti/trecms/pdf/AD1202697.pdf) UEFIのセキュリティについて。
* [ISA-Grid: Architecture of Fine-grained Privilege Control for Instructions and Registers [ISA23]](https://dl.acm.org/doi/abs/10.1145/3579371.3589050)
命令とレジスタに対するきめ細かい特権制御のアーキテクチャである ISA-Grid の提案
* [All Your PC Are Belong to Us: Exploiting Non-control-Transfer Instruction BTB Updates for Dynamic PC Extraction [ISCA23]](https://dl.acm.org/doi/abs/10.1145/3579371.3589100) BTB: Branch Target Bufferを活用した攻撃
* [Minimizing a Smartphone's TCB for Security-Critical Programs with Exclusively-Used, Physically-Isolated, Statically-Partitioned Hardware [MobiSys23]](https://dl.acm.org/doi/pdf/10.1145/3581791.3596864) OctopOSのソースコード
* [A Verified Confidential Computing as a Service Framework for Privacy Preservation [USENIX Sec 23]](https://hiroki-chen.github.io/papers/PoBF_USENIX_SEC_2023.pdf) 
* [AEX-Notify: Thwarting Precise Single-Stepping Attacks through Interrupt Awareness for Intel SGX Enclaves [USENIX Security 2023]](https://gts3.org/assets/papers/2023/constable:aex-notify.pdf) SGX内でシングルステップを行うSGX-Step[SysTex17]を活用した攻撃。
* [CROWBAR: Natively Fuzzing Trusted Applications Using ARM CoreSight [Journal of Hardware and Systems Security  2023]](https://link.springer.com/article/10.1007/s41635-023-00133-3) オンチップ・デバッグ機能CoreSightを使うのに興味あり。 [CoreSightの解説](http://www.kumikomi.net/archives/2011/10/co36debu.php)
* [Design and implementation of secure boot architecture on RISC-V using FPGA [Microprocessors and Microsystems 2023]](https://www.sciencedirect.com/science/article/abs/pii/S0141933123001321)
* [A Survey on Thwarting Memory Corruption in RISC-V [ACM Computing Survey 2023]](https://dl.acm.org/doi/pdf/10.1145/3604906) RISC-V メモリ破壊攻撃サーベイ

#### 2023/06/18
* [Enabling Virtualization on RISC-V Microcontrollers [Poster, RISC-V Europe 2023]](https://riscv-europe.org/media/proceedings/posters/2023-06-06-Stefano-MERCOGLIANO-abstract.pdf)MMU無しのCPUでの仮想化には興味あり
* [PWRLEAK: Exploiting Power Reporting Interface for Side-Channel Attacks on AMD SEV [DIMVA23]](https://link.springer.com/chapter/10.1007/978-3-031-35504-2_3) AMD Secure Encrypted Virtualization (SEV) で保護された VM に対する電力サイドチャネル攻撃。Intel Integrated Performance Primitives (Intel IPP)を使う
* [The Trade-Off Between Performance and Security of Virtualized Trusted Execution Environment on Android [Computer Systems Science and Enginerring 2023]](https://techscience.com/results?key1=trusted%20execution%20model) Androidで仮想化されたTEEの性能のセキュリティのトレードオフは気になる
* [Towards Modular Trusted Execution Environments [SysTEX ’23]](https://barkhauseninstitut.org/fileadmin/user_upload/Publikationen/2023/202305_Weinhold_SysTEX_Modular_TEEs.pdf) tile-based architectureとdata transfer unit (DTU)を特徴にもつTEE

#### 2023/06/11
* [T3E: A Practical Solution to Trusted Time in Secure Enclaves[Network and System Security (NSS'23)]](https://lirias.kuleuven.be/4086710?limo=0)Enclave内で信頼できる時間には興味あり
* [Attestation methods for the IoT: Application on the case of exotic IoT protocols [Master of Science 2023]](https://repository.ihu.edu.gr/xmlui/bitstream/handle/11544/30276/DissertationGeorgiosFatsis.pdf)
比較が面白い
Device Identifier Composition Engine (DICE)
Trusted execution environment (TEE) 
Trusted Platform Module (TPM)
* [Platform Attestation in Consumer Devices [ FRUCT 2023]](https://ieeexplore.ieee.org/abstract/document/10142995)
device health attestation (DHA)に興味あり
例は
Windows DHA, Samsung Knox DHA, Android Play Integrity, Huawei SysIntegrity, and Apple's App integrity and Device Check
* [TeeBench: Seamless Benchmarking in Trusted Execution Environments [SIGMOD/PODS '23]](https://dl.acm.org/doi/abs/10.1145/3555041.3589726)
TEEのベンチマーク
* [PumpChannel: An Efficient and Secure Communication Channel for Trusted Execution Environment on ARM-FPGA Embedded SoC [IEEE DATE 2023]](https://ieeexplore.ieee.org/abstract/document/10137170)
* [Secure Firmware Update: Challenges and Solutions, [MDPI Cryptography  Volume 7  Issue 2  2023]](https://www.mdpi.com/2410-387X/7/2/30)

#### 2023/06/03
* [Nimble: Rollback Protection for Confidential Cloud Services (extended version) [OSDI'23]](https://eprint.iacr.org/2023/761.pdf)OSDI23で発表されるNimbleの拡大版がIACR ePrintに出ている。
Intel SGX, AMD SNP-SEVでのロールバックプロテクション
* [Fast IDentity Online with Anonymous Credentials (FIDO-AC) [arXiv23]](https://arxiv.org/pdf/2305.16758.pdf)FIDOのAnonymous Credentials
* [TEESec: Pre-Silicon Vulnerability Discovery for Trusted Execution Environment [ISCA23]](https://moeinghaniyoun.github.io/files/TEESec.pdf)
,[Github](https://github.com/MoeinGhaniyoun/TEESec), 
[RISC-V Boom with TEESec](https://github.com/MoeinGhaniyoun/BOOMv3-TEESec/tree/bca5582a385837c7dc55f15fb0377e71d1008bb0)
* [A Survey of Security Concerns and Countermeasures in Modern Micro-architectures with Transient Execution [arXiv23]](https://arxiv.org/pdf/2305.16251.pdf)
マイクロアーキの脆弱性について。
図2のCacheへの攻撃の図が分かりやすい。
Prime+Probe, 
Flush+Reload, 
Evict+Time
* [EC: Embedded Systems Compartmentalization via Intra-Kernel Isolation [IEEE SP 23]](https://computer.org/csdl/proceedings-article/sp/2023/933600c990/1Nrc0irhBLy) Arm cortex-M TrustZoneは使っていない！
* [Cache Side-channel Attacks and Defenses of the Sliding Window Algorithm in TEEs [2023]](
https://kouzili.github.io/paper/Sliding_Window.pdf)
* [Privacy-preserving Attestation for Virtualized Network Infrastructures, Cryptology ePrint Archive [2023]](
[https://eprint.iacr.org/2023/735.pdf)

privacy preserving TPM-based deep-attestation solution
* [PROVE: Provable remote attestation for public verifiability [Journal of Information Security and Applications, 2023]](https://sciencedirect.com/science/article/pii/S2214212623000327)
Related workがよい。
Swarm attestation, 
Publicly verifiable attestation, 
Self-attestation, 
Broadcast authentication

#### 2023/05/27
* [Vitamin-V: Virtual Environment and Tool-boxing for Trustworthy Development of RISC-V based Cloud Services [RISC-V Summit Europe, Barcelona, 5-9th June 2023]](https://arxiv.org/pdf/2305.10982.pdf)
これから発表される。2ページだが興味あり。
* [Understanding fault-tolerance vulnerabilities in advanced SoC FPGAs for critical applications [Microelectronics Reliability Volume 146, July 2023]](https://sciencedirect.com/science/article/pii/S0026271423001105)
PDF版で見るとFig. 2.にSoC FPGAの脆弱性が色分けしていて興味深いです。
* [MicroProfiler: Principled Side-Channel Mitigation through Microarchitectural Profiling [2023]](https://mici.hu/papers/bognar23microprofiler.pdf)
まず、マイクロアーキテクチャのプロファイリングって一般的になるの？
DMAベースのサイドチャネル攻撃が検出できるようだが。

#### 2023/05/20
* [Trust TEE?: Exploring the Impact of Trusted Execution Environments on Smart Home Privacy Norms [PET23]]([https://petsymposium.org/popets/2023/popets-2023-0067.pdf)
* [Core slicing: closing the gap between leaky confidential VMs and bare-metal cloud [OSDI23]](https://usenix.org/conference/osdi23/presentation/zhou-ziqiao)confidential VMとベアメタルクラウドのギャップを埋める話は興味深い。
今回のOSDIも色々面白そうな発表が詰まっている。
* [Flexible remote attestation of pre-SNP SEV VMs using SGX enclaves [arXiv23]](https://arxiv.org/pdf/2305.09351.pdf)
タイトルだけではAMD SEVとIntel SGXがごっちゃにできるように読める。
* [CheriBSD Ports and Packages 
Pure-capability third-party software for Arm Morello and CHERI-RISC-V CheriBSD [FreeBSD Journal March/April 2023]](
https://freebsdfoundation.org/wp-content/uploads/2023/05/CheriBSD_ports.pdf)
* [Proteus: An Extensible RISC-V Core for Hardware Extensions [RISC-V Summit Europe, Barcelona, 5-9th June 2023]](https://mici.hu/papers/bognar23proteus.pdf)CHERIにも対応。[Github](https://github.com/proteus-core/proteus)
* [Design of Secure Silo with SGX [EuroSys 203 Popster]](https://2023.eurosys.org/docs/posters/eurosys23posters-final14.pdf) [Github](https://github.com/Noxy3301/enclaveSilo)
* [Microarchitectural Side-channel Threats, Weaknesses and Mitigations: A Systematic Mapping Study [IEEE Access 23]](https://ieeexplore.ieee.org/document/10123915?denied=)マイクロアーキテクチャのサイドチャネル脆弱性調査。
* [Specification and Verification of Side-channel Security for Open-source Processors via Leakage Contracts [arXiv23]](https://arxiv.org/pdf/2305.06979.pdf)
オープンソースプロセッサのRTLからサイドチャネルの脆弱性を調べるツールLeaVeの提案。3つのプロセッサで検証。面白そうだが、理解できるか？
* [Userspace Bypass: Accelerating Syscall-intensive Applications [OSDI23]](https://usenix.org/presentation/zhou-zhe)
ユーザスペースバイパスに惹かれた。システムコールが頻繁なアプリをカーネル内に入れてオーバーヘッドを減らす提案
。Kernel Mode Linuxを連想(http://yl.is.s.u-tokyo.ac.jp/~tosh/kml/)
* [Security and Performance in the Delegated User-level Virtualization [OSDI2023]](https://usenix.org/conference/osdi23/presentation/chen-jiahao) 
ユーザスペースハイパーバイザーであるDuVisorの提案。RISC-Vで実装。上海交通大学のHaibo Chen先生。
arXiv
https://arxiv.org/pdf/2201.09652.pdf
github https://github.com/IPADS-DuVisor
* [Security Analysis of MultiZone TEEs [Master thesis CMU 2023][(https://proquest.com/openview/5afdc405b368156fd0ebbb43e085269a)
RISC-VのMultiZoneかと思ったが、ArmのCortex-M用らしい。HexFiveのArm用MultiZone https://hex-five.com/multizone-security-tee-arm-cortex-m/
* [Investigating and Mitigating Contention on Low-End Multi-Core Microcontrollers](https://dl.acm.org/doi/abs/10.1145/3576914.3587513)
マルチコア・マイクロコントローラでの競合(contention)問題の提示と解決アーキテクチャの提案。

#### 2023/05/19
* [Empowering The Industry with Open System Firmware – AMD openSIL](https://community.amd.com/t5/business/empowering-the-industry-with-open-system-firmware-amd-opensil/ba-p/599644)
AMD openSIL is a set of three statically linked libraries,
xSIM (x86 Silicon Initialization Libraries),
xPRF (x86 Platform Reference Library),
xUSL (x86 Utilities & Services Library)

#### 2023/05/15
* [Hidden Potential Within Video Game Consoles [IEEE Micro2021]](https://ieeexplore.ieee.org/abstract/document/9340369)
* [Methodically Defeating Nintendo Switch Security [arXiv2019]](https://arxiv.org/pdf/1905.07643.pdf)
ゲーム機では仮想化は当たり前ですね。学ぶところが沢山ある。
* [AMD's Xbox, PlayStation Work Led To A Big Security Feature In EPYC
AUGUST 28, 2019](https://crn.com/news/components-peripherals/amd-s-xbox-playstation-work-led-to-a-big-security-feature-in-epyc)
も興味深い。
ゲーム機のanti-piracy featureがAMDのSME(Secure Memory Encryption)になり、ひいてはEPYCのSEV(Secure Encrypted Virtualization)になる

#### 2023/05/13
* [ベリングキャット ――デジタルハンター、国家の嘘を暴く 2022/3/30](https://chikumashobo.co.jp/product/9784480837226/)ホームページ https://www.bellingcat.com/

* [Safe and Practical GPU Computation in TrustZone [EuroSys23]](https://dl.acm.org/doi/pdf/10.1145/3552326.3567483)ここの提案はGR-T。
SGXでGPUを有効にする論文は
Graviton[OSDI 18], 
HIX: Heterogeneous Isolated Execution for Commodity GPUs[ASPLOS19]
GPU 仮想化
1.API Forwarding　(Migration可能だがPoor Performance) vCUDA、rCUDA 2. Direct Pass-Through　(IOMMU) Migrationできない。GPUvm
3.SRIOV (Special Hardware) Migrationできない。NVIDIA Grid
4.Mediated Pass-Through (Device Mediatorを経由。Migration可能)　 Intel GVT-g

#### 2023/05/06
* [SGXFault: An Efficient Page Fault Handling Mechanism for SGX Enclaves [IEEE Transactions on Dependable and Secure Computing 2023]](https://www.computer.org/csdl/journal/tq/5555/01/10114641/1MQvwfW2Uc8)
* [faulTPM: Exposing AMD fTPMs' Deepest Secrets[arXiv23]]
(https://arxiv.org/pdf/2304.14717.pdf)
AMDのCPUが提供するfTPMの解析。これは興味深い。
因みにIntelではPlatform Trust Technology (PTT)
。参考
[Full Disclosure: AMD-PSP: fTPM Remote Code Execution via crafted EK certificate.](https://seclists.org/fulldisclosure/)
* [SGX Switchless Calls Made Configless [arXiv23]](https://arxiv.org/pdf/2305.00763.pdf)
SGX Switchless CallsはSGXのEnclave間を呼び出しを高速にするが、設定が間違いやすい。
提案するZC-SWITCHLESS (zero-config switchless)では自動にworker threadsなどを決める
* CHERI-TrEE: Flexible enclaves on capability machines [IEEE EuroS&P 2023]
http://pure-oai.bham.ac.uk/ws/portalfiles/portal/192263870/eurosp2023_final72.pdf
ARM Morello上に実装の部分に惹かれる。[ARMによるMorelloの紹介](https://www.arm.com/ja/architecture/cpu/morello)
* [CyFence: Securing Cyber-physical Controllers Via Trusted Execution Environment [IEEE Transactions on Emerging Topics in Computing 2023]](https://ieeexplore.ieee.org/abstract/document/10110361)

* [CHERI-TrEE: Flexible enclaves on capability machines [IEEE S&P Europe 2023]](http://pure-oai.bham.ac.uk/ws/portalfiles/portal/192263870/eurosp2023_final72.pdf)
capabilityを強化するCHERIとTEE。
RISC-Vで実装

* [Shedding Light on Static Partitioning Hypervisors for Arm-based Mixed-Criticality Systems [Real-Time and Embedded Technology and Applications Symposium (RTAS23)]](https://arxiv.org/pdf/2303.11186.pdf)
ArmのStatic Partitioning Hypervisorに興味あり。

* [Hardware Compute Partitioning on NVIDIA GPUs[RTAS2023]](https://www.computer.org/csdl/proceedings-article/rtas/2023/217600a054/1OddxScFKbC)
これはH100のGPU-TEEのことかな？
Secure MIG（Multi-Instance GPU）を使う。

* [Transparent Management of BFT Systems with TEE [SysTEX '23]](https://ieeexplore.ieee.org/xpl/conhome/10155641/proceeding?isnumber=10155676&sortType=vol-only-seq&pageNumber=2)
IIJのPierre-LouisAublinさんの論文。
LinuxのBFTをRISC-V TEEで実装する話

* [SoK: A Systematic Review of TEE Usage for Developing Trusted Applications [arXiv23]](https://arxiv.org/pdf/2306.15025.pdf)
参考文献が223!
私のACSAC2020論文も参照されている！

* What virtualization can do for maintenance: the HSM case [SysTex23]

* [GRAMINER: Fuzz Testing Gramine LibOS to Harden the Trusted Computing Base [SysTex23]](https://dl.acm.org/doi/abs/10.1145/3578359.3593036)
GramineのFuzzing

* [Evaluating hardware isolation for secure software development in Highly Regulated Environments [2023]](http://kth.diva-portal.org/smash/get/diva2:1752833/FULLTEXT01.pdf)

#### 2023/05/02
* [SecureCells: A Secure Compartmentalized Architecture [IEEE S&P23]](https://nebelwelt.net/files/23Oakland2.pdf)
これちらはEPFLの論文だが、
UCBerkeleyでもSecureCellの論文あり。
[SecureCell: An Architecture for Computing with Private Data on the Cloud](
https://people.eecs.berkeley.edu/~kubitron/courses/cs252-S12/projects/reports/project4_report_ver2.pdf)
* [SoK: Taxonomy of Attacks on Open-Source Software Supply Chains [IEEE S&P23]](https://computer.org/csdl/proceedings-article/sp/2023/933600a167/1He7XSTyRKE)オープンソースサプライチェーンに対する攻撃の分類
* [Always Contribute Back: A Qualitative Study on Security Challenges of the Open Source Supply Chain [IEEE S&P23]]()
これもIEEE S&P23。オープンソースサプライチェーン関係

#### 2023/04/29
* [TEEzz: Fuzzing Trusted Applications on COTS Android Devices [IEEE S&P2023]](https://hexhive.epfl.ch/publications/files/23Oakland.pdf)
Arm TrustZoneのTrusted Applicationに対するFuzzing論文。ターゲットのSeucre OSはQualcomのSQEEとHuaweiのTrustedCore (TC)
ソースはまだのよう。(https://github.com/HexHive/teezz-fuzzer)
* [Romeo: SGX-Based Software Anti-piracy Framework [International Conference on Security and Privacy in New Computing Environments (SPNCE 2022)]](https://link.springer.com/chapter/10.1007/978-3-031-30623-5_10)
* [General overview of Intel SGX [2023]]
(https://sys.cs.fau.de/extern/lehre/ws22/akss/material/intel-sgx.pdf)
* [How To Bind A TPM's Attestation Keys With Its Endorsement Key [The Computer Journal, 2023]](https://academic.oup.com/comjnl/advance-article-abstract/doi/10.1093/comjnl/bxad037/7130967)今なぜTPMのEKによるAttestation KeyのBindについての論文が出るのだろう。昔からあるのでは？
* [Towards End-to-End Verified TEEs via Verified Interface Conformance and Certified Compilers [IEEE 36th Computer Security Foundations Symposium (CSF)2023]](https://computer.org/csdl/proceedings-article/csf/2023/219200a315/1Mv21HGpwEo)CMUによるEnd-to-End Verified TEE
* [A survey on the (in)security of Trusted Execution Environments [Computers & Security March 2023](https://sciencedirect.com/science/article/pii/S0167404823000901)TEEのサーベイ論文　35ページ
* [pi_RA: A pi-calculus for Verifying Protocols that Use Remote Attestation [IEEE 36th Computer Security Foundations Symposium (CSF)2023]](https://computer.org/csdl/proceedings-article/csf/2023/219200a284/1Mv21FWPylW) KU LeuvenのRemote Attestationプロトコル検証
* [Security Verification of the OpenTitan Hardware Root of Trust [IEEE S&P Journal 2023]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10106105)
GooglでOpenTitanをリードするDominic Rizzoさんも著者。

#### 2023/04/23
* [MicroScope: Enabling Microarchitectural Replay Attacks [ISCA 19]](https://ieeexplore.ieee.org/document/8980361)
SGXに対するマイクロアーキテクチャのリプレイ攻撃

* [Processor Verification using Symbolic Execution: A RISC-V Case-Study[IEEE DATE 23]](https://agra.informatik.uni-bremen.de/doc/konf/2023_DATE_NB.pdf)
* [Enhancing System Security and Privacy with Trusted Hardware Components [UC Irvine Electronic Theses and Dissertations 2023]](https://escholarship.org/content/qt5jn4k4m1/qt5jn4k4m1.pdf)
* [CoVE: Towards Confidential Computing on RISC-V Platforms [arXiv23]](https://arxiv.org/ftp/arxiv/papers/2304/2304.06167.pdf)
Rivos Inc.によるVM型TEEのRISC-V CoVE。
論文にもあるがRISC-V International で議論されている
AP-TEE (Application Processor -TEE)のGithub
* [Remote Attestation Assurance Arguments for Trusted Execution Environments [SaT-CPS '23]](https://dl.acm.org/doi/abs/10.1145/3579988.3585056)
気になる論文
* [Investigating TrustZone: A Comprehensive Analysis,　2023](https://hindawi.com/journals/scn/2023/7369634/)
Demystifying Arm TrustZone: A Comprehensive Survey [ACM C Survey 2019]
と
SoK: Understanding the Prevailing Security Vulnerabilities in TrustZone-assisted TEE Systems [IEEE SP20]
の参照がないね
* [CustomProcessingUnit: Reverse Engineering and Customization of Intel Microcode[WT23]](https://publications.cispa.saarland/3911/1/cpu_woot23.pdf)
Intelのマイクロコードアップデートアルゴリズムの説明がよい。

#### 2023/04/15
* [Trusted Execution Environments for Telecoms: Strengths, Weaknesses, Opportunities, and Threats [IEEE Journal S&P 23]](https://ieeexplore.ieee.org/abstract/document/10098483)
* [A Verification Methodology for the Arm® Confidential Computing Architecture [OOPSLA 23]](https://dl.acm.org/doi/pdf/10.1145/3586040)
こちらもArm CCAに関する論文。TEEに対する形式検証は認識しているがとてもそこまで追いつけない。
* [ARI: Attestation of Real-time Mission Execution Integrity [USENIX Sec23]](https://usenix.org/conference/usenixsecurity23/presentation/wangjinwen)
IoTのためのReal-time Mission Execution Integrity (RMEI)policy-based attestationが気になる
* [A Security RISC: Microarchitectural Attacks on Hardware RISC-V CPUs [IEEE S&P 23]](https://publications.cispa.saarland/3924/)
市販されている２つのRISC-V CPU に対するマイクロアーキテクチャ攻撃。
Cache+Time, 
 Flush+Fault (Flush+Reload),
CycleDrift
が想定。
* [SHELTER: Extending Arm CCA with Isolation in User Space [USENIX Sec 23]](https://usenix.org/conference/usenixsecurity23/presentation/zhangyiming)
今年リリースされるArm CCA: Confidential Compute Architectureに対する拡張論文。研究スピードがすごく早い。
* Arm CCA: Confidential Compute Architectureに関してはArm＋コロンビア大学Nieh先生らから
[Design and Verification of the Arm Confidential　Compute Architecture [OSDI22]](https://usenix.org/system/files/osdi22-li.pdf)
が出ている。VMとしてはKVMの想定が書かれている。
* [TSC-VEE: A TrustZone-Based Smart Contract Virtual Execution Environment [IEEE Transactions on Parallel and Distributed Systems 2023]](https://ieeexplore.ieee.org/abstract/document/10094016)

#### 2023/04/08
* [HyPFuzz: Formal-Assisted Processor Fuzzing [USENIX Sec 23]](https://arxiv.org/pdf/2304.02485.pdf)
これはTheHuzz: Instruction Fuzzing of Processors Using Golden-Reference Models for Finding Software-Exploitable Vulnerabilities [USENIX Sec 22]
の続編？
* [Scalable Attestation of Virtualized Execution Environments in Hybrid- and Multi-Cloud [arXiv23]](https://arxiv.org/pdf/2304.00382.pdf)
この論文の図13でCRTM (Core Root of Trust for Measurement)がどこにあるのかは非常に参考になる。

#### 2023/04/01
* [A Review of the Keystone Trusted Execution Framework](https://sys.cs.fau.de/extern/lehre/ws22/akss/material/keystone.pdf)
* [ARM Confidential Compute Architecture A New Model of Trusted Execution Environment On The ARM　Architecture]
(https://sys.cs.fau.de/extern/lehre/ws22/akss/material/arm-cca.pdf)
* [General overview of AMD SEV-SNP and Intel TDX](https://sys.cs.fau.de/extern/lehre/ws22/akss/material/amd-sev-intel-tdx.pdf)
VM型TEEを提供するAMD SEV-SNPとIntel TDXの比較
* [Intel TDX Demystified: A Top-Down Approach [arXiv23]](https://arxiv.org/pdf/2303.15540.pdf)
The authors are IBM Research!
* [On Line Secure Elements: Deploying High Security Keystores and Personal HSMs [ICNC23]](https://ieeexplore.ieee.org/abstract/document/10074066)
オンラインSE(セキュアエレメント)
* [Plutus: Bandwidth-Efficient Memory Security for GPUs [HPCA23]](https://ieeexplore.ieee.org/abstract/document/10071100)
SGX-Style Parallelizable Merkle Treeが気になる
* [Designing Secure and Privacy-Preserving Information Systems for Industry Benchmarking [CAiSE '23]](https://github.com/COMSYS/industry-benchmarking)
TEEとしてSCONE,
FHE(Fully Homomorphic Encryption)としては Microsoft SEAL
をベンチマークしている
* [A Survey of Trusted Computing Solutions Using FPGAs[IEEE Access23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10080920)
FPGAで実装されるTrusted Computingサーベイ。
XilinxのAdaptive Compute Acceleration Platform (ACAP)
クラウドサービスでは
 Amazon AWS F1
IBMの cloudFPGAs
xecution at RISC: Stealth JOP Attacks on RISC-V Applications [arXiv23]
[https://arxiv.org/pdf/2307.12648.pdf…](https://t.co/0YyFpyqDfa)
RISC-VのJump Oriented Programmingについて

参考URL　ROPがガジェットがある
[https://github.com/JonathanSalwan/ROPgadget…](https://t.co/h3PPfiwFSy)

[https://github.com/radareorg/radare2…](https://t.co/GSbveofNbC)