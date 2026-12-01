# ShadowNet: Offline Emergency Messaging over Bluetooth Low Energy

**Purpose.** ShadowNet lets nearby Android phones exchange emergency (SOS) messages with **no internet or cellular signal**. Each phone stores a message and forwards it to other phones over Bluetooth Low Energy (BLE) until it reaches a responder.

![ShadowNet architecture](images/architecture.png)

**Architecture.** SOS or composed message → message generator (unique ID, priority, lifetime) → local database → validation and duplicate check → store-and-forward engine → BLE radio → relay phone or responder. GPS sharing and on-device AI classification are optional modules. Details, algorithms and formulas: [docs/ALGORITHMS_AND_VERIFICATION.md](docs/ALGORITHMS_AND_VERIFICATION.md).

![Store-and-forward example](images/store_and_forward_example.png)

## Setup
1. Install [Android Studio](https://developer.android.com/studio) and clone this repository.
2. Open the project and run it on an Android phone that supports Bluetooth Low Energy.
3. Allow the Bluetooth (and, if used, location) permissions when asked.
4. To run the verification simulation:
   ```bash
   pip install -r requirements.txt
   jupyter lab notebooks/shadownet_verification.ipynb
   ```

## Usage
1. Install the app on two or more phones and switch Bluetooth on.
2. Tap **SOS** or write a message on one phone.
3. Nearby phones discover it, check the message ID, store it and forward it until it reaches the responder. The delivery status updates as acknowledgements arrive.

## Results
Results come from a **simulation with random data**, not from field tests with real phones (see the notebook).
- All formula checks passed, and duplicate detection matched the true number of unique IDs (300 of 2,000 random arrivals).
- No message ever exceeded its hop limit in any run.
- With 40 simulated phones (15 random seeds), allowing up to 5 hops raised the delivery ratio from about 24% (direct delivery only) to about 90%.

![Delivery ratio versus number of phones](images/sweep_nodes.png)

## Reflection
My biggest technical hurdle was stopping messages from flooding the network. In a phone-to-phone relay, the same SOS can reach a device many times and loop between phones, wasting battery and airtime. I designed four rules: every message gets a unique ID, each phone remembers processed IDs and rejects repeats, a hop limit and lifetime stop old messages travelling forever, and hop-level acknowledgements prevent needless retries. Because I could not test dozens of real phones, I wrote a Python simulation with random movement to check these rules. It confirmed that no message exceeded its hop limit and that duplicates were rejected. It also showed many duplicate transmissions remain, so exchanging message-ID summaries before sending is my next improvement. I also learned to describe the project accurately as BLE store-and-forward, not the official Bluetooth Mesh protocol.

## Repository structure
`app/` Android project · `images/` diagrams and charts · `notebooks/` verification notebook · `docs/` algorithms and formulas · `data/` optional dataset format
