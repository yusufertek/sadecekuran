# SADECE KURAN

Kur'an meali ve kelime analizi sunan **Sadece Kur'an** projesinin sadeleştirilmiş arşiv ve veri deposudur.

> [!IMPORTANT]
> **Proje Taşındı:** Sadece Kur'an projesi artık aktif olarak **Cloudflare Workers** ve **Cloudflare R2** altyapısı üzerinde geliştirilmekte ve barındırılmaktadır.
>
> Güncel siteye buradan ulaşabilirsiniz: **[sadecekuran.com.tr](https://sadecekuran.com.tr)**

---

## Bu Depo Hakkında

Bu depo, projenin temel Kur'an ve meal veri setlerini düzenli bir arşiv olarak barındırır. Proje büyüyüp **Cloudflare Workers** mimarisine taşındığı için aktif geliştirmeler artık bu depo üzerinden yürütülmemektedir.

## Depo İçeriği

- `index.html` — `sadecekuran.com.tr` adresine yönlendiren karşılama sayfası
- `data/surahs.json` — Sure ve ayet veri seti
- `data/translations.json` — Karşılaştırmalı meal veri seti
- `data/authors.json` — Meal yazarları veri seti

## Yol Haritası / Yapılacaklar

- [ ] **`api.sadecekuran.com.tr` Public API:** Cloudflare Workers üzerinde herkese açık Kur'an ve meal API'si yayınlanması
- [ ] **Veri Depolama:** `data/surahs.json` ve `data/translations.json` veri setlerinin Cloudflare R2 / D1 üzerinden hızlı servis edilmesi
- [ ] **Temel Endpoint'ler:** Sure, ayet, karşılaştırmalı meal, yazar listesi ve arama (`/surahs`, `/surahs/:id`, `/meals`, `/authors`, `/search`) uç noktalarının hazırlanması
- [ ] **MCP (Model Context Protocol) Desteği:** Yapay zeka asistanlarının ve ajanların Kur'an ayetleri, karşılaştırmalı mealler ve kelime analizlerine doğrudan erişebilmesi için remote MCP sunucusunun yayınlanması
- [ ] **Güvenlik ve Performans:** CORS, önbellekleme (Cache-Control) ve rate limiting yapılandırması
- [ ] **API Dokümantasyonu:** Geliştiriciler için örnek istek ve yanıtların eklenmesi

---

**Canlı Site:** [https://sadecekuran.com.tr](https://sadecekuran.com.tr)
