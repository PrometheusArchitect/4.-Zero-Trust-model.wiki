### **Zero Trust Model – Refined Notes**

**Definition**:
The **Zero Trust Model** is a security framework based on the principle of “never trust, always verify.” It assumes no user, device, or application—whether inside or outside the network—is trustworthy by default.

---

### **Core Concepts**

* **Assume Breach**: Operate as if the network has already been compromised.
* **Always Verify**: Every access request is authenticated, authorized, and continuously validated.
* **Least Privilege**: Grant users only the access necessary to do their job.
* **Micro-Segmentation**: Divide networks into small zones to limit lateral movement by attackers.

---

### **Why Zero Trust?**

* Traditional perimeter-based security is outdated due to:

  * Cloud computing
  * Remote work
  * Mobile devices
* Attackers can and do breach internal systems, so internal traffic must not be inherently trusted.
* Reduces risk and minimizes impact of successful breaches.

---

### **Key Components**

1. **Strong Authentication**

   * Use Multi-Factor Authentication (MFA)
   * Context-aware access (e.g., location, device status)

2. **Least Privilege Access**

   * Role-based access controls
   * Just-in-time (JIT) access for sensitive tasks

3. **Device Compliance**

   * Ensure devices meet security standards before granting access
   * Use tools like Microsoft Intune or Endpoint Manager

4. **Network Segmentation**

   * Isolate workloads and services
   * Prevent lateral movement of threats

5. **Continuous Monitoring**

   * Monitor user behavior and access patterns
   * Detect anomalies in real-time

6. **Data Protection**

   * Encrypt data at rest and in transit
   * Protect encryption keys
   * Apply sensitivity labels and rights management

---

### **Relationship to CIA Triad**

Zero Trust supports the goals of cybersecurity via the **CIA Triad**:

* **Confidentiality**: Keep data private through encryption and access controls.
* **Integrity**: Ensure data is not altered using hashing and verification tools.
* **Availability**: Maintain access for authorized users while defending against denial-of-service and other threats.

---

### **Conclusion**

The Zero Trust Model is essential in modern cybersecurity. It adapts to dynamic environments, reduces risk, and aligns well with cloud computing through shared responsibility. Instead of building higher walls, Zero Trust builds smarter, multi-layered defenses that treat every access attempt as a potential threat.
![NotebookLM Mind Map (2)](https://github.com/user-attachments/assets/4d50938e-ec97-4a20-8bce-b21803b413f3)
![image](https://github.com/user-attachments/assets/251c5488-7d96-46f5-9f5b-8b9e58f6a018)

