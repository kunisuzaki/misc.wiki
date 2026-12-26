2025 TEE Papers https://github.com/kunisuzaki/misc/wiki/Papers2025

2024 TEE Papers https://github.com/kunisuzaki/misc/wiki/Papers2024

2023 TEE Papers https://github.com/kunisuzaki/misc/wiki/Papers


### 2026/12/23
*[Trusted Execution Environment-Based Rollup Architecture for Secure Blockchain Scaling [IEEE  Networks and Cryptology (NETCRYPT26)]](https://ieeexplore.ieee.org/abstract/document/11822914)
トランザクション実行をコンセンサスとデータ可用性から分離する、Trusted Execution Environment (TEE) 対応のロールアップアーキテクチャであるTRollup。SGXで実装。
類似論文。こちらもSGX実装。
TeeRollup: Efficient Rollup Design Using Heterogeneous TEE [arXiv25]
https://arxiv.org/html/2409.14647v3

*[NESTOR: A Wise Counsellor for Building the Cloud-Edge Trust Plane [IEEE Transactions on Dependable and Secure Computing 2026]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11849573)
クラウドからエッジにまたがる分散環境において、実行時の信頼性を継続的かつスケーラブルに検証するための階層型複合リモートアテステーションフレームワーク(Hierarchical Composite Attestation framework)「NESTOR」を提案。
比較対象
MarbleRun (Edgeless Systems) https://github.com/edgelesssys/marblerun
SCRAPS: Scalable Collective Remote Attestation for Pub-Sub IoT Networks with Untrusted Proxy Verifier
https://github.com/sss-wue/scraps
Remote Attestationもどんどん進化している。

*[Post-Step: Reviving TDX Single-Stepping using Posted Interrupts [NDSS27]](https://tugraz.elsevierpure.com/en/publications/post-step-reviving-tdx-single-stepping-using-posted-interrupts/)
TEEであるSGX, TDXなどには外部割り込みを悪用して信頼性の高いシングルステップ実行による攻撃が提案されているが、ベンダーによる対策が行われている。
この論文ではTDX のシングルステップ実行対策を完全に回避し、99.95% を超える精度で TDX 上でのシングルステップ実行を復活させる新しいシングルステップ実行手法である Post-Step の提案。グラーツ工科大学のDaniel Gruss研究室。

*[TDXtracted: Systematic Analysis and Exploitation of In-Band and Out-of-Band Package-Scoped Performance Telemetry in TDX [ IEEE Trans. on Computer-Aided Design of Integrated Circuits and Systems 26]](https://ieeexplore.ieee.org/abstract/document/11848992)
ハイパーバイザと TD が同じ論理コアで実行される場合、秘密情報に依存する漏洩が観測可能である。
ハイパーバイザは TD のパフォーマンス監視カウンタ (PMC)に直接アクセスすることはできないが、共有マイクロアーキテクチャ リソースに対する TD の要求がハイパーバイザ自身の PMC を妨害し、ワークロードに関連した競合チャネルが発生。

*[A Systematic Understanding of Hidden PMU Events: the Good, the Bad, and the Ugly [IEEE Transactions on Dependable and Secure Computing (TDSC26)]](https://ieeexplore.ieee.org/abstract/document/11844032)
これもパフォーマンス監視ユニット (PMU) の解析。
Intel、AMD、ARM の 12 個のプロセッサで多数の隠れたイベントを特定。
収集されたイベントには繰り返しパターンが見られ、一部はエイリアスまたは冗長なエンコーディングである可能性を示唆。

*[TEE-Backed Trust Anchors for Smart Home Devices: Reducing Lateral Movement in Residential IoT Networks [Global Conference on Consumer Electronics (GCCE26)]](https://ieeexplore.ieee.org/abstract/document/11819437)
ドイツの研究プロジェクト「TRUST•FUTUR https://www.trustfutur-project.de/ 」の成果の一部。
Arm TrustZone-MなどのTrusted Execution Environments（TEE）と、保護された環境で実装されたDevice Identifier Composition Engine（DICE）、DICE Protection Environment（DPE）、Trusted Platform Module（TPM）機能を含むTrusted Computing Group（TCG）テクノロジーに基づいた軽量なトラストアンカーアーキテクチャを提案。

*[Bring Your Own IdP: Delegated Attestation for OpenID Connect [Security Standardisation Research (SSR ‘26)]](https://link.springer.com/chapter/10.1007/978-3-032-47240-3_16)
複数の認証・検証手段を標準のOpenID Connect（OIDC）フローに統合し、信頼当事者（RP）側へアテステーション（証明・保証）を委譲するアーキテクチャ。
ソースコード。デモあり。
https://github.com/cloudflareresearch/byoidp

*[Beyond Physical SIMs: Forensic Insights into eSIM-Based SIM-Swap Attacks [International Conference on Converging Intelligence (CICON 2026)]](https://ieeexplore.ieee.org/abstract/document/11822298)
物理的なSIMカードが存在しないeSIM環境におけるSIMスワップ攻撃（不正なプロファイル移行）のデジタルフォレンジック手法と攻撃タイムラインの再構築を扱った研究。

*[virtCCA: Virtualizing Arm CCA with TrustZone [ IEEE Transactions on Computers 2026]](https://ieeexplore.ieee.org/abstract/document/11859753)
以前にもTweetしたvirtCCAのJournal論文。
すでに普及しているTrustZone機能だけを使い、アプリケーションやエコシステムを書き換えることなくCCAのプログラミングモデルとセキュリティ保証。
ソースコードはこれ？
https://gitcode.com/openeuler/virtCCA_sdk

*[Secure and Efficient Monitoring of IoT Devices Using a RISC-V TEE [IEICE Trans Infromation and Systems 2027]](https://www.jstage.jst.go.jp/article/transinf/advpub/0/advpub_2026ICP0002/_pdf)
るRISC-Vプロセッサにおいて、TEEを活用し、IDSを安全かつ効率的に実行するためのシステム「Keyspector」を提案する。
九工大の光来研究室。

*[ uDDS: Universal Distributed Data Sealing for TEE [arXiv2026]](https://arxiv.org/pdf/2612.36196)
異種TEE(SGX, AWS Nitroなど)間で統一されたシーリングインターフェイスを提供するuDDS。
類似研究
MarbleRun (Edgeless Systems)
Loose SEAL [VEE 2023]  この論文はWeb Archiveで見つけた。
https://web.archive.org/web/20251103204226/https://collective.flashbots.net/t/loose-seal-enabling-crash-tolerant-tdx-applications-by-utilizing-sgx-sealing-provider-sidecar/4243


*[Machine-Checked Security and Correctness Verification of the pKVM Hypervisor [arXiv26]](https://arxiv.org/pdf/2612.35739)
pKVMのCコードを機械的にRocq仕様に変換し、AIエージェントを使用して、より高レベルの抽象化と、何十万行にも及ぶ洗練、セキュリティ、および等価性の証明を生成。
コロンビア大学のJason Nieh先生

*[SoK: In-Process Isolation in the Era of Spectre Attacks [CHES2027]](https://tches.iacr.org/index.php/TCHES/article/view/13597)
3つのSpectre攻撃シナリオクラスを特定し、それに対応する3つの緩和メカニズム（セキュアアクセス、遷移のシリアル化、実行防止）を特定。
ERIM(Intel MPKベース [USENIX Sec2019])、TME-Box(Intel TME-MKベース [NDSS25])、SGXという3つのプロセス内分離フレームワークを評価し、必要に応じて不足しているメカニズムを追加



### 2026/12/19
*[Breaking Google Wallet For Fun and Profit [arXiv26]](https://arxiv.org/pdf/2612.12742)
Google Walletのセキュリティアーキテクチャを分析。
ウォレットの機密データを保護するデバイス暗号化キー（DEK）のライフサイクル全体にわたる保護を調査し、DEKの復元につながるいくつかの脆弱性を特定。
TEEであるArm TrustZoneの言及はあるが、Secure Element (SE)の記述がないのが気になる。

*[Nested Virtualization for Arm CCA [arXiv26]](https://arxiv.org/pdf/2612.14153)
既存のArm 仮想化とCCAによる仮想化は、異なるハードウェアプリミティブに依存しているため、互換性がない。
互換性のギャップを埋めるCCAnestを提案する。
Arm の従来の VE ベースのハイパーバイザを新しい CCA ハードウェア上で直接実行できる。
AttestationはDiscussionで。
これは面白い。

*[Proof of Geography: Attested Latency Bounds for Datacenter Location and Workload Verification [2026]](https://www.proofofgeography.com/paper.pdf)
ネットワーク遅延（レイテンシ）計測とTEE（Trusted Execution Environment）等によるハードウェアベースのリモートアテステーションを組み合わせ、データセンターの物理的所在地およびワークロードの実行場所を暗号学的に検証する地理的証明（Proof of Geography）。
ソースコードはまだない。
https://github.com/jperla/proof-of-geography

*[Inter-TEE Communication Encryption: How Does Environment Change the Impact? [Middleware Poster26]](https://dl.acm.org/doi/pdf/10.1145/3801925.3862755)
Intel SGX(1st Gen, Scalable), TDXの比較。
暗号アルゴリズムの違い(CTR AES-XTS)、
完全性検証アルゴリズムの違い(Merkle tree,  per-block hash)、
Device ownershipがあるか(TDXはある)、
Bounce bufferに必要性(TDXは不要)

*[Battlefield 5G: Dual-PKI and TPM-Based UE Attestation for Tactical 5G Standalone Networks [IEEE Military Communications Conference (MILCOM26)]](https://ieeexplore.ieee.org/abstract/document/11820101)
arXiv論文 
https://arxiv.org/pdf/2608.11293 
5G 認証ではUSIMの加入者資格情報を認証するが、資格情報を保持する物理デバイスや起動状態を検証しない。
標準登録が受け入れられる前に、デュアル X.509 デバイス証明書チェックと Trusted Platform Module (TPM) ベースのブート証明を組み合わせた事前認証フレームワークである Battlefield 5G の提案。
対象は商用スマートフォンではなく、軍用ネットワーク向けの特殊端末（UE）

*[Hardware Attestation Based Secure Boot and Runtime IntegrityVerification for Connected Vehicle ECUs [JoWUA2026]](https://jowua.com/wp-content/uploads/2026/12/2026.I4.255.pdf)
車のセキュリティを担保するハードウェアベースのSABRE（Secure Attestation-Based Boot and Runtime Enforcement）
SABREは、物理的に複製不可能な機能（PUF）、デバイス認証、暗号化ハッシュチェーンによるセキュアブート、および車両セキュリティゲートウェイ（VSG）による継続的なRuntime Attestationを組み合わせる。

*[Confidential Computing for AI Transparency [Oxford 2026]](https://aigi.ox.ac.uk/wp-content/uploads/2026/12/Confidential-Computing-for-AI-Transparency.pdf)
AIの透明性を保つためのConfidential Computingを活用するオックスフォード大学から出された論文。
これは読んどいたほうがよいかな。60ページ。

*[AttestMoE: Adaptive and Efficient Attestation Framework for Mixture-of-Experts LLMs [arXiv26]](https://arxiv.org/pdf/2612.20456)
Mixture-of-Experts LLMを実現するのに知財が重要。
ウォーターマーク（電子透かし）検証を通じてベンダーの知的財産を保護する認証フレームワークAttestMoEの提案。
AttestMoE はIntel SGX Gramine で実装。


### 2026/12/12
*[Address Translation Service for Confidential Computing [ACSAC26]](https://www.shwetashinde.org/publications/moat_acsac26.pdf)
PCIeの標準仕様のATS: Address Translation Serviceを介してデバイス側のTLBを有効にすると性能が出るが、メモリ分離の保証が損なわれるため、Confidential ComputingのTrusted IO (Intel TDX-Connect、AMD SEV-TIO、Arm RME-DA)ではATSが無効にされることが多い。
IOMMU変換とデバイス側のATSアクセスとの間の新しい等価モデルを使用して、信頼できるI/Oに対するATSのセキュリティ要件をモデル化する。
アクセス権限を暗号的に検証する機構（本論文のMOAT堀）をQMEUで評価。

*[IRMA: Reducing I/O Tax in Confidential Computing with RDMA [ACSAC26]](https://www.shwetashinde.org/publications/irma_acsac26.pdf)
RDMA対応ネットワークインターフェイスカード(RNIC)がVMメモリに直接アクセスすることで高速なメモリ転送ができるが、Confidential VMではセキュリティ的に使えない。
厳密なメモリ分離を強制しながらRDMA通信のセマンティクスを維持するIRMAを提案。
IRMAでは２つのViewで対応する。
CVM View: 保護されたCVMメモリ内に存在し、アプリケーションが直接操作。
RNIC View: 非保護の共有メモリ上に割り当てられ、RNICがアクセス。
IRMA Managerが相互アテステーション付きTLS（Attested TLS）で通信を行う。AMD SEV-SNP および Intel TDX で動作検証

*[LOCI: Enabling Shared Memory for Confidential Computing on AMD SEV-SNP [ACSAC26]](https://www.shwetashinde.org/publications/loci_acsac26.pdf)
AMD SEV-SNPのVMPL(Virtual Machine Privielge Level)を使ってVM間の共有メモリを作る。
VMPLのパーミッション階層における一方向の権限移行を活用し、ハードウェアの変更なしに単一のconfidential VM内で複数のSubVMを稼働させる。相互に不信な複数のSubVM間での強固な分離を維持しつつ、安全かつ効率的な機密共有メモリ領域の構築が可能となる。さらに、LOCIはAMD SEV-TIOとの統合により、ハードウェアアクセラレータをSubVMにネイティブに紐付けることも実現。

*[SecMig: Efficient a nd S ecure M igration for SEV-SNP Confidential V Ms v ia VMPL-based SVSM [ACSAC26]](https://www.openconf.org/acsac2026/modules/request.php?module=oc_program&action=summary.php&id=452)
AMD SEV-SNPのConfidential VMで効率的かつ安全なマイグレーションおよびスナップショット生成を実現するフレームワークSecMigの提案。
VMPL(Virtual Machine Privielge Level)やSVSM (Secure VM Service Module)を活用して厳格なハードウェア コプロセッサ(ASP)をバイパスしながら、VMPL0をTCBとして、ゲスト OS をTCBから除外する。
SecMigは「VMPL 0でゲストvCPUを活用することでASPの性能限界を打破する」と同時に「VMPLの強固なハードウェア境界によってゲストOSをTCBから除外する」という2つの要件をスマートに両立

*[VECODI: Verifiable and Confidential DNN Inference on Low-End Edge Devices [ACSAC26]](https://www.openconf.org/acsac2026/modules/request.php?module=oc_program&action=summary.php&id=257)
Arm Cortex-M TrustZoneのエッジデバイスにおいてディープラーニング（DNN）推論を安全かつ検証可能に実行するためのセキュリティフレームワーク VECODI。
NUCLEO-L552ZE-Q開発ボード（ARM Cortex-M33）では
SRAM（合計 256 KB）のうち、セキュアワールド（S RAM）: 64 KBでノーマルワールド（NS RAM）: 192 KBが割り当てられる。
64 KBという厳しいS RAM制限を回避しつつ、192 KBのNS RAM領域を安全に活用してDNN推論を実行するためにSecure Worldのコード規模（TCB）を従来の約34,865行から1,523行へ95.64%削減するSecure Worldのコード規模（TCB）を従来の約34,865行から1,523行へ95.64%削減する。
arXiv Paper https://arxiv.org/abs/2606.07470
NUCLEO-L552ZE-Qに実装するためのソースコード
https://github.com/kiri-style/VeCoDI/

*[Ditto: Distributed Identity and Attestation for WebAssembly Workloads [ACM Workshop on WebAssembly, Cloud and Edge: Shaping the Future of Computing (WACE26)]](https://dl.acm.org/doi/10.1145/3861044.3862581)
Attestationを単なるハッシュではなく、静的リンク、動的リンクに分け、且つそのコンポーネントによって一意にIDとするらしい。
面白いが、計測(Measurement)をどうするかを知りたい。

*[TEEObserver: A remote attestation scheme for ARM secure world based on secure virtualization [Computers & Security 2026]](https://www.sciencedirect.com/science/article/abs/pii/S0167404826004372)
ARMv8.4-Aで導入されたSecure EL2（S-EL2）のハードウェア支援機能を使ったハイパーバイザーが入れられるセキュアワールドでのリモートアテステーションの論文。
Hafniumベースらしい。
Arm Total Compute Fixed Virtual Platform (FVP)のシミュレータで実装されているでAttestation KeyはeFUSEを想定している。

*[ComTEE: Composite Trusted Execution Environments over FPGA Clusters [Electronic Information Engineering and Computer Science (EIECS26)]](https://ieeexplore.ieee.org/abstract/document/11805614)
FPGAクラスタ上に動的に形成される複合トラステッド実行環境であるComTEE (composite trusted execution environment)。
ベースとしているXilinx UltraScale+ MPSoCsなのでTrustZoneべーすかな。

*[ConfPG Confidential Process Groups: Zero-Effort Configuration for Process-Based TEEs [Middleware26]](https://dl.acm.org/doi/abs/10.1145/3801927.3858640)
プロセスグループを丸ごとSGXで実行する提案らしい。
構成メカニズムが SCONE-LibOS execveやSCONE fork-execve などの比較している。

*[Retrofitting CHERI Pure-Capability Hardware Security to Legacy x86-64 Binaries [arXiv26]](https://arxiv.org/pdf/2612.06491)
レガシーバイナリにセキュリティを後付けするシステムXstacyの提案。
x86-64 ELFバイナリをCHERI-RISC-VおよびArm Morelloにクロスコンパイルする。
ELFバイナルをLLVMの中間コードLLVM IRに変換するらしい。ツールはMcsemaを使う？
https://github.com/lifting-bits/mcsema

### 2026/12/05
*[Onnx2TEE: Automated Graph-Aware Model Partitioning for TEE-based Edge AI Protection [arXiv26]](https://arxiv.org/abs/2611.33262)
エッジデバイスでAIモデルを実行したいが、Arm TrustZoneはメモリサイズ制約がありフルモデルは難しい。Graph-Aware Model Partitioningにより、Open Neural Network Exchange (ONNX)を分割する提案。
Open Neural Network Exchange (ONNX)を良くわかっていないが、面白そう。
https://github.com/onnx/onnx

*[ARMORY: Towards Secure Realms on Pre-CCA Platforms [IEEE Trans. on Information Forensics and Security (TIFS26)]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11814278)
Armv9ハードウェア拡張（RME）を搭載していない既存のArmプラットフォーム（Pre-CCA環境）上で、Arm CCAの「Realm（レルム）」と同等の機密コンピューティング環境を実現するためのセキュリティアーキテクチャ・フレームワークに関する研究。
既存のハードウェア機能を活用して後方互換的に再現。
類似研究。
virtCCA [arXiv26] https://arxiv.org/html/2306.11011v3
OpenCCA [SysTex26] https://opencca.github.io/

*[Towards Decentralized Trust and Governance for SSI-Compliant EUDI Wallets using Trusted Execution Environments and Zero-Knowledge Proofs [arXiv26]](https://arxiv.org/pdf/2611.36952)
TEEとゼロ知識証明を通じて、ITウォレットの認証情報とサービスをSSI準拠環境で使用できるようにするアーキテクチャの提案。
自己主権型アイデンティティ(Self-Sovereign Identity (SSI))とeIDAS 2.0の関係のアブストラクトが面白い。

*[Attesting Build Execution under Non-Determinism across On-Premise and Cloud Confidential VMs [IEICE Trans. Information and Systems, 2026]](https://www.jstage.jst.go.jp/article/transinf/advpub/0/advpub_2026ICP0004/_pdf)
Confidential Computing環境で信頼できるビルドしたことを証明する提案。
ReproducibleBuildやTPMベースのRemote Attestationを活用して「信頼できるビルド手順」を証明する。

*[AdaTEE: Adaptive Placement for TEE-Assisted Secure LLM Inference in the Cloud [IEEE Trans Services Computing 26]](https://ieeexplore.ieee.org/abstract/document/11821004)
LLMにTEEを活用するのは増えているが、難読化戦略が主であり、不要な信頼できる計算と境界を越えた相互作用のオーバーヘッドが発生する。
モデルの盗難や特徴の反転のリスクに最も関連性の高いコンポーネントと中間特徴を選択する適応型配置フレームワークである AdaTEE。

*[WORLDCLAVE: Extending Enclave Boundaries to Devices for Trusted Robotic Workloads [arXiv26]](https://arxiv.org/pdf/2612.00754)
RISC-V WorldGuard上に構築されたTEEであり、ロボットの処理(ROS 2)とそのデータを同一の保護域(Enclave)に組み込む仕組み。
QEMUでWorldGuard 0.4 が使えるのを知ったのが収穫。
https://patchew.org/QEMU/20250415081231.21186-1-jim.shu@sifive.com/


### 2026/11/28
*[DCRS: Isolated Dual-Core Redundant Security Processor [SOCC 2026]](https://ieeexplore.ieee.org/abstract/document/11773981)
DCRS (Dual-Core Redundant Security) プロセッサ。
メモリを一切共有しない物理的に分離されたデュアルコアRISC-VアーキテクチャベースのTEEの提案。ハードウェアベースの暗号処理の高速化と回路レベルでのフォールトインジェクション（故障注入）に対する耐性を備えており、TEE（Trusted Execution Environment）研究における重要な課題を解決。

*[Towards Practical Oblivious Relational Analytics with Heterogeneous TEE [IEEE S&P 2027]](https://computer.org/csdl/proceedings-article/sp/2027/553600c288/2lvCVQn4LtK)
まさに昨日のConfidential Computing勉強会の懇親会で盛り上がっていたCC + Oblivious RAM関連の話題。
CC + Oblivious RAMにGPU TEEを活用する話。
Oblivious Late Materialization（OLM）に基づいて構築された、CPUとGPUのヘテロジニアスなTEEデータベースであるVelODBを提案。VelODBはgithubにソースコードがあるが、
[https://github.com/macromogic/velodb](https://t.co/cXbPMUOc4I)
ハードウェア要件としてH100以上のGPU(500万以上)+
Intel TDX or AMD SEV-SNPのConfidential VMとある。これが用意できる所は幾つあるのだろう？

*[HoTEE: A Trusted Enclave Extension for Hopper GPU [IEEE S&P 2027]](https://www.computer.org/csdl/proceedings-article/sp/2027/553600a661/2lvCUFFMh3i)
GPU-Confidential Computing はConfidential VMのセキュリティや機能の故障に耐えるように設計されておらず、GPUワークロードのセキュリティは、それを展開するCVMに完全に依存。
CVMの故障や障害に対する必要な耐性を備え、GPU-CCを強化するシステムであるHoTEE。
Intel TDXとNvidia Hopper GPUを搭載したサーバー上でHoTEEプロトタイプを実装。

*[Skyfall: Microarchitectural Data Sampling on AMD [IEEE SP27]](https://www.shwetashinde.org/publications/skyfall_oakland27.pdf)
 Transient Scheduler Attacks (TSA)により、悪意のあるハイパーバイザがSEV-SNPのConfidential VM（CVM）からレジスタの値や一部のメモリ内容を読み取れることを示したSkyfall。CVE-2026-40671。
ゲストへの切り替えが途中で失敗した場合、復号済みのデータがL1データキャッシュに残り、読み出せるSpectre的な攻撃。

*[A RISC-V Memory Encryption Framework for Confidential Computing [SOCC 26]](https://ieeexplore.ieee.org/abstract/document/11773954)
機密コンピューティングではOS起動シーケンスが外部メモリから保護されていることが不可欠。
2 段階の暗号化アプローチ。
フェーズ 1 (ブート暗号化) では、外部メモリからの機密コンピューティングの認証済みセキュア ブートに AES-256 GCM を使用。
フェーズ 2 (メモリ暗号化) では、実行時メモリの暗号化と復号化に CTR モードの PRINCE (PRINCE+CTR)を使用。
github https://github.com/celuk/secure-soc

*[SHIELDFS: Trustworthy Filesystems for Confidential Computing [IEEE SP27]](https://www.computer.org/csdl/proceedings-article/sp/2027/553600c875/2lvCWg0ErT2)
Confidential Computingのための安全なファイルシステムの提案。
SHIELDFS はTEE 内で維持され軽量の信頼できるレジストリに複製される簡潔な暗号化コミットメントを使用して、許可されたファイルシステムの状態を保持。
github https://github.com/dgiantsidi/ShieldFS

*[Daedalus: Symbolic Execution for Arm TrustZone Trusted Applications [IEEE SP27]](https://www.computer.org/csdl/proceedings-article/sp/2027/553600b224/2lvCV40shoc)
TrustZone TAにおけるこれまで知られていなかったソフトウェアの脆弱性とそのトリガー条件を検出するためにシンボリック実行を適用するDaedalus。
Daedalusは安全なTrustZoneメモリと安全でないTrustZoneメモリのモデリング、ステートフルな動作、TAの再入可能性など、TA固有の分析課題に対処。
github https://github.com/ma-schulze/daedalus_release

*[SwiftGuard: Efficient TEE-Shielded On-Device LLM Inference via Self-Deobfuscation [IEEE SP27]](https://www.computer.org/csdl/proceedings-article/sp/2027/553600b037/2lvCUVB19rG)
大規模言語モデル (LLM) をTEEで実現するとTEE側とREE側のセキュリティと効率のバランスを取るのに苦労する。
既存の手法のセキュリティ脆弱性を特定してTEE側で処理するSwiftGuard を提案。

*[TEASan: Sanitizing Transient Execution Without Simulation  [IEEE SP27]](https://www.computer.org/csdl/proceedings-article/sp/2027/553600c554/2lvCW16ZID6)
投機的な境界外アクセスと解放後使用読み取りを検出する一時的実行アドレスサニタイザーである TEASan。
Performance Monitoring Unit (PMU)を使う所が面白い。

*[Decoupled-DSM: A Scalable Secure Trusted Execution Environment for Multi-Host CXL Disaggregated Shared Memory [MICRO26]](https://yux20000304.github.io/uploads/MICRO_Decoupled_DSM_Camera_ready_.pdf)
複数のホストがCXL（Compute Express Link）経由で共有する大規模メモリ(Disaggregated Shared Memory: DSM)において、スケーラブルかつ安全な高信頼実行環境（TEE）を実現する提案。
デバイス側のメモリ管理とホスト側のアクセス制御を分離（デカップリング）するアーキテクチャを提案。AMD SEV-SNP使って実装。

*[From Fault to Oracle: Breaking Google Pixel TPU Hardware Memory Isolation via Trusted Deserialization Faults [CCS26]](https://mainarke.github.io/assets/papers/ccs26_minghao.pdf)
GoogleのPixelでは、TPUはホスト側が侵害された場合であってもアクセスできないようにGoogle Tensor Security Core(GSC)がある。
しかしkernel control interface (KCI) およびfault-log bufferの2つの正規のチャネルを利用することで、本来保証されるべき機密性を侵害できるフォールト・オラクル攻撃（fault-oracle attack）が可能。


### 2026/11/21

*[AMD SEV-SNP: A Confidential Computing Primer [arXiv26]](https://arxiv.org/pdf/2608.04039)
https://Confidential.AI 社のAMD SEV-SNP解説論文。46ページで詳しそう。
github ページ
https://github.com/confidential-dot-ai/

*[Oversharing: Exposing Double Fetch Vulnerabilities in Trusted Applications [NDSS27]](https://nebelwelt.net/files/27NDSS.pdf)
Arm TrustZoneでノーマルワールドとTA (Trusted Application)が共有するメモリに対するTOCTTOU (Time-of-Check to Time-of-Use) 攻撃の脆弱性を自動検収するファザー「ScHMuzz」の提案。
OP-TEEやApache TeaclaveのTAの脆弱性を見つけている。

*[Bit to Boot: Automated Vulnerability Discovery and ExploitationAnalysis of Firmware [CCS26]](https://dl.acm.org/doi/abs/10.1145/3830454.3846921)
EDK II DXE プロトコル インターフェイス用の初の自動ファザーであるFuzzUEr。

*[Attest the Whole, Verify Incrementally: Whole-Program Integrity via Lazy Verification in Trusted Execution Environments [CCS26]](https://dl.acm.org/doi/abs/10.1145/3830454.3846804)
TEEのCPUベースアテステーションではTEE起動時のみなので大規模なLLMなどには適さない。全体的な認証とブロックごとの検証を分離する遅延検証アーキテクチャを提案。
Intel SGX と AMD SEV-SNP の両方で実装。

*[DeepIvy: Toward Accelerator-Speed Secure Model Inference via CPU-Side TEEs [CCS26]](https://dl.acm.org/doi/abs/10.1145/3830454.3846808)
深層ニューラルネットワーク(DNN)は知的財産(IP)保護が重要なのでTEEを使いたいが、信頼できないGPUなどのアクセラレータを使うと双方向通信による同期の遅延や、特徴量の秘匿に必要な複雑なマスキング処理のオーバーヘッドという課題がある。
信頼できないアクセラレータ(GPU)に対して単方向プライベートアダプタ（UPA: Unidirectional Private Adapter）を採用し、一方向に限定することで解決するDeepIvyの提案。
関連研究として TEESlice [IEEE S&P 2024, ACM TOSEM 2025]がある。差分プライバシーを含める研究としてはTEE-Certified DP [arXiv26]がある。

*[Simple and Concretely Efficient Hierarchical Doubly ORAM [CCS26]](https://dl.acm.org/doi/abs/10.1145/3830454.3846710)
TEEサイドチャネル脆弱性があるため、ORAM が求められてるが、メモリへのアクセス スループットを低下させる。
オーバーヘッドを削減するために、順列 ORAM (Perm ORAM) と呼ばれる、シンプルで具体的に効率的な階層型 ORAM を提案。AMD SEVのConfidentail VMで評価。
Line-Yahooの論文。

*[An Efficient Unified Memory Security Model for CXL Memory-Expanded GPUs [ IEEE Trans. on Dependable and Secure Computing (TDSC26)]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11793191)
GPUのメモリが足りないのでCompute Express Link (CXL)と組み合わせるが、そのセキュリティのオーバーヘッドが大きい。メモリごとに個別に定義するのではなく、メモリプール全体で統一的に管理する方法を提案。
また、TEEの部分は多く触れられてないけど、これから来ると思う。

*[ASM-Based Behavioral Attestation: Bridging Formal Specification and Runtime Conformance Checking of Security Properties [IEEE Formal Methods and Models for System Design (MEMOCODE26)]](https://ieeexplore.ieee.org/abstract/document/11774542)
Runtime Attestationのために、アルゴリズムのクラス（逐次、並列、または並行）を特徴付け、対応する標準的なマシンモデルとして抽象状態機械 (ASM: Abstract State Machines)に分けて行う提案。
Go言語による概念実証。

*[RS-Infer: A Fast and Secure LLM Inference System for Mobile Devices with Recallable Resource Isolation [CCS26]](https://dl.acm.org/doi/pdf/10.1145/3828523.3857080)
Arm TrustZoneを用いてLLMの推論を保護しようとすると「リソース分離の柔軟性の欠如」および「セキュアなリソース管理の非効率性」という2つの課題がある。
「リコーラブル・リソース分離（Recallable Resource Isolation）」メカニズムを導入し、「リコーラブル・セキュア・メモリ（RS-Memory）」および「リコーラブル・セキュアNPU（RS-NPU）」を構築する。これらはセキュアワールドからのみアクセス可能だが、ノーマルワールドのOSによって効率的に割り当てや回収を行うことができる。この仕組みを基盤として、セキュアワールドでLLM推論を実行するための「RS-Infer」の提案。
実装はOP-TEEを使っている

*[Rethinking Virtual Machine Monitors for Better Security in Clouds [Middleware 26]](https://rusnikola.github.io/files/redwood-middleware26.pdf)
ハードウェア支援による分離技術を用いてVMMおよび関連するアクセラレータコンポーネントをモジュール化・区画化することで、攻撃者の自由度を制限し、将来的な脅威に対する防御を強化する手法を提案。
プロトタイプVMM「Redwood」。
これ使ってみたい。

*[Rethinking Virtual Machine Monitors for Better Security in Clouds [ACM SIGOPS ATC 26]](https://dl.acm.org/doi/pdf/10.1145/3828523.3857024)
データがTEEに出入りする「共有チャネル」は制約や検証を行うことができない。
TEE内のコードに対する信頼から機密性を切り離す
拡張機能「Mica」を提案。
Micaにより利用者はTEE間、あるいはTEEと信頼できないホストとの間におけるチャネル制約（パイプライン全体に及ぶ推移的な制約を含む）を明示的に定義、制限、および検証できるようになる。
github ソースコード
https://github.com/c3infer/c3infer/

[FLASH: Fault-Led, Attested, Secure Hybrid-Key Checkpoint for Confidential GPU [CCS26]](https://dl.acm.org/doi/full/10.1145/3828523.3857076)
GPU Confidential Computing 用のチェックポイント/リカバリ (C/R) システムであるFLASH。
H100 で vLLM を実行すると、FLASH はチェックポイントの停止レイテンシを最新の GPU C/R システムと比較して最大 9.4 倍削減。
ソースコード　https://zenodo.org/records/23199897

[Flitter: Exploiting Voltage Glitches and Frequency Jitter to Create Cross-core Covert Channels on Modern CPUs [CCS26]](https://dl.acm.org/doi/pdf/10.1145/3828523.3857075)
電力や周波数を悪用して機密情報を漏洩させる「ソフトウェアベースのアナログ攻撃」の一つであるFlitter。
Intel SGX、AMD SEVで検証。

[The Provenance–Privacy Paradox: Can Private Cloud Compute Prove That Apple Reference Images Are Not Used for Learning? [arXiv26]](https://arxiv.org/pdf/2611.21590)
AppleのPCC (Private Cloud Compute)を調査し、「学習を行わないこと」および「情報を保持しないこと」を、それぞれ独立して検証可能な保証要件として定義すべきと主張。


### 2026/11/14
*[CARVE: Container-Aware Runtime Verification Evidence for Confidential VM Attestation [CloudCom26]](https://www.comsys.rwth-aachen.de/publication/2026/2026_jeon_container-aware-runtime-verification-evidence/2026_jeon_container-aware-runtime-verification-evidence.pdf)
CARVE (Container-Aware Runtime Verification Evidence) は、AMD SEV-SNP 方式の Confidential VM (CVM / 機密仮想マシン) において、起動時だけでなく実行時（ランタイム）まで信頼性を拡張するためのコンテナ固有の整合性検証メカニズム。
vTPM を使わずに Linux カーネル（v6.16）の IMA 拡張と AMD SEV-SNP のアテストーション機能を直接連携させる。

*[PIMROP: A Feasibility Study of Return-Oriented Programming on Commercial Processing-in-Memory Architectures [arXiv26]](https://arxiv.org/abs/2611.06036)
商用のPIM (Processing-in-Memory)に対するReturn-Oriented Programming攻撃の論文。
ターゲットはUPMEM DPU（Data Processing Unit）でそのSDKはもうないのでCMUで公開している。　https://github.com/CMU-SAFARI/UPMEM
githubはまだ公開されていない。

*[Enforcing Accountable Disclosure in Confidential AI [arXiv26]](https://arxiv.org/pdf/2611.05971)
Intel TDX or SEV-SNPで実行されるconfidentail AI でのデータの非開示、開示の仕組み提案。
原則としてCVM内に閉じ込める（Confine）が、必要な場合には『事前宣言（Declare）』を行うことで外部へデータを出すことができる。
Microsoft CCF（Confidential Consortium Framework）を台帳として使っている。
https://github.com/microsoft/ccf
ACompanyさんの論文。


### 2026/11/07
*[Janus: Practical Load Balancing for Confidential Cloud Services [ACM SIGOPS ATC26]](https://www.ruichuan.org/papers/janus-atc26.pdf)
コンフィデンシャルクラウドサービスにおいて、負荷分散（ロードバランシング）構成にリモートアッテステーション（Remote Attestation）とTLSの結合メカニズムを適用する際の課題を解決する。
短命なRFC-9345委任証明書（DC）を発行することで、CAによる証明書発行のボトルネックを回避。
プロキシモードとリダイレクトモードの両方の負荷分散方式をサポートしており、標準的なTLSおよびPKIのエコシステムとの互換性を完全に維持。
github ソース
https://github.com/Nokia-Bell-Labs/load-balancing-for-confidential-cloud-services

*[PDCE: Policy-Driven Delivery and Controlled Execution of Confidential Data Services for Digital Asset Circulation [IEEE Trans Services Computing 26]](https://ieeexplore.ieee.org/abstract/document/11755413)
デジタル資産の流通における機密データサービスのためのポリシー駆動型フレームワークであるPDCEを提案。
オンチェーン合意をオフチェーン配信および信頼できる実行に継続的にリンクするポリシー依存のライフサイクルを確立

*[Enclave-Anchored Hybrid Quantum-Safe Key Exchange for Untrusted Platforms [ACM Conference on Post-Quantum and Quantum-based Security (PQQS26)]](https://dl.acm.org/doi/abs/10.1145/3839338.3857251)
MuckleTEEはセキュリティ上重要な状態のみを信頼できる実行環境(TEE)に限定し、その他の処理とネットワークを信頼できないドメインに委任する。
ホストが完全に侵害された場合でもハイブリッド鍵交換のセキュリティを強化。

*[Toward Trustworthy Simulation-Based Security Evaluation: A TPM-PUF Root of Trust for RISC-V in gem5 [TrustAICyberSec26]](https://dl.acm.org/doi/abs/10.1145/3847160.3848079)
CCS併設ワークショップTrustAICyberSecの論文。
RISC-V 上の TPM-PUF ルートオブトラスト。

*[STAR: Scalable TEE-based Anonymous Rate-limiter [arXiv26]](https://arxiv.org/pdf/2610.38602)
NICTの赤間さんの論文。
TLS/HTTPフラッド攻撃などにはレート制限が不可欠だが、ユーザを特定するとプライバシーが損なわれる。
既存方式にはスケーラビリティの課題やサービス提供者と認証機関が結託しないことを前提としている。サーバー側の「信頼実行環境（TEE）」を活用することで、こうした制約を克服する「STAR」を提案。
github ソースコード
https://github.com/nict-sflab/star

*[Confidential Federated Learning for Vehicular Perception: An Intel TDX Cost and Placement Study [IEEE Open Journal of Vehicular Technology 26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11763474)
車両向け連合学習におけるIntel TDXについて、その配置を考慮した特性評価。
車でサーバ用CPUであるIntel TDXを使うにびっくり。

*[CVM-Store: A Secure Storage System for Confidential Virtual Machines [NDSS27]](https://arxiv.org/pdf/2610.34560)
Confidential VMではData in useは守れるが、Data in Storeは守れていない。
高スループットなユーザー空間I/OエンジンとCIF（機密性、完全性、鮮度）に基づくデータ保護を統合設計したストレージシステム「CVM-STORE」を提案
筆者に味曽野さんがいる。
github 
https://github.com/TUM-DSE/CVM-Store-NDSS27

*[Devlore: Device Interrupt Protection for Confidential VMs [RAID 26]](https://www.shwetashinde.com/publications/devlore_raid26.pdf)
悪意のある割り込みを注入することでコンフィデンシャルVMの機密性や完全性を侵害できる。
割り込み操作攻撃からコンフィデンシャルVMを保護するデバイス割り込み分離メカニズム「Devlore」を提案。Devloreは割り込み管理をハイパーバイザに委譲しつつ、信頼されたソフトウェア層でその正当性を検証するという「委譲と検証（delegate-but-check）」戦略を採用。
Arm Confidential Computing Architecture (CCA) 上に実装し、Arm FVP（Fixed Virtual Platform）を用いて評価。
ETHのShweta Shinde先生。

### 2026/10/31
*[Confidential Computing Pipelines for Kubernetes Observability Data: An Attested Architecture for Logs, Metrics, Traces, and Audit Events [International Journal of Modern Computer Science and IT Innovations (IJMCSIT26)]](https://aimjournals.net/index.php/tpij/article/view/258/259)
Kubernetesのオブザーバビリティパイプラインは各種のログを管理するが、そこに機密情報、プライバシーが含まれるため、TEEで対応するConfObs-TEEの提案。
応用として面白いが、実装がしてない？

*[LOCI: Enabling Shared Memory for Confidential Computing on AMD SEV-SNP [ACSAC26]](https://www.shwetashinde.org/publications/loci_acsac26.pdf)
AMD SEV-SNPのConfidential VM間共有メモリの可能にするLOCI。VMPL(virtual machine privilege level)を活用する。
ちなみにArm CCAではファームウェアの拡張によって共有メモリを実現する研究は提案されている。ACAI [USENIX Sec24], PORTAL[IEEE S&P 25]

*[Evidence That Verifies Itself: Forensic Re-Verification of Confidential-Computing Attestation Across Four TEE Families [ResearchGate 26]](https://www.researchgate.net/profile/Serhii-Nikolaichuk/publication/416601953_Evidence_That_Verifies_Itself_Forensic_Re-Verification_of_Confidential-Computing_Attestation_Across_Four_TEE_Families_Serhii_Nikolaichuk/links/6ada2ea321cbf015d2a070ed/Evidence-That-Verifies-Itself-Forensic-Re-Verification-of-Confidential-Computing-Attestation-Across-Four-TEE-Families-Serhii-Nikolaichuk.pdf)
AMD SEV-SNP, Intel SGX, Azure cGPU(H100),  AWS Nitroの４つタイプのAttstationの検証。「取得時点で真正であったか」、「どのマシンおよびインスタンスのものか」、「誰が、何を、何と照合して確認したか」、「ベンダーなしで再現可能か」、そして「意図的に確認対象から外されたものは何か」を調査。
8ページと短いが面白い。

*[Public Key Authenticated Encryption with Keyword Search Using Secure Hardware [Information and Communications Security 2026]](https://link.springer.com/chapter/10.1007/978-981-92-6840-5_5)
公開鍵認証型暗号化とキーワード検索（PAEKS）ではキーワードに関する情報が漏洩しないようにする必要がある。このため、Intel SGXを使ってサーバーから検索結果を隠蔽するPAEKS方式を実現。筑波大面先生の論文。

*[IRMA: Reducing I/O Tax in Confidential Computing with RDMA [ACSAC26]](https://www.shwetashinde.org/publications/irma_acsac26.pdf)
Intel TDXとAMD SEV-SNPでRDMAを実現するIRMA。
ETH Shweta Shinde先生。
github ソース
https://github.com/IRMA-CC


### 2026/10/24
*[Extending Layered Attestation into ARM Application Run-Times [arXiv26]](https://arxiv.org/pdf/2610.17614)
ARM Permission Overlay Extensions (POE) を使用して、プロセス内の仮想メモリ空間にRoot of Trustを作るARA (Application Runtime Anchor)の提案。
”provide an open-source ARA prototype”がない。欲しい。

*[Resource-constrained Remote Attestation of Smart Meters Using Merkle Trees in a Trusted Execution Environment [arXiv26]](https://arxiv.org/pdf/2610.16373)
リソースが限られたスマートメーターに向けて、Arm Cortex-A TrustZone用OSのOP-TEEのRemote AttestationにMerkle Treeを組み合わせた手法の提案。

*[Tasla: TPM-Backed Delegated Authentication for SIM-less IoT Devices in Private 5G Networks [IEEE Communications and Network Security (CNS26)]](https://ieeexplore.ieee.org/abstract/document/11720891)
Local 5GではEAP-TLS認証によりSIMレスの産業用IoTデバイスが増えている。
TPMが無いIoTでも使えるようにするため、TPM搭載プロキシに委任ってところがよくわからない。

*[Flashpoint: Privileged-Software Isolation on RISC-V for Dynamic Root of Trust [ASPLOS27]](https://infoscience.epfl.ch/entities/publication/8a0c684b-87ae-4567-b3ce-df16cd89961f)
RISC-V 上でMモードソフトウェアを隔離するFlashpoint。
ソースコードではQEMU with swtpmで実行できるらしい。
https://github.com/epfl-dcsl/flashpoint/

*[ExclaveFL: Verifiable Claims for Federated Learning using Exclaves [SOCC 2026]](https://lsds.doc.ic.ac.uk/sites/default/files/socc26.pdf)
Federated Learningでは学習計算を保護するためにTrusted Execution Environment: TEEが利用されてきたが再度チャネルなどの脆弱性がある。
ExclaveFLはきめ細かなRuntime Attestationを用いることで、モデルに関する検証が可能。AMD SEV-SNPで検証。
github URLがあるがアクセスできない。
https://github.com/microsoft/exclave-fl

*[Devil-in-FPGA: Coherent Trojans in Reconfigurable Heterogeneous Systems [ACSAC26]](https://cpslab.bu.edu/media/pdf/devil-in-fpga-acsac-2026.pdf)
キャッシュ・コヒーレンスをサポートする市販のFPGAプラットフォーム上で、コヒーレンスに関与するトロイの木馬を定義・実装・実証

*[ESAU: Expeditious Swarm Remote Attestation for Pub-Sub IoT Networks with Untrusted Cloud-based Proxy Verifier [arXiv26]](https://arxiv.org/pdf/2610.20047)
TPMベースのSwarm Attestation?
面白そうなのだが。


### 2026/10/17
*[SAFES: A Cost-Effective and Extensible STaaS Architecture Leveraging SGX [European Conference on Software Architecture(ECSA 2026)]](https://link.springer.com/chapter/10.1007/978-3-032-39236-7_23)
組織は機密文書の保存と処理を行うStorage-as-a-Service (STaaS)にSGXを使う提案。

*[FlowAttester: Towards a Runtime Flow Attestation Framework in Programmable NeoCloud Networks [Software Engineering of Emerging Technologies (SEET26)]](https://link.springer.com/chapter/10.1007/978-3-032-39763-8_12)
Software-Defined Networking (SDN)のデータプレーンでフロールールが正しく適用されているかどうかを検証するメカニズムがない。
TEE内で監視するFlowAttesterの提案。

*[TRACE: Trust, Runtime Attestation, and Compliance Evidence [Technical report 2026]](https://agentrust-io.com/research/trace/v1/paper.pdf)
AIエージェントの実行時に関する主張（ワークロードの識別情報、モデル、ポリシー、データクラス、ツールの実行記録、ビルドの来歴、評価結果など）を記録する形式を提案。
話題のOPAQUE Systemsのテクニカルレポート。
github 
https://github.com/agentrust-io/trace-spec

*[MIGraine: Practical Side-channel Attacks on NVIDIA Multi-Instance GPUs via Page Fault Contention [Microarchitecture Security Conference (uASC27)]](https://download.vusec.net/papers/migraine_uasc27.pdf)
マルチテナントでGPU利用するためにNVIDIA GPUを分割する MultiInstance GPU (MIG) に対するサイドチャネル攻撃。本来なら隔離が重要なのが満たされていない。
これは今後のConfidential ComputingでGPUを分割する場合に大きな課題になる。

*[Protecting CPU AI On Edge TEEs: WebAssembly's Promise and Practical Challenges [arXiv26]](https://arxiv.org/pdf/2610.12050)
WebAssemblyにコンパイルされたAIモデルをArm TrustZone上のOP-TEE環境において、WebAssembly Micro Runtime（WAMR）を用いて、修正を加えることなく実行可能にするソリューションを提案。

*[Enabling Extended SGX Enclaves inside Confidential Virtual Machines [arXiv26]](https://arxiv.org/pdf/2610.12695)
Intel SGXをVM型のTEEで実行させるTEEV​​isorの提案。使われているのがAMD SEV-SNPってのが面白い。
NestedSGXやAMD SEV-SNPのVIMLを使っている。
TU DresdenのChristof Fetzer先生。

### 2026/10/10
*[Extending eBPF observability to Non-standard execution environments [arXiv26]](https://arxiv.org/abs/2609.39530)
TEEやLibOSなどの非標準実行環境（NEE: Non-standard execution environments）はLinuxから観測できない。
eBPFベースの可観測性を実現する2つのメカニズムの提案。
(1) eBPFプログラムからNEEメモリに安全にアクセスするためのカーネルメモリ拡張
(2) 軽量で柔軟なプローブ性能測定ユニット（LWFP PMU）
著者はTU DresdenのChristof Fetzerのチーム。
SGXで実装しているが、Intel SGXのデバッグモードを前提としているようでここまで言い切っていいのかな。

*[Solving Attestation Fragility: A Software-Based Trust Anchor for Agile Confidential VMs [2026]](https://hs3-workshop.github.io/2026-papers/hs3-2026-funk-attestation.pdf)
アテステーションの脆弱性(Attestation Fragility)とは
カーネルを更新するたびに測定ハッシュ値が変化すること。
ハードウェアを起点とする測定とOSを切り離すアーキテクチャ「anchor」を提案。
kexecを活用した多段階ブートプロセスを採用し、最小限かつ静的な「信頼の起点（Trust Anchor）」を導入。
ソースコード　https://github.com/ANCHOR-TDX/ANCHOR

*[Finding missing input validation in TEEs via LLM-assisted symbolic execution [ACM FORGE26]](https://ink.library.smu.edu.sg/cgi/viewcontent.cgi?article=12310&context=sis_research)
TEEアプリケーションにおける入力検証の欠落問題を検出する、大規模言語モデル（LLM）支援型の新しいシンボリック実行フレームワークである"SymTEE"の提案。
Arm Cortex-A TrustZoneのOP-TEEのアプリに対する入力検証。

*[Attestable Audit: Property-Based Attestation for Proprietary Workloads without Artifact Disclosure [HASP26]](https://arxiv.org/pdf/2610.04480)
現在のAttestationでは計測値と基準値の照合のみであり、測定されたバイナリが信頼できるかは別問題。
この解決としてバイナリの作成を証明するAttestable Builds [CCS26]にTEE内で実行された自動監査（ファジング、静的解析、AIによるコード監査、形式手法など）の判定結果を付加するAtestable auditの提案。
Acompanyの今村さんの論文。
近いことを須崎研の武藤さんが,"Attestable Build Chain: Enabling Trust in Reproducible Builds [HAP26]"として出している。
https://lab.iisec.ac.jp/~suzaki_lab/PDF/DSN-HAP26_muto.pdf


### 2026/10/03
*[A TEE-based multi-data-owner collaborative attribute revocation scheme for secure medical data sharing [Journal of Information Security and Applications, 2026]](https://www.sciencedirect.com/science/article/abs/pii/S2214212626002644)
従来の属性ベース暗号化(ABE)のアクセス制御メカニズムは、計算オーバーヘッド、中央集権的な機関への依存といった問題がある。
複数のデータ所有者向けにTEEベースの制御可能なデータ共有メカニズムを提案。

*[A Blockchain-Based Identity Management System Resistant to Ransomware [International Symposium on Networks, Computers and Communications (ISNCC2026)]](https://ieeexplore.ieee.org/abstract/document/11693880)
サイバー攻撃が発生した場合でも個人情報へのアクセスが維持されることを保証するメカニズムが必要。
暗号化された個人情報をウォレットアドレスと関連付けて許可型ブロックチェーンに保存する個人情報管理システムを提案。
提案システムの核心は、eIDハードウェアを使用してユーザーを認証し、TEEを信頼のアンカーとして、暗号化された個人情報をブロックチェーンに保存すること。
My Number Card(eIDハードウェア)、Intel TDX、およびEthereumテストネットワークを使用して提案システムを実装および評価。
筑波大、面先生の論文。

*[Trusted execution environments for central banks [BIG2026]](https://www.bis.org/publications/paper-173-trusted-execution-environments-central-banks)
国際決済銀行（BIS）によるTEEが中央銀行に対して責任を持って提供できる機能、最も効果的な条件、そして信頼対象を拡大することなくTEEを導入する方法の解説。
第一にTEEが提供するコードの真正性・実行時の完全性・データ機密性という3つの主要な保証を定義し、エンクレーブと機密仮想マシン（CVM）という2つの異なるアーキテクチャスタイルを比較。
第二に、クロスボーダーの統計分析や不正検知・システム的ストレス試験など、機微データを秘匿したまま共同作業を行うための具体的な中央銀行の利用ユースケース。
第三に、リモートアテストを用いた信頼の確立や相互認証（mTLS）による通信経路の保護といった技術的基盤を説明。
第四に、サイドチャネル攻撃やサプライチェーンの脆弱性といったリスクに対する多層的な防御策の必要性を指摘。

*[INTCC: A Framework for Interactive Confidential Computing [arXiv26]](https://arxiv.org/abs/2609.35552)
VM型TEEはVMの初期メモリ状態の完全性のみをRemote Attestationで保証するので、LLM開発で行う動的コード挿入、中間状態検査、ハイパーパラメータ調整などが保証できない。
これを解決する対話型機密コンピューティングパラダイムを提案。
面白いがVM型TEEではLinux IMAベースのruntime retemote attestationもあるのに言及がない。

*[TEE Anchor: Cross-TEE Organizational Endorsement for Mitigating TEE Physical Attacks [arXiv26]](https://arxiv.org/pdf/2609.35919)
既存のAttestationではマシンの組織所属を証明できない。そのため、攻撃者は物理的にアクセス可能なマシンを、正当な環境で運用されているマシンであるかのように偽装する余地がある。
マシンを管理している組織を証明することで物理攻撃を軽減するメカニズムであるTEE Anchorを提案。
Acompanyの櫻井さん論文。ソースコード　https://github.com/acompany-develop/tee-anchor

*[DISCO*: Distributed and SCalable Oblivious Joins and Oblivious Primitives [SOSP26]](https://dl.acm.org/doi/10.1145/3830418.3843862)
TEEはサイドチャネル攻撃に対して脆弱なのでoblivious computationと組み合わせることがあるが性能劣化がある。これを最新の方法で効率化する。
Azure上のSGXの実装して評価。
ソースコード　https://zenodo.org/records/22214076

*[Turning Linux into a High-Performance Library OS with Flux [SOSP26]](https://dl.acm.org/doi/10.1145/3830418.3843881)
現代の高性能アプリケーションはI/OなどOSを回避しているが、その回避方法はライブラリOSに依存している。
LinuxベースのライブラリOSであるFluxは、スケジューリング、ユーザー空間割り込み配信、システムコールパスを再設計し、直接呼び出しシステムコールを放棄することなくLinuxのフォークセマンティクスをサポートする新しいプロセス抽象化。ソースコード　https://github.com/THU-OSLAB/flux

*[Sockeye: Bug-finding and proofs for platform configurations and hardware based on reference manuals [SOSP26]](https://dl.acm.org/doi/10.1145/3830418.3843883)
ハードウェアリファレンスマニュアルからソフトウェア動作に関する仮定、および望ましいセキュリティ特性（または非セキュリティ）を形式的に証明する。
8つプラットフォームを対象にして、Arm TrustZoneが対象になっているのが面白い。

*[Beyond the Hype: Empirical Analysis of Matter Standard’s Security and Privacy [SOSP26]](https://dl.acm.org/doi/10.1145/3777912.3809142)
スマートホームのMatter標準に対してセキュリティとプライバシーに焦点を当て、Matterおよび非Matterエコシステムを実証的に分析。
私の研究室でもMatterのセキュリティを調査していました。
https://github.com/iisec-suzaki/Matter-Security

### 2026/09/26
*[FORTE: Fault-tOlerant RISC-V with Trusted Enclaves [UIUC 2026]](https://courses.grainger.illinois.edu/ece427/fa2026/projects/group3/)
RISC-V TEEを使ったフォールトトレラント機構。
オープンソースRISC-VのCORE-V Wally (cvw)をベースに構築。
UIUCの講義Advanced VLSI System Designのレポート？

*[A Secure Hardware Root-of-Trust Framework for System-on-Chip Architectures Using Lightweight Cryptographic Modules [National Journal of VLSI Systems and Integrated Circuit Design 2026]](https://www.vlsidesignjournal.com/index.php/pub/article/view/8)
32-bit 200 MHz, on-chip memory of 512 KBのターゲットとするSoCに作るSecure Hardware Root-of-Trust (SHRoT)。Xilinx Artix-7 FPGA上で実装。

*[Towards TEE-Certified DP: Verifiable Differentially Private Training on Legacy GPUs [arXiv26]](https://arxiv.org/pdf/2609.20532)
差分プライバシーのためにCPU側のTEEと信頼できないGPUを組み合わせた検証可能なDPトレーニングフレームワーク。
AMD SEV-SNP のconfidential VM とNVIDIA RTX PRO 6000 GPUでテスト。
差分プライバシーのTEE＆GPUの話はSpliTEE [arXiv26]を連想した。

*[Verifiable Computation with Trusted Execution Environments and On-Chain Digital Rights Tokens [arXiv 2026]](https://arxiv.org/pdf/2609.21728)
TEEを使った検証可能な計算に惹かれる。
ソース
https://doi.org/10.5281/zenodo.21874955 (core library),
https://doi.org/10.5281/zenodo.21874949 (enclave deployment service).

*[TPM-Attest: Hardware-Rooted Integrity Attestation as a Kernel-Level Anti-Cheat Alternative for Linux [arXiv2026]](https://arxiv.org/pdf/2609.20909)
LinuxでのマルチプレイヤーPCゲームのアンチチート問題に対処するTPM-Attest。
ゲーム対策だがLinuxのIMA（Integrity Measurement Architecture）にindex-prefixed Merkle treeを使う話は興味あり。

*[EarlyAttestationBleed: Three Critical-severity　Vulnerabilities of CVSS ≥ 9.0 in Confidential Computing [ReseachGate 26]](https://www.researchgate.net/profile/Muhammad-Sardar-6/publication/414529199_EarlyAttestationBleed_Three_Critical-severity_Vulnerabilities_of_CVSS_90_in_Confidential_Computing/links/6ab101625770bb0daed8f104/EarlyAttestationBleed-Three-Critical-severity-Vulnerabilities-of-CVSS-90-in-Confidential-Computing.pdf)
コンフィデンシャル・コンピューティングの最先端実装である「Edgeless Systems Contrast」および「Ultraviolet Cocos AI」のCriticalに分類されるCVSS脆弱性についてMuhammad Usama Sardar氏の論文。

*[TPM Attestation in Home Environments based on Online and Offline Technologies [Journal of Internet Services 2026]](https://journals-sol.sbc.org.br/index.php/jisa/article/view/7658)
QRコードやBluetoothなどのオンラインおよびオフライン技術を適用し、家庭環境でTPMアテステーションをサポートするメカニズムを提案。

### 2026/09/19
*[TEESec: Pre-Silicon Vulnerability Discovery for Trusted Execution Environment [ISCA23]](https://moeinghaniyoun.github.io/files/TEESec.pdf)
TEE: Trusted Execution Environmentsの設計段階でデータの漏洩などのマイクロアーキテクチャ上の脆弱性を自動的かつ系統的に検出する。
Chipyard フレームワーク上に実装し、TEEと基礎となるマイクロアーキテクチャの双方を共同で検証。明示的なメモリアクセスだけでなく、プリフェッチャやページテーブルウォークといった暗黙的なメモリアクセスパスも含めて網羅的にテスト。github https://github.com/MoeinGhaniyoun/TEESec

*[SessionLatch: Transparent TLS Attestation for Confidential Virtual Machines [arXiv26]](https://arxiv.org/pdf/2609.09668)
Remote Attestation TLSのID Crysis問題(AsisaCCS 2026)を解決するSessionLatchの提案。Confidential VMのインスタンス毎に ephemeral key を作って識別する。
これは面白い。

*[From HAL to SMC: a normal-world view of ARM TrustZone on Android [Oregon State U. 2026]](https://ir.library.oregonstate.edu/concern/defaults/f4752s11r?locale=en)
Arm Cortex-A TrustZoneの3つのSecure OS(Qualcomm QSEE、Samsung TEEGris、および Google Trusty) のSoftware Stack実装の調査。
QSEE はユーザー空間で書き込み可能なページの物理アドレスをセキュア世界に渡す。
TEEGrisはデータ ページを共有しながらコマンドメタデータをカーネルの循環バッファにコピーする。
Trusty はメッセージ データをカーネル所有の仮想キュー バッファにコピーする。

*[“They don’t care about this”: A Systematic Study of TEE Build Reproducibility in the Wild [arXiv26]](https://arxiv.org/pdf/2609.11411)
Trusted Execution Environments (TEEs) の信頼性はコードとデプロイされたバイナリを一致させる再現可能なビルド(Reproducible Builds)に大きく依存するが、Intel SGXやAMD SEV-SNPなど115件の展開を対象とした調査では91%のプロジェクトが非再現。
我々のAttestable Build Chain [DSN2026 HAP Workshop]も参照してほしい。
https://lab.iisec.ac.jp/~suzaki_lab/PDF/DSN-HAP26_muto.pdf

*[MicroHasTEE: Bare-Metal Haskell for Type-Level Peripheral Ownership on Armv8-M [arXiv26]](https://arxiv.org/pdf/2609.12580)
Armv8-M向けArm TrustZoneのマルチパーティ・プログラミング・フレームワーク「MicroHasTEE」の提案。

*[A new Remote Attestation scheme based on virtual TPMs for VM integrity protection [Journal of Cloud Computing 2026]](https://hal.science/hal-05748335/)
Intel SGXエンクレーブ内で実行される隔離されたvTPMに基づく堅牢なリモートアテステーションプロトコルを提案。

*[DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes [CCS26]](https://durham-repository.worktribe.com/output/5853689)
TEEのメモリ暗号のcryptographic freshnessの欠如をついた攻撃。
ターゲットとなるパリティ エラーを注入してキャッシュ ラインのライトバックをサイレントに破棄することで、暗号化の鮮度の欠如を利用して Intel TDX、Scalable SGX、および AMD SEV-SNP の整合性を破る新しいプリミティブである DDRop。

*[SpliTEE: Improving LLM Inference on Trusted Hardware with Differentially Private GPU Outsourcing [arXiv 2026]](https://arxiv.org/pdf/2609.15039)
LLMでユーザのプロンプトを保護する方式にTEE内で処理することがあるが、GPUが使えずに遅い。このため、差分プライバシーの技術を使ってGPUアウトソースできるようにする。
Intel TDXを用いて実装しLlama-3.2-3BとQwen3-4Bで評価。これ面白い。
ソース https://github.com/DPVault/SpliTEE


### 2026/09/12
*[Latice: Enabling Scalable Enclaves for Commercial RISC-V Platforms [ACM ACM Trans. Arch. Code Optim. 2026]](https://dl.acm.org/doi/pdf/10.1145/3844614)
商用RISC-V CPUにTEEを実現する提案。
PMPを拡張して非連続メモリ領域も扱えるDPMP (Dynamic Physical Memory Permission)とOpenSBIの改良で実現できるらしい。VisionFive 2で実装されている。
ソースコードはあるがReadmeが...
https://github.com/LatticeEnclave/Lattice
ソースを見るとQEMUでもOKらしい。
興味あり。

*[Type-Directed, Secure-by-Construction Enclave Partitioning for LLVM [arXiv26]](https://arxiv.org/pdf/2609.02048)
LLVM IRを基盤としてアプリケーションをSGX Enclave内コンポーネントとそれ以外に分ける方式提案。
エンクレーブを意識しない（enclave-oblivious）計算モデル「SIR」と
エンクレーブを意識した（enclave-aware）計算モデル「SIREN」
を使って安全なエンクレーブ対応プログラムが自動生成。
これはツールを確認したい。

*[NACRE: Rethinking Confidential Containers through Native Architectural Support [arXiv26]](https://arxiv.org/pdf/2609.03849)
コンフィデンシャルコンテナーで必要なるCPUサポートの再考を促す論文。
ネイティブなコンフィデンシャル・コンテナを実現するためのRISC-Vハードウェア・ソフトウェア協調設計である「NACRE」を提案。

*[Hoss: Fast Oblivious Semantic Search with Heterogeneous GPU-CPU-TEE Architecture [arXiv26]](https://arxiv.org/pdf/2609.04522)
セマンティックサーチ最先端のCompassはORAM（Oblivious RAM）でアクセスパターンを秘匿するが遅い。
このためGPU-CPU-TEEにオフロードするが下位層にアクセスする場合にのみ、アクセスパターンを秘匿するoblivious primitivesを呼び出す。
TEE+ORAMの時代なのか。

*[Performance Study of Serverless Workloads in Confidential Virtual Machines [arXiv26]](https://arxiv.org/pdf/2609.04478)
Confidential VMでのサーバレスコンピューティングの性能調査。Confidential VMではメモリ重複排除が無効化され、メモリの再利用性が低下するため、大きなメモリ・オーバーヘッドが生じる。

*[TPMSpy: Validation of Measured Boot Systems by Low-Level Tracing of TPM Usage [arXiv26]](https://arxiv.org/pdf/2609.05011)
TPMの実質的なセキュリティは、実装が「想定される条件下で」「想定されるコンポーネント」を測定しているかどうかに依存するため、体系的な調査をした。
ソースコードあり。
https://github.com/crocs-muni/tpmspy
これも面白い。


### 2026/09/05
*[Trustworthy Secure and Measured Boot on a Raspberry Pi 4 [European Conference on Cyber Warfare and Security 2026]](https://publica.fraunhofer.de/entities/publication/c0f30601-5bb5-46f4-9c19-880b857c25b0)
ラズパイ4のSecure BootとTPMのMeasure Bootを連携させる話。Ubootからの対応になり、コードもある。
https://github.com/joholl/rpi4-uboot-tpm
ラズパイのSecure Bootの解説ページ(2023年版)
https://qiita.com/cyberomusubi/items/933443ea5def3d73deb2

*[Leveraging Remote Attestation for Trustworthy Network Forensics [ARES Workshop WSDF/AI&CCPS]](https://dl.acm.org/doi/abs/10.1007/978-3-032-35579-9_31)
メモリフォレンジックスでTPM+IMAによるMeasure Boot Remote Attestationを活用する話。
フラウンフォーファーのCHARRA(Challenge/Response Remote Attestation with TPM2.0)を活用するところが気になる。
https://github.com/Fraunhofer-SIT/charra

*[Cloud Confidential Computing in the Wild: Technology Landscape and Practical Challenges [Electronics and Communication, Network and Computer Technology (ECNCT26)]](https://ieeexplore.ieee.org/abstract/document/11661517)
Trusted Execution Environment (TEE)、Secure Multi-Party Computation (MPC)、Homomorphic Encryption (HE) などの機密コンピューティング技術を概説

*[PQ-PRIVÉ: A Post Quantum Privacy-Preserving Swarm Attestation [ARES Workshop CyResTrust26]](https://dl.acm.org/doi/abs/10.1007/978-3-032-35576-8_14)
既存の群認証方式であるPRIVÉ Swarm Attestationに耐量子機能を加えたPQ-PRIVÉ

*[TEE-X: TEE-aware Acceleration Framework for Large Vision Models at the Edge [arXiv26]](https://arxiv.org/pdf/2608.22716)
Vision Transformers (ViT) などの大規模な画像処理モデルに TEE を採用する。
NVIDIA Jetson AGX Xavier上でパフォーマンスを最適化するように構成されたArm TrustZone用OP-TEE上で検証

*[Automotive HSMs: Architectural Challengesand Security Implications [arXiv26]](https://arxiv.org/pdf/2608.25216)
自動車用HSM (Hardware Security Module)のアーキテクチャ分析を行い、セキュアブートとハードウェア信頼の基盤の確立におけるHSMの役割を検証。

*[PRISM: Lightweight Enclave Isolation with Prismatic Capabilities [arXiv2026]](https://arxiv.org/pdf/2608.26367)
ユーザー空間エンクレーブを作成する CHERI 用 TEE アーキテクチャである PRISM。
SGX的なEnclaveをRISC-V CHERIで作れるらしい。
興味あり。

*[Trusted Runtime Customizable TEE on FPGA-SoC with User-Controllable TPM [IEEE Trans. Computer 26]](https://ieeexplore.ieee.org/abstract/document/11667254)
Trusted Runtime-Customizable TEE アプローチである TRCTEE を提案。
FPGA-SoC TEE に対して完全な TPM 2.0 操作を提供する新しい FPGA-SoC-CtrlTPM アーキテクチャを提案。
興味あり。

*[Bootstrapping Mutual Attestation with Kleene’s Second Recursion Theorem [arXiv26]](https://arxiv.org/pdf/2608.20671)
Acompanyの今村さんの論文。
中央の信頼できるオペレーターが存在しないノード間の相互認証で参照値を相互に埋め込むと無限後退が発生する（参照値ブートストラップ問題）。これをクリーネの第2再帰定理によって解決。
TPM 相互認証 PoC を実装に興味あり。
ソースコード
https://github.com/acompany-develop/mutual-attestation-kleene

*[Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs [arXiv26]](https://arxiv.org/pdf/2608.26575)
Confidential.ai 社の論文。
NVIDIA Blackwell GPUでConfidential Computingを有効にすると、デフォルトのソフトウェア設定ではLLM推論のスループットが30%〜40%近く低下する。しかし、この性能低下は暗号化自体の負荷ではなく非効率なソフトウェアスタックに起因しており、適切な最適化やパッチを適用することで低下を1%〜3%程度にまで抑制できることが示されている。

*[Architectural support for attestation: Custom ISA extensions for secure IoT devices [Journal of Systems Architecture 2026]](https://www.sciencedirect.com/science/article/abs/pii/S1383762126002912)
安価な組込みデバイスではTEEなどのハードウェア機能がない。
ハードウェアの信頼の基点にアンカーされたソフトウェア測定およびダイジェスト難読化のためのカスタム特権命令を導入することにより、命令セットアーキテクチャ（ISA）レベルでのリモート認証のネイティブサポートを提案。

*[Not to Break, but to Attest: Adversarial Probes for Privacy-Preserving LLM Verification [arXiv26]](https://arxiv.org/pdf/2608.27954)
企業のプライバシーや知的財産を守りながら、AIが改ざんやすり替えられていないかを検証するための新しいセキュリティ監査技術を提案。
モデルの変化による出力の差異を増幅させる「対抗探針（Adversarial Probes）」とゼロ知識証明（zk-SNARKs）を組み合わせることで、モデルの重みを公開せずに安全かつ高感度な同一性証明を実現

*[Securing FIDO2 Credentials Using Intel SGX [Security and Cybersecurity in the AI and Digital Context (CYBERSEC 2026)]](https://tmato.es/assets/docs/dtr_fidosgx.pdf)
FIDO2で使う暗号鍵をSGXで管理する話。

*[Reducio: Optimized Confidential Serverless Cloud Deployments for Enterprise Customers [arXiv 2026]](https://arxiv.org/pdf/2608.30171)
サーバレスコンピューティングをConfidentail Computingで行うと安全性を保つために各CVMに大量のメモリが専有される。このため、カーネルの特権剥奪（Kernel Deprivileging）を提案。
特権をあえて剥奪することで信頼境界（セキュアな領域とそうでない領域）を仮想マシンの「内部」に作り、既存のハイパーバイザを変更することなく、軽量かつ安全な関数隔離を実現。
このアイデア面白そう。

*[Building the Truman Show: A TrustZone-Based Framework for Lightweight Out-of-band Kernel Security Monitoring [arXiv26]](https://arxiv.org/pdf/2608.29758)
Arm Cortex-M TrustZoneを用いたLightweight Out-of-band OS monitor (LOOM)の提案。OP-TEE上に実装。
私の Reboot-Oriented IoT [ACSAC2020] に似ている。
https://dl.acm.org/doi/epdf/10.1145/3427228.3427293

### 2026/08/29
*[A Query Execution Integrity Proof Protocol Using TDX Remote Attestation [ARES Workshop TRUSTBUS 26]](https://dl.acm.org/doi/10.1007/978-3-032-35586-7_23)
Intel Trust Domain Extensions 'TDX)のリモートアテステーションは起動時の静的な状態に限定。TDXアテステーションをクエリ実行の粒度まで拡張し、実行内容の完全性を保証するプロトコルであるQueryAttestを提案。

*[Towards Zero Trust Attestation for Confidential VMs in Public Clouds [ARES Workshop TRUSTBUS 26]](https://dl.acm.org/doi/10.1007/978-3-032-35576-8_15)
Fraunhofer-AISECの論文。
再現可能なソフトウェアビルドからその値を決定論的に事前計算する方法が気になる。
ハイパースケーラー(AWS, Azure, GCP)におけるCVMソリューションの包括的な評価も気になる。
ソースコード https://github.com/Fraunhofer-AISEC/cmc

*[HIEST: Hierarchical Attestation to Support Trusted Dynamic Workloads [ARES Workshop CyResTrust26]](https://dl.acm.org/doi/10.1007/978-3-032-35576-8_13)
既存のAttestationは最初の実行レイヤに限定しているため、PythonインタープリタなどのProcess VM (PVM)はコードまで計測されない問題がある。
実行スタックを連鎖させる階層型認証メカニズムであるHIESTを提案。
ソースコード https://github.com/ardhipoetra/hierarchy-attest-src/

*[Machine Learning Property Attestation Using TEEs [Master thesis Aalto Univ 2026]](https://aaltodoc.aalto.fi/items/31a4f01f-3a4a-4a8d-ba99-468794f3d853)
MLモデルの学習および推論パイプライン全体にわたって、様々な種類の特性に対する証明を効率的に提供するLaminatorの提案。
ソース https://ssg-research.github.io/mlsec/mlattestation/
 https://github.com/ssg-research/laminator

*[Attested WebAssembly for Serverless Computing [Master thesis Aalto Univ 2026]](https://aaltodoc.aalto.fi/items/75374b9e-734f-45c5-af4a-a325ab2505c1)
サーバーレスコンピューティングのwasmCloud ではコンポーネントの物理的な場所が特定されない透過性があるが、これではハードウェア由来のアテステーションが信頼できない。また、RA-TLS のハンドシェイク内設計では、リレー攻撃に対して脆弱である。
本提案はIntel TDX Attestationを Noise プロトコルにバインドし、リレー攻撃を阻止するハンドシェイク後認証プロトコル(post-handshake attestation protocol)を提案。

*[Evaluation of Trusted Computing Technologies for Cyber-Physical Systems [ARES Workshop SecIndustry26]](https://dl.acm.org/doi/10.1007/978-3-032-35576-8_20)
リソース制約のあるサイバーフィジカルシステムのコンテキストで、DICE(Device Identifier Composition Engine)とDPE (DICE Protection Environment)のセキュリティ特性を評価。

*[Securing Filesystems for Confidential Computing [arXv26]](https://arxiv.org/abs/2608.19924)
Confidential Computingでのロールバック・リプレイ・フォーク攻撃への耐性があるファイルシステムの提案。
TEE内部で管理される暗号学的コミットメントと外部の軽量な登録サービスCommitments Registry (CORE)がある。
ZFSを拡張したShieldZFS
https://github.com/dgiantsidi/ShieldFS

*[Decentralizing Trust: Distributed Signature Activation Modules for Resilient [ARES Workshop CyResTrust26]](https://dl.acm.org/doi/10.1007/978-3-032-35576-8_16)
欧州のeIDASで活用されるSignature Activation Modules (SAMs) の研究。
SAMはリモート電子署名やリモートシールを行う際、署名アプリケーションと暗号化ハードウェア（HSM）の間に位置して署名鍵へのアクセスや利用を厳格に制御・承認するセキュリティコンポーネント（中間モジュール）。

*[LIGHTeX: A Lightweight Framework for Extending Applications into Trusted Execution [IEEE Trans. on Computers 2026]](https://ieeexplore.ieee.org/abstract/document/11660854)
既存のアプリケーションをSGXのEnclaveに拡張する軽量フレームワークであるLIGHTEXを提案。
比較対象はSCONE, Graphene-SGX, Panoply, TrustShadow 。

*[Formal Specification of Trusted Execution Environment APIs and Model Checking of Trusted Applications [ACM Journals Formal Aspects of Computing 2026]](https://dl.acm.org/doi/pdf/10.1145/3837076)
標準TEE APIに合わせた形式的な実行可能モデルは十分に開発されていないため、項書き換え系と呼ばれるプログラミング言語Maudeを使用してTEE APIの形式仕様を提示

*[Hardware-Rooted Security for Aviation Cyber-Physical Systems: Trusted Computing, PKI Lifecycle Management, and Attestation-Based SBOM Compliance [ARES Workshop AviHealthSec26]](https://dl.acm.org/doi/10.1007/978-3-032-35579-9_10)
航空機はセキュリティより安全性が重要視されるが、Trusted Platform Module (TPM 2.0)とDevice Identifier Composition Engine (DICE)を活用した場合の効果調査。

*[TArCS: Trusted and Attack-Resilient Clock Source with TEE and RDMA [Advanced Parallel Processing Technologies(APPT 2026)]](https://link.springer.com/chapter/10.1007/978-981-92-4805-6_33)
TEEとリモートアテステーションを活用して時刻ソースの機密性と完全性を確保し、RDMAを使用して幅広い時刻攻撃に対する耐性を強化する新しいフレームワークである、信頼できる攻撃耐性クロックソース（TArCS）

*[fRE: A TEE-Based Firmware Resilience Engine with Efficient Local Detection and Recovery [ARES Workshop CyResTrust26]](https://dl.acm.org/doi/10.1007/978-3-032-35576-8_17)
ファームウェアが侵害された場合でも安全かつ動作可能な状態を維持するように設計された信頼できるコンポーネントであるTCGのResilience Engine(RE)をArm Cortex-M TrustZoneを使って実装する。

### 2026/08/22
*[Counters and Nonces for Mitigating Ciphertext Side Channels [ePrint 26]](https://eprint.iacr.org/2026/1632.pdf)
AMD SEV/Intel TDXなどで用いられている決定論的メモリ暗号化のリスクを回避するためにメモリ暗号化に鮮度情報を追加するが、このオーバーヘッドが大きい。
ECCメモリ領域を再利用して乱数ナンスまたはカウンタを効率的に格納する方法を提案。

*[ENOLA: Linear-Space and Low-Overhead Control-Flow Attestation for Microcontroller-based Systems [arXiv26]](https://arxiv.org/pdf/2501.11207)
コントロールフローアテステーションを効率化する論文。
Basic Block毎に対してlinear transmission complexityを適用することで効率化する。ソースコードは
[https://github.com/orgs/CactiLab/repositories?q=ENOLA-Efficient-CFA-for-EmbeddedSystems](https://t.co/jBzHYaCh9P)
まだない。

*[A Runtime Decentralized Attestation and Coordinated Repair Framework for Securing Automotive ECUs [arXiv26]](https://arxiv.org/pdf/2608.11489)
自動車用ECU向けのruntime decentralized attestation および協調修復フレームワーク(coordinated repair framework)を統合したあDACER。
Raspberry Pi 3BのCortex-A TrustZoneでOP-TEEをベースにした実装。

*[Confidential Computing with Attested Key Release for Zero-Trust Industrial Cyber-Physical Systems [International Conference on Electrical, Computer and Energy Technologies (ICECET26)]](https://ieeexplore.ieee.org/abstract/document/11632522)
産業用サイバーフィジカルシステムでの(operational technology)で必要となるattested key release (AKR)とConfidential Computingを結ぶ論文らしい。

*[RealmEye: Virtual Machine Introspection for Arm CCA Realm VMs [arXiv26]](https://arxiv.org/pdf/2608.12822)
VM イントロスペクション (VMI)をArm CCAに入れる提案。
AMD SEV-SNPではVMPLが使えるが、CCAではそのような機能がない。このため、R-EL2 の Realm Management Monitor (RMM) 内に配置する。
Arm Fixed Virtual Platform (FVP)で評価しているが、OpenCCAの活用も議論されている。

*[Battlefield 5G: Dual-PKI and TPM-Based UE Attestation for Tactical 5G Standalone Networks [arXiv26]](https://arxiv.org/pdf/2608.11293)
5G Authentication and Key Agreement (5G-AKA) は、ユニバーサル加入者識別モデル（USIM）に保存されている加入者認証情報を認証するが、物理デバイスを認証しない。
デュアルX.509デバイス証明書チェックとTPMベースの起動証明を組み合わせた事前認証フレームワークであるBattlefield 5Gを提案。

*[Inside 5G IoT Remote SIM Provisioning: Security Gaps and Efficiency Trade-offs [IEEE Consumer Electronics Magazine26]](https://ieeexplore.ieee.org/abstract/document/11654567)
5GでリモートSIMプロビジョニング（RSP）メカニズムの必要性がプロトコルレベルの脅威がある。ProVerifベースの記号解析と再現可能なベンチマークを組み合わせたIoT-RSPの統合的な調査結果。

*[PriPTune: Privacy-Preserving LLM Fine-Tuning Service Framework Via Blockchain and TEE-GPU Collaborative Computing [IEEE Trans. on Services Computing 26]](https://ieeexplore.ieee.org/abstract/document/11655548)
TEE-GPU 協調コンピューティングを組み合わせたプライバシー保護 LoRA 微調整フレームワークである PriPTune を提案。

*[RSS: Robust Signing Service using Threshold Signatures and TEEs [ePrint26]](https://eprint.iacr.org/2026/1670.pdf)
閾値署名 (Threshold signatures)は各キーシェアはプロトコルを実行するソフトウェアおよびインフラストラクチャの侵害に対して依然として脆弱。信頼実行環境（TEE）内でキーシェアの生成と署名を実行する閾値署名サービスRSSを提案。

*[TZRIMA: A Runtime Integrity Measurement Architecture for ARM TrustZone-Based TEE [IEEE Trans. Dependable and Secure Computing 26]](https://ieeexplore.ieee.org/abstract/document/11657576)
TEE内の2つのサブシステム、セキュア測定エージェント（SMA）とリモート認証エージェント（RAA）で構成される、ARM TrustZoneベースのTEE向けランタイム整合性測定アーキテクチャ（TZRIMA）を提案。
ソースコードがある。
https://github.com/BJTU-STIC/TZRIMA
論文ではOP-TEEも修正するが、このソースにはなさそう。

### 2026/08/15
*[RFC 9999: Remote ATtestation procedureS (RATS) Conceptual Message Wrapper (CMW)](https://dl.acm.org/doi/abs/10.17487/RFC9999)
IETFのRATSの関するRFCだが、ACMのURLにある。何故？
共通構造を提供する概念メッセージラッパー（CMW: Conceptual Message Wrapper）の紹介。
CMWはバイナリオブジェクト表現（CBOR）タグ、対応するJSON Webトークン（JWT）およびCBOR Webトークン（CWT）クレーム、そしてX.509拡張機能を定義する。
これらのメカニズムを組み合わせることで、CMWをCBORベースのプロトコル、JWTおよびCWTを使用するWeb API、X.509証明書などのPKIXアーティファクトで使用できる。

*[A Challenge-Nonce Freshness Gap in Project Veraison's TPM Reference Schemes, Found by Appraising Application-Layer Action Evidence End-to-End [arXiv26]](https://arxiv.org/pdf/2608.03534)
VeraisondではTPMリファレンススキームがチャレンジ・ノンスによる鮮度（Freshness）確認を怠っており、リプレイ攻撃に対して脆弱であること発見。
用途はAIエージェントの行動記録（Action Evidence Package: AEP）の信頼性を、TPMベースのリモートアテステーションしたいらしい。

*[AMD SEV-SNP: A Confidential Computing Primer [arXiv26]](https://arxiv.org/pdf/2608.04039)
AMD SEV-SNPの技術的解説書。46ページ。

*[MC-ORAM: A Mask-Assisted and Counter-Based Non-Deterministic ORAM Inside VM-Based TEEs [ISCA26]](https://ieeexplore.ieee.org/abstract/document/11617525)
Oblivious RAMをVM型TEEに実装する効率的な方法提案。
従来のOblivious RAMでは64bit Counterで効率が悪いが、マスキング支援によるより短いカウンタベースの設計。
USENIX Sec26での村上さんの論文はSGXのOblivious RAMだった。

*[Advanced Security through Hardware Capabilities: A Comprehensive Survey on CHERI Technology [ACM Computing Surveys 2026]](https://dl.acm.org/doi/pdf/10.1145/3833870)
 Capability Hardware Enhanced RISC Instructions (CHERI) のサーベイ論文。
USENIX Sec26でもCHERI論文があった。

*[Towards Secure Live Enclave Introspection [IEEE Trans on Dependable and Secure Comp 2026]](https://ieeexplore.ieee.org/document/11641026)
SGX Enclaveに対するIntrospection技術Hyper-SMILE。Enclave内に監査可能な小さなアンカーを実行する。

### 2026/08/08
*[Implicit end-point attestation for trusted channel establishment in the keystone TEE [Computer Networks 2026]](https://www.sciencedirect.com/science/article/pii/S1389128626006158)
リモートアテステーションとプラットフォーム上で安全に生成・保存された鍵ペアに対する証明書の発行を統合したプロトコルの提案。KeystoneなのでRISC-Vベース。
ソースコードがあるが2年前。
https://github.com/torsec/test-trust-chan

*[Encifher: A Trusted-Execution Coprocessor for Confidential Computation on Solana [ePrint26]](https://eprint.iacr.org/2026/1504.pdf)
スマートコントラクトの分散型金融(DeFi)アプリケーションであるSolana向けの機密性コプロセッサであるEncifherの提案。

*[MTTZ: A Multi-Threading Framework for Parallel Processing in ARM TrustZone [IEEE Internet of Things Journal 2026]](https://ieeexplore.ieee.org/abstract/document/11625728)
ARM TrustZone 用の新しいマルチ スレッド フレームワークである MTTZ を提案。
(1) TEE ドライバ レイヤーの安全で効率的なスレッドモニタ。TEEと連携してマルチ スレッドの作成を管理し、作成オーバーヘッドを大幅に削減します。
(2) 包括的な並列および並行処理メカニズム。スレッド レベルの並列処理と軽量コルーチンの並行処理により、オーバーヘッドの少ないマルチ タスク処理を実現。 
(3) クロスワールドライブラリロード方法

*[SMARM+: Analyzing and Enhancing Shuffled Measurements for Remote Attestation in Real-Time IoT Settings [arXiv26]](https://arxiv.org/pdf/2607.23698)
従来のRemote Attestationでは、アトミックかつ割り込み不可能なメモリ測定が必要となるため、リアルタイムワークロードとの共存が困難。
SMARMは秘密裏にシャッフルされたブロック順序でメモリを測定することでこの制約を克服し、割り込み不可能な期間を単一ブロック測定の期間に短縮。
しかし、SMARMは元々マイクロカーネルベースのシステム向けに設計されたものであり、RTOS駆動のリアルタイム環境では研究されていない。
本研究では、リアルタイムRTOSベースの環境におけるSMARMの体系的なSMARM+の提案。
FreeRTOSとZephyrを実行する市販のARM TrustZone-Mハードウェア上でSMARMを実装。

*[Decentralized Compute on Untrusted Hardware Using Intel TDX and Encrypted CVMs [arXiv26]](https://arxiv.org/pdf/2607.21865)
Intel Trust Domain Extensions (TDX)、Intel Trust Authority (ITA)、およびNVIDIA Confidential Computing (CC) を活用した分散型機密コンピューティングプラットフォームを紹介。
このプラットフォームは既に稼働しており、Targonで一般公開。
https://targon.com/
この論文はTargonからも公開されている。
https://targon.com/releases/intel-whitepaper

*[BHARAT-TPM: Micro-Architecture Design of AXI Enabled AES Hardware Accelerator for RISC-V Trusted Platform Module [IEEE VLSI SATA 26]](https://ieeexplore.ieee.org/abstract/document/11610302)
RISC-VベースのTPM実装論文。AESのハードウェアアクセラレーションが主。

*[A UVM 1.2 Verification Environment for ARMv8-M PACBTI and TrustZone Security Architecture: Implementation and Coverage Analysis [IEEE VLSI SATA 2026]](https://ieeexplore.ieee.org/abstract/document/11610568)
ARMv8-M PACBTI (ポインタ認証/分岐ターゲット識別) 拡張機能とTrustZoneセキュア特権サブシステムのメモリ領域監視機能の両方を検証するための、UVM 1.2 制約付きランダム検証環境の提案。

*[Implementation and Analysis of Secure Boot Mechanisms on BeagleBone Black ARM Embedded Platform [IEEE  Computer Networks, Big Data and IoT (ICCBI26)]](https://ieeexplore.ieee.org/abstract/document/11619863)
U-bootとFITイメージ技術を使用して、BeagleBone Black ARM組み込みプラットフォーム上でセキュアブート関連メカニズムを実装および分析。

*[Fully Oblivious Differential Privacy for Frequency Estimation in the Augmented Shuffle Model with Trusted Processors [USENIX Sec26]](https://www.usenix.org/conference/usenixsecurity26/presentation/murakami)
差分プライバシーでシャッフラーがプロトコルを遵守し、データ収集者と共謀しないことをどのように保証するかが問題となる。
これをTEEであるIntel SGXで解決するために新しいプライバシー概念であるFODP（Fully Oblivious DP）を導入する。
統計数理研究所の村上隆夫さん。

*[RV-TEE for Post-Quantum Digital Signatures: Trustworthy Dilithium Deployment [VORTEX 2026]](https://staff.um.edu.mt/__data/assets/pdf_file/0020/537122/Vortex26.pdf)
ECOOPのワークショップであるVORTEXの論文。
RV-TEEは Runtime Verification Trusted Execution Environmentの略。

*[Securing data confidentiality for on-device inference using multi-enclave trusted execution environments [Cluster Computing 26]](https://link.springer.com/article/10.1007/s10586-026-06361-w)
オンデバイス機械学習（ODML）でTEEを使う話。
推論パイプラインの最も機密性の高い部分を2つの隔離されたエンクレーブ（入力エンクレーブと出力エンクレーブ）に限定するSplit Inferenceの提案。
RISC-VのKeystoneを活用。

*[Advanced Security through Hardware Capabilities: A Comprehensive Survey on CHERI Technology [ACM Computing Surveys, 2026]](https://dl.acm.org/doi/pdf/10.1145/3833870)
ハードウェアケーパビリティを有効にしたCHERI（Capability Hardware Enhanced RISC Instructions）のサーベイ論文。Sandro Pinto先生。
7.5 CHERI for TEEが興味深い。

*[D-MUTRA: DLT-based MUTual Remote Attestation for Multi-Agent Systems [arXiv2026]](https://arxiv.org/pdf/2608.01938)
マルチエージェントシステム(MAS)でRemote Attestationを使うには
①完全性の保証は起動時またはアプリケーションロード時に限定
②中央集権型の信頼できる検証者またはセキュリティハードウェアに依存。
③Attestation Recordは透明性と監査可能性が欠ける
問題がある。
これを解決する相互認証プロトコルを導入するブロックチェーンベースのフレームワークであるD-MUTRAを提案。


### 2026/07/25
*[Shielding MCP Tool: A Secure Execution Framework Using TEE and Automated Trimming [Australasian Conference Information Security and Privacy (ACISP 2026)]](https://dl.acm.org/doi/abs/10.1007/978-981-92-3012-9_17)
LLMから外部のツールを使うためのModel Context Protocol (MCP)が信頼できないので、TEEを活用して MCP サーバーを保護するフレームワークである ShieldMCP

*[Vordr: Verifiable, Scalable and Anonymous Remote Attestation for Confidential Virtual Machines [ePrint26]](https://eprint.iacr.org/2026/1472)
confidential VM上のLinux IMAベースのTPM AttestationとSGXを連動させる話らしい。
Note: Rejected from ACM CCS 2026. で笑った。:-)
ソースコード
https://anonymous.4open.science/r/vordr-4242/README.md

### 2026/07/25
*[Cross-Application Key Abuse Attack against Hardware-backed Android Keystore [IEEE ICC26]](https://ieeexplore.ieee.org/abstract/document/11588010)
Android KeystoreはArm TrustZoneで鍵を守っているが、悪意のあるアプリケーションからの鍵の悪用を防ぐことはできないことを示す論文。
UID スプーフィングとユーザー認証バイパスで実証した。
これは重要な論文。

*[WarpGuard: Towards Control-Flow Attestation for Heterogeneous CPU-GPU Execution [arXiv26]](https://arxiv.org/pdf/2607.13640)
現状でCPUとGPUが混在するワークロードの実行を統合的に検証する手段がない。
従来の制御フローアテステーション(CFA)はCPU側のみであったらが、GPU側にも適用するWarpGuardの提案。CPU側のControl Flow解析にはDynamoRIO を使い、
GPU側のControl Flow解析にはNVBit (NVidia Binary Instrumentation Tool)を使う。
NVBitのページ　https://github.com/nvlabs/nvbit　最新は1.8が202604にリリース。

*[SLIM: Secure and Efficient Inference for Large Language Models on Untrusted Devices via TEEs [International Conference on Machine Learning (ICML26)]](https://openreview.net/pdf?id=sSB49OQ1nn)
LLMをTEEで安全に実行することは可能だがTEEとのオーバーヘッドが大きく、性能に問題がある。
TEEとのやり取りを最小限に抑える安全な推論フレームワークであるSLIMを提案。
SGXとA100で実装
ソースコード
https://github.com/nuanyang-wei/SLIM

*[CROSS-TEE: A Distributed Trusted Execution Environment Architecture for Cross-Module Automotive Security [IEEE Trans. Information Forensics and Security 26]](https://ieeexplore.ieee.org/abstract/document/11612930)
車載の分散TEEアーキテクチャ論文。
CROSS-TEEのプロトタイプはルネサスRA6M5とRaspberry Pi 3 Model B開発ボードを使用して構築。

*[Soft Error Rate Evaluation and Silent Data Corruption Detection for Reliable TFHE Computations on GPUs [IEEE Trans. on Dependable and Secure Computing 2026]](https://ieeexplore.ieee.org/abstract/document/11614168)
GPU内の宇宙線等のエラーの調査論文。
加速陽子照射実験により完全準同型暗号GPU処理ソフトエラー率を評価。京大論文。

*[SecSGX: Fine-Grained Monitoring for Runtime Integrity Verification in SGX [International Conference on Intelligent Computing(ICIC 2026)]](https://dl.acm.org/doi/10.1007/978-981-92-3423-3_29)
SGXにおけるランタイム完全性検証のためのきめ細かい監視フレームワークであるSecSGXを提案。
SGXのControl Flow Attestationかな。

*[SoTTEE: A SoC-Architecture Agnostic Trusted Execution Environment Leveraging Bi-Level Isolation for FPGA platforms [ACM Trans. Reconfig. Technol. Syst. 2026]](https://dl.acm.org/doi/pdf/10.1145/3831250)
FPGA専用プラットフォームでの使用を想定して開発されたTEEアーキテクチャであるSoTTEE

### 2026/07/18
*[TaintSGX: Global ICFG modeling and taint analysis for SGX application [Journal of Systems and Software 2026]](https://www.sciencedirect.com/science/article/abs/pii/S0164121226002657)
SGXアプリケーションにおけるプライバシー漏洩検出をサポートする汎用静的解析フレームワークであるTaintSGX。Inter-procedural Control Flow Graphs (ICFGs)による解析。
52件の直接的なプライバシー漏洩と356件の制御フロー関連のプライバシー漏洩を検出。

*[Proposal of an Identity Verification System Using Trusted Execution Environment in the Japan's Digital Authentication App [International Journal of Networking and Computing 2026]](https://www.jstage.jst.go.jp/article/ijnc/16/2/16_118/_article/-char/ja)
AWS Nitro Enclaves（Trusted Execution Environment (TEE)）と日本のデジタル認証アプリAPIを統合した、初のサーバー側アーキテクチャを提案。
OpenID Connect（OIDC）トークンの検証とユーザー情報へのアクセスをTEE内に完全に限定する。

*[A Privacy-Preserving and Non-Interactive Outsourced Tree Evaluation Scheme Via Trusted Execution Environments [IEEE Trans Cloud Computing 2026]](https://ieeexplore.ieee.org/abstract/document/11596555)

*[Monitoring Vulnerabilities in Next-Generation Automotive Operating Systems [arXiv26]](https://arxiv.org/pdf/2607.07226)
車載で使われているOSの脆弱性調査論文。
色々なOSが解析されて興味深い。

*[KS-CFA: Control-Flow Attestation via Symbolic Replay Against Control-Flow Bending Attacks [arXiv26]](https://arxiv.org/pdf/2607.07926)
制御フローグラフを変えずに悪意のある実行するcontrol-flow bending (CFB) attacks はControl-Flow Attestationでは防げない。このためシンボリック実行による特定を組み合わせたKS-CFAの提案。

*[Secure Boot Encryption with Linux[Springer Nature 2026]](https://link.springer.com/book/10.1007/979-8-8688-2818-8)
購入した。
キーワードにTPM、dm-crypt、Chain of Trustなどが並んでおり、そそられる。

*[SITI-Wrap: Secure Integrity for Third-Party IOMMUs [IEEE Trans. on Computers 2026]](https://ieeexplore.ieee.org/abstract/document/11599474)
頼できないサードパーティIOMMUをSoCに安全に組み込むことを可能にする、新しいハードウェア設計ソリューションであるSITI-Wrapを提案。

*[How to make Secure Storage fast for DBMSs in Intel SGXv2 [ACM DaMoN ’26]](https://dl.acm.org/doi/pdf/10.1145/3789237.3809121)
SGX標準のストレージ機構は、機密性と完全性を即座に提供できるが、高いオーバーヘッドがある。オーバーヘッドを分析し、安全かつ高速なDBMSストレージを実現するための新しい手法を提案。

*[Déjà Vu: Prevailing security vulnerabilities in TZ-assisted TEE systems [Journal of Systems Architecture 2026]](https://www.sciencedirect.com/science/article/pii/S1383762126002328)
Arm Cortex-A TrustZoneの2019年から2026年半ばまでの520件のバグ報告を分析し、TrustZoneを活用したTEEの包括的な再評価。Sandro Pinto先生


### 2026/07/11
*[Understanding Code Similarity across Instruction Set Architectures: An Empirical Study [ACM Software Engineering 2026]](https://dl.acm.org/doi/pdf/10.1145/3808119)
命令セットアーキテクチャによるバイナリ類似度の調査。

*[Know Thy Neighbor: Cross-TEE Mutual Attestation [arXiv26]](https://arxiv.org/pdf/2607.00695)
同種または異種のTEEタイプ上で動作するTAインスタンスの相互アテステーションを実現する形式検証済みのプロトコルである「Hema（Heterogeneous Mutual Attestation）」を提案。
これは面白いかも。

*[SecPerf: Demystifying Cost of Confidential HPC [IEEE IPDPS26]](https://ieeexplore.ieee.org/abstract/document/11575406)
ハイパフォーマンスコンピューティングの世界でもConfidental Computingが来ている。そのための性能ベンチマークであるSecPerfの提案。

*[SGX-MB: A Secure Framework for Middleboxes Leveraging Intel [ACM Secure Development Conference (SecDev ’26)]](https://dl.acm.org/doi/pdf/10.1145/3805773.3805992)
TLSの終端をSGXベースのMiddleBoxにすることで侵入検知システム（IDS）も活用で出来るようにする提案。

*[Reducing the TCB of SGX-Oriented LibOSes at Runtime [ACM Software Engineering 2026]](https://dl.acm.org/doi/pdf/10.1145/3808122)
SGX内にライブライOSを入れるとTCBが大きくなる。TCBを動的に調整できるランタイム・フレームワーク「DynaTCB」を提案。はプログラムの実行時の挙動に応じてTCBを動的に調整。
面白い。

*[EnclaveX: End-to-End Confidential AI with CPU/GPU TEEs [arXiv26]](https://arxiv.org/pdf/2606.31408)
Confidentail AIではCPUとGPUのTEEを組み合わせたエンドツーエンドのワークフローが多い。この解析。
Christof Fetzer先生＠ドレスデン工科大

*[Intra-handshake.fail (CVE-2026-33697):High-severity CVE in Attested TLS [ResearchGate26]](
https://www.researchgate.net/profile/Muhammad-Sardar-6/publication/408219182_Intra-handshakefail_CVE-2026-33697_High-severity_CVE_in_Attested_TLS/links/6a42e97d6d8ade5852c062b3/Intra-handshakefail-CVE-2026-33697-High-severity-CVE-in-Attested-TLS.pdf)
Muhammad Usama Sardar先生のAttested TLSの研究。

*[GroupTEE: Efficient Group-Oriented Secure Channel Establishment for TEEs [ACM ICCS 26]](https://www.iccs-meeting.org/archive/iccs2026/papers/167830242.pdf)
GroupTEEはCA認証IDとリモートアテステーションを信頼バインディングメカニズムに統合。Authenticated Group Key Agreement (AGKA)をしりたい。
githubにソースが無い。
https://github.com/IIEJan/GroupTEE

*[Cloud Safety: A Hardware Perspective [ACM SecDev26]](https://dl.acm.org/doi/pdf/10.1145/3805773.3806640)
ハードウェアの危険性という観点からクラウドの安全性を検証し、障害（Hazard）のパターンを網羅する。
面白そう。

*[Augment Mutual TLS Authentication with HW Rooted Identity [ACM SecDev26]](https://dl.acm.org/doi/pdf/10.1145/3805773.3806639)
次期IPMIでRedfishの脆弱性CVE-2024-54085はサーバ管理で深刻である。
パスワードの代わりに、ハードウェアを信頼の起点（Root of Trust）とする証明書ベースの相互TLS認証。DICE（Device Identifier Composition Engine）方式のID生成と最小限の運用者向けPKI（公開鍵基盤）を基盤とする。
ゼロタッチ・エンロールメント（自動登録）の仕組みを活用することで、ラックのプロビジョニングや修理後のデバイス再導入の工程を簡素化。
短い論文だが面白い。著者はMicrosoft所属。

*[Software-defined SEV for Confidential VMs Based on the Delegation Architecture in RISC-V [HAP26]](https://www.ksl.ci.kyutech.ac.jp/papers/2026/ma2shita-hap2026.pdf)
小規模で信頼されたソフトウェアモジュールと最小限のハードウェア拡張を用いてCVM向けの委任型アーキテクチャを実現する、Software-defined SEV（SD-SEV）を提案。RISC-Vで実装。

*[Can We Construct an Identity List Resistant to Malware Compromise? [Advanced Information Networking and Applications(AINA 2026)]](https://link.springer.com/chapter/10.1007/978-3-032-23311-0_1)
筑波大の表先生の単独著者論文。Intel TDXを活用。
ID登録サーバーがマルウェアに侵害された場合でも個人情報を正しく登録できるID登録システムを提案。
eIDハードウェアとTEEを信頼のアンカーとして使用し、eIDハードウェアによる認証からデータベース（DB）への登録まで信頼チェーンを構築。

*[Confidential data anonymisation using trusted execution environments [IEEE Access 2026]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11592331)
匿名化処理自体を外部委託するのにSGXを活用する話。
Gramine Shielded Containers (GSC)を活用。
日立製作所の論文。

*[RemOTA: Remote attestation for detecting use-after-free in low-power microcontrollers [Computers & Security 26]](https://www.sciencedirect.com/science/article/abs/pii/S0167404826002051)
マイクロコントローラ(Arm Cortex-M)における動的メモリ割り当てと使用をキャプチャし、解放後使用エラーの検出を可能にする、Remote AttestaionであるRemOTA

*[Efficient Revocable Attribute-Based Encryption with Intel SGX [Chinese Journal of Electronics 26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11595436)
まず、Chinese Journal of ElectronicsがIEEE Exploreに掲載されているので驚いた。
内容はIntel Software Guard Extensions (SGX) 向けに設計された、格子ベースかつ権限取り消し可能な暗号文ポリシーABE方式である「TR-ABE（Trusted Environment Revocable ABE）」を提案。

*[TComEC: Trusted Communication Scheme for Edge Computing Using TEE and TPM [IEEE Computer Supported Cooperative Work in Design (CSCWD26)]](https://ieeexplore.ieee.org/abstract/document/11581592)
エッジサーバーのTEE(AMD SEV)とエンドデバイスのトラステッドプラットフォームモジュール（TPM）を統合した信頼できるチャネル方式を提案。


### 2026/07/04
*[Implement Kubernetes Pod-Level Remote Attestation for Confidential Workloads on dstack [arXiv26]](https://arxiv.org/abs/2606.03323)
通常はConfidential Containers (CoCo) にゲストOSスタックのみを証明する「VMごとに1つのPod」でオーバーヘッドが大きい。
これを改善するためにIntel TDXの複数のPodが単一のConfidential VMを共有するが、それぞれが独立したハードウェアで裏付けられたID証明を保持できるようにする提案。
動的なPod ID（pod_uid、pod_spec_hash、workload_id）はTDX Quoteのreport_dataフィールドに埋め込まれ、リクエストごとにハードウェアによって署名する。

*[GroupTEE: Efficient Group-Oriented Secure Channel Establishment for TEEs [International Conference on Computational Science (ICSS26)]](https://link.springer.com/chapter/10.1007/978-3-032-29921-5_17)
相互に信頼していないエンクレーブ間でグループ指向の安全なチャネルを確立するGroupTEEの提案。

*[Unprivileged Topology Certificates for Cloud GPU Attestation [arXiv26]](https://arxiv.org/pdf/2606.24934)
GPUの性能をFingerprintとするAttestationらしい。
ベンダーの秘密鍵を必要とせずに、クラウドGPUの同一性、ハードウェアクラス、および大まかな設置場所を検証。
Attestationが信頼できるかは置いておいて、面白い提案。

*[CoTrust: Privacy-Preserving Collaboration Between Large and Small Language Models in Trusted Execution Environments [ACL26]](https://aclanthology.org/2026.findings-acl.1078.pdf)
LLMをTEE内にすべて置くことはプライバシーから重要がだコストが大きい。
TEE内でLLMとSLM（小規模言語モデル）を組み合わせるプライバシー保護型の協調推論フレームワーク CoTrust の提案。

### 2026/06/27
*[GEnclave: User/Kernel-Level Enclave within Confidential VMs[JIP26]](https://www.jstage.jst.go.jp/article/ipsjjip/34/0/34_514/_pdf)
コンフィデンシャルVMでもゲストOSは通常なのでアプリを守る必要がある。このため、cVM内部での分離(intra-VM isolation)によってゲストOSから保護できるGEnclaveを提案。
実装にはAMD EPYCプロセッサの仮想マシン特権レベル(VMPL: Virtual Machine Privilege Leve)を活用。
慶応の畑さん、石黒さん、河野先生

*[Bilateral-verifiable and robust secure aggregation via TEE for asynchronous federated learning [Journal of Information Security and Applications 2026]](https://www.sciencedirect.com/science/article/abs/pii/S2214212626001729)
セキュアな集約プロトコルは連合学習におけるプライバシー保護を大幅に強化するが、ビザンチン障害に対するシステムの耐性を制限する。
TEE内でワンパスの安全な集約を実現し、ビザンチン障害検出メカニズムを組み込む方式提案。

*[ENVOT: Attestation of IoT Swarms for Anomalies Using ENsemble Classifier and VOTing Mechanism [IEEE Open Journal of the Computer Society 2026]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11563635)
Swarm Attestationの論文。メモリ負荷を減らす提案。
250台のデバイスで評価。

*[Bifrost: Hybrid TEE-FHE Inference for Privacy-Preserving Transformer and LLM Serving [arXiv26]](https://arxiv.org/pdf/2606.17421)
クラウドホスト型LLMは機密性に問題あり。
End-to-EndのTEE(Intel TDX)内のLLMでFHEを採用するBifrostの提案。

*[SwarmIT: Turn Your Collection of Robots into a Robust and Programmable Swarm Testbed [ DCOSS-IoT 2026]](https://inria.hal.science/hal-05661394/document)
ARM TrustZone for Cortex-Mを活用したロボット制御。
一方のコアでユーザーアプリケーションを実行し、もう一方のコアをSwarmITが使用してテストベッドのバックエンドと無線通信を行い、ユーザーとの接続を常時維持。
Swarmとあるがattestationではない。

*[A systematic survey of side-channel attack surfaces in Intel TDX [Computers & Security 26]](https://www.sciencedirect.com/science/article/abs/pii/S0167404826002002)
Intel TDXへのサイドチャネル攻撃サーベイ。
3つの解析フレームワーク　PCAモデルの提案。
P: Observation Primitive
C: C: Leakage Channel
A: Observability Amplification

*[Bridging Trust and Efficiency: TEE-Accelerated Nonlinear Evaluation in Multiparty Computing [IEEE ISCAS26]](https://ieeexplore.ieee.org/abstract/document/11561937)
現在の MPC システムはオブリビアストランスファー (OT) や Beaverトリプルなどの通信集約型のプリミティブに依存しており計算能力が限られる。
TEEを活用してセキュリティオーバーヘッドを最適化する。

*[WasmStone: Enabling Transparent Execution of Standalone WebAssembly Applications in Keystone [ARES26]](https://hal.science/hal-05663708/)
WebAssembly (Wasm) とオープンソースの RISC-V Trusted Execution Environment (TEE) フレームワークである Keystone を組み合わせた、新しいセキュアな抽象化レイヤーの提案。
VisionFive 2でKeystoneが走るのかな？

*[Hares: A Framework for Transparent and Cross-Architecture Enclave Offloading [Middleware26]](https://ssrg.ece.vt.edu/papers/middleware26.pdf)
TEE機能を持たない組み込みデバイスにTEEを利用可能にする”Hares”の提案。
サーバー上のリモートTEEへ透過的にオフロードすることを可能にする。
Open EnclaveやIntel SGXといった既存のTEE SDKとの互換性あり。
ソースコード https://github.com/ssrg-vt/hares

*[COKEMON: Configurable Kernel Monitoring by Decoupling Isolation [USENIX Sec26]](https://www.shwetashinde.org/publications/cokemon_usenix26.pdf)
LinuxのようなモノリシックOSは、セキュリティ上の脆弱性の影響を受けやすい。５つの特徴を考慮して、「隔離の強制」と「監視機能の管理」を切り離すCOKEMONの提案。Arm CCAをベースの開発。
1) selective permissions
2) non-privileged management
3) static isolation boundaries
4) architecturally-supported atomic switching
5) device support
ETHのShinde先生の論文。
ソースコード(まだ無い) https://cokemon-sectrs.github.io/

*[Secure Smart Energy Forecasting with SGX-Protected Federated Learning [ACM Sustainability Week '26]](https://dl.acm.org/doi/full/10.1145/3765611.3815135)
スマートメーターから電力消費でプライバシーが侵害できる。
SGXをベースとしたプライバシー保護型のクロスデバイス連合学習システムを提案。

### 2026/06/20
*[Deduplication-while-Storage: A New Encrypted Deduplication Storage Paradigm [IEEE Transactions on Computers 2026]](https://ieeexplore.ieee.org/abstract/document/11554977)
暗号化されたデータ重複排除。
Intel SGXを利用するシールドストレージシステムであるSGX-DwS (deduplication-while-storage)を提案。

*[An OpenSSL Engine for Secure and Transparent Offloading of Cryptographic Operations to OP-TEE in Embedded IoT Platforms [IEEE Internet of Things Journal 2026]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11556238)
OpenSSLは完全にユーザー空間で実行されるため、暗号鍵や中間データが、OSの侵害や特権マルウェアの存在下で潜在的に危険にさらされる可能性がる。
暗号化処理を安全かつ透過的にArm Cortex-AのTrustZoneで動くOP-TEEにオフロードできるポータブルなOpenSSLエンジンを提案。

*[Modular Architecture for Interoperable and Continuous Remote Attestation [ACM SaT-CPS '26]](https://dl.acm.org/doi/abs/10.1145/3806008.3811706)
さまざまなアテステーション テクノロジーでデバイスを検証するための主要な原則を網羅する抽象的なアテステーションモデル提案。

*[LGT4CG: Lightweight GPU-TEE for cloud GPUs [Journal of Systems Architecture 26]](https://www.sciencedirect.com/science/article/pii/S1383762126002043)
dGPU 向けの軽量 GPU-TEE である LGT4CG を提案。
Phytium 2000-PlusプラットフォームにNVIDIA RTX 3090で実現。
TEEがTrustZoneなのか、CCAなのか分からない。

*[Di5Guise: 5G Privacy with vSIM [PETS26?]](https://arxiv.org/pdf/2606.16943)
現在のeSIMではeUICC識別子からなる固定のデバイスプロファイルと加入者プロファイルを永続的に紐付ける。携帯電話事業者の立場の攻撃者は、加入者のIDを単一のデバイスに関連付けてトレースが可能。
Di5GuiseはデバイスIDと加入者IDを分離することで、この相関関係を根本から断ち切る提案。
Di5Guiseでは仮想化されたSIMカードであるvSIMを提供。


### 2026/06/13
*[PS-UIE: Privilege-Separated Integrity Enforcement for User-Space Executable Objects in Confidential VM [arXiv26]](https://arxiv.org/abs/2606.04549)
AMD SEV-SNPのVMPLを活用する論文。
LinuxをVMPL1で実行し、それより高いVMPL0でユーザー空間実行可能オブジェクトの整合性を強制するアプローチ。
特権分離型ユーザー空間整合性強制 (PS-UIE: Privilege-Separated User-space Integrity Enforcement) を提案。

*[The RISC-V TEE Landscape: A Survey of Isolation Architectures, Extended Security Mechanisms and Open Research Challenges [International Congress on Human-Computer Interaction, Optimization and Robotic Applications (ICHORA26)]](https://ieeexplore.ieee.org/abstract/document/11537069)
RISC-V TEEのサーベイ。なぜこの会議？
この第2著者は
A Survey of RISC-V Secure Enclaves and Trusted Execution Environments [Electronics2025]
https://www.mdpi.com/2079-9292/14/21/4171
の筆頭でもある。
別のサーベイとしては
A Survey on RISC-V Security: Hardware and Architecture [arXiv26]
https://arxiv.org/abs/2606.04549
がある。

*[DIST-FL: Enhancing Security for TEE-based Aggregation in Federated Learning [arXiv26]](https://arxiv.org/pdf/2606.04899)
SGXへのrollback攻撃やI/O manipulationを悪用したFederated Learningへの攻撃紹介。ライアント選択やリプレイ集約を操作し、システムの堅牢性とプライバシーを侵害できることを示します。
対応にはFederated Learningにappend-only ledgerを追加するらしい。

*[AutoSecGPU: Lightweight GPU-TEE [ICT Systems Security and Privacy Protection(SEC 2026)]](https://link.springer.com/chapter/10.1007/978-3-032-27993-4_33)
NVIDIA RTX 3090 GPUを搭載したARMプラットフォーム上にAutoSecGPUのプロトタイプを実装。
TEEはTrustZoneがCCAかがAbstractでないのは残念。

*[TeeDAO: A Decentralized Autonomous Organization for Heterogeneous TEEs [arXiv26]](https://arxiv.org/pdf/2606.04912)
異種TEEを活用した分散型信頼システムに分散型プロアクティブ秘密共有（DPSS）およびセキュアマルチパーティ計算（MPC）適用したTeeDAOの提案。
TEEとしてはIntel SGX、TDX、およびHygon CSVで61ノードの大規模クラスを実現。

*[Implement Kubernetes Pod-Level Remote Attestation for Confidential Workloads on dstack [arXiv26]](https://arxiv.org/pdf/2606.03323)
Confidential Containers (CoCo) はゲストOSスタックのみを証明する「VMごとに1つのPod」という厳格なモデルを強制するため、コンテナレベルのIDは検証されず、VMごとのリソースオーバーヘッドが法外に高い。
複数のPodが単一のConfidential VMを共有しながら、それぞれが独立したハードウェアで裏付けられたID証明を保持できるようにすることで、Intel TDX上でPodレベルのリモート認証を可能にするKubernetesプラットフォームであるdstack-capsuleを提案。

*[CoCoRADE: Introducing Replay Protection for Data-at-Rest of Confidential Virtual Machines [AsiaCCS26]](https://dl.acm.org/doi/pdf/10.1145/3779208.3785385)
Confidential VM1ではディスクをFull Disk Encryption (FDE) とAuthenticated Disk Encryption (ADE) で守っているがリプレイ攻撃に対する保護を提供しないCoCoREDEの提案。
ConfidentialVMのFDEに鍵管理サービス（KMS）する
TKS (Trusted Key Store)の話は面白い。
githubソース
https://github.com/Fraunhofer-AISEC/CoCoRADE

*[Overseer: Enforcing fine-grained memory access control across execution environments [AsiaCCS26]](https://dl.acm.org/doi/pdf/10.1145/3779208.3807496)
TEEからREEはメモリアクセスが出来るのでBoomerang [NDSS17]やHPE [Horizontal Privilege Escalation]ができる。
この攻撃を防ぐためにTEEによる不正な物理メモリマッピングを防止する監視メカニズムであるOverseerの提案。

*[Sheriff: Arresting the Confused Deputy Undermining Ultra-low SWaP Device Trusted Execution Environments [AsiaCCS26]](https://dl.acm.org/doi/pdf/10.1145/3779208.3785277)
超小型・軽量・低消費電力（UlSWaP:Ultra-low Size, Weight, and Power。例:TI MSP430 processor）IoTデバイスにTEEが導入されているが、信頼できるソフトウェアを間接的な攻撃手段として利用する攻撃、すなわちConfused Deputy攻撃に対しては保護されていない。
セキュアメモリゾーンとの間のすべての（予期されるものと予期されないもの両方を含む）制御フローに、必須のイントロスペクションポイントを作成して監視するSheriffの提案。

*[Two-Way Confidential VMs (2cVM): Collaborative Confidential Computing for Mutually Distrustful Parties [IEEE Access 26]](https://arxiv.org/pdf/2606.10615)
2つのConfidentialVMを協調させる方式提案。
Attested Composition Agreementに興味あり。

*[OpenPCC: Open and Confidential LLM Serving on Commodity TEEs [arXiv26]](https://arxiv.org/pdf/2606.11145)
クラウド推論サービス（CIS）に送信されるデータには機密情報が含まれる。
Apple Private Cloud Compute（PCC）やGoogle Private AI Computeがあるが、ベンダー固有であるため、市販のTEEを使用するOpenPCCを提案。

*[NXT: Sharable Trusted Execution Environment for Multi-Tenant NPU Cluster [IEEE Trans. Computers 26]](https://ieeexplore.ieee.org/abstract/document/11553562)
複数のテナントがTEE-NPUクラスタを安全に共有できるようにする、ディスクリートNPU向けの新しいTEEであるNXT（NPU eXtension for Trust）の提案。
gem5 シミュレータで評価



### 2026/06/06
*[AnBridge: Protecting On-Device AI with Android Virtualization Framework [DSN26]](https://engineering.purdue.edu/dcsl/publications/papers/2026/anbridge-dsn26.pdf)
AndroidはAndroid Host を信頼しないpVM (protected VM)の作成を可能にするが、新しいプログラミングモデルのため、今までのコードがそのまま使えない。
このため、既存のAndroidデバイス上AIコードをpVMへ移行するプロセスを簡素化するために、新しいpVMプログラミングモデルと関連する通信ミドルウェアを提案。

*[Cocktail Security Scheme for Patching the Bus Vulnerability of Chiplet ICs [VLSI Symposium on Technology, Systems and Applications (VLSI TSA26)]](https://ieeexplore.ieee.org/abstract/document/11528052)
ChipletベースのICでは、通信バス配線が組み立て時にセキュリティ攻撃にさらされる。
このため、SoC内部の機密情報は、TrustZoneとTriviumおよびGrain-128aの2つの軽量ストリーム暗号アルゴリズムで保護。

*[Understanding the Performance Implications of Oblivious RAM (ORAM) [International Symposium on Performance Analysis of Systems and Software (ISPASS26)]](https://ieeexplore.ieee.org/abstract/document/11527246)
TEE内のアクセスパターンを解析されないようにOblivious RAM (ORAM)が使われるが、その性質がよく理解されていない。
TEE用のORAM Benchmarkの提案。10 のベンチマークにわたって、7 つの基本的な ORAM スキームのパフォーマンスを分析。

*[Protecting On-Device AI Inference: A Systematic Review of Attacks and Defence Mechanisms [arXiv26]](https://arxiv.org/pdf/2605.29450)
AIに対する攻撃として、①知的財産の窃取、②敵対的攻撃、③データのプライバシー侵害、などがある。
これを防御するのにトラステッド実行環境（TEE）、準同型暗号化、難読化、差分プライバシーなどがどのように使わているかの包括的調査。

*[CELLM: Confidential and Efficient Lightweight LLM Inference in TEEs [International Symposium on Quality Electronic Design (ISQED26)]](https://ieeexplore.ieee.org/abstract/document/11534707)
Intel Trust Domain Extensions (TDX) を使用してTEE 対応環境で軽量 LLMを評価。
LLM モデルのメモリ使用量を分析してプライベートメモリの割り当てをガイドし、CPU のみ、CPU-GPU ハイブリッド、および TEE ベースの設定間でトークン/秒 (TPS) を比較。

*[Formal Verification of Secure Encrypted Virtualization [arXiv26]](https://arxiv.org/pdf/2606.01381)
AMD SEV（Secure Encrypted Virtualization）の仕様を設計レベルと属性レベルで抽象化し、数学的モデルを用いて厳密な検証。
悪意のあるハイパーバイザが存在する場合でもデータやコードが保護されるかを分析。

*[TrustSearch: Toward Secure and Efficient Reverse Image Search via SGX [IEEE Transactions on Information Forensics and Security 2026]](https://ieeexplore.ieee.org/abstract/document/11536867)
画像の機密性を保護するだけでなく、類似する既存の保存画像を識別する逆画像検索は暗号技術だけでは難しい。
Intel SGXのEnclave内で逆画像検索を実現する方式提案。

### 2026/05/30
*[Towards a Formal Verification of the Bao Hypervisor [Foundations and Practice of Security(FPS 2025)]](https://link.springer.com/chapter/10.1007/978-3-032-20018-1_9)
静的分割ハイパーバイザーであるBaoの形式検証論文。
BaoはArm 32/64やRISC-V 32/64に対応している。
https://github.com/bao-project/bao-hypervisor

*[Palladium: Guarding Neural Network Training with Confidential Computing [IEEE Trans. on Dependable and Secure Computing 2026]](https://ieeexplore.ieee.org/abstract/document/11524063)
SGXでニューラルネットの学習を守る研究。
Core i7-10700 2.90 のSGXを使っているのが気になる。なぜ古くてメモリが少ないTEEでニューラルネットするのかな。

*[Deep Learning-Driven Trust Management Model for Secure Cloud Computing with Virtual Trusted Platform Modules (vTPMs) and Software Guard Extensions (SGX) Integration [IEEE Research Methodologies in Knowledge Management, Artificial Intelligence and Telecommunication Engineering (RMKMATE2026)]](https://ieeexplore.ieee.org/abstract/document/11518674)
SGXとvTPMの統合には興味あり。深層学習と関係するのだろう？

*[Polars inside Intel SGX2 Enclaves: An Empirical Study of Confidential Analytical Query Processing [arXiv26]](https://arxiv.org/pdf/2605.21797)
Azure Blob Storageを搭載したTPC-H SF30上でGramineを介してIntel SGX2エンクレーブ内で動作するArrowネイティブのDataFrameエンジンであるPolars。
ライバルはDuckDB-SGX2

*[Automated Repair of TEE Partitioning Issues via DSL-Guided and LLM-Assisted Patching [arXiv26]](https://arxiv.org/pdf/2605.22087)
TEEアプリケーションにおける不適切なパーティショニング問題を自動的に修復するフレームワークであるTEERepair の提案。
TrustZone OP-TEEベースらしい。
これ面白そう。
githubソースコード
https://github.com/CharlieMCY/TEERepair

*[Finding Missing Input Validation in TEEs via LLM-Assisted Symbolic Execution [IEEE FORGE 26]](https://arxiv.org/pdf/2605.22058)
TEEアプリケーションにおける入力検証の欠落問題を検出する、大規模言語モデル（LLM）支援型の新しいシンボリック実行フレームワークであるSymTEE。
githubソース
https://github.com/CharlieMCY/SymTEE
これはTEERepairと同じ筆者。

*[TzPy: Python Runtime for Edge Code Deployment on TrustZone [ACM Trans. Embedd. Comput. Syst.2026]](https://dl.acm.org/doi/pdf/10.1145/3817117)
ARM TrustZone上でのセキュアなエッジコード展開のために設計されたPythonランタイムであるTzPy。
展開されたPythonコードの静的整合性と、制御低トレースによるランタイム制御低の両方を検証するリモートアテステーションもある。

*[Poster: RICe: Runtime Integrity for Containers leveraging eBPF and IMA Appraisal [IEEE S&P 2026]](https://www.ieee-security.org/TC/SP2026/downloads/posters/sp2026posters-final35.pdf)
eBPFとIMA評価を活用したコンテナ向けランタイム整合性 RICe の提案。

*[The Hardware Isolation Gap: A Systematic Survey of BitLocker Forensics in the TPM 2.0 Era [Electronics 2026]](https://www.mdpi.com/2079-9292/15/9/1959)
BitLockerとTPMの18年間にわたる攻撃ベクトル（2006年～2025年）を詳細に分析。
面白そう。

*[Resolving Conflicts Between RTOS Timekeeping and Uninterruptable Trusted Computing [arXiv26]](https://arxiv.org/abs/2604.24277)
ARM TrustZone-MのRTOSでは独自の時間概念（時刻保持）を進めるために定期的な割り込み（SysTick）に依存しているが、TEE側ではこの処理ができない。
これを解決する提案。

*[Shielded but Lightweight: Building Practical Confidential Containers with ARM CCA [arXiv26]](https://arxiv.org/pdf/2605.26018)
Arm CCA(Confidential Compute Architecture)をベースとした軽量な機密コンテナランタイムであるFasco。

*[Approaches for Running WebAssembly Across the Computing Continuum with GPU-Backed TEEs [Advanced Information Networking and Applications(AINA 2026)]](https://link.springer.com/chapter/10.1007/978-3-032-23335-6_29)
CPU TEE のリモートアテステーションと NVIDIA GPU TEE　(H100) リモートアテステーションを統合し、仮想マシンとアクセラレータ間で信頼の連続チェーンを可能にする WebAssembly ベースのアーキテクチャを設計

*[KingsGuard: Enclave Data Protection Under Real-World TEE Vulnerabilities [CCS ’26]](https://arxiv.org/abs/2605.00613)
エンクレーブ内での機密データの伝播を体系的に監視および制御する新しいTEE設計であるKingsGuard。
データフロー追跡とチェックを強制。
RISC-Vプロセッサ上で実装だが、TEEのアーキテクチャはオリジナルらしい。KeystonでもCoVEでもない。


### 2026/05/23
*[BREAKFAST: Confused Deputy Attack on Infinity Fabric to Break AMD SEV-SNP [IEEE S&P 26]](https://xca-attacks.github.io/breakfast/breakfast_oakland26.pdf)
 IEEE S&P 26 Distinguished Paper Award. 
AMD SEV-SNPは信頼できるコプロセッサPSP(Platform Security Processor)が本来必要のないメモリ操作に対しても特権的なセキュリティ属性を伝播させてしまう脆弱性を使った攻撃。
ソースソードはgithubにある。https://xca-attacks.github.io/breakfast/ 
この論文はUSENIX Sec 2026のFABRICKED: Misconfiguring Infinity Fabric to Break AMD SEV-SNPとも関連あり。
https://xca-attacks.github.io/fabricked/
両方ともETH ZurichのShweta Shinde研究室。

*[On the Feasibility of Deploying Lattice-Based PQC in ARM TrustZone TEEs: A Systematic Vulnerability Assessment [ICISC 2025]](https://link.springer.com/chapter/10.1007/978-981-95-8034-7_8)
Dilithium-3 と Kyber-768 を既存の TEE アーキテクチャに統合すると重大な脆弱性が生じることを実証らしい。
拒否サンプリングによる署名操作ごとの0.192ビットのリークにより、50,000回の観測で鍵の復元が可能とあるが、これがTEEとどう関係するのは理解できない。

*[EBCC: Enclave-Backed Confidential Containers via OCI-Compatible Runtime Integration [arXiv26]](https://arxiv.org/pdf/2605.13676)
Confidential Containerを管理するための OCI 互換ランタイムアーキテクチャである EBCC（Enclave-Backed Confidential Containers）の提案。
RISC-V Keystone バックエンド上で EBCC を実装。

*[Insecure Despite Proven Updated: Extracting the Root VCEK Seed on EPYC Milan via a Software-Only Attack [arXiv26]](https://arxiv.org/pdf/2605.12990)
AMD SEV-SNPのe AMD Secure Processor (ASP)上でコード実行を実現するMilanLaunchy攻撃の論文。
本来はベンダーロックされたプラットフォームセキュアブート（PSB）のバイパスする。
Attestationの証明で使うVECK Seedを盗むことが出来る。
github https://github.com/muyan29/MilanLaunchy

*[Towards Secure and Efficient Driver Support for Embedded TEE Systems [IEEE Trans on Dependable and Secure Computing 2026]](https://ieeexplore.ieee.org/abstract/document/11520890)
Arm TrustZoneをベースにTEEドライバとREEドライバのペアを生成し、連携させることで、安全かつ効率的なTEEドライバサポートを実現するツインドライバアプローチを提案。

*[FISEL: Isolate and secure processes from privileged attackers using eBPF and Linux Security Modules [2026]](https://hal.science/hal-05621816/document)
従来のSandboxは悪意のあるアプリを隔離するものに対して、TEEなどは悪意のあるシステムからアプリを守るので reverse sandbox と定義。
提案するFISELではソフトウェアベースのreverse sandboxを提案。
LinuxのeBPF技術とLinux Security Module (LSM) を用いて厳格なアクセス制御を提供する。

*[SoK: All You Ever Wanted to Know About Bootloader Security But Were Afraid to Ask [IEEE S&P 2026]](https://machiry.github.io/files/soksp2026.pdf)
ブートローダのSoK論文。EDKII, CoreBoot, GRUB, U-Boot, MCUboot, SeaBios, Windows Boot Manageなどが挙がっていて面白そう。
githubにBootloader Collectionがある。
https://github.com/BreakingBoot/oss-bootloaders　

*[TEE. fail: Breaking Trusted Execution Environments via Memory Bus Interposition [IEEE S&P Poser2026]](https://www.ieee-security.org/TC/SP2026/downloads/posters/sp2026posters-final75.pdf)
TEEに関する3つの疑問。
最新のTEEハードウェアに対する物理攻撃の真のコストはどれくらいか？
このような攻撃は低予算のアマチュアでも実行可能か？
もし可能であれば、どのようにすれば最善の防御策となるか？


### 2026/05/16
*[When Agents Handle Secrets: A Survey of Confidential Computing for Agentic AI [arXiv2026]](https://arxiv.org/pdf/2605.03213)
エージェント型AIのためのConfidential Comutingのサーベイ論文。
対象TEEはIntel SGX、Intel TDX、AMD SEV-SNP、ARM TrustZone、ARM CCA、NVIDIA H100など。
防御技術の比較が面白い。
TEESlice [ACM Trans Software Engineering and Methodology 25], CMIF [DASFAA 25], TEECHAT [ICML 25], Omega [arXiv25], AttestMCP [arXiv26], CAEC [arXv25], BlockA2A [arXiv25] 学習と推論で使われるCCをサーベイし直して欲しいぞ。

*[A Systematic Literature Review on the Taxonomy of Ransomware Attacks[Frontiers in Computer Science and Artificial Intelligence 26]](https://al-kindipublisher.com/index.php/fcsai/article/view/12571/11320)
ランサムウェアのサーベイ論文。
分類図を作って欲しい。

*[Securing ATM Transactions: Integrating Cryptographic Protocols and AI-Enhanced Approaches [ World Conference on Computational Science and Technology (WcCST26)]](https://ieeexplore.ieee.org/abstract/document/11496156)
ATMの脆弱性を掘り下げ、暗号とAIを融合させてデータ保護を強化する安全なATMフレームワークを設計する。
ATMの現状は公開されないので興味あり。

*[Constraining Host-Level Abuse in Self-Hosted Computer-Use Agents via TEE-Backed Isolation [arXiv26]](https://arxiv.org/pdf/2605.06393)
OpenClawなど、自己ホスト型コンピュータ利用エージェント(Self-hosted computer-use agents :SHCUAs)はコマンドを直接実行できて危険。
本論文では各自実行環境のTEEを使った操作モデルをIntel TDXとOpenClawを使って評価。

*[TIRA: Task-Based Intermittent Remote Attestation [SenSys26]](https://dl.acm.org/doi/full/10.1145/3774906.3802751)
起動時の静的認証(static attestation)とタスク遷移時の動的認証(dynamic attestation)を提供する初のリモート認証フレームワーク。
TI MSP430ベースのプラットフォーム上でフレームワークを実装。

*[CCX: Enabling Unmodified Intel SGX Applications on Arm CCA[arXiv26]](https://arxiv.org/pdf/2605.07548)
ソースコードの変更なしに既存のSGXアプリケーションをArm CCA上で実行できるようにするフレームワークであるCCXの設計と実装。githubでソースあり。
CCX Functional QEMU Prototype 
https://github.com/ma-schulze/ccx  
CCX Performance Prototype 
https://github.com/ma-schulze/ccx_nitrogen8m

*[FISEL: Isolate and secure processes from privileged　attackers using eBPF [COMPSAC26]](https://hal.science/hal-05616332/document)
LinuxのeBPFをArm TrustZone内で安全に実行する提案。
類似研究B-Box [USENIX Sec 24]
B-Boxはソースあり。
https://gitlab.com/brown-ssl/beebox

*[EquiLink Bridge: A Semi-Custodial Approach to Cross-Chain Transactions via TEE [IEEE Transactions on Services Computing 26]](https://ljiao.github.io/papers/tsc26-tee.pdf)
現在のブロックチェーンはカストディアル型と非カストディアル型に分けられるが、それぞれで長短がある。
Intel SGXをTEEとして活用して両方の利点を組み合わせたセミカストディアル型ブリッジであるEquiLinkを提案。
github https://github.com/Stdwill/EquiLink-bridge

*[Evolution of Remote Attestation: A Systematic Literature Review of Post-2020 Approaches [4th International Workshop on Trends in Digital Identity 2026]](https://seclab.cs.hm.edu/assets/pdf/fw-rea-2026.pdf)
Remote Attestationのサーベイ。
TEEやTPMなど対象に分かれてのサーベイも欲しい。

*[The role of Remote Attestation in CRA compliance: don't just claim it, prove it [2026]](https://biblio.ugent.be/publication/01KRGJ9SHJ935Y5DQWJ82174RS)
欧州のサイバーレジリエンス法（CRA）が求めるデータやシステムの完全性保護で、リモートアテステーション（遠隔検証）を用いて客観的に証明することの重要性を説明。


### 2026/05/09
*[AgenTEE: Confidential LLM Agent Execution on Edge Devices]](European Workshop on Machine Learning and Systems. 2026)
https://dl.acm.org/doi/pdf/10.1145/3805621.3807660
低レイテンシとユーザープライバシー向上のためエッジデバイス上で直接AI Agentを実行するため、Arm CCAを使う提案。
Arm CCAがスマホ等に入ることが予想できる論文。

*[Privacy-Preserving and Scalable Verification via Zero-Knowledge Proofs for Client-Side Programmable Execution [IEEE Computer Supported Cooperative Work in Design 26]](https://fyust.edu.cn/gjhyqk/cscwd2026/papers/paper_766.pdf)
Clinet側のプログラムが意図した通り実行しているかにゼロ知識簡潔非対話型を適用し、再実行やコード開示なしに信頼できる検証。
Execution CorrectnessのためのZKP。

*[BLUEPRINT, BOOTSTRAP, AND BRIDGE: A SECURITY LOOK AT NVIDIA GPU CONFIDENTIAL COMPUTING [MLSys2026]](https://gzs715.github.io/pubs/GPUCC_MLSYS26.pdf)
VIDIA GPU Confidential Computing (GPU-CC) の解説。
GPU内のCPUの解説が良い。Foundation Security Processor (FSP)やGPU System Processor (GSP)など普段は見えないところ。
Attestationの解説もある。
著者らは
NVIDIA GPU Confidential Computing Demystified [arXiv25]
https://arxiv.org/html/2507.02770v1
も執筆。NvidiaのGPU中身の解説。お勧め！

*[Keystone-Vault: Hardware-Assisted Efficient Intra-Enclave Isolation for RISC-V TEEs [IEEE Trans. Comp 2026]](https://ieeexplore.ieee.org/abstract/document/11506026)
RISC-V Keystone Enclave内でのきめ細かな分離を可能にするKeystone-Vaultを提案。Donkyメモリ保護キーメカニズムを再実装。
Donky memory protectionはUSENIX Sec20論文。
https://www.usenix.org/conference/usenixsecurity20/presentation/schrammel

*[KingsGuard: Enclave Data Protection Under Real-World TEE Vulnerabilities [CCS26]](https://arxiv.org/pdf/2605.00613)
エンクレーブ内での機密データの伝播を体系的に監視および制御する新しいTEE設計であるKINGSGUARDを提案。
ハードウェアにおけるきめ細かなデータフロー追跡とチェックを強制することで、機密データがエンクレーブ境界から漏洩しないことを保証。
実装はRISC-V  Shakti-Cをベース。

*[Characterizing Trust Boundary Vulnerabilities in TEE Container Systems: An Empirical Study [ACM FSE26]](https://users.cs.duke.edu/~dz132/pub/fse26.pdf)
TEE containersの体系的な評価を可能にするため、分離境界を正確に検証・ベンチマークする自動アナライザー「TBouncer」を開発。
OSインタフェース、暗号化I/O、オーケストレーション層という3つの主要な信頼境界を定義し、GramineやOcclum、CoCoといった主要なシステムを検証。

### 2026/05/02
*[Keystone with Linux PREEMPT_RT: Real-Time Enclaves on RISC-V? [SysTex26]](https://dl.acm.org/doi/epdf/10.1145/3805690.3805735)
RISC-VのTEEであるKeystoneでLinuxのリアルタイムスケジューリングが影響するかの話。リアルタイムプロセスが一つだと問題がないが、複数だと問題が出るようだ。
githubにはHiFive Unmatched Rev. Bで有効なイメージファイルがある。
https://github.com/ReSP-Lab/2026-systex-keystone-rt-linux

*[Mind the Gap: Where TEE Attestations Fall Short and Why We Need Proof of Cloud [SysTex26]](https://systex-workshop.github.io/2026/papers/systex26-paper66.pdf)
TEEがクラウドで実行されていることを証明するクラウド証明（Proof of Cloud）の比較。対象は二つ。
IntelのPlatform Ownership Endorsement(POE) [Intel 25]
FlashbotsのData Center Execution Assurance (DCEA) [arXiv25]

*[On Attestation Dilution [SysTex26]](https://systex-workshop.github.io/2026/papers/systex26-paper24.pdf)
アテステーション希釈(Attestation Dilution)
アテステーションではバイナリのハッシュを含むがクローズドソフトでは中身は保証できない。
ユーザが検証できないアテステーションの数を希釈とする。Arm CCAを例にして面白い。
要素は下記。
Application Processor (AP) 
RMMRuntime Security Engine (RSE)
System Control Processor (SCP)
Configuration

*[UncoreBleed: AEX-Free, High-Resolution, and Low-Noise Side-Channel Attacks on SGX Enclaved Execution [USENIX Sec26]](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_chen-decheng.pdf)
コア外(uncore)のPMC(Performance Monitoring Counter)を使ったSGX Enclaveへのサイドチャネル攻撃。
TLBlur [USENIX Sec25]との比較が面白い。
https://github.com/TLBlur-SGX/tlblur
Authorの一人はBlackHat Asiaで我々の発表に興味を持った人だ。

*[Breaking Isolation: Last-level Cache Side-Channel Attacks on AWS Nitro Enclaves [SysTex26]](https://dl.acm.org/doi/epdf/10.1145/3805690.3805729)
Nitro Enclaves は専用CPUコアを使用し、Nitroハイパーバイザを介してメモリ分離を強制することで他のインスタンスとの共有キャッシュはないとされるが、AWS EC2 VMとエンクレーブがLLCを共有していることを示し、エンクレーブのアクティビティを実用的に監視できることを実証した

*[TrEEStealer: Stealing Decision Trees via Enclave Side Channels [arXiv26]](https://arxiv.org/pdf/2604.18716)
Intel SGXで保護された機械学習のDecision Trees (DT)を盗むための高精度抽出攻撃 TrEEStealer。
SEV-Stepフレームワークとパフォーマンスカウンタを用いた先行研究を踏襲。
OpenCV、mlpack、emlearnに対応する脆弱性を発見。
githubには何もない。
https://github.com/UzL-ITS/TrEEStealer

*[StepOverflow: PMC Overflows on AMD SEV [SysTex26]](https://dl.acm.org/doi/abs/10.1145/3805690.3805727)
AMD SEV-SNP のPerformance Monitoring Counter(PMC) のオーバーフローを利用するサイドチャネル攻撃を実証。

*[TAT: Attesting Trajectory Integrity of Industrial Robotic Arms [USENIX Sec26]](https://www.usenix.org/conference/usenixsecurity26/presentation/yao)
論文が当日にならないと公開されないUSENIX Sec論文。
産業用ロボットアームの動作が意図した経路に沿っていることを保証する軌道整合性（Trajectory Integrity）

*[Plug'n'Trust: Fine-Grained USB Device Isolation for ARM TrustZone [International Conference on Information Systems Security and Privacy (CISSP26)]](https://www.scitepress.org/Papers/2026/142499/142499.pdf)
通常のTrustZoneでは個々のUSBデバイスの制御ができない問題を解決。
TusbEE はTrustZone内に最小限の信頼できる USB ドライバを実装し、標準の xHCI USB ホスト コントローラと直接やり取りできるようする。ドライバはバスをきめ細かく制御し、TEEが割り当てたUSBデバイスを残りの非セキュアな周辺機器から分離。
TusbEEがUSB 3.0デバイスにおいて、最大22.7%のパフォーマンスオーバーヘッドで実用的なUSBデバイス分離を実現することが実証。
面白いがRaspberry Pi4で実装などちょっと不思議なところがある。

*[DistShield: Distribution Preserving Model Obfuscation for Real-Time TEE-Shielded Secure Inference on IoT devices [IEEE IoT Journal 26]](https://ieeexplore.ieee.org/abstract/document/11493442)
IoTにおけるオンデバイス推論はネットワーク遅延などのメリットがある一方で、モデル盗難のリスクがある。
その解決策として重要なパラメータを難読化し、TEEで難読化解除キーを保護する方法があるが、分布異常から推論が可能。
分布を維持する難読化で対処するDistShieldの提案。

*[Research on a realtime detection scheme for trusted computing architecture of ARM-Linux-based localization-oriented devices [International Conference on Computer Application and Information Security (ICCAIS 2025)]](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14170/141701Q/Research-on-a-realtime-detection-scheme-for-trusted-computing-architecture/10.1117/12.3109274.pdf)
TPMベースのIMA(Integrity Measurement Architecture)ではなく、
中国のTrusted Cryptography Modules (TCM)ベースのLightweight Trust Measurement (LTM)を使った
Lightweight Real-time Trusted Detection (LRTD)
OSも中国製LinuxであるKylinosを使っている。
ICCAISは中国系の国際会議？
https://www.iccaise.com/

*[TrustSeed: Lightweight Attestation Protocol for Ensuring LLM Integrity [DATE26]](https://past.date-conference.com/proceedings-archive/2026/DATA/1124.pdf)
LLMの完全性を保証するTrustSeed。
TEEを使っているようで実装もNvidia JetsonやAMD Ryzen とあるが、何のCPUのTEEを使ってるか書いてない。
良く査読が通ったと思う。

*[SoK: The Cyber Attack Surface of Unmanned Vehicles (UxVs) [IEEE Euro SP 26]](https://www.researchgate.net/profile/Alessandro-Cantelli-Forti-2/publication/404081368_SoK_The_Cyber_Attack_Surface_of_Unmanned_Vehicles_UxVs/links/69e8dd21f8b7442ba1a15536/SoK-The-Cyber-Attack-Surface-of-Unmanned-Vehicles-UxVs.pdf)
ドローンに対するサイバー攻撃サーベイ論文。
起動時にAttestationする話は興味あり

*[SKernel: An Elastic and Efficient Secure Container System at Scale with a Split-Kernel Architecture [EuroSys26]](https://dl.acm.org/doi/epdf/10.1145/3767295.3769332)
セキュアコンテナシステムであるSKernel。
SKernelはゲストカーネルを
SKernel-R（ホストとの連携によるリソース管理）とSKernel-D（ホストの関与なしに高性能なI/O操作を実行）の2つのコンポーネントに分離。
SKernel-Vは軽量ハイパーバイザーとしてSKernel-Rに対応する。

*[Pyramid: A Secure, Resource-Efficient, and Pluggable Kubernetes for Multi-Tenancy [EuroSys 26]](https://dl.acm.org/doi/abs/10.1145/3767295.3769324)
TEE(ADM SEV-SNP)とKubernetes(k8s)を組み合わせた
プラグイン可能なコンテナオーケストレーションシステム「Pyramid」の提案。
shadow Podは実際のPodから機密情報を除去した「脱感作（desensitized）」されたオブジェクトに興味あり。

*[TrustWeave: Integrity Measurement and Attestation For Multi-Cloud LLMs [EuroSys26]](https://dl.acm.org/doi/abs/10.1145/3767295.3803586)
通常Linux IMA(Integrity Measurement Architecture)ではTPMにMeasurementを記録するが、TrustWeaveはIntel TDX が提供するRTMR (Runtime Measurement Register)に記録する。面白い！
更にマルチクラウドのLLMに適用している。

*[TEE-based On-demand Key Distribution for Hierarchical In-Vehicle Zonal Architecture [DATE26]](https://past.date-conference.com/proceedings-archive/2026/DATA/649.pdf)
現在の車では階層型ゾーンE/Eアーキテクチャになっているが、中央コンピュータとゾーンコントローラ間のサブマスター鍵の生成と配布を保護するために、TEE のハードウェアレベルのセキュリティを活用し、各ゾーンの分離をする。
NVIDIA Jetson AGX OrinでOP-TEEを使って実装。

*[An Efficient Secure Boot Mechanism Leveraging DICE as a Use Case [DATE26]](https://past.date-conference.com/proceedings-archive/2026/DATA/483.pdf)
Arm Cortex-MでのDICE(Device Identifier Composition Engine)の実装。
OpenDICE, Zephyr, MCUboot, mbedTLSを活用。
Verifierに何と使うのか知りたい。

*[The PMP Snapshot Engine: Fast and Fault-Resilient PMP Reconfiguration for RISC-V [DATE26]](https://past.date-conference.com/proceedings-archive/2026/DATA/551.pdf)
32bit RISC-V (CV32E40S)のPMPのスナップショットを取る。PMPはRISC-VのTEEであるKeystoneやMultiZoneでも活用されている。
githubによるとRTOSのContext Switchのアクセラレータとして使うらしい。
https://github.com/Quantum-Computer-Engineering/PMP-Snapshot-Engine

*[Resolving Conflicts Between RTOS Timekeeping and Uninterruptable Trusted Computing [arXiv26]](https://arxiv.org/pdf/2604.24277)
ARM TrustZone-MでのSecure WorldとNormal Worldの時間管理の問題を解決する。
RTOSは、独自の時間概念（時刻保持）を進めるために定期的な割り込み（SysTick）に依存するが、これがTEEでの割込み処理と競合する。
ソースコードが公開とあるが、既にない。
https://anonymous.4open.science/r/securesystick-B6BC/README.md

*[TCNN: A TEE-Based Efficient and Secure Neural Network Inference Framework in the Cloud [2026]](https://fyust.edu.cn/gjhyqk/cscwd2026/papers/paper_784.pdf)
GPUをTEE 側に着けるのではなく、GPUに与える処理を暗号化している？
クラウドとあるが、特定ベンダーではなく、自前のSGXとNvidia A100で評価。

*[Agentic Witnessing: Pragmatic and Scalable TEE-Enabled Privacy-Preserving Auditing [arXiv26]](https://arxiv.org/pdf/2604.24203)
機密データの監査と言う矛盾に挑む論文。
ゼロ知識証明ではロジックの監査には適さないため、 Agentic Witnessingを開発。
3つのエージェント
検証者（データセットの特性をチェックしたいエージェント）
証明者（データセットの所有者）
監査者（データセットを検査するエージェント。TEEで実行）
で構成される。


### 2026/04/25
*[Cerisier: A Program Logic for Attestation in a Capability Machine [arXiv26]](https://arxiv.org/abs/2604.13638)
既存の形式検証技術でアテステーションに関するモジュール推論や、信頼できるコード、信頼できないコード、
およびアテステーションされたコードを組み合わせたシステムのエンドツーエンドの特性証明はサポートされていない。
信頼できるコード、信頼できないコード、およびアテステーションされたコードに関するモジュール推論のための最初のプログラムロジックであるCerisierの提案。
ソースコードはあるが実際のSGXやSEV-SNPには対応していないようだ
https://github.com/logsem/cerisier

*[Performance Analysis and Security Evaluation of RFC 9783 PSA Attestation Tokens in Resource-Constrained IoT Environments [IEEE ACDSA26]](https://ieeexplore.ieee.org/abstract/document/11467770)
リソース制約のある IoT デバイス(Arm Cortex-M)に実装された RFC 9783 PSA アテステーショントークンの包括的なパフォーマンス分析とセキュリティ評価

*[M-AuRA: Mutual Authentication and Remote Attestation over EDHOC [IEEE Trans Computer 2026]](https://ieeexplore.ieee.org/abstract/document/11457387)
COSE上でエフェメラルディフィーヘルマン（EDHOC）プロトコル(IETF RFC9528, 2024)を活用する軽量相互Remote AttestationであるM-AuRA。
ソースコード　https://github.com/lake-wg/ra
この論文のベースはIEEE ISCC 2025 で発表されている。
AuRA: Remote Attestation over EDHOC for Constrained
Internet-of-Things Use Cases [ISCC 2025]
https://hal.science/hal-05114120v1/document

*[Leveraging Confidential Computing to Enhance Data Privacy in Hyperledger Fabric [MDPI Blockchains 26]](https://www.mdpi.com/2813-5288/4/2/4)
SGXのGramineにHyperledger Fabric (HLF) 上に構築し、アプリケーションレベルのメカニズムだけでは実現できないレベルのデータプライバシーを保証

*[Security Comments on “Resisting Compromise in Remote Swarm Attestation: Dependable and Secure Key Computation for Prover and Verifier” [IEEE Trans Dependable and Secure Computing 26]](https://ieeexplore.ieee.org/abstract/document/11482471)
2025年に出版された論文へのコメント論文(2ページ)。
過去の論文の主張(known session-specific temporary information (KSSTI) 攻撃耐性)が十分でないと述べている。

*[A Survey of Trust Chain in Secure Embedded Systems: From Secure Boot to TEE Applications [IEEE ACCESS 26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11483123)
セキュアブートからTEEアプリまでの信頼の連鎖に関するサーベイ論文。
私のFOSDEM2025での発表も参照されている。ありがたい。

*[Process Control Block Designs in Embedded Operating Systems: A Comparative Review [ACDSA26]](https://ieeexplore.ieee.org/abstract/document/11467928)
組込みOSでのPCB（プロセスコントロールブロック）のサーベイ。
体系的な分析が少なく、ニッチかなりマニアックな分野に思えるけど重要そう。

*[A Case Study in Firmware Verification: Applying Formal Methods to Intel TDX Module [Tools and Algorithms for the Construction and Analysis of Systems(TACAS 2026)]](https://link.springer.com/chapter/10.1007/978-3-032-22749-2_3)
最先端のC言語プログラムアナライザ6種類をTDXモジュールファームウェアに適用。
ファームウェア特有の課題を明確にした。

*[Bringing Confidential Computing to Android [MobiSys26]](https://www.shwetashinde.org/publications/aster_mobisys26.pdf)
AndroidにArm CCAをベースとしてPVMのAsterを実装する研究。ETHのShweta Shinde先生。
https://aster-cca.github.io/

*[PowerHooK: Enabling Software-Based Power Side Channels Against AMD SEV Technologies via Transient-Execution Replay [WOOT 26]](https://tugraz.elsevierpure.com/en/publications/powerhook-enabling-software-based-power-side-channels-against-amd/)
AMD SEV-SNPに対する電力サイドチャネル攻撃PowerHooK。
AES-NIに対して攻撃してAESキーを取得。

*[FABRICKED: Misconfiguring Infinity Fabric to Break AMD SEV-SNP [USENIX Sec26]](https://www.shwetashinde.org/publications/fabricked_usenix26.pdf)
チップレット間を繋ぐInfinity Fabricのルーティング設定において、システム管理プロセッサ（PSP）がメモリへの書き込みを行う際、本来のDRAM規則よりもMMIO（入出力）規則を優先するという設計上の挙動を特定。
攻撃者は、本来信頼されていないUEFIファームウェアを悪用してこの通信経路を不正に書き換えることで、セキュリティの根幹となるRMP(reverse map table)を汚染することが可能。
Github https://fabricked-attack.github.io/


### 2026/04/18
*[Efficient e = 3 Threshold RSA via Integer Coordinates for Intel SGX [ePrint26]](https://eprint.iacr.org/2026/685.pdf)
SGX Enclaveでは SIGSTRUCT で使う RSA 公開指数を e=3 に固定しているため標準のe=65537 が使えず、複数の当事者が協力して暗号操作するThreshold RSA signaturesが使えない。この問題を解決する論文。

*[CAGE-V: Confidential Computing Architecture supporting Guest Enclaves for RISC-V [Asia CCS26]
https://tugraz.elsevierpure.com/de/publications/cage-v-confidential-computing-architecture-supporting-guest-encla/
Abstractのみなので詳細が分からなくが、タグ付きメモリを使用をTEEらしい。

*[TrustSpace: Trusted memory space against control hijacking attacks [Journal of Systems Architecture 26]](https://www.sciencedirect.com/science/article/abs/pii/S1383762126001190)
Arm TrustZoneではノーマル側の割込みで起動するものがあるが、OSのデバイスドライバの脆弱性を悪用して割り込みフローの重要なデータ（割り込みスタック内の戻りアドレスなど）を変更することで、割り込みフローを乗っ取る。キュアモニタコール（SMC）ではなく、悪意のある関数を実行するように割り込みフローをリダイレクトできてしまう。
TrustSpace は割り込み終了時に変更されたアドレスをバックアップアドレスに置き換えることで、SMC 関数を正しく呼び出す。

*[CACTEE: Confidential Asset Certification using Trusted Execution Environments [SysTex26]](https://iakkus.github.io/papers/2026-systex-akkus-cactee.pdf)
SBOMやMLBOM(Machine Learning Bill of Materials)は依存関係をより透明化することで、所有権と説明責任に焦点を当てるが、透明性と機密性の間に矛盾がある。
様々な機密資産に対して、様々な特性に関する第三者検証可能な証明書を作成する汎用システムCACTEEの提案。
githubにConfidential Asset Certificationのソースがある。https://github.com/Nokia-Bell-Labs/confidential-asset-certification-using-tees

### 2026/04/11
*[HPCCFA: Leveraging Hardware Performance Counters for Control Flow Attestation [arXiv26]](https://arxiv.org/pdf/2603.29749)
RISC-V Keystoneでパフォーマンスカウンタを用い、ROP/JOP などで制御フローが壊れたか検出する制御フローアテステーション。
同じマシン上で 2 つの enclave （監視される側が TRACEE、検証する側が TRACER）を動かす。
決定論的に振る舞うパフォーマンスカウンタを監視する。

*[A New vTPM Architecture with Strong Isolation for the Cloud [ICA3PP 2025]](https://imt-atlantique.hal.science/hal-05287039v1)
Intel SGXのEnclaveにTPMする提案。TDXのconfidential VMではなく通常のVMが対象。個々のVMとvTPMの紐づけが明確でない。Hypervisorで行っていたら信頼できない。紐づけは非常に重要。このため、
Confidential VMではVM内に特権レベルを作ってvTPMを一体化している。例えば、
AMD SEV SNPではVMP
Intel TDXではTD Parititioning
Arm CCAではPlane
がある。

*[TDXRay: Microarchitectural Side-Channel Analysis of Intel TDX for Real-World Workloads [IEEE SP26]](https://tdxray.cpusec.org/assets/tdxray_sp26.pdf)
confidentail VM内のLLM (llama)プロンプトが解析できるTDXRay。
Intel TDX物理的な共有リソースであるキャッシュ、インターコネクト、メモリコントローラをサイドチャネル攻撃する。
SEPTrace、Load+Probe、TSX-Probe、MWAITProbeの４つのサイドチャネル攻撃プリミティブで解析する。
ソースコード
https://tdxray.cpusec.org/
https://github.com/hoseinyavarzadeh/tdxray

*[Styx: Collaborative and Private Data Processing With TEE-Enforced Sticky Policy [arXiv26]](https://arxiv.org/pdf/2604.04082)
Intel SGXを使って機密データと処理のそれぞれのポリシーを両方に対応(Sticky Policy)するサンドボックス環境するStyx。
実装はWebAssemblyらしい。

*[WireTrust: A TrustZone-Based Non-bypassable VPN Tunnel [Nordsec25]](https://link.springer.com/chapter/10.1007/978-3-032-14782-0_16)
Cortex-A TurstZoneを使ってWireGuardを強化する。OSが侵害された場合でもトンネルを迂回しようとする試みをブロックする。
ソースコードがあるがNXP Nitrogen8Mボード用らしい。
https://github.com/wiretrust/wiretrust

*[Towards efficient malicious-secure multi-party private set union: Harnessing trusted execution environments [Information Security and Applications 26]](https://www.sciencedirect.com/science/article/abs/pii/S2214212626000906)
互いのデータを秘密にしたまま計算できる暗号技術Multi-party Private Set union (MPSU)は計算オーバーヘッドが大きい。
この問題をPass(EUROCRYPT 2017)の理想的な機能定義に基づいて TEE を MPSU と統合し、悪意のある攻撃者から保護する。実装はIntel SGX。

*[Ticket to Hide: Practical, Private Proofs of Provenance for TLS [ePrint26]](https://eprint.iacr.org/2026/540.pdf)
TLS接続を譲渡するためにクライアントがTLSアプリケーションデータの出所を証明し、任意のプロパティを検証者に開示するTLS Oracle(DECO Protocl [CCS2020])を拡張するものらしい。
ソースコードもある。https://github.com/ryanjlittle/ticket-to-hide

*[Rollbaccine: Herd Immunity against Storage Rollback Attacks in TEEs [ACM Management of Data 2026]](https://dl.acm.org/doi/pdf/10.1145/3786693)
TEEはクラッシュ後に永続ストレージを以前の状態に戻すことができるディスクロールバック攻撃からアプリケーションを保護できない。
これを解決するロールバック耐性を提供するDeviceMapperであるRollbaccineの永安。
AMD SEV-SNPで実装。
githubでAzure用のソースが出ている。
https://github.com/davidchuyaya/rollbaccine


### 2026/04/04
*[Making Hardware Features Bespoke: Operating System Support for Bes-Mode Processes [ACM Trans on Computer Systems 2026]](https://dl.acm.org/doi/pdf/10.1145/3802921)
現代はプロセッサは高機能化やセキュリティ機能など機能過多(feature burden)であり、それによる性能低下や脆弱性がある。アプリから不要なものを取り除く新しいオペレーティングシステム（OS）の抽象化「Bespoke Process (bes-proc)」と、それを支えるシステム「IANVS」を提案。
このOSではプロセスごとに「機能プロファイル」を定義し、必要な機能のみを有効にした専用の実行環境を構築する

*[Mind the Gap: Where TEE Attestations Fall Short and Why We Need Proof of Cloud [SysTex26]](https://www.net.in.tum.de/fileadmin/bibtex/publications/papers/Rezabek-SysTEX-2026.pdf)
TEEの実行がクラウドで行われていることを証明する方法。既に提案されている IntelのPlatform Ownership Endorsement (POE) とFlashbotsの Data Center Execution Assurance (DCEA) を比較。
POEではCPUがプラットフォームを識別するPIID (Platform Instance Identity)が必要なので既存のCPUではできない。DCEAはIntel TXT（Trusted Execution Technology）などのDRTM（Dynamic Root of Trust Measurement）を利用して、ハイパーバイザーが正しく動作していることを証明するので実装可能。

*[Walma: Learning to See Memory Corruption in WebAssembly [arXiv26]](https://arxiv.org/pdf/2603.24167)
機械学習を活用してメモリスナップショットを分類することでメモリ破損と外部からの改ざんを検出する"WebAssembly Linear Memory Attestation"のためのフレームワークである Walma を提案。

*[On Securing the Software Development Lifecycle in IoT RISC-V Trusted Execution Environments  [SenSys26]](https://arxiv.org/pdf/2603.17757)
Enclaveのライフサイクル管理に不可欠な更新と移行のためのメカニズムは存在しない。
RISC-V TEEの信頼できるファームウェア層であるセキュリティモニタ（SM）をSecure Enclaveの更新、セキュアな移行、状態の継続性、および信頼できる時刻を実現する3つのモジュール拡張機能する。

*[Space Fabric: A Satellite-Enhanced Trusted Execution Architecture [arXiv26]](https://arxiv.org/pdf/2603.23745)
宇宙空間で使うTEEのためのAttestation。話が壮大で面白い。
単一ベンダーへの依存を減らすため、Space Fabricは信頼アンカーをNXP SE050とTROPIC01という2つの独立したセキュアエレメントに分散させ、両方のセキュアエレメントがattestation evidenceに共同署名する。
暗号鍵はすべて、打ち上げ後に同一場所に配置されたセキュアエレメント内で生成され、地球上で署名鍵にアクセスさせない。
プロトコルは
Satellite Execution Assurance Protocol (SEAP)
を想定。
私のSysTex24論文”Delegating Verification”も参照さえていてよい。

*[Bridging remote attestation and secure software updates in embedded systems [International Journal of Information Security 26]](https://link.springer.com/article/10.1007/s10207-026-01233-1)
Attestationは重要だが、組み込みシステムで不可欠なソフトウェアアップデートに対する明示的なサポートが欠けている。
TPMをベースとしたアップデート前後の期待される状態の両方を考慮した”RASUES”の提案。

*[Towards Remote Attestation of Microarchitectural Attacks: The Case of Rowhammer [arXiv26]](https://arxiv.org/pdf/2603.24172)
Attestationを阻害するRowhammer攻撃に対する検出するHammerWatchの提案。
ECC DRAMからのマシンチェック例外(Machine-Check
Exceptions: MCE)とPer-Row Activation Counting(PRAC)からのカウンタベースのインジケータを活用し、TPMハッシュチェーンを使用してカーネルレベルの攻撃者からこれらの測定値を保護。
TPMとRowhammerを組み合わせた話は興味あり。

*[Gyokuro: Source-assisted Private Membership Testing using Trusted Execution Environments [arXiv26]](https://arxiv.org/pdf/2603.23226)
データ項目を開示することなく特定のデータ項目がデータベースに含まれているかどうかを検証する Source-assisted Private Membership Testing (SPMT) protocolをTEE内で強固にする提案。
githubソースコード
https://github.com/Jumpst3r/Gyokuro-Core
ETHの中塚さんの論文。

*[SoK: Understanding zkVM: From Research to Practice [AsiaCCS26]](https://eprint.iacr.org/2026/525.pdf)
ゼロ知識仮想マシン(zkVM)についてのSoK論文。
３つのレイヤ(1) ISAレイヤ(2) VMレイヤ(3) 証明レイヤに分けてパフォーマンス、スケーラビリティ、ユーザビリティへの影響を解説。
似た論文として
SoK: understanding zk-SNARKs: the gap between research and practice [USENIX Sec 26]
https://www.usenix.org/conference/usenixsecurity25/presentation/liang-sok
がある。

*[Instruction-Level Exploratory Testing Framework for ARMv8-A Processors [ResearchSquare26]](https://assets-eu.researchsquare.com/files/rs-8542085/v1_covered_33b040f2-a810-4393-a3f6-df7f446faddd.pdf?c=1775037932)
ARMv8-Aプロセッサ上でこれらの文書化されていない動作を明らかにし、特性を明らかにするために設計された命令レベルテストフレームワークを提案。
githubソース
https://github.com/Yang-xinzhe/armv8-hidden-inst-detector

*[Multi-Language Implementations of NIST FIPS 203/204/205 with Hybrid Key Exchange, Composite Signatures, and TLS 1.3 Integration [2026]](https://d197for5662m48.cloudfront.net/documents/publicationstatus/312120/preprint_pdf/5c6e7be2b3b81bfafe72d65c6cff0490.pdf)
耐量子暗号の実装をプログラミング言語(Python,Go,Java,JS,Rust,Swift, .NET, PHP)ごとに調査した論文。
Githubでソースあり。
https://github.com/liviuepure/PQC-Standards-Implementation

### 2026/03/28
*[Rootkit and Bootkit Detection Using TEE–TPM Architecture with Machine Learning and Blockchain Verification [IEEE Knowledge and Smart Technology (KST26)](https://ieeexplore.ieee.org/abstract/document/11432384)
タイトルは惹かれるがAbstractからだと良く分からない。
TEE＋TPMでRootkit / Bootkitを検出する？

*[Trusted Execution for Secure and Privacy-Preserving Data Handling in Internet of Medical Things [ACM Trans. Privacy and Security 26]](https://dl.acm.org/doi/pdf/10.1145/3803554)
メディカルIoTでTEEを使った時系列データ管理システム(time-series data management system: DMS) は興味がある。

*[LiteAtt: Secure and Seamless IoT Services Using TinyML-based Self-Attestation as a Primitive [arXiv26]](https://arxiv.org/pdf/2603.19727)
Arm Cortex-M TrustZoneを使ってSRAMをデバイス上で迅速に評価する、検証者不要のハイブリッド自己認証（SA）フレームワークであるLiteAttを提案

### 2026/03/21
*[FlexServe: A Fast and Secure LLM Serving System for Mobile Devices with Flexible Resource Isolation [arXiv26]](https://arxiv.org/pdf/2603.09046)
TrustZoneでLLMを入れるにはメモリとNPUの分離が柔軟性に欠けるため、大きなオーバーヘッドが発生する。Flexive Resource Isolationメカニズムを導入し、
①Flexive Secure Memory（Flex-Mem）
②Flexive Secure NPU（Flex-NPU）
を実現したFlexServe。上海交通大学。

*[TeeM³: Core-Independent and Cooperating Trusted Execution Environments [ASPLOS26]](https://dl.acm.org/doi/abs/10.1145/3779212.3790232)
Abstructだけでは分かり難いが、TEEを実現する新しいアーキテクチャらしい。
Artifactのソースは出ている。
https://zenodo.org/records/17936497

*[Trust-V: Toward Secure and Reliable Storage for Trusted Execution Environments [ASPLOS26]](https://dl.acm.org/doi/abs/10.1145/3779212.3790242)
TEEの永続データの完全性を保証する、TEEのランタイムストレージ分離メカニズムであるTrusted Storageを提案。

*[WorksetEnclave: Towards Optimizing Cold Starts in Confidential Serverless with Workset-Based Enclave Restore [ASPLOS26]](https://dl.acm.org/doi/abs/10.1145/3779212.3790249)
SGXをサーバレスで使うとコールドスタート時の起動レイテンシとエンクレーブページキャッシュ (EPC) の過剰な消費が問題となる。
WorksetEnclave は、スナップショットベースのアプローチを利用して、起動時間とエンクレーブメモリ使用量の両方を最適化

*[The Use of Hardware Security Mechanisms (Secure Enclave) for Secure Storage of CryptographicKeys on Mobile Devices [UL Open Access 26]](https://ulopenaccess.com/papers/ULIRS_V03I01/ULIRS20260301_014.pdf)
モバイルデバイスでの鍵管理比較で
Apple Secure Enclave (SEP)
Samsung Knox Vault
Google Titan M2 
を比較しているのが興味深い。


### 2026/03/14
*[Detecting Inconsistencies in ARM CCA’s Formally Verified Specification [ASPLOS26]](https://github.com/islet-project/scope)
タイトルは「形式検証済み仕様における矛盾点の検出」であり、かなり攻撃的。
出たら読む。
論文はないが、githubでコードが出ている。

*[virtCCA: Virtualizing Arm CCA with TrustZone [arXiv26]](https://arxiv.org/html/2306.11011v3)
まだ実機が無いArm CCAをTrustZone を使用して仮想化する研究。
コードを探すとSDKやDriverが見つかる。
https://github.com/openeuler-mirror/virtCCA_sdk
https://github.com/openeuler-mirror/virtCCA_driver

*[Covenant-72B: Pre-Training a 72B LLM with Trustless Peers Over-the-Internet [arXiv26]](
https://arxiv.org/abs/2603.08163)

[Covenant AI社](https://covenant.co)のオンライン分散学習モデルのCovenant-72B。
ライブブロックチェーンプロトコルによってサポートされるオープンでパーミッションレスな参加を同時に可能にした、世界最大規模のグローバル分散型事前トレーニング。

*[Secure Attestation Framework for Intelligent Transportation Systems - Advancing Swarm Attestation Through the Application of Homomorphic Hashing [University of Gothenburg 2026]](https://odr.chalmers.se/server/api/core/bitstreams/f6ac80a6-bee7-4b85-a761-0c86afaeb4a2/content)
準同型ハッシュ(Homomorphic Hash)を使ったAttestationに興味あり。
準同型ハッシュのオープンソースはLtHashが有名。
https://github.com/lukechampine/lthash
準同型ハッシュの解説
「認証基盤のセキュリティとハッシュ関数」
https://hack.nikkei.com/blog/nid_hash/

*[Composable Attestation: A Generalized Framework for Continuous and Incremental Trust in AI-Driven Distributed Systems [arXiv26]](https://arxiv.org/abs/2603.02451)
分散型システムの完全性を断続的かつ効率的に検証するComposable Attestationの提案。
個別のコンポーネントを独立して証明しながら、システム全体の信頼性を統合的に保証。
面白そう。

*[Anonymous Integrity Auditing Scheme based on Trusted Execution Environment for Distributed Edge Computing [IEEE Trans. on Dependable and Secure Computing 26]](https://ieeexplore.ieee.org/abstract/document/11419839)
レプリカデータの真正性を確保するAnonymous Integrity Auditing Scheme (ATRIA)。
匿名性と追跡可能性のバランスをとるプライバシー保護型のID管理ソリューション。
これも面白そう。

*[Sharing is caring: Attestable and Trusted Workflows out of Distrustful Components [arXiv26]](https://arxiv.org/abs/2603.03403)
機密性と信頼を分離する機密コンピューティングアーキテクチャであるMica。
Arm CCA上にMicaを実装。

*[SCALE: Tackling Communication Bottlenecks in Confidential Distributed Machine Learning [HPCA26]](https://ieeexplore.ieee.org/abstract/document/11408582)
Nvidia GPU H100/H200をConfidentail Computingで使うための通信オーバーヘッド解析論文。

### 2026/03/07
*[LLMGuard : Safeguarding Real-Time Inference for Large Language Models on Edge Devices [ACM Trans. Softw. Eng. Methodol 26]](https://dl.acm.org/doi/pdf/10.1145/3799230)
古いIntel SGX v1を想定してもACM Transに通るのがちょっと驚き。ここが主眼ではなく、Arm Cortex-A TrustZone もあるけど。

*[CRUTINIZER: Towards secure forensics on compromisedTrustZoneTrustZone [NDSS25]](https://www.ndss-symposium.org/wp-content/uploads/2025-147-paper.pdf)
侵害されたTrustZoneのフォレンジックを可能にするSCRUTINIZER。
CCAのことが言及されているけど、Scrutinizer MonitorはEL3に置くのだよね。

*[RESPEC-CFA: Representation-Aware Speculative Control Flow Attestation [2026]](https://www.ifi.uzh.ch/dam/jcr:bfb09d55-0aa5-41a1-b67c-1ad6dbb3b766/RESPEC-CFA.pdf)
Arm Cortex-M のControl Flow Attestationに興味あり

*[SECV: Securing Connected Vehicles with Hardware Trust Anchors [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-f106-paper.pdf)
車外ネットワーク（Extra-Vehicle Networks: EVNs）と車内ネットワーク（In-Vehicle Networks: IVNs）でEVNを監視するためのArm Cortex-A Trustzoneを活用する話。

*[SideSec: Detecting and Mitigating Microarchitectural Side-Channel Attacks in Cloud VMs via Entropy Monitoring and Dynamic VM Reallocation [IEEE ISED25]](https://ieeexplore.ieee.org/abstract/document/11404976)
クラウド内のVMで再度チャネル攻撃を分岐パターンから検出して、VMを動的に再配置する。
面白そう。

*[Hardware-Enabled Root of Trust for Enhanced Security in Embedded Systems [IEEE ISED25]](https://ieeexplore.ieee.org/abstract/document/11405039)
IMEI番号、MACアドレス、セキュアモジュールIDなどの不変のハードコードされた識別子を活用することでデバイス認証を強化する、ハードウェア対応のルートオブトラストメカニズム

*[An Analysis of Matter IoT Security Against International Standards and Regulatory Framework [Workshop on Security and Privacy in Standardized IoT (SDIoTSec) Co-located with NDSS26]](https://sdiotsec.github.io/accepted_papers/sdiotsec26-final66.pdf)
スマートホームのプロトコルであるMatter 仕様を18 の国際的フレームワークと比較し、コンプライアンス状況およびセキュリティ上のギャップを特定する。
Matterを研究している学生がいるので興味深い。

*[A TEE-Based Architecture for Confidential and Dependable Process Attestation in Authorship Verification [arXiv26]](https://arxiv.org/pdf/2603.00178)
継続的にTEEのプロセスアテステーションを行うアーキテクチャ。

*[MlsDisk: Trusted Block Storage for TEEs Based on Layered Secure Logging [USENIX FAST26]](https://www.usenix.org/system/files/fast26-xu.pdf)
SGX-PFSは機密性、完全性、鮮度、整合性（Confidentiality, Integrity, Freshness, Consistency: CIFC）を保証するが、Merkle ハッシュツリーのため、I/O 性能が低い。
out-of-place loggingによるログ構造にすることで改善する提案。

*[Privacy-Preserving Proof of Human Authorship via Zero-Knowledge Process Attestation [arXiv26]](https://arxiv.org/pdf/2603.00179)
キーストロークのダイナミクス、タイピングパターンなどベースにするProcess Attestationは個人の特定につながる可能性がある。
基礎データを一切開示しないゼロ知識証明を用いて解決する。
Groth16 証明を用いて実装。
1時間のタイピングに対する証明生成は30秒未満、192バイトの証明を8.2ミリ秒で検証可能。
実用的なプライバシー設定（ε ≥ 1.0）においても、精度低下は5%未満。

### 2026/02/28
*[EXIA: Trusted Transitions for Enclaves via External-Input Attestation [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-f2421-paper.pdf)
TEE で保護されたアプリケーションに対するすべての書き込みを検証対象とするExternal-Input Attestation
のEXIA提案。SEV-SNPとPenglaiで実装。
github https://github.com/xmhuangzhen/Exia は何もない。

*[PhantomMap: GPU-Assisted Kernel Exploitation [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-f201-paper.pdf)
Arm Mali GPU のメモリマッピング機構に関する包括的セキュリティ分析

*[Root of trust: survey, taxonomy, and open challenges [Telecommunication Systems, 2026]](https://link.springer.com/article/10.1007/s11235-025-01398-5)
Root of Trustのサーベイらしい。

*[Pallas and Aegis: Rollback Resilience in TEE-Aided Blockchain Consensus [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-f2443-paper.pdf)
ビザンチン耐性（BFT）コンセンサスアルゴリズムをTEE上で強化する話らしい。
DAMYSUS[EuroSys22]の上に作られている。
https://github.com/vrahli/damysus

*[UIEE: Secure and Efficient User-space Isolated Execution Environment for Embedded TEE Systems [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-s208-paper.pdf)
未改変のアプリケーションを直接 TEE 内で実行可能にすることで TEE の機能を拡張するユーザ空間分離実行環境（User-space Isolated Execution Environment: UIEE）の提案。LKL: Linux Kerenel Iibaryを使っている。面白そう。
ソース https://github.com/SparkYHY/UIEE

*[Automated Code Annotation with LLMs for Establishing TEE Boundaries [NDSS26]](https://www.ndss-symposium.org/wp-content/uploads/2026-s709-paper.pdf)
LLMを活用してTEEで実行すべきセキュリティ上重要なコード領域を自動識別するツールLLM-CAL

*[A State‐Aware Fuzzing Method for Trusted Execution Environment Kernels [J of Software: Evaluation and Proces 26]](https://onlinelibrary.wiley.com/doi/abs/10.1002/smr.70085)
TEE用のFuzzing

*[Designing and Evaluating Live Migration of Confidential Virtual Machines for Commodity Arm CCA-based Platforms [IEEE Trans Comp 26]](https://ieeexplore.ieee.org/abstract/document/11406125)
Arm CCA のライブマイグレーションサポートの設計。
興味あり。


### 2026/02/21
*[Verifiable Provenance of Software Artifacts with Zero-Knowledge Compilation [arXiv26]](https://arxiv.org/pdf/2602.11887)
バイナリがソースコードに由来することを検証するソースコード来歴（source code provenance）のためのゼロ知識仮想マシン（zkVM）を使う研究。ちょっと惹かれる。
コンパイラを zkVM 内で実行することにより、コンパイル済み出力とともに、当該コンパイルが主張されたソースコードおよび主張されたコンパイラを用いて実行されたことを証明する。
ソースもある。
https://github.com/ASSERT-KTH/cosmic-turtle

*[SPIRE-Based Remote Attestation for Secure VPN Access [Latin-American Symposium on Dependable Computing 26]](https://link.springer.com/chapter/10.1007/978-3-032-11539-3_2)
SPIRE(Secure Production Identity Framework for Everyone)ベースの研究は南米が多い気がする。なぜ？

*[PiTPM: Partially Interactive Signatures for Multi-Device TPM Operations [arXiv26]](https://arxiv.org/pdf/2602.09707)
マルチパーティ署名でTPMを効率的に活用するためにSchnorr デジタル署名に基づくアグリゲータ型フレームワーク「PiTPM」を提案

*[Atlas: Enabling Cross-Vendor Authentication for IoT [aXiv26]](https://arxiv.org/pdf/2602.09263)
ベンダーが運営する ACME クライアントとベンダーが管理する DNS 名前空間を介してデバイスに X.509 証明書を発行することで、Web 公開鍵インフラストラクチャを IoT に拡張するフレームワークである Atlas 

*[[Hardening the OSv Unikernel with Efficient Address Randomization: Design and Performance Evaluation[arXiv26]](https://arxiv.org/pdf/2602.11445)
単一のアドレス空間で実行するOSv UnikernelにASLRを提供する研究。

*[Security Assessment of Intel TDX with Support for Live Migration [arXiv26]](https://arxiv.org/pdf/2602.11434)
Google研究者によるTDX解析。悪意のあるVMMまたはTDがIntel TDX Moduleの機密メモリを漏洩することを可能にする脆弱性が4件発見。
読まねば。

*[PARTEE: Trustworthy Real-Time Containers for the Physical AI Era [arXiv26]](https://partee.systems/assets/whitepaper-feb-2026.pdf)
TEE上に軽量なContainerを置き、ロボット制御に使うPARTEE

*[TrustMee: Self-Verifying Remote Attestation Evidence [USENIX Sec26]](https://arxiv.org/abs/2602.13148)
自己検証型リモートアテステーションに惹かれる。AMD SEV-SNPおよびIntel TDXで実証とあるが、ソースはそれっぽくない。
https://github.com/elasticproject-eu/trustmee-artifact

*[ZK-Sandbox: Zero-Knowledge Data Sandbox System for Enhancing End-to-End Security and Privacy of Verifiable Credentials [IEEE Internet of Things Journal 26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11381413)
ゼロ知識証明（ZKP）、分散型識別子（DID）、およびブロックチェーンを統合したゼロ知識データサンドボックスシステム「ZKSandbox」を提案

*[Don't get caught, keep your Onions in a Vault [NINeS 2026]](https://nines-conference.org/papers/p017-Ikram.pdf)
TEE(Gramine SGX)で匿名性を保つ Tor ネットワーク向けの新しいアーキテクチャ「VaulTor」の提案
https://github.com/RumaisaHabib/vaultor

*[Collusion-Minimized TLS Attestation Protocol for Decentralized Applications [ePrint26]](https://eprint.iacr.org/2026/277.pdf)
TLS Attestationでは証明者と検証者の共謀を可能にしてしまうという問題がある。
分散検証者による共同検証を可能にする共謀最小化型 TLS アテステーションフレームワーク Π_coll-min を提案


### 2026/02/14
*[Physical Memory Please: Practical Memory-Aliasing Attacks on RISC-V PMP [uArc 2025]](https://uasc.cc/proceedings26/uasc26-louka.pdf)
RISC-VのPMPに対するBadRAM aliasing attack。
方法も開示。
https://github.com/dnet-tee/PMPlease
Milk-VのKeystoneターゲットにできる。Raspberry Pi Pico, and DDR4 or DDR5 ソケットが必要。

*[P4 Shield: Secure Execution of Users' P4 Programs with In-VM Information inside Clouds [IEEE CCWC 2026]](https://www.ksl.ci.kyutech.ac.jp/papers/2026/iwai-ccwc2026.pdf)
クラウドの仮想スイッチ外部で各ユーザの P4 プログラムを安全に実行することを可能にする仕組み。ユーザごとに用意された P4 VMで実装。

*[System-Level Isolation for Mixed-Criticality RISC-V SoCs: A ”World” Reality Check [arXiv26]](https://arxiv.org/pdf/2602.05002)
隔離実行環境を提供するRISC-V worldやIOPMP、SmMTTなどの連携を検証する論文。
RISC-V WorldのGithub
https://github.com/riscv/riscv-worlds

*[Proteus: Append-Only Ledgers for (Mostly) Trusted Execution Environments [arXiv26]](https://arxiv.org/pdf/2602.05346)
追記型分散台帳で耐クラッシュ故障型（CFT: Crash-Fault-Tolerant）コンセンサスとハードウェアベースの Trusted Execution Environment（TEE）をより確実にするため、耐ビザンチン故障を含めたプロトコル提案。

*[VDDPI: Verifiable Decentralized Data Processing Infrastructure for Data Usage Control and Confidential Data Processing [IEEE Trans. Dependable & Secure 26]](https://ieeexplore.ieee.org/abstract/document/11371738)
データ提供者がデータ利用者によって実装されたデータ処理を検証できる分散型データ処理基盤 VDDPI（Verifiable Decentralized Data Processing Infrastructure） を提案。Intel SGX および Hyperledger Fabric を用いてプロトタイプ作成。

### 2026/02/07
*[EMBRAVE: EMBedded Remote Attestation and Verification framEwork [Sensors 2025]](https://pmc.ncbi.nlm.nih.gov/articles/PMC12431287/)
TPMベースのリモートアテステーションフレームワーク。Keylimeに対抗できるかな。
https://github.com/Cybersecurity-LINKS/embrave

*[An Experimental Comparison of Enclave TokenVaults and HSMs for Real-Time Card Tokenization [Preprint.org 2025]](https://www.preprints.org/frontend/manuscript/6f99dfd3e8e023448bf80d29d5d98fc6/download_pub)
HSM backedとEnclave backedのトークン化の比較。Enclave basedはクラウドネイティブな環境での拡張性と低レイテンシ性能に優れる可能性がある。
フォーマット保持暗号化(Format Preserving Encryption、FPE)を連想した。

*[Enabling SSI-Compliant Use of EUDI Wallet Credentials through Trusted Execution Environment and Zero-Knowledge Proof [arXiv26]](https://arxiv.org/pdf/2601.19893)
TEEとゼロ知識証明を用いることでEUIDウォレットの認証情報やサービスを SSI に準拠した環境で利用可能とするアーキテクチャを提案

*[TÄMU: Emulating Trusted Applications at the (GlobalPlatform)-API Layer [arXiv26]](https://arxiv.org/pdf/2601.20507)
Arm TrustZone内ではデバッグが難しいのでリホスティング基盤 TÄMU を提案する。
https://github.com/HexHive/taemu

*[VMPL-KMI: Protecting Kernel Module Integrity within Confidential VMs [TrustCom 25]](https://www.researchgate.net/publication/396461774_VMPL-KMI_Protecting_Kernel_Module_Integrity_within_Confidential_VMs)
AMD SEV-SNPのVMPLを用いて、ロード時の測定とLKM(Linux Kerenl Module)実行時保護の両方を強化するVMPL-KMI

*[Easy Adazone: A Memory-Safe Physical Memory Isolation Framwork for RISC-V [IEEE ICCWAMTIP 25]](https://ieeexplore.ieee.org/abstract/document/11352624)
Rustベースのファームウェアを物理メモリ分離フレームワークであるEasy AdaZoneで実行する。

*[Enabling Confidential VMs Across Diverse ARM Platforms by Retrofitting TrustZone [IEEE Trnas. Dependable and Secure Computing 26]](https://ieeexplore.ieee.org/abstract/document/11363921)
ARM TrustZoneを活用したTwinVisor。
これはSOSP21のTwinVisorの拡張版？
類似研究
ltzvisor https://github.com/tzvisor/ltzvisor
Halfnium https://hafnium.readthedocs.io/en/latest/

*[Decentralized Multi-Split Vault using TEE Clusters for Fault-Resistant Tor Onion services [TechRxiv 26]](https://www.techrxiv.org/doi/full/10.36227/techrxiv.176948378.88118734)
従来のTorは暗号鍵とサービスロジックを集中管理する単一の常時オンラインサーバーに依存。単一障害点を排除する分散型TEEベースのマルチスプリットボールトアーキテクチャの提案。

*[JWT Back to the Future on the (Ab)use of JWTs in IoT Transactions [LightSec 2025]](https://www.springerprofessional.de/en/jwt-back-to-the-future-on-the-ab-use-of-jwts-in-iot-transactions/52004696)
攻撃者がIoTデバイスの製造時に認識された時刻を操作し、将来的に有効なJWTを生成してデバイス認証を侵害する方法を実証

*[Pontis: A decentralized framework for unifying remote attestation and enabling interoperability between heterogeneous TEEs [Information Processing & Management 26]](https://www.sciencedirect.com/science/article/abs/pii/S0306457326000440)
cross-TEE communication channels using the Noise protocolに興味あり。

### 2026/01/31
*[A RISC-V Extended Infrastructure for Edge FHE Through Software and Hardware Co-Design [IEEE Trans. on Computer-Aided Design 2026]](https://ieeexplore.ieee.org/abstract/document/11272912)
完全準同型暗号化(FHE)の高速化。ハードではモジュラー演算のためのISC-V命令セット拡張、ソフトではバタフライ計算とマルチスレッド技術に基づく並列化。

*[TrustFabric: A Privacy-Preserving Method for Hyperledger Fabric Using Trusted Execution Environment [IEEE ICPADS 25]](https://ieeexplore.ieee.org/document/11323029)
Intel SGXによるHyperledger Fabricの提案。

*[MirageNet: A Secure, Efficient, and Scalable On-Device Model Protection in Heterogeneous TEE and GPU System [arXiv26]](https://arxiv.org/pdf/2601.13826)
畳み込みの線形性を利用して重要なカーネルと共通のカーネルに分解してTEE処理を分けるConvShatterの提案

*[PA-Boot: A Formally Verified Authentication Protocol for Multiprocessor Secure Boot Under Hardware Supply-Chain Attacks [IEEE Trans. on Information Forensics and Security 26]](https://ieeexplore.ieee.org/abstract/document/11296874)
Isabelle/HOL定理証明器で証明されたprocessor-authentication BootであるPA-Boot

*[LUAR: Lightweight and Universal Attribute Revocation Mechanism with SGX Assistance towards Applicable ABE Systems [Computers, Materials and Continua 26]](https://www.sciencedirect.com/org/science/article/pii/S1546221826000494)
SCIS26でも似た発表を聞いた。
IRON [CCS17]にも似ている？

*[Partitioning Kernel With Capability Controlled Temporal and Spatial Partitioning [RTSS 26]](https://ieeexplore.ieee.org/abstract/document/11315078)
組み込みRISC-Vシステム向けの機能ベースのマルチコアパーティショニングカーネルであるS3K (Safe and Secure Separation Kernel)。
ソースコード
https://github.com/kth-step/s3k
面白そう。

*[Automated TEE Adaptation with LLMs: Identifying, Transforming, and Porting Sensitive Functions in Programs   [IEEE Trans. SE 26]](https://ieeexplore.ieee.org/abstract/document/11359129)
LLMを機密関数を自動的にTEEの処理を分割するAUTOTEEの提案。

*[SERA: Secure Micro XRCE-DDS Establishment with Remote Attestation for micro-ROS [IEEE ACCESS 26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11357921)
micro-ROSで活用できるRemote AttestationであるSERAの提案。
TCG DICE, Arm PSA, TrustZone-Mなどを活用してSTMicroのNUCLEO-L552ZE-Qで実装。論文で紹介されているGoogleのOpen-DICEに興味あり。
https://github.com/google/open-dice

*[Decentralized Remote Attestation Based on Authoritative Blockchain [IMCEC 26]](https://ieeexplore.ieee.org/abstract/document/11332017)
権威ブロックチェーンをベースとした分散型リモート認証フレームワークを提案。

*[Memclave: Secure In-Memory Enclave for Untrusted Hosts [USENIX 26]](https://cispa.saarland/group/rossow/papers/memclave-usenix2026.pdf)
商用 PIM (Processing-in-Memory)にコード完全性とデータ機密性をもたらすソフトウェアのみのフレームワーク Memclave を提案
https://github.com/fabianvanrissenbeck/memclave

*[Coffer: An Efficient and Scalable TEE on RISC-V [IEEE Trans. on Information Forensics and Security 26]](https://ieeexplore.ieee.org/document/11316206)
論理 PMP (LPMP)とエンクレーブモジュール (EModules) という 2 つの技術を導入したCoffer

*[FlexClave: An Extensible and Secure Trusted Execution Environment Framework [IEEE Transactions on Computers 26]](https://ieeexplore.ieee.org/abstract/document/11357544)
ユースケースに合わせて調整された安全な分離境界を作成するFlexClave。
これは面白そう。

*[Col-TEEs: Secure and Efficient Collaborative Inference Framework in Heterogeneous TEEs [IEEE ICPADS 25]](https://ieeexplore.ieee.org/abstract/document/11322922)
ディープニューラルネットワーク（DNN）を対象とする異種TEEのためのセキュアで効率的な協調推論フレームワークであるCol-TEEs

*[Proposal of an Identity Verification System Using Trusted Execution Environment in the Japan’s Digital Authentication App [IEEE CANDARW25]](https://ieeexplore.ieee.org/abstract/document/11318915)
OpenID Connect（OIDC）トークンの検証とユーザー情報へのアクセスをAWS Nitro Enclavesで完結するらしい。

*[The Twilight of SGX, but Not its Tests: An In-Depth Study of Testing in SGX Projects [IEEE CloudCom 25]](https://ieeexplore.ieee.org/abstract/document/11331499)
SGXの包括的な調査。
デスクトップSGXからXeon Scalable SGXの移行の理由の解析。面白そう。

*[SEED: A Minimal‑Footprint TEE Framework for Verifiable, Confidential Microservice Deployment [PET26]](https://petsymposium.org/popets/2026/popets-2026-0021.pdf)
アプリケーション層からオペレーティングシステムに至るまでの コンテナソフトウェアスタック全体を TCB 内に含めるという包括的設計。それでもVM型より小さいと主張。

*[Ringmaster: How to juggle high-throughput host OS system calls from TrustZone TEEs [arXiv26]](https://arxiv.org/pdf/2601.16448)
TEEが Linux の io_uring を介してOS サービスに非同期的にアクセスできるようにする新しいフレームワークRingmasterの提案。

*[AQUAREUM: Non-Equivocating Censorship-Evident Centralized Ledger with EVM-Based Verifiable Execution using Trusted Computing and Blockchain [arXiv26]](https://arxiv.org/pdf/2005.13339)
開検証可能で、曖昧さのない、検閲耐性のあるプライベートで高性能な分散台帳であるAQUAREUMの提案。

### 2026/01/24
*[The Real Menace of Cloning Attacks on SGX Applications [arXiv25]](https://arxiv.org/pdf/2601.09273)
ACSAC23論文”No Forking Way: Detecting Cloning Attacks on Intel SGX Applications”の続編。
SGXに対するクローニング攻撃 (フォーク攻撃)を72 のSGXアプリに対して調査して約 20%が脆弱であることを見つけた。

*[It’s TEEtime: Secure Interrupt Isolation for Normal-world Enclaves on Arm [CHES26]](https://tches.iacr.org/index.php/TCHES/article/view/12670)
Arm TrustZoneメカニズムとセキュア モニタを適用することで、Normal WorldのアプリにSecure Worldに割り当てられているデバイスにアクセスを提供するTEEtime を提案。
スマホを使ったデモ動画がある。
https://www.youtube.com/watch?v=FUUax5m5pqY

*[StackWarp: Breaking AMD SEV-SNP Integrity via Deterministic Stack-Pointer Manipulation through the CPU's Stack Engine [USENIX Sec 26]](https://cispa.de/news/2026/stackwarp-final.pdf)
SEV-SNPのSMT(simultaneous multithreading)と仕様が公開されていないMSR(model-specific register)を活用した攻撃。
CPUリバースエンジニアリングの成果。
https://zhangruiyi.me/publication/stackwarp/

*[SNPeek: Side-Channel Analysis for Privacy Applications on Confidential VMs [NDSS26]](https://www.arxiv.org/pdf/2506.15924)
ConfidentialVMに対するSide Channel Analysis Frameworkの提案。
ソースコードがあるので試したい。
https://github.com/google-parfait/cvm-side-channel-analysis
Authorのページ
https://zhangruiyi.me/publication/snpeek/

*[The SBOM Transparency v. Exposure Dilemma: A Case Study on Adversarial Access to Public SBOMs in Healthcare [HealthSec25]](https://michaelrushanan.org/publications/HealthSec25___Paper___The_SBOM_Transparency_v__Exposure_Dilemma__A_Case_Study_on_Adversarial_Access_to_Public_SBOMs_in_Healthcare.pdf)
SBOMの透明性と露出のジレンマ：医療における公開SBOMへの敵対的アクセスに関するケーススタディ。
githubもある。面白い！
https://github.com/JHU-HMS/sbom-transparency

*[Why I Stopped Caring About the TCB [SysTex25]](https://systex-workshop.github.io/2025/papers/systex25-final16.pdf)
Confidential ComputingでTCB(Trusted Computing Base)が小さいものがよいと言う法則に対するアンチテーゼ。
ハードウェアが強制するモジュール性と区画化(compartmentalization)を慎重なインタフェース設計と組み合わせれば、各モジュールの大きさに依らずセキュリティを維持できると主張。面白い。

*[Rethinking Trusted Execution Environments in the Age of Reconfigurable Computing [IEEE ACCESS 26]](https://ieeexplore.ieee.org/document/11261672)
FPGAを活用してオンデマンドでTEEを作るTrusted Execution Environments On-Demand (TEEOD)の論文。ビットコインウォレットを正常に動作させる。Sandro Pinto先生。

*[RaceTEE: Enabling Interoperability of Confidential Smart Contracts [TrustCom 25](https://ora.ox.ac.uk/objects/uuid:cdd00df0-15c0-4544-9654-cb8f0de31927/files/s5712m9199)
SGXを用いたスマートコントラクトの実現。
github 
https://github.com/kerryzhangcode/RaceTEE


### 2026/01/17
*[Operating System Basics and Practice A Hands-on Approach with openEuler [2026]](https://link.springer.com/chapter/10.1007/978-981-95-2185-2_6)
Huawei ICT Academyの公式本。390 page。
OpenEuler OSの解説本。ざっと見た所、教科書に使えるかも。

*[TeeMAF: A TEE-Based Mutual Attestation Framework for On-Chain and Off-Chain Functions in Blockchain DApps [arXiv 2026]](https://arxiv.org/pdf/2601.07726)
オンチェーン機能とオフチェーン機能間のMutual Attestationのための汎用フレームワークであるTeeMAF。
Intel SGXのSCONEを活用。

*[Peacock: UEFI Firmware Runtime Observability Layer for Detection and Response [arXiv26]](https://arxiv.org/pdf/2601.07402)
UEFIブートプロセスの整合性が保証された監視とRemote Attestationを導入するモジュラー フレームワークPeacockの提案。
ブート前のAttestationに興味あり

*[Usage Control for Process Discovery Through a Trusted Execution Environment [Service-Oriented Computing(ICSOC 2025)]](https://link.springer.com/chapter/10.1007/978-981-95-5015-9_20)
プロセスの実行をTEE内で監視するProMiSe (Policy-aware process Mining Service) の提案。SGXベースらしい。
Github
https://github.com/ValerioGoretti/ProMiSe

*[TEE-Protected Drone Inspection for Critical Infrastructure: Securing Edge [Intelligent Human Systems Integration (IHSI26)]](https://www.scilit.com/publications/faf0655b3a1d035400e757ee0068762b)
TEEに保護されたDrone。ここまで来たか。


### 2026/01/10
*[FH-TEE: Single Enclave for All Applications [Information Security and Cryptology(Inscrypt 2025)]](https://link.springer.com/chapter/10.1007/978-981-95-6209-1_5)
完全準同型暗号(FHE)とTEEを統合した新しいフレームワークのFH-TEEを提案。
International Conference on Information Security and Cryptology 2025
https://inscrypt2025.xidian.edu.cn/

*[GATOR-V: Accelerating the RISC-V Confidential Computing Ecosystem With a Production-Grade TEE　[IEEE Access, 2025]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11282953)
プロダクション品質の TEE エコシステムである GATOR-V を提案

*[PLRAC: A PUF Characteristic Based Lightweight Remote Attestation for Container [Concurrency and Computation: Practice and Experience 2026]](https://onlinelibrary.wiley.com/doi/abs/10.1002/cpe.70534)
PUFの特性を活用したコンテナ指向PUF(CPUF)の提案。TPMやTEEが出ているけど関係がよくわからない。

*[PLRAC: A PUF Characteristic Based Lightweight Remote Attestation for Container [Concurrency and Computation: Practice and Experience 2026]](https://onlinelibrary.wiley.com/doi/abs/10.1002/cpe.70534)
PUFの特性を活用したコンテナ指向PUF(CPUF)の提案。TPMやTEEが出ているけど関係がよくわからない。


### 2026/01/04
*[zkFL-Health: Blockchain-Enabled Zero-Knowledge Federated Learning for Medical AI Privacy [arXiv2025]](https://arxiv.org/pdf/2512.21048)
なんでも詰め込んだような論文。
ブロックチェーン：Hyperledger Fabric or Ethereum
ゼロ知識証明：Halo2
TEE：SGX？
Federated Learning：？

*[LTRAA: Lightweight and transparent remote attestation with anonymity [Journal of Information Security and Applications 2026]](https://www.sciencedirect.com/science/article/abs/pii/S2214212625003886)
Pub-Subで使える匿名性を備えた軽量で透過的なリモート構成証明 (LTRAA) を提案。
類似論文：
PROVE: Provable remote attestation for public verifiability [2023]
SCRAPS [USENIX Sec 22] https://github.com/sss-wue/scraps

*[NETCAP: Data-Plane Capability-Based Defense Against Token Theft in Network Access [NDSS26]](https://people.cs.vt.edu/penggao/papers/netcap-ndss26.pdf)
偽造不可能なプロセス単位のケイパビリティにより、盗まれたトークンを用いた不正アクセスを防止するための新たな防御機構 NETCAP。
プログラマブルスイッチとeBPFに基づく新たなデータプレーン設計

*[A Systematic Review of Technical Defenses Against Software-Based Cheating in Online Multiplayer Games [arXiv 2026]](https://arxiv.org/pdf/2512.21377)
オンラインマルチプレイヤーゲームにおけるソフトウェアベースのチート行為を防ぐ技術サーベイ。4つのカテゴリ。
①サーバ側検知, ②クライアント側の改ざん防止, ③カーネルレベルのアンチチートドライバ, ④Trusted Execution Environment (TEE)

*[Abstraction of Trusted Execution Environments as the Missing Layer for Broad Confidential Computing Adoption: A Systematization of Knowledge [arXiv26]](https://arxiv.org/pdf/2512.22090)
Confidential Computing を活用する抽象化レイヤ(VM, Container, WebAssembly)の解説。
少し面白そう。

*[JANUS: Enabling Expressive and Efficient ACLs in High-speed RDMA Clouds [NDSS26]](https://zhangmenghao.github.io/papers/NDSS2026-Janus.pdf)
RDMA を用いたクラウド環境が増えているがキュー・ペア（Queue Pair: QP）セマンティクスを満たさず、アクセス制御リスト(ACL)が十分でないため、解決するJANUSを提案。ソース
https://github.com/czt8888/janus-bf3

*[Fuzzilicon: A Post-Silicon Microcode-Guided x86 CPU Fuzzer [NDSS26]](https://arxiv.org/pdf/2512.23438)
マイクロアーキテクチャ層に対する深い可視性を提供するFuzzilicon。
Intel Goldmont マイクロアーキテクチャに適用して投機実行などの５件の脆弱性を発見。
ソース
https://github.com/0xCCF4/ufuzz

*[FPGA-CC: Confidential Containers for Virtualized FPGAs [ICCAD25]](https://ieeexplore.ieee.org/abstract/document/11240860)
FPGAを仮想化し、機密コンテナで安全に実行するための技術。仮想化されたFPGAリソースとTEEベースのCPUコンテナの間に安全なパスを確立。

*[How Would Oblivious Memory Boost Graph Analytics on Trusted Processors? [arXiv25]](https://arxiv.org/pdf/2512.24255)
Oblivious Memory: OMをプロセッサに統合するObliGE (Oblivious Graph Engine)の提案。
メモリアクセス履歴を隠すOMは他の提案もある。

*[Blockchain-Based Secure Firmware Update Mechanisms for IoT Devices- A Comprehensive Review [ICET25]](https://journal.vu.edu.pk/Data/volumes/14/icet_01_1225005_275.pdf)
表１のサーベイがよい。ブロックチェーンはEthereumとHyperledgerが多い。

*[Benchmarking Confidential Computing: Application Performance Comparison of TDX v/s SEV-SNP [HPCC25]](https://ieeexplore.ieee.org/document/11207298)
Microsoft Azureが提供するConfidential ComputingのIntel TDXとAMD SEV-SNPの比較。

*[Quantum-Resistant Cryptographic Architecture for Secure Payments and IoT-Driven Banking Ecosystems [IEEE FRUCT25]](https://www.fruct.org/files/publications/volume-38/fruct38/Tum.pdf)
決済システムとIoT対応金融エコシステムを保護することを目的とした次世代暗号フレームワークの紹介。
PCI DSS(Payment Card Industry Data Security Standard)、EMV(Europay-MasterCard-Visa)に対応。

