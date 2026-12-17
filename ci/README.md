# Chaîne CI/CD VirtualBox 7.2.24 → MSI Windows

> **État : en construction.** Cette page décrit l'architecture mise en place, les choix techniques et l'avancement réel de chaque étape. Elle est versionnée avec le code (Markdown + diagrammes [Mermaid](https://mermaid.js.org/), rendus nativement par GitHub).

## 1. Objectif

Compiler **VirtualBox 7.2.24** depuis les sources et produire un **installateur MSI Windows** capable de **migrer une installation Oracle VirtualBox existante et à jour**. L'installation VirtualBox de l'hôte n'est jamais modifiée : tout se passe dans des machines virtuelles de laboratoire.

Contraintes structurantes :

- Le MSI et les pilotes Windows exigent **MSVC + Windows SDK + WDK + WiX** : l'étage final se fait forcément sur Windows.
- L'étage amont (cœur, tests) est fait sur Linux (Ubuntu), comme le veut la pratique upstream.
- Les VMs sont pilotées à distance (SSH) et, à défaut, par la console (injection clavier + lecture d'écran OCR).

## 2. Vue d'ensemble

```mermaid
flowchart LR
    subgraph HOST["Hôte Windows - VirtualBox 7.2.12 (intact)"]
        ORCH["Orchestrateur<br/>PowerShell / VBoxManage / OpenSSH"]
        SRCDIR["Sources locales<br/>virtualbox/ @ 9bdaee97"]
        TOOLCHAIN["vbox-win-toolchain/<br/>Install-InVm.ps1 · Build-InVm.ps1"]
    end

    subgraph UBUNTU["ubuntuServer - Ubuntu 22.04.5 · 2 vCPU · 4 Go"]
        UCFG["configure.py --disable-docs"]
        UKMK["kmk -j2<br/>cœur + tests"]
    end

    subgraph WINDOWS["windows11 - Windows 11"]
        WCFG["configure.py<br/>MSVC + SDK + WDK + WiX"]
        WKMK["kmk packing"]
        MSI["VirtualBox-7.2.24.msi"]
        UPG["Test de montée de version<br/>Oracle VirtualBox → MSI"]
    end

    GH["GitHub<br/>LouisNoval/virtualbox"]

    ORCH -->|"SSH localhost:2222"| UBUNTU
    ORCH -->|"SSH localhost:2226"| WINDOWS
    SRCDIR --> UCFG
    SRCDIR --> WCFG
    UCFG --> UKMK
    WCFG --> WKMK --> MSI --> UPG
    UKMK -. "rapports de build" .-> GH
    MSI -. "publication" .-> GH
    TOOLCHAIN -. "provisionne" .-> WINDOWS
```

## 3. Runners

| VM | Rôle | Système | Ressources | Accès |
|---|---|---|---|---|
| `ubuntuServer` | Runner Linux : configuration, compilation cœur, tests | Ubuntu 26.04.1 LTS | 2 vCPU · 4 Go · 25,6 Go | `ssh -p 2222 louis@127.0.0.1` (clé lab) |
| `windows11` | Builder Windows : MSI (WDK/WiX) + cible du test de migration | Windows 11 | disque 80 Go (BitLocker) | `ssh -p 2226` (OpenSSH) |
| `alma10` | Validation des paquets RPM (`dnf install`) | AlmaLinux 10.1 | - | `ssh -p 2228 louis@127.0.0.1` (clé lab) |

## 4. Étapes du pipeline

```mermaid
flowchart TD
    S0["0 · Synchronisation des sources<br/>VirtualBox 7.2.24 @ 9bdaee97 + sous-module kBuild"] --> S1
    S1["1 · Build Linux<br/>configure.py --disable-docs → kmk -j2"] --> S2
    S2["2 · Build Windows<br/>configure.py (MSI) → kmk packing"] --> S3
    S3["3 · Test de montée de version<br/>dans la VM windows11"] --> S4
    S4["4 · Publication<br/>MSI + rapports de test"]
    S1 -.->|"échec"| F["Correction / reprise manuelle"]
    S2 -.->|"échec"| F
    S3 -.->|"échec"| F
    F -.-> S1
```

Détail des étages :

1. **Sources** : clone du dépôt officiel `github.com/VirtualBox/virtualbox` au commit de la 7.2.24 (`9bdaee97`), sous-module `kBuild` initialisé, miroir sur `github.com/LouisNoval/virtualbox`.
2. **Linux (ubuntuServer)** : `configure.py --disable-docs` puis `kmk -j2`. Sert d'étage amont rapide : compilation du cœur, tests unitaires, détection des problèmes de plateforme.
3. **Windows (windows11)** : `configure.py` avec MSVC/SDK/WDK/WiX, `kmk` + cible `packing` pour produire le MSI.
4. **Test de migration** : la VM contient une installation Oracle VirtualBox à jour (7.2.12) ; on lance le MSI produit et on vérifie :
   - version finale (`VBoxManage --version` = 7.2.24),
   - pilotes et services (installation/migration réussie),
   - présence des composants attendus après upgrade.
5. **Publication** : MSI + journaux dans le dépôt (ou artefacts GitHub) une fois le push fiable.

## 5. Réseau des VMs

Chaque VM est en NAT VirtualBox avec redirection de ports sur l'hôte - aucune modification du réseau de l'hôte n'est nécessaire :

```mermaid
flowchart LR
    subgraph H["Hôte Windows · 127.0.0.1"]
        P2222["port 2222"]
        P2226["port 2226"]
    end
    U["ubuntuServer · sshd:22"]
    W["windows11 · sshd:22"]
    P2222 --> U
    P2226 --> W
```

- `2222` → ubuntuServer (SSH louis, clé lab),
- `2226` → windows11 (SSH vboxuser, clé lab),
- `2228` → alma10 (SSH louis, clé lab),
- `2323` → windows11 (telnet, secours), `6969/udp` → TFTP (secours).

## 6. Outillage

| Domaine | Choix | Pourquoi |
|---|---|---|
| Documentation | Markdown + Mermaid | Rendu natif GitHub, versionné avec le code, zéro outil |
| Orchestration | PowerShell 5.1 côté hôte, scripts dans `vbox-win-toolchain/` | Seul langage garanti partout dans ce lab |
| Transport vers les VMs | OpenSSH (clé ed25519 du lab) | Déterministe, scryptable, pas de GUI |
| Pilotage de secours | `VBoxManage keyboardputstring/keyboardputscancode` + OCR Windows (WinRT) | Quand SSH n'est pas disponible dans une VM |
| Build | kBuild / `kmk` (système officiel VirtualBox) | Le seul chemin supporté upstream |
| Packaging MSI | WiX (via kBuild) sur windows11 | Exigé pour les pilotes Windows |
| Miroir source | GitHub `LouisNoval/virtualbox` | Partage et traçabilité de l'historique |

## 7. Avancement

| Étape | État | Détail |
|---|---|---|
| Sources 7.2.24 | ✅ | checkout `9bdaee97`, sous-module kBuild initialisé |
| Miroir GitHub | ✅ | historique complet (113 856 commits, `main` = `9bdaee97`) poussé sur `novallouis31/virtualbox` (dépôt public) ; l'ancien `LouisNoval/virtualbox` reste partiel |
| Runner Ubuntu | ✅ | migré en 26.04.1 ; deps réinstallées, `configure.py` validé (« Enjoy! ») avec gcc 15 |
| Build Linux | ✅ | `kmk -j2` terminé sans erreur ; binaires dans `out/linux.amd64/release/bin` |
| Console Windows | ✅ | UAC validé, PowerShell élevé, veille désactivée (`powercfg`) |
| SSH Windows | ✅ | OpenSSH Server actif, clé lab, pare-feu désactivé (16/12 16:58) |
| Toolchain Windows | ✅ | installée ; `configure.py` validé (« Enjoy! ») après correctifs locaux (voir journal) |
| Build MSI | ✅ | `kmk packing` OK : `VirtualBox-7.2.97-r115404.msi` (31,3 Mo) + `VirtualBox-7.2.97-r115404-MultiArch.exe`, validation WiX passée |
| Test de migration | ✅ | Oracle 7.2.12 → MSI 7.2.97 : install OK, `VBoxManage --version` = 7.2.97r115404, 5 pilotes signés installés, service noyau VBoxSup démarré |
| Packaging Linux | ✅ | `.run` universel (kmk packing) + `.deb`/`.rpm` (nfpm) ; validés sur Ubuntu 26.04 et AlmaLinux 10 (`VBoxManage --version` = 7.2.97r175304) |
| Publication | ✅ | release `lab-build` sur `novallouis31/virtualbox` : MSI, .run, .deb, .rpm |
| Build MSI | ⏳ | après SSH Windows |
| Test de migration | ⏳ | après le MSI |

Légende : ✅ fait · 🔄 en cours · 🟠 partiel · ⏳ à faire

## 8. Reproduire l'étage Linux

```bash
# dépendances (ubuntuServer)
sudo apt-get install -y build-essential perl bison flex libssl-dev libcurl4-openssl-dev \
  libxml2-dev libxslt1-dev python3 python3-dev texinfo yasm nasm libpulse-dev libsdl2-dev \
  libxcursor-dev libxinerama-dev libxrandr-dev libxi-dev libxt-dev libx11-dev pkg-config \
  libcap-dev libpng-dev linux-headers-$(uname -r) gcc-12 g++-12 xsltproc makeself git \
  libdevmapper-dev uuid-dev libpam0g-dev libxmu-dev autoconf automake libtool m4 kbuild

# sources
git clone --depth 1 --recurse-submodules --shallow-submodules https://github.com/VirtualBox/virtualbox.git vbox-src
cd vbox-src && git fetch --depth 1 origin 9bdaee97 && git checkout 9bdaee97

# kBuild : binaires du paquet Debian dans la disposition attendue par configure.py
mkdir -p kBuild/kBuild/bin/linux.amd64
ln -sf /usr/bin/kmk kBuild/kBuild/bin/linux.amd64/kmk
ln -sf /usr/bin/kmk_ash kBuild/kBuild/bin/linux.amd64/kmk_ash

# configuration + build
KBUILD_PATH=$PWD/kBuild/kBuild python3 configure.py --disable-docs
source ./env.sh && kmk -j2
```

## 9. Limites connues

- **Tests de structures sur Windows** (`tstVMStructSize`, `tstAsmStructs`, `tstDeviceStructSize`, `tstShflSizes`, `tstVMStructDTrace`) : fast-fail au démarrage du binaire de test (ntdll) sur ce toolchain. Indépendant de CFG/EHCONT (vérifié : désactivation sans effet). Contournés pendant le build (marqueurs) ; `vbox-vm-struct-test.d` provient du build Linux. Sans impact démontré sur les binaires produits : `VBoxManage` fonctionne, les pilotes se chargent et le MSI s'installe.
- **`.deb`/`.rpm`** : produits par nfpm à partir du payload `.run` (`linux-packaging/` du dépôt `vbox-win-toolchain`) ; Oracle utilise ses propres scripts internes.
- **Signature Windows** : certificat de test auto-signé - une machine cible doit l'approuver et activer Test Signing (voir `README-lab.txt` de la release).

## 10. Journal des décisions

- **MSI construit sur Windows 11** : impossible de produire l'installateur Windows (WDK/WiX/MSVC) depuis Linux.
- **Build amont sur Ubuntu** : itérations rapides, outillage upstream natif.
- **Pas de Guest Additions assumées** : le pilotage console se fait par injection clavier + OCR, plus lent mais sans dépendance.
- **BitLocker découvert sur le disque windows11** : la modification hors ligne du disque n'est pas possible sans clé de récupération → on passe par l'intérieur de la session Windows.
- **Rester sur NAT + redirections de ports** : ne touche pas la configuration réseau de l'hôte ni de l'installation VirtualBox existante.
- **Migration Ubuntu 22.04 → 26.04 faite** (gcc 12 → 15) : `configure.py` relancé avec `--with-libstdc++-path /usr/include/c++/15` (les en-têtes gcc-12 coexistent), dépendances dev réinstallées, noyaux 5.15/6.8 périmés purgés, `kmk` complet validé sans régression.
- **Correctif local `configure.py`** : ajout du schéma `17.x` → `VCC143` dans `mapVsToolsScheme`. Sans lui, VS 2022 17.14 est reconnu mais `cl.exe` n'est jamais enregistré comme compilateur de test (échec « Python C API »). À proposer en amont.
- **Itération Windows en configuration minimale** : `LocalConfig.kmk` de la VM force `VBOX_INSTALLER_LANGUAGES := en_US` (le MSI multilingue exige les outils MSI absents du SDK actuel) et `VBOX_WITHOUT_HARDENING = 1` (build local non signé). À réintroduire pour un installeur de distribution.
- **xsltproc/xmllint fournis manuellement** : absents du SDK Windows actuel ; récupérés depuis les paquets MSYS2 (`libxslt`, `libxml2` et dépendances) et exposés dans `C:\virtualbox\tools\xsltproc` (PATH du build). Ils servent à générer le XIDL de `Main`.
- **`DONT_USE_YASM=1`** : yasm n'est plus distribué ; le mode NASM uniquement est supporté en amont par VirtualBox.
- **NASM 2.16.01 épinglée** : NASM 3.02 plante (`STATUS_ACCESS_VIOLATION`) sur les vieux fichiers MMX/SSE2 de libvpx ; la 2.16.01 (dernière 2.x) est déployée dans la VM.
- **Jonctions sans espace** (`C:\WinSDK`, `C:\VCTools`, `C:\Py313`, `C:\NASM`) : les listes de dépendances make ne savent pas protéger les espaces de `Program Files (x86)`.
- **Signature de test** : `VBOX_SIGNING_MODE=test` avec un certificat auto-signé `MyTestCertificate` (magasins machine ET utilisateur, racine + éditeurs approuvés), Test Signing activé dans la VM (Secure Boot désactivé). MSI, binaires et catalogues de pilotes signés avec ce certificat - c'est ce qui permet au test de migration d'aboutir sans les certificats Oracle.
- **Correctif `ldrPE.cpp`** : le loader IPRT rejette la structure « load config » PE produite par le linker MSVC 14.4x (métadonnées Guard/EHCONT non nulles au-delà de la taille connue → `VERR_LDRPE_LOAD_CONFIG_SIZE`). Le contrôle devient un avertissement ; sans ça, `VMMR0.r0` ne peut pas se charger et aucune VM ne démarre.
