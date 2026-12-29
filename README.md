# Akademik Skills

[Araştırma v4.2.0 bağımsız paketini indir](https://github.com/erginerkut1881-dotcom/akademik-skills/raw/refs/heads/main/arastirma-skill.zip) · [Kurulum promptu](KURULUM-PROMPTU.md)

[Araştırma v3.2 ve SPSS v2.0 paketini indir](https://github.com/erginerkut1881-dotcom/akademik-skills/raw/refs/heads/main/akademik-skills.zip)

[Token Tasarrufu v1.0 paketini indir](https://github.com/erginerkut1881-dotcom/akademik-skills/raw/refs/heads/main/token-tasarruf-skill.zip)

Yalnız araştırma için ZIP içindeki `arastirma-skill` klasörünü alt klasörleriyle birlikte kurun. Eleştirel Düşünme eklentisi isteğe bağlıdır.

## İçerik

- **Token Tasarrufu** — Tekrarlanan okumaları ve gereksiz araç çıktılarını azaltır. Araştırma ve SPSS doğrulamalarını korur. Tek başına da kullanılabilir.

- **Araştırma** — Literatür taraması, yayın envanteri, kanıt tabloları, yanlılık değerlendirmesi ve yayın kimliği kontrolü, eleme sayımları ve Zotero için RIS çıktısı.
- **SPSS** — Yöntem seçimi, eksik veri ve ölçek kontrolleri, veri ve syntax sürüm takibi, APA 7 raporlama.

## Kurulum

1. İstediğiniz ZIP paketini indirip açın.
2. Önce mevcut sürümünüzü yedekleyin. İstediğiniz skill klasörünü alt dizinleriyle birlikte ~/.agents/skills/ veya projenizin .agents/skills/ klasörüne kopyalayın.
3. Yeni bir Codex sohbetinde `$token-tasarruf-skill`, `$arastirma-skill` veya `$spss-skill` ile deneyin.

4. Her görevde kullanmak için projenizin `AGENTS.md` dosyasına “Her görevde token-tasarruf-skill kurallarını uygula.” satırını ekleyin.

Araştırma ve SPSS paketinin içindeki README dosyasında Python 3 yardımcıları için örnekler bulunur. Canlı SPSS analizleri ayrıca IBM SPSS Statistics ve uyumlu bir bağlantı gerektirir. Kişisel verileri ve doldurulmuş çalışma dosyalarını bu depoya yüklemeyin.
