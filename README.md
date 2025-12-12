# 🧪 Assisted Lab: Using File Analysis Techniques

## 📌 Overview
In this lab, I performed hands-on file analysis techniques commonly used in cybersecurity investigations to identify potentially malicious files and verify file integrity. The lab focused on extracting readable strings from files, validating file integrity using cryptographic hashes, and analyzing binary data using a hex editor.

These techniques are foundational in malware analysis, digital forensics, and incident response, and are directly aligned with CompTIA CySA+ objectives.

---

## 🎯 Objectives
This lab maps to the following **CompTIA CySA+ (CS0-003)** objectives:

- **1.2** – Analyze indicators of potentially malicious activity  
- **1.3** – Use appropriate tools or techniques to determine malicious activity  

---

## 🧰 Environment & Tools
- **Platform:** Kali Linux (CySA Workstation)
- **Privileges:** Root
- **Tools Used:**
  - `strings`
  - `md5sum`
  - `unzip`
  - `less`
  - `hexeditor`
  - `certutil` (conceptual comparison)
- **Forensic Dataset Source:** Digital Forensics Tool Testing (DFTT)

---

## 🔍 Lab Activities Breakdown

### 1️⃣ File Analysis Using `strings`
I analyzed multiple file types to extract printable ASCII strings and identify meaningful artifacts.

**Key actions:**
- Extracted strings from:
  - Text files
  - Image formats (BMP, GIF, PNG, JPG)
  - Windows executable files (`.exe`)
- Redirected extracted strings to output files for structured review
- Identified embedded metadata and executable artifacts

**Key takeaway:**  
The `strings` utility is highly effective for identifying indicators of malicious intent in non-text binary files without executing them.

---

### 2️⃣ Hash-Based File Integrity Verification
To ensure file authenticity and integrity, I verified a forensic disk image using cryptographic hashing.

**Key actions:**
- Mounted ISO forensic resources
- Extracted forensic images
- Generated an **MD5 hash**
- Compared the computed hash with the trusted source hash from DFTT

**Result:**
- Hash values matched
- File integrity successfully verified

**Security note:**  
Although MD5 is deprecated due to collision risks, understanding it remains important since many legacy systems still rely on it.

---

### 3️⃣ Binary File Analysis Using a Hex Editor
I performed deep inspection of a forensic disk image using a hex editor to locate known artifacts.

**Key actions:**
- Extracted strings from a disk image to identify search terms
- Opened the disk image in `hexeditor`
- Searched for known keywords (`KW_SEARCH`, `slacker`, `first`, `lost+found`)
- Navigated using offsets and search functions

**Findings:**
- Identified repeated file system artifacts
- Confirmed multiple occurrences of target strings
- Demonstrated why targeted searching is essential for large binary datasets

---

## 🧠 Key Skills Demonstrated
- Static file analysis
- Malware triage techniques
- Cryptographic hash verification
- Digital forensics fundamentals
- Hex-level data inspection
- Evidence-based analysis without file execution

---

## 🛡️ Security & Forensics Relevance
These techniques are commonly used in:
- Malware investigations
- Incident response
- Digital forensics
- Threat hunting
- Integrity verification during secure downloads

They allow analysts to safely analyze unknown files while minimizing risk.
