# serkanylmz.com

Yeni yazı eklemek için:

1. `src/blog/` içine `yazinin-adi.md` dosyası ekle:

   ```
   ---
   title: Yazının başlığı
   date: 2026-12-10
   summary: Blog listesinde görünecek bir-iki cümle.
   ---

   Metin burada, Markdown ile.
   ```

   Başlığa `draft: true` eklersen yazı sadece kendi bilgisayarında görünür, yayınlanmaz.

2. Önizleme: `npm install` (bir kere), sonra `npm run dev` → http://localhost:8765
3. Yayınlama: `git push` (GitHub Actions siteyi otomatik derleyip yayınlar).
