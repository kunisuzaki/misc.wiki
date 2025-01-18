2024 TEE Papers https://github.com/kunisuzaki/misc/wiki/Papers2024

2023 TEE Papers https://github.com/kunisuzaki/misc/wiki/Papers

### 2025/01/18
*[Modern Hardware Security: A Review of Attacks and Countermeasures [arXiv25]](https://arxiv.org/pdf/2501.04394)
ハードウェアセキュリティのサーベイ論文。
Spectreなどのキャッシュサイドチャネル攻撃、電力サイドチャネル攻撃など攻撃ばかりでなく、信頼の根幹（Root of Trust）メカニズムも解説

*[Goldilocks Isolation: High Performance VMs with Edera [arXiv25]](https://arxiv.org/pdf/2501.04580)
Kubernetesと互換性があるType IのEdera ハイパーバイザであるEdera。
会社HP https://edera.dev/
日本語解説。
コンテナーの保護にVM関連技術を応用--「Rust」ベースの新ソリューション「Edera」https://japan.zdnet.com/article/35217807/


### 2025/01/11
*[Building Your Own Trusted Execution Environments Using FPGA [AsiaCCS 2024]](https://dl.acm.org/doi/pdf/10.1145/3634737.3637644)
TEEをFPGA(Zynq-7000)で実装できる
BYOTee (Build Your Own Trusted Execution Environments)の論文。
https://github.com/CactiLab/BYOTee-Build-Your-Own-TEEs

*[Secure Distributed Computing in Cloud Using Trusted Execution Environments [IEEE 32nd Telecommunications Forum (TELFOR24)]](https://ieeexplore.ieee.org/abstract/document/10819070)
AMD Secure Encrypted Virtualization (SEV)で分散処理環境をセットアップの評価

*[A survey on the (in)security of Trusted Execution Environments [Computers & Security 2023]](https://www.researchgate.net/publication/369243962_A_survey_on_the_insecurity_of_Trusted_Execution_Environments)
既存のTEEの脆弱性を広範囲に分析し、分類するとともに、それらの原因となった設計上の欠陥の解説。

*[A Survey of Secure Computation Using Trusted Execution Environments [arXiv 23]](https://arxiv.org/pdf/2302.12150)
TEEを基盤とした安全な計算プロトコルに関する体系的なレビューと比較

*[VeriCache: Formally Verified Fine-Grained Partitioned Cache for Side-Channel-Secure Enclaves [IEEE Trans. on Dependable and Secure Computing 25]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10824873)
細粒度分割キャッシュはクラウドの多量エンクレーブ(SGX SEV)でキャッシュ容量利用率の低下を起こす。興味深い！

*[TM-Chain: TCB Measurement Management using Cloud Blockchain for IoT Devices [IEEE ACCESS 25]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10824794)
IoTデバイスのTCB(Trusted Computing Base)測定を管理するためのブロックチェーンのソリューションTM-Chain(TCB Measurement-Chain)をRemote Attestationに使う提案。

*[Using Ideas From Hardware To Accelerate Zero-Knowledge Virtual Machines [25]](https://math.mit.edu/research/highschool/primes/materials/2024/Zhang-Archerman-Langowski.pdf)
ゼロ知識仮想マシン(zkVM)は検証可能な計算として注目されているが性能が問題。Joltを例に取り上げ、この性能差を埋めるための取り組み。CPUのメモリアクセスパターンをVMに反映する

*[TeeFilter: High-Assurance Network Filtering Engine for High-End IoT and Edge Devices based on TEEs [AsiaCCS 24]](https://dl.acm.org/doi/10.1145/3634737.3637643)
OSが改ざんされてもメーカがデバイスのネットワーク トラフィックを制限できる仕組みをArm TrustZoneで実現するTeeFilter。
https://github.com/TeeFilter/TeeFilter

*[Secure Attestation During Device Reset [25]](https://www.tdcommons.org/cgi/viewcontent.cgi?article=8881&context=dpubs_series)
安全なデバイスリセットのために、真のデバイス所有者によるアテステーションがあり、かつデバイスエコシステム内の別のデバイスによる相互検証を通じてのみ実行可能にする提案。
面白い提案だけど、これは論文？

*[Secure I/O on trusted platforms with lightweight kernels [Ph.D Thesis, University of Pittsburgh 2025]](https://d-scholarship.pitt.edu/46961/)
軽量カーネル (LWK)であるKittenをTrustZone 対応に拡張。TrustZoneハードウェアを使用して既存の Linux ドライバーを安全に準仮想化するフレームワークを構築

*[Kubernetes Pods Remote Attestation [Master Thesis, POLITECNICO DI TORINO 2024]](https://webthesis.biblio.polito.it/secure/34093/1/tesi.pdf)
TPMをベースにKubernetes内の最小実行単位であるPodに対するアテステーション機能を提供する。

*[From hardware to software: An end-to-end side-channel attack surface analysis [Ph.D Thesis, Vrije Universiteit Amsterdam 2025]](https://research.vu.nl/ws/portalfiles/portal/387724786/phdthesis-alyssa-23dec-ver2+-+67693df1dda73.pdf)
RIDL (Rogue In-flight Data Load)[IEEE SP 2019],CrossTalk [IEEE SP 21]の著者による博士論文

### 2025/01/04
*[Key-Encapsulation Mechanisms embedded in Trusted Execution Environment: An Evaluation [IEEE International Conference on Consumer Electronics (ICCE 25)]](https://www.researchgate.net/profile/Janislley-De-Sousa/publication/387414714_Key-Encapsulation_Mechanisms_embedded_in_Trusted_Execution_Environment_An_Evaluation/links/676cee62894c5520852a59c7/Key-Encapsulation-Mechanisms-embedded-in-Trusted-Execution-Environment-An-Evaluation.pdf)
PQC鍵カプセル化機構(Key Encapsulation Mechanism: KEM)をOP-TEEに組み込んでパフォーマンス評価

*[Enhancing the Availability and Security of Attestation Scheme for Multiparty-involved DLaaS: A Circular Approach [IEEE Transactions on Cloud Computing 2025]](https://ieeexplore.ieee.org/abstract/document/10816556)
複数の検証者に基づくRemote Attestationである”CARE”を提案。Linux-IMAの不正確さに対処する

*[SvTPM: SGX-Based Virtual Trusted Platform Modules for Cloud Computing [IEEE Transactions on Cloud Computing 2023]](https://www.computer.org/csdl/journal/cc/2023/03/10042000/1KEted58q8U)
ソースがあるけど6年前と古い。
https://github.com/SvTPM-impl/SvTPM
arXivの同名論文も2019
https://arxiv.org/pdf/1905.08493#page=3.09

*[eTPM: A trusted cloud platform enclave TPM scheme based on intel SGX technology [Sensors 2018]](https://www.mdpi.com/1424-8220/18/11/3807)
これもSGXベースのTPM論文。ここからダウンロードできる。
https://www.researchgate.net/publication/328787871_eTPM_A_trusted_cloud_platform_enclave_TPM_scheme_based_on_intel_SGX_technology

*[A Practical Intel SGX Setting for Linux Containers in the Cloud [CODASPY '19]](https://dl.acm.org/doi/abs/10.1145/3292006.3300030)
これもSGXベースのTPM論文。名称はtpmsgx