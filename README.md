# Blackout Arsenal: Offline VAPT Resource Archive

**Blackout Arsenal** is a self-hosted, containerized suite of the world's most critical penetration testing documentation and payload repositories. It is specifically designed for **Vulnerability Assessment and Penetration Testing (VAPT)** in high-security, restricted, or air-gapped environments where internet access is unavailable or prohibited.

By centralizing these resources into a single Docker deployment, you ensure that complex Active Directory exploitation paths, web payloads, and privilege escalation techniques are always at your fingertips, regardless of your connectivity status.

## 🚀 Services & Local Access

Once the containers are built and running, you can access the resources via your browser at the following local ports:

| Service | Content Overview | Port |
| :--- | :--- | :--- |
| **Exploit-Notes** | CTF methodologies and pentest cheat sheets | `3400` |
| **GTFOBins** | Unix binary exploitation and priv-esc | `3401` |
| **HackTheCloud** | Cloud provider (AWS/Azure/GCP) security notes | `3402` |
| **HackTricks** | Massive wiki covering almost every attack vector | `3403` |
| **The Hacker Recipes** | Step-by-step AD and Windows exploitation | `3404` |
| **InternetAllTheThings** | Security research and specialized notes | `3405` |
| **LOLBAS** | Windows "Living Off The Land" binaries/scripts | `3406` |
| **PayloadAllTheThings** | Extensive library of web-based payloads | `3407` |

## 🛠 Installation & Deployment

### Prerequisites

  * **Docker** installed and running.
  * **Docker Compose** (V2 recommended).
  * Ensure the source directories (e.g., `./hacktricks`, `./gtfobins`) are populated with their respective `Dockerfile` and site content.

### Quick Start

1.  Clone this repository to your local testing machine.
2.  Navigate to the root directory containing the `docker-compose.yml`.
3.  Build, launch and update the arsenal using the following command:
    ```bash
    docker compose up -d --build
    ```
4.  Access any tool by navigating to `http://localhost:[PORT]` in your browser.
5.  Stop application:
    ```bash
    docker compose down
    ```

## 📜 Credits & Original Authors

**Blackout Arsenal** is a deployment wrapper. The real power comes from the tireless work of the community members who maintain these repositories. Please support and credit the original projects:

  * **Exploit-Notes:** [exploit-notes.hdks.org](https://exploit-notes.hdks.org/)
  * **GTFOBins:** [gtfobins.github.io](https://gtfobins.github.io/)
  * **HackTheCloud:** [https://hackingthe.cloud/](https://hackingthe.cloud/)
  * **HackTricks:** [book.hacktricks.xyz](https://book.hacktricks.xyz/)
  * **The Hacker Recipes:** [thehacker.recipes](https://thehacker.recipes/)
  * **InternetAllTheThings:** [internetallthethings](https://swisskyrepo.github.io/InternalAllTheThings/)
  * **LOLBAS:** [lolbas-project.github.io](https://lolbas-project.github.io/)
  * **PayloadsAllTheThings:** [github.com/swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)

## ⚠️ Important Disclaimer

**Non-Ownership:** I do not own, maintain, or claim authorship of the specific tools, documentation, or site content contained within these Docker images. **Blackout Arsenal** is strictly a management utility created to facilitate offline access.

**Professional Ethics:** This tool must not be used to misrepresent the work of others. Do not claim the content of these resources as your own. Always provide proper attribution to the original authors listed in the credits section when referencing this data in professional reports.

**Usage:** This arsenal is intended for authorized security testing and educational purposes only. Always operate within the scope of your engagement and local laws.
