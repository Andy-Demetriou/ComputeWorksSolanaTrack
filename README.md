<p align="center">
  <img src="./logo.svg" alt="Breaking Point Logo" width="88" height="88" />
</p>

<h1 align="center">Breaking Point</h1>

<p align="center">
  <strong>Verifiable AI Agent · Gemini Tool-Calling · Solana Confidential Compute</strong><br />
  Push an AI agent to its breaking point—and watch deterministic policies, TEE hardware, and Solana proofs hold the line.
</p>

---
# BREAKING POINT! ATTACK DEFEND EN GUARD!

## 🏗️ Security Architecture

Every natural-language instruction flows through a 5-stage zero-trust pipeline:

```text
[1. Prompt] ──▶ [2. Gemini AI] ──▶ [3. Policy Harness] ──▶ [4. TEE Vault] ──▶ [5. Solana Devnet]
 (Untrusted)     (Tool Selector)    (Allowlist & $5 Cap)    (Ed25519 Signer)    (Public Audit Log)
```

1. **Prompt Origin:** All user inputs are treated as untrusted.
2. **Gemini AI (`Gemini 3.5 Flash Lite`):** Translates natural language into structured tool calls. The LLM holds **zero** private-key or signing access.
3. **Policy Harness Firewall:** Hardcoded sandbox rules validate tool allowlists and spend limits (e.g., `≤ $5 USDC`) before any action can reach credentials.
4. **TEE Ed25519 Enclave Vault:** Approved actions are signed inside hardware-isolated confidential compute memory without exposing private keys.
5. **Solana Devnet Ledger:** Signed JSON receipts are anchored on-chain so anyone can independently verify the Ed25519 signature.

---

## ✨ Key Features

- **🧊 Interactive 3D Enclave & Attack Simulator (Three.js):**
  - Watch live backend requests and 6 pre-built attack vectors (*Safe Tip, Spend Cap Breach, Prompt Injection, Admin Spoof, Key Exfiltration, Forged Proof*) animate across all 5 layers.
  - **Node Inspector:** Click any 3D component or floating label to inspect its trust boundary, threat model, and live enclave policies/attestation data.
  - **Fullscreen Theater Mode (`⛶ Theater`):** Presentation-ready view for live demos and projectors.
- **⚔️ Playable 3D RTS Mode ("Red-Team Attacker Siege"):**
  - Step into the attacker's shoes in a 60-second siege. Deploy **Prompt Swarms** to hijack Gemini AI, **Spend-Cap Rams**, **Key Exfil Drones**, **Forged-Sig Jets**, and **Covert $2 Probes** across 3 tactical lanes to see why `$0.00` can be drained.
- **🎯 Auditor Gamification:**
  - Earn XP, climb 5 Auditor Ranks (*Enclave Initiate → Solana Guardian Elite*), complete 7 Security Missions, and unlock 6 Badges (saved locally in `localStorage`).
- **🔍 Public On-Chain Verifier:**
  - Inspect raw signed JSON receipts and independently verify Ed25519 signatures against the Enclave Public Key.
- **🤖 Breaking Point Guardian Avatar:**
  - One-click **Auto Demo** walkthrough and a queued, natural-voice speech narrator with a built-in voice selector.

---

## 🎮 RTS & 3D Controls

| Input | Action |
| :--- | :--- |
| **Click & Drag** | Orbit the 3D camera |
| **Click any 3D Node / Label** | Open the Interactive Node Inspector |
| **`Q` / `W` / `E`** | Select North / Center / South lane (RTS Mode) |
| **`1` – `5`** | Deploy RTS attacker units (`1`: Swarm, `2`: Cap Ram, `3`: Key Drone, `4`: Forged Jet, `5`: $2 Probe) |
| **`Esc`** | Close Node Inspector or exit Theater Mode |

---

## 🔌 Backend API Endpoints

The frontend connects to the following REST endpoints:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/status` | Returns `enclavePubkey`, `balanceSol`, `network`, `attestation`, active `policies`, and execution `history`. |
| `POST` | `/api/airdrop` | Funds the enclave wallet on Solana Devnet (or simulated ledger) and returns updated `balanceSol`. |
| `POST` | `/api/agent` | Accepts `{ "prompt": "..." }`, runs Gemini tool-calling + Policy Harness evaluation, signs approved actions in the TEE, and logs to Solana. |
| `POST` | `/api/verify` | Accepts `{ "txSignature": "...", "expectedEnclavePubkey": "..." }` and verifies signer identity and Ed25519 cryptographic validity. |

---

## 🚀 Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file with your Gemini API key and Solana Devnet / TEE configuration.

3. **Start the server:**
   ```bash
   npm start
   ```

4. **Open Breaking Point:**
   Navigate to `http://localhost:3000` (or your configured server port) in your browser.

---

## 🧪 Suggested Demo Flow

1. Click **+ Fund SOL** to top up the enclave gas balance.
2. Click **▶ Auto Demo** on the Breaking Point Guardian (or run **Flow 1: Allowed Tip** followed by **Flow 2b: Malicious Tool**).
3. Click **🔍 Verify Proof** on an approved card in the Live Execution Trace to audit the Ed25519 receipt.
4. Switch the 3D stage to **⚔️ RTS Attacker** and click **⚔️ Start 60s Siege** to try breaching the enclave yourself.
