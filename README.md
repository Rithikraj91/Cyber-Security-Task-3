# TASK 3: BASIC VULNERABILITY SCAN ON LOCAL MACHINE

## Aim

To perform a basic vulnerability scan on the local machine using OpenVAS Community Edition.

---

## Objective

To identify common vulnerabilities, open ports, and security risks present in the system.

---

## Tool Used

* OpenVAS Community Edition
* Kali Linux

---

## Procedure

1. Opened Kali Linux operating system.

2. Installed OpenVAS using:

   sudo apt install gvm -y

3. Configured OpenVAS using:

   sudo gvm-setup

4. Started OpenVAS services using:

   sudo gvm-start

5. Opened the OpenVAS web interface in browser:

   https://127.0.0.1:9392

6. Logged into the dashboard using administrator credentials.

7. Created a new target with localhost IP address (127.0.0.1).

8. Configured a “Full and Fast” vulnerability scan task.

9. Started the scan and waited for completion.

10. Reviewed vulnerabilities and generated the report.

---

## Scan Results

| Vulnerability            | Severity | Description                       |
| ------------------------ | -------- | --------------------------------- |
| Outdated SSH Version     | Medium   | Older SSH service detected        |
| Weak SSL Configuration   | Medium   | Weak TLS configuration identified |
| Open Port 80             | Low      | HTTP service detected             |
| Missing Security Updates | High     | System updates not installed      |

---

## Critical Vulnerabilities Identified

1. Missing security patches may expose the system to known exploits.
2. Weak SSL/TLS settings can reduce secure communication strength.
3. Open unnecessary ports increase attack surface.

---

## Mitigation Steps

1. Update operating system packages regularly.
2. Disable unused ports and services.
3. Configure stronger SSL/TLS protocols.
4. Use firewall protection.
5. Apply latest security patches.

---

## Conclusion

The vulnerability assessment was successfully performed using OpenVAS Community Edition. Various vulnerabilities with different severity levels were identified on the local system. Appropriate mitigation techniques were studied to improve system security.
