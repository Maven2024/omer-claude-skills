# Claude'a Plugin Olarak Yükleme

Bu repo bir **Claude Code plugin marketplace**'idir. Hem Claude Code (terminal) hem de Cowork üzerinden yüklenebilir.

## Seçenek 1 — Yerel klasörden (GitHub'a push'tan ÖNCE de çalışır)

Repo'yu bilgisayarına indir/klonla, sonra Claude Code'da:

```bash
# Marketplace'i ekle
/plugin marketplace add /path/to/omer-claude-skills

# Tek tek skill kur:
/plugin install brand-guidelines@omer-claude-skills
/plugin install skill-creator@omer-claude-skills
/plugin install canvas-design@omer-claude-skills
# ... vs

# Hepsini görmek için:
/plugin marketplace list omer-claude-skills
```

## Seçenek 2 — GitHub üzerinden (push ettikten sonra)

```bash
# Önce repo'yu push'la (PUSH_TO_GITHUB.md'ye bak)
# Sonra Claude Code'da:
/plugin marketplace add maven2024/omer-claude-skills
/plugin install brand-guidelines@omer-claude-skills
```

## Seçenek 3 — Tek tek skill olarak (~/.claude/skills/ altına)

Eğer plugin sistemi yerine direkt skill olarak istersen:

```bash
# Her skill kendi başına SKILL.md içeren bir klasör. Şunları kopyala:
cp -r brand-guidelines ~/.claude/skills/
cp -r canvas-design ~/.claude/skills/
# ... vs
```

Claude bir sonraki başlangıçta SKILL.md frontmatter'ından bunları otomatik tanır.

## Yapı

```
omer-claude-skills/
├── .claude-plugin/
│   └── marketplace.json          ← top-level marketplace (29 plugin listeli)
├── artifacts-builder/SKILL.md
├── brand-guidelines/SKILL.md
├── canvas-design/SKILL.md
├── ...
├── connect-apps-plugin/           ← çalışan Claude Code plugin (.claude-plugin/plugin.json)
├── composio-skills/               ← 832 entegrasyon skill'i (ayrı marketplace)
└── document-skills/               ← docx, pdf, pptx, xlsx alt skill'leri
```

## İçerikteki başlıca skill'ler

- **brand-guidelines** — Anthropic brand renkleri & tipografi
- **canvas-design** — Poster/sanat tasarımı (.png, .pdf)
- **artifacts-builder** — Karmaşık Claude.ai artifact'ları
- **skill-creator** — Yeni skill yaratma sihirbazı
- **content-research-writer** — Araştırma + içerik yazımı
- **slack-gif-creator** — Slack için GIF üretme
- **tailored-resume-generator** — Pozisyona uyarlanmış CV
- **theme-factory** — UI tema üretici
- **video-downloader** — YouTube/web video indirici
- **webapp-testing** — Playwright ile web uygulaması testi
- **mcp-builder** — Yeni MCP server oluşturma
- **internal-comms** — Şirket içi iletişim (3P, newsletter, vs)
- **lead-research-assistant** — Lead araştırma & outreach
- **meeting-insights-analyzer** — Toplantı transcript analizi
- **invoice-organizer** — Fatura organize etme
- ...ve 14 tane daha (toplam **29 top-level skill**)

Ayrıca `composio-skills/` altında 832 Composio entegrasyon skill'i var (ably, airtable, asana, ... her şey).
