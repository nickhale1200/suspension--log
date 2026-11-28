
{
  "id": "./",
  "name": "Suspension Log",
  "short_name": "Suspension Log",
  "description": "Record and compare motorcycle suspension setups.",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "background_color": "#f2f2f7",
  "theme_color": "#ff6a00",
  "icons": [
    {
      "src": "icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ]
}const CACHE = "suspension-log-v1";
const BASE = self.registration.scope;
const APP_FILES = [
  new URL("./", BASE).href,
  new URL("./index.html", BASE).href,
  new URL("./manifest.json", BASE).href,
  new URL("./icon.svg", BASE).href
];

self.addEventListener("install", event => {
  event.waitUntil(
    caches.open(CACHE)
      .then(cache => cache.addAll(APP_FILES))
      .then(() => self.skipWaiting())
  );
});

self.addEventListener("activate", event => {
  event.waitUntil(
    caches.keys()
      .then(keys => Promise.all(
        keys.filter(key => key.startsWith("suspension-log-") && key !== CACHE)
          .map(key => caches.delete(key))
      ))
      .then(() => self.clients.claim())
  );
});

self.addEventListener("fetch", event => {
  const request = event.request;
  const url = new URL(request.url);

  if (request.method !== "GET" || url.origin !== self.location.origin) return;

  if (request.mode === "navigate") {
    event.respondWith((async () => {
      try {
        const response = await fetch(request);
        if (response.ok) {
          const cache = await caches.open(CACHE);
          await cache.put(new URL("./index.html", BASE).href, response.clone());
        }
        return response;
      } catch {
        return (await caches.match(new URL("./index.html", BASE).href))
          || Response.error();
      }
    })());
    return;
  }

  if (APP_FILES.includes(request.url)) {
    event.respondWith((async () => {
      const cached = await caches.match(request);
      if (cached) return cached;

      const response = await fetch(request);
      if (response.ok) {
        const cache = await caches.open(CACHE);
        await cache.put(request, response.clone());
      }
      return response;
    })());
  }
});