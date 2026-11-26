# Cyberastuces OS — Releases & Miroirs Officiels

Dépôt public officiel dédié à la distribution des images **Cyberastuces OS Live Bootable (UEFI & Legacy BIOS)** et de leurs empreintes cryptographiques SHA-256.

- **Portail officiel** : https://cyberastucesos.42web.io
- **Centre de téléchargement** : https://cyberastucesos.42web.io/download
- **Documentation** : https://cyberastucesos.42web.io/docs

## Empreinte SHA-256 Officielle (v6.0.0)

```text
87f5cafc9852f480d3f2b7e6d2fc1df8521a0d4e21cc84b3ecc71ff432c7d110  CyberastucesOS-Live-amd64.iso
```

### Vérification d'intégrité
- **Windows (PowerShell)** :
  ```powershell
  Get-FileHash CyberastucesOS-Live-amd64.iso -Algorithm SHA256
  ```
- **Linux / macOS** :
  ```bash
  sha256sum -c CyberastucesOS-Live-amd64.iso.sha256
  ```
