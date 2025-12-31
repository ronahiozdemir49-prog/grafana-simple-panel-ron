GRAFANA PLUGIN PROJECT REPORT 

Proje Hakkında: 

Grafana'da Panel Pluginleri, verileri görselleştirmek için kullanılan yapı taşlarıdır. Panel pluginleri sayesinde veri kaynaklarından gelen karmaşık sayıları anlamlı görsellere dönüştürebilir; dashboard (pano) içinde sadece veri izlemenin yanı sıra dış sistemleri (akıllı ev cihazları, veritabanı tetikleyicileri vb.) kontrol edebilecek butonlar tasarlayabilir veya haritalar, saatler veya tamamen markamıza özel animasyonlu grafikler oluşturabiliriz. 

Ben bu projede Grafana platformu üzerinde çalışan, verileri hem gösterip hem analiz edebilen bir Panel Eklentisi oluşturmayı amaçladım. Bunlar için ilk olarak React kütüphanesini kullanarak, panel içinde görünecek bir yapı kurdum, böylece ödevin zorunlu kısımlarını tammalamış oldum. Ardından Grafana arayüzü üzerinden değiştirilebilecek arka plan rengi seçimi gibi bazı kullanıcı ayarları sayılabilecek bonus özellikler ekledim. 

Hazırlık ve Ortam Kurulumu: Projenin ilk aşaması için Grafana’nın modern eklenti araçlarını kurdum. 

1.WSL(Windows Subsystem for Linux): Windows üzerinde bir Linux terminaline sahip olmak için WSL indirdim. 

- PowerShell'i yönetici olarak açıp wsl --install komutunu yazdım. 

- Bilgisayarı yeniden başlatıp Ubuntu’yu kurmasını bekledim ardından Ubuntu’yu açınca kullanıcı adı ve şifremi girdim. 

2. Docker Desktop:  

- Docker Desktop uygulamasını tarayıcıdan indirip kurdum. Kurulum sırasında "Use the WSL 2 based engine" seçeneğini seçtim. 

- Kurulum bitince Docker'ı açıp Settings> Resources -> WSL Integration kısmına gelip Ubuntu kısmını aktif ettikten sonra “Apply&Restart” dedim.   

3. Node.js ve NPM: 

- Ubuntu terminalini açıp npm ve node.js’i kurdum. 

4. Git: 

- Ubuntu terminalinde şu komutu yazdım: sudo apt update && sudo apt install git 

Kodlama: 

1-Requirement kısmı:  

1.Proje klasörü oluşturma: Ubuntu’yu açıp npx @grafana/create-plugin@latest komutunu çalıştırdım ardından sorulan sorulardan plugin türünü panel, plugin id’sini ronahisimple-panel olarak oluşturdum. 

 2.Gerekli bağımlılıkları yükleme: Ubuntu terminalini açıp npm install diyerek gerekli kütüphaneleri indirdim. 

3.Terminal: 2 terminal açıp ilkine npm run dev diyerek kodum hata verdiğinde hatyı tespit edip düzenleyebilme imkanı buldum. İkinci terminale docker üzerinden Grafana’yı açmak için npm run server komutunu girdim. 

4.Grafana’ya giriş: http://localhost:3000 adresine girdim. Dashboards kısmından kendi panel eklentimi oluşturdum. 

5.Id ekleme: src/components/SimplePanel.tsx dosyasına gidip varsayılan yazı yerine “developed by Ronahi” yazdım. 

2.1.Panel Plugin Features (Bonus) Kısmı: 

1.Add panel configuration options: 

Src/types.ts dosyasına girip SimpleOptions kısmına  gerekli kodları ekleyerek sağ taraftaki menüye Arka Plan Rengi, Daire Rengi ve Daire Boyutu gibi 3 farklı ayar ekledim. panelColor (Arka plan), circleColor (Daire rengi) ve circleRadius (Boyut) ayarlarını sağlayan kodlara dair bilgileri module.ts ve SimplePanel.tsx dosyalarına girerek düzenledim. 

2.Render real data from a Grafana query: 

src/components/SimplePanel.tsx dosyasına gerçek veri kullanımını(seri sayısı,aktif serinin ismi data.series.length ve seriesName ile) ve responsive bilgi almamı sağlayacak kodlar ekledim.  

3.Add simple interactivity (hover, click, resize): 

Daireye tıklandığında (onClick) ekrana "Grafana Plugin Developed by Ronahi!" uyarısı veren bir etkileşim ekledim.  

4.Responsive Design Improvements: 

 Daire yarıçapı (r) panel boyutuna (width, height) bağladım böylece dairenin panel boyutuna göre kendini ayarlamasını sağladım. 

2.2.Data Source Plugin Features (Bonus) Kısmı: 

1. Read data from a REST API or a mock JSON/CSV file: 

Mevcut SimplePanel.tsx dosyanın içine, panel yüklendiğinde bir API'den veri fetch ile veri çekecek yapıyı kurdum. 

Panel kodunun içine useState ve useEffect ekleyerek bir API'ye istek atacağız. 

2.Add 1–2 query parameters in the query editor: 

types.ts dosyasına apiUrl ve apiQueryParam değişkenlerini ekledim. Module.ts dosyasında bunları URL içinde birleştirdim. 

3.Convert API data into time-series or table format 

Gelen JSON verisini parçalayıp (ID ve Title şeklinde) JSON içinden id ve title bilgilerini çekip okunaklı bir formatta isminin altına yazılmasını sağladım. 

4. Handle errors (e.g., unreachable API): 

 apiError ile "Bağlantı Sorunu" mesajlarını ekrana bağladım, try-catch bloğu ve apiError state'i ile API'ye ulaşılamadığında veya URL yanlış olduğunda kırmızı hata mesajı (⚠️) alacak kodlar ekledim. 

2.3.Ai ve Git repository link: 

 SimplePanel.tsx dosyasına Ai fonksiyonu ekledim.Kodumun içine, useEffect bloğunun hemen altına şu "AI Analizör" fonksiyonunu ekledim. 

Projemi Github platformuna yükledim. 

 

 

 getAIRecommendation fonksiyonu ile Grafana'dan gelen veriyi (data.series.length) analiz edip Verinin durumuna göre "Sistem Kararlı", "Hata" veya "Yüksek Yoğunluk" gibi akıllı yorumlar üreten bir JS mantığı kurdum. 

Veri Yokken: Ekranda “Hata” yazar. 

Normal Veri: 1’den 5’e kadarki sorguya "Sistem kararlı" yazar. 

Yüksek Veri: 5’ten fazla sorgu için"Yüksek yoğunluk tespit edildi" diyerek uyarı verir. 

 

RONAHİ ÖZDEMİR 

2023502147 