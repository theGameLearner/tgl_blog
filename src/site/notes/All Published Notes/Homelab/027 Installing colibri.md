---
{"dg-publish":true,"permalink":"/all-published-notes/homelab/027-installing-colibri/"}
---

created: 2026-10-23
updated: 2026-10-23

> [!Note]
> Not working well on my machine, might work on other machines



I want to install Colibri on my main machine, but the steps will be similar to what we use in any homelab.
```sh
Thu Oct 22, 12:27:28 AM "~/Documents"|
thegamelearner@thegamelearner-MS-7E12:$ cd AI_Models/

Thu Oct 22, 12:27:34 AM "~/Documents/AI_Models"|
thegamelearner@thegamelearner-MS-7E12:$ sudo apt install git python3 build-essential -y

Thu Oct 22, 12:28:00 AM "~/Documents/AI_Models"|
thegamelearner@thegamelearner-MS-7E12:$ git clone https://github.com/JustVugg/colibri

Thu Oct 22, 02:36:12 AM "~/Documents/AI_Models"|
thegamelearner@thegamelearner-MS-7E12:$ cd colibri


Thu Oct 22, 02:36:24 AM "~/Documents/AI_Models/colibri"|
thegamelearner@thegamelearner-MS-7E12:$ ./start-here.sh
colibri setup

Your machine
  CPU     AMD Ryzen 9 7900X 12-Core Processor, 12 cores (24 threads), AVX2, AVX512F, AVX512_VNNI, AVX512_BF16
  RAM     66.5 GB (46.2 GB free now)
  Disk    354 GB free in /home/thegamelearner/colibri-models
  GPU     AMD Radeon RX 7800 XT (RADV NAVI32) via Vulkan 1.4.318 (discrete, 13.0 GB budget)
  System  Linux Mint 22.2

Models that fit this machine
  (fits = the dense part, which always stays in RAM, plus a minimum expert cache fit in RAM, and the download fits on the disk)
   1) Qwen3.6-35B-A3B                   23 GB   runs from RAM         [recommended]
      general chat with thinking and tools; int4-gs64 container; the whole model fits in RAM (20 GB)
   2) Qwen3-Coder-30B-A3B               19 GB   runs from RAM
      coding model with tool calls, no thinking; int4-gs64 container; the whole model fits in RAM (18 GB)
   3) DeepSeek V4 Flash REAP 150B       85 GB   streams from the SSD
      pruned DeepSeek V4 Flash (132 of 256 experts), official fp4/fp8 weights; dense part 7.9 GB stays in RAM, the experts stream from the SSD (a fast NVMe drive makes it faster)
   4) DeepSeek V4 Flash                167 GB   streams from the SSD
      284B, official checkpoint, no conversion; dense part 7.9 GB stays in RAM, the experts stream from the SSD (a fast NVMe drive makes it faster)
   5) MiMo-V2.6 Flash                  172 GB   streams from the SSD
      309B with vision and tools, official checkpoint; dense part 24 GB stays in RAM, the experts stream from the SSD (a fast NVMe drive makes it faster)
   6) Qwen3.8-Flash-Next               186 GB   streams from the SSD
      125B + 51B n-gram, official FP8 checkpoint (pinned revision); dense part 8 GB stays in RAM, the experts stream from the SSD (a fast NVMe drive makes it faster)
  (1 more fit too: `--all` lists them, `--model ID` picks one)
  (5 more need more RAM or disk: `coli setup --list` shows why)
Choose a model [Enter = 1]: 1

Model: Qwen3.6-35B-A3B (Kreuzzelg/qwen36-35b-a3b-colibri-i4-gs64) -> /home/thegamelearner/colibri-models/qwen36-35b

Engine: qwen36 with CPU (the GPU build is not possible yet: the engine runs on the CPU)
  to use the GPU through VULKAN, first run:  sudo apt install libvulkan-dev glslc mesa-vulkan-drivers
  Continue on the CPU for now (rerun after installing to switch)? [Y/n] n

setup stopped: stopped so you can install the GPU packages; rerun afterwards

```

I used option 1 after running `apt install libvulkan-dev glslc mesa-vulkan-drivers`.

```sh

Thu Oct 22, 02:38:35 AM "~/Documents/AI_Models/colibri"|
thegamelearner@thegamelearner-MS-7E12:$ apt install libvulkan-dev glslc mesa-vulkan-drivers

Thu Oct 22, 02:40:18 AM "~/Documents/AI_Models/colibri"|
thegamelearner@thegamelearner-MS-7E12:$ ./start-here.sh
```

`start-here.sh` will install the model and open the chat interface in the default browser.
when you close the browser tab, you can re-open it using the same `./start-here.sh` file.

> I tried with 2 models, the output keeps throwing errors and is not running smoothly.
> I uninstalled it.










---

[^1]: 
[^2]: 

