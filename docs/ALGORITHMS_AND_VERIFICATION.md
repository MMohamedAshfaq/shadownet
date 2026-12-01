# ShadowNet: An Offline AI-Based Emergency Communication Network Using Bluetooth Low Energy Mesh

ShadowNet lets nearby Android smartphones exchange emergency (SOS) messages **without internet or cellular coverage**. Messages are stored on each phone and forwarded phone-to-phone over Bluetooth Low Energy (BLE) until they reach a responder.

> **Terminology.** ShadowNet is described here as a *BLE-based multi-hop store-and-forward network*. The official Bluetooth Mesh protocol is a separate specification and is cited only as background. On-device AI classification is an optional module. All results in Section 8 come from a simulation with random data, not from field tests with real phones.

---

## Contents

1. [Architecture](#1-architecture)
2. [Algorithms](#2-algorithms)
3. [Mathematical formulation](#3-mathematical-formulation)
4. [Complete algorithm (pseudocode)](#4-complete-algorithm-pseudocode)
5. [Verification and validation objectives](#5-verification-and-validation-objectives)
6. [Architecture and reference mapping](#6-architecture-and-reference-mapping)
7. [How to run the verification notebook](#7-how-to-run-the-verification-notebook)
8. [Verification results (synthetic data)](#8-verification-results-synthetic-data)
9. [Limitations](#9-limitations)
10. [Repository structure](#10-repository-structure)
11. [References](#11-references)

---

## 1. Architecture

![ShadowNet architecture](../images/architecture.png)

*The diagram shows the proposed architecture. Rename the boxes to match your actual classes and modules.*

| Layer | Component | Purpose |
|---|---|---|
| Application | User interface | SOS button, message composer, inbox and delivery status |
| Application | Message generator | Creates a unique `Message_ID`, type, priority and lifetime |
| Application | GPS module (optional) | Adds coordinates when location sharing is enabled |
| Application | AI classifier (**optional**) | Predicts the emergency category on the device |
| Processing | Validation and duplicate detection | Rejects messages whose ID was already processed |
| Processing | Store-and-forward engine | Decides whether a message may be forwarded and updates the hop count |
| Processing | Acknowledgement manager | Tracks hop-level acknowledgements, retries and message status |
| Storage | Local database | Messages, seen IDs, delivery status and forwarding buffer |
| Communication | BLE scanner | Discovers nearby ShadowNet devices |
| Communication | BLE advertiser / GATT | Sends and receives message packets |

### Store-and-forward example

![Three-device scenario](../images/store_and_forward_example.png)

Phone A creates an SOS. Phone B validates and stores it, then forwards it when Phone C comes into range. Phone C marks it as delivered. Phone A and Phone C never need to be in range of each other at the same time.

---

## 2. Algorithms

The project is divided into five logical algorithms.

### Algorithm 1: Emergency message generation and classification

**Input:** user message, emergency category, optional GPS coordinates. **Output:** structured emergency message.

1. Receive the message from the user.
2. Generate a unique `Message_ID`.
3. Identify whether it is a normal message or an emergency SOS.
4. If AI classification is implemented, classify the message with the on-device model. Otherwise use the category chosen by the user.
5. Determine the emergency category (for example Medical, Fire, Flood, General Help).
6. Assign the corresponding priority.
7. Retrieve GPS coordinates if location sharing is enabled.
8. Store the message in the local database.
9. Pass the message to the BLE communication module.

### Algorithm 2: BLE device discovery and communication

**Input:** Bluetooth-enabled Android phone. **Output:** nearby devices and a communication link.

1. Check that Bluetooth is enabled.
2. Request the required Bluetooth permissions.
3. Start BLE scanning.
4. Discover nearby compatible ShadowNet devices.
5. Identify participating devices by their application-level identifiers.
6. Establish the supported BLE connection.
7. Exchange message information between the connected devices.
8. Continue discovery according to the application configuration.

### Algorithm 3: Message validation and duplicate detection

**Input:** incoming message. **Output:** validated message or duplicate rejection.

1. Receive the incoming message.
2. Extract its `Message_ID`.
3. Check whether the ID exists in the local database.
4. If it exists, reject the duplicate.
5. Otherwise validate the message content.
6. Store the valid message and update its reception status.
7. Pass the message to the forwarding module if forwarding is required.

### Algorithm 4: Store-and-forward message transmission (core networking algorithm)

**Input:** validated message and available neighbors. **Output:** message delivered, or kept for later forwarding.

1. Retrieve the validated message from local storage.
2. Check the destination identifier.
3. Identify available neighboring ShadowNet devices.
4. Check whether the message was already delivered.
5. Verify the remaining hop limit and lifetime.
6. Select an eligible neighbor.
7. Transfer the message over BLE.
8. The receiver validates and stores it (Algorithm 3).
9. If the destination is reached, update the delivery status.
10. Otherwise keep the message and forward it at a suitable later contact.
11. Stop when the message expires or the hop limit is reached.

### Algorithm 5: Delivery acknowledgement

**Input:** message transmission and receiver confirmation. **Output:** updated delivery status.

1. Transmit the message to the next device.
2. Wait for a reception acknowledgement.
3. If an acknowledgement arrives, update the status.
4. If the destination confirms receipt, mark the message as **Delivered**.
5. If no acknowledgement arrives before the timeout, keep the message and retry according to the forwarding policy.
6. Stop retrying when the message expires or the retry limit is reached.

> A **hop-level** acknowledgement only confirms that the *next* phone received the message. It does not mean the final destination has it. Track the two statuses separately.

---

## 3. Mathematical formulation

Notation: $H$ = current hop count, $H_{\max}$ = maximum hops, $T$ = remaining lifetime, $S_{seen}$ = set of Message IDs already processed.

### 3.1 Optional AI classification (Algorithm 1)

$$\hat{c}=\arg\max_{c\in C}P(c\mid m)$$

$m$ is the input message, $C$ the set of categories, $P(c\mid m)$ the predicted probability of category $c$. This applies **only if a real classification model is integrated**. Rule-based classification must not be described as AI-based.

### 3.2 Communication model (Algorithm 2)

$$D_i \leftrightarrow D_j$$

$D_i$ is the source phone, $D_j$ a nearby phone, and $\leftrightarrow$ means two-way communication when supported.

### 3.3 Duplicate detection (Algorithm 3)

$$V(M)=\begin{cases}0, & ID(M)\in S_{seen}\\ 1, & ID(M)\notin S_{seen}\end{cases}$$

$V(M)=0$ means duplicate, $V(M)=1$ means new message.

### 3.4 Forwarding condition and hop update (Algorithm 4)

$$F(M)=\begin{cases}1, & H<H_{\max}\ \text{and}\ T>0\\ 0, & \text{otherwise}\end{cases}$$

$$H_{new}=H_{old}+1$$

### 3.5 Delivery status (Algorithm 5)

$$S(M)\in\{\text{Pending, Received, Delivered, Failed}\}$$

### 3.6 Performance metrics

**Packet delivery ratio**

$$PDR=\frac{N_r}{N_s}\times 100$$

$N_r$ is the number of unique messages received, $N_s$ the number sent. Example: $\frac{90}{100}\times 100 = 90\%$.

**Average delivery delay**

$$D_{avg}=\frac{1}{N}\sum_{i=1}^{N}\left(t_{r_i}-t_{s_i}\right)$$

**Average hop count**

$$H_{avg}=\frac{\sum_{i=1}^{N}H_i}{N}$$

**Classification accuracy (only if the AI module is implemented)**

$$Accuracy=\frac{N_{correct}}{N_{total}}\times 100$$

**Energy consumption** (use a consistent unit such as mWh or joules, not battery percentages)

$$E_{consumed}=E_{initial}-E_{final}$$

---

## 4. Complete algorithm (pseudocode)

```text
START

1.  Receive the message from the user.
2.  Generate a unique Message_ID.
3.  Identify the message type (normal message or emergency SOS).
4.  IF AI classification is implemented THEN
        category = argmax P(c | message)
    ELSE
        category = category selected by the user
    END IF
5.  Assign priority from the category.
6.  IF location sharing is enabled THEN
        Retrieve GPS coordinates.
    END IF
7.  Store the message in the local database.
8.  Discover nearby ShadowNet devices.
9.  WHILE message is not expired AND F(M) = 1:
        Identify available neighboring devices.
        FOR each eligible neighboring device:
            Transmit the message using BLE.
            Receiver validates the Message_ID.
            IF V(M) = 1 (not a duplicate) THEN
                Receiver stores the message locally.
                Receiver sends a hop-level acknowledgement.
                H = H + 1
                IF destination is reached THEN
                    Send delivery acknowledgement.
                    Update status as DELIVERED.
                    STOP forwarding.
                ELSE
                    Retain message for forwarding.
                END IF
            ELSE
                Ignore the duplicate message.
            END IF
        END FOR
        IF destination is not reached THEN
            Retain message for future forwarding.
        END IF
    END WHILE
10. Update the final message status (DELIVERED or FAILED).

END
```

---

## 5. Verification and validation objectives

| # | Objective | How it is checked |
|---|---|---|
| 1 | Verify the architecture | All components (BLE discovery, messaging, forwarding, GPS, storage) are identified and connected as in the diagram |
| 2 | Verify BLE communication | Nearby phones discover each other and communicate with no internet or cellular connection |
| 3 | Validate message transmission | Messages are generated, sent, received and stored without loss or duplication |
| 4 | Verify message forwarding | An intermediate phone receives and forwards a message (store-and-forward) |
| 5 | Validate SOS and GPS | SOS alerts and coordinates are generated, shared and displayed offline |
| 6 | Verify storage and duplicate detection | Messages persist locally; repeated IDs are rejected |
| 7 | Validate the optional AI classifier | Messages are assigned sensible categories (only if the AI module exists) |
| 8 | Evaluate performance | Delivery ratio, delay, hop count, range, connectivity stability and resource use |
| 9 | Verify reliability and compatibility | Behavior under intermittent connectivity, different devices and distances |
| 10 | Validate against research | Design matches the BLE and store-and-forward concepts in the literature |

Objectives 3, 4, 6, 7 and 8 are checked **on the formulas and logic** by the notebook in this repository, using random data. Objectives 1, 2, 5 and 9 need the real app and real phones.

---

## 6. Architecture and reference mapping

| Architecture component | Related reference | Connection |
|---|---|---|
| BLE communication | [1], [2] Bluetooth specifications | Short-range wireless communication between nearby devices |
| Store-and-forward messaging | [3], [4], [5] delay-tolerant and opportunistic routing | Storing and forwarding messages when connectivity is intermittent |
| Duplicate suppression and hop limit | [4], [5] | Epidemic routing shows the cost of unlimited copies; Spray and Wait bounds them |
| Optional on-device AI | [6], [7], [8], [9] | Running text classifiers locally without a cloud service |
| Performance evaluation | Section 3.6 metrics | Delivery success, delay, reliability and resource usage |

The reference numbers refer to Section 11 of this README. If your Review 1 report uses a different list, map to that list instead.

---

## 7. How to run the verification notebook

```bash
pip install -r requirements.txt
jupyter lab notebooks/shadownet_verification.ipynb
```

The notebook works in two modes:

* **Without a dataset (default):** everything is generated from random numbers, including phone positions, movement, message times and the text for the AI classifier.
* **With a dataset:** put `data/emergency_messages.csv` (columns `text,label`) in the `data` folder. The classifier cell loads it automatically. See `data/README.md`.

It checks, in order: the formulas against hand-calculated values, duplicate detection on a random ID stream, the optional classifier, and a random-mobility store-and-forward simulation with sweeps over node count, $H_{\max}$ and packet loss. Every check uses an `assert`, so the notebook stops with an error if any formula or rule is wrong. The simulation uses a fixed seed, so you get the same numbers each time.

---

## 8. Verification results (synthetic data)

> **These numbers come from a simulation with random data. They prove the logic and formulas behave correctly. They are not field measurements from real phones, and the energy values use abstract units.**

Simulation setup: phones move randomly in a 300 m × 300 m area, BLE range 30 m, 1 s time steps, 900 s per run, 30 messages per run, message lifetime 600 s, 3 retries per neighbor, one fixed responder. Each configuration is averaged over 15 random seeds (mean ± standard deviation).

### 8.1 Formula and logic checks

| Check | Result |
|---|---|
| 13 formula checks against hand-calculated values (PDR, $D_{avg}$, $H_{avg}$, accuracy, energy, $V(M)$, $F(M)$, hop update, argmax) | All passed |
| Duplicate detection on 2,000 random arrivals from 300 possible IDs | 300 processed, 300 unique IDs: exact match |
| $\hat{c}=\arg\max P(c\mid m)$ versus the library prediction | Identical labels |
| Accuracy formula versus library accuracy | Identical (94.33%, 566 of 600 test messages) |
| Hop count never above $H_{\max}$ in every run; with $H_{\max}=1$ every delivery has exactly 1 hop | Held |
| Delivered status count equals $N_r$; PDR from the formula equals the count from status | Held |

The 94.33% accuracy was measured on **synthetic template text with random typos**. It only shows the classification pipeline and formula work. It says nothing about accuracy on real emergency messages.

### 8.2 One example run (40 phones, seed 7)

| Metric | Value |
|---|---|
| Messages sent / delivered | 30 / 26 |
| PDR | 86.67% |
| $D_{avg}$ | 311.1 s |
| $H_{avg}$ | 3.81 hops |
| Average energy consumed per phone | 1,801.8 units |
| Transmission attempts | 4,688 |
| Duplicate arrivals rejected by $V(M)$ | 3,422 |
| Final status | Delivered 26, Failed 4 |

The large number of rejected duplicates shows that the basic scheme creates a lot of redundant traffic. Reducing it (for example by exchanging message-ID summaries before sending) is a sensible future improvement.

### 8.3 Effect of the number of phones

![PDR, delay and hop count versus number of phones](../images/sweep_nodes.png)

| Phones | PDR (%) | $D_{avg}$ (s) | $H_{avg}$ |
|---|---|---|---|
| 10 | 33.78 ± 25.88 | 223.0 | 1.58 |
| 20 | 56.00 ± 26.67 | 261.1 | 2.67 |
| 30 | 73.56 ± 18.58 | 253.5 | 3.29 |
| 40 | 89.56 ± 7.33 | 251.8 | 3.64 |
| 60 | 90.22 ± 9.55 | 217.3 | 4.04 |
| 80 | 93.33 ± 8.16 | 195.7 | 4.18 |

More phones means more contacts, so delivery rises clearly and then levels off above about 40 phones. Delay does not fall steadily, and the variation between seeds is large, so treat the delay trend as weak.

### 8.4 Effect of the hop limit and packet loss

![PDR versus H_max and packet loss](../images/sweep_hmax_loss.png)

| $H_{\max}$ | PDR (%) | $H_{avg}$ |
|---|---|---|
| 1 (direct only) | 24.22 ± 10.65 | 1.00 |
| 2 | 43.78 ± 16.90 | 1.74 |
| 3 | 69.78 ± 11.44 | 2.48 |
| 5 | 89.56 ± 7.33 | 3.64 |
| 8 | 85.11 ± 21.19 | 4.55 |

| Packet loss | PDR (%) |
|---|---|
| 0.0 | 83.33 ± 13.51 |
| 0.1 | 89.56 ± 7.33 |
| 0.3 | 81.11 ± 14.94 |
| 0.5 | 83.78 ± 16.66 |
| 0.7 | 73.78 ± 16.90 |

What these show:

* **Forwarding helps.** Allowing multi-hop forwarding raises the PDR from about 24% (direct only) to about 90% at $H_{\max}=5$. This is the main result supporting the store-and-forward design.
* **Beyond about 5 hops there is no clear gain.** $H_{\max}=8$ is not better than 5; the difference is within the standard deviation.
* **Packet loss has only a weak effect here.** Retries and a long message lifetime hide most of the loss, and only 70% loss gives a clearly lower PDR. The small differences between 0.0, 0.1, 0.3 and 0.5 are within the noise, so do not claim a smooth trend.

![Confusion matrix of the optional classifier on synthetic data](../images/confusion_matrix.png)

---

## 9. Limitations

* The simulation uses random movement and arbitrary parameters. Real crowds, buildings and radio interference will behave differently, so field tests with real phones are needed.
* Android restricts background BLE scanning and advertising, and range is usually only tens of meters indoors.
* The simple forwarding scheme produces many duplicate transmissions (Section 8.2).
* Security is not part of this README's verification. Messages need authentication and encryption so that false SOS messages cannot be injected.
* The AI classifier results are on synthetic text only.

---

## 10. Repository structure

```text
.
├── README.md                  (one-page overview)
├── docs/
│   └── ALGORITHMS_AND_VERIFICATION.md   (this file)
├── requirements.txt
├── images/
│   ├── architecture.png
│   ├── store_and_forward_example.png
│   ├── sweep_nodes.png
│   ├── sweep_hmax_loss.png
│   └── confusion_matrix.png
├── notebooks/
│   └── shadownet_verification.ipynb
└── data/
    └── README.md          (optional dataset format)
```

---

## 11. References

[1] Bluetooth SIG, "Mesh profile specification," version 1.0.1, 2019.

[2] Bluetooth SIG, "Bluetooth core specification," version 5.3, 2021.

[3] K. Fall, "A delay-tolerant network architecture for challenged internets," in *Proc. ACM SIGCOMM*, 2003, pp. 27-34.

[4] A. Vahdat and D. Becker, "Epidemic routing for partially-connected ad hoc networks," Duke Univ., Tech. Rep. CS-2000-06, 2000.

[5] T. Spyropoulos, K. Psounis, and C. S. Raghavendra, "Spray and wait: An efficient routing scheme for intermittently connected mobile networks," in *Proc. ACM SIGCOMM Workshop Delay-Tolerant Netw.*, 2005, pp. 252-259.

[6] A. Joulin, E. Grave, P. Bojanowski, and T. Mikolov, "Bag of tricks for efficient text classification," in *Proc. EACL*, 2017, pp. 427-431.

[7] V. Sanh, L. Debut, J. Chaumond, and T. Wolf, "DistilBERT, a distilled version of BERT: Smaller, faster, cheaper and lighter," arXiv:1910.01108, 2019.

[8] B. Jacob *et al.*, "Quantization and training of neural networks for efficient integer-arithmetic-only inference," in *Proc. IEEE/CVF CVPR*, 2018, pp. 2704-2713.

[9] P. Warden and D. Situnayake, *TinyML: Machine Learning with TensorFlow Lite on Arduino and Ultra-Low-Power Microcontrollers*. O'Reilly Media, 2019.
