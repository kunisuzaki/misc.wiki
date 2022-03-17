### Secure Boot
* UEFI specification ["UEFI Specification Version 2.8 (Errata B) (released June 2020)"](https://uefi.org/sites/default/files/resources/UEFI%20Spec%202.8B%20May%202020.pdf)
    * The boot image is signed. If the sgign is not verified, it cannot boot.
    * Vulnerability
        * MoonBounce, 2022
        * [ESPecter](https://www.welivesecurity.com/2021/10/05/uefi-threats-moving-esp-introducing-especter-bootkit/),2021
        * [FinSpy](https://securelist.com/finspy-unseen-findings/104322/),2021
        * MosaicRegressor,2020
        * [Lojax](https://www.welivesecurity.com/wp-content/uploads/2018/09/ESET-LoJax.pdf),2018
        * HackingTeam Rkloader,2015

* [Frequently Asked Questions for Secure Boot (by Intel)](https://www.intel.com/content/www/us/en/support/articles/000006942/boards-and-kits/desktop-boards.html)
* [wolfboot](https://github.com/wolfSSL/wolfBoot) which supports Arm TrustZone 
* [(Obsolete) RISC-V Secure Boot defined by SiFive](https://web.archive.org/web/20201014000910/https://github.com/sifive/secure-bootloader-sifive)

### Trusted Boot
* TPM(Trusted Platform Module) based which requires TCG-BIOS and CRTM (Core Root of Trust Measurement)
    * The boot prodecures are measured and logged in a TPM PCR register. The boot is not stopped but the PCR valuses are verified to confirm the boot is trusted or not.
* [Arm® Platform Security Architecture Trusted Boot and Firmware Update](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/PSA/DEN0072-PSA_TBFU_1.1-BETA0.pdf)


### Measured Boot

### Verified Boot

### Attested Boot

### Authenticated Boot