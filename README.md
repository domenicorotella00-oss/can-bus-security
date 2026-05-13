# can-bus-security
Tesi sperimentale sulla sicurezza del protocollo CAN Bus in ambito automotive/embedded

# 🚗 CAN Bus Security — Tesi Sperimentale

> 🔄 **Progetto in corso** — Repository aggiornato progressivamente durante lo sviluppo della tesi.

Tesi sperimentale per la Laurea Triennale in Ingegneria Informatica — Curriculum Cybersecurity  
**Università degli Studi Guglielmo Marconi** — A.A. 2025/2026  
Materia di riferimento: Security di Rete

---

## 🎯 Obiettivo

Analizzare le vulnerabilità del protocollo **CAN Bus** (Controller Area Network)  
in ambito automotive ed embedded, con focus su vettori di attacco e possibili contromisure.

---

## 🖥️ Ambiente di Test

| Componente | Dettaglio |
|---|---|
| Hardware | Raspberry Pi |
| Modulo | CAN Bus hardware |
| OS | Raspberry Pi OS / Kali Linux |
| Obiettivo | Lettura e analisi traffico CAN reale |

---

## 📋 Stato Avanzamento

- [x] Configurazione Raspberry Pi con modulo CAN hardware
- [x] Collegamento fisico e setup interfaccia CAN
- [x] Prima lettura traffico CAN reale
- [ ] Analisi vulnerabilità: spoofing messaggi CAN
- [ ] Analisi vulnerabilità: attacchi replay
- [ ] Threat modeling sistema automotive
- [ ] Implementazione contromisure
- [ ] Stesura tesi finale

---

## 🔍 Perché il CAN Bus è rilevante per la sicurezza

Il protocollo CAN Bus è stato progettato negli anni '80 per la comunicazione  
tra componenti elettronici nei veicoli. Come ARP nelle reti IP, **non prevede  
alcun meccanismo di autenticazione**: chiunque abbia accesso al bus può  
inviare messaggi arbitrari, aprendo scenari di attacco reali su sistemi automotive e IoT/OT.

---

## 🛠️ Tool e Tecnologie

`Raspberry Pi` `Modulo CAN hardware` `can-utils` `Kali Linux` `Python`

---

## 👤 Autore

**Domenico Rotella**  
Laureando in Ingegneria Informatica — Curriculum Cybersecurity  
Università degli Studi Guglielmo Marconi  
📧 domenico.rotella00@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/domenico-rotella)
