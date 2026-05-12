# GitHub'a Push Etme

Bu repo orijinal `ComposioHQ/awesome-claude-skills`'ten **bağı koparılmış** bir kopya. Fresh git history (tek commit), sen kendi remote'unla push'layabilirsin.

GitHub username: **`maven2024`** → hedef repo: `https://github.com/maven2024/omer-claude-skills`

## 1. GitHub'da yeni repo oluştur

[github.com/new](https://github.com/new) → **Repository name**: `omer-claude-skills` → **Public** (veya Private) → **README/LICENSE/gitignore EKLEME** (içeride zaten var) → **Create repository**.

## 2. Lokal klasöre gel ve push'la

Remote ben senin için zaten ekledim. Yapman gereken tek şey:

```bash
cd "/Users/omergokdemir/Library/Application Support/Claude/local-agent-mode-sessions/83049855-b7c5-4f1d-b739-859c5446dc0e/c05772b5-6c55-4dd4-94df-f83bb44024c9/local_717ddb72-0058-4089-9bee-137e329ed044/outputs/omer-claude-skills"

git push -u origin main
```

HTTPS soracaksa kullanıcı adı = `maven2024`, parola = **GitHub personal access token** (şifre değil — [github.com/settings/tokens](https://github.com/settings/tokens) → Generate new token (classic) → `repo` scope'unu seç).

## SSH kullanıyorsan

```bash
git remote set-url origin git@github.com:maven2024/omer-claude-skills.git
git push -u origin main
```

## GitHub CLI varsa (tek komutta — repo'yu da otomatik açar)

```bash
cd "/Users/omergokdemir/Library/Application Support/Claude/local-agent-mode-sessions/83049855-b7c5-4f1d-b739-859c5446dc0e/c05772b5-6c55-4dd4-94df-f83bb44024c9/local_717ddb72-0058-4089-9bee-137e329ed044/outputs/omer-claude-skills"
gh repo create maven2024/omer-claude-skills --public --source=. --push
```

(`gh auth login` daha önce yapıldıysa hiçbir şey sormaz.)

## 3. Doğrula

```bash
git remote -v
git log --oneline
```

`origin  https://github.com/maven2024/omer-claude-skills.git (fetch/push)` görmelisin, ve **tek commit**: `Initial commit: import awesome-claude-skills and add top-level marketplace.json`.

## Sonraki adım

Push bitince Claude Code'da plugin olarak yükle:

```bash
/plugin marketplace add maven2024/omer-claude-skills
/plugin install brand-guidelines@omer-claude-skills
```

Detay için `INSTALL_AS_CLAUDE_PLUGIN.md`.
