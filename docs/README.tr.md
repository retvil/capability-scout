# 🧭 capability-scout

[![Release](https://img.shields.io/github/v/release/retvil/capability-scout?sort=date)](https://github.com/retvil/capability-scout/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-capability--scout-blue)](../skills/capability-scout/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Bir görev için doğru skill'leri, MCP sunucularını ve eklentileri bulan, denetleyen ve kuran agent skill'i - yerel envanter tekilleştirme, her adayın güvenlik okuması ve provenance kaydı ile.**

**[🇬🇧 English](../README.md)** | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Ne ne yapar

- 🔍 **Capability extraction:** Görevi 3-6 capability ifadesine ("need to <verb> <object>") böler, anahtar kelimelere değil - böylece arama, agent'ın *söylemesi* gerekeni değil *yapması* gerekeni eşleştirir.
- 📦 **Yerel envanter ve tekilleştirme:** Önce proje + kullanıcı skill köklerini, donatılmış MCP araçlarını ve eklentileri tarar. Yerel olarak zaten karşılanmış bir capability hiçbir zaman arama maliyeti üretmez.
- 🧩 **Üç araç sınıfı, tek router:** Skill'ler (bilgi/prosedür), MCP sunucuları (veri/sistem erişimi), eklentiler (harness davranışı) - her boşluk doğru kanala yönlendirilir.
- 🛡️ **Güvenlik okuması:** Her adayın talimat dosyaları baştan sona okunur ve paketlenmiş script'ler incelenir - bir skill çalıştırılabilir bir prompt-talimat dosyasıdır, yani saldırı yüzeyi.
- ⚙️ **Yapılandırılabilir kurulum modları:** `config.json` üzerinden `auto` / `propose` / `manual`, proje bazlı geçersiz kılma ile. Doğal dille değiştir; agent düzenler ve JSON ile doğrular.
- 📝 **Provenance lock file:** Her kurulum; kaynak, ref (commit sha/tag), lisans, tarih ve karşıladığı capability ile kaydedilir - makine-okunur, diff-dostu, sonraki çalıştırmada yeniden kullanılabilir.
- 📈 **Öğrenme:** `propose` modunda art arda beş kabul edilen öneri, `auto`'ya geçiş için tek satırlık bir öneri tetikler.

## 🚀 Nasıl Kullanılır

Skill'i kur, sonra agent'ına sor:

```
"Find skills/tools/plugins for building a RAG pipeline"
"What capabilities do I need for this task? <task description>"
"Do I already have a skill for Telegram bots?"
"Scout tooling coverage for this project"
```

Agent şunları yapar:
1. Görevden capability'leri çıkarır.
2. Yerel skill'leri, MCP araçlarını ve eklentileri envantere alır.
3. Eşleştirir - karşılanmış capability'ler bitti, sıfır arama.
4. Yalnızca boşluklar için registry'leri arar (bütçeli).
5. Denetler: lisans, aktivite, runtime, güvenlik okuması.
6. `install_mode`'a göre karar verir (`propose`'ta HARD STOP).
7. Her şeyi lock file + rapora kaydeder.

## 🗺️ Çalışma Akışı

| Adım | İsim | Ne olur |
|---|---|---|
| 0 | Yapılandırma | `config.json` yüklenir, proje geçersiz kılması birleştirilir |
| 1 | Çıkarma | görev -> 3-6 capability ifadesi |
| 2 | Envanter | proje/kullanıcı skill kökleri + MCP araçları + eklentiler |
| 3 | Eşleştirme | capability -> kurulu araç (en ucuz yol kazanır) |
| 4 | Arama | yalnızca boşluklar; skills.sh, GitHub, MCP registry'leri, marketplace'ler |
| 5 | Denetim | lisans / aktivite / runtime / güvenlik okuması |
| 6 | Karar | use \| install (mod) \| write-custom \| nothing-fit |
| 7 | Kayıt | lock file'a ekleme + boşluk raporu |

## ⚙️ Konfigürasyon

`skills/capability-scout/config.json` skill ile birlikte gelir:

```json
{
  "install_mode": "propose",
  "max_searches_per_capability": 2,
  "license_allowlist": ["MIT", "Apache-2.0", "BSD-3-Clause", "BSD-2-Clause"],
  "activity_months": 12,
  "security_read": "full",
  "lock_file": ".agents/skills.lock.json"
}
```

| Anahtar | Varsayılan | Anlam |
|---|---|---|
| `install_mode` | `propose` | `auto` = yeşil denetimden sonra kurulum; `propose` = raporla, sonra bekle; `manual` = yalnızca rapor |
| `max_searches_per_capability` | `2` | boşluk başına arama bütçesi |
| `license_allowlist` | MIT/Apache/BSD | Kapı 1'i geçen SPDX kimlikleri |
| `activity_months` | `12` | son commit'in azami yaşı |
| `security_read` | `full` | `full` = satır düzeyinde script incelemesi; `quick` = SKILL.md + liste |
| `lock_file` | `.agents/skills.lock.json` | provenance kayıt yolu |

**Değer değiştirme:** dille söyle ("scout'u auto'ya geçir") - agent JSON'u düzenler, parser ile doğrular ve onaylar. **Proje bazlı geçersiz kılma:** `<project>/.agents/scout.config.json` (kısmi anahtarlar OK; proje > skill > yerleşik varsayılanlar).

## 🛡️ Denetim Kriterleri

Agent adayları şu durumlarda **reddeder**:

- 🚫 Herhangi bir yerde LICENSE dosyası yok
- 🚫 Allowlist dışındaki lisans (GPL/AGPL/özel dahil)
- 🚫 Arşivlenmiş repo
- 🚫 Runtime uyuşmazlığı (yanlış stack, global kurulum ima edenler)
- 🚫 Güvenlik kırmızı bayrakları: `curl | sh`, içine gömülü sırlar, exfiltration URL'leri, güvenlik kuralı geçersiz kılma, skill dizini dışında silen script'ler
- 🚫 Bayat + paketlenmiş script'ler

Agent **inceler**:

- ✅ SKILL.md / manifest baştan sona (güvenlik okuması)
- ✅ Her paketlenmiş script, dosya dosya
- ✅ LICENSE dosyası (README badge'leri değil)
- ✅ Son commit + sürüm cadencesı
- ✅ MCP'ye özgü: transport (yerel vs uzak), sırlar yüzeyi, araç sayısı şişmesi

Tam kontrol listesi: `skills/capability-scout/references/vetting.md`.

## 📤 Çıktı Formatı

Boşluk raporu (her zaman):

| # | Capability | Sınıf | Karar | Kaynak | Lisans | Notlar |
|---|---|---|---|---|---|---|
| 1 | need JWT auth patterns | skill | covered | local: python-pro | - | envanterde eşleşti |
| 2 | need Redis guidance | skill | install | github.com/owner/repo | MIT | denetim yeşil; propose -> onaylandı |
| 3 | need DB access tool | mcp | write-custom | - | - | hiçbir denetlenmiş sunucu uymadı |

Ayrıca lock file'a eklenen bir kurulum kaydı: ad, sınıf, kaynak, ref (commit sha/tag), lisans, tarih, amaç.

## ❓ Sıkça Sorulan Sorular

**S: [find-skills](https://github.com/vercel-labs/skills) / [find-github-oss](https://github.com/retvil/find-github-oss)'den farkı ne?**
C: Bunlar *adayları* bulur. Capability Scout etraflarına katmanlar ekler: capability çıkarımı, yerel envanter tekilleştirme, MCP/eklenti yönlendirme, güvenlik okuması, kurulum modları ve provenance. Aramayı aynı registry'lara devreder.

**S: Onay adımını kapatabilir miyim?**
C: Evet - `config.json` içinde `install_mode: "auto"`. Denetim yine çalışır; yalnızca onay kapısı değişir. `manual` kurulumu tamamen kapatır.

**S: Skill çevrimdışı çalışır mı?**
C: Hayır. Envanter ve eşleştirme çevrimdışı; arama GitHub, skills.sh ve MCP registry'leri gerektirir.

**S: Registry'leri ve katalogları özelleştirebilir miyim?**
C: Evet. `skills/capability-scout/references/sources.md` (kanallar) ve `config.json`'ı (bütçe, lisans politikası) düzenle.

**S: Hiçbiri uymazsa ne olur?**
C: Karar `write-custom`: agent özel bir skill/eklenti kapsamı önerir; boşluk göreve özgüyse `nothing-fit`.

## 📥 Yükleme

Projenizde yerel (önerilen):

```bash
npx skills add retvil/capability-scout --skill capability-scout
```

Veya `skills/capability-scout/` klasörünü projenin skill köküne kopyala (`.agents/skills/`, `.claude/skills/` veya `.opencode/skills/`).

**Eşlikçi skill'ler:** capability-scout kendi kendine yeter - adım 4 registry'leri doğrudan arar, hiçbir eşlikçi gerekmez. Discovery'siz tekil repo denetimi için [find-github-oss](https://github.com/retvil/find-github-oss)'ü yanında tut; [find-skills](https://github.com/vercel-labs/skills) yerleşik arama adımıyla ikame edilir.

## 🤝 Katkıda Bulunma

- Hata / özellik isteklerini [GitHub Issues](https://github.com/retvil/capability-scout/issues) üzerinden bildir
- Çevirileri `docs/README.<lang>.md` ve `docs/CHANGELOG.<lang>.md` dosyalarına katkıla
- Yeni registry kanalları veya denetim kapıları öner

## 👤 Yazar & Destek

**Alex "Nod33Eset" Myasoedov** — [GitHub](https://github.com/retvil) — [sdinc.dev](https://sdinc.dev)

**Kripto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Lisans

MIT
