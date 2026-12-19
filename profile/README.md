<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="vervet-labs-dark.svg">
    <img src="vervet-labs.svg" alt="Vervet Labs" width="320">
  </picture>
</p>

<p align="center"><b>Une alerte précise par chemin d'attaque, pas du bruit.</b></p>

Les singes vervets ont un cri d'alarme distinct pour chaque prédateur. Nous appliquons la même idée à la sécurité cloud : signaler les **chemins d'attaque réellement exploitables** dans l'infrastructure *avant* le déploiement, au lieu de noyer les équipes sous des centaines d'alertes isolées.

### 🛠️ Chutter

[**Chutter**](https://github.com/Vervet-Labs/chutter) analyse votre infrastructure-as-code (Terraform AWS, Kubernetes) et les résultats de scanners comme Trivy ou Checkov, puis construit le **graphe des chemins d'attaque exploitables**, directement dans votre CI.

```bash
pip install chutter
chutter scan ./infra
```

### 🤝 Contribuer

Les contributions sont les bienvenues : lisez le [guide de contribution](https://github.com/Vervet-Labs/.github/blob/main/CONTRIBUTING.md) et notre [politique de sécurité](https://github.com/Vervet-Labs/.github/blob/main/SECURITY.md).
