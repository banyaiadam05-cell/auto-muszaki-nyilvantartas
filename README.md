# auto-muszaki-nyilvantartas
z Autó Műszaki Nyilvántartó egy webalapú nyilvántartó és flottakövető rendszer, amely egyetlen központi felületen kezeli a járművek törzsadatait, tulajdonosi kapcsolatait, műszaki vizsgáinak érvényességét és szerviztörténetét.



auto-muszaki-nyilvantarto/
├── docs/
│   ├── requirements.md
│   ├── architecture/
│   │   ├── use-case.drawio / use-case.png
│   │   ├── sequence.drawio / sequence.png
│   │   ├── class.drawio / class.png
│   │   └── adr/
│   │       └── 0001-technologia-es-architektura.md
│   └── design/
│       ├── business-rules.md
│       ├── erd.drawio / erd.png
│       ├── api-contract.md
│       ├── user-flow.md
│       └── wireframe.html
├── db/
│   └── init.sql
├── web-team/
│   ├── Dockerfile
│   └── index.html
├── src/
│   ├── app.js
│   └── domain/
│       ├── jarmuValidation.js      # A tag
│       ├── muszakiLogic.js         # B tag
│       └── szervizLogic.js         # C tag
├── tests/
│   ├── jarmuValidation.test.js     # A tag
│   ├── muszakiLogic.test.js        # B tag
│   └── szervizLogic.test.js        # C tag
├── Dockerfile
├── docker-compose.yml
└── package.json
