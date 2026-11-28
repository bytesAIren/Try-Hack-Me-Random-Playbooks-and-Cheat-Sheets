# 🛡️ OSINT & Attack Surface Management: Cheatsheet Dispositivi Esposti

Questo documento raccoglie porte standard, filtri di ricerca (dork) e comandi CLI per individuare e verificare l'esposizione pubblica di dispositivi IoT, sistemi di videosorveglianza (PTZ) e apparati di telecontrollo industriale (ICS/SCADA) a scopo di auditing difensivo e verifica della superficie d'attacco.

---

## 1. Tabella di Riferimento delle Porte Comuni

### 📹 Videosorveglianza e Telecamere PTZ
| Porta | Protocollo / Servizio | Descrizione |
| :--- | :--- | :--- |
| **554** | RTSP | *Real Time Streaming Protocol* (flussi video diretti). |
| **8000** | HTTP / SDK | Porta di gestione/servizio comune su NVR e telecamere (es. Hikvision). |
| **8080 / 8443** | HTTP / HTTPS | Interfacce web di amministrazione alternative. |
| **37777** | TCP / Proprietario | Porta di controllo e streaming tipica dei dispositivi Dahua. |
| **8899 / 5000** | ONVIF | Standard per l'interoperabilità e il controllo motorizzato (Pan-Tilt-Zoom). |

### 🏭 Sistemi di Telecontrollo Industriale (ICS / SCADA / OT)
| Porta | Protocollo | Utilizzo Tipico |
| :--- | :--- | :--- |
| **102** | Siemens S7comm | Comunicazione tra PLC Siemens (S7-300/400/1200/1500). |
| **502** | Modbus TCP | Protocollo industriale standard per PLC e sensori. |
| **20000** | DNP3 | Utilizzato principalmente nelle reti elettriche, idriche e utility. |
| **44818** | EtherNet/IP | Protocollo industriale (Rockwell Automation / Allen-Bradley). |
| **47808** | BACnet | Automazione degli edifici (*Building Management Systems*, HVAC). |
| **1883 / 8883** | MQTT / MQTTS | Messaggistica leggera per sensori IIoT (*Industrial IoT*). |

### 🌐 Infrastruttura e Storage
| Porta | Servizio | Descrizione |
| :--- | :--- | :--- |
| **22 / 2222** | SSH | Accesso remoto da terminale. |
| **23 / 2323** | Telnet | Accesso remoto non cifrato (spesso attivo su router/IoT legacy). |
| **5000 / 5001** | HTTP / HTTPS | Interfacce web di gestione NAS (es. Synology DSM). |
| **161** | SNMP | *Simple Network Management Protocol* (monitoraggio apparati di rete). |

---

## 2. Query di Ricerca (Dork) per Piattaforma

### 🔍 Shodan (`shodan.io`)
Shodan indicizza i banner dei servizi. È possibile combinare filtri geografici (`country:"IT"`), di rete (`net:"192.0.2.0/24"`) o organizzativi (`org:"Nome Azienda"`).

* **Verifica del proprio IP pubblico (Self-Audit):**
  ```text
  ip:IL_TUO_IP_PUBBLICO
  ```
* **Individuazione dispositivi con protocollo RTSP (Telecamere):**
  ```text
  port:554 has_screenshot:true
  ```
* **Individuazione interfacce ONVIF (Controllo PTZ):**
  ```text
  "onvif" port:80,8000,8080
  ```
* **Ricerca sistemi Modbus esposti in una specifica rete/organizzazione:**
  ```text
  port:502 org:"Nome Organizzazione"
  ```
* **Ricerca sistemi di Building Automation (BACnet):**
  ```text
  port:47808 "BACnet"
  ```
* **Ricerca broker MQTT accessibili senza autenticazione:**
  ```text
  port:1883 "MQTT Connection Code: 0"
  ```

### 🔍 Censys (`search.censys.io`)
Censys utilizza una sintassi booleana strutturata, ideale per filtrare per certificati TLS, servizi e produttori.

* **Audit di una specifica subnet aziendale:**
  ```text
  ip: 192.0.2.0/24
  ```
* **Servizi HTTP che espongono interfacce di telecamere/NVR:**
  ```text
  services.service_name: HTTP and services.http.response.html_title: ("Network Camera" or "Web Client")
  ```
* **Dispositivi con protocollo Siemens S7 esposto:**
  ```text
  services.port: 102 and services.service_name: S7
  ```
* **Ricerca tramite organizzazione nel certificato SSL/TLS:**
  ```text
  services.tls.certificates.leaf_data.subject.organization: "Nome Azienda"
  ```

### 🔍 FOFA (`en.fofa.info`)
FOFA utilizza operatori racchiusi tra virgolette e supporta la ricerca tramite hash delle favicon o stringhe specifiche nel body HTML.

* **Ricerca interfacce web di telecamere PTZ tramite titolo:**
  ```text
  title="IP Camera" && country="IT"
  ```
* **Ricerca apparati tramite porta e protocollo:**
  ```text
  protocol="modbus" && country="IT"
  ```
* **Ricerca tramite impronta applicativa (es. NAS o router specifici):**
  ```text
  app="Synology-DiskStation" && country="IT"
  ```

---

## 3. Comandi da Terminale (CLI)

Per automatizzare i controlli sulla propria rete o su perimetri autorizzati, è consigliabile utilizzare i client ufficiali da riga di comando (installabili su Kali Linux o ambienti Python).

### 🛠️ Shodan CLI
**Installazione e inizializzazione:**
```bash
pip install shodan
shodan init LA_TUA_API_KEY
```

**Comandi operativi:**
* **Controllare le informazioni su un singolo IP (es. il proprio IP pubblico):**
  ```bash
  shodan host 192.0.2.1
  ```
* **Contare quanti risultati produce una query prima di scaricarli (non consuma crediti):**
  ```bash
  shodan count 'port:502 country:"IT"'
  ```
* **Eseguire una ricerca e visualizzare IP, porte e organizzazione:**
  ```bash
  shodan search --fields ip_str,port,org,hostnames 'net:"192.0.2.0/24"'
  ```
* **Scaricare i risultati di una ricerca in un file compresso (`.json.gz`) per analisi offline:**
  ```bash
  shodan download --limit 100 audit_rete 'org:"Nome Azienda"'
  ```
* **Convertire il file scaricato in formato CSV:**
  ```bash
  shodan parse --fields ip_str,port,transport,product --separator , audit_rete.json.gz > report_esposizione.csv
  ```

### 🛠️ Censys CLI
**Installazione e inizializzazione:**
```bash
pip install censys
censys config
```

**Comandi operativi:**
* **Ispezionare i servizi attivi su un singolo indirizzo IP:**
  ```bash
  censys view 192.0.2.1
  ```
* **Eseguire una query di ricerca e salvare l'output in JSON:**
  ```bash
  censys search 'ip: 192.0.2.0/24' --index-type hosts -o censys_audit.json
  ```

### 🛠️ Verifica Locale Diretta (Banner Grabbing Passivo/Attivo)
Quando si verifica il proprio perimetro dall'esterno, è possibile confermare manualmente cosa risponde su una porta specifica utilizzando strumenti nativi di Linux:

* **Verifica certificato SSL/TLS esposto su una porta HTTPS:**
  ```bash
  openssl s_client -connect 192.0.2.1:443 -servername dominio.it </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
  ```
* **Lettura degli header HTTP (senza scaricare l'intera pagina):**
  ```bash
  curl -I -k --max-time 5 https://192.0.2.1:8443
  ```

---

## 4. Checklist di Mitigazione (Blue Team)

Se durante l'audit del proprio IP pubblico o della propria infrastruttura emergono dispositivi esposti non intenzionalmente:

1. **Disabilitare UPnP sul router:** Impedisce ai dispositivi IoT interni di aprire automaticamente porte verso l'esterno.
2. **Eliminare il Port Forwarding diretto:** Non esporre mai direttamente porte di gestione (SSH, HTTP, RTSP, Modbus) su Internet.
3. **Implementare una VPN (WireGuard / OpenVPN):** Rendere i dispositivi accessibili esclusivamente tramite tunnel cifrato autenticato.
4. **Segmentazione di rete (VLAN):** Isolare i dispositivi IoT e gli apparati di telecontrollo in una VLAN dedicata, separata dalla rete principale in cui risiedono PC e dati sensibili.