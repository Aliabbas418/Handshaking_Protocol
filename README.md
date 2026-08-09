# On-Chip Communication: Lab 1 — Handshaking Protocol

## 📌 Overview

This project implements a **Master-Slave Handshaking Protocol** using **Logisim**.

The circuit demonstrates reliable communication between a Master and Slave using **Request** and **Acknowledge** signals.

## 🏗️ Circuit Design

The Logisim circuit consists of:

- **Master**
- **Slave**
- **Request Signal**
- **Acknowledge Signal**
- **Data Lines**
- **Control Logic**
- **Clock and Reset**

## 🔄 Handshaking Operation

The communication follows a request and acknowledge sequence:

```text
Master                    Slave
  │                         │
  │──── Request ───────────>│
  │──── Data ──────────────>│
  │                         │
  │<──── Acknowledge ───────│
  │                         │
  │──── Request OFF ───────>│
  │                         │
  │<──── Acknowledge OFF ───│
```

## 🛠️ Tool Used

- **Logisim**
- Digital Logic Design
- Master-Slave Communication
- Handshaking Protocol

## 📁 Project Files

```text
On-Chip-Communication-Lab-1-Handshaking-Protocol/
│
├── Handshaking_Protocol.circ
└── README.md
```

## 🧪 Testing

The circuit was designed and tested in **Logisim** to verify:

- Request generation
- Acknowledge response
- Master-Slave communication
- Data transfer
- Handshaking sequence

## 🎯 Learning Outcomes

- Understanding Master-Slave communication
- Understanding handshaking protocols
- Designing digital communication circuits
- Implementing control signals in Logisim
- Testing and debugging digital logic circuits

## 👨‍💻 Author

**Syed Ali Abbas Zaidi**

**BE Computer Systems Engineer | RTL Design | ASIC | Verification**

- LinkedIn: [ali-abbass-360321272](https://www.linkedin.com/in/ali-abbass-360321272/)
- GitHub: [Aliabbas418](https://github.com/Aliabbas418)
