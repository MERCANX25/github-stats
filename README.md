# GitHub Stats Paneli

GitHub profilimin verilerini **GitHub REST API**'den canlı olarak çekip görselleştiren, tek dosyalık bir dashboard.

🔗 **Canlı demo:** https://mercanx25.github.io/github-stats/

## Özellikler

- 👤 **Profil kartı:** avatar, isim, bio, repo, takipçi ve takip sayıları
- 🍩 **Dil dağılımı:** repolarımda kullandığım dillerin Chart.js ile çizilmiş doughnut chart'ı (fork'lar hariç)
- ⭐ **En popüler repolar:** yıldız sayısına göre ilk 5 repo; yıldızlar eşitse en son güncellenen önde
- ⚡ **Cache:** veri 1 saat boyunca `localStorage`'da tutulur, böylece GitHub'ın istek limitine takılmaz
- 🛟 **Hata yönetimi:** istek limiti dolduğunda, internet olmadığında ya da kullanıcı bulunamadığında anlaşılır mesajlar gösterir; limit doluysa son kaydedilen veriyi göstermeye devam eder
- 📱 **Responsive:** masaüstünde, tablette ve telefonda düzgün görünür

## Kullanılan teknolojiler

- HTML5, CSS3 (Grid, Flexbox, CSS değişkenleri)
- Vanilla JavaScript (`fetch`, `async/await`, `Promise.all`, `localStorage`)
- [Chart.js](https://www.chartjs.org/) (CDN üzerinden)
- [GitHub REST API](https://docs.github.com/en/rest)

## Yerelde çalıştırma

1. Repoyu klonla: `git clone https://github.com/MERCANX25/github-stats.git`
2. Klasörü VS Code ile aç.
3. `index.html` dosyasına sağ tıklayıp **Open with Live Server** seç.

Başka bir kullanıcının istatistiklerini görmek için `index.html` içindeki `USERNAME` değişkenini değiştirmen yeterli.
