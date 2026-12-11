SINAQLAR VƏ VİDEOİZAHLAR — Əli Kazımzadə · Coğrafiya
Bütün onlayn sınaqların və onların YouTube izahlarının bir səhifədə toplandığı sayt.

Netlify: bu ZIP-i yeni sayt kimi yükləyin (publish qovluğu: public). Təklif olunan domen: sinaqlar.alikazimzade.com

YENİ SINAQ ƏLAVƏ ETMƏK
public/index.html faylının sonunda <script id="tests"> bölməsi var. Uyğun siyahıya bir sətir əlavə edin:
  "mövzu"  — mövzu sınaqları
  "ümumi"  — bölmə, qarışıq və aylıq sınaqlar

Nümunə:
  {"slug":"yeni-movzu","t":"Mövzunun adı","n":20,"d":"05.12.2026","u":"https://link.alikazimzade.com/","v":"YouTubeVideoID"}

  slug — səhifə daxilində link üçün qısa ad (latın hərfləri, defis): sinaqlar.alikazimzade.com/#yeni-movzu
  t    — mövzu adı
  n    — sual sayı
  x    — (istəyə bağlı) əlavə qeyd, məsələn "situasiyalı"
  d    — paylaşılma tarixi (gün.ay.il); son 7 gündə əlavə olunanlar «Yeni» nişanı alır
  u    — sınağın linki
  v    — YouTube videosunun ID-si (youtube.com/watch?v=... hissəsindən sonrakı 11 simvol). Video hələ yoxdursa "" yazın — «Videoizah hazırlanır» görünəcək.

Hər sınağın birbaşa linki: sinaqlar.alikazimzade.com/#slug (məsələn, #dunyanin-iqlim-qursaqlari).

BÖLMƏLƏR
Səhifədəki bölmələr (Kartoqrafiya, Kainat və Yer, Litosfer, Atmosfer və iqlim, Azərbaycan, Bölmə və qarışıq) sınağın adından avtomatik təyin olunur. "ümumi" siyahısındakı sınaqlar «Bölmə və qarışıq» bölməsinə düşür. Ayrıca heç nə yazmaq lazım deyil.
