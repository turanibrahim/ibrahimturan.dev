Birkaç ay önce basit bir web sitesinde [dokümantasyonun yapay zekâ ile geliştirmeye nasıl yardımcı olduğunu](https://ibrahimturan.com/blog/documentation-first-ai-development/) yazmıştım. Sonrasında aynı yaklaşımı gerçek bir projede denemek istedim. [Dumper](https://dumperapp.com) (`dumperapp.com`) 5,5 aydır geliştiriyorum ve son 3 aydır planlama yöntemimi bu projede kullanıyorum. Tüm büyük işletim sistemlerinde çalışıyor ve kodu elle yazmadım. Geliştirmeden yayına kadar her şeyi yapay zekâ ajanları benim gözetimimde yaptı.

## Neden Yaptım

DEHB’im var ve detayları kolayca unutuyorum. Bir retro toplantısında üzerinde ne çalıştığını hatırlamamak biraz şüpheli görünüyor. Ben de yaptıklarımı görevlerimin yanına not almaya başladım: araştırdığım şeyler, hazırladığım sunumlar, toplantılarda konuştuklarımız, sonrasında yapmam gerekenler. Sorun, bunu sürdürebilmekti. Denediğim her araç karmaşık geldi. Sadece bir şeyler yazabileceğim, ne olduğuna sonra karar verebileceğim, her yerden açabileceğim ve senkronize olan basit ve hızlı bir şey istiyordum.

Alışkanlıklar ve günlük görevler için HabitNow’u buldum. Detaylı ve akıcıydı. Eksik olan tek şey diğer platformlar (yalnızca Android’de çalışıyor) ve günlük tutmaktı. Ben de kendi sürümümü yaptım: **Dumper: Habits & Journal**. Görevleri, detaylı alışkanlıkları, günlük tutmayı ve hızlı yakalama akışını (widget’lar ve bir macOS tray uygulamasıyla) birleştiriyor; böylece bir notu saniyeler içinde bırakıp sonra düzenleyebiliyorsunuz.

## Nasıl Başladım

OpenCode’da (yapay zekâ kodlama ajanlarımı çalıştırdığım araç) boş bir klasör açtım ve yazmaya başladım. Web geliştirmeyi iyi biliyorum; bu yüzden kendi zevkimi zaten oturttuğum ve yapay zekânın en iyi çalıştığı bir stack seçtim: TypeScript, TanStack Router, Tailwind CSS, `shadcn/ui`, özel kurallı katı ESLint ve bir `pnpm` workspace.

Başta planlama dokümanları için iyi bir sistemim yoktu. Wiki’leri ve birkaç kütüphaneyi denedim, hiçbiri doğru gelmedi. Sonra [Fatih Arslan’ın blog yazısını](https://arslan.io/2026/09/11/how-i-manage-my-agents/) gördüm ve onun yaklaşımını kendi sürümüme uyarladım. Her görev, kod değişikliği yapılmadan önce kısa markdown dosyalarıyla (problem, inceleme, çözüm, retro) tarihli bir klasör alıyor.

Projenin şu anki durumu şöyle:

- 255 plan
- 976 plan dokümanı, toplam ~62.009 satır
- 4 ana stack ve araç: Kotlin (Android ve KMP ortak çekirdeği), TypeScript (masaüstü, Cloudflare Worker, admin, web), Swift (iOS), Astro (tanıtım sitesi); ayrıca SQL ve shell betikleri
- 800 commit

## En Çok İşe Yarayan İki Şey: Monorepo ve Modüler Yapı

Geriye dönüp baktığımda en çok farkı yaratan iki karar var: her şeyi bir **monorepo** içinde tutmak ve kodu **modüler** tutmak.

Cloudflare backend’i, statik Astro sitesi, masaüstü, Android, iOS ve admin uygulaması aynı repoda yaşıyor. Planların bu kadar iyi çalışmasının asıl sebebi bu. Bir ajan bir göreve baktığında tahmin yürütmek yerine gerçek API’yi ve tüm istemcileri tek yerde görebiliyor.

İşleri modüler tutmak da aynı derecede işe yaradı. Özellikleri temiz biçimde ayırmak ve ortak mobil mantığı bir Kotlin Multiplatform (KMP) çekirdeğine koymak, büyük değişiklikleri ve özellikleri taşımayı çok kolaylaştırdı. Örneğin masaüstü uygulamasına Electron ile başladım, sonra bunun küçük bir yakalama uygulaması için fazla büyük olduğunu fark edip `tinyjs` tarafına geçtim. Yine de sancılıydı, ama yapı modüler ve planlarda belgelendiği için ajan Electron’da kullandığımız her özelliği ve nasıl kurulduğunu zaten biliyordu.

## `AGENTS.md` Yerine Skill’ler

Planlama yaklaşımı oturduktan sonra bunu iki özel skill’e dönüştürdüm: `@create-task` ve `@task`. `@create-task`, hiç kod yazmadan teknik detayları konuşmamı sağlıyor. `@task` ise planların nasıl işlediğini anlatıyor ve ajanı planlar boyunca yönlendiriyor.

`AGENTS.md` dosyasını tamamen sildim. Ajanlar tek büyük dosyada duran genel metinleri görmezden geliyordu ve güncel tutmak da takip etmesi zor bir işti. Odaklı skill’ler (`impeccable` ve kendi yazdığım iki skill gibi) çok daha iyi çalıştı.

## Kaldırdığım Özellikler

Yapay zekâ ile bir özellik eklemek neredeyse bedava gibi geliyor. Daha fazla özelliğin insanları uygulamayı satın almaya iteceğini düşündüm; bu yüzden uygulamayı yayınlayıp cilalamak yerine sürekli yeni şeyler ekledim.

Zor kısım özellikleri geliştirmek değil, onları birden fazla istemcide iyileştirmek. Her detayı üç kez düşünüyorsunuz. Önce ücretsiz yapmaya ve Android ile masaüstü uygulamalarını her gün gerçekten kullanmaya karar verince o kadar çok şişkinlik eklediğimi fark ettim ve kaldırmaya başladım:

- Yapay zekâ sohbet ekranları: çok yavaştı, görevi doğrudan yazmak daha hızlıydı.
- Ekler ve görseller: bir kez bile kullanmadım. Burası Jira değil. Bir dosyaya ihtiyacınız varsa bağlantıyı yapıştırmanız yeterli.
- Markdown notları: hiçbir zaman düzgün çalışmadı ve zaten iyi bir not uygulamam var.
- Takvim: karmakarışıktı, bir kez bile kullanmadım; hatırlatıcılı görevler yeterliydi.
- Çalışma alanları: her geçişte diğerindeki görevleri unuttuğum için sinir bozucuydu.
- Cihazlar arası bildirim bastırma: mobilde zaten gösterilen bildirimleri masaüstünde gizlemek, uğraşmaya değmeyecek kadar zordu.

Planlar bir şeyleri kaldırırken de çok işe yaradı. Her özelliğin nasıl ve ne zaman geliştirildiğine dair bir kaydı olduğu için onları silmek kolaydı. Yapay zekâ ayrıca yeni bir fikir daha önce geliştirdiğimiz ya da kaldırdığımız bir şeye yaklaştığında beni uyarıyordu.

## Ters Giden Şeyler

Her şey yolunda gitmedi. Bazı şeyler canımı çok yaktı.

En sinir bozucu olanı, Twitter’da bağımlılık uyarılarını görüp paketleri en son sürümlerine güncellememle başladı. Ondan sonra masaüstü uygulaması düzgün açılıyor, ancak bir süre sonra backend ile senkronize olmayı kesiyordu. Yapay zekâ konuyu inceledi, bunun uygulamada bir socket hatası olduğuna karar verdi ve sonuç alamadan tekrar tekrar düzeltmeye çalıştı. Bunun güncellemeden hemen sonra başladığını, yani `tinyjs` ile ilgili olabileceğini söyledim. Kontrol etti, `tinyjs` içinde bir hata buldu ve bununla ilgili bir issue açtı. Bunun bir kütüphane hatası olduğuna inanmadım, bu yüzden issue’yu silmesini ve daha derine bakmasını söyledim. Sürümü düşürdü ve sorun ortadan kalktı. Bu yüzden koca bir gün ve bir sürü token gitti. Şu anda o paketi tekrar güncellemeyi denersem, planların beni %100 uyaracağından eminim.

Backend şifrelemesi de sancılıydı. Neredeyse tüm verilerimi kaybediyordum ve ilk tasarımım birden fazla istemciyle iyi çalışmıyordu, bu yüzden değiştirmek zorunda kaldım. Senkronizasyon da zorlu bir alandı. Bundan önce senkronizasyonla hiç deneyimim yoktu, bu yüzden her edge case çok emek istedi.

## 3 Günde iOS

Başlarda mobil deneyimim olmamasına rağmen iOS dahil tüm istemcileri aynı anda geliştirmeyi denedim. Bu fazla geldi, bu yüzden nasıl yapmak istediğime karar verene kadar iOS’u duraklattım. Bu planlarda yazdığı için yapay zekâya iOS’un duraklatıldığını sürekli hatırlatmam gerekmedi.

Önce modüler Kotlin çekirdeğimizi kullanarak masaüstü ve Android’e odaklandım. İkisi de sağlam hale gelince iOS uygulamasını geliştirmek **3 gün** sürdü. Ortak çekirdek zaten hazırdı ve her Android özelliği için planlarımız vardı; yani kabaca onları kopyaladık.

## Öğrendiklerim

Şu anda bu aynı yaklaşımı diğer projelerimde kullanıyorum ve çok işe yarıyor. Yapay zekâ yeni alanları keşfetmeyi, bir şeyleri test etmeyi, cilalamayı, taşımayı ya da çalışan pattern’leri platformlar arasında kopyalamayı çok kolaylaştırıyor.

Yine de detaylar zaman alıyor. Yaratıcılık zaman alıyor. Bu kadar hızlı geliştirme yaparken seçenekler arasında kaybolmak kolay; canlı bir uygulamada yapay zekâ kullanmak, bir şey bozulduğunda şikâyet edecek müşterileriniz bile yokken daha da zor. Geliştirme çözülmüş bir problem değil ve bakım hâlâ gerçek bir mesele. Değişen şey, bir şeyleri deneme, işe yaramayanı bırakma ve iyileştirme hızımız.

Denemek isterseniz Dumper [dumperapp.com](https://dumperapp.com) adresinde ücretsiz.
