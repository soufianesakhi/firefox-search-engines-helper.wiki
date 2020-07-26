Original script by @maxgrass.

No longer working with the latest version of Google Chrome.

***

1. Open Google Chrome, navigate to `chrome://settings/`
2. Open the Console by pressing F12
3. Paste the following script and press Enter. A json file containing the search engines will be downloaded.
```javascript
(function exportSEs() {
  /* Auxiliary function to download a file with the exported data */
  function downloadData(filename, data) {
    const blob = new Blob([data], { type: "application/json" });
    const elem = document.createElement("a");
    elem.href = URL.createObjectURL(blob);
    elem.download = filename;
    elem.click();
  }

  function getHostname(url) {
    var a = document.createElement("a");
    a.href = url;
    let hostname = a.hostname;
    a.remove();
    return hostname;
  }

  /* Actual search engine export magic */
  settings.SearchEnginesBrowserProxyImpl.prototype
    .getSearchEnginesList()
    .then((searchEngines) => {
      var se = {};
      searchEngines.others.forEach(function (e) {
        if (!e.url) {
          return;
        }
        se[e.displayName] = {
          searchURL: e.url,
          iconURL:
            e.iconURL ||
            "https://www.google.com/s2/favicons?domain=" + getHostname(e.url),
          keyword: e.keyword,
        };
      });

      downloadData("search_engines.json", JSON.stringify(se));
    });
})();
```
4. Open Firefox, import the downloaded json file with the Firefox Search Engines Helper Addon.