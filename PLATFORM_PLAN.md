# Spor Bahis Platformu Gereksinim ve Mimari Taslak

## 1) Gereksinim ve Kapsam
- **Hedef pazarlar**: Avrupa Birliği, Birleşik Krallık, Türkiye için lisans ve uyum maddeleri toplanacak; yerel veri saklama, vergi ve reklam kısıtları dokümante edilecek.
- **Yaş doğrulama**: KYC sağlayıcı entegrasyonu, belge/doğrulama API'leri (örn. Passbase, Onfido). Yaş < 18 ise hesap açma bloke.
- **Sorumlu oyun politikaları**: Zorunlu limit ekranları, self-exclusion, gerçekçilik hatırlatıcıları ve zorunlu cool-off süreleri.

## 2) Mimari ve Teknoloji Seçimi
- **Frontend**: Next.js (React 18) + TypeScript, SSR/ISR destekli; UI bileşen kütüphanesi: Tailwind veya Chakra.
- **Backend**: NestJS (TypeScript) tercih; domain modülleri (Auth, Users, Markets, Bets, Wallet, Admin).
- **Veritabanı**: PostgreSQL (ana); kritik işlemler için transaction + row-level locking; read-replica desteği.
- **Cache**: Redis (session store, rate-limit counter, odds snapshot, queue broker olarak Redis Streams veya ek olarak Kafka).
- **Gerçek zamanlı**: WebSocket veya Socket.IO gateway; market/kupon güncellemeleri için publish-subscribe.
- **CI/CD**: GitHub Actions → Docker build → image registry; staging/prod için Helm chart; Kubernetes (GKE/EKS/AKS) üzerinde deployment; arada ArgoCD ile GitOps opsiyonu.
- **Observability**: Sentry + Elastic APM/OpenTelemetry; merkezi log (ELK/Opensearch), metrics (Prometheus + Grafana), tracing.

## 3) Kimlik Doğrulama ve Yetkilendirme
- **Login**: JWT (erişim + refresh) veya signed cookie session; production'da httpOnly/SameSite/secure cookie öncelikli.
- **2FA**: TOTP (RFC 6238) + yedek kodlar; riskli girişlerde zorunlu.
- **Rol yönetimi**: RBAC (admin, trader, customer-support, end-user) + izin matrisi; NestJS Guards + CASL/AccessControl.
- **Cihaz parmak izi**: Opsiyonel risk skoru için; anomali takibi.

## 4) Oyun/Market Yönetimi
- **Lig/maç veri sağlayıcıları**: Sportradar, BetGenius vb. webhook/polling adaptörleri; idempotent event tüketimi, provider mapping tablosu.
- **Oran yönetimi**: Trader panelinden manuel oran/limit güncelleme; otomatik marj ve hareketli odds ayarları; sürümleme ve rollback.
- **Limit & risk kuralları**: Kullanıcı/lig/market bazlı stake limitleri; maksimum kazanç; sıcak maçlar için dinamik limit; sorumlu oyun limitleri ile birleşik kontrol.
- **Kupon/pari**: Single, kombine (parlay), sistem; ön-oto onay; nakit-out/early cashout; kupon yaşam döngüsü state machine (pending → accepted → settled → paid/void).

## 5) Ödeme ve Cüzdan
- **PSP entegrasyonları**: Kart (3D Secure), e-cüzdan, hızlı EFT; sağlayıcı soyutlama katmanı + webhooks için imza doğrulama.
- **Para yatırma/çekme**: Çok adımlı akış; çekim için KYC zorunlu + manuel inceleme kuyruğu; bekleyen işlemler için SLA ve otomatik zaman aşımı.
- **İşlem günlükleri**: Çifte kayıt (ledger) modeli; her hareket için audit log ve idempotency key.
- **Sahtekarlık tespiti**: Velocity check, cihaz/parmak izi, IP risk skoru, çalıntı kart kuralları, şüpheli pattern alarmı.

## 6) Sorumlu Oyun ve Uyum
- **Limitler**: Günlük/haftalık/aylık yatırım ve kayıp limitleri; zorunlu onay ve cooling-off.
- **Self-exclusion**: Belirli süre veya kalıcı; global ban listesi ile eşleştirme; frontend'de kalıcı banner.
- **AML/KYC**: PEPS/SDN liste taraması, kaynağı belirsiz para giriş uyarısı; büyük kazançlarda belge isteme; SAR/STR rapor şablonları.
- **Loglama & raporlama**: Denetim logları (kim ne yaptı); regülatör raporları için zamanlanmış job; veri tutma politikaları.

## 7) Güvenlik ve İzleme
- **İletişim güvenliği**: SSL/TLS zorunlu; HSTS; güvenli cookie; CSP/HPKP/Expect-CT ayarları.
- **Koruma**: Rate limiting (IP + kullanıcı), WAF (örn. Cloudflare), captcha; güvenli kod taramaları (SAST/DAST).
- **Denetim logları**: Tüm kritik aksiyonlar için değişmez log (append-only); admin eylemleri için ek imzalama.
- **Yük dengeleme ve ölçekleme**: Kubernetes HPA; Redis + DB bağlantı havuzu; websocket için sticky session veya stateless token + pub/sub.

## 8) Test ve Kalite
- **Test türleri**: Birim (Jest), entegrasyon (testcontainers + PostgreSQL/Redis), e2e (Playwright/Cypress), kontrat testleri (PACT).
- **Performans**: k6/Locust yük testleri; critical path (kupon oluşturma, oran güncelleme, ödeme) için SLO'lar.
- **Dağıtım stratejisi**: Canary + blue/green; feature flag yönetimi (LaunchDarkly veya open-source alternatifleri).

## 9) Operasyon ve Destek
- **Admin paneli**: Market/kupon yönetimi, kullanıcı arama/ban, limit ayarları, oran sürümlemeleri; audit trail.
- **Destek araçları**: Müşteri destek rolü için okuma-yazma yetki sınırları; canned responses; sohbet transkriptleri.
- **Uyarı & bildirim**: Prometheus alert rules; önemli olaylar için Slack/Email/Webhook; kullanıcı bildirimleri için push/SMS/e-posta.

## 10) Yol Haritası (özet)
1. Uyum analizi & veri sağlayıcı seçimi
2. Kimlik & cüzdan çekirdekleri
3. Market/kupon domaini + trader/admin paneli
4. Ödeme entegrasyonları ve fraud kuralları
5. Observability, performans testleri, go-live checklist
