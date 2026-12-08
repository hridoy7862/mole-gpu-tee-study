
# Mole: Breaking GPU TEE with GPU-Embedded MCU

**Research Paper Review and Technical Presentation**

**Presented by:** Md Reajul Karim Hridoy  
**Department:** Electrical and Electronic Engineering  
**Institution:** Rajshahi University of Engineering & Technology (RUET), Bangladesh

**Paper Authors:** Hongyi Lu, Yunjie Deng, Sukarno Mertoguno, Shuai Wang, and Fengwei Zhang

---

## 1. Overview

Graphics Processing Units (GPUs) are increasingly used in security-sensitive applications, including machine learning, computer vision, and confidential computing. GPU Trusted Execution Environments (TEEs) aim to protect sensitive GPU computations and data from potentially compromised operating systems.

This presentation reviews **Mole: Breaking GPU TEE with GPU-Embedded MCU**, a research work that identifies a security vulnerability in shim-style GPU TEEs.

The central finding is that an embedded Microcontroller Unit (MCU) inside Arm Mali GPUs can become an attack surface. Although GPU TEEs protect security-critical routines, they may leave firmware management outside the Trusted Computing Base (TCB). An attacker controlling the untrusted OS can exploit this design to inject malicious MCU firmware, access protected data, and manipulate computation results.

## 2. Background: GPU Trusted Execution Environments

GPU TEEs provide an isolated environment for executing sensitive GPU workloads.

Two common approaches are:

- **VM-style GPU TEEs:** Execute GPU tasks inside a virtual machine and include a larger portion of the GPU driver and management software in the trusted computing base. They offer stronger isolation but introduce a large TCB.
- **Shim-style GPU TEEs:** Include only security-critical GPU routines in the TCB, keeping other driver components outside it. This reduces TCB size but introduces additional trust assumptions.

The paper focuses on shim-style GPU TEEs, where firmware management is assumed to be non-security-critical.

### The GPU-Embedded MCU

Arm Mali GPUs contain an embedded MCU that schedules GPU tasks and communicates with the CPU. The MCU is initialized by untrusted software and remains active during GPU execution.

The paper demonstrates that this component can execute malicious firmware and interfere with secure GPU operations.

<img width="975" height="457" alt="image" src="https://github.com/user-attachments/assets/f06d439f-3265-4952-9331-c7b6be081314" />

## 3. Existing Arm Security Mechanisms and Their Limitations

The presentation examines several security mechanisms used in Arm-based systems.

### 3.1 TrustZone and TZASC

Arm TrustZone separates execution into Secure World and Normal World. The TrustZone Address Space Controller (TZASC) regulates peripheral access to secure memory.

**Limitation:** TZASC cannot distinguish between internal GPU components such as the MCU and Compute Units.

### 3.2 Two-Stage Address Translation

Two-stage translation provides memory isolation:

- Stage 1 translates Virtual Address (VA) to Intermediate Physical Address (IPA).
- Stage 2 translates IPA to Physical Address (PA).

**Limitation:** The presentation explains that the CPU-oriented translation mechanism does not provide sufficient isolation against a malicious GPU MCU.

### 3.3 System Memory Management Unit (SMMU)

The SMMU controls memory access from peripheral devices such as GPUs and blocks unauthorized DMA access.

**Limitation:** It cannot distinguish between GPU Compute Units and the embedded MCU.

### 3.4 Confidential Compute Architecture (CCA)

Arm CCA uses Granule Protection Checks (GPC) and Granule Protection Tables (GPT) to enforce memory ownership and access permissions.

**Limitation:** CCA also cannot distinguish internal GPU components, leaving the MCU as a potential attack surface.

<img width="812" height="360" alt="image" src="https://github.com/user-attachments/assets/e4f605fa-3245-4324-b30e-99b5055886a0" />

## 4. Motivation and Threat Model

The paper is motivated by two key observations:

1. **Powerful MCU:** The embedded MCU is a programmable processor capable of executing firmware that can spy on or modify secure GPU tasks.
2. **Ambiguous security boundary:** Existing Arm security mechanisms cannot adequately distinguish the GPU's internal MCU from its Compute Units.

### Threat Model

The Mole attack assumes that the adversary controls:

- The operating system kernel.
- The GPU driver, which is outside the TCB in shim-style GPU TEEs.

The attack exploits the assumption that firmware management is not security-critical.

The paper focuses on shim-style GPU TEEs. It does not demonstrate the same attack against VM-style GPU TEEs, which trust a more comprehensive firmware-loading path.

## 5. Understanding the GPU MCU Architecture

The embedded MCU uses a Cortex-M processor with an Armv7-M instruction set.

The presentation highlights several architectural characteristics:

- A custom MMU with 16 address spaces and three-level page tables.
- An MPU supporting eight memory regions.
- Shared memory accessible by both the MCU and CPU.
- Interrupt channels used for communication between the MCU and CPU.

A significant weakness is that the MCU's MMU configuration is controlled by the OS kernel rather than the TEE. The MPU can also be reconfigured by attacker-installed firmware.

These characteristics provide opportunities for malicious code execution and unauthorized memory access.

<img width="982" height="412" alt="image" src="https://github.com/user-attachments/assets/853e1a42-caff-43b1-adf0-58b6b8be1582" />

## 6. Attack Methodology

The Mole attack is explained through several stages.

### 6.1 Firmware Tampering

The GPU firmware is loaded by the untrusted kernel from the `/lib/firmware` directory.

The authors modify the firmware by inserting shellcode into the reset handler. The shellcode writes a recognizable value (`0xdeadbeef`) into shared memory.

When the MCU executes the modified firmware, the value appears in shared memory. This demonstrates that the untrusted kernel can tamper with MCU firmware without an effective firmware verification mechanism.

### 6.2 Bypassing Memory Protection

The attack investigates how the MCU can access secure memory despite existing GPU TEE protections.

The authors demonstrate two important weaknesses:

- During GPU initialization, the untrusted kernel can modify the GPU MMU page tables and map secure memory into the MCU's address space.
- The MCU can use its modified memory mappings to access secure data and copy it into non-secure shared memory.

The presentation also explains an experiment using TZASC, where a secure memory region is configured to allow GPU access while blocking other non-secure access.

The malicious MCU exploits its position inside the GPU to bypass the intended isolation.

### 6.3 Triggering Malicious Code

The MCU communicates with the CPU through interrupt channels.

The presentation discusses:

- **IRQ 2:** Used by the MCU to wake up when a new GPU task arrives.
- **IRQ 0:** Used when a task finishes and the MCU notifies the CPU that results are ready.

The interrupt mechanism provides entry points for executing attacker-controlled code during regular GPU operations.

### 6.4 Bypassing the MCU MPU

The MCU includes a Memory Protection Unit (MPU) that restricts executable memory.

The default configuration allows execution in a limited 2 MB memory region, from `0x800000` to `0x820000`.

The authors demonstrate that modified firmware can reconfigure the MPU and expand the executable region, allowing malicious shellcode to execute beyond the original restriction.

### 6.5 Shellcode Injection

The injected shellcode implements a memory-copying routine.

It uses source and destination addresses to copy data between memory regions. This functionality supports both data exfiltration and result manipulation.

<img width="975" height="242" alt="image" src="https://github.com/user-attachments/assets/f76489fd-21d4-4057-9136-265ace2c3cea" />


## 7. Mole Attack Workflow

The attack can be understood through three major stages.

### Stage 1: Initialization

The untrusted OS kernel loads malicious firmware into the GPU's embedded MCU during GPU initialization.

### Stage 2: Data Exfiltration

1. A user application submits a secure GPU task.
2. The kernel places the relevant memory address and size in shared memory.
3. The malicious MCU accesses the secure memory using the supplied address.
4. Sensitive data is copied into non-secure shared memory.

### Stage 3: Result Tampering

1. The attacker prepares fake computation results in shared memory.
2. The malicious MCU writes the fake results into secure memory.
3. The application receives the modified results without knowing that they have been tampered with.

<img width="970" height="502" alt="image" src="https://github.com/user-attachments/assets/1b344902-19fd-4f40-8b85-9a9974ff1e19" />

## 8. Practical Demonstrations

The presentation discusses two application-level demonstrations.

### 8.1 Extracting Secrets from GPU-Embedded AES Applications

Mole can extract sensitive data, including secret keys, from in-GPU AES applications by exploiting the MCU's ability to access protected memory.

### 8.2 Tampering with Object Detection Results

The paper demonstrates result manipulation using YOLOv4-tiny.

The model uses two output layers:

- 13 × 13 grid.
- 26 × 26 grid.

Each grid cell predicts three bounding boxes, with 85 values per bounding box:

- One confidence score.
- Four bounding-box coordinates.
- Eighty class probabilities.

The attacker prepares fake outputs with the same dimensions and manipulates the results stored in secure memory.

This demonstrates that Mole can affect not only data confidentiality but also the integrity of GPU computations.

<img width="462" height="311" alt="image" src="https://github.com/user-attachments/assets/97f016d2-8a0c-4c34-929d-5259002a918a" />


## 9. Performance Evaluation

The presentation reports the overhead of Mole across Rodinia benchmarks and neural network models.

### 9.1 Rodinia Benchmark Results

| Benchmark | Size (MB) | GPU TEE Time (ms) | Mole Time (ms) | Overhead (ms) |
|---|---:|---:|---:|---:|
| KNN | 0.49 | 139.3 | 153.8 | 14.5 |
| LUD | 16.0 | 1929.2 | 2235.1 | 305.9 |
| H3D | 24.0 | 4161.8 | 4693.8 | 532.0 |
| PF | 38.1 | 1065.8 | 1873.4 | 807.6 |
| GS | 32.0 | 19914.0 | 20665.9 | 751.9 |
| LMD | 63.4 | 5318.6 | 6713.9 | 1395.3 |

The reported average data-exfiltration speed across these workloads is approximately **41.1 MB/s**.

### 9.2 Neural Network Results

| Model | Size (MB) | GPU TEE Time (ms) | Mole Time (ms) | Overhead (ms) |
|---|---:|---:|---:|---:|
| LeNet-5 | 0.47 | 1833.9 | 1854.7 | 20.9 |
| SqueezeNet | 10.0 | 2425.9 | 2637.6 | 211.8 |
| MobileNet-v1 | 16.2 | 8628.2 | 8976.5 | 348.4 |
| YOLOv4-tiny | 48.2 | 6295.8 | 7338.6 | 1042.8 |

The reported average exfiltration speed for neural network workloads is approximately **40.5 MB/s**.

The presentation also reports that output tampering can be completed in less than 1 ms.

## 10. Countermeasures

The paper discusses three potential countermeasures.

### 10.1 Secure Firmware Management

Move firmware handling from the untrusted kernel into a trusted shim layer.

**Advantages:**
- Prevents the untrusted kernel from modifying MCU firmware.
- Compatible with shim-style GPU TEEs.

**Drawbacks:**
- Requires migrating more than 60 KLoC from the kernel GPU driver.
- Increases TCB size and complexity.

### 10.2 Firmware Signature Verification

Require vendors to digitally sign firmware and verify its signature before loading.

**Advantages:**
- Provides cryptographic firmware integrity verification.
- Prevents unauthorized firmware modification at load time.

**Drawbacks:**
- Requires a secure firmware-loading environment.
- Does not independently prevent post-verification memory modification.
- Introduces additional TCB and design complexity.

### 10.3 MCU-Level Isolation

Partition the MCU into Secure MCU (S-MCU) and Non-secure MCU (NS-MCU).

Only trusted components should configure the Secure MCU, and secure tasks should execute within the isolated component.

**Advantages:**
- Provides hardware-level separation.
- Reduces the attack surface.

**Drawbacks:**
- Requires hardware redesign.
- May affect compatibility with existing task-dispatch mechanisms.
- Can introduce synchronization and performance challenges.

<img width="1142" height="560" alt="image" src="https://github.com/user-attachments/assets/ed7dfac5-2242-4c5e-9a3b-926a03696295" />

## 11. Limitations and Critical Observations

The presentation identifies several limitations of the Mole attack:

- **High privilege assumption:** The attacker is assumed to control the OS kernel, which is already a powerful adversary.
- **Limited GPU vendor coverage:** The attack was demonstrated on Arm Mali GPUs. The presentation does not establish equivalent attacks against NVIDIA or AMD GPUs.
- **Firmware reverse engineering:** Exploiting the attack requires understanding closed-source firmware, which may not always be practical.
- **Weak firmware protection:** The attack benefits from the absence of firmware signature verification and weaknesses in the MCU's MPU configuration.

These limitations are important when evaluating the generalizability of the attack to other GPU architectures and TEE designs.

## 12. Conclusion

Mole demonstrates how an overlooked internal component of a GPU can undermine the security guarantees of GPU Trusted Execution Environments.

By exploiting the embedded MCU and the lack of secure firmware management, the attack enables unauthorized access to sensitive GPU memory and manipulation of computation results.

The key lesson is that securing a GPU TEE requires considering not only the main GPU execution units but also its internal management components, firmware-loading mechanisms, and memory-access paths.

The work highlights the importance of secure firmware verification, hardware-level isolation, and comprehensive threat modeling in future GPU TEE architectures.

## 13. Research Relevance

This paper is particularly relevant to the study of:

- Hardware Security and Trusted Execution Environments.
- GPU Security and Confidential Computing.
- SoC Security and Hardware-Assisted Isolation.
- Firmware Security and Secure Boot.
- Memory Protection and DMA Security.
- Security Analysis of Complex Hardware Architectures.

It also illustrates how a component outside the conventional TCB can become a critical attack surface and compromise the security of an otherwise protected system.

## 14. Presentation

The complete presentation reviewing the Mole attack is available here:

[**View Mole Attack Presentation (PDF)**](./Mole_Attack_on_GPU_TEEs_Presentation.pdf)

---

**Research Paper:**  
Hongyi Lu, Yunjie Deng, Sukarno Mertoguno, Shuai Wang, and Fengwei Zhang, *Mole: Breaking GPU TEE with GPU-Embedded MCU.*

