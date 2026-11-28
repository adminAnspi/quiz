/* Service worker del Quiz ANSPI: tiene in memoria la "scocca" dell'app cosi' si apre subito.
   Strategia: prima la rete (cosi' gli aggiornamenti di index.html arrivano da soli),
   se non c'e' connessione usa la copia salvata. Le richieste verso Apps Script non vengono toccate.
   v3: la rete viene interrogata saltando la cache del browser (GitHub Pages la tiene fino a 10 minuti),
   cosi' una nuova versione si vede al primo ricaricamento. */
const CACHE = 'quiz-anspi-v3';
const SHELL = ['./', 'index.html', 'manifest.webmanifest', 'icon-192.png', 'icon-512.png', 'apple-touch-icon.png'];

self.addEventListener('install', function (e) {
  // ogni file viene salvato per conto suo: se uno manca l'installazione NON si blocca
  e.waitUntil(
    caches.open(CACHE)
      .then(function (c) {
        return Promise.all(SHELL.map(function (f) {
          return c.add(new Request(f, { cache: 'reload' })).catch(function () {});
        }));
      })
      .then(function () { return self.skipWaiting(); })
  );
});

self.addEventListener('activate', function (e) {
  e.waitUntil(
    caches.keys()
      .then(function (keys) { return Promise.all(keys.filter(function (k) { return k !== CACHE; }).map(function (k) { return caches.delete(k); })); })
      .then(function () { return self.clients.claim(); })
  );
});

self.addEventListener('fetch', function (e) {
  var u = new URL(e.request.url);
  if (e.request.method !== 'GET' || u.origin !== location.origin) return;
  // la pagina (index.html, anche con ?pin= o ?pj=) va sempre chiesta fresca al server
  var isPage = e.request.mode === 'navigate' || /\/(index\.html)?$/.test(u.pathname);
  var req = isPage ? new Request(e.request.url, { cache: 'no-cache', credentials: 'same-origin' }) : e.request;
  e.respondWith(
    fetch(req)
      .then(function (r) {
        if (r && r.ok) {
          var copy = r.clone();
          // la pagina si salva senza parametri: offline si apre comunque, qualunque PIN abbia nel link
          var key = isPage ? u.origin + u.pathname : e.request;
          caches.open(CACHE).then(function (c) { c.put(key, copy); });
        }
        return r;
      })
      .catch(function () {
        return caches.match(e.request, { ignoreSearch: isPage })
          .then(function (m) { return m || caches.match('index.html'); });
      })
  );
});
