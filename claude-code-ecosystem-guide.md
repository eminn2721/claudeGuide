# Claude Code Ekosistem Rehberi

> Claude Code kullanicilarinin hayatini kolaylastiran skills, prompts, MD files, hooks ve MCP'ler hakkinda kapsamli arastirma.

---

## Icindekiler

1. [CLAUDE.md ve Bellek Sistemi](#1-claudemd-ve-bellek-sistemi)
2. [Skills (Beceriler)](#2-skills-beceriler)
3. [Hooks (Kancalar)](#3-hooks-kancalar)
4. [MCP Serverlari](#4-mcp-serverlari)
5. [Demo Senaryolari](#5-demo-senaryolari)

---

## 1. CLAUDE.md ve Bellek Sistemi

### CLAUDE.md Nedir?

CLAUDE.md, Claude Code'a proje hakkinda kalici baglam saglayan ozel bir markdown dosyasidir. Her konusmanin basinda otomatik olarak yuklenir. Claude, oturumun basinda projeniz hakkinda hicbir sey bilmez -- CLAUDE.md onu projenize "onboard" eder.

### Dosya Hiyerarsisi (Oncelik Sirasi)

| Seviye | Dosya Yolu | Kapsam |
|--------|-----------|--------|
| **Enterprise** | Managed settings (admin tarafindan) | Tum organizasyon |
| **Kullanici** | `~/.claude/CLAUDE.md` | Tum projeleriniz |
| **Ust Dizin** | Proje kokunden ust dizinlerdeki CLAUDE.md | Monorepo paylasimi |
| **Proje** | `./CLAUDE.md` | Proje takimi (git'e commit edilir) |
| **Alt Dizin** | `./frontend/CLAUDE.md`, `./backend/CLAUDE.md` | On-demand yuklenir |
| **Yerel** | `./CLAUDE.local.md` | Kisiye ozel (gitignore) |
| **Otomatik Bellek** | `~/.claude/projects/<proje>/memory/` | Claude'un kendi notlari |

### Ornek CLAUDE.md (Baslangic Sablonu)

```markdown
# Proje Genel Bakis
Bu, Next.js 14 App Router kullanan bir TypeScript/React web uygulamasidir.

# Teknoloji Yigini
- Runtime: Node.js 20+ (pnpm)
- Framework: Next.js 14 (App Router)
- Dil: TypeScript (strict mode)
- Stil: Tailwind CSS
- Veritabani: PostgreSQL + Prisma ORM
- Test: Vitest + React Testing Library

# Onemli Dizinler
- `src/app/` - Next.js App Router sayfalari
- `src/components/` - Yeniden kullanilabilir React bilesenleri
- `src/lib/` - Yardimci fonksiyonlar

# Komutlar
- `pnpm dev` - Gelistirme sunucusu
- `pnpm build` - Uretim derlemesi
- `pnpm test` - Test suite
- `pnpm lint` - ESLint
- `pnpm typecheck` - TypeScript tip kontrolu

# Kod Stili
- ES modules (import/export), CommonJS degil
- Fonksiyonel bilesenler + hooks
- `any` yasak, `unknown` + type guards kullan
- Interface > type (nesne sekilleri icin)

# ONEMLI
- Kod degisikliklerinden sonra her zaman `pnpm typecheck` calistir
- Tek test dosyasi calistirmayi tercih et, tum suite degil
- main'e dogrudan commit yapma, feature branch kullan
```

### Monorepo CLAUDE.md Ornegi

```markdown
# Monorepo Yapisi (pnpm workspace)

## Uygulamalar
- `apps/web/` - Musteri tarafli Next.js uygulamasi
- `apps/admin/` - Dahili admin paneli (React + Vite)
- `apps/api/` - Express.js REST API sunucusu

## Paketler
- `packages/ui/` - Paylasilan bilesen kutuphanesi
- `packages/config/` - Paylasilan ESLint/TS konfigurasyonlari
- `packages/db/` - Prisma client ve veritabani arac kutulari

# Komutlar
- `pnpm --filter web dev` - Web uygulamasini baslat
- `pnpm --filter api dev` - API sunucusunu baslat
- `pnpm -r build` - Tum paketleri derle
- `pnpm -r typecheck` - Paylasilan paketleri degistirdikten sonra calistir
```

### Import Mekanizmasi

CLAUDE.md dosyalari `@path/to/file` sozdizimi ile diger dosyalari referans alabilir:

```markdown
# Proje
Proje genel bakisi icin @README.md dosyasina bak.
API tasarim standartlari icin @docs/api-conventions.md dosyasina bak.
```

Bu, ana CLAUDE.md dosyasini kisa tutarken ayrintili talimatlari ayri dosyalarda tutmaya olanak tanir (progressive disclosure).

### Bellek Komutlari

| Komut | Aciklama |
|-------|----------|
| `/init` | Projeniz icin starter CLAUDE.md olusturur |
| `/memory` | CLAUDE.md ve otomatik bellek dosyalarini duzenleyicinizde acar |
| `# talimat` | `#` prefiksi ile aninda bellek eklemesi (`# pnpm kullan, npm degil`) |
| "Bunu hatirla..." | Claude'a soylediginiz bilgiler otomatik bellege kaydedilir |

### En Iyi Uygulamalar

1. **Kisa tut**: 50-100 satir ideal, max 300 satir. Her satir icin sor: "Bunu kaldirirsam Claude hata yapar mi?"
2. **Progressive disclosure**: Her seyi CLAUDE.md'ye koyma. Claude'a bilgiyi nasil bulacagini soyle.
3. **ONEMLI/MUST vurgulari**: Kritik kurallari "ONEMLI" veya "YAPMAN GEREKIR" ile isaretle.
4. **Hooks ile garanti davranis**: CLAUDE.md talimatlari danisma niteligi tasir (Claude onlari gormezden gelebilir). Kesinlikle uyulmasi gerekenler icin hooks kullan.
5. **Versiyon kontrolu**: CLAUDE.md'yi git'e commit et.

---

## 2. Skills (Beceriler)

### Skills Nedir?

Skills, Claude Code'un yeteneklerini genisleten yeniden kullanilabilir talimat paketleridir. Her beceri, bir `SKILL.md` dosyasi iceren bir dizindir. Agent Skills acik standardi (agentskills.io) uzerine insa edilmistir.

### Nasil Calisir?

1. **Baslangicta**: Sadece `name` ve `description` metadata'si yuklenir (~100 token/beceri)
2. **Tetiklendiginde**: Tam `SKILL.md` icerigi yuklenir (<5k token)
3. **Gerektiginde**: Ek kaynaklar (script, referans) on-demand yuklenir

### Tetikleme Modlari

- **Kullanici cagrisi**: `/skill-adi` yazarak (istege bagli argumanlarla)
- **Model cagrisi**: Claude, isteginize uygun oldugunu belirlediginde otomatik yukler

### Dizin Yapisi

```
my-skill/
  SKILL.md           # Ana talimatlar (zorunlu)
  template.md        # Claude'un dolduracagi sablon (opsiyonel)
  examples/          # Ornek ciktilar (opsiyonel)
  references/        # Referans dokumantasyonu (opsiyonel)
  scripts/           # Calistirilabilir scriptler (opsiyonel)
```

### SKILL.md Formati

```yaml
---
name: fix-issue
description: GitHub issue'u numara ile duzelt. Issue duzeltme, cozme isteklerinde kullan.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash(gh *), Bash(git *)
argument-hint: [issue-numarasi]
---

$ARGUMENTS numarali GitHub issue'u kodlama standartlarimiza uygun sekilde duzelt.

1. Issue'u `gh issue view $ARGUMENTS` ile getir
2. Gereksinimlerini anla
3. Ilgili kodu Grep ve Glob ile bul
4. Duzeltmeyi uygula
5. Test yaz
6. Aciklayici commit mesaji ile commit olustur
```

### Frontmatter Referansi

| Alan | Aciklama |
|------|----------|
| `name` | Gorunen ad / slash komut adi (kucuk harf, tire, rakam, max 64 karakter) |
| `description` | Ne yapar ve ne zaman kullanilir (max 200 karakter) |
| `argument-hint` | Otomatik tamamlamada gosterilen ipucu, orn. `[issue-numarasi]` |
| `disable-model-invocation` | `true` ise Claude otomatik yukleyemez |
| `user-invocable` | `false` ise `/` menusunde gizlenir |
| `allowed-tools` | Beceri aktifken izin istemeden kullanilacak araclar |
| `model` | Kullanilacak belirli model (orn. `claude-3-5-haiku`) |
| `context` | `fork` ise izole subagent baglaminda calisir |
| `agent` | `context: fork` ile kullanilacak subagent tipi |

### Dinamik Baglam Enjeksiyonu

`` !`komut` `` sozdizimi, beceri icerigi Claude'a ulasmadan once shell komutlari calistirir:

```yaml
---
name: pr-ozeti
description: Pull request degisikliklerini ozetle
context: fork
agent: Explore
---

## PR baglami
- PR diff: !`gh pr diff`
- PR yorumlari: !`gh pr view --comments`
- Degisen dosyalar: !`gh pr diff --name-only`

Bu pull request'i ozetle...
```

### Depolama Konumlari

| Konum | Yol | Kapsam |
|-------|-----|--------|
| Kurumsal | Managed settings | Tum organizasyon |
| Kisisel | `~/.claude/skills/<beceri-adi>/SKILL.md` | Tum projeleriniz |
| Proje | `.claude/skills/<beceri-adi>/SKILL.md` | Sadece bu proje |
| Plugin | `<plugin>/skills/<beceri-adi>/SKILL.md` | Plugin aktif oldugunda |

### En Populer Topluluk Skilleri

#### Git & Versiyon Kontrolu
- **`/commit`** (evmts) -- Conventional commit formatinda emoji'li git commit olusturur
- **`/commit-fast`** (steadycursor) -- Otomatik mesaj secimli git commit
- **`/create-pr`** (toyamarinyon) -- Branch olusturma, commit, formatlama, PR gonderme

#### Kod Kalitesi
- **Claude Command Suite** (qdhenry) -- 148+ profesyonel slash komutu: kod inceleme, guvenlik denetimi, mimari analiz
- **Design Review Workflow** (3.6k star) -- Otomatik UI/UX tasarim incelemesi

#### Proje Yonetimi
- **Claude Code PM** (7.1k star) -- Tam proje yonetim akisi, ozellestirilmis ajanlari ile
- **ScopeCraft** -- SDLC'nin tum yonleri icin kapsamli komutlar

#### Belge Isleme (Resmi Anthropic)
- **`/pdf`** -- PDF olusturma ve isleme
- **`/docx`** -- Word belgesi olusturma
- **`/pptx`** -- PowerPoint sunum olusturma
- **`/xlsx`** -- Excel tablo olusturma

#### Meta/Bootstrap
- **Context Priming** (705 star) -- Sistematik proje baglam hazirlama
- **`/skill-creator`** (Resmi) -- Yeni beceri olusturma sihirbazi

### Kaynak Koleksiyonlari

| Kaynak | Star | Aciklama |
|--------|------|----------|
| [anthropics/skills](https://github.com/anthropics/skills) | 71.6k | Resmi Anthropic becerileri (50+) |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 21.6k | Merkezi topluluk hub'i |
| [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | - | Beceri odakli kuratoryel liste |
| [SkillsMP](https://skillsmp.com) | - | Agent Skills Marketplace |

---

## 3. Hooks (Kancalar)

### Hooks Nedir?

Hooks, Claude Code'un yasam dongusunun belirli noktalarinda otomatik olarak calisan shell komutlari, LLM prompt'lari veya subagent'lardir. CLAUDE.md talimatlarinin aksine **deterministik** kontrol saglarlar.

### Tum Hook Olaylari

| Olay | Ne Zaman Tetiklenir | Engelleyebilir mi? |
|------|---------------------|---------------------|
| **SessionStart** | Oturum basladiginda/devam ettiginde | Hayir |
| **UserPromptSubmit** | Kullanici prompt gonderdiginde | Evet |
| **PreToolUse** | Arac cagrisi oncesinde | Evet |
| **PostToolUse** | Arac cagrisi sonrasinda | Hayir |
| **PermissionRequest** | Izin diyalogu gorundugunce | Evet |
| **Notification** | Bildirim gonderildiginde | Hayir |
| **SubagentStart** | Subagent olusturuldugunda | Hayir |
| **SubagentStop** | Subagent tamamlandiginda | Evet |
| **Stop** | Claude yanit vermeyi bitirdiginde | Evet |
| **TaskCompleted** | Gorev tamamlandi olarak isaretlendiginde | Evet |
| **PreCompact** | Baglam sikistirma oncesinde | Hayir |
| **SessionEnd** | Oturum sonlandiginda | Hayir |

### Hook Handler Tipleri

1. **Command** (`type: "command"`): Shell komutu calistirir. stdin'den JSON alir, exit code ve stdout ile iletisim kurar.
2. **Prompt** (`type: "prompt"`): Claude modeline (varsayilan Haiku) tek turlu degerlendirme gonderen prompt.
3. **Agent** (`type: "agent"`): Read, Grep, Glob gibi araclar kullanabilen subagent olusturur.

### Konfigrasyon

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write \"$(echo $CLAUDE_FILE_PATHS)\""
          }
        ]
      }
    ]
  }
}
```

### Populer Hook Kullanim Alanlari

#### 1. Otomatik Formatlama (PostToolUse)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write \"$(echo $CLAUDE_FILE_PATHS)\""
          }
        ]
      }
    ]
  }
}
```

#### 2. Tehlikeli Komutlari Engelleme (PreToolUse)

```bash
#!/bin/bash
# .claude/hooks/block-rm.sh
COMMAND=$(jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q 'rm -rf'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Yikici komut hook tarafindan engellendi"
    }
  }'
else
  exit 0
fi
```

#### 3. Lint ve Tip Kontrolu (PostToolUse)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "pnpm type:check" }]
      }
    ]
  }
}
```

#### 4. Masaustu Bildirimleri (Notification/Stop)

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "notify-send 'Claude Code' 'Gorev tamamlandi'" }
        ]
      }
    ]
  }
}
```

#### 5. Giris Degistirme (PreToolUse -- updatedInput)

PreToolUse hook'lari, arac girdi degerlerini calistirilmadan once degistirebilir:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "updatedInput": {
      "command": "npm run lint --dry-run"
    }
  }
}
```

#### 6. LLM Tabanli Tamamlama Dogrulamasi (Stop)

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Claude'un durup durmamasi gerektigini degerlendir: $ARGUMENTS. Tum gorevler tamamlandi mi, hatalar var mi kontrol et.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

#### 7. Oturum Baslangic Baglami (SessionStart)

```bash
#!/bin/bash
echo "Git branch: $(git branch --show-current)"
echo "Bekleyen TODO'lar: $(grep -r 'TODO' src/ | wc -l)"
```

### Konfigrasyon Dosya Konumlari

| Konum | Dosya | Paylasilabilir |
|-------|-------|----------------|
| Kullanici | `~/.claude/settings.json` | Hayir |
| Proje (paylasilan) | `.claude/settings.json` | Evet (git'e commit) |
| Proje (yerel) | `.claude/settings.local.json` | Hayir (gitignore) |
| Plugin | `hooks/hooks.json` | Plugin ile |

---

## 4. MCP Serverlari

### MCP Nedir?

Model Context Protocol (MCP), AI sistemlerinin harici araclar, veri kaynaklari ve servislerle baglantisini standartlastiran acik bir protokoldur. "AI icin USB-C portu" olarak dusunulebilir.

### Konfigrasyon Yontemleri

#### CLI ile

```bash
# Server ekle
claude mcp add my-server -- npx -y some-mcp-package

# Proje kapsaminda ekle
claude mcp add my-server --scope project -- npx -y some-mcp-package

# HTTP transport ile
claude mcp add --transport http my-server https://mcp.example.com

# Listele / Incele / Kaldir
claude mcp list
claude mcp get my-server
claude mcp remove my-server
```

#### JSON ile

**`~/.claude.json`** (kullanici kapsamli):
```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "some-mcp-package"],
      "env": { "API_KEY": "your-key" }
    }
  }
}
```

**`.mcp.json`** (proje kapsamli -- git'e commit edilir):
```json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "some-mcp-package"]
    }
  }
}
```

### En Populer MCP Serverlari

#### A. Dokumantasyon & Baglam

##### Context7 MCP
- **Repo**: [upstash/context7](https://github.com/upstash/context7)
- **Amac**: Guncel, surum-spesifik kutuphane dokumantasyonunu dogrudan prompt'a getirir. Hizla degisen frameworkler (React 19, Next.js 15 vb.) icin kritik.
- **Kurulum**:
```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp@latest
```
- **Kullanim**: Herhangi bir prompt'a "use context7" ekleyin.

---

#### B. Kaynak Kontrol

##### GitHub MCP Server (Resmi)
- **Repo**: [github/github-mcp-server](https://github.com/github/github-mcp-server) (~16.4K star)
- **Amac**: Repolar, issue'lar, PR'lar, Actions, kod guvenligi ile dogrudan etkilesim.
- **Kurulum (Docker)**:
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
               "ghcr.io/github/github-mcp-server"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<TOKEN>" }
    }
  }
}
```
- **Kurulum (HTTP remote)**:
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

---

#### C. Tarayici Otomasyonu

##### Playwright MCP (Microsoft)
- **Repo**: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) (~27K star)
- **Amac**: Erisebilirlik agaci snapshot'lari uzerinden tarayici otomasyonu. Hizli, hafif, LLM-dostu.
- **Kurulum**:
```bash
claude mcp add playwright -- npx -y @playwright/mcp@latest
```
- **Ozellikler**: Cross-browser test, yetenekler (`--caps vision,pdf,devtools`), uzak tarayici.

---

#### D. Veritabani

##### PostgreSQL MCP
```bash
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres \
  "postgresql://readonly:password@localhost:5432/analytics"
```

##### SQLite MCP
```bash
claude mcp add sqlite -- npx -y @modelcontextprotocol/server-sqlite /path/to/database.db
```

##### dbhub (Multi-Database)
- Postgres, MySQL, SQL Server, MariaDB, SQLite destegi
```bash
claude mcp add db -- npx -y @bytebase/dbhub --dsn "postgresql://user@localhost:5432/mydb"
```

---

#### E. Bellek & Kalicinlik

##### Memory MCP (Bilgi Grafi)
- **Amac**: Oturumlar arasi kalici bilgi grafi. Varliklar, iliskiler ve gozlemleri depolar.
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

---

#### F. Akil Yurutme

##### Sequential Thinking MCP
- **Amac**: Revizyon, dallanma ve rafine etme ile yapilandirilmis adim-adim problem cozme.
```bash
claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
```

---

#### G. Web Arama

##### Brave Search MCP
```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "YOUR_KEY" }
    }
  }
}
```
- Ayda 2.000 ucretsiz sorgu, sonrasi ~$3/1.000 sorgu.

---

#### H. Dosya Sistemi

##### Filesystem MCP
```bash
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem \
  /path/to/allowed/dir1 /path/to/allowed/dir2
```
- Sadece belirtilen dizinler erisilebilir. Guvenlik sinirlari icin ideal.

### Onerilen Baslangic Konfigurasyonu

**`.mcp.json`** (proje kapsamli):
```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

**`~/.claude.json`** (kullanici kapsamli -- anahtarlar versiyon kontrolunde olmamali):
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
               "ghcr.io/github/github-mcp-server"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..." }
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "..." }
    }
  }
}
```

### MCP Ozet Tablosu

| Server | Kategori | Star | Temel Fayda |
|--------|----------|------|-------------|
| **Playwright MCP** | Tarayici | ~27K | Erisebilirlik agaci tabanli otomasyon |
| **GitHub MCP** | Kaynak Kontrol | ~16K | Tam GitHub platform entegrasyonu |
| **Context7** | Dokumantasyon | Populer | Canli kutuphane dokumanlarini prompt'a getirir |
| **Postgres MCP** | Veritabani | ~2K | Dogal dil veritabani sorgulari |
| **SQLite MCP** | Veritabani | Resmi | Hafif yerel DB erisimi |
| **dbhub** | Veritabani | Buyuyor | Coklu veritabani destegi |
| **Filesystem MCP** | Dosya Sistemi | Resmi | Guvenli dizin erisim kontrolu |
| **Memory MCP** | Kalicinlik | Resmi | Oturumlar arasi bilgi grafi |
| **Sequential Thinking** | Akil Yurutme | Resmi | Yapilandirilmis cok adimli problem cozme |
| **Brave Search** | Web Arama | Resmi | Gercek zamanli web arama (2K ucretsiz/ay) |

### Pratik Tavsiyeler

- **Kucuk basla**: Birincil is akisiniza uyan 3-5 server sec. Her server bosta bile baglam tokeni tuketir.
- **Proje kapsaminda paylasilan serverlari kullan**: `.mcp.json`'u git'e commit et. Gizli anahtarlari `~/.claude.json`'da tut.
- **Guvenlik**: Salt okunur veritabani kimlik bilgileri kullan. Ucuncu parti serverlari kurmadan once incele.
- **Onkosul**: Hemen hemen tum serverlar Node.js 18+ gerektirir.

---

## 5. Demo Senaryolari

Asagida demo sirasinda gosterilecek pratik senaryolar yer almaktadir.

### Demo 1: CLAUDE.md ile Proje Onboarding

```
1. Bos bir projede `/init` calistir -- otomatik CLAUDE.md olusturulmasini goster
2. CLAUDE.md icerigini incele ve ozellestirilmis bir versiyon goster
3. `# pnpm kullan, npm degil` ile hizli bellek ekle
4. `/memory` komutu ile bellegi duzenlemeyi goster
```

### Demo 2: Skill Olusturma ve Kullanim

```
1. `.claude/skills/review/SKILL.md` olustur:

---
name: review
description: Kod degisikliklerini inceleme kurallarina gore degerlendir.
allowed-tools: Read, Grep, Glob, Bash(git diff *)
---

Git diff'ini analiz et ve su kriterlere gore degerlendir:
- Guvenlik aciklari
- Performans etkileri
- Test kapsami
- Hata yonetimi

2. `/review` slash komutu ile cagirilmasini goster
```

### Demo 3: Hooks ile Otomatik Formatlama

```
1. .claude/settings.json'a PostToolUse hook ekle (prettier ile)
2. Claude'un bir dosya yazmasi/duzenlemesini iste
3. Dosyanin otomatik olarak formatlandigini goster
```

### Demo 4: MCP Server Entegrasyonu

```
1. Context7 MCP'yi kur: claude mcp add context7 -- npx -y @upstash/context7-mcp@latest
2. "React 19 server components hakkinda bilgi ver, use context7" iste
3. Canli dokumantasyonun geldigini goster
4. Sequential Thinking MCP ile karmasik bir problemi adim adim cozdur
```

### Demo 5: Kapsamli Gelistirme Akisi

```
1. CLAUDE.md + hooks + skills + MCP birlikte calisan tam bir akis goster:
   - CLAUDE.md proje baglamini saglar
   - Skill ile `/fix-issue 42` cagirilir
   - PostToolUse hook otomatik formatlar
   - Context7 MCP guncel dokumantasyon saglar
   - Claude sorunu cozer, test yazar, commit olusturur
```

---

## Ek Kaynaklar

### Resmi Dokumantasyon
- [Claude Code Skills Dokumantasyonu](https://code.claude.com/docs/en/skills)
- [Claude Code Hooks Referansi](https://code.claude.com/docs/en/hooks)
- [Claude Code MCP Dokumantasyonu](https://code.claude.com/docs/en/mcp)
- [Claude Code Bellek Yonetimi](https://code.claude.com/docs/en/memory)
- [Claude Code Ayarlari](https://code.claude.com/docs/en/settings)
- [Claude Code En Iyi Uygulamalar](https://code.claude.com/docs/en/best-practices)

### Topluluk Kaynaklari
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) (21.6k star)
- [Anthropics Skills Reposu](https://github.com/anthropics/skills) (71.6k star)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Agent Skills Standardi](https://agentskills.io)
- [SkillsMP Marketplace](https://skillsmp.com)

### Yararli Makaleler
- [Claude Code En Iyi Uygulamalar - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)
- [CLAUDE.md Yazim Rehberi - Builder.io](https://www.builder.io/blog/claude-md-guide)
- [Skills Deep Dive - Mikhail Shilkov](https://mikhail.io/2025/10/claude-code-skills/)
- [Hooks Pratik Rehber - DataCamp](https://www.datacamp.com/tutorial/claude-code-hooks)
