2025年版は
https://github.com/kunisuzaki/misc/wiki/Papers2025
です。

2023年版は
https://github.com/kunisuzaki/misc/wiki/Papers
です。

### 2024/12/28
*[Perspective: A Principled Framework for Pliable and Secure Speculation in Operating Systems [ISCA 24]](https://ieeexplore.ieee.org/abstract/document/10609597)
Transient Execution Attacks (過渡実行攻撃)に対するOSの対処フレームワーク。
カーネル内の隔離実行に興味あり。
CMU修論としても公開
http://reports-archive.adm.cs.cmu.edu/anon/2024/CMU-CS-24-161.pdf

*[CoPrIME: Complete Process Isolation Using Memory Encryption [Security, Privacy, and Applied Cryptography Engineering (SPACE 2024)]](https://link.springer.com/chapter/10.1007/978-3-031-80408-3_7)
概要からTEEを使わないように読める。
TEEを以外でメモリ暗号によるプロセス隔離ができれば面白いが、共有メモリなどの扱いは？

*[“You do understand that people don’t trust technology?”: Explaining Trusted Execution Environments to Non-Experts [???]](https://www.andrew.cmu.edu/user/mckennak/files/tee-explainability.pdf)
Under Reviewで、どこかに出している論文。
TEEを知らないユーザに解説した文の評価。
TEEが防止できる具体的な脅威を強調したものがよい。

*[KernelSnitch: Side-Channel Attacks on Kernel Data Structures [NDSS25]](https://pure.tugraz.at/ws/portalfiles/portal/87336719/ndss25-kernelsnitch.pdf)
カーネルデータ構造(ハッシュテーブルやツリー)を標的とするソフトウェアサイドチャネル攻撃である「KernelSnitch」の提案。
可変サイズという特性から来る時間差を利用。
Daniel Gruss先生

*[The Vesper Protocol Leveraging Zero-Knowledge Proofs and SGX Enclaves in Hyperledger Fabric Smart Contracts [TU Delft, Master thesis (2024)]](https://repository.tudelft.nl/record/uuid:24932463-ea3d-449e-b04f-03e381da80f3)
ゼロ知識証明とSGXを組み合わせたスマートコントラクト。

*[Leveraging remote attestation APIs for secure image sharing in messaging apps [ePrint 24]](https://eprint.iacr.org/2024/2057.pdf)
Snapchatの1回表示スナップのような一時的機能を回避する攻撃に対してRemote Attestationを使うEnhanced-Messageの提案。
AndroidとiOS用
https://github.com/sam-maverick/enhanced-messageme

*[RAKIS: Secure Fast I/O Primitives Across Trust Boundaries on Intel SGX [EuroSys 25]](https://sang.fan/assets/papers/rakis_eurosys25.pdf)
Intel SGX GramineでApplicationを変更することなく、高速 IO Linux カーネル プリミティブを安全に活用できるようにするRAKIS
ソース
https://github.com/sslab-gatech/RAKIS

*[Portal: Fast and Secure Device Access with Arm CCA for Modern Arm Mobile System-on-Chips (SoCs) [IEEE S&P 25]](https://www.computer.org/csdl/proceedings-article/sp/2025/223600a013/21B7Q5c3ZHq)
モバイルArm SoCs上でArm CCA向けに設計された安全で効率的なデバイスI/OインターフェースのPORTAL


### 2024/12/21
*[Modern Middlewares for Automated Vehicles: A Tutorial [arXiv24]](https://arxiv.org/pdf/2412.07817)
車載ミドルウェアのチュートリアル論文。
 ZCU (Zone Control Units)やAUTOSAR Adaptive Platform (AP)、ROS2などが出て来る。

*[Multi-Platform and Vault-Free Attestation of Confidential VMs [ACM LADC '24]](https://dl.acm.org/doi/abs/10.1145/3697090.3698036)
Intel TDXのConfidentail VMにSecure Production Identity Framework for Everyone (SPIFFE) の実装である SPIFFE Runtime Environment (SPIRE)を使ったRemote attesttionの提案

*[IT-SPIRE: Improving the Resilience of the SPIFFE/SPIRE Architecture with an Intrusion-Tolerant Server[ACM LADC '24]](https://dl.acm.org/doi/full/10.1145/3697090.3697108)
こちらもSPIFFE/SPIREの論文。
ビザンチンフォールトトレラントに基づく侵入耐性のある SPIRE サーバーである IT-SPIRE

*[Rapid Deployment of Confidential Cloud Applications with Gramine [ACSAC 24]](https://www.acsac.org/2024/program/artifacts_competition/comp-acsac24-final10.pdf)
LinuxアプリケーションをIntel SGX上で安全に移植するためのオープンソースツールであるGramineの現状報告論文。

*[Post-Quantum Algorithms on ARM Trusted Execution Environment (TEE): findings of this industrial challenge [ACM LADC '24]](https://dl.acm.org/doi/full/10.1145/3697090.3699864)
耐量子暗号のArm Cortex-A TrustZone (OP-TEE)実装について。

*[TZ-DATASHIELD: Automated Data Protection for Embedded Systems via Data-Flow-Based Compartmentalization [NDSS25]](https://chungkim.io/doc/ndss25-tzds.pdf)
ARCortex-v8　Cortex-M TrustZoneを強化する新しいLLVMコンパイラツールTZ-DATASHIELDの論文。
Sensitive Data Flow (SDF)のcompartmentalization。


### 2024/12/14
*[Do Not Trust Power Management: A Survey on Internal Energy-based Attacks Circumventing Trusted Execution Environments Security Properties [2024]](https://hal.science/hal-04818136/)
電源管理を使ったTEE攻撃
VoltPillager [USENIX Sec 21], 
CLKSCREW [USENIX Sec 17], 
VoltJockey [CCS 19]

*[CCxTrust: Confidential Computing Platform Based on TEE and TPM Collaborative Trust [arXiv24]](https://arxiv.org/pdf/2412.03842)
CCxTrust (Confidential Computing with Trust)の提案。
TEEとTPMからなる協調的ルートオブトラストの機密計算プラットフォーム。
cTPM (confidentail TPM)が新しい？

*[Teaching an Old Dog New Tricks: Verifiable FHE Using Commodity Hardware [arXiv24]](https://arxiv.org/pdf/2412.03550)
TPMを使用して完全準同型暗号（FHE）スキームに検証可能性を追加する「Argos」。マイクロアーキテクチャのサイドチャネルを完全に軽減。
MIT (Srini Devadas先生)とNVIDIAの論文。

*[EAP-FIDO: A Novel EAP Method for Using FIDO2 Credentials for Network Authentication [arXiv24]](https://arxiv.org/pdf/2412.03277)
WiFiの認証フレームワーク EAP (Extensible Authentication Protocol)にFIDOを連動させる提案EAP-FIDO。
IETFでも議論があった。
https://datatracker.ietf.org/doc/draft-janfred-eap-fido/
FIDOのためのlibfido2ライブラリ
https://github.com/Yubico/libfido2

*[Parallel Byzantine fault tolerance consensus based on trusted execution environments [Peer-to-Peer Networking and Applications 2025]](http://xucheng.org.cn/pdf/2025_Wang_Parallel%20Byzantine%20fault%20tolerance%20consensus%20based%20on%20trusted%20execution%20environments.pdf)
Intel SGXに基づく識別子生成器を利用してメッセージの単調性、一意性、順序性を確保した並列ビザンチン障害耐性プロトコル

*[ポスターTrusted Execution Environments for Quantum Computers [CCS24]](https://dl.acm.org/doi/abs/10.1145/3658644.3690855)
量子コンピュータの Trusted Execution Environment アーキテクチャの提案。
これ画期的な気がするけど理解出ない。

*[Veritas: Plaintext encoders for practical verifiable homomorphic encryption [CCS24]](https://dl.acm.org/doi/pdf/10.1145/3658644.3670282)
既存の準同型暗号パイプラインは、悪意ある攻撃者の存在下で計算結果の正確性を保証することができない。このためのエンコード方式の提案。
github https://github.com/ldsec/veritas

*[RFC 9684 A YANG Data Model for Challenge-Response-Based Remote Attestation (CHARRA) Procedures Using Trusted Platform Modules (TPMs)](https://www.hjp.at/doc/rfc/rfc9684.pdf)
TPMのRemote Attestationだが試せるコードが欲しい。

*[RFC 9683 Remote Integrity Verification of Network Devices Containing Trusted Platform Modules](https://www.hjp.at/doc/rfc/rfc9683.pdf)
こちらもTPMのRemote Attestationだがネットワークデバイス用の完全性検証

*[A CHERI C memory model for verified temporal safety [ACM CPP '25]](https://www.research.ed.ac.uk/en/publications/a-cheri-c-memory-model-for-verified-temporal-safety)
CHERIのメモリの安全性を体系的に検討する論文。
CHERI 固有のポインター起源追跡(pointer provenance tracking)スキームに興味あり。

### 2024/12/07
*[Privagic: automatic code partitioning with explicit secure typing [Middleware 24]](https://dl.acm.org/doi/abs/10.1145/3652892.3700759)
マルチスレッドアプリケーションでIntel SGXのセキュアゾーンと非セキュアゾーン分けてくれるコンパイラPrivagicの提案。
明示的なセキュアな型付けが原則。

*[Trusted Container Extensions for Container-based Confidential Computing [arXiv 22]](https://arxiv.org/pdf/2205.05747)
Trusted Container Extensions (TCX)を提案。2年前なのでAMD SEVベースだが、Intel TDXがArm CCAが出たらまた違ってきそう。

*[Securing the Shared Kernel: Exploring Kernel Isolation and Emerging Challenges in Modern Cloud Computing [IEEE Access, 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10769445)
コンテナセキュリティのサーベイ。
kernel isolation, container escape attacks, shared kernel vulnerabilitiesなど。

*[zkStream: a Framework for Trustworthy Stream Processing [Middleware 24]](https://dl.acm.org/doi/abs/10.1145/3652892.3700763)
ゼロ知識証明(ZKP)を活用してエッジクラウドで実行されるストリーミング実行にデータの機密性、出所、計算の整合性を保証するフレームワーク。
ソースもあり面白そう
https://github.com/Nokia-Bell-Labs/zkstream

*[Enhancing Effective Bidirectional Isolation for Function Fusion in Serverless Architectures [Middleware 24]](https://dl.acm.org/doi/abs/10.1145/3652892.3654778)
TEEを使ってテナントとクラウド間の双方向分離を備えたサーバーレスアーキテクチャ”Fundue”
SGX-LKLベースのAccTEEと比較
https://github.com/ibr-ds/AccTEE

*[LightZone: Lightweight Hardware-Assisted In-Process Isolation for ARM64 [Middleware 24]](https://dl.acm.org/doi/abs/10.1145/3652892.3700786)
ARM64プロセスを独自の仮想マシンのカーネルモードで実行する。
LightZoneはプロセス内分離に特権メモリ分離機能を提供し安全かつ効率的
https://github.com/hsyhhh/lightzone

*[Decentralized FHE Computer [ePrint Archive, 2024]](https://eprint.iacr.org/2024/1917.pdf)
タイトルがそそる。
完全準同型暗号(Fully Homomorphic Encryption, FHE)を活用した分散型コンピュータのモデル

*[Blindfold: Confidential Memory Management by　Untrusted Operating System [arXiv 24]](https://arxiv.org/pdf/2412.01059)
Blindfoldはカーネルより高い特権レベルで動作するGuardianにより暗号化を必要としない機密メモリ管理のABIの提供。
ARMv8-A/Linuxで実装。
https://github.com/caihuali95/blindfold/

*[The Forking Way: When TEEs Meet Consensus [NDSS25]](https://arxiv.org/pdf/2412.00706)
ブロックチェーン合意形成層のフォーキング攻撃を防御するTEE (Intel SGX)
https://cloning-tee-blockchains.github.io/

*[HyperTEE: A Decoupled TEE Architecture with Secure Enclave Management [Micro 24]](https://www.computer.org/csdl/proceedings-article/micro/2024/505700a105/22nivCNbKiQ)
HyperTEEではEnclaveは元のコンピューティングシステムから物理的に分離された専用のエンクレーブ管理サブシステム (EMS) に分離

### 2024/11/30
*[IlluminaTEE: Effective Man-At-The-End Attacks from within ARM TrustZone  [CheckMate 24, CSS併設WS]](https://dl.acm.org/doi/abs/10.1145/3689934.3690838)
Man-At-The-End (MATE) 攻撃にTEE(TrustZone)からイントロスペクションするIlluminaTEEの提案。
Signal メッセンジャーの暗号化キーを抽出で実証。
面白い！

*[SoK: MEV Countermeasures [DeFi ’24,CCS併設]](https://dl.acm.org/doi/pdf/10.1145/3689931.3694911)
ブロックチェーンはトランザクションの順序を保護できず、ザクションを選択的に含めたり、除外したり、並べ替えたりすることで、大きな利益を得るMEV(Miner/Maximal Extractable Value)に対する防御。TEEが一つの対策。

*[Confidential Computing with Trusted Execution Environments [The University of Texas at Dallas 2024]](https://utd-ir.tdl.org/server/api/core/bitstreams/fc701636-b9c2-4cf2-a3d6-cd1278b9c7a6/content)
博士論文のタイトルの範囲がでかくてちょっとびっくりした。

*[SECvma: Virtualization-based Linux Kernel Protection for Arm [ACSAC24]](https://shihweili.com/files/secvma-acsac2024.pdf)
KVM-basedのConfidentail VM環境を活用してLinuxカーネルのコード整合性を保護するSECvma。
Arm CCAは仮定していない？
https://github.com/ae-acsac24-44/acsac24-paper240-ae

*[Capability-Aware Operating System Design and ZenOS [Arizona State University, 2024]](https://keep.lib.asu.edu/items/198277)
ケーパビリティベースのZenOSの論文。
arXivの
[Zeno: A Scalable Capability-Based Secure Architecture [arXiv23]](https://arxiv.org/pdf/2208.09800)
と関係ありそう。
CHERIがライバル？

*[BT2X: Multi-Leveled Binary Transparency to Protect the Software Supply Chain of Operational Technology [Workshop on CPS&IoT Security and Privacy, 2024]](https://dl.acm.org/doi/pdf/10.1145/3690134#page=48)
盗まれた署名鍵を再利用する攻撃の検出およぼ抑止するBinary Transparency(BT)。
Sigstoreに貢献あり。

*[Physical and Software Based Fault Injection Attacks Against TEEs in Mobile Devices: A Systemisation of Knowledge [arXiv24]](https://arxiv.org/pdf/2411.14878)
モバイルデバイスで使われるTEEに対するフォールトインジェクション攻撃のSoK論文。
Case Studyが色々あり面白そう。

*[SCRUTINIZER: Towards Secure Forensics on Compromised TrustZone [NDSS25]](https://research.polyu.edu.hk/en/publications/scrutinizer-towards-secure-forensics-on-compromised-trustzone)
侵害された TrustZone システム向けの初の安全なフォレンジックソリューションである SCRUTINIZER。Arm CCAの最高権限ドメインを活用。
TEE(TrustZone)の侵害を想定しているのが面白い。

*[SelTZ: Fine-Grained Data Protection for Edge Neural Networks Using Selective TrustZone Execution [2024]](https://www.preprints.org/frontend/manuscript/b3bfa5966e2ffcd17bd4c13f28bb084a/download_pub)
TrustZoneのセキュア環境内で全レイヤーを実行するのではなく、各レイヤーの中で最もセンシティブなデータのみを選択的に保護。

*[Isolate and Detect the Untrusted Driver with a Virtual Box [CCS 24]](https://www.cs.nthu.edu.tw/~ychung/conference/2024-CSS.pdf)
ソースコードがなくて信頼できないドライバーを分離して仮想化の中で実行させる「Dbox」の提案。

### 2024/11/23
*[ConMonitor: Lightweight Container Protection with Virtualization and VM Functions [SoCC 24]](https://dl.acm.org/doi/abs/10.1145/3698038.3698520)
コンテナのセキュリティを保つために仮想化とVMFUNCを活用したConMonitorの提案。
仮想化をベースとするコンテナにはKATA Conatinerが有名だけど論文にない。

*[Democratizing Container Live Migration for Enhanced Future Networks - A Survey [ACM Computing Survey 24]](https://dl.acm.org/doi/pdf/10.1145/3704436)
コンテナのライブマイグレーションのサーベイ。

*[SAFE: A Scalable Homomorphic Encryption Accelerator for Vertical Federated Learning [IEEE Trans CADIC 24]](https://ieeexplore.ieee.org/abstract/document/10750502)
スケーラブルな準同型行列ベクトル積 (HMVP) 用の HE アクセラレータである SAFE の提案。

*[On the Verification of Control Flow Attestation Evidence [arXiv 24]](https://arxiv.org/pdf/2411.10855)
Control Flow Attestation (CFA) と Data Flow Attestation (DFA)のEvidenceにからバイナリパッチを生成するSABRE: Security Analysis and Binary Repair Engine。これは面白い。
https://github.com/AnonymousAuthors706/SABRE

*[Hardware Security Attack Landscape and　Countermeasures [IEEE Standards Association 2024]](https://ieeexplore.ieee.org/abstract/document/10755998)
ハードウェアセキュリティの攻撃と防御に関するIEEEのホワイトペーパー。
教科書的に使えそう。

*[TEEMATE: Fast and Efficient Confidential Container using Shared Enclave [arXiv 24]](https://arxiv.org/abs/2411.11423)
Intel SGXベース機密コンテナーをTeeMate。
SGX Enclaveを複数のプロセス間で共有するらしい。
これは面白い。

### 2024/11/16
*[PEARTS: Provable Execution in Real-Time Embedded Systems[IEEE SP25]](computer.org/csdl/proceedings-article/sp/2025/223600a047/21B7QzkFmY8)
MCUでもソフトウェアの実行証明Proofs of Execution (PoX)ができるが、証明された実行がアトミックに行われる必要があるので改善。
ARM Cortex-M33＋FreeRTOSでPEARTSを実装。https://github.com/RIT-CHAOS-SEC/PEARTS

*[Lockstep Vs Microarchitecture: A Comparison [SOCC 24]](https://ieeexplore.ieee.org/abstract/document/10737833)
2つ以上のコアに同じ命令を同時に実行・比較して異常を検出するLockstepをHardisc RISC-V コアのマイクロアーキテクチャレベルの保護と比較。
Hardisc (hardened RISC-V)
https://github.com/janomach/the-hardisc

*[Evaluating MPI Performance on SGX and Gramine [IEEE CLUSTER Workshop 2024]](https://www.computer.org/csdl/proceedings-article/cluster-workshops/2024/834500a172/21EtQ5v6BAk)
Gramine+SGX の MPI パフォーマンスに関する分析。Gramine+SGX のネットワークパフォーマンスに対するオーバーヘッドは小さい。
電通大本多先生の研究室

*[Formal Verification of Virtualization-Based Trusted Execution Environments [IEEE Trans  Computer-Aided Design (2024/11)]](https://cise.ufl.edu/research/cad/Publications/tcad24tee.pdf)
VMベースのTEEを表現および検証するための正式なフレームワークの提案。

*[Controlled Copying of Persistent Data Between end Users' SGX Enclaves over an Untrusted Network [IEEE PCDS2024]](https://ieeexplore.ieee.org/abstract/document/10743591)
筑波大新城先生の論文。
SGXを用いてデジタル著作権を保護しながら、集中サーバーを使用せずにエンド ユーザPC 間で永続データをコピーする方法

*[Securing Confidential VMs in Public Clouds [IEEE CloudCom24]](https://a-s-m-asadujjaman.github.io/home/papers/asadujjaman2024securing.pdf)
主要なクラウドプロバイダーによるIntel TDXサービスを分析・評価し、マルウェア注入攻撃の可能性を特定して検出するためのソリューションを設計

*[Dep-TEE: Decoupled Memory Protection for Secure and Scalable Inter-enclave Communication on RISC-V [ASP-DAC 2025]](https://luhang-hpu.github.io/files/DepTEE-ASPDAC2025.pdf)
RISC-V Penglai EnclaveのDep-TEEはメモリ保護をアドレス変換（ページテーブルへの変換）から分離する。
ASP-DAC 2025は来年1月に日本未来科学館

*[Attestation Proof of Association [ePrint 24]](https://eprint.iacr.org/2024/1444.pdf)
ウォレットプロバイダーが発行する証明「Wallet Trust Evidence (WTE)」とEUDIウォレットの暗号化ハードウェアで使われる「Proof of Association (PoA)」に関する論文。

### 2024/11/09
*[From Confidential Computing to Zero Trust, Come Along for the (Bumpy?) Ride [HASP24]](https://dl.acm.org/doi/pdf/10.1145/3696843.3696848)
Confidential Computingを回路設計ツール
Electronic Design Automation (EDA)から考える論文。
スライドではGPUの話が面白い。
https://haspworkshop.org/2024/assets/Keynote%202.pdf

*[Device Assignment in Arm CCA [Zero Trust Hardware Architectures Workshop (ZTHA24)]](https://zerotrustworkshop.github.io/file/ZTHA_2024_Miller-Slides.pdf)
CHES併設ワークショップ。
Arm CCAでのMMUによるプロテクションのスライドに興味あり。
Granule Protection Check
https://developer.arm.com/documentation/den0126/0101/Granule-Protection-Checks

*[Tock: A Safe and Secure Operating System for Root-of-Trust Hardware [ZTHA24]](https://zerotrustworkshop.github.io/file/ZTHA_2024_Campbell-Slides.pdf)
Rustで書かれた組込みOSのTock。
試した人の記事 https://zenn.dev/hiyashiame/articles/rust-embedded-tock_1

*[FHE for hardware, hardware for FHE and beyond [ZTHA24]](https://zerotrustworkshop.github.io/file/ZTHA_2024_Mukherjee-Slides.pdf)
完全準同型暗号のハードウェアサーベイ

*[Towards Validation of TLS 1.3 Formal Model and Vulnerabilities in Intel's RA-TLS Protocol [IEEE Access 24]](https://www.researchgate.net/profile/Muhammad-Sardar-6/publication/385384309_Towards_Validation_of_TLS_13_Formal_Model_and_Vulnerabilities_in_Intel's_RA-TLS_Protocol/links/67229338db208342dede7158/Towards-Validation-of-TLS-13-Formal-Model-and-Vulnerabilities-in-Intels-RA-TLS-Protocol.pdf)
IntelのRemote Attestation TLSの論文

*[ShieldCXL: A Practical Obliviousness Support with Sealed CXL Memory [ACM Trans. Arch. Code Optim. 2024]](https://dl.acm.org/doi/pdf/10.1145/3703354)
 CXL (Compute Express Link) ＋ RAM (Oblivious RAM) の論文。

*[RA-WEBs: Remote Attestation for WEB services [arXiv 24]](https://arxiv.org/pdf/2411.01340)
ブラウザでのRemote Attestation検証するためのプロトコルの提案。
@_akakou さんの論文
github https://github.com/akakou/ra-webs/tree/release/achive-for-paper-v1
Azure SGXでデモできるらしい。


*[SoK: Integrity, Attestation, and Auditing of Program Execution [IEEE SP 2025]](https://www.computer.org/csdl/proceedings-article/sp/2025/223600a077/21B7RkMetUI)
Control Flow Integrity (CFI) とControl Flow Attestation (CFA)のメカニズムの体系的に調査

*[PORTAL: Fast and Secure Device Access with Arm CCA for Modern Arm Mobile System-on-Chips (SoCs) [IEEE SP 2025]](https://www.computer.org/csdl/proceedings-article/sp/2025/223600a013/21B7Q5c3ZHq)
モバイルArm SoC上のArm CCA 向けの安全で効率的なデバイス I/O インターフェイスである PORTAL。
Arm CCAのSoCは既にあるのかな。


### 2024/11/02
*[FuzzWiz - Fuzzing Framework for Efficient Hardware Coverage [ International Symposium on Electronics and Telecommunications (ISETC’24)]](https://arxiv.org/pdf/2410.17732)
ハードウェアファジングでカバレッジを考慮した論文。
RTL設計モジュールのパースから行う。
OpenTitanに適用が素晴らしい。

*[HyperTheft: Thieving Model Weights from TEE-Shielded Neural Networks via Ciphertext Side Channels [CCS 24]](https://yuanyuan-yuan.github.io/files/ccs24-HyperTheft.pdf)
TEE内処理のDeep Learning Netwrokの重みを推定するサイドチャネル攻撃。
AMD SEVの脆弱性CipherLeak[USENIX Sec21]とSEV-Step[IEEE SP22]を活用。
HyperTheft [CCS24]のソースコード
論文用のAnonymous Artifact公開の参考になるが、肝心の最後のanonymous.4open.scienceが見えない。
https://github.com/Yuanyuan-Yuan/HyperTheft
https://sites.google.com/view/hyper-theft
https://anonymous.4open.science/r/hyper-theft-7F20/

*[CIPHERSTEAL: Stealing Input Data from TEE-Shielded Neural Networks with Ciphertext Side Channels [IEEE SP25]](https://yuanyuan-yuan.github.io/files/sp25-Cipher-Steal.pdf
AMD SEVに対するNeural Networkのサイドチャネル攻撃を拡張して暗号化した画像入力を再現する。
ソース　https://github.com/Yuanyuan-Yuan/CipherSteal

*[SemPat: From Hyperproperties to Attack Patterns for Scalable Analysis of Microarchitectural Security [CSS 24]](https://people.eecs.berkeley.edu/~sseshia/pubdir/ccs24.pdf)
マイクロアーキテクチャにおけるセキュリティ検証を組み合わせて脆弱性を自動的に見つける提案。

*[Cubevisor: A Multi-Realm Architecture Design For Running Vm With Arm Cca [ACSAC 24]](https://www.openconf.org/acsac2024/modules/request.php?module=oc_program&action=summary.php&id=93)
ARM CCA (Confidentail Comuter Architecutre)に基づく新しい安全な仮想化アーキテクチャのCubeVisor。
ハイパーバイザと VM を組み合わせた Cube を単位にするらしい。

*[Confidential Computing With Heterogeneous Devices At Cloud-Scale [ACSAC 24]](https://openconf.org/acsac2024/modules/request.php?module=oc_program&action=summary.php&id=297)
GPU、NPU、FPGA などのドメイン固有アクセラレータ (DSA)をTEEプロキシとして機能するセキュリティ コントローラー (SC) を仲介して使えるようにする提案。
これも興味あり。

*[T-Edge: Trusted Heterogeneous Edge Computing [ACSAC 24]](https://www.openconf.org/acsac2024/modules/request.php?module=oc_program&action=summary.php&id=282)
Arm Cortex-Aを含むSoC-FPGAでTrustZoneを有効にして、TEEのみが使えるFPGAとするものらしい。
Proverifで検証する部分にも興味あり。

*[Routee: Secure, Scalable, and Efficient Off-Chain Payments Using Trusted Execution Environments [ACSAC24]](https://www.openconf.org/acsac2024/modules/request.php?module=oc_program&action=summary.php&id=161)
同じ著者論文がarXiv2020にある。苦労！
[RouTEE: A Secure Payment Network Routing Hub using Trusted Execution Environments [arXiv 20]](https://arxiv.org/abs/2012.04254)

*[Kicking the Firmware Out of the TCB with the Miralis Virtual Firmware Monitor [2nd Workshop on Kernel Isolation, Safety and Verification (KISV 2024)] SOSP併設](https://charlycst.github.io/papers/miralis-kisv.pdf)
ファームウェアをTCBから除外し、仮想マシン内に隔離するアーキテクチャを提案。
RISC-Vで実装。

*[An eDRAM-Based In-Situ-Computing Processor for Homomorphic Encryption Evaluation on the Edge [European Solid-State Electronics Research Conference (ESSERC24)]](https://ieeexplore.ieee.org/abstract/document/10719576)
データが生成される場所(センサorメモリ)で直接計算を行うin-situ computingに準同型暗号を付加。

### 2024/10/26
*[Enhancing IoT Security Through Trusted Execution Environments [International Conference on Image, Algorithms and Artificial Intelligence (ICIAAI 2024)]](https://www.atlantis-press.com/proceedings/iciaai-24/126004083)
論文にある
Qualcomm Secure Processing Unit (SPU)
はFIPS 140-2 (2019)あり。
https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp3549.pdf

*[Toleo: Scaling Freshness to Tera-scale Memory using CXL and PIM [arXiv 24]](https://arxiv.org/pdf/2410.12749)
TEE内メモリの完全性を保証するMerkle ツリーアプローチではテラスケールは難しいので、CXLとPIM (Processing-in-Memory)を活用したスマートメモリの提案。
このTEEメモリ管理は興味深い。

*[Automating IETF Insights generation with AI [arXiv24]](https://arxiv.org/pdf/2410.13301)
IETFワーキンググループの活動に関する包括的なレポートの生成を自動化する「IETF Insights」プロジェクトの紹介。
但し、このレポートでも132ページもある。
関係しそうなところだけ読めばよいか。

*[STASE: Static Analysis Guided Symbolic Execution for UEFI Vulnerability Signature Generation [Automated Software Engineering (AES24)]](https://dl.acm.org/doi/abs/10.1145/3691620.3695543)
UEFIをシンボリック実行で解析するSTatic Analysis guided Symbolic Execution (STASE)の提案。

*[Fastrack: Fast IO for Secure ML using GPU TEEs [arXiv24]](https://arxiv.org/pdf/2410.15240)
Nvidia H100のTEEを使った機械学習高速化の論文。
H100 TEEは使ってみたい。どこかで提供してくれないかな。【緩募】

*[DataSeal: Ensuring the Verifiability of Private Computation on Encrypted Data [arXiv24]](https://arxiv.org/pdf/2410.15215)
完全同型暗号で低オーバーヘッドの整合性と検証可能性を確保することは未解決。アルゴリズムベースのフォールトトレランス(ABFT)を組み合わせ、高効率で検証可能な計算を提案

### 2024/10/19
*[An Experimental Evaluation of TEE technology Evolution: Benchmarking Transparent Approaches based on SGX, SEV, and TDX[arXiv24]](https://arxiv.org/pdf/2408.00443v1)
Linuxアプリを実行できるVM型TEEのIntelTDX、AMDSEVとランタイム付のGramine-SGX、Occlum-SGXの性能比較する論文

*[MuEOC: Efficient SGX-based Multi-key Homomorphic Outsourcing Computation for E-health System [IEEE Trans. Dependable and Secure Computing 2024]](https://ieeexplore.ieee.org/abstract/document/10711299)
信頼できる第三者を必要としない SGX ベースのマルチキー準同型アウトソーシング計算スキームである MuEOC

*[Remote attestation for autonomous vehicle fleets [escar Europe 2024]](https://hss-opus.ub.ruhr-uni-bochum.de/opus4/frontdoor/index/index/year/2024/docId/12714)
信頼できるマスターECU のない自動運転車用のリモート認証プロトコルを開発。
TPMベースらしい。

*[FIDO2: A NEW ERA IN SECURE WEB AUTHENTICATION [International Journal of Computer Engineering and Technology (IJCET24)]](https://iaeme.com/MasterAdmin/Journal_uploads/IJCET/VOLUME_15_ISSUE_4/IJCET_15_04_074.pdf)
FIDO2の技術的アーキテクチャ、セキュリティ機能、実装の課題、そしてサイバーセキュリティへの潜在的な影響について包括的な解説。

*[TDXdown: Single-Stepping and Instruction Counting Attacks against Intel TDX [CCS24]](https://uzl-its.github.io/tdxdown/tdxdown_preprint.pdf)
gihub 
https://github.com/UzL-ITS/tdxdown
Intel TDXはシングルステッピング攻撃対策があるが、検出ヒューリスティックと防止メカニズムの両方回避可能
Intel's TDXdown
https://www.intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2024-10-08-001.html

*[Gramine-TDX: A Lightweight OS Kernel for Confidential VMs [CSS 24]](https://zenodo.org/records/12779161)
confidentil VM は小規模セキュリティクリティカルなワークロードには適してない。
単一目的でセキュアな未変更Linux ワークロードを実行する Gramine-TDX OS カーネル
https://github.com/gramineproject/gramine-tdx

*[Confidential VMs Explained: An Empirical Analysis of AMD SEV-SNP and Intel TDX [SIGMETRICS ‘25]](https://dimstav23.github.io/publications/)
まだ論文が出てないが、これは読みたい。

*[Confidential VMs Explained: An Empirical Analysis of AMD SEV-SNP and Intel TDX [SIGMETRICS ‘25]](https://dimstav23.github.io/publications/)
まだ論文が出てないが、これは読みたい。

*[SoK: Software Compartmentalization [arXiv 24]](https://arxiv.org/pdf/2410.08434)
Compartmentalization(区画化)は歴史が長い技術の割には実用化されていない。
61のCompartmentalizationシステムを分析し、限界を調査した論文。

*[Sharing without Showing: Secure Cloud Analytics with Trusted Execution Environments [IEEE SecDev 24]](https://arxiv.org/pdf/2410.10574)
データは所有者のキーで暗号化され、SGXのみで処理されることで元データが漏れない方式らしい。
元同僚のCyrille Arthoのチーム。ソースコードではattested_tlsが使われている。
https://github.com/marbirg/sharing-without-showing

*[RISC-V Needs Secure “Wheels”: the MCU Initiator-Side Perspective [arXiv 24]](https://arxiv.org/pdf/2410.09839)
車載セキュリティ認証規格であるISO21434に対応するためにRISC-VのWorldGuardを適用する話。
WorldGuradに興味あり！
@sandro2pinto 先生の論文。
RISC-V WorldGuardの情報。
QEMUでのパッチが上がっている。
https://lists.nongnu.org/archive/html/qemu-riscv/2024-06/msg00206.html
WorldGuard Specification
https://lists.riscv.org/g/security/attachment/711/0/worldguard_rvia_spec-v0.4.pdf

*[Specification and Verification of Strong Timing Isolation of Hardware Enclaves [CCS 24]](https://people.csail.mit.edu/stellal/papers/isolation-CCS24.pdf)
TEEの隔離実行はマイクロアーキテクチャレベルのタイミングサイドチャネル攻撃が可能である。
タイミング隔離を実装するアーキテクチャを仕様化。
https://github.com/mit-plv/isolation


### 2024/10/12
*[A Comprehensive, Automated Security Analysis of the Uptane Automotive Over-the-Air Update Framework [RAID 24]](https://dl.acm.org/doi/pdf/10.1145/3678890.3678927)
車載OTAとして標準のUptaneに対する形式検証。
無限状態モデルチェッカーと暗号プロトコル検証器を適用して脆弱性を見つけた
https://github.com/lorchrob/UptaneModels

*[TRACES: TEE-based Runtime Auditing for Commodity Embedded Systems [ACSAC24]](https://arxiv.org/pdf/2409.19125)
ARM Cortex-M33ベース(STM32L552ZE)のTEEを活用したControl Flow Attestation (CFA)を提供するTRACES。
これをRapsberry Pi Pico2(RP2040)に使えないかな。
https://github.com/RIT-CHAOS-SEC/TRACES/

*[Securing Cloud File Systems with Trusted Execution [IEEE Trans Dependable and Secure Computing 2024]](https://ieeexplore.ieee.org/abstract/document/10704991)
TEE(Intel Core SGX)を活用したファイルシステムBFS

*[Impact of Memory Hierarchy on Memory Encryption Performance [IEEE Access 24]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10703037)
認証付きメモリ暗号化のアクセスの遅延を抑制するメタデータキャッシュの提案。
Intel SGXで使われているのはPAT: Parallelizable Authentication Trees

*[DORAMI: Privilege Separating Security Monitor on RISC-V TEEs [arXiv 24]](https://arxiv.org/pdf/2410.03653)
RISC-VのM-modeで実行するSM(Security Monitor)をファームウェアから分離し、TEEの攻撃対象領域を減少させるDORAMIの提案。
Shweta Shinde(ETH)先生。
https://dorami-riscv.github.io/

*[TEE-Receipt: A TEE-based Non-repudiation Framework for Web Applications [SecureComm24]](https://users.encs.concordia.ca/~mmannan/publications/tee-receipt-SecureComm24.pdf)
Web Appは法的責任を回避するための否認に対して脆弱なのでTEEを活用した非対称の否認防止フレームワークTEE-Receiptを提案。
https://github.com/TEE-Receipt
Mannan＠Concordia先生

*[Revisiting SGX-based Encrypted Deduplication via PoW-Before-Encryption and Eliminating Redundant Computations [IEEE Trans Dependable and Secure Computing 24]](https://ieeexplore.ieee.org/abstract/document/10707301)
TEEによって暗号化されたメモリ重複排除。暗号化前の PoW (PbE) と呼ばれる新しいパラダイム。

*[Testing the limits of SPDM: Authentication of intermittently connected devices [Computers & Security 24]](https://www.sciencedirect.com/science/article/abs/pii/S0167404824004474)
DMTFのSecurity Protocol and Data Model (SPDM)の継続接続が想定されているが、接続が失われ際のプロトコル全体の再実行調査。


### 2024/10/05
*[SecureExecutor: An Automated Way to Leverage SCONE to Enhance Application Security [IEEE International Conference on Cyber Security and Resilience (CSR24)]](https://ieeexplore.ieee.org/abstract/document/10679349)
SCONE の活用を簡素化および自動化することを目的とした Linux ユーティリティである SECUREExECUTOR

*[Enhancing Healthcare Data Confidentiality through Decentralized TEE Attestation [IEEE International Conference on Cyber Security and Resilience (CSR24)]](https://ieeexplore.ieee.org/abstract/document/10679402)
Remote AttestationとBlockChainを組み合わせた
Decentralized Attestation Mechanism

*[ROT: Retention and Operation Limitation Using TEE [IEEE International Conference on Cyber Security and Resilience (CSR24)]](https://ieeexplore.ieee.org/abstract/document/10679459)
自分のデータが他の当事者と共有されず、一定期間後に削除されるという保証を提供するTEE。
データ保存のTEEだけだと無理だと思う。

*[Elevating Security with Arm CCA [CACM 24]](https://dl.acm.org/doi/pdf/10.1145/3685700)
Armv9-Aアーキテクチャから導入される
CCA (Confidential Computing Architecutre)の解説。

*[DMA: Mutual Attestation Framework for Distributed Enclaves [International Conference on Information and Communications Security (ICICS 2024)]](https://icics2024.aegean.gr/wp-content/uploads/2024/08/150560135.pdf)
Attestation Evidenceの鮮度を保証し、信頼を確保に合意アルゴリズムを使うDMA (Decentralised Mutual Attestation)。
DMA (Decentralised Mutual Attestation)のソースコード
https://github.com/Seix61/DMA
論文を読むとSGXがベースとしているが、
SGX1 (i7-7700 or i5-8300H)
と
SGX2 (Xeon Platinum 8369B)
で試しているらしい。
JANUS https://sites.google.com/view/janus-ra との比較もあり。

*[The Sting Framework: Proving the Existence of Superclass Adversaries [2024]](https://www.cs.cornell.edu/~mahimna/pdf/sting.pdf)
従来のAccountabilityはセキュリティの敵対的なプレイヤーを特定することを目的。
Superclass Accountabilityはセキュリティの仮定を破る敵対者の存在を証明する。
SGX  Gramineを活用。Ethereum SGXベースのFlashbots (Ethereum address: 0xc83dad...0965D6) https://etherscan.io/address/0xc83dad6e38bf7f2d79f2a51dd3c4be3f530965d6
を活用している。

*[ZKSA: Secure mutual Attestation against TOCTOU Zero-knowledge Proof based for IoT Devices [Computers & Security 25]](https://www.sciencedirect.com/science/article/abs/pii/S0167404824004413)
Time-Of-Check-Time-Of-Use (TOCTOU) 攻撃に対するゼロ知識証明に基づくセキュア相互認証 (ZKSA)

*[End-to-End Trusted Computing Architecture for Vehicular Over-the-Air Updates [Techical Report, Universidade Federal do Rio de Janeiro 2024]](https://www.gta.ufrj.br/ftp/gta/TechReports/TBS24.pdf)
Gramine-SGXとCACIC-DevKit (Trusted Access Control for IoT Data in Cloud using Enclaves)による車載用OTA。
私のTrustCom20論文が参照されている。

*[SHELTER: Extending Arm CCA with Isolation in User Space [USENIX Sec 23]](https://www.usenix.org/conference/usenixsecurity23/presentation/zhang-yiming)
Arm CCAが提供するVMベースTEEを拡張してユーザ空間のアプリ隔離でも使えるようにするSHELTERの提案。
 https://github.com/Compass-All/SHELTER

*[SpecCFA: Enhancing Control Flow Attestation/Auditing via Application-Aware Sub-Path Speculation [ACSAC 24]](https://arxiv.org/pdf/2409.18403)
ARM Cortex-M33 TrustZoneで使えるControl Flow Attestation (CFA)を有効にするSpecCFA

### 2024/09/28
*[Teamwork Makes TEE Work: Open and Resilient Remote Attestation on Decentralized Trust [arXiv24]](https://arxiv.org/abs/2402.08908)
新しいリモートアテステーション”JANUS”提案。Universal Composability (UC) をベース。
1) 物理的に複製できないPUFを固有の信頼のルートとして導入。
2) ブロックチェーンとスマートコントラクトを使用した分散型
3) ソースコード [JANUS Remote Attestation](https://sites.google.com/view/janus-ra)

* 類似のブロックチェインベースリモートアテステーション RAVe
1) リモートアテステーション"RAVe"のソース[On-Chain Remote Attestation Verification](https://github.com/PufferFinance/rave)
2) [RAVeの解説](https://docs.puffer.fi/technology/RAVe/)
3) [Demystifying remote attestation by taking it on-chain](https://collective.flashbots.net/t/demystifying-remote-attestation-by-taking-it-on-chain/2629)

*[Automated Side-Channel Analysis of ARM TrustZone-M Programs [Security of Industrial Control Systems & of Cyber-Physical Systems (CyberICPS 2024)]](https://conferences.ds.unipi.gr/cybericps2024/assets/papers/8.pdf)
タイミングサイドチャネルを検出するためのシンボリック実行と静的解析を使用するツールSCFARM

*[TeeRollup: Efficient Rollup Design Using Heterogeneous TEE [arXiv24]](https://arxiv.org/pdf/2409.14647)
ブロックチェーンのスケーラビリティを向上させるRollupは高いガスコストや遅延などの問題がある。TEEを活用したTeeRollupではゼロ知識ロールアップ(zk-rollups)に比べ、検証コストを約86%削減

*[Confidential Container Groups: Implementing Confidential Computing on Azure Container Instances [CACM 2024]](https://dl.acm.org/doi/full/10.1145/3686261)
Microsoftが提供するAzureで提供するConfidential ContainerのParma。
https://www.microsoft.com/en-us/research/publication/confidential-container-groups/

*[Parma: Confidential Containers via Attested Execution Policies [arXiv 23]](https://arxiv.org/abs/2302.03976)
証明された実行ポリシーに基づいてConfidential Containerの証明と実行の整合性を提供するマイクロソフトのParma。
ソースはhcsshimの一部にあるらしい。
https://github.com/microsoft/hcsshim/tree/main/pkg/securitypolicy

*[MECURY: Practical Cross-Chain Exchange via Trusted Hardware [arXiv24]](https://arxiv.org/abs/2409.14640)
ブロックチェーンはオンチェーン検証コストが高いなどの問題がある。信頼できる実行環境 (TEE) を活用して参加者を悪意のある行為から保護し、オンチェーン検証を効率的にするMECURY

*[DITTO: Elastic Confidential VMs with Secure and Dynamic CPU Scaling [arXiv 24]](https://arxiv.org/pdf/2409.15542)
ワークロードに俊敏性に対応するElastic CVMであるDITTOの提案。
Worker vCPUにより、ハイパーバイザによるCPUリソースのランタイム調整が可能。
オハイオ州立大学Zhiqiang Lin先生

*[TEE-based designs for network gateways, web authentication, and VM introspection [Saarland Univ 24]](https://publikationen.sulb.uni-saarland.de/bitstream/20.500.11880/38473/1/ffschwarz-dissertation-2024.pdf)
SGX-Enforcing Network Gateway ]USENIX Security 20],
FeIDo [CCS22],
00SEVen [USENIX Security 24]
を通したFabian Frank Schwarzさんの博論。


### 2024/09/21
*[FortifyPatch: Towards Tamper-Resistant Live Patching in Linux-Based Hypervisor [ACM ISSTA ’24]](https://dl.acm.org/doi/pdf/10.1145/3650212.3652108)
Linuxのライブパッチシステム。
ArmのCCAで導入されたGPT: Granule Protection Tablesを利用してパッチの整合性を確保する。
ソース
https://github.com/HammerSecurity-Lab/FortifyPatch

*[ReminISCence: Trusted Monitoring Against Privileged Preemption Side-Channel Attacks [ESORICS 2024]](https://link.springer.com/chapter/10.1007/978-3-031-70903-6_20)
TEEが直面する特権プリエンプションサイドチャネル攻撃に対して、タイマー割り込みの制御を強制するスケジューリングのReminISCenceを提案。
RISC-V HPMを活用する

*[Beyond the Surface: Validation Challenges and Opportunities for Confidential Computing[4th Program Analysis and Verification on Trusted Platforms (PAVeTrust) Workshop]](https://vanbulck.net/files/pavetrust24.pdf)
Jo Van Bulck先生のTEE関連研究が網羅されている！

*[Presentation: Comprehensive Specification and Formal Analysis of Attestation Mechanisms in Confidential Computing [2023]](https://www.researchgate.net/publication/371948775_Presentation_Comprehensive_Specification_and_Formal_Analysis_of_Attestation_Mechanisms_in_Confidential_Computing)
PAVeTrust2024で類似の発表あり。
これをベースしていると予想。
Intel TDXについての
TCB Claimed by Intel
が興味深い。

*[Formal Specification and Verification of Architecturally-Defined Attestation Mechanisms in Arm CCA and Intel TDX [IEEE Access 23]](https://ieeexplore.ieee.org/document/10373038)
ProVerifを使ったArm CCA と Intel TDX のAttestionの形式検証。
ソースコード
https://github.com/CCC-Attestation/formal-spec-TEE

*[Trusted Execution for Private and Secure Computation: a Composable Approach [Ph.D Thesis, University of Edinburgh 2024]](
https://lorenzo.martinico.me/publications/papers/thesis.pdf)
UC (universal composability)フレームワークによるTEEの形式化に興味あり。

*[Confidential Computing and Related Technologies: A Critical Review [Cybersecurity23]](https://link.springer.com/content/pdf/10.1186/s42400-023-00144-1.pdf)
条件
Data integrity, confdentiality
Code integrity, confdentiality
Authenticated Launch
Programmability
Attestability
Recoverability
を比較。
YouTube https://www.youtube.com/watch?v=NgV_xKbiylE

*[Embedded Elapsed Time Techniques in Trusted Execution Environment for Lightweight Blockchain [IEEE Blockcahin 24]](https://www.computer.org/csdl/proceedings-article/blockchain/2024/515900a081/20l5jchmsec)
コンセンサスプロトコルの経過時間を証明する証明メカニズム”Proof of Hardware Time (PoHT)"の提案。
ARM Cortex-A7のTEE(TrustZone)とTPMで実装

*[TEE-MR: Developer-friendly data oblivious programming for trusted execution environments [Computers & Security 24]](https://www.sciencedirect.com/science/article/abs/pii/S0167404824004243)
TEEに対するサイドチャネル攻撃を防ぐアクセス パターン保護が入った
oblivious TEE with MapReduce (TEE-MR)

*[Beyond Isolation: OS Verification as a Foundation for Correct Applications[HotOS23]](https://research.vmware.com/publications/beyond-isolation-os-verification-as-a-foundation-for-correct-applications)
形式検証されたシステムソフトとして
[seL4[SOSP'09]](https://dl.acm.org/doi/proceedings/10.1145/1629575),
[Verve[PLDI'10]](https://dl.acm.org/doi/10.1145/1806596.1806610),
[Hyperkernel[SOSP'17]](https://dl.acm.org/doi/pdf/10.1145/3132747.3132748),
[CertiKOS[OSDI'16]](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu),
[SeKVM[USENIX Sec21]](https://www.usenix.org/conference/usenixsecurity21/presentation/li-shih-wei)
の比較が興味深い。

*[Android Private Compute Core Architecture [arXiv 22]](https://arxiv.org/abs/2209.10317)
Android のプライベートコンピューティングコア (PCC) は、オペレーティングシステム内の安全な分離された環境。参考資料
[Private Compute Coreって何？ 安心してスマホを利用できる仕組みとは](https://www.android.com/intl/ja_jp/articles/280/)

### 2024/09/14
*[On CHERIfying Linux 5.15 [2024]](https://git.codeproxy.net/cheri-linux/.github/files/13544238/CHERI_White_Paper_v3.pdf)
この論文は
Cherifying Linux: A Practical View on using CHERI [EuroSec '24]
https://dl.acm.org/doi/pdf/10.1145/3642974.3652282
と同じ著者による詳細版。
これを動かすためのXilinx VCU118が欲しい。

*[Confidential Computing: A Security Overview and Future Research Directions. [Italian Conference on Cyber Security (ITASEC 2024)]](https://re.public.polimi.it/bitstream/11311/1272466/1/CC_Survey_ITASEC%20%283%29.pdf)
コンフィデンシャルコンピューティングのサーベイ論文。
Intel TDX, AMD SEV, Arm CCA, IBM PEF の比較表がおもしろい。

*[Confidential Computing Transparency [arXiv24]](https://arxiv.org/pdf/2409.03720)
ケンブリッジとGoogleによる
機密計算の透明性フレームワーク(Confidential Computing Transparency framework)
の提案。

*[PeTAL: Ensuring Access Control Integrity against Data-only Attacks on Linux [CCS24]](https://compsec.snu.ac.kr/papers/juhee-petal.pdf)
データのみの攻撃(Data-only Attacks)によるメモリ破壊に対するARMベースLinuxカーネルの実践的なアクセス制御の整合性ソリューションであるPeTALを提案

*[Confidential Computing on nVIDIA H100 GPU: A Performance Benchmark Study [arXiv 24]](https://arxiv.org/pdf/2409.03992)
NVIDIA H100 コンフィデンシャル コンピューティングのオーバーヘッド調査。
大規模言語モデル)LLM)の推論タスクのパフォーマンスへの影響を評価。5％未満らしい。

*[TitanSSL: Towards Accelerating OpenSSL in a Full RISC-V Architecture Using OpenTitan Root-of-Trust [International Conference on Computer Safety, Reliability, and Security 24]](https://link.springer.com/chapter/10.1007/978-3-031-68606-1_11)
システムオンチップ上でOpenTitanと統合した RISC-V CVA6 でTitanSSLを実現

*[Unleashing OpenTitan’s Potential: a Silicon-Ready Embedded Secure Element for Root of Trust and Cryptographic Offloading [arXiv24]](https://arxiv.org/pdf/2406.11558)
これもOpenTitanをRoot of Trustとして活用した論文。

*[Confidential Computing Proofs: An alternative to cryptographic zero-knowledge [ACM Queue 24]](https://dl.acm.org/doi/pdf/10.1145/3689949)
 Microsoft AzureのCTOであるMark Russinovichによる機密計算(Confidential Computing: CC)とゼロ知識証明(Zero-Knowledge Proof: ZKP)を活用する方法について説明

*[CacheWarp: Software-based Fault Injection using Selective State Reset [USENIX Sec 24]](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-ruiyi)
タイトルから分かり難いがAMD SEV-SNP に対するソフトウェアベースの攻撃である CacheWarp。
ゲスト VM の変更されたキャッシュ ラインを以前の (古い) 状態に戻す機能を悪用

*[Spill the TeA: An Empirical Study of Trusted Application Rollback Prevention on Android Smartphones [USENIX Sec 24]](https://www.usenix.org/system/files/usenixsecurity24-busch-tea.pdf)
スマホベンダー５社のArm Trustzoneで動くTAに対して、ロールバック防止の状態を評価

*[GlobalConfusion: TrustZone Trusted Application 0-Days by Design [USENIX Sec 24]](https://www.usenix.org/system/files/usenixsecurity24-busch-globalconfusion.pdf)
GlobalPlatformが定義するInternal Core APIの実装脆弱性調査し、仕様の拡張を提案。
ツールも公開
https://github.com/HexHive/GlobalConfusion



### 2024/09/07
*[One System Call Hook to Rule All TEE OSes in the Cloud [CLOUD 24]](https://ieeexplore.ieee.org/abstract/document/10643906)
TEE OSを拡張するためのバイナリ書き換えxpoline++の提案。
TEE OSと言っているがターゲットはSGXで
Graphene-SGX (現在のGramine), Occlum, SGX-LKL,　MystikOS
が対象。

*[S2TAR: Shared Secure Trusted Accelerators with Reconfiguration for Machine Learning in the Cloud [CLOUD 24]](https://ieeexplore.ieee.org/abstract/document/10643939)
TEEからTPUを共有するために動的パーティショニングに対応したTPU。
パーティショニングは面白いけどマイグレーションに対応できるのかな。

*[SCAFinder: Formal Verification of Cache Fine-grained Features for Side Channel Detection [IEEE Tras. Information Forensics and Security 24]](https://ieeexplore.ieee.org/abstract/document/10658991)
キャッシュの動作とレイテンシ特性を抽象化したモデル検査技術によってキャッシュ サイドチャネル攻撃を識別

*[AGATE: Augmented Global Attested Trusted Execution in the Universal Composability framework [ePrint Archive 2024]](https://eprint.iacr.org/2024/1369.pdf)
ユニバーサルコンポーザビリティ(Universal Composability：UC)をTEEで使うためにTEEがどのような前提条件に基づいているのかを明確にする論文

### 2024/08/31
*[SoK: An Introspective Analysis of RPKI Security [arXiv24]](https://arxiv.org/pdf/2408.12359)
Resource Public Key Infrastructure; RPKIのセキュリティ解析論文.
参考記事.[RPKIとは何か ～起源といま～](https://blog.nic.ad.jp/2022/7714/)

*[A Comprehensive Survey of TPM for Defense Systems[KSII Transactions on Internet and Information Systems2024]](https://itiis.org/digital-library/100960)
TPMサーベイ論文。韓国のETRIによる。DHA: Device Health Attestationの話は興味がある。TXTについてはSecured-Core PCでも使われている。

*[AMD Trusted Execution Environment on the PSP/ASP [2023]](https://community.amd.com/t5/processors/amd-trusted-execution-environment-on-the-psp-asp/td-p/576024)
AMD-TEE (AMD’s Trusted Execution Environment)はAMDのPSP(Arm Cortex-Aベース)で実行されるTEE。[Linux Kerenl対応状況](https://docs.kernel.org/tee/amd-tee.html)

*[PreSIT: Predict Cryptography Computations in SGX-Style Integrity Trees [IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems 2024]](https://ieeexplore.ieee.org/abstract/document/10643555)
SGXのメモリ暗号・完全性はオーバーヘッドが大きいのでッシュや復号化の部分的な事前計算をする提案

*[ZipChannel: Cache Side-Channel Vulnerabilities inCompression Algorithms [DSN 24]](https://dsn2024uq.github.io/Proceedings/pdfs/DSN2024-6rvE3SSpzFYmysif75Dkid/410500a223/410500a223.pdf)
SGX内の圧縮アルゴリズムもサイドチャネル攻撃できるらしい。

*[Mind Your Roots of Trust! [MIT 2024]](https://d197for5662m48.cloudfront.net/documents/publicationstatus/219370/preprint_pdf/9de2bae60ec727136dadac9c834b4c05.pdf)
MITのGuy Fedorkowと Thomas HardjonoによるIoTセキュリティでRoot of Trustが必要な解説。

*[TCEC: Integrity Protection for Containers by Trusted Chip on IoT Edge Computing Nodes [IEEE Sensors Journal2024]](https://ieeexplore.ieee.org/abstract/document/10645734)
Trusted Container for Edge Computing (TCEC)はTrusted Agent (TA) と Virtual Trusted Platform Module (vTPM) Manager で構成。
ソース　https://github.com/chrisli1995/paper/tree/main/TCEC

*[Security Enhancement of an Authentication Scheme Based on DAC and Intel SGX in WSNs[ISeCure, 2024]](https://openurl.ebsco.com/EPDB%3Agcd%3A8%3A30391912/detailv2?sid=ebsco%3Aplink%3Ascholar&id=ebsco%3Agcd%3A179095371&crl=c)
既にdynamic authentication credentials (DACs)とIntel SGXを組み合わせた wireless sensor networks (WSNs) の認証技術はあるが、その脆弱性を示し、改良案の提案。

*[ParTEETor: A System for Partial Deployments of TEEs within Tor [arXiv 2024]](https://arxiv.org/pdf/2408.14646)
既にTorでSGXを使う研究はSGX-Tor[Transactions on Networking 2018]があるが、ネットワーク内のすべてのリレーがTEEベースは非現実的。リレーを選択的にSGXで実行するParTEETorの提案。

*[ZT-OTA Update Framework for IoT Devices Toward Zero Trust IoT[COMPSAC 24]](https://www.computer.org/csdl/proceedings-article/compsac/2024/769600c195/1ZIULg1DkgU)
ゼロトラストIOTのためのソフトウェアを更新すOTA(Over The Air)技術の提案。更新ばかりでなく、脆弱性が見つかった場合の対応なども含まれている。NIIの研究。


### 2024/08/24
*[A Hardware-Based Correct Execution Environment Supporting Virtual Memory [IEEE Access, 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10636152)
検証可能計算(Verifiable Copmputation)を保証する[CEEv1](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9273052)は仮想メモリを提供していないかったため、それを改良したCEEv2。
逆ページテーブルメカニズムでページマッピングの違法な変更を検出・防止

*[SentinelBoot: A demonstrative, maximally memory safe, cryptographically secure bootloader for RISC-V written in Rust [University of Manchester, 2024]](https://lawrencehunter.github.io/SentinelBoot-Thesis/SentinelBoot.pdf)
RustベースのRISC-V ブートローダ。ベクトル暗号拡張を使ったセキュアブート。github 
https://github.com/LawrenceHunter/SentinelBoot

*[MaTEE: Efficiently Bridging the Semantic Gap in TrustZone via Arm Pointer Authentication [IEEE Tras. Dependable and Secure Computing 24]](https://ieeexplore.ieee.org/abstract/document/10638181)
MaTEEはArmのポインタ認証(PA)を利用して、TAからCAのアイデンティティに紐付け、悪意のあるリクエストの偽装を防ぐ。

*[On Kernel’s Safety in the Spectre Era (And KASLR is Formally Dead) [CCS 24]](https://www-sop.inria.fr/members/Martin.Avanzini/publications/DAR:CCS:24.pdf)
ASLRは投機的実行やサイドチャネルができる攻撃者に対しては弱いことを示し、Spectre時代においてカーネルの安全性を強制するための十分な条件を規定。
さすがCSCS。面白そう。

*[SoK: Runtime Integrity [arXiv 24]](https://arxiv.org/pdf/2408.10200)
ランタイム整合性メカニズムである制御フロー整合性（CFI: Control Flow Integrity）と制御フロー証明（CFA: Control Flow Attestation）を体系的に整理。

*[Confidential Computing on Heterogeneous Systems: Survey and Implications [arXiv 24]](https://arxiv.org/pdf/2408.11601)
TEEとGPU, FPGA, ニューラルプロセッシングユニット(NPU),特定用途向け集積回路(ASIC)を組み合わせたシステムのサーベイ。
これはこれから来るConfidential Computingだと思う。

*[BarriCCAde: Isolating Closed-Source Drivers with ARM CCA [SysTEX 24]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10628727)
Arm CCAを使ってクローズドソースドライバーをカーネルから分離するための新しい設計である BarriCCAde。
eBPFベースのフィルターでどのカーネルレベルのリソースにアクセスできるかを細かく指定

*[Minimal Partitioning Kernel with Time Protection and Predictability [SysTEX 24]](https://ieeexplore.ieee.org/abstract/document/10628641)
RISC-VのPMP (Physical Memory Protection)を用いたカーネルパーティションニング。
MutiZoneベースのOpenMCZ。

*[SyncEmu: Enabling Dynamic Analysis of Stateful Trusted Applications [SysTEX24]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10628764)
Androidデバイスにある独自のTAの動的分析を可能にするSyncEmu。
Huaweiデバイスにあるクローズド ソースのTEE 実装である TrustedCore を正常にリホスト。
https://github.com/syncemu/syncemu

*[Conditional Network Availability: Enhancing Connectivity Guarantees for TEE-Based Services [SysTEX 24]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10628610)
TEEベースのネットワーキングである「条件付きネットワーク可用性(CNA)」の提案。
Arm TrustZoneベースソースコード。Nitrogen8M用
https://github.com/conditional-network-availability/src

### 2024/08/17
*[HyperWallet: cryptocurrency wallet as a secure hypervisor-based application [EURASIP Journal on Information Security volume 2024]](https://jis-eurasipjournals.springeropen.com/articles/10.1186/s13635-024-00159-2)
セキュア I/Oを備えたTEEを作成できる小型ハイパーバイザのVirtSecIO。
SGXIOはVirtSecIOに似た小さなTCBを持つ薄いハイパーバイザ

*[Secure Prefetching for Secure Cache Systems [MICRO 2024]](https://www.cse.iitb.ac.in/~biswa/MICRO24.pdf)
Spectre的なTransient execution attackの対処にはdelay-basedかinvisible speculationがある。提案はinvisible speculationであるGhostMinion [MICRO 21]を超える。

*[Automated Intel SGX Integration for Enhanced　Application Security [IEEE ACCESS 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10632129)
既存のC/C++アプリケーションからIntel SGXのEnclaveを自動的に生成する研究。Frama-Cを使ってCall Graphを生成して区別するらしい

*[SGX Based Cloud-Edge Collaborative Secure Deduplication [ICPP Workshops '24]](https://dl.acm.org/doi/pdf/10.1145/3677333.3678271)
Memory Deduplicationではなく、Clould StorageのDeduplicationに注意。

*[Performance Overheads of Confidential Virtual Machines [IEEE MASCOTS'23]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10387607)
CPU集約型ワークロードは非機密VMでも大きなパフォーマンス差がないが、キャッシュ/メモリのレイテンシーに敏感な一部のワークロードではパフォーマンス低下が見られる。

*[How to Explain Trusted Execution Environments (TEEs)? [USENIX SOUPS 24, Poster]](https://www.usenix.org/system/files/soups2024_poster36_abstract-carreira_final.pdf)
タイトルが面白い。「どのようにTEEを説明するか」
RQ1: TEE説明にはどのようなコンポーネントが含まれるべきか
RQ2: TEEの理解を向上させるためにはどのコンポーネントが含まれるか

*[SecuDB: An In-enclave Privacy-preserving and Tamper-resistant Relational Database [VLDB 2024]](https://www.comp.nus.edu.sg/~ooibc/secudb.pdf)
Intel TDXにRDBMS全体を配置することで、マルチグラニュラリティのプライバシー保護および改ざん耐性を備えたリレーショナルデータベース"SecuDB"

*[DEVLORE: Extending Arm CCA to Integrated Devices A Journey Beyond Memory to Interrupt Isolation [arXiv 24]](https://arxiv.org/pdf/2408.05835)
Arm CCAのレルムVMが統合された周辺機器に直接アクセスできるようにするDEVLOREの提案。
割り込み管理をハイパーバイザーにオフロードし正確性チェック。

*[Control-Flow Attestation: Concepts, Solutions, and Open Challenges [arXiv 24]](https://arxiv.org/pdf/2408.06304)
制御フローアテステーション（Control-flow Attestation）のサーベイ。2016年から2024年の間に発表された30以上の論文を調査。

*[Swarm-Net: Firmware Attestation in IoT Swarms using Graph Neural Networks and Volatile Memory [arXiv24]](https://arxiv.org/pdf/2408.05680)
メモリに保存されたランタイム情報を活用し、悪意のあるファームウェアとその下流への影響を検出するスウォームアテステーション技術”Swarm-Net”

*[CRISP: Confidentiality, Rollback, and Integrity Storage Protection for Confidential Cloud-Native Computing [arXiv 24]](https://arxiv.org/pdf/2408.06822)
TEEのMonotonic Counterのために
TPMやeMMCのReplay Protected Memory Block (RPMB) 
を使う所が面白い。

*[Spill the TeA: An Empirical Study of Trusted Application Rollback Prevention on Android Smartphones [USENIX Sec 24]](https://www.usenix.org/system/files/usenixsecurity24-busch-tea.pdf)
AndroidスマホのTEE実装脆弱性調査。
CPUはQualcomm, Mediatek, Exynos 、
TEE OSとしてはQSTEE, BeanPod, Kinibi, TEEGRIS
を調査。

*[GlobalConfusion: TrustZone Trusted Application 0-Days by Design [USENIX Sec 24]](https://usenix.org/conference/usenixsecurity24/presentation/busch-globalconfusion)
TEEのアプリで使われるGlobalPlatform Internal Core APIの設計上脆弱性とその実装調査。
対象TEE OSは
BeanPod,
MiTEE,
QSEE,
Kinibi,
TEEGRIS

*[00SEVen – Re-enabling Virtual Machine Forensics: Introspecting Confidential VMs Using Privileged in-VM Agents [USENIX Sec 24]](https://www.usenix.org/conference/usenixsecurity24/presentation/schwarz)
AMD SEV-SNPのVM内権限ドメイン(VMPL:Virtual Machine Privilege Level)を活用し、VM内のフォレンジックを可能にする00SEVen

*[ACAI: Protecting Accelerator Execution with Arm Confidential Computing Architecture [USENIX Sec 24]](https://www.usenix.org/conference/usenixsecurity24/presentation/sridhara)
Arm CCA (Confidential Computing Architecture) ではGPUなどを安全に利用できないので設計を再検討したACAIの提案。
PCI SIGのTDISP(TEE Device Interface Security Protocol)に言及がない？

*[HECKLER: Breaking Confidential VMs with Malicious Interrupts [USENIX Sec 24]](https://www.usenix.org/conference/usenixsecurity24/presentation/schl%C3%BCter)
ハイパーバイザーが悪意のある非タイマー割り込みを挿入して CVM (AMD SEV or Intel TDX)の機密性と整合性を破る新しい攻撃である HECKLER。
github https://ahoi-attacks.github.io/heckler/

### 2024/08/10
*[Towards Practical Hardware Fingerprinting for Remote Attestation [IFIP ICT Systems Security and Privacy Protection (SEC 2024)]](https://link.springer.com/chapter/10.1007/978-3-031-65175-5_8)
Remote AttestationをハードウェアフィンガープリントとTPMの２通りで行う提案らしい。

*[An Experimental Evaluation of TEE technology Evolution: Benchmarking Transparent Approaches based on SGX, SEV, and TDX [arXiv 2024]](https://arxiv.org/pdf/2408.00443)
TDX、SEV、Gramine-SGX、およびOcclum-SGXの比較評価。

*[RISC-V SoC における Secure Boot 高速化及び Keystone Enclave における大規模データ授受手法の改善[早稲田,2024]](https://waseda.repo.nii.ac.jp/records/2001365)
ハッシュ計算並列化によるSecure Boot 高速化を提案
と
専用メモリによるKeystone での効率的でセキュアなデータ授受手法

*[sNPU: Trusted Execution Environments on Integrated NPUs [ISCA 24]](https://ieeexplore.ieee.org/abstract/document/10609716)
Neural Processing Units (NPUs)のためのTEE 設計である sNPUの提案。
FPGAで実装。TrustZone NPUと比較。

*[COMURICE: Closing Source Code Leakage in Cloud-Based Compiling via Enclave [IEEE Cyber Security and Cloud Computing (CSCloud24)]](https://ieeexplore.ieee.org/abstract/document/10605138)
TEEを使用してコンパイル中のコードやデータ盗難をブロックするCOMURICEの提案。nativeLLVM、SCONELLVM、GrapheneLLVM と性能比較

*[TVRAVNF: an efficient low-cost TEE-based virtual remote attestation scheme for virtual network functions [Cybersecurity24]](https://link.springer.com/article/10.1186/s42400-024-00235-7)
VNF(Virtual Network Functions)用の効率的で低コストの TEE ベースの仮想リモート認証スキームである TVRAVNF の提案

*[Efficient and Privacy-Preserving Collective Remote Attestation for NFV [ePrint 24]](https://eprint.iacr.org/2024/1232.pdf)
仮想化されたネットワークコンポーネント（VNF(Virtual Network Functions)やハイパーバイザー）を検証するCollective Remote Attestation（cRA）

*[Sharing is leaking: blocking transient-execution attacks with core-gapped confidential VMs [2024]](https://ab.id.au/papers/coregapvm-asplos24.pdf)
Sepctre脆弱性を回避するコアギャップ型コンフィデンシャルVM (core-gapped confidential VM)の提案。
実装はArm CCA

*[Demystifying AMD SEV Performance Penalty for NFV Deployment [arXiv2024]](https://arxiv.org/pdf/2408.02212)
SEV-SNPでネイティブなネットワーク機能（NF）実装を実行する際の実用性とパフォーマンスへの影響を調査

*[Elevating Security in Migration: An Enhanced Trusted Execution Environment-Based Generic Virtual Remote Attestation Scheme [Information2024]](https://www.mdpi.com/2078-2489/15/8/470)
異種マルチクラウド環境で信頼チェーンの確立の課題に対処するために仮想ルート オブ トラスト (VRoT) を確立する

*[HARDENING AND ADAPTING TRUSTED EXECUTION ENVIRONMENTS FOR EMERGING PLATFORMS [Georgia Institute of Technology 2024]](https://gts3.org/assets/papers/2024/sang:thesis.pdf)
TEEでサイドチャネル攻撃から最適に防御するためフレームワークPRIDWENの提案。
Arm CCAメモリ分離機構を活用したPORTALでアクセス制御

*[A Hardware Implementation of DICE on a RISC-V Processor [IEEE  International Conference on Circuit, Systems and Communication (ICCSC24)]](https://ieeexplore.ieee.org/abstract/document/10616834)
RISC-VでのDevice Identifier Composition Engine (DICE)実装に興味あり。

### 2024/08/03
*[Light Armor: A Lightweight Trusted Operating System Isolation Approach for Mobile Systems [IFIP ICT Systems Security and Privacy Protection2024]](https://www.springerprofessional.de/lightarmor-a-lightweight-trusted-operating-system-isolation-appr/27395182)
TEE のTrusted OS (TOS) にも多くの脆弱性がある。LightArmorはTOS からメモリ管理特権を奪い、特権操作を実行するTOSの能力を制限する保護メカニズムを提供

*[Towerds Practical Hardware Fingerprinting for Remote Attestation [IFIP ICT Systems Security and Privacy Protection2024]](https://www.springerprofessional.de/en/towards-practical-hardware-fingerprinting-for-remote-attestation/27395234)
組み込みシステムにおけるTPMベースのリモートアテステーションにハードウェアフィンガープリントを加える話。

*[Rusty Linux: Advances in Rust for Linux Kernel Development [arXiv 24]](https://arxiv.org/pdf/2407.18431)
Linuxで使われているRustの状況解析論文

*[Interoperable node integrity verification for confidential machines based on AMD SEV-SNP [JOURNAL OF INTERNET SERVICES AND APPLICATIONS 2023]](https://journals-sol.sbc.org.br/index.php/jisa/article/view/3905)
Confidential Computingのリモートアテステーションにオープンソース標準であるCloud Native FoundationのSecure Production Identity Framework for Everyone（SPIFFE）を使う話。興味深い。

*[Blockchain Query Framework Based on Trusted Execution Environment [ACM CNIOT '24]](https://dl.acm.org/doi/abs/10.1145/3670105.3670135)
ブロックチェーンアプリケーション中にデータプライバシーが漏洩するという課題に直面があるため、TEE based Blockchain Query Framework (TEEBQF)の提案。

*[duet: Combining a Trustworthy Controller with a Confidential Computing Environment [SysTex 2024]](https://iakkus.github.io/papers/2024-systex-akkus-duet.pdf)
VM型TEE(Intel TDX, AMD SEV)とプロセス型TEE(IntelのSGX)を組み合わせたTrustworthy Controller。
この組み合わせは面白そう。

*[PraaS: Verifiable Proofs of Property as-a-Service with Intel SGX [SysTex 24]](https://iakkus.github.io/papers/2024-systex-akkus-praas.pdf)
SGXを使ってデータセットの所有者が機密データセットを公開することなく、そのデータセットが特定のプロパティを満たすことを検証可能にする。

*[RISC-V Virtualization: Exploring Virtualization in an Open Instruction Set Architecture [CNIOT '24]](https://dl.acm.org/doi/pdf/10.1145/3670105.3670188)
RISC-V 仮想化テクノロジについて検討し、その概念、課題、および将来の展望を調査

### 2024/07/27
*[SecScale: A Scalable and Secure Trusted Execution Environment for Servers [arXiv 24]](https://arxiv.org/pdf/2407.13572)
Intel SGXの欠点であった小さいメモリを拡張する提案。ハードウェアも改良するためエミュレータで評価。

*[TEEm: Supporting Large Memory for Trusted Applications in ARM TrustZone [IEEE Access 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10604871)
Arm TrustZoneは小容量メモリしか提供しない。
TAがTEEからより多くの信頼できるメモリを要求できるパラメータベースのメモリ割り当てメカニズムであるTEEmをOP-TEEで実装

*[Honest Computing: Achieving demonstrable data lineage and provenance for driving data and process-sensitive policies [arXiv 24]](https://arxiv.org/pdf/2407.14390)
Honest Computing（正直コンピューティング）のタイトルに惹かれた。実装は無いが、データの系統と由来を示す参照フレームワークが気になる

*[InvesTEE: A TEE-supported Framework for Lawful Remote Forensic Investigations [ACM Digit. Threat. Res. Pract. 24]](https://dl.acm.org/doi/pdf/10.1145/3680294)
TEEベースのリモートフォレンジック。
捜査行動を実行するために法執行機関が設計したフォレンジックと裁判所の令状によるフォレンジック

*[PACCOR4ESP: Embedded Device Security Attestation using Platform Attribute Certificates [arXiv24]](https://arxiv.org/pdf/2407.14286)
マイクロコントローラESP32向けにNSAサイバーセキュリティ局のプラットフォーム属性証明書作成ツール(PACCOR:Platform Attribute Certificate Creator)の拡張を提案
https://github.com/nsacyber/paccor

*[AGORA: Open More and Trust Less in Binary Verification Service [arXiv24]](https://arxiv.org/pdf/2407.15062)
オープンで信頼性のあるバイナリ検証サービスのAGORA

*[Secure Boot Design for a RISC-V Based SoC and Implementation on an FPGA [IEEE  Signal Processing and Communications Applications Conference (SIU24)]](https://ieeexplore.ieee.org/abstract/document/10600837/)
RISC-VにTPM 2.0モジュールを使用してセキュアブートプロセスを実装するらしい。

*[ASTER: Fixing the Android TEE Ecosystem with Arm CCA [arXiv 24]](https://arxiv.org/pdf/2407.16694)
Arm CCAはサーバ系と思っていたど、モバイル系のAndroid携帯でも活用することを考えているらしい。

*[CrudiTEE: A Stick-and-Carrot Approach to Building Trustworthy Cryptocurrency Wallets with TEEs [Advances in Financial Technologies (AFT24)]](https://arxiv.org/pdf/2407.16473)
TEEベースの暗号通貨ウォレットはサイドチャネルが心配。ペナルティ(stick)と報酬(carrot)を考慮して署名鍵漏洩抑止

*[Comparative Analysis and Implementation of Jump Address Masking for Preventing TEE Bypassing Fault Attacks [ARES '24]](https://dl.acm.org/doi/abs/10.1145/3664476.3664477)
RISC-VのTEE (Keystone)バイパス攻撃対策であるJump Address Masking(JAM)を既存のメモリ暗号化、ランダム遅延、命令重複などと比較。三菱電機の梨本さん。

*[An Implementation of Private Function Evaluation Using FHE and TEE for Smart Computing Systems [IEEE Smart Computing (SMARTCOMP24)]](https://www.computer.org/csdl/proceedings-article/smartcomp/2024/499400a231/1YQ8pfo3F6w)
完全準同型暗号化 (FHE) と信頼できる実行環境 (TEE) を備えたプライベート関数評価システム。早稲田の山名研。

*[Enhancing paillier to fully homomorphic encryption with semi-honest TEE [Peer-to-Peer Networking and Applications 2024]](https://link.springer.com/article/10.1007/s12083-024-01752-5)
TEE を使用して加法 Paillier HE を拡張して乗算演算をサポート。TEE を半正直(semi-honest)と仮定するが面白い。

*[Provably Secure Communication Protocols for Remote Attestation [ARES '24]](https://dl.acm.org/doi/abs/10.1145/3664476.3664485)
この研究では関係するエージェントの信頼性に焦点を当ててリモート認証に必要なセキュリティ特性の詳細な分析。
これは面白そう。

*[Extending the Authentication Hierarchy with One-Way Agreement [IEEE Computer Security Foundations Symposium (CSF23)]](https://ieeexplore.ieee.org/document/10221910)
上記の著者の論文。一方向認証を持つプロトコルの解析。Remote Attestationに適用しているのに興味がある。
Gavin LoweのAuthentication Hierarchyがベース。

*[DDS Security+: Enhancing the Data Distribution Service With TPM-based Remote Attestation [ARES 24]](https://dl.acm.org/doi/abs/10.1145/3664476.3670442)
データ配信サービス (DDS)を強化するためにTPMベースのリモートアテステーションを加える研究。
Tamarin定理証明器を使用してリモート認証プロトコルを正式に検証

*[The State of Boot Integrity on Linux - a Brief Review [ARES 24]](https://dl.acm.org/doi/abs/10.1145/3664476.3670910)
TPM サポート ソフトウェアの最新のレビュー論文。
セキュア ブート、整合性評価の測定チェーン、リモート認証の課題をサポートするソフトウェア エコシステムに焦点。
この著者はSecuring the Linux Boot Process From Start to Finish[Information Systems Security and Privacy (ICISSP 2021)]やA Brief Reflection on Trusted Platform Module Support [Information Systems Security and Privacy (ICISSP 2024),]などもあり。

### 2024/07/20
*[Ensuring End-to-End IoT Data Security and Privacy Through Cloud-Enhanced Confidential Computing [ Data and Applications Security and Privacy XXXVIII 2024]](https://link.springer.com/chapter/10.1007/978-3-031-65172-4_5)
TEEメモリアクセスパターンで機密情報を推測する攻撃に対してdata oblivious executionを行うSecIOTT

*[Mon CHÈRI ♡ Adapting Capability Hardware Enhanced RISC with Conditional Capabilities [arXiv 24]](https://arxiv.org/pdf/2407.08663)
CHERI設計は初期化されていない変数による未定義の動作を処理ないため、CHERIのケーパビリティモデルを「条件付きケーパビリティ」を含むように拡張

*[Oblivious Demand Paging with Ring ORAM in RISC-V Trusted Execution Environments [IEEE Computer Supported Cooperative Work in Design (CSCWD)]](https://ieeexplore.ieee.org/abstract/document/10580198)
ページ アクセスパターンから漏洩する危険性を防ぐoblivious demand pagingをRISC-V Keystoneに入れる話。

*[μBPF: Using eBPF for Microcontroller Compartmentalization [eBPF 24]](https://www.imperial.ac.uk/media/imperial-college/faculty-of-engineering/computing/public/2324-ug-projects/Kubica,-Szymon-Using-eBPF-for-Microcontroller-Compartmentalization.pdf)
Arm Cortex-M用組込みOSのRIOTにBPFを入れてコンパートメント化できる。
eBPF github
https://github.com/SzymonKubica/micro-bpf

*[On the Design and Security of Collective Remote Attestation Protocols [arXiv24]](https://arxiv.org/pdf/2407.09203)
40のCollective remote attestation (CRA)を評価したフレームワークCATTの紹介。
コレクティブリモートアテステーションの比較が面白い。

*[TensorTEE: Unifying Heterogeneous TEE Granularity for Efficient Secure Collaborative Tensor Computing [arXiv24]](https://arxiv.org/pdf/2407.08903)
NPU(Neural network Processing Unit)とCPUを用いた異種協調計算の安全のためにTEEを使うTensorTEE。
 CPU SGX + NPU MGX らしい。

*[TME-Box: Scalable In-Process Isolation through Intel TME-MK Memory Encryption [arXiv 24]](https://arxiv.org/pdf/2407.10740)
Intelのtotal memory encryption multi-key (TME-MK)を使ったプロセス内隔離実行。TME-Boxの設計は最大32Kの同時サンドボックスを効率的に分離する。
隔離実行にも色々ある

*[eSilo: Making Silo Secure with SGX [International Journal of Networking and Computing 2024]](https://cir.nii.ac.jp/crid/1390300755743608064)
データベースにSGX Enclaveを適用し、且つSilo トランザクション処理システムを可能にするeSilo。
慶応の川島先生

*[LSKV: A Confidential Distributed Datastore to Protect Critical Data in the Cloud [arXiv 24]](https://arxiv.org/pdf/2407.12623)
TEEを使ったデータストレージシステム。
Ledger-backed Secure Key-Value datastore（LSKV）
github
https://github.com/microsoft/LSKV


### 2024/07/13
*[SEDCPT: A secure and efficient Dynamic Searchable Encryption scheme with cluster padding assisted by TEE, [Journal of Systems Architecture, 2024]](https://www.sciencedirect.com/science/article/abs/pii/S1383762124001589)
動的検索可能対称暗号化 (DSSE)の前方および後方プライバシー セキュリティを確保するためにTEE(SGX)を活用する

*[Integrating a RISC-V Secure Firmware into RIOT [ハンブルク応用科学大学のレポート2024]](https://inet.haw-hamburg.de/teaching/ss-2024/project-class/pr2_lars_pfau.pdf)
組込みOSであるRIOTにRISC-V Secure Firmwareを統合する。
RIOT githubのPULL Request

*[Co-designing Trusted Execution Environment and Model Encryption for Secure High-Performance DNN Inference on FPGAs [IEEE International Symposium on Circuits and Systems (ISCAS24)]](https://ieeexplore.ieee.org/abstract/document/10558579)
AI処理ユニット(APU)をTEEで実行するため暗号処理改善。電通大の山本先生

*[Trusted Execution Environment With Rollback Protection for Smart Contract-Based IoT Data Trading [IEEE Internet of Things Journal 24]](https://ieeexplore.ieee.org/abstract/document/10584087)
SGX にはスマートコントラクトのチェックサムメカニズムがないためロールバック攻撃の脆弱性に対する防御技術。

*[Cabin: Confining Untrusted Programs within Confidential VMs [EasyChair 24]](https://easychair.org/publications/preprint/MDGr)
Confidential VMのOSが信頼できないため、AMD SEV-SNP テクノロジを利用したゲスト VM 内の分離された実行フレームワークである Cabin を提案。
これは面白そう。

*[SRAS: Self-governed Remote Attestation Scheme for Multi-party Collaboration [arXiv 24]](https://arxiv.org/pdf/2407.03745)
SRASでは信頼する第三者エンクレーブを設計し、他の参加者の信頼する第三者に代わってローカルで検証を行うことができる。

*[Multi-user privacy-preserving image search in distributed cloud computing [Computers and Electrical Engineering 2024]](https://www.sciencedirect.com/science/article/abs/pii/S0045790624003628)
Intel SGXを使って分散クラウド コンピューティング環境でのマルチユーザー プライバシー保護画像検索スキームを提案

*[VeriSMo: A Verified Security Module for Confidential VMs [OSDI24]](https://www.usenix.org/conference/osdi24/presentation/zhou)
機密 VM (AMD SEV-SNP、Intel TDX、Arm CCA) を導入にはハイパーバイザーへの信頼を確保するAMD Secure VMService Module (SVSM) が必要であるため、Rust実装のVERISMOを提案

*[CPC: Flexible, Secure, and Efficient CVM Maintenance with Confidential Procedure Calls [USENIX ATC 24]](https://www.usenix.org/conference/atc24/presentation/chen-jiahao)
機密VMでマイグレーションを行うため、ゲスト内から CVMメンテナンス モジュールを安全に実行する機密プロシージャコール (CPC)の提案。
上海交通大学のHaibo Chen研究室

### 2024/07/06
*[Trusted Execution Environments [Springer 2024]Authors: Carlton Shepherd , Konstantinos Markantonakis](https://link.springer.com/book/10.1007/978-3-031-55561-9)
SpringerからTEEの本が出ている。
オンラインで購入した。
TPMやらSmartCardなどの記載もあり良さそう。

*[When Samsung meets MediaTek: the story of a small bug chain [Symposium sur la sécurité des technologies de l'information et des communications(SSTIC2024)]](https://www.sstic.org/media/SSTIC2024/SSTIC-actes/when_vendor1_meets_vendor2_the_story_of_a_small_bu/SSTIC2024-Article-when_vendor1_meets_vendor2_the_story_of_a_small_bug_chain-rossi-bellom_neveu.pdf)
フランスの会議？だが論文は英語。Leaking secret keysのAndroid Keystore and Hardware-backed Keysが気になる。

*[POSTER: On the Feasibility of Inferring SGX Execution through PMU [AsiaCCS24]](https://dl.acm.org/doi/pdf/10.1145/3634737.3659434)
Performance Monitoring Unit (PMU) を使ったSGX攻撃に対してIntelはAnti Side-Channel Interface (ASCI)を導入したがその効果は未知数なので評価した。
Side-Channel Interface (ASCI) disables the PMU when an SGX enclave is runningへー。SGXが有効になるとパフォーマンスモニタが使えなくなるのか。

*[PowSpectre: Powering Up Speculation Attacks with TSX-based Replay [AsiaCCS24]](https://dl.acm.org/doi/abs/10.1145/3634737.3661139)
トランザクションメモリ (Intel TSX) とRAPLを使ったSGXに対するリプレイ攻撃。
TSX ベースのリプレイ フレームワークである TMPlayerを作成してPowSpectreを検証。

*[Support Remote Attestation for Decentralized Robot Operating System using Trusted Execution Environment [IEEE International Conference on Blockchain and Cryptocurrency (ICBC24)]](https://www.researchgate.net/profile/Qian-Wang-242/publication/381144090_Support_Remote_Attestation_for_Decentralized_Robot_Operation_System_ROS_using_Trusted_Execution_Environment/links/6672f3141dec0c3c6f91d5f9/Support-Remote-Attestation-for-Decentralized-Robot-Operation-System-ROS-using-Trusted-Execution-Environment.pdf)
Robot Operating System (ROS2)をSCONEに入れてSGXで守る話。

*[MultiTEE: Distributing Trusted Execution Environments [AsiaCC24]](https://dl.acm.org/doi/abs/10.1145/3634737.3637675)
異種デバイスクラスター用の分散 TEE アーキテクチャであるMultiTEEを提案。
欧州デジタル ID (EUDI) ウォレットを部分的に実装。
TrustZone用teaclaveを使って実装
https://github.com/apache/incubator-teaclave-trustzone-sdk

*[TeeFilter: High-Assurance Network Filtering Engine for High-End IoT and Edge Devices based on TEEs [AsiaCCS24]](https://dl.acm.org/doi/abs/10.1145/3634737.3637643)
Arm TrustZoneを使ったネットワーク フィルタリング エンジンである TeeFilter
https://github.com/TeeFilter/TeeFilter

*[Delegating FIDO Credentials Using Single-use ECDSA Signatures [AsiaCCS24]](https://dl.acm.org/doi/abs/10.1145/3634737.3657004)
使い捨ての委任可能な署名は安全なハードウェアを想定しているが、これにArm TrustZoneとStrongbox(Secure Element)で対応してFIDO Credentialを委任する

*[Standards-based Remote Attestation for Internet-of-Things Swarms [IEEE International Conference on Robotics and Automation (ICRA), Breaking Swarm Stereotypes workshop 2024]](https://inria.hal.science/hal-04630429/document)
EPHEMERAL DIFFIE-HELLMAN OVER COSE (EDHOC)プロトコルとRATSのSwam Attestation

*[DeepTrust^RT: Confidential Deep Neural Inference Meets Real-Time! [Euromicro Conference on Real-Time Systems (ECRTS 2024)]](https://drops.dagstuhl.de/storage/00lipics/lipics-vol298-ecrts2024/LIPIcs.ECRTS.2024.13/LIPIcs.ECRTS.2024.13.pdf)
リアルタイム機械学習TEE。
Raspberry Pi (OP-TEE)でDNNワークロード(AlexNet-squeezed,Tiny Darknet,YOLOv3-tiny)をDeepTrustRTでテスト

### 2024/06/29
*[Morpheus: An efficient timing-based attestation framework for safeguarding hypervisor integrity with dynamic trust [Computers & Security 2024]](https://www.sciencedirect.com/science/article/abs/pii/S0167404824002712)
時間ベースアテステーションに興味があるが、論文詳細が分からない。

*[Supporting Trusted Virtual Machines with Hardware-Based Secure Remote Memory [ACM International Symposium on Memory Management(ISMM ’24)]](https://dl.acm.org/doi/pdf/10.1145/3652024.3665509)
VM型TEEのメモリをネットワーク分散化する話。アクセスパターンの秘匿(ORAM)あり。
KVM + FPGA Xilinx Alveo U50で評価

*[Enhancing Security in Cloud-Based VM Migration: A Trust-Centric Hybrid Optimization Approach [International Arab Journal of Information Technology, 2024]](https://iajit.org/upload/files/Enhancing-Security-in-Cloud-Based-VM-Migration-A-Trust-Centric-Hybrid-Optimization-Approach.pdf)
VMマイグレーションの比較が参考になる。
実際のクラウドの比較もあるとうれしい。

*[A Survey on Virtual Machine Migration: Challenges, Techniques, and Open Issues [IEEE Communications Surveys & Tutorials 2018]](https://ieeexplore.ieee.org/abstract/document/8260891)
ちょっと古いがVMマイグレーションのサーベイ。
同僚だった広渕さんの成果もあり。

*[CHERI: Hardware-Enabled C/C++ Memory Protection at Scale [Security & Privacy, 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10568212)
Arm Morello と Microsoft CHERIoT Coresの章が今日深い。

*[Elasticlave: An efficient memory model for enclaves [USENIX Sec 22]](https://www.usenix.org/system/files/sec22-yu-jason.pdf)
TEEのメモリモデルを空間分離モデル (Spatial Isolation Model)として定義。
複数のデータコピーと暗号化-復号の処理を低減する。
https://github.com/jasonyu1996/elasticlave

*[Memory Tagging using Cryptographic Integrity on Commodity x86 CPUs [IEEE EuroS&P 2024]](https://pure.tugraz.at/ws/portalfiles/portal/81070637/integritag_cr.pdf)
Intel Total Memory Encryption-Multi-Key (Intel TME-MK)を活用し、メモリタグ付け機能を提供するIntegriTag。
Armv8.5-A Memory Tagging Extensionでは4bitで16種類のタグしかないが、IntegriTagは最大15ビットのKeyIDをタグとして使用可能で最大32768種類。
https://github.com/IntelLabs/TME-MK-Fine-Grained-Encryption-Integrity

*[RISC-V Hypervisor extension formalization in Sail[RISC-V Summit Europe 2024]](https://kuleuven.limo.libis.be/discovery/search?query=any,contains,LIRIAS4161359&tab=LIRIAS&search_scope=lirias_profile&vid=32KUL_KUL:Lirias&offset=0)
RISC-Vの仮想化拡張の形式検証
github
https://github.com/defermelowie/riscv-hext-sail


### 2024/06/22
*[A Survey of Hardware Improvements to Secure Program Execution [ACM Computing Survey 2024]](https://dl.acm.org/doi/pdf/10.1145/3672392)
読まければ。
TEEばかりでなく
Intel TXT: Trusted Execution Technology
Intel MPX: Memory Protection Extensions
Intel MPK: Memory Protection Keys
Google Titan
がある。残念なことにMicrosoft Plutonがない。

*[Hardware Secure Module based Lightweight Conditional Privacy-Preserving Authentication for VANETs [IEEE Transactions on Information Forensics and Security 2024]](https://ieeexplore.ieee.org/abstract/document/10552796)
自動車アドホックネットワーク VANETでHSMベース＆プライバシー考慮した認証

*[An Industry Interview Study of Software Signing for Supply Chain Security [arXiv 2024]](https://arxiv.org/pdf/2406.08198)
サプライチェーンで必要となる署名のサーベイ。
TPMもDELLのサプライチェーンで使われていたと思うがその記述はない。

*[dTEE: A Declarative Approach to Secure IoT Applications Using TrustZone [ACM Information Processing in Sensor Networks (IPSN24)]](https://suntong30.github.io/assets/pdf/IPSN24_dTEE.pdf)
TEEのプログラミングを容易にする宣言的アプローチであるdTEE

*[Formally Verifying a Rollback-Prevention Protocol for TEEs [International Conference on Formal Techniques for Distributed Objects, Components, and Systems(FORTE 2024)]](https://link.springer.com/chapter/10.1007/978-3-031-62645-6_9)
形式検証ツールIvyを用いたTEEロールバック防止プロトコル検証。
ソースコード
https://github.com/wwl020/TIKS-Proof-in-Ivy

*[Building Your Own Trusted Execution Environments Using FPGA [AsiaCCS 2024]](https://tomal-kuet.github.io/armanuzzaman/downloads/byotee.pdf)
FPGAを使って動的にTEE環境を作成するBYOTee (Build Your Own Trusted Execution Environments)
Cora Z7-07S (Arm Cortex-A9内蔵. 140ドル)で評価

*[Architectural Security and Trust Foundation for RISC-V [IEEE 27th International Symposium on Real-Time Distributed Computing (ISORC24)]](https://ieeexplore.ieee.org/abstract/document/10551366)
TEE によって強制される参照セキュリティと信頼アーキテクチャを提案。
RISC-Vで評価。

*[TPM Resource Sharing for Embedded System Network Security [International Conference on Applied System Innovation (ICASI24)]](https://ieeexplore.ieee.org/abstract/document/10547999)
チップTPMとSoftware TPMを使い悪意のあるシステム変更を検出する IBM Attestation Client Server (IBMACS)
https://ibmswtpm.sourceforge.net/ibmacs.html

*[HETCOM: Heterogeneous Container Migration Based on TEE- or TPM-established Trust [ACM SaT-CPS '24]](https://dl.acm.org/doi/abs/10.1145/3643650.3658610)
TEEあるいはTPMで信頼を形成された環境に移動できるコンテナ

*[Unleashing OpenTitan's Potential: a Silicon-Ready Embedded Secure Element for Root of Trust and Cryptographic Offloading [arXiv24]](https://arxiv.org/pdf/2406.11558)
Hardware Root of TrustであるOpen Titanの詳細

*[enCloud: Aspect‐oriented trusted service migration on SGX‐enabled cloud VM [Software: Practice and Experience 2024]](https://onlinelibrary.wiley.com/doi/pdf/10.1002/spe.3357)
SGXを有効にしたVMでのマイグレーション。
実装詳細が理解できないけど、できれば素晴らしい。
ソースが欲しい。


#### 2024/06/15
*[Oblivious RAM in Scalable SGX [MS theiss, Vernia Tech 24]](https://vtechworks.lib.vt.edu/items/d616ec8a-78cf-4990-b64d-24a7d72cc89a/full)
SGX内のORAMは早稲田の清水先生のところでも行っていた。
こちらはよりメモリの大きいScalable SGX。

*[A keystone extension to defend against cache timing attacks [Computer Network Security and Software Engineering (CNSSE 2024)]](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13175/131751K/A-keystone-extension-to-defend-against-cache-timing-attacks/10.1117/12.3032012.short)
RISC-V Keystoneのキャッシュタイミング攻撃に耐性のある提案らしい。

*[Verifying Memory Confidentiality and Integrity of Intel TDX Trusted Execution Environments [HOST 24]](https://www.computer.org/csdl/proceedings-article/host/2024/10545349/1XysYqCOBws)
Intel TDXのメモリ機密性、完全性、リプレイ攻撃耐性が必要となるため、これらが機能していることの調査論文。

*[FitBit: Ensuring Robust and Secure Execution Through Runtime-Generated Stressmarks [HOST24]](https://ieeexplore.ieee.org/abstract/document/10545416)
電源に対する攻撃であるUnit-level Power Viruses (UPVs)により起こるサイレント データ破損 (SDC: Silent Data Corruption) を実行時に検出する FitBit の提案。

*[MCPKI-based certificate chain extension scheme for vTPM [CNSSE 2024]](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13175/131751I/MCPKI-based-certificate-chain-extension-scheme-for-vTPM/10.1117/12.3031946.short)
TPM Reemote AttestaionではPrivacy Certificates Authority (PCA) で負荷が大きいので、Multi-Certificate Public Key Infrastructure (MCPKI) に基づく vTPM 証明書チェーン拡張スキームの提案

*[TrustZoneTunnel: A Cross-World Pattern History Table-Based Microarchitectural Side-Channel Attack [HOST 24]](https://www.computer.org/csdl/proceedings-article/host/2024/10545376/1XysYhRwmyY)
TrustZone に対する最初のパターン履歴テーブル (PHT: Pattern History Table) を使ったのサイドチャネル攻撃である TrustZoneTunnel を提案

*[TeTPCM: building endogenous trusted computing on trusted execution environment [Computer Network Security and Software Engineering (CNSSE 2024)]](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13175/1317511/TeTPCM-building-endogenous-trusted-computing-on-trusted-execution-environment/10.1117/12.3031944.short)
中国CPUのPhytiumやLoongsonのTEE。
TeTPCM: TEE Based Endogenous Trusted Platform Control Module (TPCM)

*[Too Hot to Handle: Novel Thermal Side-Channel in Power Attack-Protected Intel Processors [HOST24]](https://ieeexplore.ieee.org/abstract/document/10545405)
Intel RAPL (Running Average Power Limit)を使った攻撃に対して電力読み取りのランダム化がマイクロコードで提供されているが不十分なことを示した論文

*[App Attestation Service: A Runtime Remote Attestation for User-mode Processes on Windows [CMU Ph.D Thesis 2024]](https://github.com/nandan-desai-extras/AppAttestationService-Windows)
Widowsプロセスのランタイムリモートアテステーション！ソースも公開されているがビルド方法がない。
著者に聞く
github 
https://github.com/nandan-desai-extras/AppAttestationService-Windows

*[Automated Detection of Cryptographic Inconsistencies in Android’s Keymaster Implementations [MobiSys 24]](https://dl.acm.org/doi/pdf/10.1145/3643832.3661893)
AKF(Android Keymaster Fuzzer)を作ってKeymaster実装であるTEE(TrustZone)APIの脆弱性調査。
Titan-Mチップの暗号化バグ（CVE-2019-9465）も検出。

*[CROSSCON: Interoperable IoT Security Stack for Embedded Connected Devices [Embedded World 24]](https://crosscon.eu/sites/crosscon/files/public/content-files/2024-04/ewC2024_13364_CROSSCON_Security_Stack_Tiago_Gomes.pdf)
EU Horizonの一つであるCROSSCONの紹介。
TEEやBao Hypervisorなどに惹かれる。

*[DM-TEE: Trusted Execution Environment for Disaggregated Memory [GLSVLSI '24]](https://dl.acm.org/doi/abs/10.1145/3649476.3658702)
DM-TEE は、従来の TEE をローカル メモリからリモート分散型メモリに拡張。
TEEにもDisaggregation Architectureがきた。

*[DyFORA: Dynamic Firmware Obfuscation and Remote Attestation using Hardware Signatures [GLSVLSI '24]](https://dl.acm.org/doi/abs/10.1145/3649476.3658715)
ファームウェアの不正使用を防止のために難読化とランタイムリモートアテステーションの提案。

*[Bootlevel Lightweight Secure Execution Environment [I2CT]](https://ieeexplore.ieee.org/abstract/document/10543460)

#### 2024/06/08
*[Collaborative, Segregated NIZK (CoSNIZK) and More Efficient Lattice-Based Direct Anonymous Attestation [ePrint 24]](https://eprint.iacr.org/2024/864.pdf)
協力型分離非対話型ゼロ知識(CoSNIZK)を定義して、TPMで使われているRemote Attestationに適用する論文。
これは注目。

*[PATAT: An Open Source Attestation Mechanism for Trusted Execution Environments on TrustZone devices [University of Twente Student Theses 2024]](https://[essay.utwente.nl/99199/1/Nijeboer_MA_EEMCS.pdf](https://essay.utwente.nl/99199/1/Nijeboer_MA_EEMCS.pdf))
OP-TEE上にRustで実装されたRemote Attestation。
githubありQEMU-Dockerで試せるらしい
https://github.com/NijeboerFrank/patat-protocol

*[The Price of Privacy: A Performance Study of Confidential Virtual Machines for Database Systems [Data Management on New Hardware (DaMon24)]](
https://dl.acm.org/doi/abs/10.1145/3662010.3663440)
コンフィデンシャルVMでは通常のVMよりメモリ、ディスク、ネットワークに負荷掛かることを示した論文

*[HClave: An isolated execution environment design for hypervisor runtime security [Computers & Security 24]](https://www.sciencedirect.com/science/article/abs/pii/S0167404824002256)
ハイパーバイザーのランタイムセキュリティを強化する分離実行環境手法の提案。
 VM の影響を VM ごとの HCave インスタンスに制限する。

*[SNPGuard: Remote Attestation of SEV-SNP VMs Using Open Source Tools [SysTex24]](https://arxiv.org/pdf/2406.01186)
AMD SEV-SNP(Secure Encrypted Virtualization - Secure
Nested Paging) のVMを対象にBoot Chainを検証するSNPGuardの提案。
github
https://github.com/SNPGuard/snp-guard

*[Object-oriented Unified Encrypted Memory Management for Heterogeneous Memory Architectures [ACM Management of Data 2024]](https://dl.acm.org/doi/abs/10.1145/3654958)
オブジェクト指向の異種メモリシステムにおけるデータセキュリティを確保するためUnified Encrypted Memory (UEM)提案

*[A Survey of Unikernel Security: Insights and Trends from a Quantitative Analysis [arXiv 24]](https://arxiv.org/pdf/2406.01872)
UnikernelがSoftware Guard Extensions (SGX) や Memory Protection Keys (MPK)を活用している話が面白い。

#### 2024/06/01
*[Combining Asynchronous Task Parallelism and Intel SGX for Secure Deep Learning [IEEE European Dependable Computing Conference (EDCC24)]](https://www.computer.org/csdl/proceedings-article/edcc/2024/606800a097/1X9zl7xHlkY)
タスクベースプログラミング モデル(OmpS https://pm.bsc.es/ompss )とSGXを組み合わせたSGX-OmpSsの提案

*[TICAL: Trusted and Integrity-protected Compilation of AppLications [IEEE European Dependable Computing Conference (EDCC24)]](https://www.computer.org/csdl/proceedings-article/edcc/2024/606800a025/1X9zm3A6fgQ)
TEEのアプリのビルド時の整合性と機密性の保護するCI/CD。監査ログで TEE を強化して説明責任。
面白そう by Christof Fetzer先生

*[GENESIS: A Generalizable, Efficient, and Secure Intra-kernel Privilege Separation [ACM SAC 24]](https://dl.acm.org/doi/pdf/10.1145/3605098.3635951)
仮想化を使わずにOuter KernelとInner Kernelに分けてカーネル分離の一般化を行うGENESIS。
ソース
https://github.com/KAIST-CysecLab/GENESIS

*[Do Not Trust Power Management: Challenges and Hints for Securing Future Trusted Execution Environments [arXiv24]](https://arxiv.org/pdf/2405.15537)
SGXなどでは電力消費に対する攻撃が提案されおり、そのサーベイを行って、RISC-V TEEでの対処提案。

*[DICEguard: enhancing DICE security for IoT devices with periodic memory forensics [The Journal of Supercomputing, 2024]](https://link.springer.com/article/10.1007/s11227-024-06194-7)
DICE ベースの認証はリモート攻撃に対して脆弱である。定期的なメモリフォレンジック (PMF) 手法を組み込んだことDICEguardの提案

#### 2024/05/25
*[TEE-Time: A Dynamic Cache Timing Analysis Tool for Trusted Execution Environments[2024 25th International Symposium on Quality Electronic Design (ISQED)]](https://ieeexplore.ieee.org/abstract/document/10528744/)
Arm TrustZoneのOP-TEE内の定数時間の RSA 実装で実際の脆弱性を検出する

*[Elevating Security with Arm CCA: Attestation and verification are integral to adopting confidential computing [ACM Queue, 2024]](https://dl.acm.org/doi/pdf/10.1145/3664291)
Arm CCAのクラウドのコンフィデンシャルコンピューティングのためのアテステーションの紹介

*[Confidential Computing or Cryptographic Computing?: Tradeoffs between cryptography and hardware enclaves [ACM Qeue 24]](https://dl.acm.org/doi/pdf/10.1145/3664295)
ACM Qeueの特集の一つ。
TEE/Confidential Computingと暗号計算MPCなどの比較

*[Confidential Container Groups: Implementing confidential computing on Azure container instances [ACM Qeue 24]](https://dl.acm.org/doi/pdf/10.1145/3664293)
ACM Qeueの特集の一つ。
コンフィデンシャルコンテナーの解説

*[Trusting the Cloud-Native Edge: Remotely Attested Kubernetes Workers [IEEE ICCCN 2024]](https://arxiv.org/abs/2405.10131)
Kubernetes ワーカー ノードをTPM(Trusted Platform Module)のMesured Boot ＋ Remote Attestationで守る

*[Verifying Hardware Security Modules With True Random Number Generators [MIT Master Thesis 2024]](https://pdos.csail.mit.edu/papers/zhao-meng.pdf)
真正乱数生成器付きHSMには興味があり。

*[Design and Deploy Microsoft Defender for IoT [Springer 2024]](https://link.springer.com/book/10.1007/979-8-8688-0239-3)
IoT用のMicrosoft Defenderは面白そう。

#### 2024/05/18
*[Standard-Based Remote Attestation: The Veraison Project  [ITASEC 2024]](https://iris.polito.it/handle/11583/2988310)
Armが支援するリモートアテステーションのVeraisonの解説

*[Universal Remote Attestation for Cloud and Edge Platforms [ARES23]](https://dl.acm.org/doi/10.1145/3600160.3600171)
リモートアテステーションの比較図がよい

*[SoK: A Comprehensive Analysis and Evaluation of Docker Container Attack and Defense Mechanisms [IEEE S&P 24]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a207/1WPcYzKr996)
Docker Containerの攻撃と防御のサーベイがよい。さすがIEEE S&P。
面白いのがPDFの最後にMeta-Reviewがついていたの事。

*[HSP-V: Hypervisor-less Static Partitioning for RISC-V COTS Platforms [IEEE ACCESS 24]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10528286)
ハイパーバイザーを使わすに仮想化を実現するStatic Partitioning。
Domainを分けてLinuxをFreeRTOSを実行する。
IBMのLPar(Logical Partitioning)を連想。
SANDRO PINTO先生

*[Network Applications of Trusted Execution Environments [2024]](https://www.net.in.tum.de/fileadmin/TUM/NET/NET-2024-04-1/NET-2024-04-1_12.pdf)
ネットワーキングに焦点を当てたTEE技術

*[Secure Intermittent Computing with ARM TrustZone on the Cortex-M [2024]](https://www.beetzsee.de/posts/papers/2024-systex-intermittent.pdf)
Arm Cortex-MのTurstZoneをチェックポイントに使う話。
ソースコード
https://github.com/ptrchv/STM32-IntermittentSecurity

*[Understanding Trust Relationships in Cloud-Based Confidential Computing [SysTex24]](https://www.beetzsee.de/posts/papers/2024-systex-cloud-tee.pdf)
URLからたぶんSysTex論文。
商用クラウドが提供するCVM(Confidential VM)について、TEEハードウェアとソフトウェアスタック全体の検証。

*[Counter-light Memory Encryption [ISCA 24]](https://people.cs.vt.edu/xunj/publications/heap_lab_isca2024_counterlight_preprint.pdf)
Intel SGXv1にカウンターモードメモリ暗号化があったが、SGXv2やAMD SEVでは大規模メモリをサポートするためにカウンターレスになった。
この論文では両者を取り入れる提案。


#### 2024/05/11
*[ESem: To Harden Process Synchronization for Servers [AsiaCCS2024]](https://fengweiz.github.io/paper/esem-asiaccs24.pdf)
SGXエンクレーブ内にすべてのセマフォをカプセル化Enclave-Semaphore service (ESem)の提案。
Switchless calls [SysTEX’18]がキーテクノロジーになっている。

*[Towards Trust Proof for Secure Confidential Virtual Machines [arXiv24]](https://arxiv.org/pdf/2405.01030)
AMD SEVのVM型TEEではvTPMベースのtrust proofがあるが、vTPMがRoot of Trustでない。
これを解決するTrusted Complete Chain for the CVM (T3CVM)の提案。

*[EL3XIR: Fuzzing COTS Secure Monitors [USENIX Sec 24]](https://www.usenix.org/conference/usenixsecurity24/presentation/lindenmeier)
TrustZoneのTEEソフトウェアスタックのバグを検出するために特権が一番高いEL3のSecure MonitorをFuzzするEL3XIR。
ソースはまだない
https://github.com/HexHive/EL3XIR

*[HYPERPILL: Fuzzing for Hypervisor-bugs by Leveraging the Hardware Virtualization Interface [USENIX Sec 24]](https://hexhive.epfl.ch/publications/files/24SEC3.pdf)
ハードウェア仮想化インターフェースを活用してハイパーバイザーのスナップショットを作成し、それをFuzzするHYPERPILL
https://github.com/HexHive/HyperPill

*[SeaK: Rethinking the Design of a Secure Allocator for OS Kernel [USENIX Sec 24]](https://www.usenix.org/system/files/sec24fall-prepub-1504-wang-zicheng.pdf)
ヒープベースの悪用がLinux カーネルに対する最も有力な攻撃なので安全なカーネル アロケータの設計を再考。
https://github.com/a8stract-lab/SeaK

*[SafeFetch: Practical Double-Fetch Protection with Kernel-Fetch Caching [USENIX Sec 24]](https://www.usenix.org/system/files/sec24fall-prepub-1439-duta.pdf)
Linuxカーネル内のシステムコール実行でサニタイズなしに同じユーザーデータを2回取得することから発生するDouble-fetchバグを防ぐSafeFetch

*[Flash controller-based secure execution environment for protecting code confidentiality [Journal of Systems Architecture 24]](https://www.sciencedirect.com/science/article/pii/S1383762124001097)
IoTデバイスではTEEが高価なので安価に作れるフラッシュコントローラーベースの安全な実行環境 (FCSEE) 。
Trans-Flash cardで実装。

*[A Logic of Sattestation [IEEE Computer Security Foundations Symposium(CSF’24)]](https://arxiv.org/pdf/2405.01809)
URLに公開鍵へのコミットメントを含むSelf-Authenticating Traditional Addresses (SATAs) 。
これちょっと興味深い。

*[SSI4IoT: Unlocking the Potential of IoT Tailored Self-Sovereign Identity [arXiv24]](https://arxiv.org/pdf/2405.02476)
人中心だった自己主権型アイデンティティ（SSI）をIoTに適用する話。
有効期間、相互運用性のレベル、使用範囲に関して、IoTコンテキストでのVC(Verifiable Credential)を提供する

*[SAFEHIVE: Secure Attestation Framework for Embedded and Heterogeneous IoT Devices in Variable Environments　[ACM Workshop on Secure and Trustworthy Cyber-Physical Systems(SaT-CPS'24)]](https://iris.polito.it/handle/11583/2988270)
IoTのAttestationフレームワーク。
Swarm Attestation (SA)が中心？

#### 2024/05/04
*[New Hash-based Enhanced Privacy ID Signature Scheme [ePrint 2024]](https://eprint.iacr.org/2024/651)ハッシュベースの耐量子EPID（Enhanced Privacy ID）が提案。EU研究プロジェクトHorizonの一つ
FutureTPM
[https://futuretpm-project.technikon.com](https://t.co/sQVk564A9T)
から始まって、現在の
REWRITE
[https://rewire-he.eu](https://t.co/dvhSek8iCH)
ENTRUST
[https://entrust-project.eu](https://t.co/zcyshTBFLO)
でサポート。きちんとした研究体制

*[Armored Core of PKI: Remove Signing Keys for CA via Physically Unclonable Function [arXiv24]](https://arxiv.org/pdf/2404.15582)
Figure 1: PKI/CA Vulnerabilities でPKI脆弱性の歴史を
insecure implementation
vulnerable configuration
 insufficient key protection
に分けた解説が参考になる

*[Survey of research on confidential computing [IET Communications 2024]](https://ietresearch.onlinelibrary.wiley.com/doi/pdfdirect/10.1049/cmu2.12759)
コンフィデンシャルコンピューティングのサーベイ論文。
Figure1で
First Stage (TPM), 
Second Stage (TEE), 
Third Stage (CC)
と分けているのが興味深い。

*[Protecting Confidential Virtual Machines from Hardware Performance Counter Side Channels [DNS 24]](https://tianweiz07.github.io/Papers/24-dsn.pdf)
HPC(Hardware Performance Counter)ベースのサイドチャネル攻撃を自動で解析するAegisの提案。
githubが無いの残念。

*[Serverless Confidential Containers: Challenges and Opportunities [SESAME ’24 Workshop on SErverless Systems, Applications and MEthodologies]](https://dl.acm.org/doi/pdf/10.1145/3642977.3652097)
サーバレスコンピューティングとコンフィデンシャルコンピューティングが合体？
ハードウェアのRoot of Trustは？

*[A Systematic Investigation of Hardware and Software　in Electric Vehicular Platform [ACM Southeast Conference 2024](https://dl.acm.org/doi/pdf/10.1145/3603287.3651203)
電気自動車内のコンピューティングの変遷。
やはりTeslaが参考になる。

*[Secure Generic Remote Workflow Execution with TEEs [WiDE '24]](https://dl.acm.org/doi/pdf/10.1145/3642978.3652834)
EuroSys併設のWorkshop on Workflows in Distributed Environments論文。
SGXベースでWorkflowを取得する提案

*[TeleVM: A Lightweight Virtual Machine for RISC-V Architecture [IEEE Computer Architecture Letters 2024]](https://ieeexplore.ieee.org/abstract/document/10510573)
RISC-VのVMは大変興味がある。

#### 2024/04/27
*[Cherifying Linux: A Practical View on using CHERI [EuroSec2024]](https://dl.acm.org/doi/pdf/10.1145/3642974.3652282)
RISC-VベースのCHERI capabilitiy上のLinuxの強化点。
Missing Pointer Provenance (MPP)
Raw Copy (RCP)
Intentional Overflow (IOF)
Heap Allocator (HAC)
Github
https://github.com/cheri-linux

*[TEEM: A CPU Emulator for Teaching Transient Execution Attacks [Sicherheit 2024]](https://dl.gi.de/server/api/core/bitstreams/fc1171e6-dfc2-4586-addf-92dd67fe93f7/content)
SpectreやMeltdown攻撃を教育するためのエミュレータ。
github https://github.com/teem-cpu/teem

*[System Call Interposition Without Compromise [DSN 2024]](https://gulmezmerve.github.io/files/2024-lazypoline.pdf)
hybrid interposition mechanism based on Syscall User Dispatch (SUD)
github https://github.com/lazypoline/lazypoline

*[Evaluation of the Trust Zone Model with the Information Flow Control [Advanced Information Networking and Applications (AINA) 2024]](https://link.springer.com/chapter/10.1007/978-3-031-57840-3_4)
TrustZone内のコントロールフロー解析には興味がある。

*[Trust Zone Model with the Mandatory Access Control Model  Advances in Internet, Data & Web Technologies  Conference paper 2024]](https://link.springer.com/chapter/10.1007/978-3-031-53555-0_49)
同じ著者によるTZMAC (Trust Zone with Mandatory Access Control)

*[SoK: A Comparison Study of Arm TrustZone and CCA [SEED 2024]](https://cse.sustech.edu.cn/faculty/~zhangfw/paper/sok-seed24.pdf)
Armv9-Aで導入された新しいTEEであるCCA: Confidential Computing Architecureと既存のTrustZoneとの比較。
CCAはVM型であるのに対してTruztZoneはプロセス型

*[Adding Arm RME/CCA Support in Confidential Containers[Open Source Summit NA 2024]](https://ossna2024.sched.com/event/1aBNq/adding-arm-rmecca-support-in-confidential-containers-kevin-zhao-linaro)
が発表されてYouTubeビデオも出ている。
https://www.youtube.com/watch?v=PhyG43yi8pY&ab_channel=TheLinuxFoundation

*[Extending the Remote Attestation capabilities of the Enarx framework [Master Thesis 2024]](https://webthesis.biblio.polito.it/secure/31077/1/tesi.pdf)
リモートアテステーションの修士論文として参考にしたい

*[Post-quantum algorithms support in Trusted Execution Environment[Master Thesis 2024]](https://webthesis.biblio.polito.it/secure/31076/1/tesi.pdf)
同じく修士論文。
RISC-VのKeystoneをTEEとして耐量子暗号のサポートについて

*[SIGY: Breaking Intel SGX Enclaves with Malicious Exceptions & Signal [arXiv24]](https://arxiv.org/pdf/2404.13998)
Intel SGXに対する攻撃。
ETH Z ̈urichのShweta Shinde先生の研究

*[sIOPMP: Scalable and Efficient I/O Protection for TEEs [ASPLOS24]](https://dl.acm.org/doi/pdf/10.1145/3620665.3640378)
TEEのIOPMPの論文。
上海交通大学Haibo Chen先生

*[Janus: A Trusted Execution Environment Approach for Attack Detection in Industrial Robot Controllers [IEEE Trans Emerging Topics in Computing 24]](https://www.computer.org/csdl/journal/ec/5555/01/10508318/1Wp1XXIaRws)
TEEのロボットコントローラ利用。
Arm Cortex-M TrustZoneがベース

#### 2024/04/20
*[V2FS: A Verifiable Virtual Filesystem for Multi-Chain Query Authentication [ICDE24]](https://xuc.me/file/paper/ICDE24.pdf)
SGXベースの分散型認証フレームワークDCert[Middleware22]を活用したverifiable virtual filesystemの提案。
Merkle-based Authenticated Data Structure (ADS)を使う。

*[FTC: A Universal Framework for Fault-Injection Attack Detection and Prevention [IEEE Trans VLSI 24]](https://www.computer.org/csdl/journal/si/5555/01/10496595/1W574OIuDq8)
オンチップ遅延ベースの故障時間コンバータ (FTC: fault-to-time converter) センサーを使用して、フォールトインジェクション攻撃を検出するソリューション

*[CROSSCON: Interoperable IoT Security Stack for Embedded Connected Devices [Embedded World EU 24]](https://repositorium.sdum.uminho.pt/bitstream/1822/90953/1/ewC2024_13364_CROSSCON_Security_Stack_Tiago_Gomes.pdf)
RISC-V BaoベースのハイパーバイザーCROSSCON。
https://github.com/bao-project/bao-hypervisor/blob/main/README.md
TEEはArmのTrustZoneでも対応している。

*[Securing Monolithic Kernels using Compartmentalization [arXiv24]](https://arxiv.org/pdf/2404.08716.pdf)
OSカーネルのコンパートメント(隔離)化に関するサーベイ的な論文。

*[Preventing Kernel Hacks with HAKCs [NDSS22]](https://www.ndss-symposium.org/ndss-paper/auto-draft-257/)
Hardware-Assisted Kernel Compartmentalization (HAKC)に惹かれる。
ARM Pointer Authentication (PAC)とMemory Tagging Extension(MTE)を活用
https://github.com/mit-ll/HAKC
関連MIT Ph.D Thesis
https://dspace.mit.edu/bitstream/handle/1721.1/139903/Giannaris-yiannig-meng-eecs-2021-thesis.pdf

*[APPLYING ELASTICSEARCH FOR REMOTE ATTESTATION DATA ANALYSIS IN DIGITAL FORENSICS [Master’s Thesis University of Oulu 2024]](https://oulurepo.oulu.fi/bitstream/handle/10024/48767/nbnfioulu-202404152736.pdf)
TPMベースのリモートアテステーションのデータ解析

*[Confidential Federated Computations [arXiv24]](https://arxiv.org/pdf/2404.10764.pdf)
Google Researhによる trusted execution environments (TEEs)を活用したfederated computations

#### 2024/04/13
*[WESEE: Using Malicious #VC Interrupts to Break AMD SEV-SNP [IEEE S&P 24]](https://arxiv.org/pdf/2404.03526.pdf)
 AMD SEV-SNPで導入された VC(VMM Communication Exception)を悪用してNGINXのためのkTLS鍵を取得できる。
github
https://ahoi-attacks.github.io/wesee/
CVE-2024-25742が予定。

*[Secure Computing: NGSCB's Journey and Windows Security Impact [IEEE AUTOCOM 24]](https://ieeexplore.ieee.org/abstract/document/10486163)
NGSCB (Next-Generation Secure Computing Base) が遭遇した懐疑と批判について。Windowsへの影響。


*[Heckler: Breaking Confidential VMs with Malicious Interrupts [arXiv24]](https://arxiv.org/html/2404.03387v1)
WESEE論文の著者(Shweta Shinde ETH Zurichグループ)で行ったAMD SEV-SNPおよびIntel TDXのVMに対する割込みによる攻撃。WESEEの更なる拡張みたい。
github
https://ahoi-attacks.github.io/heckler/

*[LightFAt: Mitigating Control-flow Explosion via Lightweight PMU-based Control-flow Attestation [HOST 24]](https://arxiv.org/pdf/2404.02608.pdf)
Performance Monitor Unit (PMU)をベースにしたコントロールフローアテステーション
PMUベースは面白いかも。

*[Formal Specification of Trusted Execution Environment APIs [Fundamental Approaches to Software Engineering (FASE24)]](https://link.springer.com/chapter/10.1007/978-3-031-57259-3_5)
ARM TrustZoneのMQT-TZのAPIを形式検証 https://github.com/mqttz/mqttz

*[vKernel: Enhancing Container Isolation via Private Code and Data [IEEE Trans. Compter 24]](https://www.computer.org/csdl/journal/tc/5555/01/10494778/1VYPVnYlVFS)
コンテナの隔離実行環境。
ホストカーネルに送信されたリクエストをインターセプトし、コンテナ固有のセキュリティ ルール、機能、データが実装される vKI にリダイレクト

*[FastSGX: A Message-Passing Based Runtime for SGX [International Conference on Advanced Information Networking and Applications (AINA 2024)]](https://link.springer.com/chapter/10.1007/978-3-031-57916-5_7)
セキュア モードに切り替えるのコストを解決するFastSGX。
類似
HotCalls [ISCA17]
Switchless Calls [SysTEX18]

*[Stream Processing with Adaptive Edge-Enhanced Confidential Computing [EdgeSys ’24]](https://security.csl.toronto.edu/wp-content/uploads/2024/04/yyan-edgesys2024-stream-cca.pdf)
分散エンジン(ストリームプロセッシング)のApache flinkをコンフィデンシャルコンピューティング(AMD SEV)に拡張する話。

#### 2024/04/06
*[GuaranTEE: Towards Attestable and Private ML with CCA [EuroMLSys24]](https://arxiv.org/pdf/2404.00190.pdf)
Arm CCAを使ったプライバシーと監査可能性を有する機械学習環境。
Arm CCAはまだCPUがないがArm’s Fixed Virtual Platforms (FVP) を使って評価。
ソース https://github.com/comet-cc/GuaranTEE

*[Side-Channel Attacks: A Short Tour [IEEE Security & Privacy, Vol22-2, 2024]](https://ieeexplore.ieee.org/abstract/document/10488833)
サイドチャネル攻撃についての良くまとまっている。
TEEに対するサイドチャネル攻撃についての記述もあり。私の古い論文の参照されています。

#### 2024/03/30
*[Trusted Computing Architectures for IoT Devices [Applied Reconfigurable Computing (ARC 2024)]](https://link.springer.com/chapter/10.1007/978-3-031-55673-9_17)
Trusted IoTって名称が使われている。
Coarse-Grained Reconfigurable Architectures (CGRAs)が気になる。

*[Enclave Management Models for Safe Execution of Software Components [International Conference on Information Systems Security and Privacy (ICISSP 2024)]](https://www.scitepress.org/Papers/2024/123226/123226.pdf)
SGX enclaveの管理方法として(i) enclave sharingと (ii) enclave poolの提案。

*[Testing Resource Isolation for System-on-Chip Architectures [Models for Formal Analysis of Real Systems (MARS 2024)](https://arxiv.org/pdf/2403.18720.pdf)
ハードウェア設計言語・技術の標準化団体米Accellera Systems InisiativeのPSS (Portable Test and Stimulus)を活用して隔離を確認

*[Serverless Confidential Containers: Challenges and Opportunities [Workshop on SErverless Systems, Applications and MEthodologies (SESAME '24)]](https://dl.acm.org/doi/abs/10.1145/3642977.3652097)
Kubernetesをベースにするサーバーレス環境”Knative”にConfidential Containers (CoCo)を適用する話。 

*[How many FIDO protocols are needed? Analysing the technology, security and compliance [ACM Computing Surveys, 2024]](https://dl.acm.org/doi/pdf/10.1145/3654661)
FIDOプロトコルに関するサーベイ論文。50 Pages.

*[Ensuring State Continuity for Confidential Computing: A Blockchain-based Approach [IEEE Transactions on Dependable and Secure Computing 2024]](https://www.computer.org/csdl/journal/tq/5555/01/10480251/1VCTTn3moIo)
クラウド上のSGX Enclaveの状態を確認するBlockChain技術のNarrator-Pro

#### 2024/03/23
*[GhostRace: Exploiting and Mitigating Speculative Race Conditions [USENIX Sec24]](https://download.vusec.net/papers/ghostrace_sec24.pdf)
GhostRaceは投機実行とレースコンディションを組み合わせた攻撃。
SGXでもGhostRace的な攻撃の可能性が指摘されている。

*[Implementation of a PMP unit in a RISC-V commercial core [バルセロナ自治大学 2024]](https://ddd.uab.cat/pub/tfg/2023/tfg_2485861/FerranRubert_1461144_TFG_Final2.pdf)
RISC-Vのメモリ分離機能であるPMPが商用CPUでどのように実装されているかの論文。

*[AAAIのチュートリアルスライド OpenFHE Fully Homomorphic Encryption for Privacy-Preserving Machine Learning using the OpenFHE Library[AAAI2024]](https://openfheorg.github.io/aaai-2024-lab-materials/AAAI_Tutorial.pdf)
ソース
https://github.com/openfheorg/openfhe-python 
Docker
https://hub.docker.com/r/openfheorg/openfhe-docker

*[Searchable Encryption from Secure Enclaves](https://cs.uwaterloo.ca/~ssasy/sese.pdf)
検索可能暗号をIntel SGXから行う論文。

*[Prime+Reset: Introducing A Novel Cross-World Covert-Channel Through Comprehensive Security Analysis on ARM TrustZone [DATE 2024]](https://www.comp.nus.edu.sg/~tcarlson/pdfs/chen2024piancctcsaoat.pdf)
TEEとREE間のコバートチャネルとなる攻撃。
performance monitoring unit (PMU)を使う
github https://github.com/yunchen-juuuump/prime-reset

*[Advancing Trustworthiness in System-in-Package: A Novel Root-of-Trust Hardware Security Module for Heterogeneous Integration [IEEE Access2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10466542)
centralized chiplet hardware security module (CHSM)を使ったRoot of Trust

*[SoK: Understanding Designs Choices and Pitfalls of Trusted Execution Environments [AsiaCCS2024]](https://people.csail.mit.edu/mengyuanli/files/asiaccs_sok.pdf)
TEEのデザインチョイスの論文。
CPUごとのTEE実装比較の表が有益。

*[Benchmarking Analytical Query Processing in Intel SGXv2[PVLDB2024]](https://arxiv.org/pdf/2403.11874.pdf)Intel SGXv2の性能評価論文

*[FPGA implementation of confidential computing enclave [Aalto University Master 2024]](https://aaltodoc.aalto.fi/server/api/core/bitstreams/9960a157-e5fa-4bc9-8028-fddc687f5dfc/content)
EnclaveのFPGA実装については興味あり。

*[Towards Verifiable FHE in Practice: Proving Correct Execution of TFHE's Bootstrapping using plonky2 [ePrint 2024]](https://eprint.iacr.org/2024/451.pdf)
証明可能完全準同型暗号？
ここまで追い切れていない。

#### 2024/03/16
*[From Interaction to Independence: zkSNARKs for Transparent and Non-Interactive Remote Attestation [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-815-paper.pdf)
現在のRemote Attestationは事前共有鍵や機密情報を仮定して詳細が公開されず「透明性」に欠けるため、非対話型ゼロ知識証明を使ったzRAの提案。
公開かつ監査可能な方法で検証。ブロックチェーンでDoS攻撃に対する耐性を実現しアーカイブプラットフォームとしても機能。

*[LDR: Secure and Efficient Linux Driver Runtime for Embedded TEE Systems [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-9-paper.pdf)
Arm TrustZoneのOP-TEEはSecure World側のデバイスアクセスにドライバが必要だが、バグを混入する。
ARM domain access control (DAC)を使ってLinux側のドライバを動的に活用する。ソースコード。https://github.com/SparkYHY/Linux-Driver-Runtime

*[From Hardware Fingerprint to Access Token: Enhancing the Authentication on IoT Devices [NDSS24]](https://ndss-symposium.org/wp-content/uploads/2024-1231-paper.pdf)
既存のHardware Fingerprintベースの認証は漏れた場合の代償が大きい。MCUベースのIoTデバイスで安全なHardware Fingerprint FrameworkであるMCU-Tokenの提案。

*[SENSE: Enhancing Microarchitectural Awareness for TEEs via Subscription-Based Notification[NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-176-paper.pdf)
TEEへのサイドチャネル攻撃を防ぐためにマイクロアーキテクチャ情報をユーザースペースに公開して防御する提案。Gem5でエミュレート。ソースコード
https://github.com/sslab-gatech/Sense

*[CAGE: Complementing Arm CCA with GPU Extensions [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-763-paper.pdf)
Arm CCAでGPUを活用する手法提案。
CAGEはArm CCAのメモリ分離メカニズムであるGranule Protection Check (GPC)を利用してデータの機密性と完全性を保証。
ソース https://github.com/Compass-All/NDSS24-CAGE

*[Intellectual Property Exposure: Subverting and Securing Intellectual Property Encapsulation in Texas Instruments Microcontrollers [USENIX Sec 24]](https://mici.hu/papers/bognar24exposure.pdf)
Texas Instruments MSP430の知的財産カプセル化 (IPE) 技術の詳細なセキュリティ評価。
TEEとの類似点評価。

*[Bridge the Future: High-Performance Networks in Confidential VMs without Trusted I/O devices [arXiv 24]](https://arxiv.org/pdf/2403.03360.pdf)
AMD SEV-SNPが提供するConfidential VMで高性能なネットワークを提供するソフトウェアソリューションFOLIOの提案。

*[SoK: Understanding Design Choices and Pitfalls of Trusted Execution Environments [AsiaCCS24]](https://people.csail.mit.edu/mengyuanli/files/asiaccs_sok.pdf)
サーバーサイドTEEの設計選択に関する構造化された分析を行うTEE Runtime Architectural Framework（TRAF）

*[Demonstrating Post-Quantum Remote Attestation for RISC-V Devices [Design, Automation & Test in Europe (DATE24)]](https://pure.uva.nl/ws/files/162827790/338_pdf_upload.pdf)

*[On Practicality of Using ARM TrustZone Trusted Execution Environment for Securing Programmable Logic Controllers [AsiaCCS24]](https://arxiv.org/pdf/2403.05448.pdf)
制御システムで使われるPLCのセキュリティ強化のためのARM TrustZone TEE技術の適用を調査。
https://github.com/smartgridadsc/tee-plc/

*[ProveriT: A Parameterized, Composable, and Verified Model of TEE Protection Profile [IEEE Trans Dependable and Secure Computing 24]](https://ieeexplore.ieee.org/abstract/document/10465667)
GlobalPlatform(GP)はTEEのセキュリティ標準であるプロテクションプロファイル(PP)の正式に検証されたモデルであるProveriT。
https://lvpgroup.github.io/research/ProveriT/

*[TPMScan: A wide-scale study of security-relevant properties of TPM 2.0 chips [TCHES 24]](https://tches.iacr.org/index.php/TCHES/article/view/11444)
78の異なるTPMから、メタデータ、RSAおよびECC暗号キー、およびパフォーマンス特性を収集し、TPMの実装を体系的に分析

*[One for All and All for One: GNN-based Control-Flow Attestation for Embedded Devices [arXiv24]](https://arxiv.org/pdf/2403.07465v1.pdf)
既存のControl-Flow Attestation (CFA)はリソースが大きいが、教師なしグラフ ニューラル ネットワーク (GNN) を活用した軽量な CFA アプローチであるRAGE


#### 2024/03/09

*[A blockchain-based platform for decentralized trusted computing [Peer-to-Peer Networking and Applications 2024]](https://link.springer.com/article/10.1007/s12083-024-01668-0)
ブロックチェーンベースの非中央集権TEE。
ハードウェアとして何をベースにしているのか知りたい。

*[Mobile Data Security with Attribute-based Encryption and Confidential Computing [IEEE International Conference on Consumer Electronics (ICCE2024)]](https://ieeexplore.ieee.org/abstract/document/10444176)
論文が読めないがTrustZoneと属性暗号の融合らしい。

*[Active and passive virtual machine introspection on AMD and ARM processors [Journal of Systems Architecture 2024]](https://www.sciencedirect.com/science/article/abs/pii/S1383762124000389)
AMD/Intel x86およびARMv8-Aシステムのハードウェア支援による仮想マシンイントロスペクション

*[SDATA: Symmetrical Device Identifier Composition Engine Complied Aggregate Trust Attestation [Symmetry 2024]](https://www.mdpi.com/2073-8994/16/3/310)
DICEを使った集約的アテステーション。
Swarm Attestationの一種？？

*[Secure Multiparty Computation Using Secure Virtual Machines [Electronics 2024]](https://www.mdpi.com/2079-9292/13/5/991)
AMD Secure Encrypted Virtualization (SEV)をベースとするマルチパーティ計算

*[Armor: Protecting Software Against Hardware Tracing Techniques [IEEE Transactions on Information Forensics and Security 2024]](https://ieeexplore.ieee.org/document/10458672?denied=)
Intel Processor Trace や ARM CoreSightのようなハードウェアトレース機能からソフトウェアを守る話。
アンチハードウェアトレースって新しい。
今週の押し


#### 2024/03/02

*[TEE-PA: TEE Is a Cornerstone for Remote Provenance Auditing on Edge Devices With Semi-TCB [IEEE Access 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10436677)
Arm TrustZone OP-TEEを使って起動時にLinux Kernel with LKRG(Linux Kernel Runtime Guard)を計測してTCBを広げるSemi-TCB

*[MQTree: Secure OTA Protocol Using MQTT and MerkleTree [Sensors 2024]](https://www.mdpi.com/1424-8220/24/5/1447)
MQTTとMerkleTreeを使ったセキュアなアップデート。

*[PRIME+RETOUCH: When Cache is Locked and Leaked [arxiv24]](https://arxiv.org/pdf/2402.15425.pdf)
新しいキャッシュ攻撃。
Intel x86 と Apple M1で確認。

*[LWSEE: Lightweight Secured Software-Based Execution Environment [Master Thesis, University of Lisbon 23]](https://repositorio.ul.pt/bitstream/10451/63016/1/TM_Jos%C3%A9_Ferreira.pdf)
ソフトウェアTEEの修士論文

関連研究
PISTIS [USENIX Sec 22],
SµV (MicroVisor),
SofTEE,
Virtual Ghost,
SANCUS,
VRASED,
SMART,
TrustLite,
TyTAN

#### 2024/02/24

*[A lightweight remote attestation using PUFs and hash-based signatures for low-end IoT devices [Future Generation Computer Systems 2023]](https://idus.us.es/bitstream/handle/11441/155302/1/A%20lightweight%20remote%20attestation.pdf?sequence=1)
ハッシュベース署名OTS(One-time Signature) と MTS(Many-Time Signature)を活用したリモートアテステーション。IoTデバイスはESP32 chip。

*[SECURE AND ISOLATED COMPUTING IN VIRTUALIZATION AND CLOUD ENVIRONMENTS: A SYSTEMATIC REVIEW OF EMERGING TRENDS AND TECHNIQUES [Journal of Theoretical and Applied Information Technology 2024]](https://www.jatit.org/volumes/Vol102No3/4Vol102No3.pdf)
Hafniumと呼ぶArm Cortex-A 8.4を使ったSecure Partition Manager (SPM)に興味あり。 
https://www.trustedfirmware.org/projects/hafnium/  Secure Partition Manager (on Arm Cortex-A)
https://static.linaro.org/connect/lvc21f/presentations/LVC21F-117.pdf
Arm Cortex-AのTrustZone内でHypervisorを動かす話？

*[SEVeriFast: Minimizing the root of trust for fast startup of SEV microVMs [ASPLOS24]](https://people.cs.vt.edu/djwillia/papers/asplos24-severifast.pdf)
Arm SEVでMicroVMを高速に起動させるSEVeriFast

*[NestedSGX: Bootstrapping Trust to Enclaves within Confidential VMs [arXiv24]](https://arxiv.org/pdf/2402.11438.pdf)
NestedSGXだが実装はAMD SEV-SNP。
色々混乱しそう。

*[Assessing the Performance of OpenTitan as Cryptographic Accelerator in Secure Open-Hardware System-on-Chips[arXiv24, Computing Frontiers 2024]](https://arxiv.org/pdf/2402.10395.pdf)
OpenTitanにの実装に興味あり。

*[Trustworthy Distributed Certification of Program Execution [arXiv24]](https://arxiv.org/pdf/2402.13792.pdf)
プログラムの実行を検証する方法の提案。
On-Chain Certification Protocol (OCCP)を有するMona言語げ実現
https://github.com/MEPalma/Mona/

*[Hardware/Software Co-Design for Secure High Performance Computing Systems [UC Davis Ph.D Thesis]](https://escholarship.org/uc/item/83r536h8#main)
まだ公開されていないようだが、RISC-VベースのTEEであるDESCには興味あり。

*[Low Overhead Security Isolation using Lightweight Kernels and TEEs [SC Workshops Supplementary Proceedings (SCWS2021)]](https://par.nsf.gov/servlets/purl/10369127)
ARMv8 Cortex-A TrustZoneのハイパーバイザーであるHafniumの論文。
Pine A64-LTS Single Board Computer (SBC)で性能評価

#### 2024/02/17

*[Exploiting RPMB authentication in a closed source TEE implementation [Cryptology ePrint Archive, 2024]](https://eprint.iacr.org/2024/180.pdf)
eMMCのReplay Protected Memory Block (RPMB)にある秘密情報にアクセスするArm Cortex-A TrsutZoneのQSEEを対象とした攻撃。
著者は日本人らしい

*[Software-based Microarchitectural Timing Side-Channels Attacks on TrustZone-M MCUs](https://bustedattack.com/resources/BUSted-WP.pdf)

*[CAGE: Complementing Arm CCA with GPU Extensions [NDSS2024]](https://www.ndss-symposium.org/wp-content/uploads/2024-763-paper.pdf)
仮想化TEEであるArm CCAでGPUを使えるようにするCAGE。
Githubでソースコードがある。
https://github.com/Compass-All/NDSS24-CAGE
まだCPUがないのでRME-enabled Arm FVPで走るらしい。
性能評価はArm Juno R2

*[Teamwork Makes TEE Work: Open and Resilient Remote Attestation on Decentralized Trust [arXiv24]](https://arxiv.org/pdf/2402.08908.pdf)
JANUS (an open and resilient TEE RA scheme)
ソースコードはまだない。
https://sites.google.com/view/janus-ra

*[From Interaction to Independence: zkSNARKs for Transparent and Non-Interactive Remote Attestation [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-815-paper.pdf)
ゼロ知識証明を使ったリモートアテステーションには興味あり。
ソースコード
zRA: Proofs of Attestation based on zkSNARKs
https://github.com/zero-savvy/zk-remote-attestation

*[IDA: Hybrid Attestation with Support for Interrupts and TOCTOU [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-59-paper.pdf)
ハイブリッドアテステーション

*[LDR: Secure and Efficient Linux Driver Runtime for Embedded TEE Systems [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-9-paper.pdf)
Linux driver runtime (LDR)。
Arm Cortex-A TrustZoneが対象。

*[EnclaveFuzz: Finding Vulnerabilities in SGX Applications [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-819-paper.pdf)
SGXアプリに対するFuzzingのEnclaveFuzz。
今週はNDSS２４関連が多い。

*[TEE-SHirT: Scalable Leakage-Free Cache Hierarchies for TEEs [NDSS24]](https://www.ndss-symposium.org/wp-content/uploads/2024-390-paper.pdf)
TEEのためのキャッシュ階層？
これはACM MICROとかの論文では？

#### 2024/02/10

*[OpenTitan based Multi-Level Security in FPGA System-on-Chips [International Conference on Field Programmable Technology (ICFPT23)]](https://ieeexplore.ieee.org/abstract/document/10416100)
OpenTitanも
Intel CSME(Converged Security Management Engine)やAMD PSP(Platform Security Processor)のような利用に期待

*[Testing side-channel security of cryptographic implementations against future microarchitectures [arXiv24]](https://arxiv.org/pdf/2402.00641.pdf)
Domain-specific languageのLmSpec と 
Testing frameworkのLmTest
が公開されるはずだが、まだない
https://github.com/hw-sw-contracts/leakage-model-testing

*[Annex C: TLS Specification of TEE Sockets API Specification v1.0.3 [GlobalPlatform 2024]](https://globalplatform.org/wp-content/uploads/2024/01/GPD_TEE_Sockets_API_Annex_C_TLS_v1.1.0.13_PublicRvw.pdf)
GlobalPatformから出されたTLS対応するTEE Sockets API
OP-TEEでも対応する？
TEE内からTLSを張るのが標準になる？

*[Intel Converged Security and Management Engine (Intel CSME) Security Technical White Paper October 2022](https://www.intel.com/content/dam/www/public/us/en/security-advisory/documents/intel-csme-security-white-paper.pdf)
これはIntel CSMEに関する重要なホワイトペーパー

*[Beyond Theory: Investigating the Practical Feasibility of Confidential Computing [International Conference on Frontiers of Information Technology (FIT23)]](https://ieeexplore.ieee.org/abstract/document/10410349)
Confidential Computingのサーベイ的な論文だけどどうだろう？

*[Timing Side-Channel Atacks and Countermeasures in CPU Microarchitectures [ACM Computing Survey 2024]](https://dl.acm.org/doi/pdf/10.1145/3645109)
CPUマイクロアーキテクチャに対するタイミングベースサイドチャネル攻撃と防御のサーベイ。

*[TRUSTED COMPUTING [ドレスデン工科大学2024]](https://os.inf.tu-dresden.de/Studium/MOS/WS2023/13-Trusted-Computing.pdf)
TPMの解説スライド。後半でTEEの解説もある。

*[Blockchain-Based Runtime Attestation Against Physical Fault Injection Attacks on Edge Devices [IEEE/ACM Symposium on Edge Computing (SEC23)]](https://www.computer.org/csdl/proceedings-article/sec/2023/012300a133/1UlmO2Jgxgc)
ブロックチェーンベースのランタイムアテステーションは気になる。


#### 2024/02/03

*[SoK: Can We Really Detect Cache Side-Channel Attacks by Monitoring Performance Counters? [AsiaCCS2024]](https://yuval.yarom.org/pdfs/KosasihFCYZ24.pdf)
Spectreタイプのパフォーマンスカウンタのモニタリングで検出もできるらしい。

*[Data Enclave: A Data-Centric Trusted Execution Environment [HPCA24]](https://research.csc.ncsu.edu/picture/publications/papers/hpca24.pdf)
データ中心のTEEの提案。
データの完全性を動的に保証する
integrity tree attachment/detachment
の提案。
Intel SGXをベースに操作するための命令追加し、Gem5でシミュレートして性能評価。

*[TEDA: a trusted execution environment-and-blockchain-based data protection architecture for Internet of Things [Springer Computing 2024]](https://link.springer.com/article/10.1007/s00607-023-01253-y)
Intel SGXベースのBlockchain-based data protection architecture (TEDA)

*[DF-TEE: Trusted Execution Environment for Disaggregated Multi-FPGA Cloud Systems [Asian HOST 2023]](https://ieeexplore.ieee.org/abstract/document/10409376)
Abstractしか読めないのがDF-TEEはDisaggregated FPGA TEEだと思う。クラウドのFPGAを活用したTEEらしい。

*[Bypassing software-based remote attestation using debug registers [CONNECTION SCIENCE 2024]](https://www.tandfonline.com/doi/pdf/10.1080/09540091.2024.2306965)
ソフトウェアベースのリモートアテステーションをデバッグレジスタを使ってバイパスする攻撃。
Intel のDebug Registerを使っているがSGXのRemote Attestationではない。

*[DTA: Run TrustZone TAs Outside the Secure World for Security Testing [IEEE Access 2024]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10414070)
TrustZone (OP-TEE)のTAを通常のLinuxで実行できるようにしてFuzzing TestできるDitto Trusted Application (DTA)の提案。
QEMUでもできるのでは？
SGXならデバッグモードあり

*[Where's the" up"?! A Comprehensive (bottom-up) Study on the Security of Arm Cortex-M Systems [arXiv 24]](https://arxiv.org/pdf/2401.15289.pdf)
Arm Cortex-Mセキュリティのサーベイ的論文。
Cortex-M TrustZoneの記述もよい。

*[UnTrustZone: Systematic Accelerated Aging to Expose On-chip Secrets [IEEE S&P 24]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a069/1RjEaFjRP5m)
OnChip SRAMに残るデータを解析することで
TrustZone保護のAES キー、
TrustZone保護のファームウェア、
キャッシュ メモリのシークレット
を特定。
Cortex-M,Aの13デバイスを評価。

*[Pandora: Principled Symbolic Validation of Intel SGX Enclave Runtimes[IEEE S&P 24]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a090/1Ub22X8beDe)
SGX Enclaveに対応したSymbolic Execution Toolである Pandora の提案
200 の新しい脆弱性と69 の既知の脆弱性を検出。

*[SyzTrust: State-aware Fuzzing on Trusted OS Designed for IoT Devices [IEEE S&P 24]](https://www.computer.org/csdl/proceedings-article/sp/2024/313000a070/1RjEaG9OpTa)
Arm TrustZone用のクローズドOSに活用できるファジング フレームワークのSyzTrustの提案。
３種類のクローズドOS（mTower, TinyTEE, Link TEE Air）を対象に70 件の脆弱性を発見

#### 2024/01/27

*[Hardware Security for Internet of Things Identity Assurance [IEEE Communications Surveys & Tutorials 2024]](https://ieeexplore.ieee.org/abstract/document/10402015)
TEE (Arm TrustZone, Intel SGX)やTPM, SE: Secure Elementまで言及しており、よさげな論文。
TPM/SEが準拠するCommon Criteria やFIPS 140-3にも言及

*[Case Study: Securing MMU-less Linux Using CHERI [University of Cambridge Repository2024]](https://www.repository.cam.ac.uk/items/4cbd40f2-0c54-4d01-89a7-07f79414273c)
MMUの無いRISC-Vで動くLinuxは
https://popovicu.com/posts/789-kb-linux-without-mmu-riscv/
も参考。
更にCHERIってのがすごい。

*[Hardware/Software Cooperative Design Against Power Side-Channel Attacks on IoT Devices [IEEE Internet of Things Journal2024]](https://ieeexplore.ieee.org/abstract/document/10404032)
サイドチャネル攻撃に耐性のあるハードウェア・ソフトウェアのコデザイン提案。
電通大の崎山先生が共著。

*[[SENSE: Enhancing Microarchitectural Awareness for TEEs via Subscription-Based Notification](https://scholar.google.com/scholar_url?url=https://gts3.org/assets/papers/2024/sang:sense.pdf&hl=ja&sa=X&d=15301108809625683755&ei=112yZZqvG_KNy9YPlKiNKA&scisig=AFWwaebPGylqWNBd0vUjRRZfYS7Z&oi=scholaralrt&hist=xLQFxb8AAAAJ:2489679811111654218:AFWwaeYcGv5qQAXDhA9U0qy8PfWC&html=&pos=1&folt=kw)

*[SENSE: Enhancing Microarchitectural Awareness for TEEs via Subscription-Based Notification [NDSS 2024]](https://gts3.org/assets/papers/2024/sang:sense.pdf)
TEE内のサイドチャネル攻撃を防ぐため、Trusted Applicationにマイクロアーキテクチャの状態を知らせる提案。実機は無くgem5で評価。

*[Towards Secure Runtime Customizable Trusted Execution Environment on FPGA-SoC [IEEE Transactions on Computers 2024]](https://ieeexplore.ieee.org/abstract/document/10411499)
TEEを動的にFPGAでつくるSecure Runtime Customizable TEE (SrcTEE)の提案。
Xilinx Zynq UltraScale+ XCZU15EG 2FFVB1156 MPSoCで評価

#### 2024/01/20

*[Protecting Kernel Code Integrity with PMP on RISC-V [WORLD CONFERENCE ON INFORMATION SECURITY APPLICATIONS WISA 2023]](https://books.google.co.jp/books?hl=en&lr=&id=LYrtEAAAQBAJ&oi=fnd&pg=PA231&dq=Check+for+Protecting+Kernel+Code+Integrity+with+PMP+on+RISC-V&ots=G3G7ejQ9VG&sig=DwYICW47ISRlNHr5Y_cmV_KqiiA#v=onepage&q=Check%20for%20Protecting%20Kernel%20Code%20Integrity%20with%20PMP%20on%20RISC-V&f=false)
RISC-V PMPでカーネルコードを守る話。
MultiZone的なPMPの使い方を連想した。
学会は韓国で行われているものらしい。

*[Hardware-sotware Collaborative Tiered-memory Management Framework for Virtualization [ACM Transactions on Computer Systems, 2024]](https://dl.acm.org/doi/pdf/10.1145/3639564)
Intelのpage-modiication logging (PML)
VMがアクセスしたメモリページを追跡するハードウェア機能をベースにしているらしい。

*[Intel Page Modification Logging, a hardware virtualization feature: study and improvement for virtual machine working set estimation [arXiv2020]](https://arxiv.org/pdf/2001.09991.pdf)
Intel以外の人が書いたIntel PMLの論文
IntelのPMLのWhitePaper 2015
https://docplayer.net/9615410-Page-modification-logging-for-virtual-machine-monitor-white-paper.html

*[Analyzing Trusted Execution Environments: Comparing Commercial Implementations and Diverse Applications [Inria HAL 2024]](https://inria.hal.science/hal-04393667/)
TEEに関するサーベイ論文で興味があるのだが、PDFが見つからない。Inria HALなので公開されていると思うのだが。

*[Property-Based Attestation in Device Swarms: A Machine Learning Approach [Machine Learning for Cyber Security, 2023]](https://www.degruyter.com/document/doi/10.1515/9783110766745-004/html)
OP-TEE を使用してパフォーマンスを評価に興味あり。

*[Software-Based Memory Erasure with relaxed isolation requirements: Extended Version(arXiv24]](https://arxiv.org/pdf/2401.06626.pdf)
検証者がプロトコルの実行時間枠内に証明者がメモリを消去したという証拠を求める通信プロトコルProof of Secure Erasure (PoSE) 
メモリ内容の消去は大事！

*[Parallel Verification in RISC-V Secure Boot [IEEE 16th International Symposium on Embedded Multicore/Many-core Systems-on-Chip (MCSoC'23)]](https://www.computer.org/csdl/proceedings-article/mcsoc/2023/936100a568/1TMvOJzIsTe)
通常のRISC-VのU-Boot上ににセキュアブートを実装したらしい。興味深い。
HiFive Unmatched RISC-V ボードでの評価

*[HasTEE +: Confidential Cloud Computing and Analytics with Haskell [arXiv24]](https://arxiv.org/pdf/2401.08901.pdf)
Haskell に組み込まれたドメイン固有言語 (DSL) である HasTEE+の提案。
githubにSGXテストコードもある。 https://github.com/Abhiroop/HasTEE

*[MAO: Memory Architecture Obfuscation [IEEE 16th International Symposium on Embedded Multicore/Many-core Systems-on-Chip (MCSoC2023)]](https://www.computer.org/csdl/proceedings-article/mcsoc/2023/936100a233/1TMvP5XbKGA)
ハードウェアIP (intellectual property)を守るメモリ難読化。
メモリ内容を守るMemory Encrytionでは無く、IPを守るらしい。

#### 2024/01/13

*[eSIM and blockchain integrated secure zero-touch provisioning for autonomous cellular-IoTs in 5G networks [Computer Communications 2024]](https://www.sciencedirect.com/science/article/abs/pii/S0140366423004589)
eSIM-based remote SIM provisioning through IoT-SAFE protocolと
SDN-based Remote-SIM provisioning system (SIeSIM)
が気になる。IoT-SAFE protocolとはGSMAで定義されているもの。IoT SAFE (IoT SIM Applet For Secure End-2-End Communication) https://www.gsma.com/iot/iot-safe/

*[Confidential Computing: Elevating Cloud Security and Privacy [CACM 2024-01]](https://dl.acm.org/doi/fullHtml/10.1145/3624577)
2ページの記事だがMicrosoftのMark Russinovich氏が寄稿。
In 10 years, "confidential computing" will just be "computing."
が印象に残る。

*[Hardware VM Isolation in the Cloud [CACM 2024 01]](https://dl.acm.org/doi/pdf/10.1145/3624576)
AMDのDAVID KAPLAN氏の寄稿。
Enabling confidential computing with AMD SEV-SNP technology.

*[An Enhanced Approach for Realizing Robust Security and Isolation in Virtualized Environments [International Journal of Advanced Computer Science and Applications (IJACSA2023)]](https://media.proquest.com/media/hms/PFT/1/vxkqW?_s=w8UvQgdnmMZZZjFbNqIEKwz64as%3D)
SecFortressの提案。仮想化技術とArm TrustZoneの融合。

*[Enhancing Prime+Probe Attack Detection Using AI and Machine Learning Techniques for Improved Security [???]]( https://www.researchgate.net/profile/Sharad-Ojha-2/publication/377110713_XXX-X-XXXX-XXXX-XXXXX00_C20XX_IEEE_Enhancing_PrimeProbe_Attack_Detection_Using_AI_and_Machine_Learning_Techniques_for_Improved_Security/links/6595b58f2468df72d3f94656/XXX-X-XXXX-XXXX-X-XX-XX00-C20XX-IEEE-Enhancing-Prime-Probe-Attack-Detection-Using-AI-and-Machine-Learning-Techniques-for-Improved-Security.pdf)
IEEEフォーマットだけどどこの論文か不明。
キャッシュ攻撃であるPrime+ProbeをAIを使って見つける部分に興味あり。

*[TitanCFI: Toward Enforcing Control-Flow Integrity in the Root-of-Trust [arXiv2024]](https://arxiv.org/pdf/2401.02567.pdf)
RISC-VベースのRoot of TrustチップであるTianを活用したコントロールフローインテグリティ

*[Hidden in the Cloud Advanced Cryptographic Techniques for Untrusted Cloud Environments [Tampere University Dissertations 2024]](https://trepo.tuni.fi/bitstream/handle/10024/153964/978-952-03-3273-0.pdf)
Intel SGX, AMD SEVも含むTEE技術の記述も多い。

*[Hardware−Assisted Remote Attestation Design for Critical Embedded Systems [IET Information Security 2023]](https://ietresearch.onlinelibrary.wiley.com/doi/epdf/10.1049/ise2.12113)
Remote Attestationでの
time‐of‐check‐to‐time‐of‐use(TOCTOU)攻撃
が気になる。
Static ＆ Dynamic Attestation の記述があるのもよい。

*[Towards Remotely Verifiable Software Integrity in Resource-Constrained IoT Devices [arXiv2024]](https://arxiv.org/pdf/2401.04308.pdf)
Arm Cortex Mのようなリソースが限られたデバイスでのSoftware Integrityを検証する。

*[Design and Implementation of Trusted Channels in the Keystone Framework [POLITECNICO DI TORINO, Master Degree Thesis 2023]](https://webthesis.biblio.polito.it/secure/29457/1/tesi.pdf)
RISC-VのTEEであるKeystoneを中心とした論文。
修論でここまで書けるとなかなか良さそう。

#### 2024/01/06

*[Security of FPGA-Accelerated Cloud Computing Environments](https://www.springerprofessional.de/security-of-fpga-accelerated-cloud-computing-environments/26572044) Jakub Szefer先生, Russell Tessier先生編集の本

*[Virtualization today, Virtualization tomorrow: Problems, Challenges, and Opportunities for Mixed-Criticality Systems [Embedded World 2023]](https://repositorium.sdum.uminho.pt/bitstream/1822/87692/1/ewC2023_12047_Virtualization_SandroPinto_v1.pdf)
Sandro Pinto先生の論文。
タイトルが刺激的。

*[CROSSCON: Interoperable IoT Security Stack - The RISC-V Opportunity [RISC-V Summit Europe 23]](https://repositorium.sdum.uminho.pt/bitstream/1822/87688/1/Abstract_CROSSCON_RISC_V_Summit_Europe_2023_final%20%282%29.pdf)
ヨーロッパHorizonプロジェクトの紹介。
https://crosscon.eu/
CROSSCON: Cross-platform Open Security Stack for Connected Devicesの略。
Sandro Pinto先生やAhmad-Reza Sadeghi先生が関係しているらしい。

*[Unveiling the Spectre Vulnerabilities Analysis, Detection, and Countermeasures [International Conference on Sustainable Communication Networks and Application (ICSCNA2023)]](https://ieeexplore.ieee.org/abstract/document/10370533)
Spectreに関するサーベイ論文。

*[Verifying the seL4 Microkit Verified libmicrokit and CapDL Mapping](https://trustworthy.systems/projects/microkit/verif-draft-report-231221.pdf)
UNSWのTrustworthy Systems Group（Gernot Heiser先生）の報告
