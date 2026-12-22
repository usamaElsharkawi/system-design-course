# #17 TCP & UDP

> **Core questions for this lecture**
> 1. What is TCP, why is the underlying network unreliable without it, what mechanisms does TCP use (three-way handshake, numbered segments, acknowledgments, retransmission, reordering) to guarantee complete and ordered delivery, and what overhead pays for those guarantees? *(documented below)*
> 2. What is UDP, how does its connectionless design optimize for speed and minimal latency, what guarantees does it skip, and who handles recovery if an application over UDP needs it? *(documented below)*
> 3. What are the key differences between TCP and UDP across connection setup, reliability, ordering, and performance overhead? *(documented below)*
> 4. How does the architectural principle *"not all data has the same value over time"* guide when to choose TCP (payments, web, files, email, databases) vs. UDP (live streaming, VoIP, gaming, DNS lookups, market data feeds)? *(documented below)*

---

## Q1. What Is TCP, and How Does It Make an Unreliable Network Feel Reliable?

### The phone-call and numbered-boxes analogy

Imagine you need to read an important contract out loud to an accountant across town, and then ship the signed pages:
- First, you place a **phone call**: you dial, they pick up and say *"Hello, I hear you,"* and you reply *"Great, I hear you too — starting now."* Neither of you speaks a word of the contract until both sides confirm the line works.
- Next, as you send pages across a messy courier network, you **number every page** ("Page 1 of 10", "Page 2 of 10"). Even if Page 3 takes a slower road than Page 4, the accountant waits, puts them back in order (`1, 2, 3, 4`), and sends you a receipt for every page received. If no receipt arrives for Page 3, you automatically send another copy before moving on.

That is **TCP (Transmission Control Protocol)**.

### Step-by-step: how TCP turns chaos into a dependable channel

**Step 1: Why the raw network cannot be trusted on its own**
Underneath every application, the physical internet is unpredictable. Routers get congested, cables drop signals, and different packets from the same message can travel along completely different network routes. Left unchecked, packets can be **delayed**, arrive **out of order**, get **duplicated**, or **disappear completely**. TCP sits between your application and the raw network to hide all of that mess and present a clean, dependable data stream.

**Step 2: Establish a connection first (the three-way handshake)**
Before sending a single byte of application data, TCP establishes an active session between sender and receiver using a **three-way handshake**:
1. **SYN (Synchronize):** Client asks the server, *"Are you ready to open a connection?"*
2. **SYN-ACK (Synchronize-Acknowledge):** Server replies, *"Yes, I am ready — are you ready too?"*
3. **ACK (Acknowledge):** Client confirms, *"Yes — sending data now."*

This setup adds one initial round-trip of latency, but it ensures both machines are reachable, awake, and tracking the conversation.

**Step 3: Number every piece and confirm delivery**
TCP breaks large messages into smaller chunks called **segments** and stamps every segment with a **sequence number**. As the receiver gets segments, it sends back **acknowledgments (ACKs)** confirming what arrived.

**Step 4: Retransmit lost pieces and reassemble out-of-order pieces**
- **Automatic retransmission:** If the sender does not receive an acknowledgment within a timeout window, TCP assumes that segment was lost and sends it again automatically.
- **Reordering and deduplication:** If Segment 5 arrives before Segment 4, TCP holds Segment 5 in memory, waits for Segment 4, drops any accidental duplicates, and hands the completed data up to your application in the exact order it was sent.

**Step 5: Pay the price in latency and resource overhead**
Nothing in system design is free. Setting up the handshake, maintaining connection state in memory on both machines, exchanging acknowledgment packets, and pausing to retransmit missing segments all consume **extra time, CPU, memory, and network bandwidth**. When correctness is non-negotiable — transferring money, loading a webpage, downloading a file, querying a database — paying that overhead is well worth it.

---

**Unit takeaway:** Raw networks lose, delay, duplicate, and scramble packets. TCP hides that unreliability by establishing a connection first (three-way handshake), numbering every segment, acknowledging receipts, retransmitting lost data, and reassembling everything in order. The trade-off is extra latency and resource overhead — making TCP the backbone for any workload where accuracy matters more than raw speed.

---

## Q2. What Is UDP, and How Does It Optimize for Raw Speed?

### The postcard / live loudspeaker analogy

If TCP is a phone call with signed delivery receipts, **UDP (User Datagram Protocol)** is dropping a stack of **postcards into a mailbox** — or speaking into a **live stadium microphone**:
- You do not call ahead to check if the recipient is home.
- You do not number the postcards or wait for a receipt telling you each one arrived.
- You simply write the destination address on each packet, fire it onto the network immediately, and move straight to the next one.

### Step-by-step: how UDP strips away overhead

**Step 1: Skip connection setup completely (connectionless)**
UDP does not perform a handshake. There is no session setup and no connection state tracked in server memory. The very first packet leaving your application already carries real data. For short questions (like asking a DNS server for an IP address) or massive streams of millions of tiny updates per second, skipping the handshake eliminates immediate startup latency.

**Step 2: Send each packet independently ("fire and forget")**
Each UDP message (called a **datagram**) travels completely on its own. UDP attaches only a tiny header (essentially source port, destination port, length, and a basic checksum) and hands it straight to the network.

**Step 3: Never pause for missing or out-of-order packets**
If Packet #10 gets lost on a congested router while Packet #11 arrives fine, UDP does **not** pause Packet #11 to wait for a retry of Packet #10. It hands Packet #11 immediately to the application and forgets Packet #10 ever existed. That eliminates "head-of-line blocking" — where one lost packet freezes every healthy packet behind it.

**Step 4: Accept the trade-off — zero delivery promises**
UDP makes no guarantees: packets may disappear, arrive twice, or arrive out of order, and the transport layer will not fix any of it. If an application running on UDP genuinely needs partial recovery (for example, a game syncing critical inventory changes while streaming player movement), **the application code itself** must implement whatever custom retry or numbering logic it wants.

---

**Unit takeaway:** UDP asks *"What is the fastest way to get data moving?"* rather than *"Did every piece arrive?"* By eliminating connection handshakes, session tracking, acknowledgments, retransmissions, and packet reordering, UDP delivers ultra-low latency and minimal resource overhead — at the cost of making zero guarantees about lost or out-of-order packets.

---

## Q3. Key Differences Between TCP and UDP

### Same floor of the stack, opposite design goals

Both TCP and UDP live at the **transport layer** — their job is moving data from a process on Machine A to a process on Machine B. Neither protocol is "newer" or "better"; they are deliberate opposites engineered around the fundamental tension between **certainty** and **speed**.

### Side-by-side architectural comparison

| Dimension | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
|---|---|---|
| **Core priority** | **Correctness and data integrity** | **Speed and minimal latency** |
| **Connection model** | **Connection-oriented** (3-way handshake before data moves) | **Connectionless** (send data immediately, zero setup) |
| **Delivery guarantee** | Guaranteed — tracks every segment with acknowledgments and retransmits lost ones | None — fire-and-forget; lost packets are gone unless the app handles it |
| **Ordering** | Strictly ordered — reassembles packets in exact sequence before handing to the app | Unordered — packets arrive in whatever order the network delivers them |
| **State & overhead** | Higher — maintains connection state, timers, buffers, and larger headers | Minimal — stateless at transport level, tiny headers, no retry buffers |
| **Behavior when a packet drops** | Pauses delivery of later packets until the missing piece is retransmitted | Ignores the drop and delivers the newest arriving packets immediately |

### The architect's quick decision rule

Ask one question about the arrow you are designing:
1. **"If one packet goes missing or arrives out of order, does the result break?"** → Choose **TCP**.
2. **"If one packet is delayed by 200ms waiting for a retry, does that hurt the user worse than just skipping that packet?"** → Choose **UDP**.

---

**Unit takeaway:** TCP is connection-oriented, stateful, ordered, and guaranteed — trading higher latency and overhead for 100% data integrity. UDP is connectionless, stateless, unordered, and unguaranteed — trading delivery certainty for immediate, low-overhead speed.

---

## Q4. Use Cases & Why "Not All Data Has the Same Value Over Time"

### The cash-wire vs. live-sports-radio analogy

Why would an engineer ever willingly choose a protocol that loses data? Because **data ages differently depending on the domain**:
- Imagine wiring **\$5,000** to pay rent. Two seconds after you hit send, every single digit of that \$5,000 message is still 100% critical. Waiting an extra half-second to re-send a lost packet is harmless; losing a digit is a disaster.
- Now imagine listening to a **live voice call** or playing a fast **multiplayer shooter**. What your friend said *two seconds ago*, or where an opponent stood *two seconds ago*, is already expired history. Freezing the live audio for two seconds just to dig up and replay an old syllable ruins the conversation far more than letting a tiny `20 ms` audio blip pass unnoticed.

This is one of the most useful principles in system design: **not all data holds the same value over time.**

### Step-by-step: mapping real workloads to TCP vs. UDP

**Step 1: Workloads where data value does NOT decay — choose TCP**
Whenever incomplete, out-of-order, or corrupted data breaks correctness, TCP is the clear default:
- **Financial transactions & API requests:** A missing field or corrupted JSON payload cannot be tolerated.
- **Web browsing (traditional HTTP/1.1 & HTTP/2) and emails:** HTML, JavaScript bundles, and messages must arrive complete and intact to render or execute properly.
- **File downloads & software updates:** A single missing byte corrupts an executable or zip archive.
- **Database queries & replication:** Reading or writing database records requires exact accuracy; losing part of a write corrupts persistent state.

**Step 2: Workloads where old data expires instantly — choose UDP**
Whenever freshness beats completeness — and waiting for retransmission harms the user experience — UDP wins:
- **Live video streaming & VoIP (voice/video calls):** A dropped frame causes at worst a split-second visual artifact; pausing to retransmit causes buffering and awkward cross-talk lag.
- **Real-time online gaming:** Only the player's *current* position matters. Receiving where they stood 500ms ago is useless.
- **High-frequency market data feeds:** Traders acting on live ticker prices need the *latest* price immediately, not a delayed retry of an outdated quote.
- **DNS lookups:** A DNS query is usually a tiny single-packet question (*"What is the IP of `example.com`?"*) and a single-packet answer. Avoiding TCP's 3-way handshake cuts lookup latency in half — and if no reply comes back quickly, the client simply sends the single UDP query again.

---

**Unit takeaway:** Protocol selection hinges on how quickly your data's value decays over time. When data remains critical until every byte arrives accurately (payments, web pages, files, emails, database traffic), use **TCP**. When data is perishable and receiving the *newest* update immediately matters more than recovering a stale lost packet — or when a single tiny query wants zero handshake delay (live video/VoIP, gaming, market feeds, DNS) — use **UDP**.

---

## Gap Pass — Lecture #17

All concepts in the Lecture #17 transcript are thoroughly documented across Q1–Q4:
1. **Three-way handshake mechanics (`SYN` → `SYN-ACK` → `ACK`)** — explicitly broken down inside Q1 so the term "three-way handshake" is concrete rather than a black box.
2. **Head-of-line stalling intuition** — explained in Q2/Q3 to clarify *why* TCP's strict ordering hurts live media/gaming when a single packet drops.
3. **Interview PDF & Lecture #18 preview** — the transcript mentions an attached interview Q&A PDF (not included in the transcript text, covering the exact TCP vs. UDP reliability/latency trade-offs documented above) and previews Lecture #18 on HTTP.

**Gap-pass takeaway:** Lecture #17 is complete with no conceptual gaps. Next up is Lecture #18 (HTTP — The Backbone of the Web).
