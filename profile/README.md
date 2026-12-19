<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="vervet-labs-dark.svg">
    <img src="vervet-labs.svg" alt="Vervet Labs" width="320">
  </picture>
</p>

<p align="center"><b>One precise alarm per attack path, not noise.</b></p>

<p align="center">
  <a href="https://vervetlabs.com">Website</a> ·
  <a href="https://www.linkedin.com/company/vervetlabs">LinkedIn</a> ·
  <a href="https://x.com/vervetlabs">X</a> ·
  <a href="https://bsky.app/profile/vervetlabs.com">Bluesky</a>
</p>

Vervet monkeys have a distinct alarm call for each predator. We apply the same idea to cloud security: flag the **attack paths that can actually be exploited** in your infrastructure *before* it is deployed, instead of burying teams under hundreds of isolated warnings.

### 🛠️ Chutter

[**Chutter**](https://github.com/Vervet-Labs/chutter) reads your infrastructure-as-code (Terraform for AWS, Kubernetes) and the findings of scanners such as Trivy or Checkov, then builds the **graph of exploitable attack paths**, right in your CI.

```bash
pip install chutter
chutter scan ./infra
```

### 🤝 Contributing

External contributions are not open yet. See the [contributing guide](https://github.com/Vervet-Labs/.github/blob/main/CONTRIBUTING.md) and the [security policy](https://github.com/Vervet-Labs/.github/blob/main/SECURITY.md).
