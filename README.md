# FinalProject

# 🚀 PROJE GELİŞTİRME REHBERİ: GİT ve EKİP İŞBİRLİĞİ

Bu rehber, projenin kodlarının karışmaması ve birbirimizin ilerlemesini güvenli bir şekilde takip edebilmemiz için gereken temel adımları ve komutları içerir.

## 1. KURULUM VE ORTAM HAZIRLIĞI

Bu adımlar, projenin en başta doğru bir şekilde başlatılması için gereklidir.

| Aşama | Açıklama | Komut |
| :--- | :--- | :--- |
| **1. Klonlama** | Projenin kodunu GitHub'dan yerel bilgisayara indirir. | `git clone [Depo Adresi]` |
| **2. Sanal Ortam** | Projenin kütüphanelerini izole eden çalışma alanı (`.venv`) oluşturulur. | `python -m venv .venv` |
| **3. Ortamı Aktifleştirme** | Sanal ortama geçiş yapılır. (Çalışmaya başlamadan önce her zaman yapılmalıdır!) | `source .venv/bin/activate` (Mac/Linux) |
| **4. Kütüphane Yükleme** | Proje için gereken tüm araçları (Pandas, Scikit-learn, Requests, vb.) kurar. | `pip install -r requirements.txt` |

---

## 2. GELİŞTİRME AKIŞI: GÜVENLİ ÇALIŞMA YÖNTEMİ (BRANCHING)

Ana dal (`main`) stabil kalmalıdır. Herkes kendi görevini, ana koddan ayrılmış bir dalda (`branch`) yapar.

### Adım A: Başlangıç ve Dal Oluşturma

1.  **Güncellemeyi Çek:** Projeye başlamadan önce veya gün içinde `main` daldaki son güncellemeleri çekin.
    ```bash
    git pull origin main
    ```
2.  **Kendi Dalını Oluştur:** Göreve başlamadan önce kendi dalınızı yaratın ve ona geçin.

| Kullanıcı | Görev Odaklı Dal | Örnek Komut |
| :--- | :--- | :--- |
| **Siz** | Veri Temizleme & ML Modeli | `git checkout -b feature/veri-analizi` |
| **Sevvlay** | Backend & Chatbot | `git checkout -b feature/mini-soar` |

### Adım B: İlerleme Kaydetme ve Paylaşım (Push Mantığı)

Kendi dalınızda (örneğin `feature/veri-analizi`) bir ilerleme kaydettiğinizde:

| Komut | Anlamı |
| :--- | :--- |
| `git add .` | Yaptığınız tüm değişiklikleri (yeni kod, düzenlemeler) kaydetmeye hazırlar. |
| `git commit -m "Net Açıklamanız"` | Değişiklikleri yerel olarak onaylar. **Mutlaka ne yaptığınızı açıklayın!** |
| `git push origin [Dal Adınız]` | **Kodunuzu GitHub'a yükler.** Sevvlay bu kodu artık görebilir. |

---

## 3. KODLARI BİRLEŞTİRME (MERGE)

İşiniz bittiğinde, kodunuzu projenin ana versiyonuna eklemek için bu adımlar izlenir.

1.  **Pull Request (PR) Açma:** Kendi dalınızdaki işi bitirdikten sonra GitHub sitesine gidin ve bir Pull Request açın.
2.  **İnceleme ve Onay:** Sevvlay (veya siz), PR'ı inceler ve hata yoksa onaylar.
3.  **Birleştirme (Merge):** Onaylandıktan sonra kod `main` dala eklenir.

**NOT:** Birleştirme işleminden sonra, daima `git checkout main` ile ana dala geçin ve `git pull origin main` ile en güncel kodu indirin.
