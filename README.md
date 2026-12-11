```
// FROM A FEW PHOTOS TO SOFTWARE PEOPLE CAN USE.

I'm Samet, a fourth-year computer engineering student. I work on computer
vision and AI, and on the Python backends that put them in front of people.
Most recently: the server and texture pipeline of a 3D nose simulation
built in 24 hours.

FOCUS    Computer vision, AI, Python backends
BASE     Python, C / C++, Java
EARLIER  Digital hardware: Verilog, RISC-V
SITE     abdulsametdeveli.github.io
```

---

#### // RECENT WORK

| | Project | What it does | Stack |
| --- | --- | --- | --- |
| 01 | [3D nose simulation](https://github.com/talhacaglar/Marmara-Bolgesi-Hackathon) | Marmara Region AI Hackathon, 24 hours, team of four. A few phone photos become a textured 3D head whose nose you can reshape in millimetres and degrees, all on a local machine. My part: the server and the texture pipeline: baking the photos into the model's texture, fixing ears, neck and hairline, and the fallback levels that keep a model on screen when a step fails. | Python, FastAPI, three.js |
| 02 | [Genetic variant classifier](https://github.com/AbdulsametDeveli/genetik-varyant-siniflandirma) | Predicts whether a genetic variant is pathogenic or benign from 351 anonymised, mostly incomplete features. Seven models compared under 5-fold cross-validation; the decision threshold is picked on training data only, and the chosen LightGBM model is tested on 293 variants it never saw (ROC-AUC 0.87). SHAP shows what drives each call. | Python, scikit-learn, LightGBM |
| 03 | [TCDD seat tracker](https://github.com/AbdulsametDeveli/tcdd-koltuk-takip) | A personal Telegram bot that messages you when a seat frees up on a TCDD train. | Python |
| 04 | [Chelebi](https://github.com/AbdulsametDeveli/Chelebi) | An Android app for sharing nature spots (waterfalls, camp sites, trails) on a map, with ratings, favourites, hazard reports and a moderation panel. | Java, Firebase |

#### // EARLIER: C++

| | Project | What it does | Stack |
| --- | --- | --- | --- |
| 05 | [Maze solver](https://github.com/AbdulsametDeveli/labirent-cozucu) | A mouse finds its way out of a maze read from a text file, animated step by step in the terminal. Backtracking depth-first search on a linked-list stack written from scratch; mazes with no exit are detected, not looped on. With [Ramazan Acar](https://github.com/rmzncr); CI builds it on Windows, Linux and macOS. | C++ |

#### // EARLIER: DIGITAL HARDWARE

| | Project | What it does | Stack |
| --- | --- | --- | --- |
| 06 | [PicoRV32 RV32I toolchain](https://github.com/AbdulsametDeveli/Picorv32-rv32i-Toolchain) | An assembler and linker in C. RV32I assembly goes in; object files, then `.hex`, `.mem`, `.bin` and `.map` images for a PicoRV32 core on an FPGA come out. Team project, with tests and a GUI. | C, Verilog, Python |
| 07 | [AXI-Lite peripherals](https://github.com/AbdulsametDeveli/axi-lite-peripherals) | GPIO, I2C (master and slave on one bus) and a timer with prescaler and interrupt, each behind an AXI4-Lite interface and each with a testbench for Icarus Verilog. | Verilog |

#### // TEAM REPOSITORIES

| | Project | Contribution |
| --- | --- | --- |
| 17 commits | [Marmara-Bolgesi-Hackathon](https://github.com/talhacaglar/Marmara-Bolgesi-Hackathon) | Server, texture pipeline, upload checks and the viewer's lighting. |
| 3 commits | [NETAP_Tetris_Game](https://github.com/rmzncr/NETAP_Tetris_Game) | Tetris in C++ with raylib, with Ramazan Acar. Score panel, next-block preview, sound effects and the game-over state. |
| 1 commit | [rv32i-assembler-linker](https://github.com/talhacaglar/rv32i-assembler-linker) | README fix. |

---

Open an issue on any repository, or find me at [abdulsametdeveli.github.io](https://abdulsametdeveli.github.io) →
