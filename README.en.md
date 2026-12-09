# LLaMA2-on-OpenLA500

[简体中文](README.md) · English

This project runs a small language model on the Loongson cloud platform's Artix-7 XC7A200T FPGA. An OpenLA500 LoongArch32R CPU runs a bare-metal port of [llama2.c](https://github.com/karpathy/llama2.c) and offloads matrix–vector products to a custom AXI accelerator. Circuit Breakers (CICC0900647) won first prize in the national finals of the 9th CICC (Loongson Cup). [Competition brief](https://univ.ciciec.com/nd.jsp?id=882) · [Team write-up in Chinese](https://zhuanlan.zhihu.com/p/1961830081061184854)

## Using the repository

- **Run the competition demo.** Configure the FPGA with [soc_top.bit](bitstream/soc_top.bit), build the board version of `run.bin`, and load it into BaseRAM. Generated text appears on the serial console. [Build the program](#build-the-inference-program) · [Run the demo](#run-on-the-competition-cloud-platform)
- **Change the hardware.** Start with the SoC and accelerator top levels. After changing the RTL, rebuild the bitstream. A competition backup bitstream exposes accelerator status on LEDs. [SoC top](rtl/soc_top.sv) · [Accelerator top](rtl/ip/Co_processor/CB_top.v) · [Backup bitstream](bitstream/soc_top1.bit) · [FPGA build](#rebuild-the-fpga-project)
- **Check the platform in simulation first.** Start from the [HelloWorld files](helloworld_test/) and the [SoC testbench](sim/mycpu_tb.v); the Vivado simulation top `tb_top` loads `sdk/axi_ram.mif` as configured in [config.h](rtl/config.h).

## What to study

**Porting a C program to bare metal.** Read `build_transformer` and `build_tokenizer` to see how the program reads weights and vocabulary directly from arrays compiled into its image. When changing the model, check that the weights, runtime buffers, and stack fit the target memory map. [Inference source](sdk/software/apps/runc/run.c) · [Linker script](sdk/software/bsp/env/separate.lds)

**Connecting a C operator to hardware.** Search for `matmul(s->q` in the inference source. Follow the input vector, weights, and output buffer into `matmul`, then follow the register writes into the accelerator. Its controller coordinates DMA transfers and multiply–accumulate operations. When adapting this example to another SoC, check the register base address, cache maintenance, and completion interrupt against the target hardware. [Register definitions](sdk/software/apps/runc/hw_accelerator.h) · [Accelerator top](rtl/ip/Co_processor/CB_top.v) · [Controller](rtl/ip/Co_processor/cb_controll.v)

## Demo model

Andrej Karpathy released **stories260K** for llama2.c. This Llama 2 architecture model was trained on TinyStories and has about 260,000 parameters, five Transformer layers, a hidden dimension of 64 (FFN hidden dimension 172), a 512-token vocabulary, and a maximum sequence length of 512. The team embedded the FP32 weights and tokenizer in the executable as C arrays. [llama2.c](https://github.com/karpathy/llama2.c) · [Model card](https://huggingface.co/karpathy/tinyllamas) · [Embedded weights](sdk/software/apps/runc/stories_data.h) · [Tokenizer](sdk/software/apps/runc/tok512.h)

## How a matrix–vector product runs

The CPU is a single-issue, five-stage [Open-LA500](https://github.com/loongson-community/open-la500) core. The team expanded instruction and data caches to 4-way set-associative with WADD way prediction, upgraded the interconnect to a 2-master, 4-slave AXI crossbar, and integrated the accelerator under a 33 MHz `cpu_clk` and 50 MHz `sys_clk`; the `Dev_bus64` branch further explores a 64-bit main AXI data path. [AXI crossbar](rtl/ip/Bus_interconnects/AxiCrossbar_2x4.v)

All linear layers in forward inference—attention `Q/K/V/O`, feed-forward `W1/W2/W3`, and the output classifier—call `matmul`. Take an attention projection as an example: the CPU writes the buffer addresses and matrix dimensions through an uncached mapping window, flushes and invalidates the relevant D-Cache lines (`cacop` and `dbar`), and starts the accelerator. Using an output-stationary array of 32 parallel FP32 processing elements, the accelerator's hardware FSM automatically tiles arbitrary matrices into `32×64` blocks across rows and columns, streams data over DMA, and raises an interrupt upon completion so inference can resume. [Inference source](sdk/software/apps/runc/run.c) · [DMA controller](rtl/ip/Co_processor/axi_dma_controller.v) · [Multiply–accumulate unit](rtl/ip/Co_processor/mac_top.v)

![SoC and accelerator architecture](https://github.com/user-attachments/assets/16e24b3e-ce03-4ada-97e2-af41a4afb115)

## Build the inference program

On x86-64 Linux, install GNU Make and host GCC. The repository includes the LoongArch32R cross-toolchain and Picolibc. The application [Makefile](sdk/software/apps/runc/Makefile) defaults to `-DSIMU=1` (simulation UART timing); **for an FPGA board build, change `-DSIMU=1` to `-DSIMU=0` before compiling**. Run the following from the **repository root**:

```bash
export CICIEC_WINDOWS_HOME="$PWD"
export PATH="$PWD/sdk/toolchains/loongson-gnu-toolchain-8.3-x86_64-loongarch32r-linux-gnusf-v2.0/bin:$PATH"
make -C sdk/software/apps/runc
```

The build produces `sdk/software/apps/runc/obj/run.elf` and copies the program binary and simulation RAM image to `sdk/run.bin` and `sdk/axi_ram.mif`, overwriting existing files at those paths. `run.bin` is uploaded to BaseRAM on the cloud platform, while `axi_ram.mif` initializes SRAM in Vivado behavioral simulation. [Build rules](sdk/software/bsp/common_runc.mk)

## Run on the competition cloud platform

1. Confirm `sdk/run.bin` was built with `-DSIMU=0`.
2. Upload [soc_top.bit](bitstream/soc_top.bit) and start the FPGA.
3. Set the DIP switches to `0` and hold reset. In the SRAM download panel, select BaseRAM and write `run.bin`. Open the serial console at **115200 baud, 8 data bits, no parity, 1 stop bit (115200 8N1)**, then release reset to watch the generated story. Section 1.3 of the platform guide covers the workflow, and chapter 2 illustrates it with HelloWorld. [Platform guide in Chinese](doc/集创赛龙芯中科杯初赛发布包说明.pdf)

## Rebuild the FPGA project

The team used Vivado 2019.2, 2023.2, and 2024.2 with target part `xc7a200tfbg676-1`. Back up any existing work in `fpga/project/` before running the creation script, which deletes and recreates that directory.

A fresh clone needs `rtl/ip/PLL_2019_2/clk_pll.xci`, which Git ignores. To recreate the local clock configuration in Vivado Clocking Wizard, name the PLL `clk_pll`, use a 50 MHz single-ended input named `clk_in1`, request 33 MHz for `cpu_clk` and 50 MHz for `sys_clk`, and enable active-low reset `resetn` and the `locked` output. Place the XCI at the path above, then run from the repository root:

```bash
cd fpga
vivado -source create_project.tcl
```

The script sets the behavioral simulation top to `tb_top` (defined in [sim/mycpu_tb.v](sim/mycpu_tb.v)). To build a bitstream, set the synthesis top to `soc_top`, disable the unused `rtl/ip/Bus_interconnects/AxiCrossbar_1x4.v`, and run **Run Synthesis → Run Implementation → Generate Bitstream** in sequence. Vivado writes the new bitstream to the implementation run directory. [Project script](fpga/create_project.tcl) · [Board constraints](fpga/constraints/)

## Competition materials

The team's finals submissions are written in Chinese. Start with the [presentation](doc/finals/CICC0900647PPT.pdf) or [design paper](doc/finals/CICC0900647设计分享论文.pdf); the reports below preserve the design and experimental records submitted for the national finals.

| Focus | Team report (Chinese PDF) |
| --- | --- |
| Model port, SoC integration, and system verification | [System design report](doc/finals/CICC0900647系统设计报告.pdf) |
| Custom matrix accelerator interface and microarchitecture | [Custom IP report](doc/finals/CICC0900647自主IP报告.pdf) |
| Physical implementation of the base and complete SoCs | [Base SoC backend report](doc/finals/CICC0900647基础SOC后端报告.pdf) · [Complete SoC backend report](doc/finals/CICC0900647完整SOC后端报告.pdf) |

## Validation and performance

On the Loongson cloud FPGA platform (`xc7a200tfbg676-1`, 33 MHz `cpu_clk` / 50 MHz `sys_clk`), the team passed HelloWorld, system functionality, interrupt, CoreMark (**2.88 CoreMark/MHz**), and RT-Thread boot tests, and ran the `stories260K` inference demo. Post-implementation utilization on XC7A200T is **55,297 LUTs (41.33%), 87,800 FFs (32.81%), 20 BRAMs (5.48%), and 74 DSPs (10.00%)**, closing timing with **+0.069 ns** setup WNS and **+0.009 ns** hold WHS (0 failing endpoints). All board-level validation was conducted on the Loongson cloud platform without deployment to a local physical board.

![Cloud FPGA demo](https://github.com/user-attachments/assets/26924b9c-05de-4a28-b19f-b3e6f8236f0c)

After the competition, [@threepoint-s](https://github.com/threepoint-s) measured per-token latency and generation speed (tokens/s) with and without acceleration and contributed both comparison figures. [Original PR #11](https://github.com/WizLiang/LLaMA2-on-OpenLA500/pull/11)

![Inference comparison, first record](https://github.com/user-attachments/assets/014feee8-efd5-4052-86b8-66e99ce83df9)
![Inference comparison, second record](https://github.com/user-attachments/assets/062c5247-a43d-4f75-80b6-82020c4e2326)

<details>
<summary>FPGA implementation, setup and hold timing, and exploratory physical layout</summary>

![Implementation results](https://github.com/user-attachments/assets/7b955440-0f89-4815-8601-1dc929571563)
![Setup timing](https://github.com/user-attachments/assets/6acbf7a4-b0bb-44ba-b58f-fa457411a54a)
![Hold timing](https://github.com/user-attachments/assets/d36ca6af-7631-46cb-bec7-9dba3f72ea29)
![Exploratory physical layout](https://github.com/user-attachments/assets/dd843904-ad96-496b-848a-f0f73df0520e)

</details>

## Licensing

Licensing is documented per component:

- **Custom accelerator RTL**: Verilog source files (`*.v`) in `rtl/ip/Co_processor/` use [GPL-3.0](rtl/ip/Co_processor/LICENSE). Among them, `fp_add.v`, `fpadd_seq.v`, `fpmul_seq.v`, and `fpmul_seq_pipeline.v` contain implementations derived from a GPL-3.0 [upstream FPU](https://github.com/danshanley/FPU); the team revised the sequential logic, added a two-stage multiplier pipeline, and modified normalization, and the [processing element](rtl/ip/Co_processor/PE_core.v) uses the sequential adder and pipelined multiplier.
- **CPU core and base platform**: The OpenLA500 CPU core uses [MulanPSL-2.0](rtl/ip/open-la500/LICENSE). Remaining SoC peripherals, simulation files, and BSP code from the competition release retain their original copyright notices from Loongson Technology and respective authors.
- **Inference software and model**: The bare-metal inference port is derived from llama2.c under the [MIT license](sdk/software/apps/LICENSE.llama2.c), and the stories260K publisher lists MIT on the [model card](https://huggingface.co/karpathy/tinyllamas).

Share reproduction results or improvement suggestions in [Issues](https://github.com/WizLiang/LLaMA2-on-OpenLA500/issues).

## Repository traffic

<!-- traffic:start -->
Since 2026-11-08: **51 page views · 277 clones**. Traffic from the preceding year and a half was not archived. [Traffic details](doc/traffic/)
<!-- traffic:end -->
