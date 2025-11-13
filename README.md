# 🔍 Network Port Discovery Using Nmap & Wireshark  
### **Objective:** Learn to discover open ports on devices in your local network to understand network exposure.  
### **Tools:** Nmap (free), Wireshark (optional)

---

## 🧭 1. Find Your Local IP Range  
Use the following commands in Kali Linux:

```bash
ip a
ip route
```

## 🧭 2. Perform a TCP SYN Scan  
Scan your full local subnet using:

```bash
sudo nmap -sS 10.0.2.15/24
```

---

## 🧭 3. Note Down Active IPs and Open Ports  
Nmap will display the list of live hosts and their open ports.


## 🧭 4. Save Nmap Scan Results  
Store scan output in a text file:

```bash
sudo nmap -sS 10.0.2.15/24 -oN scan_results.txt
```


## 🧭 5. Analyze Packets with Wireshark (Optional)

To start Wireshark:

```bash
sudo wireshark
```

Capture traffic during scans.

---

## 🧭 6. Research Common Services  
Identify services running on open ports:

```bash
sudo nmap -sV 10.0.2.15
```

Search common ports such as:
- **22** → SSH  
- **80** → HTTP  
- **443** → HTTPS  
- **3306** → MySQL  
- **53** → DNS  

---

## 🧭 7. Identify Potential Security Risks  
Ask yourself:
- Should this service be publicly accessible?
- Is authentication strong?
- Is software updated?
- Is the port necessary?

Run vulnerability scripts:

```bash
sudo nmap --script vuln 10.0.2.15
```

---

## 🧭 8. Save Results as HTML  
```bash
sudo nmap -sS 10.0.2.15/24 -oX scan_results.xml
xsltproc scan_results.xml -o scan_results.html
```

---

## ✅ Summary  
This README includes:  
✔ Identifying local network range  
✔ Running Nmap SYN scans  
✔ Extracting open ports  
✔ Saving scan results  
✔ Wireshark packet analysis  
✔ Security risk assessment  

---
