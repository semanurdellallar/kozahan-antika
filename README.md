# kozahan-antika
C:\Projeler

<<<<<<< HEAD
# kozahan-antika

Dizin: `C:\Projeler\kozahan-antika`
Yayın Adresi: `https://semanurdellallar.github.io/kozahan-antika/`

## Erişilebilirlik Raporu (Lighthouse)

- **Tarama Yöntemi:** Chrome DevTools (`F12` → `Lighthouse`)
- **Erişilebilirlik Puanı:** 87 / 100
- **Diğer Puanlar:** Performance: 99, Best Practices: 92, SEO: 91

### Düzeltilen 3 Şey
1. Form ve buton elemanlarına (`#dil-sec`, arama kutusu, teklif tutarı ve `+` / `−` butonları) `aria-label` etiketleri eklendi.
2. Metin ve altın tonlarda kontrast iyileştirildi, taban yazı boyutu `16px` yapıldı.
3. `<style>` başındaki hatalı `-` seçicisi `*` olarak düzeltildi ve `:focus-visible` odak çerçevesi eklendi.

# kozahan-antika

Dizin: `C:\Projeler\kozahan-antika`
Yayın Adresi: `https://semanurdellallar.github.io/kozahan-antika/`

## Erişilebilirlik Raporu (Lighthouse)

- **Tarama Yöntemi:** Chrome DevTools (`F12` → `Lighthouse`)
- **Erişilebilirlik Puanı:** 87 / 100
- **Diğer Puanlar:** Performance: 99, Best Practices: 92, SEO: 91

### Düzeltilen 3 Şey
1. Form ve buton elemanlarına (`#dil-sec`, arama kutusu, teklif tutarı ve `+` / `−` butonları) `aria-label` etiketleri eklendi.
2. Metin ve altın tonlarda kontrast iyileştirildi, taban yazı boyutu `16px` yapıldı.
3. `<style>` başındaki hatalı `-` seçicisi `*` olarak düzeltildi ve `:focus-visible` odak çerçevesi eklendi.
=======
lighthouse testleri 1:
mobil erişilebilirlik: 87
masaüstü erişilebilirlik: 87
>>>>>>> dcda3fc4c6713e19e214b178ed908a1701334a78

## İletişim Formu Denetim Raporu

| Bulunan Hata | Etki | Yapılan Düzeltme |
| :--- | :--- | :--- |
| `textarea` için eksik `for`/`id` bağı | Ekran okuyucu alanı etiketsiz okur | `for="mesaj"` ve `id="mesaj"` eşleştirildi |
| `outline: none` odak kaybı | Klavye gezinmesinde aktif alan görünmez | `:focus-visible` ile `3px` `--vurgu` çerçeve eklendi |
| Açık zemin üzerinde düşük kontrastlı buton | Okunabilirlik düşer | `--ana` zemin ve `--zemin` metin kontrastı ile güncellendi |

## Figma Ana Sayfa Tasarımı

- **Figma Bağlantısı:** [Kozahan Antika - Ana Sayfa Tasarımı](https://www.figma.com/proto/TJTfbLFQvLqH2QCHpwh1c5/kozahan-antika?node-id=1-5&p=f&t=wHdSV57eUiowdlUK-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1)

| Figma Tasarımı | Canlı HTML/CSS Sayfası |
| :---: | :---: |
| ![Figma Kartlar Tasarımı](screenshots/figma-kartlar.png) | ![Kodlanmış Kartlar Bölümü](screenshots/kod-kartlar.png) |
