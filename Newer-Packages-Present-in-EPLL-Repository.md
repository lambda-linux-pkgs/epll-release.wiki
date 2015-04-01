EPLL is a _layered repository_ on top of `amzn*.repo` repositories. Here we track newer _versions_ of packages that are present in EPLL but not yet available in `amzn*.repo`. Once Amazon Linux AMI team integrates the newer version of the package into `amzn*.repo`, we will remove them from this list and our repositories.

| Name | Version |
| ---- | ------- |
| fontconfig | 2.10.95 |
| pango | 1.34.1 |
| perl-namespace-autoclean | 0.19 |
| perl-Class-XSAccessor | 1.19 |
| python-decoratortools | 1.7 |