---
name: whisper
description: Ses veya video dosyasını OpenAI Whisper ile metne çevirir (transkripsiyon), istenirse İngilizceye çevirir ve SRT/VTT altyazı üretir. Kullanıcı /whisper yazdığında, "bu sesi yazıya dök", "transkript çıkar", "altyazı oluştur" dediğinde veya bir .mp3/.wav/.m4a/.mp4/.ogg dosyası verip içeriğini sorduğunda kullan.
---

# Whisper ile transkripsiyon

Argüman olarak dosya yolu (ve isteğe bağlı seçenekler) gelebilir: `/whisper kayit.m4a`, `/whisper video.mp4 --srt`, `/whisper ses.mp3 --cevir`.
Dosya verilmediyse kullanıcıdan dosyayı yüklemesini ya da yolunu yazmasını iste.

## 1. Kurulum (gerekirse)

```bash
python3 -c "import whisper" 2>/dev/null || pip install -q openai-whisper
which ffmpeg || (apt-get update -qq && apt-get install -y -qq ffmpeg)
```

İlk çalıştırmada model ağırlıkları `openaipublic.azureedge.net` adresinden indirilir.
Ağ bu adresi engellerse kullanıcıya söyle; bulut oturumunda ortam ayarlarından izin verilmesi gerekir.

## 2. Model seçimi

| Model  | Boyut  | Ne zaman |
|--------|--------|----------|
| base   | ~140MB | hızlı deneme, kısa kayıt |
| small  | ~460MB | **varsayılan**, Türkçe için iyi denge |
| medium | ~1.5GB | kalite önemliyse, zaman varsa |
| large-v3 | ~3GB | yalnızca kullanıcı isterse (CPU'da çok yavaş) |

CPU'da çalışıldığını varsay; uzun kayıtlarda (>30 dk) süreyi önceden belirt ve arka planda çalıştır.

## 3. Çalıştırma

```bash
# Dil biliniyorsa belirt (Türkçe: tr); bilinmiyorsa --language vermeden otomatik algılat
whisper "DOSYA" --model small --language tr --output_dir "ÇIKTI_KLASÖRÜ" --output_format all --fp16 False
```

- `--task translate`: kullanıcı İngilizce çeviri isterse (`--cevir`).
- `--output_format srt` / `vtt` / `txt`: yalnızca istenen biçim gerekiyorsa.
- Çıktıyı kullanıcının açabileceği çalışma dizinine yaz, geçici dosyaları scratchpad'e.

## 4. Sonuç

- Kısa transkripti doğrudan mesajda göster; uzunsa özetini ver ve `.txt`/`.srt` dosyalarını SendUserFile ile gönder.
- Algılanan dili, kullanılan modeli ve emin olunmayan (gürültülü, anlaşılmayan) bölümleri belirt.
- Kullanıcı isterse özet, madde madde notlar veya toplantı tutanağı çıkar.
