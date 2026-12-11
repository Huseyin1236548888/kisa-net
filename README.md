# kisa-net

Claude'un kısa, net ve Türkçe cevap vermesini sağlar. Daha kısa cevap = daha az çıktı tokeni.

Ücretsiz, MIT lisanslı. Hesap, API anahtarı ya da kurulum betiği yok.

## Claude Code

```
claude plugin marketplace add Huseyin1236548888/kisa-net
claude plugin install kisa-net@kisa-net-pazari
```

Eklenti açıkken stil otomatik uygulanır (`force-for-plugin`). Yeni oturumda ya da `/clear` sonrası devreye girer. Kapatmak için: `claude plugin disable kisa-net`.

Eklenti olmadan: `output-styles/kisa-net.md` dosyasını `~/.claude/output-styles/` içine kopyala ve `/config` → Output style'dan seç (dosyadaki `force-for-plugin` satırını silebilirsin).

## Claude uygulaması (web/masaüstü/mobil)

Ayarlar'daki kişisel tercihler alanına şunu yapıştır:

> Türkçe, kısa ve net cevap ver. Önce cevabı söyle; giriş, tekrar ve özet yazma. Varsayılan 1-3 cümle; ayrıntıyı ben isterim. Hataları ve riskleri yine belirt.

## Not

Bu stil Claude'un yazdığı cevabı kısaltır. Uzun dosyalar, büyük çıktılar ve çok araç kullanımı da token harcar; bunları azaltmak için isteklerini dar tut ve gereksiz dosya eklemekten kaçın.

## Lisans

MIT
