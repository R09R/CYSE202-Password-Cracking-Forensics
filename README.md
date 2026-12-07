# Password Cracking & Credential Recovery — Digital Forensics Investigation

**Course:** CYSE202 — Forensic Fundamentals & Investigations  
**Institution:** A'Sharqiyah University (ASU)  
**Primary Forensic Tool:** John the Ripper (`john` & `zip2john`)  

### Team Members
* **Raid Alghafri** (Team Lead — Introduction, Case Scenario & Live Demonstration)
* **Abdulmalek Alblushi** (Forensic Methodology & Tool Overview)
* **Yasin** (Key Artifacts & Real-World Relevance)

---

## 1. Case Scenario Overview
An internal security alert was triggered regarding an unauthorized data leak involving sensitive financial and payroll records. During the investigation, digital forensics examiners acquired a workstation belonging to a suspect employee and identified a password-protected archive named `confidential_payroll.zip`.

* **Investigative Objective:** Preserve evidence integrity via cryptographic hashing (`SHA-256`), extract the password hash from the locked ZIP archive using `zip2john`, and recover the plaintext credential using **John the Ripper** to uncover the hidden evidence.
* **Disclaimer:** All employee records, IBANs, and credentials (`Summer2026!`) used in this project are **100% synthetic** and created strictly for educational purposes.

---

## 2. Forensic Workflow & Live Demo Commands

### Step 1: Lab Environment Setup
```bash
mkdir -p ~/Case01/original ~/Case01/workspace
cd ~/Case01/original
```

### Step 2: Simulating the Locked Evidence
```bash
cat > Employee_Salaries_Q3.csv
# Populate synthetic payroll records -> Ctrl+D
zip -P 'Summer2026!' confidential_payroll.zip Employee_Salaries_Q3.csv
rm Employee_Salaries_Q3.csv
```

### Step 3: Forensic Acquisition & Chain of Custody
Generate a `SHA-256` baseline hash of the original evidence and copy the file into an isolated `workspace` directory so the original artifact is never modified:
```bash
sha256sum confidential_payroll.zip > ../workspace/original_hash.sha256
cp confidential_payroll.zip ../workspace/
cd ../workspace
```

### Step 4: Hash Extraction (`zip2john`)
Verify that the archive is password-protected, then extract the PKZIP hash into a text format readable by John the Ripper:
```bash
zip2john confidential_payroll.zip > payroll_hash.txt
cat payroll_hash.txt
```

### Step 5: Targeted Wordlist & Password Cracking (`john`)
```bash
cat > wordlist.txt
# Populate case-related password candidates -> Ctrl+D

john --wordlist=wordlist.txt payroll_hash.txt
john --show payroll_hash.txt
```

### Step 6: Evidence Recovery & Final Integrity Verification
Unlock the archive using the recovered password (`Summer2026!`), inspect the decrypted evidence, and verify that the original evidence hash remains completely intact (`OK`):
```bash
unzip -P 'Summer2026!' confidential_payroll.zip
cat Employee_Salaries_Q3.csv
sha256sum -c original_hash.sha256
```

---

## 3. Technical Note: Targeted Wordlist vs. Large Public Wordlists
In real-world forensic investigations, examiners can leverage massive public password databases (such as `rockyou.txt` containing over 14 million leaked passwords, or custom lists with 40,000+ entries). While larger wordlists significantly increase password coverage, they require substantially more processing time. For this live demonstration, a **targeted dictionary attack** built from organization-relevant keywords was used to achieve rapid deterministic recovery within presentation time constraints.

---

## 4. Repository Contents
* `CYSE202_Password_Cracking_Illustrated.pptx` — Full presentation slides (PowerPoint format)
* `CYSE202_Password_Cracking_Illustrated.pdf` — Presentation slides (PDF format)
* `Employee_Salaries_Q3.csv` — Synthetic payroll dataset used in the case simulation
* `wordlist.txt` — Targeted password dictionary used during the live demo
* `screenshots/` — Step-by-step terminal captures documenting hash extraction, cracking, and `SHA-256` verification
