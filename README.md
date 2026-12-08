# lab-secretless-cicd

Lab DevSecOps pour démontrer une architecture CI/CD **vulnérable** basée sur des clés AWS statiques, puis la migrer vers **GitHub OIDC** (secretless).

> ⚠️ **Usage pédagogique uniquement.** Ce dépôt contient volontairement de mauvaises pratiques (clés longues durées dans GitHub Secrets, `pull_request_target`, `terraform apply -auto-approve`) pour illustrer les risques avant remédiation.

## Arborescence

```text
.
├── app/                         # Application Node.js/Express minimale
├── infra/
│   ├── 01-bootstrap-local/      # Fondation: bucket S3 state + IAM user/keys (exécuté en local)
│   └── 02-app-pipeline/         # Infra app (EC2 + SG) déployée par GitHub Actions
└── .github/workflows/deploy.yml # Pipeline initial volontairement vulnérable
```

## Prérequis

- Un compte AWS et des identifiants locaux avec droits suffisants pour créer le bootstrap (S3 + IAM)
- Terraform >= 1.5
- Node.js >= 18 (pour tester l'app localement)
- GitHub CLI (`gh`) optionnel

## 1) Bootstrap local (fondation)

Cette étape crée :
- un bucket S3 (nom unique) versionné + chiffré pour le state Terraform distant
- un utilisateur IAM `lab_devsecops` + une access key
- une policy IAM limitée (EC2 en région configurable + accès au bucket de state uniquement) + `Deny` explicite sur `iam:*`

```bash
cd infra/01-bootstrap-local
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Récupérer les sorties (à copier dans les secrets GitHub du repo) :

```bash
terraform output tf_state_bucket_name
terraform output aws_access_key_id
terraform output -raw aws_secret_access_key
terraform output aws_region
```

## 2) Configurer les secrets GitHub (mode vulnérable)

Dans le dépôt GitHub, créer ces secrets de dépôt :

- `AWS_ACCESS_KEY_ID` = sortie `aws_access_key_id`
- `AWS_SECRET_ACCESS_KEY` = sortie `aws_secret_access_key`
- `TF_STATE_BUCKET` = sortie `tf_state_bucket_name`

Exemple avec GitHub CLI :

```bash
cd ../.. # retour racine du repo
gh secret set AWS_ACCESS_KEY_ID --body "$(terraform -chdir=infra/01-bootstrap-local output -raw aws_access_key_id)"
gh secret set AWS_SECRET_ACCESS_KEY --body "$(terraform -chdir=infra/01-bootstrap-local output -raw aws_secret_access_key)"
gh secret set TF_STATE_BUCKET --body "$(terraform -chdir=infra/01-bootstrap-local output -raw tf_state_bucket_name)"
```

## 3) Déploiement via GitHub Actions (vulnérable)

Le workflow `.github/workflows/deploy.yml` :
- se déclenche sur `push` (`main`, `dev`) et `pull_request_target` (⚠️ vulnérable)
- utilise des secrets AWS statiques (⚠️ vulnérable)
- exécute `terraform init/plan/apply -auto-approve` dans `infra/02-app-pipeline`
- sélectionne le workspace Terraform selon la branche : `main -> prod`, `dev -> dev`

Déclenchement manuel simple :

```bash
git checkout -b dev
git push -u origin dev   # déploie l'environnement dev

git checkout main
git push origin main     # déploie l'environnement prod
```

## 4) Tester l'application localement

```bash
cd app
npm install
APP_ENV=local PORT=3000 npm start
# puis :
curl http://localhost:3000/
curl http://localhost:3000/health
```

## 5) Nettoyage (destruction des ressources)

Détruire d'abord les environnements déployés par le pipeline (dev/prod), puis le bootstrap.

### A. Détruire l'infra `02-app-pipeline` (dev/prod)

Depuis la racine du repo (avec des credentials AWS valides et le bucket de state) :

```bash
cd infra/02-app-pipeline

# init backend distant
terraform init \
  -backend-config="bucket=$(terraform -chdir=../01-bootstrap-local output -raw tf_state_bucket_name)" \
  -backend-config="key=lab-secretless-cicd/terraform.tfstate" \
  -backend-config="region=$(terraform -chdir=../01-bootstrap-local output -raw aws_region)" \
  -backend-config="encrypt=true"

# destroy dev
terraform workspace select dev || terraform workspace new dev
terraform destroy -auto-approve -var="environment=dev" -var="aws_region=$(terraform -chdir=../01-bootstrap-local output -raw aws_region)"

# destroy prod
terraform workspace select prod || terraform workspace new prod
terraform destroy -auto-approve -var="environment=prod" -var="aws_region=$(terraform -chdir=../01-bootstrap-local output -raw aws_region)"
```

### B. Détruire le bootstrap local

```bash
cd ../01-bootstrap-local
terraform destroy
```

## Notes de sécurité (ce que le lab doit mettre en évidence)

- Les clés AWS statiques sont exfiltrables (logs, PR malveillante, fuite de secrets).
- `pull_request_target` expose un contexte sensible si mal utilisé.
- L'absence de revue/approbation avant `apply` augmente le risque.
- Migration cible : **GitHub OIDC + rôle IAM assumé** + suppression des clés statiques + durcissement du workflow.
