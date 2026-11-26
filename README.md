# OpenQuran Search API

The free [OpenQuran](https://openquran.app/) API finds Quran passages by topic or by verse reference. Send a phrase such as `patience in hardship` to find passages related to its meaning, or send `2:255` to look up a specific ayah. Both requests return JSON and work without an API key.

This repository is the [public issue tracker](https://github.com/AsasInnab/openquran-api/issues) for the hosted API. The [developer documentation](https://openquran.app/en/developers) covers the request fields, response format, and usage limits.

## Look up a Quran verse with curl

To find Ayat al-Kursi, send its surah and ayah numbers separated by a colon.

```sh
curl --fail --silent --show-error 'https://openquran.app/api/ai-search' \
  -H 'Content-Type: application/json' \
  --data '{"query":"2:255"}'
```

The response identifies the verse. A direct lookup has no generated explanation, so `relevance` is `null`.

```json
{
  "ok": true,
  "results": [
    { "type": "verse", "surah": 2, "ayah": 255, "relevance": null }
  ],
  "detectedLanguage": null
}
```

Use the result to link readers directly to [Ayat al-Kursi in the Quran reader](https://openquran.app/en/surah/2/255).

## Search the Quran by topic with JavaScript

To find passages when you know the topic but not the verse number, send the topic as `query`. The optional `language` field sets the language for the short explanations. This example runs in a Node.js module with built-in `fetch`.

```js
const response = await fetch("https://openquran.app/api/ai-search", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ query: "patience in hardship", language: "en" })
});

if (!response.ok) {
  throw new Error(`OpenQuran search returned HTTP ${response.status}`);
}

const { results } = await response.json();
for (const match of results) {
  const reference = match.type === "verse"
    ? `${match.surah}:${match.ayah}`
    : `Surah ${match.surah}`;
  console.log(reference, match.relevance ?? "");
}
```

One search for this topic returned [Al-Baqarah 2:153](https://openquran.app/en/surah/2/153), a verse about seeking help through patience and prayer. Topic matches can vary. Use the references to read the passages in context.

## Handle API errors

| HTTP status | What to do |
| --- | --- |
| `400` | Check that the body is valid JSON and that `query` meets the [request requirements](https://openquran.app/en/developers#request). |
| `429` | Wait the number of seconds in the `Retry-After` header before sending another request. |

## Report an API issue

[Open an issue](https://github.com/AsasInnab/openquran-api/issues/new) for an unexpected result, a documentation error, or a feature request. For search problems, include a sample query you can share publicly, the returned reference or HTTP status, and what you expected. Leave credentials and personal information out of public reports.
