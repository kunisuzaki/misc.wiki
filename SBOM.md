## SBOM: Software Bill of Materials

* [Executive Order 14028 of May 12, 2021](https://www.federalregister.gov/documents/2021/05/17/2021-10460/improving-the-nations-cybersecurity)
* [SBOM Case Studies in Japanese companies (Written by Japanese)](https://www.meti.go.jp/press/2022/05/20220510001/20220510001-1-2.pdf)

### Specification
* SPDX: Software Package Data Exchange, [ISO/IEC 5962:2021 Information technology — SPDX® Specification V2.2.1](https://www.iso.org/standard/81870.html), supported by Linux Foundation
* [CycloneDX](https://cyclonedx.org/), supported by OWASP
* SWID: Software Identification Tags, [ISO/IEC 19770-2:2015 Information technology — IT asset management — Part 2: Software identification tag](https://www.iso.org/standard/65666.html)

### SBOM Type defined by CISA (Cybersecurity and Infrastructure Security Agency, USA)
[Types of Software Bill of Materials (SBOM) Publish DateApril 21, 2023](https://cisa.gov/resources-tools/resources/types-software-bill-materials-sbom)
* Design
* Source
* Build
* Analyzed
* Deployed
* Runtime

### Tools
* [SigStore](https://www.sigstore.dev/)
* [bom](https://github.com/kubernetes-sigs/bom)
* [tools for CycloneDX](https://cyclonedx.org/tool-center/)
* [SPIFFE(Secure Production Identity Framework For Everyone)](https://spiffe.io/docs/latest/spiffe-about/overview/)
* [Google's SLSA: Supply chain Levels for Software Artifacts](https://slsa.dev/)
* [In-toto](https://in-toto.io/)
* [syft](https://github.com/anchore/syft)
* [Microsoft’s salus](https://github.com/microsoft/sbom-tool) based on SPDX
* [bomber](https://github.com/devops-kung-fu/bomber) an application that scans SBoMs for security vulnerabilities


### Reltaed Research
* Software Aging
* Software Rejuvenation
* SCAP(Security Content Automation Protocol) & OVAL（Open Vulnerability and Assessment Language)