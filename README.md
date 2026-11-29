A.1)Proje Tanıtımı: Sabit kanatlı İHA’lar ile olası istanbul depremi sonrası açık ve kapalı yolların internet üzerinden bütün insanlara bildirilmesi. 
Amaç deprem sonrası oluşacak büyük karmaşayı önlemek ve insanların güvenle şehri boşaltabilmesi. 
Çalışma mantığı: Kandilli Rasathanesi deprem dalgaları şehre ulaşmadan 35-40 saniye önce depremin olacağı haberini alabiliyor böylece İHA’lar depremden çok kısa bir süre önce havalanıp şehri taramaya başlayacak ve bütün kapalı ve açık yolların haritasını çıkarıp yayınlayacak


A.2)MVP Özellikleri
A.2.1)Rasathaneden Gelen Bilgi ile Otonom Kalkış

Drone ne yapabilmeli?: İHA’lar Rasathaneden gelen veriler ile otonom bir biçimde kalkış yapabilmeli

Neden Gerekli?: Böylesine büyük bir şehir taraması için belki onlarca hatta yüze yakın drone gerekecek hepsini birer pilot atamak imkansız. 

Yazılımsal Olarak Nasıl Gerçekleştirilebilir?: Rasathane ile İHA'lar arasında sürekli bir iletişim olmalıdır. Bu iletişim, internet üzerinden sağlanan bir veri aktarım sistemi aracılığıyla gerçekleştirilebilir. İHA'ların otonom kalkışı için ArduPilot uçuş kontrol yazılımı kullanılabilir. ArduPilot, merkezi kontrol sisteminden gelen kalkış komutunu alarak motorları ve uçuş sistemlerini kontrol eder. Böylece İHA'lar herhangi bir insan müdahalesine gerek kalmadan otomatik olarak havalanabilir.

A.2.2)Otonom Uçuş ve Bölge Tarama

Drone ne yapabilmeli?: İHA Önceden belirlenen GPS koordinatlarına göre kendisine atanmış bölgeye otonom olarak gidebilmeli ve bu bölgedeki yolları tarayabilmeli

Neden Gerekli?: Havada onlarca İHA olacak hepsi tam olarak kendi bölgesini taramazsa bazı bölgeler eksik taranır ve harita eksik kalır.

Yazılımsal Olarak Nasıl Gerçekleştirilebilir?: ArduPilot ve Mission Planner kullanılarak uçuş rotaları oluşturulabilir. GPS ve otopilot sistemi sayesinde drone belirlenen rotayı takip edebilir.

A.2.3)Yolların Durum Tespiti

Drone ne yapabilmeli? Uçuş sırasında yolların görüntülerini alabilmeli ve bu görüntülerden yolların açık, kapalı veya kısmen kapalı olduğunu belirleyebilmeli.
Neden gerekli? Projenin temel amacı deprem sonrasında hangi yolların kullanılabilir durumda olduğunu tespit etmektir.

Yazılımsal olarak nasıl gerçekleştirilebilir?:  Kamera görüntüleri Python ve OpenCV kullanılarak işlenebilir. YOLO gibi nesne tespit modelleriyle yollardaki enkaz, devrilmiş binalar ve diğer engeller belirlenebilir. Elde edilen sonuçlara göre yol durumu sınıflandırılabilir.

A.2.4)Verilerin internet üzerinden yayınlanması
Drone ne yapabilmeli?: Tespit ettiği yol durumlarını ve koordinat bilgilerini bir sunucuya gönderebilmeli.

Neden gerekli?: Toplanan bilgilerin yalnızca drone içerisinde kalması bir işe yaramaz. İnsanların ve arama kurtarma ekiplerinin bu bilgilere internet üzerinden erişebilmesi gerekir.

Yazılımsal olarak nasıl gerçekleştirilebilir?: İnternet üzerinde haritayı oluşturmak için Google Maps API kullanılabilir.

A.2.5)Yol Durumlarının Güncellenmesi:

Drone ne yapabilmeli? Daha önce taranmış yolları belirli aralıklarla tekrar kontrol ederek yol durumundaki değişiklikleri tespit edebilmeli.

Neden gerekli? Deprem sonrasında yolların durumu zamanla değişebilir. Daha önce açık olan bir yol artçı depremlerden dolayı sonradan kapanabilir veya kapalı olan bir yol insan çalışmaları sayesinde yeniden ulaşıma açılabilir.

Yazılımsal olarak nasıl gerçekleştirilebilir? Drone'un uçuş rotası belirli aralıklarla aynı bölgeleri tekrar tarayacak şekilde planlanabilir. Yeni görüntüler önceki görüntülerle karşılaştırılarak yol durumundaki değişiklikler belirlenebilir.

A.3)Pseudocode
1.Başla.

2.Rasathaneden uyarı gelmesini bekle.

3.Rasathaneden uyarı geldiğinde:
	3.1. Otonom kalkış yap.
	3.2. Önceden Belirlenmiş Rotaya git
	3.3.Kamera ile görüntü topla ve yol durumunu belirle
	3.4.Verileri yer kontrol istasyonuna gönder
	3.5.Belirlenmiş rota tamamlandı mı
		3.5.2 Tamamlanmadı 3.3’üncü adıma geri dön
		3.5.1.Tamamlandı
			3.5.1.1 Yer kontrol istasyonu iniş emri verdi ise iniş yap iniş emri verilmediyse 3.2’inci adıma dön
Bitir.


A.4)Problemler ve Çözümler
A.4.1)Deprem uyarısının drone istasyonlarına geç ulaşması
Nedeni: Kandilli Rasathanesi'nden gelen uyarının merkezi kontrol sistemine veya drone istasyonlarına iletilmesi sırasında iletişim gecikmeleri yaşanabilir. Ayrıca erken uyarı süresi her depremde aynı olmayabilir.

Sistem üzerindeki etkisi: Drone'lar deprem başlamadan önce havalanamayabilir veya görevlerine planlanan zamanda başlayamayabilir.

Çözüm:Kandilli Rasathanesi ve merkezi kontrol sistemi arasındaki iletişim düzenli olarak test edilmeli, olası bağlantı sorunları önceden giderilmelidir.

A.4.2.)Deprem sonrasında iletişim altyapısının zarar görmesi
Nedeni: Deprem nedeniyle baz istasyonları, internet altyapısı veya elektrik sistemleri zarar görebilir.

Sistem üzerindeki etkisi: Drone ile yer kontrol sistemi arasındaki iletişim kesilebilir. Toplanan yol görüntüleri ve tespit sonuçları merkezi sisteme zamanında aktarılamayabilir.

Çözüm: Şehrin farklı noktalarına genel şebekeden bağımsız çalışan güç kaynakları ve bu kaynaklar ile çalışan haberleşme istasyonları

A.4.3)Görüntü işleme sırasında hatalı tespit yapılması
Nedeni: Deprem sonrasında oluşabilecek toz, duman, enkaz, gölgeler ve kötü ışık koşulları kamera görüntülerinin analizini zorlaştırabilir.

Sistem üzerindeki etkisi: YOLO ve OpenCV tarafından yapılan analizlerde yol üzerindeki engeller gözden kaçabilir veya gerçekte açık olan yollar kapalı olarak sınıflandırılabilir.

Çözüm önerisi: Aynı rota belirli aralıklarla birden fazla kez taranmalıdır. Böylece tozun dağılması ve görüntü koşullarının iyileşmesiyle daha net görüntüler elde edilerek hatalı tespitler azaltılabilir.

A.4.4) Drone'un görev sırasında enerji veya donanım sorunu yaşaması
Nedeni: Uzun uçuş süresi, yüksek enerji tüketimi, batarya performansının düşmesi veya deprem sonrasında drone istasyonlarının zarar görmesi görev sırasında sorun oluşturabilir.

Sistem üzerindeki etkisi: Drone görevini tamamlayamadan iniş yapmak zorunda kalabilir veya tamamen devre dışı kalabilir. Bu durumda sorumlu olduğu bölgenin yol taraması eksik kalabilir.

Çözüm:Görev sırasında yaşanabilecek arızalar ve enerji sorunları göz önünde bulundurularak ihtiyaç duyulandan daha fazla drone bulundurulmalıdır. Böylece görevini tamamlayamayan drone'ların yerine yedek drone'lar kullanılabilir.

A.4.5)Drone'un iniş alanının kullanılamaz hâle gelmesi
Nedeni: Deprem nedeniyle drone istasyonlarının bulunduğu iniş alanlarının enkaz veya hasar nedeniyle kapanması.

Sistem üzerindeki etkisi: Drone görevini tamamladıktan sonra güvenli iniş yapamayabilir.

Çözüm önerisi: Her drone için birden fazla alternatif iniş alanı önceden belirlenmelidir.
