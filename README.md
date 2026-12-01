# wikipedia-current-events-api — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://en.wikipedia.org/api/rest_v1/feed/featured/2026/12/01` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/wikipedia-current-events-api
- **Apify Actor ID:** `furkan_orbeyi/wikipedia-current-events-api`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-wikipedia-current-events-api": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/wikipedia-current-events-api"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "links": [
    {
      "type": "standard",
      "title": "2026_Spanish_general_election",
      "displaytitle": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">2026 Spanish general election</span></span>",
      "namespace": {
        "id": 0,
        "text": ""
      },
      "wikibase_item": "Q120973028",
      "titles": {
        "canonical": "2026_Spanish_general_election",
        "normalized": "2026 Spanish general election",
        "display": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">2026 Spanish general election</span></span>"
      },
      "pageid": 72114272,
      "thumbnail": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/6/6f/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o_2025b_%28cropped%29.jpg/330px-Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o_2025b_%28cropped%29.jpg?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 330,
        "height": 494
      },
      "originalimage": {
        "source": "https://upload.wikimedia.org/wikipedia/commons/6/6f/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o_2025b_%28cropped%29.jpg?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail_unscaled",
        "width": 730,
        "height": 1092
      },
      "lang": "en",
      "dir": "ltr",
      "revision": "1389034986",
      "tid": "5bfb7b63-ed80-11f1-8978-22822b9bfd25",
      "timestamp": "2026-12-01T12:11:38Z",
      "description": "",
      "description_source": "local",
      "content_urls": {
        "desktop": {
          "page": "https://en.wikipedia.org/wiki/2026_Spanish_general_election",
          "revisions": "https://en.wikipedia.org/wiki/2026_Spanish_general_election?action=history",
          "edit": "https://en.wikipedia.org/wiki/2026_Spanish_general_election?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:2026_Spanish_general_election"
        },
        "mobile": {
          "page": "https://en.wikipedia.org/wiki/2026_Spanish_general_election",
          "revisions": "https://en.wikipedia.org/wiki/Special:History/2026_Spanish_general_election",
          "edit": "https://en.wikipedia.org/wiki/2026_Spanish_general_election?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:2026_Spanish_general_election"
        }
      },
      "extract": "A general election was held in Spain on 29 November 2026 to elect the members of the 16th Cortes Generales under the Spanish Constitution of 1978. All 350 seats in the Congress of Deputies were up for election, as well as 209 of 267 seats in the Senate.",
      "extract_html": "<p>A general election was held in Spain on 29 November 2026 to elect the members of the 16th Cortes Generales under the Spanish Constitution of 1978. All 350 seats in the Congress of Deputies were up for election, as well as 209 of 267 seats in the Senate.</p>",
      "normalizedtitle": "2026 Spanish general election"
    },
    {
      "type": "standard",
      "title": "People's_Party_(Spain)",
      "displaytitle": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">People&#039;s Party (Spain)</span></span>",
      "namespace": {
        "id": 0,
        "text": ""
      },
      "wikibase_item": "Q185088",
      "titles": {
        "canonical": "People's_Party_(Spain)",
        "normalized": "People's Party (Spain)",
        "display": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">People&#039;s Party (Spain)</span></span>"
      },
      "pageid": 404727,
      "thumbnail": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/3/3c/Logo_del_PP_%282022%29.svg/330px-Logo_del_PP_%282022%29.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 330,
        "height": 222
      },
      "originalimage": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/3/3c/Logo_del_PP_%282022%29.svg/960px-Logo_del_PP_%282022%29.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 512,
        "height": 345
      },
      "lang": "en",
      "dir": "ltr",
      "revision": "1389032102",
      "tid": "243f06f7-ed7d-11f1-a08f-5fd8b3c235a1",
      "timestamp": "2026-12-01T11:48:36Z",
      "description": "Spanish political party",
      "description_source": "local",
      "content_urls": {
        "desktop": {
          "page": "https://en.wikipedia.org/wiki/People's_Party_(Spain)",
          "revisions": "https://en.wikipedia.org/wiki/People's_Party_(Spain)?action=history",
          "edit": "https://en.wikipedia.org/wiki/People's_Party_(Spain)?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:People's_Party_(Spain)"
        },
        "mobile": {
          "page": "https://en.wikipedia.org/wiki/People's_Party_(Spain)",
          "revisions": "https://en.wikipedia.org/wiki/Special:History/People's_Party_(Spain)",
          "edit": "https://en.wikipedia.org/wiki/People's_Party_(Spain)?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:People's_Party_(Spain)"
        }
      },
      "extract": "The People's Party, known mostly by its acronym, PP, is a conservative and Christian democratic political party in Spain.",
      "extract_html": "<p>The <b>People's Party</b>, known mostly by its acronym, <b>PP</b>, is a conservative and Christian democratic political party in Spain.</p>",
      "normalizedtitle": "People's Party (Spain)"
    },
    {
      "type": "standard",
      "title": "Alberto_Núñez_Feijóo",
      "displaytitle": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">Alberto Núñez Feijóo</span></span>",
      "namespace": {
        "id": 0,
        "text": ""
      },
      "wikibase_item": "Q2457783",
      "titles": {
        "canonical": "Alberto_Núñez_Feijóo",
        "normalized": "Alberto Núñez Feijóo",
        "display": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">Alberto Núñez Feijóo</span></span>"
      },
      "pageid": 22477741,
      "thumbnail": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/5/57/ALBERTO_N%C3%9A%C3%91EZ_FEIJ%C3%93O.jpg/330px-ALBERTO_N%C3%9A%C3%91EZ_FEIJ%C3%93O.jpg?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 330,
        "height": 495
      },
      "originalimage": {
        "source": "https://upload.wikimedia.org/wikipedia/commons/5/57/ALBERTO_N%C3%9A%C3%91EZ_FEIJ%C3%93O.jpg?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail_unscaled",
        "width": 2773,
        "height": 4160
      },
      "lang": "en",
      "dir": "ltr",
      "revision": "1389018489",
      "tid": "7d05a19d-ed6b-11f1-ad43-ba8710204528",
      "timestamp": "2026-12-01T09:42:14Z",
      "description": "Spanish politician (born 1961)",
      "description_source": "local",
      "content_urls": {
        "desktop": {
          "page": "https://en.wikipedia.org/wiki/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o",
          "revisions": "https://en.wikipedia.org/wiki/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o?action=history",
          "edit": "https://en.wikipedia.org/wiki/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o"
        },
        "mobile": {
          "page": "https://en.wikipedia.org/wiki/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o",
          "revisions": "https://en.wikipedia.org/wiki/Special:History/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o",
          "edit": "https://en.wikipedia.org/wiki/Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:Alberto_N%C3%BA%C3%B1ez_Feij%C3%B3o"
        }
      },
      "extract": "Alberto Núñez Feijóo is a Spanish politician who is the leader of the Spanish opposition and president of the People's Party since 2022. He is expected to become the next prime minister of Spain following PP's victory in the 2026 Spanish general election.",
      "extract_html": "<p><b>Alberto Núñez Feijóo</b> is a Spanish politician who is the leader of the Spanish opposition and president of the People's Party since 2022. He is expected to become the next prime minister of Spain following PP's victory in the 2026 Spanish general election.</p>",
      "normalizedtitle": "Alberto Núñez Feijóo"
    },
    {
      "type": "standard",
      "title": "Cortes_Generales",
      "displaytitle": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">Cortes Generales</span></span>",
      "namespace": {
        "id": 0,
        "text": ""
      },
      "wikibase_item": "Q219692",
      "titles": {
        "canonical": "Cortes_Generales",
        "normalized": "Cortes Generales",
        "display": "<span lang=\"en\" dir=\"ltr\"><span class=\"mw-page-title-main\">Cortes Generales</span></span>"
      },
      "pageid": 519703,
      "thumbnail": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/8/85/Escudo_de_Espa%C3%B1a_%28mazonado%29.svg/330px-Escudo_de_Espa%C3%B1a_%28mazonado%29.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 330,
        "height": 330
      },
      "originalimage": {
        "source": "https://thumb.wikimedia.org/wikipedia/commons/thumb/8/85/Escudo_de_Espa%C3%B1a_%28mazonado%29.svg/960px-Escudo_de_Espa%C3%B1a_%28mazonado%29.svg.png?utm_source=en.wikipedia.org&utm_campaign=api&utm_content=thumbnail",
        "width": 910,
        "height": 911
      },
      "lang": "en",
      "dir": "ltr",
      "revision": "1388743329",
      "tid": "6b73a989-ec40-11f1-b2c3-06dfcd830ca7",
      "timestamp": "2026-11-29T22:01:25Z",
      "description": "Bicameral legislature of Spain",
      "description_source": "local",
      "content_urls": {
        "desktop": {
          "page": "https://en.wikipedia.org/wiki/Cortes_Generales",
          "revisions": "https://en.wikipedia.org/wiki/Cortes_Generales?action=history",
          "edit": "https://en.wikipedia.org/wiki/Cortes_Generales?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:Cortes_Generales"
        },
        "mobile": {
          "page": "https://en.wikipedia.org/wiki/Cortes_Generales",
          "revisions": "https://en.wikipedia.org/wiki/Special:History/Cortes_Generales",
          "edit": "https://en.wikipedia.org/wiki/Cortes_Generales?action=edit",
          "talk": "https://en.wikipedia.org/wiki/Talk:Cortes_Generales"
        }
      },
      "extract": "The Cortes Generales, or the Spanish Parliament, is the bicameral legislature of Spain, consisting of the Congress of Deputies and the Senate.",
      "extract_html": "<p>The <b><span><span style=\"font-style:normal\">Cortes Generales</span></span></b>, or the <b>Spanish Parliament</b>, is the bicameral legislature of Spain, consisting of the Congress of Deputies and the Senate.</p>",
      "normalizedtitle": "Cortes Generales"
    }
  ],
  "story": "<!--Nov 29-->The <a rel=\"mw:WikiLink\" href=\"./People's_Party_(Spain)\" title=\"People's Party (Spain)\" id=\"mwBg\">People's Party</a>, led by <a rel=\"mw:WikiLink\" href=\"./Alberto_Núñez_Feijóo\" title=\"Alberto Núñez Feijóo\" id=\"mwBw\">Alberto Núñez Feijóo</a> <i id=\"mwCA\"></i>, wins a plurality of seats in the <a rel=\"mw:WikiLink\" href=\"./Cortes_Generales\" title=\"Cortes Generales\" id=\"mwCQ\">Cortes Generales</a> in <b id=\"mwCg\"><a rel=\"mw:WikiLink\" href=\"./2026_Spanish_general_election\" title=\"2026 Spanish general election\" id=\"mwCw\">the Spanish general election</a></b>.",
  "_sourceUrl": "https://en.wikipedia.org/api/rest_v1/feed/featured/2026/12/01",
  "_extractedAt": "2026-12-01T12:46:58.071Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~wikipedia-current-events-api/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
