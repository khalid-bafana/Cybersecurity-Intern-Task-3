# Cybersecurity Internship – Task 3: Vulnerability Assessment using Nessus

## Objective
To perform a vulnerability assessment on a local Windows system using **Nessus Essentials**, identify and document vulnerabilities, and understand how to mitigate them.

## Tools/Software Used
- Nessus Essentials – Vulnerability Scanner  
- Windows 11 Local Machine (Target)  
- Google Chrome / Web Browser  
- GitHub (for documentation upload)

## Steps Performed
1. Installed Nessus Essentials and activated using a valid email license.  
2. Launched Nessus at `https://localhost:8834/` and created a new scan folder named **Internship Training**.  
3. Configured and ran a **Basic Network Scan** targeting the IP `192.168.0.102` (local system).  
4. Waited for the scan to complete and reviewed results using the Nessus dashboard.  
5. Documented the findings with screenshots and analysis.

## Top Vulnerabilities Found

### 1. Medium: SMB Signing not required
- **Description**: The SMB service does not enforce signing, making it vulnerable to man-in-the-middle attacks.  
- **Solution**: Enable SMB message signing via Group Policy or system configuration.  
- **References**:  
  - http://technet.microsoft.com/en-us/library/cc731957.aspx

### 2. SSL Certificate Cannot Be Trusted
- **Description**: The server's X.509 certificate is self-signed or invalid, breaking the trust chain.  
- **Solution**: Replace with a certificate from a trusted Certificate Authority (CA).  
- **References**:  
  - https://en.wikipedia.org/wiki/X.509

### 3. Info: HTTP Server Type and Version Disclosure
- **Description**: The server discloses its software version: `Intel(R) Active Management Technology 12.0.96.2562`.  
- **Recommendation**: Consider masking version details or disabling server headers.

## Screenshots
Refer to the Word document and uploaded media in this repository for Nessus scan screenshots and proof of completion.

## Conclusion
The Nessus scan successfully identified potential vulnerabilities in the system. Although no critical threats were found, addressing the medium severity issues and reviewing informational alerts is key to reducing the attack surface and improving security posture.