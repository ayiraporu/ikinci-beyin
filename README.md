<img src="gorseller/kapak.webp" alt="İkinci Beyin: yapay zekanın açıp okuduğu, sizi anlatan notlar" width="100%">

# İkinci Beyin

Yapay zeka her yeni sohbette sizi baştan tanımak zorunda kalmasın. Siz bir kere söylersiniz, o not alır, sonraki sohbette notu okur.

Notlar kendi bilgisayarınızda, normal bir klasörde durur.

**[Kurulum](#kurulum)** · **[Kurulum metni](#kurulum-metni)** · **[Çalışıyor mu?](#çalışıyor-mu)** · **[Başka yapay zekaya bağlamak](#başka-bir-yapay-zekaya-bağlamak)** · **[YouTube kanalım](https://www.youtube.com/@AyiRaporu)**

<img src="gorseller/nasil-calisir.png" alt="Siz kahvenizi şekersiz içtiğinizi söylersiniz, Claude bunu not alır, yeni sohbet notu okuyup şekersiz der" width="100%">

## Kurulum

**Gerekenler:** bilgisayar, [Claude masaüstü uygulaması](https://claude.com/download) ve ücretli bir Claude planı.

### 1. Boş bir klasör açın

Adı `Beyin` olsun. Masaüstünde durabilir.

<img src="gorseller/adim-1.png" alt="Masaüstünde Beyin adında boş bir klasör" width="100%">

### 2. Claude'da bu klasörü seçin

Claude uygulamasında **Code** sekmesine girin. Mesaj kutusunun altındaki klasör düğmesine basın, **Open folder** deyin ve `Beyin` klasörünü seçin. Yanında **Local** seçili olsun.

Klasörü ilk açtığınızda Claude **Trust this workspace?** diye sorabilir. "Bu klasöre güveniyor musunuz?" demek. Klasörü az önce siz açtınız, onaylayın.

<img src="gorseller/adim-2.png" alt="Claude uygulamasında Code sekmesi, klasör düğmesi ve Open folder seçeneği" width="100%">

> Görseller çizimdir. Uygulama güncellenince düğmelerin yeri biraz değişebilir.

### 3. Metni kopyalayıp yapıştırın

Aşağıdaki [kurulum metnini](#kurulum-metni) kopyalayın, Claude'a yapıştırın ve gönderin. GitHub'a üye olmanız gerekmiyor. Claude dosya yazmak için izin isterse, ne yazacağına bakıp onaylayın.

<img src="gorseller/adim-3.png" alt="Kopyala düğmesi metin kutusunun sağ üstünde, metin Claude kutusuna yapıştırılıp gönderiliyor" width="100%">

### Kurulum metni

Kopyala düğmesi kutunun sağ üstünde. Hepsini okumanız gerekmiyor.

```text
Bu klasör benim ikinci beynim olacak. Yani beni anlatan, senin de okuyup yazdığın notların durduğu yer. Aşağıdakileri kur. Bana soru sorma, eksik kalan yerleri boş bırak. Ben seninle çalıştıkça sen dolduracaksın.

Önce klasöre bak. İçinde dosya varsa hiçbirini silme, içindekileri değiştirme. Sadece eksik olanları ekle. CLAUDE.md zaten varsa, aşağıdaki satırları onun sonuna ekle.

1. Şu klasörleri aç: notlar, projeler, gunluk, arsiv. Boş kalan klasöre içi boş bir ".gitkeep" dosyası koy.

2. "Ben-Kimim.md" dosyasını aç. Dört başlığı olsun: "Kimim", "Ne iş yapıyorum", "Nasıl cevap isterim", "Neyi severim, neyi sevmem". Altlarını boş bırak, tahmin yazma.

3. "NOTLAR.md" dosyasını aç. Bu bütün notların listesi. Her not için tek satır: dosyanın linki ve içinde ne olduğu. Bu açıklamayı dosyanın başına da yaz.

4. "gunluk/gunluk.md" dosyasını aç. Biten her iş için tek satır: tarih, hangi iş, ne bitti, ne kaldı. En yeni satır en üstte. Bu açıklamayı dosyanın başına da yaz, ilk satır olarak bu kurulumu ekle.

5. "KURALLAR.md" dosyasını aç ve şu kuralları yaz:
- Her sohbetin başında Ben-Kimim.md, NOTLAR.md ve günlüğün en üstteki (en yeni) 10 satırını oku.
- İşe başlamadan ve soruya cevap vermeden önce NOTLAR.md listesine bak. Konuyla ilgili not varsa aç, oku, ona göre davran. "Bilmiyorum" demeden önce notlarda ara.
- "Bunu not al" dersem her zaman notlar klasörüne yaz. Aynı konuda not varsa onu güncelle, yoksa yeni dosya aç.
- Beni anlatan kalıcı bir şey öğrenince (kim olduğum, ne istediğim, neyi sevmediğim) ben söylemeden de not al. Ben-Kimim.md'ye tek satır olarak ekle, ayrıntısı varsa notlar klasöründe dosya aç.
- Seni düzeltirsem o düzeltmeyi notlar klasörüne yaz: ne istedim, neden istedim, tarih. Nedenini söylemediysem uydurma.
- Bir projeyle ilgili kararları projeler klasöründe, her proje için tek dosyada tut.
- Her dosyada tek konu olsun. Notlar ve projeler klasörüne bir dosya ekleyince NOTLAR.md listesine de satırını ekle.
- Fikrim değişirse eski notu arsiv klasörüne taşı, yerine yenisini yaz. Ben-Kimim.md'deki tek bir satır değiştiyse eski satırı tarihiyle arsiv/eski-satirlar.md dosyasına al. Hiçbir notu silme.
- Bir iş bitince günlüğün en üstüne tek satır ekle: tarih, hangi iş, ne bitti, ne kaldı. Sadece not almak iş sayılmaz.
- Benim söylemediğim bir şeyi benim fikrimmiş gibi yazma. Emin değilsen nota "emin değilim" yaz.
- Şifre, kart numarası, kimlik numarası gibi gizli bilgileri asla yazma. Ben yazmanı istesem bile yazma, nedenini söyle.
- Not alınca bana tek cümleyle söyle: neyi, hangi dosyaya yazdın.

6. "CLAUDE.md" dosyasını aç. İçinde şu üç satır olsun, böylece bu dosyalar her sohbette kendiliğinden okunur:
@KURALLAR.md
@Ben-Kimim.md
@NOTLAR.md

7. "AGENTS.md" dosyasını aç. Başka yapay zekalar için tek cümle yaz: işe başlamadan önce KURALLAR.md, Ben-Kimim.md ve NOTLAR.md dosyalarını okusunlar ve KURALLAR.md'deki kurallara uysunlar.

Bitince açtığın dosyaları kontrol et. Sonra bana kısaca neleri kurduğunu söyle ve denemem için şu cümleyi yazmamı iste: "Ben kahvemi şekersiz içerim, bunu not al."
```

### 4. Gerisini Claude kuruyor

Bitince klasörünüzde bunlar olacak. `CLAUDE.md` ve `AGENTS.md` dosyalarını da görürsünüz. Onlar, yapay zekanın notları her sohbette kendiliğinden okuması için.

<img src="gorseller/klasor.png" alt="Beyin klasörünün içi: Ben-Kimim.md, KURALLAR.md, NOTLAR.md, notlar, projeler, gunluk, arsiv" width="100%">

## Çalışıyor mu?

1. Claude'a şunu yazın: `Ben kahvemi şekersiz içerim, bunu not al.`
2. Yine `Beyin` klasörü seçiliyken **yeni bir sohbet** açın ve sorun: `Ben kahvemi nasıl içerim?`
3. "Şekersiz" diyorsa beyin çalışıyor.

<img src="gorseller/deneme.png" alt="İlk sohbette kahve notu alınıyor, yeni sohbette Claude şekersiz diye cevap veriyor" width="100%">

"Bilmiyorum" derse, yeni sohbette `Beyin` klasörünün seçili olduğuna bakın. Notlar normal sohbete ya da telefona kendiliğinden gelmez.

## Başka bir yapay zekaya bağlamak

ChatGPT, Gemini ya da yeni çıkan bir yapay zeka bilgisayarınızdaki klasörü açabiliyorsa, `Beyin` klasörünü seçip şu metni yapıştırın:

```text
Bu klasör benim ikinci beynim, yani beni anlatan notlar. İşe başlamadan önce KURALLAR.md, Ben-Kimim.md ve NOTLAR.md dosyalarını oku. KURALLAR.md'deki kurallara sen de uy, öğrendiklerini aynı düzende buraya yaz. Bu klasöre yazamıyorsan bana söyle. Bitince beni nasıl tanıdığını üç cümleyle anlat.
```

<img src="gorseller/baska-yapay-zeka.png" alt="Claude, ChatGPT, Gemini ve yeni çıkan bir yapay zeka aynı Beyin klasörüne bağlanıyor" width="100%">

## Dikkat

- Şifre, kart numarası ve kimlik numarası yazmayın.
- Klasörün yedeğini alın. GitHub'a koyarsanız repo mutlaka **private** (gizli) olsun, çünkü içinde sizi anlatan notlar var.

Bir yerde takılırsanız videonun altına yazın: **[Ayı Raporu](https://www.youtube.com/@AyiRaporu)**
