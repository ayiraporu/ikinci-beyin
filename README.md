# İkinci Beyin

Yapay zekanın açıp okuduğu, sizi anlatan notlar. Siz bir kere söylersiniz, o not alır. Yeni bir sohbet açtığınızda sizi baştan tanımak zorunda kalmaz.

Notlar kendi bilgisayarınızda, normal bir klasörde durur. Yapay zekayı değiştirseniz de notlar sizde kalır.

## Gerekenler

- Bilgisayar
- Claude masaüstü uygulaması ve ücretli bir Claude planı

## Kurulum

1. Bilgisayarınızda boş bir klasör açın. Adı `Beyin` olsun.
2. Claude uygulamasında **Code** sekmesine girin, çalışma klasörü olarak `Beyin` klasörünü seçin.
3. Aşağıdaki metni kopyalayın (kutunun sağ üstündeki düğme), Claude'a yapıştırın ve gönderin. Claude dosya yazmak için izin isterse, ne yazacağına bakıp onaylayın.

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

## Çalışıyor mu?

1. Claude'a şunu yazın: `Ben kahvemi şekersiz içerim, bunu not al.` `notlar` klasöründe yeni bir dosya görmelisiniz.
2. Yine `Beyin` klasörü seçiliyken **yeni bir sohbet** açın ve sorun: `Ben kahvemi nasıl içerim?`
3. "Şekersiz" diyorsa beyin çalışıyor.

Yeni sohbet açarken `Beyin` klasörünü seçmeyi unutmayın. Notlar normal sohbete ya da telefona kendiliğinden gelmez.

## Başka bir yapay zekaya bağlamak

ChatGPT, Gemini ya da yeni çıkan bir yapay zeka bilgisayarınızdaki klasörü açabiliyorsa, `Beyin` klasörünü seçip şunu yapıştırın:

```text
Bu klasör benim ikinci beynim, yani beni anlatan notlar. İşe başlamadan önce KURALLAR.md, Ben-Kimim.md ve NOTLAR.md dosyalarını oku. KURALLAR.md'deki kurallara sen de uy, öğrendiklerini aynı düzende buraya yaz. Bu klasöre yazamıyorsan bana söyle. Bitince beni nasıl tanıdığını üç cümleyle anlat.
```

## Klasörde ne var?

| Dosya | Ne işe yarar |
|---|---|
| `Ben-Kimim.md` | Sizi anlatır. Başta boştur, Claude doldurur. |
| `KURALLAR.md` | Yapay zekanın uyacağı kurallar. |
| `NOTLAR.md` | Bütün notların listesi. |
| `notlar/` | Tek tek notlar. |
| `projeler/` | Her proje için bir dosya. |
| `gunluk/` | Biten işler, her iş tek satır. |
| `arsiv/` | Artık geçerli olmayan notlar. |

## Dikkat

- Şifre, kart numarası ve kimlik numarası yazmayın.
- Klasörün yedeğini alın. GitHub'a koyarsanız repo mutlaka **private** olsun.
