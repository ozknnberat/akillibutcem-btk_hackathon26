# 💸 Akıllı Bütçem

> **Bu proje Berat Özkan tarafından geliştirilmiştir. Detaylar için [beratozkan.tech](https://beratozkan.tech) adresini ziyaret edebilirsiniz.**
Akıllı Bütçem, **BTK Hackathon 26** için özel olarak geliştirilmiş; kullanıcıların gelir-gider takibini kolaylaştıran ve yapay zeka desteğiyle kişiselleştirilmiş finansal tavsiyeler sunan modern bir bütçe yönetim uygulamasıdır.

## 🌐 Canlı Demo (Live)

Uygulamayı canlı olarak test edebilirsiniz:
- 🔗 **Vercel:** [https://akillibutcem-btk-hackathon26.vercel.app/](https://akillibutcem-btk-hackathon26.vercel.app/)

## 🚀 Özellikler

*   **📊 Detaylı Finansal Analiz:** Gelir ve giderlerinizi kategorize ederek etkileşimli grafiklerle aylık bütçenizi kolayca takip edin.
*   **🤖 Yapay Zeka Finans Danışmanı:** Google Gemini AI entegrasyonu sayesinde harcama alışkanlıklarınıza göre kişiselleştirilmiş tasarruf tavsiyeleri alın.
*   **☁️ Bulut Tabanlı ve Güvenli:** Supabase altyapısı ile verileriniz güvenle saklanır, dilediğiniz zaman dilediğiniz cihazdan erişebilirsiniz.
*   **🎨 Modern ve Responsive Arayüz:** Kullanıcı deneyimi odaklı, şık, hızlı ve tamamen mobil uyumlu (responsive) tasarım.
*   **🌙 Gelişmiş Tema Seçenekleri:** Göz yormayan Dark/Light mod seçenekleriyle konforlu bir kullanım.

## 🛠️ Kullanılan Teknolojiler

*   **Frontend:** React (Vite), TypeScript, Tailwind CSS, Radix UI
*   **Backend & Veritabanı:** Supabase (PostgreSQL, Auth)
*   **Yapay Zeka:** Google Generative AI (Gemini API)
*   **Durum Yönetimi (State):** Zustand / Custom React Hooks
*   **Geliştirme Ortamı & Asistan:** Google DeepMind tarafından geliştirilen **Antigravity** yapay zeka asistanı destekli IDE ile **Vibe Coding** metodolojisi kullanılarak geliştirilmiştir.

## 💻 Kurulum ve Çalıştırma

Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

1. **Projeyi Klonlayın:**
   ```bash
   git clone https://github.com/ozknnberat/akillibutcem-btk_hackathon26.git
   cd akillibutcem-btk_hackathon26
   ```

2. **Bağımlılıkları Yükleyin:**
   ```bash
   npm install
   ```

3. **Çevre Değişkenlerini Ayarlayın:**
   Projede hazır bir API anahtarı yoktur, herkes kendi anahtarını kullanır. Proje kök dizininde bir `.env` dosyası oluşturun ve aşağıdaki değişkenleri kendi bilgilerinizle doldurun:
   ```env
   VITE_SUPABASE_URL=Supabase URL'niz
   VITE_SUPABASE_ANON_KEY=API KEY'ınız
   VITE_GEMINI_API_KEY=API KEY'ınız
   ```
   - **Gemini anahtarı:** [Google AI Studio](https://aistudio.google.com/apikey) üzerinden kendi anahtarınızı oluşturup `VITE_GEMINI_API_KEY` satırına yazın.
   - `.env` dosyasını GitHub'a yüklemeyin (`.gitignore` içinde zaten hariç tutulur).
   - Anahtar yalnızca `npm run dev` ile yerelde çalışırken kullanılır, derlenen siteye eklenmez. Bu nedenle canlı demoda yapay zeka danışmanı kapalıdır; anahtarınızı yazmadığınızda da uygulamanın geri kalanı çalışır.

4. **Geliştirme Sunucusunu Başlatın:**
   ```bash
   npm run dev
   ```

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır. Daha fazla bilgi için `LICENSE` dosyasına göz atabilirsiniz.

---

*Bu proje BTK Hackathon 26 kapsamında geliştirilmiştir.*
