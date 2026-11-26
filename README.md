# OpenQuran Search API

This is the public issue tracker for the [OpenQuran](https://openquran.app/) search API. [Open an issue](https://github.com/AsasInnab/openquran-api/issues/new) to report an unexpected search result, a documentation error, or a feature request. For a bug report, include a sample query and the result you expected. Issues are public, so leave out credentials and personal information.

## Look up a verse

To look up Ayat al-Kursi by its reference, send `2:255` as the search query.

```sh
curl --fail --silent --show-error 'https://openquran.app/api/ai-search' \
  -H 'Content-Type: application/json' \
  --data '{"query":"2:255"}'
```

The response identifies the verse as surah `2`, ayah `255`.

For topic searches, response formats, rate limits, and attribution, see the [OpenQuran API documentation](https://openquran.app/en/developers).
