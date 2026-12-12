# Denetçi ajanı

Claude Code için bağımsız son kapı ajanı: bir iş "bitti" denmeden önce çağrılır. Kullanıcının
kendi cümlelerini numaralı maddelere böler, her maddeyi gerçek çıktıda (dosya, canlı sayfa,
görsel, derleme) kendi araçlarıyla doğrular ve sonucu **GEÇTİ**, **EKSİK** ya da
**DOĞRULANAMADI** diye verir. Tek bir eksik maddede bile GEÇTİ vermez.

Neden var: işi yapan kendi eksiğini göremez. "Kodu yazdım" ile "çalışıyor" arasındaki farkı,
dosyada duran ama tarayıcıya hiç ulaşmayan CSS kuralını, bir kitaptaki bağlantıların yanlış
sayfaya gitmesini bağımsız bir göz yakalar.

## Kurulum

Claude Code'da:

```
/plugin marketplace add denizpan/denetci-ajani
/plugin install denetci-ajani@denetci-ajani
```

## Kullanım

İş bitince Claude'a şunu söyle: "Denetçiye ver, benim cümlem şuydu: ...". Cümleleri
özetlemeden, olduğu gibi ver. EKSİK derse iş düzeltilir ve yeniden denetlenir.

Denetçi hiçbir şeyi düzeltmez, yalnız raporlar. Raporun son satırı genel karardır:
`KARAR: GEÇTİ`, `KARAR: EKSİK` ya da `KARAR: DOĞRULANAMADI`.

Denetçinin her işte kendiliğinden çağrılması için projenin `CLAUDE.md` dosyasına şunu ekle:

```
Bir işi "bitti" diye sunmadan önce denetci ajanını çağır ve ona kullanıcının kendi
cümlelerini özetlemeden ver. Yalnız GEÇTİ derse sun; EKSİK derse düzelt ve yeniden denetlet.
```

## Kendi işine uyarla

Denetçi hiçbir sektöre bağlı değildir. Neyi denetleyeceğini senin cümlelerinden, projenin
kurallarını ise projenin kökündeki `CLAUDE.md` dosyasından öğrenir. Kendi işinin kurallarını o
dosyaya yaz; aşağıdaki bloğu kopyalayıp doldurabilirsin:

```markdown
## Bu projenin denetim kuralları

- Çıktı nerede doğrulanır: <canlı adres, derleme klasörü ya da dosya yolu>
- Yayın öncesi kontroller: <ör. derleme hatasız bitti; sayfa sayısı değişmedi; iki dile de bakıldı>
- Yasaklar: <ör. şu kelimeler kullanılmaz; fiyat yazılmaz>
- Biçim kararları: <ör. tarih biçimi, para birimi, başlıkların yazımı>
- Kanıt: <ör. ekran görüntüsü, komut çıktısı, sayım>
```

Kurallar işe göre değişir. Bir web sitesinde "her sayfa iki dilde açılıyor", bir kitap dosyasında
"bölüm sayısı içindekilerle aynı", bir ürün listesinde "fiyat ve stok kaynakla aynı" gibi
kontroller yazılır. Denetçi, isteği karşılayan ama bu kurallardan birini çiğneyen işi ayrı bir
satırda bildirir.

## Kardeş repolar

- [turkce-dil-uzmanlari](https://github.com/denizpan/turkce-dil-uzmanlari): Türkçe ve İngilizce dil uzmanları, canlı TDK aracı
- [translation-bible](https://github.com/denizpan/translation-bible): profesyonel çeviri ve doğal yazım standartları (İngilizce)
- [kling-ai-skill](https://github.com/denizpan/kling-ai-skill): Kling AI video rehberi
- [elevenlabs-skill](https://github.com/denizpan/elevenlabs-skill): ElevenLabs rehberi
- [chatgpt-claude-bridge](https://github.com/denizpan/chatgpt-claude-bridge): Claude Code ile Codex'in birbirine mesaj bıraktığı yerel posta kutusu (İngilizce ve Türkçe)
- [voiceover-quality-gate](https://github.com/denizpan/voiceover-quality-gate): metinden üretilen seslendirme için yayın öncesi denetim (İngilizce)
- [public-release-audit](https://github.com/denizpan/public-release-audit): özel bir skill, ajan, eklenti ya da depo herkese açılmadan önce yapılan denetim (İngilizce)
- [picture-book-kit](https://github.com/denizpan/picture-book-kit): resimli çocuk kitabı metni yazan ve sayfa görsellerinden sabit düzenli (fixed-layout) EPUB 3 oluşturan iki skill (İngilizce)
- [kids-content-review-board](https://github.com/denizpan/kids-content-review-board): çocuk içeriğini çocuk, ebeveyn ve gelişim gözüyle okuyan yapay zekâ ajanları; sayfa ve uygulamalar için güvenlik ve gizlilik denetimi (İngilizce)

## Lisans

MIT. Ayrıntı `LICENSE` dosyasında.

---

An independent auditor agent for Claude Code (in Turkish), called before any work is reported as
done. It turns the user's own words into a checklist and verifies each item against the actual
output: files, live pages, images, builds. It reports but never fixes. Its verdict is GEÇTİ
(passed), EKSİK (incomplete) or DOĞRULANAMADI (could not be verified). Put your own project rules
in `CLAUDE.md`.
