# Titan DeFi - Solana Blockchain Scanner

**Blockchain scanner and flash-loan simulator for Solana. Processes 302k accounts with Borsh decoding.**

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Solana](https://img.shields.io/badge/Solana-Blockchain-purple.svg)](https://solana.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🎯 Overview

Titan DeFi is a comprehensive Solana blockchain analysis system that scans accounts, simulates flash-loans, and manages risk for DeFi operations.

**Key Highlights** :
- ✅ **Blockchain Scanner** : Processes 302k Solana accounts
- ✅ **Flash-Loan Simulator** : SAFE Jito bundle integration
- ✅ **Risk Engine** : Liquidation detection and management
- ✅ **Borsh Decoding** : Efficient data parsing

---

## 🛠️ Technologies

- **Python** 3.11+
- **Solana RPC** (Blockchain interaction)
- **Jito** (Atomic transaction bundles)
- **Borsh** (Data serialization/deserialization)
- **Flash-Loan Stack** (DeFi operations)

---

## 📊 Architecture

```
┌──────────────────┐
│  Solana Scanner  │  (302k accounts)
└────────┬─────────┘
         │
┌────────▼─────────┐
│  Borsh Decoder  │  (Account data parsing)
└────────┬─────────┘
         │
┌────────▼─────────┐
│  Risk Engine     │  (Liquidation detection)
└────────┬─────────┘
         │
┌────────▼─────────┐
│  Flash-Loan      │  (Jito bundle simulator)
└──────────────────┘
```

---

## 🚀 Key Features

### **1. Blockchain Scanner**
- **Scale** : Processes 302k Solana accounts
- **Protocols** : SAVE, MarginFi, Drift scanning
- **Efficiency** : Optimized for large-scale data processing

### **2. Flash-Loan Simulator**
- **Jito Integration** : Atomic transaction bundles
- **SAFE Simulation** : Safe flash-loan execution
- **Risk Management** : Pre-execution risk assessment

### **3. Risk Engine**
- **Liquidation Detection** : Identifies at-risk positions
- **Risk Metrics** : Calculates risk scores
- **Alerting** : Notifies on high-risk situations

### **4. Architecture**
- **Hybrid** : Code + vault architecture
- **Security** : Secure transaction handling
- **Scalable** : Handles large-scale operations

---

## 📈 Results

- **Accounts Scanned** : 302k Solana accounts
- **Protocols** : SAVE, MarginFi, Drift
- **Performance** : Efficient large-scale processing

---

## 📝 Status

**Phase** : Completed - Functional system

**Completed** :
- ✅ Solana blockchain scanner (302k accounts)
- ✅ Flash-loan simulator with Jito
- ✅ Risk engine for liquidation detection
- ✅ Borsh decoding implementation

---

## 🔗 Links

- **Portfolio** : [fabienpierret.github.io/projects/titan](https://fabienpierret.github.io)
- **Author** : [Fabien Pierret](https://github.com/fabienpierret)

---

## 📄 License

MIT License - See LICENSE file for details

---

**Built with ❤️ for demonstrating blockchain and DeFi capabilities**

