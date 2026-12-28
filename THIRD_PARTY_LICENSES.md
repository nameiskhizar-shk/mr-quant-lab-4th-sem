# Third-Party Licenses and Attribution

**MR. QUANT — The Lab Assistant** is licensed under the [MIT License](./LICENSE) (Copyright (c) 2026 Khizar Shaik).

Third-party libraries, fonts, icons, and tools remain under their respective original licenses and are **not** relicensed under the project's MIT License. All original copyright notices and license conditions are preserved.

---

## Direct Runtime Dependencies

| Package | Installed Version | License | Author / Maintainer |
| --- | --- | --- | --- |
| `@capacitor/app` | `9.0.2` | MIT | Ionic |
| `@capacitor/core` | `9.2.0` | MIT | Ionic Team |
| `@capacitor/filesystem` | `9.0.0` | MIT | OutSystems |
| `@capacitor/keyboard` | `9.0.0` | MIT | Ionic |
| `@capacitor/share` | `9.0.2` | MIT | Ionic |
| `@capacitor/splash-screen` | `9.0.2` | MIT | Ionic |
| `@capacitor/status-bar` | `9.0.2` | MIT | Ionic |
| `@fontsource/inter` | `5.3.2` | **OFL-1.1** | The Inter Project Authors (packaged by Google/Fontsource) |
| `@fontsource/jetbrains-mono` | `5.3.1` | **OFL-1.1** | The JetBrains Mono Project Authors (packaged by Google/Fontsource) |
| `lucide-react` | `0.468.0` | **ISC** (with portions MIT) | Lucide Contributors; Feather portions © Cole Bemis 2013–2022 |
| `react` | `18.3.1` | MIT | React Team / Meta |
| `react-dom` | `18.3.1` | MIT | React Team / Meta |
| `react-router-dom` | `7.18.7` | MIT | Remix Software |

### Notable Bundled Asset Notices
- **Inter (`@fontsource/inter`)**: Licensed under the **SIL Open Font License, Version 1.1 (OFL-1.1)**. Copyright 2016 The Inter Project Authors (`https://github.com/rsms/inter`). May be bundled and redistributed with software, but may not be sold by itself or relicensed under a different license.
- **JetBrains Mono (`@fontsource/jetbrains-mono`)**: Licensed under the **SIL Open Font License, Version 1.1 (OFL-1.1)**. Copyright 2020 The JetBrains Mono Project Authors (`https://github.com/JetBrains/JetBrainsMono`). May be bundled and redistributed with software, but may not be sold by itself or relicensed under a different license.
- **Lucide Icons (`lucide-react`)**: Licensed under the **ISC License**; portions from Feather are held by Cole Bemis (2013–2022) under the MIT License.

---

## Direct Development Dependencies

| Package | Installed Version | License | Author / Maintainer |
| --- | --- | --- | --- |
| `@capacitor/android` | `9.2.0` | MIT | Ionic Team |
| `@capacitor/assets` | `4.0.0` | MIT | Ionic Team |
| `@capacitor/cli` | `9.2.0` | MIT | Ionic Team |
| `@playwright/test` | `1.66.0` | Apache-2.0 | Microsoft Corporation |
| `@types/react` | `18.3.33` | MIT | DefinitelyTyped Contributors |
| `@types/react-dom` | `18.3.7` | MIT | DefinitelyTyped Contributors |
| `@vitejs/plugin-react` | `4.7.0` | MIT | Evan You |
| `typescript` | `5.9.3` | Apache-2.0 | Microsoft Corp. |
| `vite` | `6.4.6` | MIT | Evan You |
| `vitest` | `2.1.9` | MIT | Anthony Fu |

---

## Notable Transitive Dependencies (Build / Dev Tooling)

A scan of `node_modules` installed in this repository reported the following license distribution across packages: `MIT` (181), `ISC` (21), `Apache-2.0` (13), `BlueOak-1.0.0` (8), `BSD-2-Clause` (8), `OFL-1.1` (2), `BSD-3-Clause` (2), `Unlicense` (2), `SEE LICENSE` (2), `CC-BY-4.0` (1), `0BSD` (1), and `Apache-2.0 AND LGPL-3.0-or-later` (1).

Items requiring explicit awareness:
- **`@img/sharp-win32-x64@0.35.6`** (`Apache-2.0 AND LGPL-3.0-or-later`): Transitive build-time dependency (via `@capacitor/assets`) used for generating icon/splash PNG assets; not bundled into the web app or Android runtime.
- **`caniuse-lite@1.0.30001834`** (`CC-BY-4.0`): Transitive build/tooling database package.
- **`@trapezedev/gradle-parse@7.1.13`** and **`@trapezedev/project@7.1.13`** (`SEE LICENSE`): Transitive Capacitor/Trapeze tooling dependencies (`https://github.com/ionic-team/trapeze`). Their exact license text should be reviewed directly in `node_modules/@trapezedev/` if redistributing the build toolchain itself.

---

## Original Reference Archive & Academic Content Notice

- **`original-ece-virtual-lab/`**: No `LICENSE` file is present inside this archive directory. If any code or educational text inside `original-ece-virtual-lab/` originated from third-party contributors, confirm ownership or obtain permission before redistributing those portions under the MIT License.
- **Academic Syllabus References**: Experiment topics and syllabus structures are referenced for educational purposes only. Mr. Quant does not claim institutional ownership, affiliation, or endorsement by any academic board or institution.
