# MyNotes – How I Feel · Şifre sıfırlama sayfası

**MyNotes – How I Feel** Android uygulamasının şifre sıfırlama sayfası.
GitHub Pages üzerinden yayınlanır.

## Neden ayrı bir depoda?

Uygulama içindeki sıfırlama akışı cihaza bağlıdır: `supabase_flutter` PKCE
kullandığı için kod doğrulayıcı yalnızca isteği yapan telefonda saklanır,
dönüş adresi de bir uygulama şemasıdır (`com.mynotes.howifeel://`). Kullanıcının
maili çoğu zaman bilgisayarında açıktır ve işi oradan bitirebilmelidir.

Bu sayfa isteği tarayıcıdan başlatır; Supabase implicit akışa düşer ve bağlantı
`#access_token=…` ile geri döner. O token cihaza bağlı değildir, dolayısıyla
sıfırlama herhangi bir cihazda tamamlanabilir. Uygulamada değişiklik gerekmez.

Sayfanın herkese açık bir adreste durması gerekiyor, uygulamanın kendi deposu
ise private kalmalı — bu yüzden ayrı.

## Burada anahtar yoktur

Sayfa Supabase'e doğrudan konuşmaz. Uygulamanın `reset-password` adlı Edge
Function'ına JSON isteği atar; anon anahtar sunucuda kalır. Sıfırlama mailindeki
dönüş adresi de istemciden alınmaz, sunucuda sabittir — aksi halde bu uç,
istenen her adrese sıfırlama maili gönderten bir açık yönlendirme aracına
dönüşürdü.

## Yapılandırma

Edge Function tarafında `RESET_PAGE_URL` bu sayfanın adresi olmalı (hem CORS
izni hem dönüş adresi), ve aynı adres Supabase'de Authentication → URL
Configuration → Redirect URLs listesinde bulunmalıdır.

Sayfadaki `API_URL` sabiti fonksiyonun adresini gösterir.
