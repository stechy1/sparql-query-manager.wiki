Veškerá data aplikace se ukládají do LocalStorage prohlížeče.

Ukládá se:
* kolekce dotazů
* kolekce výsledků dotazů
* nastavení aplikace
* poslední výsledek dotazu
* řazení a filtrování dotazů

# Kolekce dotazů
V kódu níže je vidět rozhraní, které reprezentuje jeden uložený dotaz
```
interface QueryStorageEntry {
  _id: string;
  _name: string;
  _description: string;
  _tags: string[];
  _endpoint: string;
  _content: string;
  _params: string[];
  _created: number;
  _lastRun: number;
  _runCount: number;
}
```
Ve výsledku jsou dotazy "serializovány" do textového řetězce, za pomoci metody `JSON.stringify()`:
```
[
  {
    "_id": "_r8t8w8het",
    "_name": "sparql.ub.uib.no",
    "_endpoint": "http://sparql.ub.uib.no/wab/query",
    "_tags": [
      "testovaci"
    ],
    "_content": "prefix owl: <http://www.w3.org/2002/07/owl#>\nprefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>\n\nSELECT DISTINCT ?class ?label ?description\nWHERE {\n  GRAPH ?g {\n    ?class a owl:Class.\n    OPTIONAL { ?class rdfs:label ?label}\n    OPTIONAL { ?class rdfs:comment ?description}\n  }\n}\nLIMIT 25",
    "_params": {},
    "_description": "",
    "_created": 1557908738235,
    "_lastRun": 1558537712058,
    "_runCount": 22
  }
]
```

# Kolekce výsledků dotazů
V kódu níže je vidět rozhraní, které reprezentuje jeden výsledek dotazu:
```
interface QueryResultStorageEntry {
  _id: string;
  _name: string;
  _content: string;
  _result: string;
  _params: {};
  _resultState: ResultState;
  _dateOfRun: number;
  _runLength: number;
  _countOfSelect: number;
  _countOfConstruct: number;
  _format: number;
}
```

Výsledky jsou opět serializovány pomocí metody `JSON.stringify()`:
```
[
  {
    "_id": "_r8t8w8het",
    "_name": "sparql.ub.uib.no",
    "_content": "prefix owl: <http://www.w3.org/2002/07/owl#>\nprefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>\n\nSELECT DISTINCT ?class ?label ?description\nWHERE {\n  GRAPH ?g {\n    ?class a owl:Class.\n    OPTIONAL { ?class rdfs:label ?label}\n    OPTIONAL { ?class rdfs:comment ?description}\n  }\n}\nLIMIT 25",
    "_result": "Unknown Error",
    "_params": {},
    "_resultState": 1,
    "_dateOfRun": 1558537712085,
    "_runLength": 27,
    "_countOfSelect": 0,
    "_countOfConstruct": 0,
    "_format": "JSON"
  }
]
```

# Nastavení aplikace
V kódu níže je vidět rozhraní reprezentující nastavení aplikace:
```
interface Settings {
  suffix: string;
  serverTimeout: number;
  useSaveDelay: boolean;
  saveDelay: number;
  queryResultTimeFormat: TimeFormat;
  queryParameterFormat: QueryParameterFormat;
}

interface QueryParameterFormat {
  prefix: string;
  suffixIsPrefix: boolean;
  suffix: string;
}
```

Nastavení ja serializováno metodou `JSON.stringify()`:
```
{
  "suffix": " - (Duplicated)",
  "serverTimeout": 5000,
  "useFirebase": true,
  "firebaseCredentials": "{}",
  "useSaveDelay": true,
  "saveDelay": 250,
  "queryResultTimeFormat": {
    "showHours": false,
    "showMinutes": false,
    "showSeconds": true,
    "showMiliseconds": true
  },
  "queryParameterFormat": {
    "prefix": "$",
    "suffixIsPrefix": true,
    "suffix": "$"
  }
}
```

# Řazení a filtrování dotazů (na hlavní stránce)
//TODO dodělat