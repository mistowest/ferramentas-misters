# 🧠 INTELLIGENCE STACK — Multi-Domain Intelligence Ecosystem (v3.2)

> Compêndio consolidado de **+1100 ferramentas, APIs, plataformas, datasets e bots** reais para inteligência moderna multi-domínio, cobrindo **40 países** em toolkits específicos.
>
> Organizado por **disciplina de inteligência** (Intelligence Discipline), com classificação clara de licenciamento, presença de API e categoria operacional.
>
> 🔄 **v3.2 changelog** (atual): **🩺 Health Check** — 1151 URLs testadas automaticamente. Correção de 7 URLs confirmadamente erradas/mortas (OSRFramework, ExifLooter, certstream-server, Geogramint, CipherTrace, Ama Llulla, Dominion.AFRICA). 26 URLs marcadas para revalidação manual. Adicionada seção 🩺 HEALTH CHECK com metodologia e instruções para verificação periódica.
>
> 🔄 **v3.1 changelog**: integração da série **OSINT World Series** da UNISHKA Research Service — 40 países com toolkits específicos (registros corporativos, cadastros, judiciário, mídia, fact-checkers locais). +340 ferramentas país-específicas. Cobertura: SA, EU, Asia, Africa, Oceania.
>
> 🔄 **v3 changelog**: adicionadas disciplinas **HUMINT**, **MEDINT**, **BRINT** (Brand/DRP), **DISINT** (Disinformation/FIMI), **LOGINT** (Supply chain/Logistics), **LINGINT** (Linguistic/NLP), **TRVINT** (Travel intelligence), **DATAINT** (Data engineering layer). Expansão do FININT com tracking de mercadorias (TradeView, Vizion, Project44), addition de Hamilton 2.0, EUvsDisinfo, OSoMe, InVID/WeVerify e ZeroFox/Group-IB.
>
> 🔄 **v2 changelog** (anterior): adicionadas disciplinas MASINT e DARKINT; integradas fontes `rawfilejson/awesome-osint-arsenal` (1100+ tools), `elementalsouls/Claude-OSINT` (offensive tradecraft), `public-apis/public-apis`; expansão de bots Telegram, AI-OSINT, IoT camera search, forensics, hardware hacking, operating systems, learning resources e 40 repos de developer toolkit.

---

## 📜 ÍNDICE

### 🌐 Disciplinas Clássicas (digital-native)
1. [Convenções e Legenda](#-convenções-e-legenda)
2. [Taxonomia das Disciplinas (INTs)](#-taxonomia-das-disciplinas-ints)
3. [OSINT — Open Source Intelligence](#-1-osint--open-source-intelligence)
4. [CYBINT — Cyber / Internet Infrastructure Intelligence](#-2-cybint--cyber--internet-infrastructure-intelligence)
5. [GEOINT / VISINT — Geospatial & Visual Intelligence](#-3-geoint--visint--geospatial--visual-intelligence)
6. [ENVINT — Environmental Intelligence](#-4-envint--environmental-intelligence)
7. [AGRINT — Agricultural Intelligence](#-5-agrint--agricultural-intelligence)
8. [FININT — Financial Intelligence](#-6-finint--financial-intelligence)
9. [IDINT — Identity Intelligence](#-7-idint--identity-intelligence)
10. [SOCMINT — Social Media Intelligence](#-8-socmint--social-media-intelligence)
11. [TECHINT — Technical Intelligence](#-9-techint--technical-intelligence)
12. [DWINT — Dark Web Intelligence (infra/crawling)](#-10-dwint--dark-web-intelligence-infracrawling)
13. [DARKINT — Darknet Intelligence (analytical layer)](#-11-darkint--darknet-intelligence-analytical-layer-)
14. [MASINT — Measurement & Signature Intelligence](#-12-masint--measurement--signature-intelligence-)
15. [LEAKINT — Leak / Breach Intelligence](#-13-leakint--leak--breach-intelligence)
16. [SINT — Search Intelligence / Dorking](#-14-sint--search-intelligence--dorking)
17. [SIGINT — Signal Intelligence](#-15-sigint--signal-intelligence)

### 🛡️ Camadas de Operação (CTI / DFIR / Hardware / AI)
18. [CTI — Cyber Threat Intelligence Platforms](#-16-cti--cyber-threat-intelligence-platforms)
19. [DFIR — Digital Forensics & Incident Response](#-17-dfir--digital-forensics--incident-response)
20. [HARDINT — Hardware Hacking Toolkit](#-18-hardint--hardware-hacking-toolkit)
21. [AI-OSINT — AI-Powered OSINT](#-19-ai-osint--ai-powered-osint)
22. [Telegram OSINT Bots & Channels](#-20-telegram-osint-bots--channels)

### 🆕 Novas Disciplinas v3 (expansão de escopo)
23. [HUMINT — Human Intelligence (cyber/digital tradecraft) 🆕](#-26-humint--human-intelligence-cyberdigital-tradecraft-)
24. [MEDINT — Medical Intelligence 🆕](#-27-medint--medical-intelligence-)
25. [BRINT — Brand Protection & Digital Risk Protection 🆕](#-28-brint--brand-protection--digital-risk-protection-)
26. [DISINT — Disinformation, FIMI & Fact-Checking 🆕](#-29-disint--disinformation-fimi--fact-checking-)
27. [LOGINT — Logistics / Supply Chain Intelligence 🆕](#-30-logint--logistics--supply-chain-intelligence-)
28. [LINGINT — Linguistic / NLP Intelligence 🆕](#-31-lingint--linguistic--nlp-intelligence-)
29. [TRVINT — Travel & Border Intelligence 🆕](#-32-trvint--travel--border-intelligence-)
30. [DATAINT — Data Engineering for Intel Pipelines 🆕](#-33-dataint--data-engineering-for-intel-pipelines-)

### 🇧🇷 Brasil e meta-camadas
31. [PRI / BR — Public Records Intelligence (Brasil)](#-21-pri--public-records-intelligence-brasil)
32. [Operating Systems para Intel](#-22-operating-systems-para-intel)
33. [Public APIs Universe](#-23-public-apis-universe)
34. [Developer Toolkit & Self-Hosted](#-24-developer-toolkit--self-hosted)
35. [Frameworks & Curated Lists](#-25-frameworks--curated-lists)
36. [🌍 PRI-WORLD — Country-Specific OSINT Toolkits (UNISHKA)](#-34-pri-world--country-specific-osint-toolkits-)
37. [Pipeline de Referência (arquitetura)](#-pipeline-de-referência-arquitetura-)
38. [Estatísticas Finais](#-estatísticas-finais)
39. [🩺 Health Check — Verificação de Integridade 🆕](#-health-check--verificação-de-integridade-do-repo)
40. [🗺️ Roadmap Conceitual (v4+)](#-roadmap-conceitual-v4)

---

## 🔖 CONVENÇÕES E LEGENDA

| Símbolo | Significado |
|---|---|
| 🟢 | Open source / gratuito com API ou CLI |
| 🟡 | Freemium (free tier + plano pago) |
| 🔵 | Pago / Enterprise (API existente) |
| ❌ | Sem API pública (web/dataset apenas) |
| 🇧🇷 | Brasil / lusófono |
| 🛡️ | Uso defensivo / SOC / DFIR |
| ⚖️ | Atenção legal (jurisdição, ToS, LGPD/GDPR) |
| 🆕 | Novo nesta v2 |

> **Aviso ético**: Todas as ferramentas listadas devem ser usadas dentro da legalidade local, respeitando ToS das plataformas, LGPD/GDPR e direitos individuais. Nenhuma ferramenta aqui suporta invasão, acesso não autorizado, doxxing ou perseguição.

---

## 🗺️ TAXONOMIA DAS DISCIPLINAS (INTs)

```
                       ┌──────────────────────────────┐
                       │    INTELLIGENCE STACK v3     │
                       └──────────────┬───────────────┘
                                      │
   ┌──────────┬─────────────┬─────────┴────┬───────────┬──────────┬──────────┐
   │          │             │              │           │          │          │
 OSINT     CYBINT        GEOINT         FININT      SIGINT     MASINT     HUMINT 🆕
   │          │             │              │           │          │          │
   ├─SOCMINT  ├─TECHINT    ├─VISINT       ├─AML        ├─COMINT   ├─Seismic ├─Cyber HUMINT
   ├─IDINT    ├─DWINT      ├─ENVINT       ├─FX/COMMOD  ├─ELINT    ├─Acoustic├─Sock puppets
   ├─SINT     ├─DARKINT    ├─AGRINT       ├─KYC/LEI    └─RF/SDR   ├─Radar   └─OPSEC
   └─AI-OSINT ├─CTI        └─MAPINT       ├─Blockchain            └─Nuclear/Chem
              ├─LEAKINT                   ├─LOGINT 🆕
              ├─HARDINT                   └─BRINT 🆕
              ├─DFIR
              ├─DISINT 🆕
              ├─MEDINT 🆕
              ├─LINGINT 🆕
              ├─TRVINT 🆕
              └─DATAINT 🆕
```

### Diferenciações conceituais importantes

- **DWINT** vs **DARKINT**: DWINT é a **infraestrutura** de acesso/crawling (Tor, Ahmia, TorBot); DARKINT é a **camada analítica** sobre dados extraídos.
- **OSINT** vs **HUMINT**: OSINT trabalha com fontes públicas/passivas; HUMINT envolve **interação direta** (mesmo que digital, via sock puppets / personas).
- **CTI** vs **DARKINT**: CTI é o produto final (IOCs, TTPs, alertas); DARKINT é uma das fontes que alimenta CTI.
- **BRINT** vs **DRP**: Brand Intelligence é defesa proativa de marca/IP/executivos; Digital Risk Protection é o nome comercial das plataformas SaaS que entregam BRINT.
- **DISINT** vs **SOCMINT**: SOCMINT é a coleta em redes sociais; DISINT é a **análise específica** de manipulação coordenada (FIMI), bot networks e deepfakes.
- **LINGINT** vs **OSINT**: LINGINT é a camada de NLP (NER, sentiment, tradução, transliteração) que processa o conteúdo coletado por OSINT em outras línguas.
- **TRVINT** vs **HUMINT** físico: TRVINT é a inteligência **digital** sobre fluxos (visas, fronteiras, voos); HUMINT clássico envolve agentes no terreno.

---

## 🟢 1. OSINT — Open Source Intelligence

### 1.1 Frameworks gerais

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1 | [OSINT Framework](https://osintframework.com) | 🟢 | ❌ | Diretório web canônico de recursos OSINT por pivô |
| 2 | [SpiderFoot](https://github.com/smicallef/spiderfoot) | 🟢 | 🟢 | 200+ módulos, web UI, automação completa |
| 3 | [Recon-ng](https://github.com/lanmaster53/recon-ng) | 🟢 | 🟢 | Framework modular estilo Metasploit |
| 4 | [theHarvester](https://github.com/laramies/theHarvester) | 🟢 | 🟢 | Emails, subdomínios, hosts via fontes públicas |
| 5 | [BBOT](https://github.com/blacklanternsecurity/bbot) | 🟢 | 🟢 | Recon recursivo, multi-módulo, orientado a grafo |
| 6 | [Maltego CE](https://www.maltego.com) | 🟡 | 🟡 | Padrão em link analysis gráfica |
| 7 | [IntelOwl](https://github.com/intelowlproject/IntelOwl) | 🟢 | 🟢 | Gestão de threat intel em escala, REST API |
| 8 | [FinalRecon](https://github.com/thewhiteh4t/FinalRecon) | 🟢 | 🟢 | Recon web all-in-one |
| 9 | [Datasploit](https://github.com/DataSploit/datasploit) | 🟢 | 🟢 | Recon de empresas, pessoas, telefones |
| 10 | [OWASP Amass](https://github.com/owasp-amass/amass) | 🟢 | 🟢 | ASM/recon de subdomínios |
| 11 | [Photon](https://github.com/s0md3v/Photon) | 🟢 | 🟢 | Crawler OSINT veloz para extração de dados web |
| 12 | [Hunchly](https://www.hunch.ly) 🆕 | 🟡 | ❌ | OSINT web capture (Chrome extension comercial) |
| 13 | [OSRFramework (mirror)](https://github.com/Cdaprod/OSINT.osrframework) ⚠️ | 🟢 | 🟢 | Username research framework (orig. i3visio repo sequestrado em 2024-25; usar mirror) |
| 14 | [reconftw](https://github.com/six2dez/reconftw) 🆕 | 🟢 | 🟢 | Pipeline completo de recon (Six2dez) |

### 1.2 Username & profile recon

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 15 | [Sherlock](https://github.com/sherlock-project/sherlock) | 🟢 | 🟢 | Username em 400+ plataformas |
| 16 | [Maigret](https://github.com/soxoj/maigret) | 🟢 | 🟢 | Username em 3000+ sites (fork avançado do Sherlock) |
| 17 | [Blackbird](https://github.com/p1ngul1n0/blackbird) | 🟢 | 🟢 | Recon de username/email |
| 18 | [Social Analyzer](https://github.com/qeeqbox/social-analyzer) | 🟢 | 🟢 | Profile analysis 1000+ sites |
| 19 | [WhatsMyName](https://github.com/WebBreacher/WhatsMyName) | 🟢 | 🟢 | Enumeração de username (base usada por outros) |
| 20 | [CheckUserNames / KnowEm](https://checkusernames.com) | 🟡 | ❌ | Disponibilidade de username web |
| 21 | [Snoop](https://github.com/snooppr/snoop) 🆕 | 🟢 | 🟢 | Username search (Russian-focused) |
| 22 | [UserRecon](https://github.com/wishihab/userrecon) 🆕 | 🟢 | 🟢 | Bash-based username finder |
| 23 | [NExfil](https://github.com/thewhiteh4t/nexfil) 🆕 | 🟢 | 🟢 | Find profiles by username |
| 24 | [Socid-extractor](https://github.com/soxoj/socid-extractor) 🆕 | 🟢 | 🟢 | Extract info from web pages |
| 25 | [Investigo](https://github.com/tdh8316/investigo) 🆕 | 🟢 | 🟢 | Username checker (Go-based) |
| 26 | [socialscan](https://github.com/iojw/socialscan) 🆕 | 🟢 | 🟢 | Email/username availability checker |
| 27 | [Namechk](https://namechk.com) 🆕 | 🟡 | ❌ | Username & domain availability |
| 28 | [IDCrawl](https://www.idcrawl.com) 🆕 | 🟡 | ❌ | Free people search engine |
| 29 | [UserSearch](https://usersearch.com/) 🆕 | 🟡 | 🔵 | Plataforma profissional para pesquisar usernames, emails e telefones com dados públicos e premium integrados |

**Acesso ao UserSearch:** Algumas buscas de usernames dispensam conta; o acesso completo requer conta aprovada para uso profissional a partir de 18 anos, e os dados premium são pagos. A API OneQuery está incluída na assinatura para organizações autorizadas e avaliadas pelo fornecedor.

### 1.3 Email OSINT

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 30 | [Holehe](https://github.com/megadose/holehe) | 🟢 | 🟢 | Email em 120+ serviços |
| 31 | [Hunter.io](https://hunter.io) | 🟡 | 🟡 | Encontra emails em domínios |
| 32 | [Emailrep.io](https://emailrep.io) | 🟡 | 🟡 | Reputação e contexto de email |
| 33 | [Epieos](https://epieos.com) | 🟡 | 🟡 | Email/phone OSINT + correlação |
| 34 | [GHunt](https://github.com/mxrch/GHunt) | 🟢 | 🟢 | OSINT em Google Accounts |
| 35 | [Toutatis](https://github.com/megadose/toutatis) | 🟢 | 🟢 | Instagram OSINT (emails/telefones públicos) |
| 36 | [h8mail](https://github.com/khast3x/h8mail) 🆕 | 🟢 | 🟢 | Email OSINT & breach hunting |
| 37 | [EmailAnalyzer](https://github.com/keraattin/EmailAnalyzer) 🆕 | 🟢 | 🟢 | Análise de .eml suspeitos |
| 38 | [WhatMail](https://github.com/z0m31en7/WhatMail) 🆕 | 🟢 | 🟢 | CLI email header forensics |
| 39 | [MXToolbox](https://mxtoolbox.com) 🆕 | 🟡 | 🟡 | Email header analysis & DNS |
| 40 | [Phonebook.cz](https://phonebook.cz) 🆕 | 🟡 | 🟡 | Email/domain search engine |
| 41 | [Voila Norbert](https://voilanorbert.com) 🆕 | 🟡 | 🟡 | Find anyone's email |
| 42 | [Snov.io](https://snov.io) 🆕 | 🟡 | 🟡 | Email finder & verifier |
| 43 | [SimpleLogin](https://simplelogin.io) 🆕 | 🟢 | 🟢 | Email alias service (proteção) |

### 1.4 Phone OSINT

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 44 | [PhoneInfoga](https://github.com/sundowndev/phoneinfoga) | 🟢 | 🟢 | OSINT de números telefônicos |
| 45 | [Numverify](https://numverify.com) | 🟡 | 🟡 | Validação e info de números |
| 46 | [Ignorant](https://github.com/megadose/ignorant) 🆕 | 🟢 | 🟢 | Check phone registrations |
| 47 | [Truecaller](https://www.truecaller.com) 🆕 | 🟡 | ❌ | Caller ID & spam lookup |
| 48 | [Sync.me](https://sync.me) 🆕 | 🟡 | ❌ | Phone number lookup |
| 49 | [NumLookup](https://www.numlookup.com) 🆕 | 🟢 | ❌ | Free reverse phone lookup |
| 50 | [GetContact](https://getcontact.com) 🆕 | 🟡 | ❌ | Caller-name lookup (Russian/Asia focus) |

### 1.5 Document & metadata OSINT

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 51 | [FOCA](https://github.com/ElevenPaths/FOCA) | 🟢 | 🟢 | Metadata em documentos públicos |
| 52 | [Metagoofil](https://github.com/laramies/metagoofil) | 🟢 | 🟢 | Extração de metadata em massa |
| 53 | [ExifTool](https://github.com/exiftool/exiftool) | 🟢 | 🟢 | Padrão industrial de leitura EXIF |
| 54 | [ExifLooter](https://github.com/aydinnyunus/exifLooter) | 🟢 | 🟢 | EXIF + OSINT automatizado |
| 55 | [Jeffrey's Exif Viewer](http://exif.regex.info) 🆕 | 🟢 | ❌ | Online EXIF reader |
| 56 | [CyberChef](https://gchq.github.io/CyberChef) 🆕 | 🟢 | 🟢 | "Swiss army knife" para análise (GCHQ) |

### 1.6 Archive / historical

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 57 | [Wayback Machine](https://web.archive.org) | 🟢 | 🟢 | Arquivo histórico (Internet Archive) |
| 58 | [Archive.today](https://archive.ph) | 🟢 | ❌ | Snapshots permanentes |
| 59 | [CommonCrawl](https://commoncrawl.org) | 🟢 | 🟢 | Petabytes de crawl da web abertos |
| 60 | [DocumentCloud](https://documentcloud.org) 🆕 | 🟢 | 🟢 | Public document research |
| 61 | [Vault (FBI)](https://vault.fbi.gov) 🆕 | 🟢 | ❌ | FBI electronic reading room |
| 62 | [CIA Reading Room](https://www.cia.gov/readingroom) 🆕 | 🟢 | ❌ | Declassified CIA documents |
| 63 | [NSA Declassified](https://www.nsa.gov/news-features/declassified-documents) 🆕 | 🟢 | ❌ | NSA declassified records |
| 64 | [PACER](https://pacer.uscourts.gov) 🆕 | 🟡 | 🟡 | US federal court records |
| 65 | [CourtListener](https://courtlistener.com) 🆕 | 🟢 | 🟢 | Free court opinion search |

---

## 🌐 2. CYBINT — Cyber / Internet Infrastructure Intelligence

### 2.1 Passive DNS / Subdomain enumeration

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 66 | [Subfinder](https://github.com/projectdiscovery/subfinder) | 🟢 | 🟢 | Subdomínios passivos |
| 67 | [Amass](https://github.com/owasp-amass/amass) | 🟢 | 🟢 | ASM/recon de subdomínios |
| 68 | [Sublist3r](https://github.com/aboul3la/Sublist3r) | 🟢 | 🟢 | Subdomain enumeration clássico |
| 69 | [crt.sh](https://crt.sh) | 🟢 | ❌ | Certificate Transparency search |
| 70 | [Chaos (ProjectDiscovery)](https://chaos.projectdiscovery.io) | 🟡 | 🟡 | Dataset de subdomínios |
| 71 | [DNSDumpster](https://dnsdumpster.com) | 🟢 | ❌ | Pesquisa DNS gratuita |
| 72 | [SecurityTrails](https://securitytrails.com) | 🟡 | 🟡 | Histórico DNS, WHOIS, subdomínios |
| 73 | [dnsx (ProjectDiscovery)](https://github.com/projectdiscovery/dnsx) | 🟢 | 🟢 | Resolução DNS em massa |
| 74 | [massdns](https://github.com/blechschmidt/massdns) | 🟢 | 🟢 | Resolução DNS de alta velocidade |
| 75 | [zdns (ZMap)](https://github.com/zmap/zdns) | 🟢 | 🟢 | DNS resolution escalável |
| 76 | [ICANN CZDS](https://czds.icann.org) | 🟡 | 🟡 | Zone files oficiais |
| 77 | [dnsrecon](https://github.com/darkoperator/dnsrecon) 🆕 | 🟢 | 🟢 | DNS enumeration clássico |
| 78 | [Robtex](https://robtex.com) 🆕 | 🟢 | ❌ | DNS lookup visualization |
| 79 | [ViewDNS](https://viewdns.info) 🆕 | 🟢 | ❌ | Multiple DNS tools |
| 80 | [BGP HE Toolkit](https://bgp.he.net) 🆕 | 🟢 | ❌ | BGP/ASN/IP intelligence |

### 2.2 Internet-wide scanning / device search

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 81 | [Shodan](https://www.shodan.io) | 🟡 | 🟡 | Search engine para devices |
| 82 | [Censys](https://censys.io) | 🟡 | 🟡 | IPv4 + TLS certs scan global |
| 83 | [ZoomEye](https://www.zoomeye.org) | 🟡 | 🟡 | Search engine cyberspace |
| 84 | [FOFA](https://en.fofa.info) | 🟡 | 🟡 | Cybersecurity search engine |
| 85 | [Netlas](https://netlas.io) | 🟡 | 🟡 | Internet search engine + ASM |
| 86 | [Criminal IP](https://www.criminalip.io) | 🟡 | 🟡 | CTI + scanning + risk score |
| 87 | [GreyNoise](https://www.greynoise.io) | 🟡 | 🟡 | Filtra ruído de mass scanners |
| 88 | [FullHunt](https://fullhunt.io) | 🟡 | 🟡 | Attack surface monitoring |
| 89 | [ONYPHE](https://www.onyphe.io) | 🟡 | 🟡 | Cyber defense search engine |
| 90 | [LeakIX](https://leakix.net) | 🟡 | 🟡 | Indexa servidores expostos / leaks |
| 91 | [IVRE](https://ivre.rocks) | 🟢 | 🟢 | Self-hosted equivalente a Shodan |
| 92 | [ZMap](https://github.com/zmap/zmap) | 🟢 | 🟢 | Scanner de internet em escala |
| 93 | [Masscan](https://github.com/robertdavidgraham/masscan) | 🟢 | 🟢 | Scanner de portas ultra-rápido |
| 94 | [Nmap](https://nmap.org) | 🟢 | 🟢 | Padrão industrial de scanning |
| 95 | [Naabu](https://github.com/projectdiscovery/naabu) | 🟢 | 🟢 | Port scanner em Go |
| 96 | [RustScan](https://github.com/RustScan/RustScan) | 🟢 | 🟢 | Port scanner moderno em Rust |
| 97 | [httpx (ProjectDiscovery)](https://github.com/projectdiscovery/httpx) | 🟢 | 🟢 | HTTP probing em massa |
| 98 | [scans.io](https://scans.io) | 🟢 | ❌ | Arquivo de dados de scan |
| 99 | [Rapid7 Open Data](https://opendata.rapid7.com) | 🟡 | 🟡 | Project Sonar datasets |
| 100 | [Katana](https://github.com/projectdiscovery/katana) 🆕 | 🟢 | 🟢 | Next-gen web crawler ProjectDiscovery |
| 101 | [Gobuster](https://github.com/OJ/gobuster) 🆕 | 🟢 | 🟢 | URI/DNS brute-forcer |
| 102 | [Feroxbuster](https://github.com/epi052/feroxbuster) 🆕 | 🟢 | 🟢 | Content discovery em Rust |
| 103 | [Wfuzz](https://github.com/xmendez/wfuzz) 🆕 | 🟢 | 🟢 | Web fuzzer |
| 104 | [ParamSpider](https://github.com/devanshbatham/ParamSpider) 🆕 | 🟢 | 🟢 | Parameter discovery from archives |
| 105 | [LinkFinder](https://github.com/GerbenJavado/LinkFinder) 🆕 | 🟢 | 🟢 | JS endpoint finder |
| 106 | [Web-Check](https://web-check.xyz) 🆕 | 🟢 | 🟢 | All-in-one website analysis |

### 2.3 IP / ASN / GeoIP

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 107 | [MaxMind GeoLite2](https://www.maxmind.com/en/geolite2) | 🟡 | 🟡 | Geolocalização de IP |
| 108 | [IPinfo.io](https://ipinfo.io) | 🟡 | 🟡 | IP geolocation + ASN + WHOIS |
| 109 | [Team Cymru IP-ASN](https://team-cymru.com/community-services/ip-asn-mapping) | 🟡 | 🟡 | Mapeamento ASN ↔ IP |
| 110 | [AbuseIPDB](https://www.abuseipdb.com) | 🟡 | 🟡 | Reputação de IP |
| 111 | [Spamhaus DROP](https://www.spamhaus.org/drop/) | 🟢 | ❌ | Feed de IPs maliciosos |
| 112 | [ip-location-db (sapics)](https://github.com/sapics/ip-location-db) | 🟢 | 🟢 | Dataset GeoIP open source |
| 113 | [Tor Exit Nodes DB](https://github.com/SecOps-Institute/Tor-IP-Addresses) | 🟢 | 🟢 | Dataset de exit nodes Tor |
| 114 | [DB-IP](https://db-ip.com) 🆕 | 🟡 | 🟡 | IP geolocation database |
| 115 | [IP-API](http://ip-api.com) 🆕 | 🟢 | 🟢 | Free IP geolocation API |

### 2.4 Certificate Transparency / TLS

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 116 | [CertStream](https://certstream.calidog.io) | 🟡 | 🟡 | WebSocket real-time CT |
| 117 | [certstream-server](https://github.com/CaliDog/certstream-server) | 🟢 | 🟢 | Self-host CertStream (Elixir) |

### 2.5 Network topology / measurement

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 118 | [RIPE Atlas](https://atlas.ripe.net) | 🟡 | 🟡 | Medições globais de rede |
| 119 | [Globalping](https://github.com/jsdelivr/globalping) | 🟡 | 🟡 | Ping/traceroute distribuído |
| 120 | [Wigle.net](https://wigle.net) | 🟡 | 🟡 | Mapeamento global de Wi-Fi |

### 2.6 Hardware / MAC

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 121 | [IEEE OUI Database](https://standards-oui.ieee.org/oui/oui.txt) | 🟢 | ❌ | Vendor lookup por MAC |
| 122 | [arp-scan](https://github.com/royhills/arp-scan) | 🟢 | 🟢 | Discovery de rede L2 |

---

## 🗺️ 3. GEOINT / VISINT — Geospatial & Visual Intelligence

### 3.1 Satélites & Earth observation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 123 | [NASA Earthdata](https://earthdata.nasa.gov) | 🟢 | 🟢 | Hub global de observação da Terra |
| 124 | [Google Earth Engine](https://earthengine.google.com) | 🟡 | 🟢 | Análise geoespacial em escala |
| 125 | [Sentinel Hub (ESA)](https://www.sentinel-hub.com) | 🟡 | 🟡 | API de imagens Sentinel |
| 126 | [Copernicus](https://www.copernicus.eu) | 🟢 | 🟢 | Programa de EO da UE |
| 127 | [Sentinel-2 AWS](https://registry.opendata.aws/sentinel-2/) | 🟢 | 🟢 | Sentinel-2 via S3 |
| 128 | [Landsat (USGS)](https://www.usgs.gov/landsat-missions) | 🟢 | 🟢 | Série Landsat 50+ anos |
| 129 | [MODIS](https://modis.gsfc.nasa.gov) | 🟢 | 🟢 | NDVI / vegetação |
| 130 | [Planet Labs](https://www.planet.com) | 🔵 | 🟡 | Imagens diárias HD |
| 131 | [Maxar](https://www.maxar.com) | 🔵 | 🟡 | Satélite comercial HD |
| 132 | [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov) 🆕 | 🟢 | 🟢 | Fire/thermal hotspots global |
| 133 | [Zoom Earth](https://zoom.earth) 🆕 | 🟢 | ❌ | Real-time satellite & weather |

### 3.2 Maps & GIS data

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 134 | [OpenStreetMap](https://www.openstreetmap.org) | 🟢 | 🟡 | Mapa mundial colaborativo |
| 135 | [Overpass API](https://overpass-api.de) | 🟢 | 🟡 | Query engine para OSM |
| 136 | [Overpass Turbo](https://overpass-turbo.eu) 🆕 | 🟢 | 🟢 | UI web para Overpass |
| 137 | [Natural Earth](https://www.naturalearthdata.com) | 🟢 | 🟢 | Dados cartográficos públicos |
| 138 | [Mapillary](https://www.mapillary.com) | 🟡 | 🟡 | Street-level imagery colaborativo |
| 139 | [KartaView](https://kartaview.org) 🆕 | 🟢 | 🟢 | Street-level alternativo (OpenStreetCam) |
| 140 | [Wikimapia](https://wikimapia.org) 🆕 | 🟢 | ❌ | Mapa colaborativo com POIs |
| 141 | [QGIS](https://www.qgis.org) | 🟢 | 🟢 | GIS desktop padrão open source |
| 142 | [PostGIS](https://postgis.net) | 🟢 | 🟢 | Extensão espacial PostgreSQL |
| 143 | [Tippecanoe](https://github.com/mapbox/tippecanoe) | 🟢 | 🟢 | Vector tiles em escala |
| 144 | [OSGeo](https://www.osgeo.org) | 🟢 | 🟢 | Fundação GIS open |
| 145 | [SunCalc](https://suncalc.org) 🆕 | 🟢 | ❌ | Sun position/time calculator (chronolocation) |
| 146 | [ShadowMap](https://shadowmap.org) 🆕 | 🟢 | ❌ | Análise de sombra para chronolocation |
| 147 | [F4map](https://demo.f4map.com) 🆕 | 🟢 | ❌ | 3D interactive world map |
| 148 | [Dual Maps](http://data.mashedworld.com/dualmaps) 🆕 | 🟢 | ❌ | Side-by-side map comparison |

### 3.3 AI-based geolocation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 149 | [PIGEON / PIGEOTTO](https://github.com/LukasHaas/PIGEON) | 🟢 | 🟢 | Modelo SOTA CVPR 2024 |
| 150 | [GeoLocSFT](https://arxiv.org/abs/2506.01277) | 🟢 | 🟢 | Fine-tuning multimodal |
| 151 | [Picarta](https://www.picarta.ai) | 🟡 | 🟡 | SaaS de geolocalização |
| 152 | [GeoSpy](https://geospy.ai) | 🟡 | 🟡 | SaaS comercial AI |
| 153 | [OpenAI CLIP](https://github.com/openai/CLIP) | 🟢 | 🟢 | Embeddings multimodais |

### 3.4 Computer vision / landmark / reverse image

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 154 | [MMDetection](https://github.com/open-mmlab/mmdetection) | 🟢 | 🟢 | Detecção de objetos |
| 155 | [Google Cloud Vision](https://cloud.google.com/vision) | 🔵 | 🟡 | Landmark + OCR + objetos |
| 156 | [FotoForensics](https://fotoforensics.com) | 🟢 | ❌ | Error Level Analysis |
| 157 | [TinEye](https://tineye.com) 🆕 | 🟡 | 🟡 | Reverse image search clássico |
| 158 | [Yandex Images](https://yandex.com/images) 🆕 | 🟢 | ❌ | Melhor reverse image para faces/cenas |
| 159 | [Google Reverse Image](https://images.google.com) 🆕 | 🟢 | ❌ | Reverse image Google |
| 160 | [InVID/WeVerify](https://www.invid-project.eu) 🆕 | 🟢 | ❌ | Video verification toolkit |
| 161 | [Forensically](https://29a.ch/photo-forensics) 🆕 | 🟢 | ❌ | Online image forensics |
| 162 | [Depix](https://github.com/beurtschipper/Depix) 🆕 | 🟢 | 🟢 | Recover pixelated text |
| 163 | [Fake Image Detector](https://www.fakeimagedetector.com) 🆕 | 🟢 | ❌ | Detecção de manipulação |
| 164 | [AI or Not](https://aiornot.com) 🆕 | 🟡 | 🟡 | Detect AI-generated images |
| 165 | [Hive Moderation](https://hivemoderation.com) 🆕 | 🟡 | 🟡 | AI content detection |
| 166 | [Illuminarty](https://illuminarty.ai) 🆕 | 🟡 | 🟡 | AI image detection |

### 3.5 Facial recognition

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 167 | [PimEyes](https://pimeyes.com) 🆕 | 🟡 | 🟡 | Face search comercial (debate ético) ⚖️ |
| 168 | [FaceCheck.ID](https://facecheck.id) 🆕 | 🟡 | 🟡 | Face recognition search engine |
| 169 | [FaceSeek](https://faceseek.online) 🆕 | 🟡 | 🟡 | AI facial recognition |
| 170 | [Search4faces](https://search4faces.com) 🆕 | 🟡 | ❌ | Face search VK/OK |
| 171 | [face_recognition (lib)](https://github.com/ageitgey/face_recognition) 🆕 | 🟢 | 🟢 | Python face recognition |
| 172 | [DeepFace](https://github.com/serengil/deepface) 🆕 | 🟢 | 🟢 | AI face analysis (idade/gênero/emoção) |

### 3.6 IP cameras / webcams

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 173 | [Insecam](http://insecam.org) 🆕 ⚖️ | 🟢 | ❌ | Diretório de câmeras inseguras (somente educacional) |
| 174 | [EarthCam](https://earthcam.com) 🆕 | 🟢 | ❌ | Public webcams |

### 3.7 Brasil-específicos

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 175 | [TerraBrasilis (INPE)](https://terrabrasilis.dpi.inpe.br) | 🟢🇧🇷 | 🟡 | Desmatamento Amazônia |
| 176 | [INPE Queimadas](https://bdqueimadas.inpe.br) | 🟢🇧🇷 | 🟡 | Hotspots de fogo |

---

## 🌳 4. ENVINT — Environmental Intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 177 | [NOAA](https://www.noaa.gov) | 🟢 | 🟡 | Dados climáticos US/global |
| 178 | [Open-Meteo](https://open-meteo.com) | 🟢 | 🟢 | Weather API gratuita global |
| 179 | [OpenWeather](https://openweathermap.org) | 🟡 | 🟡 | Weather API freemium |
| 180 | [WeatherAPI](https://www.weatherapi.com) | 🟡 | 🟡 | Histórico + previsão |
| 181 | [Visual Crossing](https://www.visualcrossing.com) | 🟡 | 🟡 | Histórico longo, ideal para agro |
| 182 | [Copernicus Climate Data Store](https://climate.copernicus.eu) | 🟢 | 🟢 | Modelos climáticos avançados |
| 183 | [Global Forest Watch](https://www.globalforestwatch.org) | 🟢 | 🟡 | Desmatamento global near real-time |
| 184 | [Verra (VCS)](https://verra.org) | 🔵 | ❌ | Registry de créditos de carbono |
| 185 | [Gold Standard](https://registry.goldstandard.org) | 🔵 | ❌ | Carbon offset registry |
| 186 | [Climate Action Reserve](https://climateactionreserve.org) | 🔵 | ❌ | Offset registry |

---

## 🌱 5. AGRINT — Agricultural Intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 187 | [SoilGrids (ISRIC)](https://soilgrids.org) | 🟢 | 🟢 | Dataset global de solos |
| 188 | [FAOSTAT](https://www.fao.org/faostat) | 🟢 | 🟢 | Estatísticas agrícolas mundiais |
| 189 | [ThingsBoard](https://thingsboard.io) | 🟢 | 🟢 | Plataforma IoT (agro) |
| 190 | [Eclipse IoT](https://www.eclipse.org/iot/) | 🟢 | 🟢 | Stack IoT open source |
| 191 | [B3](https://www.b3.com.br) | 🟡🇧🇷 | 🟡 | Commodities agrícolas BR |
| 192 | [TradingView](https://www.tradingview.com) | 🟡 | 🟡 | Análise técnica commodities |
| 193 | [USDA NASS](https://www.nass.usda.gov) | 🟢 | 🟢 | Estatísticas agrícolas EUA |
| 194 | [CONAB](https://www.conab.gov.br) | 🟢🇧🇷 | 🟡 | Safras e abastecimento Brasil |

---

## 💰 6. FININT — Financial Intelligence

### 6.1 Corporate registries / LEI / Sanctions

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 195 | [OpenCorporates](https://opencorporates.com) | 🟡 | 🟡 | Maior base aberta de empresas |
| 196 | [GLEIF](https://www.gleif.org) | 🟢 | 🟡 | Legal Entity Identifier global |
| 197 | [OpenSanctions](https://www.opensanctions.org) | 🟢 | 🟡 | Sanções e PEPs globais |
| 198 | [Aleph (OCCRP)](https://aleph.occrp.org) | 🟡 | 🟡 | Investigative database |
| 199 | [SEC EDGAR](https://sec.gov/edgar) 🆕 | 🟢 | 🟢 | US company filings |
| 200 | [Companies House UK](https://beta.companieshouse.gov.uk) 🆕 | 🟢 | 🟢 | UK company register |
| 201 | [Crunchbase](https://crunchbase.com) 🆕 | 🟡 | 🟡 | Company/startup database |
| 202 | [Owler](https://www.owler.com) 🆕 | 🟡 | 🟡 | Company intelligence |
| 203 | [ZoomInfo](https://www.zoominfo.com) 🆕 | 🔵 | 🔵 | B2B contact & company data |

### 6.2 Markets / stocks / crypto

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 204 | [Alpha Vantage](https://www.alphavantage.co) | 🟡 | 🟡 | API de ações, FX, crypto |
| 205 | [Finnhub](https://finnhub.io) | 🟡 | 🟡 | Real-time market data |
| 206 | [Tiingo](https://www.tiingo.com) | 🟡 | 🟡 | Stock market intelligence |
| 207 | [CoinGecko](https://www.coingecko.com/en/api) | 🟢 | 🟢 | Crypto API forte e gratuita |
| 208 | [CoinMarketCap](https://coinmarketcap.com/api/) | 🟡 | 🟡 | Crypto API freemium |
| 209 | [OpenFIGI](https://www.openfigi.com) | 🟢 | 🟢 | Identificador global de ativos (Bloomberg) |
| 210 | [yfinance (unofficial)](https://github.com/ranaroussi/yfinance) | 🟢 | 🟢 | Wrapper Yahoo Finance |
| 211 | [BinCheck](https://bincheck.io) 🆕 | 🟢 | 🟡 | Bank card BIN lookup |

### 6.3 Macro & central banks

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 212 | [World Bank Open Data](https://data.worldbank.org) | 🟢 | 🟢 | Dados globais econômicos |
| 213 | [IMF Data](https://www.imf.org/en/Data) | 🟡 | 🟡 | Macroeconômicos FMI |
| 214 | [BACEN Olinda](https://olinda.bcb.gov.br) | 🟢🇧🇷 | 🟢 | SELIC, câmbio, BR financial system |
| 215 | [FRED (St. Louis Fed)](https://fred.stlouisfed.org) | 🟢 | 🟢 | Dados macro EUA |
| 216 | [Eurostat](https://ec.europa.eu/eurostat) | 🟢 | 🟢 | Dados econômicos UE |

### 6.4 Blockchain analytics

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 217 | [Chainalysis](https://www.chainalysis.com) | 🔵 | 🟡 | Líder em blockchain AML |
| 218 | [Elliptic](https://www.elliptic.co) | 🔵 | 🟡 | Compliance crypto |
| 219 | [TRM Labs](https://www.trmlabs.com) | 🔵 | 🟡 | Risk & investigation crypto |
| 220 | [CipherTrace (Mastercard)](https://ciphertrace.com) ⚠️ | 🔵 | 🟡 | AML/forensics crypto — produtos Armada/Inspector/Sentry descontinuados em 03/2024 |
| 221 | [Crystal Blockchain](https://crystalblockchain.com) | 🔵 | 🟡 | Investigations |
| 222 | [Nansen](https://www.nansen.ai) | 🟡 | 🟡 | Smart money tracking |
| 223 | [Glassnode](https://glassnode.com) | 🟡 | 🟡 | On-chain analytics |
| 224 | [Dune Analytics](https://dune.com) | 🟡 | 🟡 | SQL on-chain |
| 225 | [Etherscan](https://etherscan.io) | 🟡 | 🟡 | Explorer + API Ethereum |
| 226 | [Coin Metrics](https://coinmetrics.io) | 🟡 | 🟡 | Crypto intelligence |
| 227 | [Blockchain.com Explorer](https://blockchain.com/explorer) 🆕 | 🟢 | 🟢 | BTC explorer |
| 228 | [Orbit (BTC search)](https://github.com/s0md3v/Orbit) 🆕 | 🟢 | 🟢 | Bitcoin address investigator |
| 229 | [Merkle Science](https://www.merklescience.com) 🆕 | 🔵 | 🟡 | Predictive crypto risk intelligence |
| 230 | [Crystal Intelligence](https://crystalintelligence.com) 🆕 | 🔵 | 🟡 | Investigations + compliance crypto |

### 6.5 Credit / risk

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 231 | [Serasa Experian](https://www.serasaexperian.com.br) | 🔵🇧🇷 | 🟡 | Credit bureau BR |
| 232 | [Equifax](https://www.equifax.com) | 🔵 | 🟡 | Credit bureau global |
| 233 | [Portal da Transparência](https://api.portaldatransparencia.gov.br) | 🟢🇧🇷 | 🟢 | Gastos públicos federais BR |

---

## 🧬 7. IDINT — Identity Intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 234 | [OpenRefine](https://openrefine.org) | 🟢 | 🟢 | Entity resolution + data cleaning |
| 235 | [Dedupe.io](https://github.com/dedupeio/dedupe) | 🟢 | 🟢 | ML-based entity matching |
| 236 | [Pipl](https://pipl.com) | 🔵 | 🔵 | People search engine paga |
| 237 | [Clearbit](https://clearbit.com) | 🔵 | 🔵 | B2B enrichment |
| 238 | [FullContact](https://www.fullcontact.com) | 🔵 | 🟡 | Identity enrichment |
| 239 | [Have I Been Pwned](https://haveibeenpwned.com) | 🟡 | 🟡 | Breach exposure lookup |
| 240 | [BeenVerified](https://beenverified.com) 🆕 | 🔵 | ❌ | People search & background (US) |
| 241 | [Spokeo](https://spokeo.com) 🆕 | 🔵 | ❌ | People search aggregator (US) |
| 242 | [FastPeopleSearch](https://fastpeoplesearch.com) 🆕 | 🟢 | ❌ | Free people finder (US) |
| 243 | [WebMii](https://webmii.com) 🆕 | 🟢 | ❌ | People search engine global |
| 244 | [ThatsThem](https://thatsthem.com) 🆕 | 🟢 | ❌ | Free people search (US) |
| 245 | [OSINT Industries](https://osint.industries) 🆕 | 🟡 | 🟡 | People + social media lookup |

---

## 📱 8. SOCMINT — Social Media Intelligence

### 8.1 Twitter / X

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 246 | [Tinfoleak](https://github.com/vaguileradiaz/tinfoleak) | 🟢 | 🟢 | OSINT em perfis Twitter |
| 247 | [snscrape](https://github.com/JustAnotherArchivist/snscrape) | 🟢 | 🟢 | Scraping sem API oficial |
| 248 | [Twint](https://github.com/twintproject/twint) | 🟢 | 🟢 | Scraper avançado (status: limited) |
| 249 | [Twayback](https://github.com/Mennaruuk/twayback) 🆕 | 🟢 | 🟢 | Deleted tweets finder |
| 250 | [TweetDeck / X Pro](https://pro.twitter.com) 🆕 | 🟡 | ❌ | Monitoramento de múltiplos feeds |

### 8.2 Instagram

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 251 | [Instaloader](https://github.com/instaloader/instaloader) | 🟢 | 🟢 | Download de mídia/metadata |
| 252 | [Osintgram](https://github.com/Datalux/Osintgram) | 🟢 | 🟢 | OSINT Instagram |

### 8.3 LinkedIn

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 253 | [CrossLinked](https://github.com/m8r0wn/crosslinked) | 🟢 | 🟢 | Enumeração de funcionários |
| 254 | [InSpy](https://github.com/leapsecurity/InSpy) | 🟢 | 🟢 | LinkedIn recon |
| 255 | [Lisearcher](https://lisearcher.com) 🆕 | 🟢 | ❌ | Boolean search em LinkedIn |

### 8.4 Telegram / Discord

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 256 | [Telepathy](https://github.com/jordanwildon/Telepathy) | 🟢 | 🟢 | Telegram OSINT |
| 257 | [TGStat](https://tgstat.com) | 🟡 | 🟡 | Estatísticas Telegram |
| 258 | [Discord History Tracker](https://github.com/chylex/Discord-History-Tracker) | 🟢 | 🟢 | Save Discord history |
| 259 | [Telethon](https://github.com/LonamiWebs/Telethon) 🆕 | 🟢 | 🟢 | Python Telegram API library |
| 260 | [Geogramint (ex TeleGram-OSINTer)](https://github.com/Alb-310/Geogramint) ⚠️ | 🟢 | 🟢 | Telegram nearby users/groups (archived Sep/2024) |

### 8.5 Reddit / TikTok / Facebook

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 261 | [Reddit Investigator](https://reddit-user-analyser.netlify.app) 🆕 | 🟢 | ❌ | Reddit user analysis |
| 262 | [TikTok Scraper](https://github.com/drawrowfly/tiktok-scraper) 🆕 | 🟢 | 🟢 | TikTok data extraction |
| 263 | [Who Posted What](https://whopostedwhat.com) 🆕 | 🟢 | ❌ | Facebook keyword search |
| 264 | [SocialBlade](https://socialblade.com) 🆕 | 🟡 | 🟡 | Social media analytics |

### 8.6 Social listening (comercial)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 265 | [Talkwalker](https://www.talkwalker.com) | 🔵 | 🟡 | Listening AI-powered |
| 266 | [Hootsuite Insights](https://www.hootsuite.com) | 🔵 | 🟡 | Listening + analytics |
| 267 | [Brandwatch](https://www.brandwatch.com) | 🔵 | 🟡 | Consumer intelligence |
| 268 | [Mention](https://mention.com) 🆕 | 🟡 | 🟡 | Social media monitoring |
| 269 | [Social-Searcher](https://www.social-searcher.com) 🆕 | 🟡 | 🟡 | Free real-time search |

---

## 🧠 9. TECHINT — Technical Intelligence

### 9.1 Reverse engineering

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 270 | [Ghidra (NSA)](https://ghidra-sre.org) | 🟢 | 🟢 | Suite de RE liberada pela NSA |
| 271 | [Radare2 / Rizin](https://github.com/rizinorg/rizin) | 🟢 | 🟢 | Framework de análise de binários |
| 272 | [Cutter](https://github.com/rizinorg/cutter) | 🟢 | 🟢 | GUI para Rizin |
| 273 | [Binary Ninja](https://binary.ninja) | 🔵 | 🟡 | RE comercial |
| 274 | [IDA Free](https://hex-rays.com/ida-free) | 🟡 | ❌ | Disassembler clássico |
| 275 | [jadx](https://github.com/skylot/jadx) 🆕 | 🟢 | 🟢 | Android APK decompiler GUI |
| 276 | [apktool](https://ibotpeaches.github.io/Apktool/) 🆕 | 🟢 | 🟢 | Android APK reverse engineering |
| 277 | [Frida](https://frida.re) 🆕 | 🟢 | 🟢 | Dynamic instrumentation |
| 278 | [Objection](https://github.com/sensepost/objection) 🆕 | 🟢 | 🟢 | Runtime mobile exploration |
| 279 | [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) 🆕 | 🟢 | 🟢 | Mobile security framework |

### 9.2 Vulnerability intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 280 | [NVD (NIST)](https://nvd.nist.gov) | 🟢 | 🟢 | Base oficial de CVEs |
| 281 | [MITRE CVE](https://cve.mitre.org) | 🟢 | 🟡 | Identificadores |
| 282 | [CVE List V5](https://github.com/CVEProject/cvelistV5) | 🟢 | 🟢 | Dataset CVE em JSON |
| 283 | [Nuclei + Templates](https://github.com/projectdiscovery/nuclei-templates) | 🟢 | 🟢 | Scanner template-based |
| 284 | [Vulners](https://vulners.com) | 🟡 | 🟡 | Vulnerability DB com API |
| 285 | [Exploit-DB](https://www.exploit-db.com) | 🟢 | ❌ | Repositório de exploits |
| 286 | [MITRE ATT&CK](https://attack.mitre.org) | 🟢 | 🟢 | Framework de táticas/técnicas |
| 287 | [Packet Storm](https://packetstormsecurity.com) 🆕 | 🟢 | ❌ | Old-school vulnerability/exploit repo |

### 9.3 Security frameworks

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 288 | [Metasploit](https://github.com/rapid7/metasploit-framework) | 🟢 | 🟢 | Framework de research em segurança |
| 289 | [OpenVAS / Greenbone](https://www.greenbone.net) | 🟢 | 🟢 | Vulnerability scanning open |
| 290 | [Nessus](https://www.tenable.com/products/nessus) | 🔵 | 🟡 | Vuln scanner enterprise |
| 291 | [Tsunami](https://github.com/google/tsunami-security-scanner) | 🟢 | 🟢 | Google network scanner |
| 292 | [Burp Suite](https://portswigger.net/burp) 🆕 | 🟡 | 🟡 | Web app security testing |
| 293 | [OWASP ZAP](https://zaproxy.org) 🆕 | 🟢 | 🟢 | Web app scanner open source |
| 294 | [SQLMap](https://github.com/sqlmapproject/sqlmap) 🆕 | 🟢 | 🟢 | SQL injection automation |
| 295 | [Nikto](https://github.com/sullo/nikto) 🆕 | 🟢 | 🟢 | Web server vulnerability scanner |
| 296 | [WPScan](https://github.com/wpscanteam/wpscan) 🆕 | 🟢 | 🟢 | WordPress vulnerability scanner |

### 9.4 Firmware

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 297 | [Binwalk](https://github.com/ReFirmLabs/binwalk) | 🟢 | 🟢 | Análise/extração de firmware |
| 298 | [Firmwalker](https://github.com/craigz28/firmwalker) | 🟢 | 🟢 | Recon em Linux embedded |
| 299 | [Firmadyne](https://github.com/firmadyne/firmadyne) | 🟢 | 🟢 | Emulação de firmware |

---

## 🌑 10. DWINT — Dark Web Intelligence (infra/crawling)

> A camada de **infra & coleta** do darknet.

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 300 | [Tor Project](https://www.torproject.org) | 🟢 | 🟢 | Rede de anonimato (infra) |
| 301 | [Ahmia](https://ahmia.fi) | 🟢 | 🟡 | Search engine onion |
| 302 | [TorBot (OWASP)](https://github.com/DedSecInside/TorBot) | 🟢 | 🟢 | Dark web crawler |
| 303 | [OnionSearch](https://github.com/megadose/OnionSearch) | 🟢 | 🟢 | Agregador de motores onion |
| 304 | [OnionScan](https://github.com/s-rah/onionscan) | 🟢 | 🟢 | Análise de serviços onion |
| 305 | [Dark.fail](https://dark.fail) 🆕 | 🟢 | ❌ | Verified dark web link directory |
| 306 | [Torch](http://xmh57jrknzkhv6y3ls3ubitzfqnkrwxhopf5aygthi7d6rplyvk3noyd.onion) 🆕 | 🟢 | ❌ | Onion-only oldest search engine |
| 307 | [Haystak](http://haystak5njsmn2hqkewecpaxetahtwhsbsa64jom2k22z5afxhnpxfid.onion) 🆕 | 🟢 | ❌ | Dark web search with filtering |
| 308 | [DarkSearch](https://darksearch.io) 🆕 | 🟡 | 🟡 | Dark web search API |
| 309 | [Tails OS](https://tails.boum.org) 🆕 | 🟢 | ❌ | Amnesic live OS para acesso seguro |
| 310 | [Whonix](https://whonix.org) 🆕 | 🟢 | ❌ | Anonymous OS via Tor |
| 311 | [OnionShare](https://onionshare.org) 🆕 | 🟢 | 🟢 | Anonymous file sharing |

---

## 🔍 11. DARKINT — Darknet Intelligence (analytical layer) 🆕

> A camada **analítica e correlacional** sobre dados extraídos do darknet, deep web e canais adjacentes (Telegram, IRC, paste sites). Foco em produção de inteligência acionável.

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 312 | [DarkOwl Vision](https://www.darkowl.com) | 🔵 | 🟡 | Maior dataset comercial DW; pioneiro do termo DARKINT™ |
| 313 | [Flashpoint](https://flashpoint.io) | 🔵 | 🟡 | Threat intelligence + DW + private channels |
| 314 | [Recorded Future](https://www.recordedfuture.com) | 🔵 | 🟡 | Plataforma CTI/DW de referência enterprise |
| 315 | [Digital Shadows / SearchLight](https://www.reliaquest.com/digital-risk-protection) | 🔵 | 🟡 | Digital risk protection |
| 316 | [ZeroFox](https://www.zerofox.com) | 🔵 | 🟡 | External threat platform |
| 317 | [Cybersixgill](https://cybersixgill.com) | 🔵 | 🟡 | Underground threat intelligence |
| 318 | [Searchlight Cyber](https://www.slcyber.io) | 🔵 | 🟡 | Dark web investigation platform |
| 319 | [KELA](https://www.kelacyber.com) | 🔵 | 🟡 | Cybercrime threat intelligence |
| 320 | [Sixgill](https://cybersixgill.com) | 🔵 | 🟡 | DW + deep web monitoring |
| 321 | [Hudson Rock Cavalier](https://www.hudsonrock.com) | 🟡 | 🟡 | Infostealer intelligence (free tier forte) |
| 322 | [SOCRadar](https://socradar.io) 🆕 | 🟡 | 🟡 | DW + threat intel + brand protection |
| 323 | [Constella Intelligence](https://constella.ai) 🆕 | 🔵 | 🟡 | Identity + DW exposure |
| 324 | [Dark Web Informer](https://darkwebinformer.com) 🆕 | 🟡 | ❌ | Threat actor tracking journalism |
| 325 | [Threat Actor Usernames Scrape](https://github.com/) 🆕 | 🟢 | 🟢 | 650k+ usernames scraped de cybercrime sources |
| 326 | [Telegram Channel monitors (TGStat / Telemetr)](https://tgstat.com) 🆕 | 🟡 | 🟡 | Adjacent-network monitoring |

---

## 📡 12. MASINT — Measurement & Signature Intelligence 🆕

> Inteligência derivada de **assinaturas físicas distintivas** (sísmica, acústica, radar, infravermelho, eletromagnética, nuclear, química). Por natureza muito do MASINT clássico está em sistemas classificados; aqui listamos camadas **abertas / comerciais** equivalentes funcionalmente.

### 12.1 Sismologia / Geofísica

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 327 | [USGS Earthquake API (FDSN)](https://earthquake.usgs.gov/fdsnws/event/1/) | 🟢 | 🟢 | API oficial de eventos sísmicos (GeoJSON/QuakeML) |
| 328 | [IRIS DMC](http://service.iris.edu) | 🟢 | 🟢 | Incorporated Research Institutions for Seismology — formas de onda globais |
| 329 | [EMSC-CSEM](https://www.emsc-csem.org) | 🟢 | 🟡 | Centro Sismológico Euro-Mediterrâneo |
| 330 | [ObsPy](https://github.com/obspy/obspy) | 🟢 | 🟢 | Framework Python para sismologia |
| 331 | [Raspberry Shake](https://raspberryshake.org) | 🟡 | 🟡 | Sismógrafo pessoal IoT + rede global |
| 332 | [GEOFON](https://geofon.gfz-potsdam.de) | 🟢 | 🟢 | Rede sísmica global GFZ Potsdam |
| 333 | [CTBTO IMS](https://www.ctbto.org/our-work/ims-map) | ❌ | ❌ | International Monitoring System (50 sismo + 60 infrasom + 80 radionuclide) |
| 334 | [USGS ShakeMap](https://earthquake.usgs.gov/data/shakemap/) | 🟢 | 🟢 | Mapas de intensidade sísmica |

### 12.2 Infrassom / Atmosfera

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 335 | [NASA EONET](https://eonet.gsfc.nasa.gov) | 🟢 | 🟢 | Earth Observatory Natural Event Tracker |
| 336 | [NOAA SWPC](https://www.swpc.noaa.gov) | 🟢 | 🟢 | Space Weather Prediction Center |
| 337 | [Lightning Maps (Blitzortung)](https://www.lightningmaps.org) | 🟢 | 🟢 | Rede global crowdsourced de raios |

### 12.3 Radar / ADS-B / AIS (overlap com SIGINT)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 338 | [ADS-B Exchange](https://www.adsbexchange.com) | 🟡 | 🟡 | Tracking de aeronaves crowdsourced (não filtrado) |
| 339 | [OpenSky Network](https://opensky-network.org) | 🟢 | 🟢 | Rede acadêmica de ADS-B aberta |
| 340 | [Flightradar24](https://www.flightradar24.com) | 🟡 | 🟡 | Tracking comercial |
| 341 | [MarineTraffic](https://www.marinetraffic.com) | 🟡 | 🟡 | AIS / tracking marítimo |
| 342 | [VesselFinder](https://www.vesselfinder.com) | 🟡 | 🟡 | AIS alternativo |

### 12.4 Radiação / Detecção nuclear

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 343 | [Safecast](https://safecast.org) | 🟢 | 🟢 | Rede global crowdsourced de radiação |
| 344 | [GMC Geiger Counter Network](https://gmcmap.com) | 🟢 | 🟡 | Rede global de geigers |
| 345 | [NETC.com (US radnet)](https://netc.com) | 🟢 | ❌ | Monitoramento US de radiação |

### 12.5 Hiperespectral / EO MASINT

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 346 | [NASA AVIRIS](https://aviris.jpl.nasa.gov) | 🟢 | 🟡 | Airborne Visible/Infrared Imaging Spectrometer |
| 347 | [EnMAP (DLR)](https://www.enmap.org) | 🟢 | 🟡 | Sensor hiperespectral alemão |
| 348 | [PRISMA (ASI)](https://prisma.asi.it) | 🟢 | 🟡 | Hiperespectral italiano |

---

## 🩸 13. LEAKINT — Leak / Breach Intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 349 | [IntelX](https://intelx.io) | 🟡 | 🟡 | Leak / paste / onion search |
| 350 | [DeHashed](https://dehashed.com) | 🟡 | 🟡 | Breach DB search |
| 351 | [LeakCheck](https://leakcheck.io) | 🟡 | 🟡 | Email/username breach lookup |
| 352 | [SpyCloud](https://www.spycloud.com) | 🔵 | 🟡 | Credential exposure |
| 353 | [Snusbase](https://snusbase.com) | 🟡 | 🟡 | Leak search engine |
| 354 | [breach-parse](https://github.com/hmaverickadams/breach-parse) | 🟢 | 🟢 | Parser local de dumps |
| 355 | [ICIJ Offshore Leaks](https://offshoreleaks.icij.org) | 🟢 | ❌ | Panama/Paradise Papers |
| 356 | [OCCRP Aleph](https://data.occrp.org) | 🟡 | 🟡 | Investigative dataset |
| 357 | [WikiLeaks](https://wikileaks.org) | 🟢 | ❌ | Documentos vazados |
| 358 | [DDoSecrets](https://ddosecrets.com) 🆕 | 🟢 | ❌ | Distributed Denial of Secrets |
| 359 | [Cryptome](https://cryptome.org) 🆕 | 🟢 | ❌ | Documents archive desde 1996 |
| 360 | [The Intercept](https://theintercept.com) 🆕 | 🟢 | ❌ | Investigative journalism |
| 361 | [SecureDrop](https://securedrop.org) 🆕 | 🟢 | 🟢 | Whistleblower submission system |
| 362 | [GlobaLeaks](https://globaleaks.org) 🆕 | 🟢 | 🟢 | Open-source whistleblowing framework |
| 363 | [BreachDirectory](https://breachdirectory.org) 🆕 | 🟢 | ❌ | Free breach search |
| 364 | [LeakPeek](https://leakpeek.com) 🆕 | 🟡 | 🟡 | Leaked database search |
| 365 | [XposedOrNot](https://xposedornot.com) 🆕 | 🟢 | ❌ | Breach exposure check free |
| 366 | [CheckLeaked](https://checkleaked.cc) 🆕 | 🟡 | 🟡 | 15B+ accounts breach search |

---

## 🔎 14. SINT — Search Intelligence / Dorking

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 367 | [SerpAPI](https://serpapi.com) | 🟡 | 🟡 | SERP scraping multi-engine |
| 368 | [Serper](https://serper.dev) | 🟡 | 🟡 | Google search API alternativa |
| 369 | [Brave Search API](https://brave.com/search/api/) | 🟡 | 🟡 | Independente do Google |
| 370 | [Google Custom Search](https://developers.google.com/custom-search/v1) | 🟢 | 🟢 | API oficial Google (CSE) |
| 371 | [Bing Search API](https://learn.microsoft.com/en-us/bing/search-apis/) | 🟡 | 🟡 | Microsoft Search |
| 372 | [SearXNG](https://github.com/searxng/searxng) | 🟢 | 🟢 | Meta search engine self-hostable |
| 373 | [Pagodo](https://github.com/opsdisk/pagodo) | 🟢 | 🟢 | Google dork automation |
| 374 | [DorkSearch](https://dorksearch.com) | 🟡 | ❌ | UI para Google dorks |
| 375 | [Google Hacking DB](https://www.exploit-db.com/google-hacking-database) | 🟢 | ❌ | Database canônica de dorks |
| 376 | [PublicWWW](https://publicwww.com) | 🟡 | 🟡 | Source code search global |
| 377 | [Grep.app](https://grep.app) | 🟢 | ❌ | Code search em GitHub |
| 378 | [GrayHatWarfare](https://buckets.grayhatwarfare.com) | 🟡 | 🟡 | Public S3 bucket search |
| 379 | [GooFuzz](https://github.com/m3n0sd0n4ld/GooFuzz) 🆕 | 🟢 | 🟢 | Fuzz with Google dorks |
| 380 | [Yandex](https://yandex.com) 🆕 | 🟢 | ❌ | Search engine forte para OSINT |
| 381 | [Phind](https://www.phind.com) 🆕 | 🟡 | 🟡 | AI search para devs |
| 382 | [Perplexity AI](https://perplexity.ai) 🆕 | 🟡 | 🟡 | AI search com citações |

---

## 📡 15. SIGINT — Signal Intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 383 | [GNU Radio](https://www.gnuradio.org) | 🟢 | 🟢 | Framework SDR padrão |
| 384 | [SigintOS](https://sigintos.com) | 🟢 | 🟢 | Distro Linux para SIGINT |
| 385 | [iNTERCEPT](https://github.com/smittix/intercept) | 🟢 | 🟢 | Plataforma web unificada SDR |
| 386 | [GQRX](https://gqrx.dk) | 🟢 | 🟢 | SDR receiver multi-plataforma |
| 387 | [SDR#](https://airspy.com/download/) | 🟢 | ❌ | Receiver Windows clássico |
| 388 | [Universal Radio Hacker (URH)](https://github.com/jopohl/urh) | 🟢 | 🟢 | Análise/decodificação RF |
| 389 | [Multimon-NG](https://github.com/EliasOenal/multimon-ng) | 🟢 | 🟢 | Decoder protocolos digitais |
| 390 | [rtl_433](https://github.com/merbanan/rtl_433) | 🟢 | 🟢 | Decoder 200+ protocolos ISM |
| 391 | [Broadcastify](https://www.broadcastify.com) | 🟢 | 🟡 | Feeds de rádio público (US) |
| 392 | [Signal Identification Wiki](https://www.sigidwiki.com) | 🟢 | ❌ | Database de assinaturas RF |
| 393 | [Aircrack-ng](https://www.aircrack-ng.org) 🆕 | 🟢 | 🟢 | Wi-Fi security suite |
| 394 | [Kismet](https://www.kismetwireless.net) 🆕 | 🟢 | 🟢 | Wireless network detector |
| 395 | [Wireshark](https://www.wireshark.org) 🆕 | 🟢 | 🟢 | Padrão em análise de pacotes |
| 396 | [HackRF One](https://greatscottgadgets.com/hackrf/) 🆕 | 🟢 | ❌ | SDR transceiver (1MHz-6GHz) |
| 397 | [BladeRF](https://www.nuand.com/bladerf-2-0-micro/) 🆕 | 🟢 | ❌ | High-end SDR |

---

## 🛡️ 16. CTI — Cyber Threat Intelligence Platforms

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 398 | [MISP](https://misp-project.org) | 🟢 | 🟢 | Padrão para sharing de IOCs |
| 399 | [OpenCTI](https://opencti.io) | 🟢 | 🟢 | Plataforma graph-based (STIX 2.1) |
| 400 | [TheHive Project](https://thehive-project.org) | 🟢 | 🟢 | Incident response platform |
| 401 | [Cortex](https://github.com/TheHive-Project/Cortex) | 🟢 | 🟢 | Analyzer engine para TheHive |
| 402 | [Yeti](https://yeti-platform.github.io) | 🟢 | 🟢 | Threat intel knowledge base |
| 403 | [VirusTotal](https://www.virustotal.com) | 🟡 | 🟡 | Malware/URL/file scanning |
| 404 | [AlienVault OTX](https://otx.alienvault.com) | 🟢 | 🟢 | Open Threat Exchange feeds |
| 405 | [Abuse.ch](https://abuse.ch) | 🟢 | 🟢 | Feeds URL/malware abertos |
| 406 | [Pulsedive](https://pulsedive.com) | 🟡 | 🟡 | Threat intel agregada |
| 407 | [Maltrail](https://github.com/stamparm/maltrail) | 🟢 | 🟢 | Detecção tráfego malicioso |
| 408 | [ThreatCluster](https://threatcluster.io) | 🟢 | 🟡 | Aggregador de feeds CTI |
| 409 | [URLScan.io](https://urlscan.io) | 🟡 | 🟡 | Sandbox de URLs |
| 410 | [Any.run](https://any.run) | 🟡 | 🟡 | Sandbox interativa de malware |
| 411 | [MISP Galaxy](https://www.misp-galaxy.org) 🆕 | 🟢 | 🟢 | Threat actor knowledge graphs |
| 412 | [Malpedia](https://malpedia.caad.fkie.fraunhofer.de) 🆕 | 🟢 | 🟡 | Enciclopédia de famílias de malware |

---

## 🔬 17. DFIR — Digital Forensics & Incident Response 🆕

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 413 | [Autopsy](https://www.autopsy.com) | 🟢 | 🟢 | Plataforma forense de referência |
| 414 | [Volatility](https://github.com/volatilityfoundation/volatility3) | 🟢 | 🟢 | Memory forensics framework |
| 415 | [Foremost](http://foremost.sourceforge.net) | 🟢 | ❌ | File carving |
| 416 | [Bulk Extractor](https://github.com/simsong/bulk_extractor) | 🟢 | 🟢 | Extract features from images |
| 417 | [Scalpel](https://github.com/sleuthkit/scalpel) | 🟢 | 🟢 | File carving |
| 418 | [SIFT Workstation](https://digital-forensics.sans.org) | 🟢 | ❌ | SANS forensics distro |
| 419 | [REMnux](https://remnux.org) | 🟢 | ❌ | Malware analysis distro |
| 420 | [DEFT Linux](https://deftlinux.net) | 🟢 | ❌ | Forensics live CD |
| 421 | [The Sleuth Kit](https://www.sleuthkit.org) | 🟢 | 🟢 | Forensics CLI suite |
| 422 | [Plaso/log2timeline](https://github.com/log2timeline/plaso) | 🟢 | 🟢 | Timeline analysis |
| 423 | [KAPE](https://www.kroll.com/en/services/cyber-risk/incident-response-litigation-support/kroll-artifact-parser-extractor-kape) | 🟢 | ❌ | Kroll Artifact Parser |

---

## 🔧 18. HARDINT — Hardware Hacking Toolkit 🆕

> Hardware comercial usado em assessments físicos / RF / RFID / USB attacks.

| # | Device | Tipo | API | Descrição / Preço |
|---|---|---|---|---|
| 424 | [Flipper Zero](https://flipperzero.one) | 🟢 | 🟢 | Multi-tool (~$170): SubGHz/RFID/NFC/IR/iButton/GPIO |
| 425 | [Proxmark3](https://proxmark.com) | 🟢 | 🟢 | RFID/NFC pesquisa (~$60-300) |
| 426 | [Hak5 WiFi Pineapple](https://shop.hak5.org/products/wifi-pineapple) | 🔵 | 🟢 | Wi-Fi auditing (~$100-300) |
| 427 | [Hak5 USB Rubber Ducky](https://shop.hak5.org/products/usb-rubber-ducky) | 🔵 | 🟢 | Keystroke injection USB (~$80) |
| 428 | [Hak5 Bash Bunny](https://shop.hak5.org/products/bash-bunny) | 🔵 | 🟢 | USB attack platform (~$120) |
| 429 | [Hak5 LAN Turtle](https://shop.hak5.org/products/lan-turtle) | 🔵 | 🟢 | Covert network access (~$60) |
| 430 | [O.MG Cable](https://shop.hak5.org/products/o-mg-cable) | 🔵 | 🟢 | Malicious USB cable (~$120) |
| 431 | [Crazyradio PA](https://www.bitcraze.io/products/crazyradio-pa/) | 🟢 | 🟢 | 2.4GHz research dongle (~$30) |
| 432 | [RTL-SDR Blog v4](https://www.rtl-sdr.com) | 🟢 | 🟢 | SDR dongle entry-level (~$30) |
| 433 | [Alfa AWUS036ACH](https://www.alfa.com.tw) | 🟢 | ❌ | Long-range Wi-Fi adapter monitor mode (~$50) |

---

## 🤖 19. AI-OSINT — AI-Powered OSINT 🆕

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 434 | [Claude](https://claude.ai) | 🟡 | 🟡 | AI assistant (Anthropic) — uso forte em reasoning |
| 435 | [ChatGPT](https://chat.openai.com) | 🟡 | 🟡 | OpenAI's assistant |
| 436 | [Perplexity AI](https://perplexity.ai) | 🟡 | 🟡 | Search com fontes citadas |
| 437 | [Google Gemini](https://gemini.google.com) | 🟢 | 🟡 | Gemini com web search |
| 438 | [DeepSeek](https://chat.deepseek.com) | 🟢 | 🟢 | Open-source AI strong reasoning |
| 439 | [Grok](https://x.com/grok) | 🟡 | 🟡 | xAI com dados real-time do X |
| 440 | [Microsoft Copilot](https://copilot.microsoft.com) | 🟢 | 🟡 | AI com Bing integration |
| 441 | [HuggingChat](https://huggingface.co/chat) | 🟢 | 🟢 | Open-source AI chat |
| 442 | [Kimi (Moonshot)](https://kimi.moonshot.cn) | 🟢 | 🟢 | Long-context AI |
| 443 | [NotebookLM](https://notebooklm.google.com) | 🟢 | ❌ | Google document analysis AI |
| 444 | [Claude-OSINT (skills)](https://github.com/elementalsouls/Claude-OSINT) | 🟢 | 🟢 | Skills para Claude: 90+ recon modules, 48 secret regexes, 80+ dorks |
| 445 | [ReconAIzer](https://github.com/hisxo/ReconAIzer) | 🟢 | 🟢 | AI-enhanced Burp Suite extension |
| 446 | [HARPA AI](https://harpa.ai) | 🟡 | 🟡 | AI browser agent (extension) |
| 447 | [Tasklet AI](https://tasklet.ai) | 🟡 | 🟡 | AI work automation agent |
| 448 | [Open WebUI](https://github.com/open-webui/open-webui) | 🟢 | 🟢 | Self-hosted AI interface |
| 449 | [LibreChat](https://github.com/danny-avila/LibreChat) | 🟢 | 🟢 | Open-source AI chat self-host |
| 450 | [Ollama](https://github.com/ollama/ollama) | 🟢 | 🟢 | LLMs locais (Llama, Mistral, Qwen) |
| 451 | [LangChain](https://github.com/langchain-ai/langchain) | 🟢 | 🟢 | Framework para apps LLM |
| 452 | [Browser-Use](https://github.com/browser-use/browser-use) | 🟢 | 🟢 | LLM controla navegador (OSINT automation) |

---

## 📲 20. Telegram OSINT Bots & Channels 🆕

> Bots e canais ativos no ecossistema Telegram OSINT. Atenção a ToS e legalidade local. ⚖️

### 20.1 Bots úteis (não sensíveis)

| Bot | Função | Handle |
|---|---|---|
| @CreationDateBot | Data de criação de account TG | `@creationdatebot` |
| @SangMataInfo_bot | Histórico de username TG | `@SangMataInfo_bot` |
| @getcontact_real_bot | Caller ID via GetContact | `@getcontact_real_bot` |
| Sherlock Bot | Username search via TG | varia |
| Telethon library | Python API client | `pip install telethon` |

### 20.2 Canais de aprendizado

| Canal | Tema |
|---|---|
| @overbafer1 | Hacking & cybersec content |
| @overlamer1 | OSINT & hacking tutorials |
| @Social_engineering | Social engineering |
| @cyberbezopasno | Cybersecurity news & tools |
| @OSINT_group | OSINT community |
| @hackenproof | Bug bounty & hacking |

> **Nota**: bots que retornam dados pessoais de cidadãos por número/email (estilo "Eye of God", "Quick OSINT" e variantes russas) operam em zona cinza ou ilegal sob LGPD/GDPR. **Não recomendados** para uso em jurisdições com proteção de dados. ⚖️

---

## 🇧🇷 21. PRI — Public Records Intelligence (Brasil)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 453 | [Portal Dados Abertos BR](https://dados.gov.br) | 🟢🇧🇷 | 🟡 | Hub federal de open data |
| 454 | [IBGE API](https://servicodados.ibge.gov.br/api/docs) | 🟢🇧🇷 | 🟢 | Demografia, geografia, economia |
| 455 | [IBGE SIDRA](https://sidra.ibge.gov.br) | 🟢🇧🇷 | 🟢 | Sistema estatístico oficial |
| 456 | [ViaCEP](https://viacep.com.br) | 🟢🇧🇷 | 🟢 | CEP → endereço |
| 457 | [BrasilAPI](https://brasilapi.com.br) | 🟢🇧🇷 | 🟢 | CEP, CNPJ, bancos, feriados, FIPE |
| 458 | [CNPJ.ws](https://www.cnpj.ws) | 🟢🇧🇷 | 🟡 | Consulta CNPJ |
| 459 | [ReceitaWS](https://www.receitaws.com.br) | 🟡🇧🇷 | 🟡 | CNPJ via Receita Federal |
| 460 | [CNJ Dados Abertos](https://www.cnj.jus.br) | 🟡🇧🇷 | 🟡 | Open data do judiciário |
| 461 | [JusBrasil](https://www.jusbrasil.com.br) | 🟡🇧🇷 | 🔵 | Agregador processos públicos |
| 462 | [ANATEL](https://www.anatel.gov.br) | 🟢🇧🇷 | ❌ | Registros telecom |
| 463 | [TCU](https://portal.tcu.gov.br) | 🟢🇧🇷 | 🟡 | Tribunal de Contas da União |
| 464 | [Tesouro Transparente](https://www.tesourotransparente.gov.br) | 🟢🇧🇷 | 🟢 | Finanças públicas federais |
| 465 | [DETRAN APIs (variadas por UF)](https://www.gov.br/pt-br/orgaos/detrans) 🆕 | 🟡🇧🇷 | 🟡 | Veículos (por estado) |
| 466 | [INSS Meu](https://meu.inss.gov.br) 🆕 | 🟡🇧🇷 | 🟡 | Dados previdenciários do cidadão |

---

## 🐧 22. Operating Systems para Intel 🆕

| # | OS | Tipo | Foco |
|---|---|---|---|
| 467 | [Kali Linux](https://kali.org) | 🟢 | Pentest (600+ tools pré-instalados) |
| 468 | [Parrot OS](https://parrotsec.org) | 🟢 | Segurança & privacidade |
| 469 | [Tails](https://tails.boum.org) | 🟢 | Anonimato amnésico |
| 470 | [Whonix](https://whonix.org) | 🟢 | OS via Tor |
| 471 | [Qubes OS](https://qubes-os.org) | 🟢 | Segurança por compartimentalização |
| 472 | [CSI Linux](https://csilinux.com) | 🟢 | OSINT & forensics |
| 473 | [Trace Labs OSINT VM](https://tracelabs.org) | 🟢 | OSINT focado em pessoas desaparecidas |
| 474 | [BlackArch](https://blackarch.org) | 🟢 | 2800+ security tools |
| 475 | [SIFT Workstation](https://digital-forensics.sans.org) | 🟢 | SANS DFIR |
| 476 | [REMnux](https://remnux.org) | 🟢 | Malware analysis |
| 477 | [Kodachi](https://eagle-eye.digital) | 🟢 | Anti-forensic |
| 478 | [BackBox](https://backbox.org) | 🟢 | Security assessment |
| 479 | [CommandoVM](https://github.com/mandiant/commando-vm) | 🟢 | Windows pentest VM |

---

## 🌐 23. Public APIs Universe 🆕

> Diretório de APIs públicas úteis em pipelines de intel. Base: [public-apis/public-apis](https://github.com/public-apis/public-apis).

### 23.1 Meta-diretórios

| # | Recurso | Descrição |
|---|---|---|
| 480 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | Lista canônica de 1500+ APIs gratuitas |
| 481 | [publicapis.io](https://publicapis.io) | Diretório navegável |
| 482 | [APIs.guru](https://apis.guru) | OpenAPI specs collection |
| 483 | [RapidAPI Hub](https://rapidapi.com/hub) | Marketplace freemium de APIs |

### 23.2 APIs categóricas úteis em intel

| # | API | Domínio |
|---|---|---|
| 484 | [REST Countries](https://restcountries.com) | Dados geo/demográficos por país |
| 485 | [NASA API](https://api.nasa.gov) | Imagens, asteroides, EONET, APOD |
| 486 | [OpenAQ](https://openaq.org) | Qualidade do ar global |
| 487 | [Wikipedia API](https://www.mediawiki.org/wiki/API) | Conteúdo enciclopédico |
| 488 | [Wikidata SPARQL](https://query.wikidata.org) | Grafo de conhecimento estruturado |
| 489 | [Open Library API](https://openlibrary.org/developers/api) | Livros, autores, editoras |
| 490 | [arXiv API](https://info.arxiv.org/help/api/index.html) | Pesquisa acadêmica preprints |
| 491 | [PubMed API](https://www.ncbi.nlm.nih.gov/home/develop/api/) | Biomed research |
| 492 | [OpenFlights](https://openflights.org/data.php) | Aeroportos, rotas, companhias |
| 493 | [GeoNames](http://www.geonames.org/export/web-services.html) | Dados geo globais |

---

## 🧰 24. Developer Toolkit & Self-Hosted 🆕

> Repos de developer toolkit relevantes para construir/operar uma stack de intel. Curados a partir da lista de 40 repos.

### 24.1 Aprendizado & arquitetura

| # | Repo | Por que importa para intel |
|---|---|---|
| 494 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | APIs gratuitas para qualquer pipeline |
| 495 | [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | Construir suas próprias ferramentas |
| 496 | [developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) | Roadmap técnico estruturado |
| 497 | [free-programming-books](https://github.com/EbookFoundation/free-programming-books) | Conhecimento técnico open |
| 498 | [system-design-primer](https://github.com/donnemartin/system-design-primer) | Arquitetura para construir pipelines escaláveis |
| 499 | [the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | "Hacker reference book" |
| 500 | [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | Substituir SaaS por self-host |
| 501 | [the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) | Dominar shell (essencial DFIR/OSINT) |
| 502 | [project-based-learning](https://github.com/practical-tutorials/project-based-learning) | Aprender via projetos |
| 503 | [tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | CS fundamentals |
| 504 | [coding-interview-university](https://github.com/jwasham/coding-interview-university) | Self-taught CS degree |
| 505 | [you-dont-know-js](https://github.com/getify/You-Dont-Know-JS) | JS profundo (scraping/automation) |
| 506 | [javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | Algoritmos com JS |
| 507 | [30-seconds-of-code](https://github.com/30-seconds/30-seconds-of-code) | Snippets úteis |
| 508 | [gitignore](https://github.com/github/gitignore) | Templates por linguagem |

### 24.2 AI / agentes / automação

| # | Repo | Função |
|---|---|---|
| 509 | [Ollama](https://github.com/ollama/ollama) | Modelos AI locais (privacy-first) |
| 510 | [LangChain](https://github.com/langchain-ai/langchain) | Apps de IA rapidamente |
| 511 | [n8n](https://github.com/n8n-io/n8n) | Workflow automation visual |
| 512 | [Dify](https://github.com/langgenius/dify) | Construir agentes visualmente |
| 513 | [Langflow](https://github.com/langflow-ai/langflow) | Pipelines drag-and-drop |
| 514 | [Mem0](https://github.com/mem0ai/mem0) | Memory layer para agentes |
| 515 | [Browser-Use](https://github.com/browser-use/browser-use) | LLM controla browser |
| 516 | [CrewAI](https://github.com/crewAIInc/crewAI) | Equipes multiagente |
| 517 | [AutoGen (Microsoft)](https://github.com/microsoft/autogen) | Framework multiagente |
| 518 | [MetaGPT](https://github.com/geekan/MetaGPT) | Agentes como "empresa de software" |
| 519 | [LobeChat](https://github.com/lobehub/lobe-chat) | Plataforma multiagente visual |
| 520 | [HuggingFace Transformers](https://github.com/huggingface/transformers) | Base da AI moderna |
| 521 | [Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Geração de imagens local |
| 522 | [Aider](https://github.com/Aider-AI/aider) | Pair programming AI no terminal |
| 523 | [Open WebUI](https://github.com/open-webui/open-webui) | Interface ChatGPT self-host |
| 524 | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | Framework multiagente para trading |
| 525 | [MarkItDown (Microsoft)](https://github.com/microsoft/markitdown) | Converter arquivos → Markdown |
| 526 | [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | Aprender programação grátis |

---

## 📚 25. Frameworks & Curated Lists 🆕

| # | Repo | Stars / Highlight |
|---|---|---|
| 527 | [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) | 20k+ — canonical curated list |
| 528 | [rawfilejson/awesome-osint-arsenal](https://github.com/rawfilejson/awesome-osint-arsenal) | 1100+ tools em 50+ categorias |
| 529 | [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) | Skills para Claude: tradecraft estruturado offensive recon |
| 530 | [cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection) | 6k+ |
| 531 | [Astrosp/Awesome-OSINT-For-Everything](https://github.com/Astrosp/Awesome-OSINT-For-Everything) | 2k+ |
| 532 | [sinwindie/OSINT](https://github.com/sinwindie/OSINT) | 3k+ |
| 533 | [Ph055a/OSINT_Collection](https://github.com/Ph055a/OSINT_Collection) | 2k+ |
| 534 | [The-Osint-Toolbox](https://github.com/The-Osint-Toolbox) | 1k+ |
| 535 | [Jieyab89/OSINT-Cheat-sheet](https://github.com/Jieyab89/OSINT-Cheat-sheet) | 1k+ |
| 536 | [Z4nzu/hackingtool](https://github.com/Z4nzu/hackingtool) | 40k+ all-in-one |
| 537 | [Manisso/fsociety](https://github.com/Manisso/fsociety) | 10k+ |
| 538 | [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) | 55k+ wordlists |
| 539 | [trustedsec/social-engineer-toolkit](https://github.com/trustedsec/social-engineer-toolkit) | SET clássico |
| 540 | [doctorfree/osint](https://github.com/doctorfree/osint) | Curated tools + Kasm workspace |
| 541 | [intel.community resources](https://www.intelligencecareers.gov) | Recursos formais sobre INTs |
| 542 | [Bellingcat Online Toolkit](https://www.bellingcat.com/resources/) | Toolkit de jornalismo investigativo |
| 543 | [OSINT Curious Project](https://osintcurio.us) | Comunidade & training |
| 544 | [SANS OSINT](https://sans.org) | Cyber training |
| 545 | [Trace Labs](https://tracelabs.org) | OSINT para pessoas desaparecidas |
| 546 | [GIJN](https://gijn.org) | Global Investigative Journalism Network |

---

## 🕵️ 26. HUMINT — Human Intelligence (cyber/digital tradecraft) 🆕

> Inteligência derivada de **interação direta com fontes humanas**. Aqui o foco é o subcampo **cyber HUMINT** / **virtual HUMINT** — operação de personas (sock puppets) em fóruns, dark web e plataformas sociais para elicitar informação de threat actors. NÃO inclui interrogatório, recrutamento físico de fontes ou outras operações clandestinas (escopo OFF-topic para um repo técnico).

### 26.1 Persona / Sock puppet management

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 547 | [Hunchly](https://www.hunch.ly) | 🟡 | ❌ | Captura forense de evidência web (chain-of-custody) |
| 548 | [GoBuster + dorked queries](https://github.com/OJ/gobuster) | 🟢 | 🟢 | Reuso técnico para validação de persona |
| 549 | [KeePassXC](https://keepassxc.org) | 🟢 | 🟢 | Gestor de senhas — essencial para múltiplas personas |
| 550 | [SimpleLogin / AnonAddy](https://simplelogin.io) | 🟢 | 🟢 | Aliases de email para personas |
| 551 | [MySudo / Cloaked](https://mysudo.com) | 🟡 | 🟡 | Personas SaaS (números, emails, cartões virtuais) |
| 552 | [Persona Generator (Faker)](https://github.com/joke2k/faker) | 🟢 | 🟢 | Geração de dados sintéticos para legends |
| 553 | [This Person Does Not Exist](https://thispersondoesnotexist.com) | 🟢 | ❌ | GAN de rostos sintéticos (NÃO use contra plataformas que detectam GAN) |
| 554 | [Generated.Photos](https://generated.photos) | 🟡 | 🟡 | Bibliotecas de rostos sintéticos comerciais |

### 26.2 OPSEC / browser isolation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 555 | [Mullvad Browser](https://mullvad.net/en/browser) | 🟢 | ❌ | Browser hardened para reduzir fingerprinting |
| 556 | [Tor Browser](https://www.torproject.org) | 🟢 | 🟢 | Já no DWINT, mas central em vHUMINT |
| 557 | [Tails](https://tails.boum.org) | 🟢 | ❌ | OS amnésico (ya listado em OS) |
| 558 | [Whonix](https://whonix.org) | 🟢 | ❌ | OS via Tor compartmentalized |
| 559 | [Kasm Workspaces](https://www.kasmweb.com) | 🟡 | 🟡 | Remote browser isolation (RBI) |
| 560 | [WebGap / Authentic8 Silo](https://www.authentic8.com/silo) | 🔵 | 🔵 | Browser SaaS hardened para investigations |
| 561 | [GoLogin](https://gologin.com) | 🟡 | 🟡 | Anti-detect browser (multi-persona) |
| 562 | [Multilogin](https://multilogin.com) | 🔵 | 🟡 | Anti-detect browser enterprise |
| 563 | [Dolphin{anty}](https://dolphin-anty.com) | 🟡 | 🟡 | Browser anti-detect para múltiplos perfis |

### 26.3 Plataformas comerciais de Cyber HUMINT

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 564 | [Intel 471](https://intel471.com) | 🔵 | 🟡 | Plataforma referência em cyber HUMINT (adversary collection) |
| 565 | [Flashpoint](https://flashpoint.io) | 🔵 | 🟡 | Já listado em DARKINT; HUMINT layer forte |
| 566 | [SocialLinks Pro](https://sociallinks.io) | 🔵 | 🟡 | HUMINT-enabled OSINT (Maltego transforms + automation) |
| 567 | [ShadowDragon Horizon](https://shadowdragon.io) | 🔵 | 🟡 | Investigations platform com pivot HUMINT |
| 568 | [Cybersixgill](https://cybersixgill.com) | 🔵 | 🟡 | Já listado; cyber HUMINT em fóruns/chat |

### 26.4 Recursos / Tradecraft

| # | Recurso | Foco |
|---|---|---|
| 569 | [Grey Dynamics HUMINT primer](https://greydynamics.com/a-guide-to-human-intelligence-humint/) | Doutrina conceitual |
| 570 | [RDCTD HUMINT guide](https://rdctd.pro/humint-human-intelligence-tradecraft/) | Tradecraft prático |
| 571 | [Intel 471 cyber HUMINT series](https://www.intel471.com/blog/gaining-the-intelligence-advantage-with-cyber-humint-part-one) | Cyber HUMINT applied |

> ⚖️ **Caveat ético**: operações de persona contra suspects podem cair em entrapment, violação de ToS ou crime sob Marco Civil/CFAA conforme jurisdição. Em Brasil, LGPD não tem exceção para "investigador privado virtual". Validar com jurídico **antes** de operar sock puppets.

---

## 🩺 27. MEDINT — Medical Intelligence 🆕

> Inteligência sobre **fatores médicos, biomédicos, epidemiológicos e ambientais** que impactam segurança nacional, organizacional ou populacional. Inclui surveillance de surtos, capacidade médica adversária, ameaças biológicas e tracking farmacêutico.

### 27.1 Disease surveillance & outbreak monitoring

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 572 | [WHO Health Emergency Dashboard](https://extranet.who.int/publicemergency) | 🟢 | 🟡 | Dashboard oficial da OMS |
| 573 | [HealthMap](https://www.healthmap.org) | 🟢 | 🟢 | Surveillance global de surtos via news/ML |
| 574 | [ProMED-mail](https://promedmail.org) | 🟢 | ❌ | Mailing list de pre-print outbreak reporting |
| 575 | [CDC Open Data](https://data.cdc.gov) | 🟢 | 🟢 | Dados públicos do CDC US |
| 576 | [ECDC Data](https://www.ecdc.europa.eu) | 🟢 | 🟡 | European CDC dashboards e datasets |
| 577 | [Our World in Data — Health](https://ourworldindata.org/health-meta) | 🟢 | 🟢 | Datasets globais de saúde (CC-BY) |
| 578 | [GISAID](https://gisaid.org) | 🟡 | 🟡 | Compartilhamento de sequências de patógenos |
| 579 | [Nextstrain](https://nextstrain.org) | 🟢 | 🟢 | Filogenômica em tempo real de patógenos |
| 580 | [PNNL MedINT Dashboard](https://www.pnnl.gov/projects/medint) | 🟢 | ❌ | Plataforma DoE com One Health approach |
| 581 | [BlueDot](https://bluedot.global) | 🔵 | 🟡 | Disease intelligence platform (previu COVID antes do WHO) |
| 582 | [Metabiota](https://metabiota.com) | 🔵 | 🟡 | Pandemic risk analytics |

### 27.2 Dados clínicos e farmacêuticos

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 583 | [PubMed E-Utilities](https://www.ncbi.nlm.nih.gov/home/develop/api/) | 🟢 | 🟢 | API oficial PubMed/NCBI |
| 584 | [ClinicalTrials.gov API](https://clinicaltrials.gov/data-api/api) | 🟢 | 🟢 | Ensaios clínicos globais |
| 585 | [OpenFDA](https://open.fda.gov) | 🟢 | 🟢 | API FDA: drugs, adverse events, devices |
| 586 | [DailyMed API](https://dailymed.nlm.nih.gov/dailymed/services.cfm) | 🟢 | 🟢 | Bulas de medicamentos US |
| 587 | [DrugBank](https://go.drugbank.com) | 🟡 | 🟡 | Database farmacológica completa |
| 588 | [WHO ICD-11 API](https://icd.who.int/icdapi) | 🟢 | 🟢 | Classificação internacional de doenças |
| 589 | [SNOMED CT](https://www.snomed.org) | 🟡 | 🟡 | Terminologia clínica padrão |

### 27.3 Brasil / saúde pública 🇧🇷

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 590 | [DATASUS / TabNet](https://datasus.saude.gov.br) | 🟢🇧🇷 | 🟡 | Sistema brasileiro de dados em saúde |
| 591 | [InfoGripe (Fiocruz)](https://gripe.fiocruz.br) | 🟢🇧🇷 | 🟡 | Surveillance de SRAG no Brasil |
| 592 | [SINAN](https://portalsinan.saude.gov.br) | 🟢🇧🇷 | ❌ | Sistema de Agravos de Notificação |

### 27.4 Bio-surveillance / ameaças

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 593 | [BioPortal NCBO](https://bioportal.bioontology.org) | 🟢 | 🟢 | Ontologias biomédicas |
| 594 | [GBIF](https://www.gbif.org) | 🟢 | 🟢 | Global Biodiversity Information Facility |
| 595 | [Wastewater SARS-CoV-2 Network](https://biobot.io) | 🟡 | 🟡 | Wastewater epidemiology (pandemic early warning) |

---

## 🛡️ 28. BRINT — Brand Protection & Digital Risk Protection 🆕

> Inteligência defensiva sobre **abuso de marca, impersonation, phishing direcionado, IP/trademark infringement, executive impersonation, conteúdo pirata**. Operacionalizada via plataformas **DRP (Digital Risk Protection)**.

### 28.1 DRP / Brand protection enterprise

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 596 | [ZeroFox](https://www.zerofox.com) | 🔵 | 🟡 | DRP líder; 180+ plataformas monitoradas |
| 597 | [Group-IB Digital Risk Protection](https://www.group-ib.com/products/digital-risk-protection/) | 🔵 | 🟡 | Anti-phishing + IP protection + dark web |
| 598 | [Check Point Cyberint](https://cyberint.com) | 🔵 | 🟡 | DRP + External Risk Management |
| 599 | [Fortra (PhishLabs)](https://www.phishlabs.com/drp-digital-risk-protection) | 🔵 | 🟡 | Three-step DRP: collection / curation / mitigation |
| 600 | [Recorded Future Brand Intelligence](https://www.recordedfuture.com) | 🔵 | 🟡 | Já em DARKINT; layer brand específico |
| 601 | [Mandiant Digital Threat Monitoring](https://www.mandiant.com) | 🔵 | 🟡 | Google Cloud DRP enterprise |
| 602 | [EBRAND X-RAY](https://ebrand.com/digital-risk-protection/) | 🔵 | 🟡 | DRP europeu com API integration |
| 603 | [Allure Security](https://alluresecurity.com) | 🔵 | 🟡 | AI-powered takedown 15-min SLA |
| 604 | [Corsearch Zeal 2.0](https://corsearch.com/brand-protection-solutions) | 🔵 | 🟡 | AI-native + 2000+ brands protected |
| 605 | [BrandShield](https://www.brandshield.com) | 🔵 | 🟡 | Counterfeit + trademark + impersonation takedowns |
| 606 | [Red Points](https://www.redpoints.com) | 🔵 | 🟡 | Unlimited takedowns + e-commerce protection |
| 607 | [Incopro / Corsearch](https://www.corsearch.com) | 🔵 | 🟡 | IP analytics global enterprise |

### 28.2 Anti-phishing / typosquatting

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 608 | [DNSTwist](https://github.com/elceef/dnstwist) | 🟢 | 🟢 | Domain typosquatting detector OSS |
| 609 | [URLCrazy](https://github.com/urbanadventurer/urlcrazy) | 🟢 | 🟢 | Permutações de domínio |
| 610 | [Phishtank](https://phishtank.org) | 🟢 | 🟢 | Crowdsourced phishing database |
| 611 | [OpenPhish](https://openphish.com) | 🟡 | 🟡 | Phishing feed real-time |
| 612 | [Google Safe Browsing API](https://developers.google.com/safe-browsing) | 🟢 | 🟢 | Lista oficial de URLs malicious |

### 28.3 Counterfeit / e-commerce monitoring

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 613 | [MarkMonitor](https://www.markmonitor.com) | 🔵 | 🟡 | IP protection clássico (Clarivate) |
| 614 | [Smart Protection](https://smartprotection.com) | 🔵 | 🟡 | Pirataria + counterfeits |
| 615 | [Digimarc](https://www.digimarc.com) | 🔵 | 🟡 | Watermarking + IP protection |

---

## 📰 29. DISINT — Disinformation, FIMI & Fact-Checking 🆕

> Inteligência sobre **Foreign Information Manipulation and Interference (FIMI)**, disinformation campaigns, deepfakes, bot networks, coordinated inauthentic behavior (CIB) e fact-checking. Subset analítico do SOCMINT.

### 29.1 Disinfo monitoring & databases

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 616 | [EUvsDisinfo](https://euvsdisinfo.eu) | 🟢 | 🟢 | EU East StratCom — debunks pro-Kremlin desde 2015 |
| 617 | [EUvsDisinfo Dataset (CIKM '24)](https://doi.org/10.5281/zenodo.10514307) | 🟢 | 🟢 | Dataset multilíngue (42 idiomas) |
| 618 | [Hamilton 2.0 Dashboard](https://securingdemocracy.gmfus.org/hamilton-dashboard/) | 🟢 | 🟢 | Tracking real-time de propaganda russa/CN/IR |
| 619 | [GDI (Global Disinformation Index)](https://www.disinformationindex.org) | 🟢 | 🟡 | Rating de risco de domínios |
| 620 | [Bellingcat Toolkit](https://www.bellingcat.com/resources/) | 🟢 | ❌ | Toolkit canônico investigative journalism |
| 621 | [DFRLab (Atlantic Council)](https://www.atlanticcouncil.org/programs/digital-forensic-research-lab/) | 🟢 | ❌ | Digital Forensic Research Lab — research arm |
| 622 | [StopFake](https://www.stopfake.org) | 🟢 | ❌ | Ucraniano — fact-checking pro-Kremlin |
| 623 | [FactCheck.org](https://www.factcheck.org) | 🟢 | ❌ | Annenberg US fact-checking |
| 624 | [Snopes](https://www.snopes.com) | 🟢 | ❌ | Fact-checking veterano |
| 625 | [PolitiFact](https://www.politifact.com) | 🟢 | ❌ | Pulitzer-winning fact-checker |
| 626 | [Lupa (Brasil)](https://lupa.uol.com.br) | 🟢🇧🇷 | ❌ | Fact-checking BR |
| 627 | [Aos Fatos](https://www.aosfatos.org) | 🟢🇧🇷 | ❌ | Fact-checking BR |

### 29.2 Bot detection & CIB

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 628 | [Bot Sentinel](https://botsentinel.com) | 🟢 | 🟡 | ML-based bot detection Twitter/X |
| 629 | [OSoMe (Indiana University)](https://osome.iu.edu) | 🟢 | 🟢 | Observatory on Social Media — BotSlayer, Botometer |
| 630 | [Botometer X](https://botometer.osome.iu.edu) | 🟢 | 🟢 | Bot score para contas X |
| 631 | [BotSlayer](https://osome.iu.edu/tools/botslayer) | 🟢 | 🟢 | Browser extension para CIB detection |
| 632 | [FactFlow (Newtral)](https://www.newtral.es) | 🟡 | 🟡 | AI-powered Telegram disinformation tracker |
| 633 | [Junkipedia](https://www.junkipedia.org) | 🟢 | 🟡 | Tracking de problematic info ecosystem |

### 29.3 Deepfake detection

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 634 | [Deepware Scanner](https://scanner.deepware.ai) | 🟢 | 🟡 | Free deepfake video scanner |
| 635 | [Sensity AI](https://sensity.ai) | 🔵 | 🟡 | Deepfake detection enterprise |
| 636 | [Reality Defender](https://www.realitydefender.com) | 🔵 | 🟡 | Multi-modal deepfake detection |
| 637 | [Microsoft Video Authenticator](https://www.microsoft.com/en-us/ai/responsible-ai-resources) | 🔵 | ❌ | Limited-access deepfake tool |
| 638 | [Intel FakeCatcher](https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-real-time-deepfake-detector.html) | 🔵 | ❌ | 96% accuracy claim, real-time |
| 639 | [Hive AI Detection](https://hivemoderation.com) | 🟡 | 🟡 | Já listado em GEOINT — também detecta deepfake video/audio |

### 29.4 Verification toolkits

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 640 | [InVID / WeVerify](https://www.invid-project.eu) | 🟢 | ❌ | Já listado em GEOINT; verification de vídeos |
| 641 | [Google Fact Check Explorer](https://toolbox.google.com/factcheck/explorer) | 🟢 | 🟢 | Fact-check claim search |
| 642 | [ClaimReview Schema](https://www.claimreviewproject.com) | 🟢 | 🟢 | Schema.org markup para fact-checks |
| 643 | [RevEye](https://chrome.google.com/webstore/detail/reveye-reverse-image-sear/keaaclcjhehbbapnphnmpiklalfhelgf) | 🟢 | ❌ | Multi-engine reverse image |
| 644 | [Forensically](https://29a.ch/photo-forensics) | 🟢 | ❌ | Já listado; ELA + clone detection |

### 29.5 Bad Bots / news bias APIs

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 645 | [Media Bias/Fact Check API](https://mediabiasfactcheck.com) | 🟢 | 🟡 | Rating de viés político de fontes |
| 646 | [AllSides](https://www.allsides.com) | 🟢 | 🟡 | Multi-perspective news rating |
| 647 | [Ad Fontes Media](https://adfontesmedia.com) | 🟡 | 🟡 | Media Bias Chart oficial |

---

## 🚚 30. LOGINT — Logistics / Supply Chain Intelligence 🆕

> Visibilidade end-to-end de **fluxos físicos** (cargas, containers, frota, último-mile). Subset operacional do FININT que cruza com GEOINT.

### 30.1 Container & maritime tracking

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 648 | [Vizion API](https://www.vizionapi.com) | 🔵 | 🟢 | Container tracking padronizado + TradeView (57% do trade mundial) |
| 649 | [project44](https://www.project44.com) | 🔵 | 🟢 | Supply chain visibility líder |
| 650 | [FourKites](https://www.fourkites.com) | 🔵 | 🟢 | Real-time logistics tracking |
| 651 | [Shipsgo](https://shipsgo.com) | 🟡 | 🟡 | Container tracking acessível |
| 652 | [SeaRates](https://www.searates.com) | 🟡 | 🟡 | Tracking + freight rates |
| 653 | [Flexport API](https://www.flexport.com/api) | 🔵 | 🟢 | Freight forwarder com API forte |
| 654 | [Maersk Spot API](https://developer.maerskline.com) | 🔵 | 🟢 | API oficial Maersk |
| 655 | [MarineTraffic API](https://www.marinetraffic.com/en/ais-api-services) | 🟡 | 🟡 | Já listado em MASINT; vessel tracking |
| 656 | [VesselFinder API](https://www.vesselfinder.com/api) | 🟡 | 🟡 | AIS alternativo |

### 30.2 Air cargo & aviation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 657 | [FlightAware AeroAPI](https://www.flightaware.com/commercial/aeroapi/) | 🟡 | 🟡 | Flight tracking comercial |
| 658 | [OpenSky API](https://opensky-network.org/apidoc/) | 🟢 | 🟢 | Já listado em MASINT |
| 659 | [Cirium](https://www.cirium.com) | 🔵 | 🟡 | Aviation analytics enterprise |
| 660 | [Aviation Stack](https://aviationstack.com) | 🟡 | 🟡 | Freemium flight data API |

### 30.3 Parcel / last-mile carriers

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 661 | [EasyPost](https://www.easypost.com) | 🟡 | 🟡 | Multi-carrier shipping API (US-centric) |
| 662 | [Shippo](https://goshippo.com) | 🟡 | 🟡 | Shipping API freemium |
| 663 | [AfterShip](https://www.aftership.com) | 🟡 | 🟡 | Tracking + notifications 1000+ carriers |
| 664 | [17track API](https://www.17track.net) | 🟡 | 🟡 | Multi-carrier (forte em Asia/China) |
| 665 | [Trackingmore](https://www.trackingmore.com) | 🟡 | 🟡 | Multi-carrier tracking |
| 666 | [USPS Web Tools API](https://www.usps.com/business/web-tools-apis/) | 🟢 | 🟢 | API oficial USPS |
| 667 | [FedEx Developer Portal](https://developer.fedex.com) | 🟡 | 🟢 | API oficial FedEx |
| 668 | [UPS Developer APIs](https://developer.ups.com) | 🟡 | 🟢 | API oficial UPS |
| 669 | [DHL APIs](https://developer.dhl.com) | 🟡 | 🟢 | API oficial DHL |

### 30.4 Trade / customs intelligence

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 670 | [UN Comtrade API](https://comtradeplus.un.org) | 🟢 | 🟢 | Estatísticas globais de trade |
| 671 | [TradeMap (ITC)](https://www.trademap.org) | 🟢 | 🟡 | International Trade Centre data |
| 672 | [Panjiva](https://panjiva.com) | 🔵 | 🟡 | Trade intelligence + shipping records |
| 673 | [ImportGenius](https://www.importgenius.com) | 🔵 | 🟡 | US import-export records |
| 674 | [Datamyne](https://www.datamyne.com) | 🔵 | 🟡 | Global trade intelligence |
| 675 | [Comex Stat (Brasil)](https://comexstat.mdic.gov.br) | 🟢🇧🇷 | 🟢 | Comex BR — Ministério Indústria |

### 30.5 SCM / planning platforms

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 676 | [SAP IBP API](https://www.sap.com/products/scm/integrated-business-planning.html) | 🔵 | 🟢 | Integrated Business Planning |
| 677 | [Oracle SCM API](https://docs.oracle.com/en/cloud/saas/supply-chain-management) | 🔵 | 🟢 | Oracle SCM suite |
| 678 | [IBM Sterling Order Management](https://www.ibm.com/products/order-management) | 🔵 | 🟢 | Order orchestration enterprise |
| 679 | [Infor Nexus API](https://www.infor.com/products/nexus) | 🔵 | 🟢 | Multi-enterprise supply network |
| 680 | [NextBillion.ai](https://nextbillion.ai) | 🟡 | 🟢 | Logistics routing API-first |
| 681 | [Fleetbase](https://fleetbase.io) | 🟢 | 🟢 | Open-source fleet management |

---

## 🗣️ 31. LINGINT — Linguistic / NLP Intelligence 🆕

> Camada de **processamento de linguagem natural** (tradução, NER, sentiment, transliteração, topic modeling) que torna OSINT em línguas estrangeiras analisável em escala.

### 31.1 Machine translation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 682 | [DeepL API](https://www.deepl.com/pro-api) | 🟡 | 🟡 | Tradução SOTA para línguas europeias |
| 683 | [Google Translate API](https://cloud.google.com/translate) | 🔵 | 🟢 | Cobertura global de idiomas |
| 684 | [Azure Translator](https://azure.microsoft.com/en-us/products/ai-services/ai-translator) | 🔵 | 🟢 | MS multi-language API |
| 685 | [Amazon Translate](https://aws.amazon.com/translate/) | 🔵 | 🟢 | AWS MT |
| 686 | [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) | 🟢 | 🟢 | Self-host open-source MT |
| 687 | [Argos Translate](https://github.com/argosopentech/argos-translate) | 🟢 | 🟢 | Offline neural MT |
| 688 | [NLLB-200 (Meta)](https://github.com/facebookresearch/fairseq/tree/nllb) | 🟢 | 🟢 | No Language Left Behind — 200 idiomas |

### 31.2 NER / entity extraction / sentiment

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 689 | [spaCy](https://spacy.io) | 🟢 | 🟢 | NLP industrial padrão; NER + dependency |
| 690 | [Stanford NLP / Stanza](https://stanfordnlp.github.io/stanza/) | 🟢 | 🟢 | NLP acadêmico multi-language |
| 691 | [NLTK](https://www.nltk.org) | 🟢 | 🟢 | Toolkit clássico (didático mas útil) |
| 692 | [Hugging Face Transformers](https://github.com/huggingface/transformers) | 🟢 | 🟢 | Já listado; base de NLP moderno |
| 693 | [Flair (Zalando)](https://github.com/flairNLP/flair) | 🟢 | 🟢 | Deep learning NLP framework |
| 694 | [Google Cloud Natural Language API](https://cloud.google.com/natural-language) | 🔵 | 🟢 | NER + sentiment + syntax |
| 695 | [Azure Text Analytics](https://azure.microsoft.com/en-us/products/ai-services/text-analytics) | 🔵 | 🟢 | MS NLP API |
| 696 | [IBM Watson NLU](https://www.ibm.com/cloud/watson-natural-language-understanding) | 🔵 | 🟢 | NLP enterprise |
| 697 | [Amazon Comprehend](https://aws.amazon.com/comprehend/) | 🔵 | 🟢 | AWS NLP API |
| 698 | [NLP Cloud](https://nlpcloud.com) | 🟡 | 🟢 | NER API com generative models |
| 699 | [Eden AI](https://www.edenai.co) | 🟡 | 🟢 | Multi-provider NLP aggregator |
| 700 | [TextRazor](https://www.textrazor.com) | 🟡 | 🟢 | NER + linking to Wikipedia |
| 701 | [Cohere Classify/Embed](https://cohere.com) | 🟡 | 🟢 | Embeddings + classification |

### 31.3 Transliteração / scripts não-latinos

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 702 | [ICU Transliterator](https://icu.unicode.org) | 🟢 | 🟢 | Unicode-standard transliteration (RU→EN, AR→EN, etc.) |
| 703 | [Polyglot](https://github.com/aboSamoor/polyglot) | 🟢 | 🟢 | Multi-language NLP + transliteration |
| 704 | [Unidecode](https://github.com/avian2/unidecode) | 🟢 | 🟢 | ASCII transliteration genérica |

### 31.4 Topic modeling / embeddings

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 705 | [BERTopic](https://github.com/MaartenGr/BERTopic) | 🟢 | 🟢 | Topic modeling moderno (transformer-based) |
| 706 | [Gensim](https://github.com/RaRe-Technologies/gensim) | 🟢 | 🟢 | LDA, Word2Vec, FastText clássicos |
| 707 | [Sentence-Transformers](https://www.sbert.net) | 🟢 | 🟢 | Embeddings semânticos para similaridade |
| 708 | [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings) | 🟡 | 🟢 | text-embedding-3-large/small |
| 709 | [Voyage AI](https://www.voyageai.com) | 🟡 | 🟢 | Embeddings RAG-optimized |

### 31.5 OCR / scanned documents

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 710 | [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) | 🟢 | 🟢 | OCR open source padrão |
| 711 | [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | 🟢 | 🟢 | OCR moderno (CN forte) |
| 712 | [EasyOCR](https://github.com/JaidedAI/EasyOCR) | 🟢 | 🟢 | OCR PyTorch 80+ idiomas |
| 713 | [Google Vision OCR](https://cloud.google.com/vision/docs/ocr) | 🔵 | 🟢 | OCR cloud SOTA |
| 714 | [AWS Textract](https://aws.amazon.com/textract/) | 🔵 | 🟢 | OCR + form extraction |
| 715 | [Mistral OCR](https://mistral.ai/news/mistral-ocr) | 🟡 | 🟢 | OCR LLM-based (2025) |

---

## ✈️ 32. TRVINT — Travel & Border Intelligence 🆕

> Inteligência sobre **fluxos de pessoas e bens através de fronteiras**: visas, esperas, voos, hotéis, restrições.

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 716 | [US State Dept Visa Wait Times](https://travel.state.gov/content/travel/en/us-visas/visa-information-resources/wait-times.html) | 🟢 | 🟡 | Tempos de espera de visa por embaixada |
| 717 | [CBP Border Wait Times API](https://bwt.cbp.gov) | 🟢 | 🟢 | Esperas em fronteiras US-CA e US-MX |
| 718 | [FAA Airport Status](https://nasstatus.faa.gov) | 🟢 | 🟢 | Status real-time de aeroportos US |
| 719 | [Sherpa](https://www.joinsherpa.com) | 🟡 | 🟡 | Restrições de viagem + visas global |
| 720 | [IATA Travel Centre](https://www.iatatravelcentre.com) | 🟡 | 🟡 | Requisitos oficiais por país |
| 721 | [Henley Passport Index](https://www.henleyglobal.com/passport-index) | 🟢 | ❌ | Ranking de passaportes |
| 722 | [Skyscanner API](https://www.partners.skyscanner.net) | 🟡 | 🟢 | Voos / hotéis pricing |
| 723 | [Amadeus for Developers](https://developers.amadeus.com) | 🟡 | 🟢 | API de travel comercial enterprise |
| 724 | [Booking.com Affiliate API](https://developers.booking.com) | 🔵 | 🟢 | Inventory de hotéis |
| 725 | [Airbnb-scrape (não oficial)](https://github.com/topics/airbnb-scraper) | 🟢 | 🟢 | Web scraping para análise de mercado |
| 726 | [OpenSky tracking](https://opensky-network.org) | 🟢 | 🟢 | Já listado; útil para tracking individual de aircraft |
| 727 | [Frontex Risk Analysis](https://www.frontex.europa.eu) | 🟢 | ❌ | Análise de fronteiras UE (dados públicos) |

> ⚖️ **Caveat**: scraping de Airbnb, Booking ou similares **viola ToS**. Para uso comercial, sempre use APIs oficiais ou parceiros licenciados.

---

## 🔧 33. DATAINT — Data Engineering for Intel Pipelines 🆕

> A camada de **infraestrutura de dados** que sustenta qualquer pipeline de inteligência multi-domínio: ingestion, ETL, graph DB, vector DB, dashboards, orchestration.

### 33.1 ETL / orchestration

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 728 | [Apache Airflow](https://airflow.apache.org) | 🟢 | 🟢 | Workflow orchestration padrão |
| 729 | [Prefect](https://www.prefect.io) | 🟡 | 🟢 | Orchestration moderno (Python-first) |
| 730 | [Dagster](https://dagster.io) | 🟡 | 🟢 | Asset-oriented orchestration |
| 731 | [Apache NiFi](https://nifi.apache.org) | 🟢 | 🟢 | Data flow visual + ingestion |
| 732 | [dbt](https://www.getdbt.com) | 🟡 | 🟢 | SQL transformations + lineage |
| 733 | [Meltano](https://meltano.com) | 🟢 | 🟢 | Open-source ELT + plugins |
| 734 | [Singer.io](https://www.singer.io) | 🟢 | 🟢 | ETL taps/targets standard |

### 33.2 Graph databases (entity resolution)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 735 | [Neo4j](https://neo4j.com) | 🟡 | 🟢 | Graph DB padrão para link analysis |
| 736 | [Memgraph](https://memgraph.com) | 🟡 | 🟢 | Graph DB in-memory (Cypher-compatible) |
| 737 | [TigerGraph](https://www.tigergraph.com) | 🔵 | 🟢 | Graph analytics enterprise |
| 738 | [JanusGraph](https://janusgraph.org) | 🟢 | 🟢 | Distributed graph (Apache TinkerPop) |
| 739 | [ArangoDB](https://arangodb.com) | 🟢 | 🟢 | Multi-model (graph + document + KV) |
| 740 | [Apache AGE (Postgres)](https://age.apache.org) | 🟢 | 🟢 | Graph extension para Postgres |

### 33.3 Vector databases (semantic search / RAG)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 741 | [Qdrant](https://qdrant.tech) | 🟢 | 🟢 | Vector DB Rust open-source |
| 742 | [Weaviate](https://weaviate.io) | 🟢 | 🟢 | Vector DB com módulos AI |
| 743 | [Milvus](https://milvus.io) | 🟢 | 🟢 | Vector DB para escala |
| 744 | [Pinecone](https://www.pinecone.io) | 🟡 | 🟢 | Vector DB SaaS líder |
| 745 | [Chroma](https://www.trychroma.com) | 🟢 | 🟢 | Vector DB embarcado |
| 746 | [pgvector](https://github.com/pgvector/pgvector) | 🟢 | 🟢 | Vector extension para Postgres |
| 747 | [LanceDB](https://lancedb.com) | 🟢 | 🟢 | Vector DB serverless |
| 748 | [FAISS (Meta)](https://github.com/facebookresearch/faiss) | 🟢 | 🟢 | Vector similarity search lib |

### 33.4 Search & analytics engines

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 749 | [Elasticsearch](https://www.elastic.co) | 🟡 | 🟢 | Search + analytics padrão |
| 750 | [OpenSearch (AWS fork)](https://opensearch.org) | 🟢 | 🟢 | ES fork Apache 2.0 |
| 751 | [Meilisearch](https://www.meilisearch.com) | 🟢 | 🟢 | Search engine moderno fast |
| 752 | [Typesense](https://typesense.org) | 🟢 | 🟢 | Search engine alternativo |
| 753 | [Apache Solr](https://solr.apache.org) | 🟢 | 🟢 | Search clássico |

### 33.5 Dashboards & visualization

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 754 | [Grafana](https://grafana.com) | 🟢 | 🟢 | Dashboards padrão |
| 755 | [Kibana](https://www.elastic.co/kibana) | 🟡 | 🟢 | UI para Elasticsearch |
| 756 | [Apache Superset](https://superset.apache.org) | 🟢 | 🟢 | BI open-source |
| 757 | [Metabase](https://www.metabase.com) | 🟢 | 🟢 | BI fácil de usar |
| 758 | [Redash](https://redash.io) | 🟢 | 🟢 | Query + dashboards |
| 759 | [Streamlit](https://streamlit.io) | 🟢 | 🟢 | Python apps rápidos |
| 760 | [Plotly Dash](https://dash.plotly.com) | 🟢 | 🟢 | Data apps Python/R |
| 761 | [Observable](https://observablehq.com) | 🟡 | 🟢 | Reactive notebooks (D3.js) |

### 33.6 Messaging / streaming

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 762 | [Apache Kafka](https://kafka.apache.org) | 🟢 | 🟢 | Event streaming padrão |
| 763 | [Redpanda](https://redpanda.com) | 🟡 | 🟢 | Kafka-compatible em C++ |
| 764 | [NATS](https://nats.io) | 🟢 | 🟢 | Messaging leve |
| 765 | [RabbitMQ](https://www.rabbitmq.com) | 🟢 | 🟢 | Broker AMQP clássico |
| 766 | [Apache Pulsar](https://pulsar.apache.org) | 🟢 | 🟢 | Streaming + queueing |

### 33.7 Object storage / lakehouse

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 767 | [MinIO](https://min.io) | 🟢 | 🟢 | S3-compatible self-host |
| 768 | [Apache Iceberg](https://iceberg.apache.org) | 🟢 | 🟢 | Table format para lakehouse |
| 769 | [Delta Lake](https://delta.io) | 🟢 | 🟢 | Table format Databricks |
| 770 | [Apache Parquet](https://parquet.apache.org) | 🟢 | 🟢 | Columnar storage |
| 771 | [DuckDB](https://duckdb.org) | 🟢 | 🟢 | OLAP embarcado (SQL on Parquet) |

### 33.8 Web scraping / browser automation

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 772 | [Playwright](https://playwright.dev) | 🟢 | 🟢 | Browser automation moderno (MS) |
| 773 | [Puppeteer](https://pptr.dev) | 🟢 | 🟢 | Chrome control (Google) |
| 774 | [Selenium](https://www.selenium.dev) | 🟢 | 🟢 | Browser automation clássico |
| 775 | [Scrapy](https://scrapy.org) | 🟢 | 🟢 | Web scraping framework Python |
| 776 | [crawlee](https://crawlee.dev) | 🟢 | 🟢 | Scraping framework Apify |
| 777 | [Apify SDK](https://apify.com) | 🟡 | 🟢 | Scraping platform + actor SDK |
| 778 | [Bright Data](https://brightdata.com) | 🔵 | 🟢 | Proxy + scraping enterprise |
| 779 | [ScraperAPI](https://www.scraperapi.com) | 🟡 | 🟢 | Proxy rotation + headless |
| 780 | [Firecrawl](https://www.firecrawl.dev) | 🟡 | 🟢 | LLM-ready web crawler |
| 781 | [Jina Reader](https://r.jina.ai) | 🟢 | 🟢 | URL → markdown para LLM |

---

## 🌍 34. PRI-WORLD — Country-Specific OSINT Toolkits 🆕

> Esta seção catalogá **ferramentas específicas de cada país** que não fazem sentido em outras categorias globais. Foco em **registros corporativos nacionais, cadastros de imóveis, sistemas judiciais, mídia local, fact-checkers regionais, NGOs investigativas e plataformas de governo**.
>
> Os dados aqui foram compilados a partir da série **OSINT World Series** da [UNISHKA Research Service](https://unishka.com/osint-world-series/) (Aram Bawer, abawer@unishka.com) — uma iniciativa anti-corrupção sediada no Alaska que mapeia open data em ~195 países. Contribuidores chave: **Mikel Viteri** (toolkits LATAM: Venezuela, Colombia, Argentina, Peru, Brasil), **Tausif Akbar** (Bangladesh), **Clara Rodriguez Chirino** (Espanha), **David-Alex Mendelsohn** (UK).
>
> **Convenção desta seção**: cada país lista apenas as ferramentas **únicas e mais distintivas** (registros nacionais, mídia, judiciário). Ferramentas globais já cobertas em seções 1-33 (Aleph, OpenSanctions, OFAC, Wayback, OCCRP, Bellingcat, etc.) não são repetidas. Para o toolkit completo de cada país, consulte o link no cabeçalho do bloco.

### 🇧🇷 34.1 América do Sul

#### 🇧🇷 Brasil — [Toolkit completo](https://unishka.substack.com/p/osint-of-brazil)

> Cobre TUDO da seção 21 (PRI/BR) + amazon mining + dictatorship archives + PCC/CV monitoring. Por ser país-foco deste README, ver detalhamento em **seção 21**. Tools adicionais únicas dessa source:

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 782 | [OSINT Brazuca (Fellipe Matos)](https://fellipematos.github.io/osint-brazuca-mkdocs/) | 🟢🇧🇷 | ❌ | Toolkit canônico de cyber investigation BR |
| 783 | [OSINT-Tools-Brazil (bgmello)](https://github.com/bgmello/OSINT-Tools-Brazil) | 🟢🇧🇷 | 🟢 | Repositório alternativo BR tools |
| 784 | [CNV - Comissão Nacional da Verdade](http://cnv.memoriasreveladas.gov.br) | 🟢🇧🇷 | ❌ | Arquivos da ditadura militar 1964-85 |
| 785 | [Associação Fiquem Sabendo](https://fiquemsabendo.com.br) | 🟢🇧🇷 | ❌ | NGO LAI/FOI specialist BR |
| 786 | [Repórter Brasil](https://reporterbrasil.org.br) | 🟢🇧🇷 | ❌ | Trabalho escravo + Amazon |
| 787 | [Imazon](https://imazon.org.br) | 🟢🇧🇷 | 🟢 | Pesquisa de desmatamento amazônico |
| 788 | [Instituto Socioambiental (ISA)](https://www.socioambiental.org) | 🟢🇧🇷 | 🟡 | Direitos indígenas + meio ambiente |
| 789 | [RAISG Amazon Geoportal](https://atlas2020.amazoniasocioambiental.org/en) | 🟢 | 🟢 | Atlas pan-amazônico (9 países) |
| 790 | [Brasil Paralelo](https://www.brasilparalelo.com.br) / [Revista Oeste](https://revistaoeste.com) | 🔵🇧🇷 | ❌ | Mídia conservadora (monitor) |
| 791 | [Brasil 247](https://www.brasil247.com) / [CartaCapital](https://www.cartacapital.com.br) | 🟢🇧🇷 | ❌ | Mídia esquerda (monitor) |
| 792 | [AFP Factual Brazil](https://factual.afp.com) | 🟢🇧🇷 | ❌ | Fact-checking AFP |

#### 🇵🇪 Peru — [Toolkit completo](https://unishka.substack.com/p/osint-of-peru)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 793 | [SUNARP - Public Registry](https://www.gob.pe/sunarp) | 🟢🇵🇪 | ❌ | Registro de empresas + propriedade |
| 794 | [SUNAT - RUC lookup](https://www.sunat.gob.pe) | 🟢🇵🇪 | 🟡 | Tax registry de empresas |
| 795 | [RENIEC - Civil Registry](https://www.gob.pe/reniec) | 🟢🇵🇪 | ❌ | DNI / births / deaths |
| 796 | [JNE Electoral Roll](https://portal.jne.gob.pe/portal) | 🟢🇵🇪 | ❌ | Cadastro eleitoral |
| 797 | [Truth & Reconciliation Commission (CVR)](https://www.cverdad.org.pe/ingles/pagina01.php) | 🟢🇵🇪 | ❌ | Conflito interno 1980-2000 (Sendero Luminoso) |
| 798 | [IDL-Reporteros](https://www.idl-reporteros.pe) | 🟢🇵🇪 | ❌ | Investigative journalism (Gustavo Gorriti) |
| 799 | [Ojo Público](https://ojo-publico.com) | 🟢🇵🇪 | ❌ | Investigative + fact-checking |
| 800 | [Convoca](https://convoca.pe) | 🟢🇵🇪 | ❌ | Data journalism |
| 801 | [Ama Llulla](https://redamallulla.pe) ⚠️ | 🟢🇵🇪 | ❌ | Fact-checking quéchua/spanish (rede descontinuada após 2024; Ojo Biónico/La República Verificador são sucessores ativos) |
| 802 | [APRODEH](https://www.aprodeh.org.pe) / [CNDDHH](https://derechoshumanos.pe) | 🟢🇵🇪 | ❌ | Human rights NGOs PE |

#### 🇦🇷 Argentina — [Toolkit completo](https://unishka.substack.com/p/osint-of-argentina)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 803 | [Inspección General de Justicia (IGJ)](https://www.argentina.gob.ar/justicia/igj) | 🟢🇦🇷 | ❌ | Registro de SA/SRL Buenos Aires |
| 804 | [AFIP CUIT Lookup](https://lookuptax.com/docs/how-to-verify/cuit-verification-argentina) | 🟢🇦🇷 | 🟡 | Validação de contribuintes |
| 805 | [Boletín Oficial AR](https://www.boletinoficial.gob.ar) | 🟢🇦🇷 | 🟡 | Filings corporativos + tenders |
| 806 | [Padrón Electoral (CNE)](https://www.padron.gob.ar) | 🟢🇦🇷 | ❌ | Voter lookup por DNI |
| 807 | [RENAPER](https://www.argentina.gob.ar/interior/renaper) | 🟢🇦🇷 | ❌ | National ID registry |
| 808 | [Catastro Buenos Aires (ARBA)](https://www.arba.gov.ar) | 🟢🇦🇷 | ❌ | Cadastro provincial BA |
| 809 | [Poder Judicial de la Nación](https://www.pjn.gov.ar) | 🟢🇦🇷 | ❌ | Federal court case tracking |
| 810 | [CELS - Centro de Estudios Legales y Sociales](https://www.cels.org.ar) | 🟢🇦🇷 | ❌ | Human rights archives (dictadura) |
| 811 | [Chequeado](https://chequeado.com) | 🟢🇦🇷 | 🟡 | Fact-checker líder LATAM |
| 812 | [Reverso AR](https://www.reversoar.com) | 🟢🇦🇷 | ❌ | Election disinfo project |
| 813 | [CIPPEC](https://www.cippec.org) | 🟢🇦🇷 | ❌ | Top policy think tank AR |
| 814 | [Mapa de la Policía](https://mapadelapolicia.com) | 🟢🇦🇷 | ❌ | Crowdsourced map de abusos policiais BA |
| 815 | [Diario Río Negro](https://www.rionegro.com.ar) | 🟢🇦🇷 | ❌ | Conflito Mapuche (Patagonia) |

#### 🇪🇨 Ecuador — [Toolkit completo](https://unishka.substack.com/p/osint-of-ecuador)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 816 | [Datos Abiertos Ecuador](https://datosabiertos.gob.ec) | 🟢🇪🇨 | 🟡 | Portal oficial open data EC |
| 817 | [Registro Judicial Ecuador](https://www.funcionjudicial.gob.ec) | 🟢🇪🇨 | ❌ | Casos cíveis/administrativos/criminais |
| 818 | [Criminal Complaints Registry EC](https://www.fiscalia.gob.ec) | 🟢🇪🇨 | ❌ | Denúncias criminais |
| 819 | [NIC.ec](https://nic.ec) | 🟢🇪🇨 | ❌ | Registry de domínios .ec |

#### 🇻🇪 Venezuela — [Toolkit completo](https://unishka.substack.com/p/osint-of-venezuela)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 820 | [INE Venezuela](https://www.ine.gob.ve) | 🟢🇻🇪 | ❌ | Instituto Nacional de Estadística |
| 821 | [Cazadores de Fake News](https://cazadoresdefakenews.info) | 🟢🇻🇪 | ❌ | OSINT + fact-check coletivo VE |
| 822 | [Observatorio Venezolano de Fake News](https://observatoriovenezolanofakenews.com) | 🟢🇻🇪 | ❌ | Tracking de disinfo campaigns |
| 823 | [Orinoco Research](https://orinocoresearch.com) | 🟢🇻🇪 | ❌ | Análise política VE independente |
| 824 | [CENDES (UCV)](https://cendes-ucv.edu.ve) | 🟢🇻🇪 | ❌ | Centro de Estudios para el Desarrollo |
| 825 | [Transparencia Venezuela](https://transparencia.org.ve) | 🟢🇻🇪 | ❌ | Anti-corrupção VE |

### 🇲🇽 34.2 América Central e México

#### 🇲🇽 México — [Toolkit completo](https://unishka.substack.com/p/osint-of-mexico)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 826 | [Datos Abiertos México](https://datos.gob.mx) | 🟢🇲🇽 | 🟢 | Portal nacional open data MX |
| 827 | [DataMéxico (SE + Datawheel)](https://www.economia.gob.mx/datamexico/en) | 🟢🇲🇽 | 🟡 | Visualizações por município/indústria |
| 828 | [SIGER - Sistema Integral Gestión Registral](https://rpc.economia.gob.mx/siger2/) | 🟢🇲🇽 | ❌ | Registro comercial oficial MX |
| 829 | [SIEM - Sistema Información Empresarial](https://www.siem.gob.mx) | 🟢🇲🇽 | ❌ | Registry industrial/comercial |
| 830 | [Contrataciones Abiertas (INAI)](https://www.open-contracting.org/2020/06/12/mexicos-inai-launches-new-open-source-tool-to-upload-and-visualize-open-contracting-data) | 🟢🇲🇽 | 🟢 | Open contracting tool oficial |
| 831 | [REPUVE - Public Vehicle Registry](https://repuve-gob.mx/) | 🟢🇲🇽 | ❌ | Theft check + ownership transfers |
| 832 | [OSINT MX (e-m3din4)](https://github.com/e-m3din4/osintximss) | 🟢🇲🇽 | 🟢 | Validate Mexican citizen ID for OSINT |
| 833 | [elcri.men](https://elcri.men/) | 🟢🇲🇽 | 🟢 | Monthly crime data MX |
| 834 | [Compras MX](https://upcp-compranet.buengobierno.gob.mx/compras-mx) | 🟢🇲🇽 | ❌ | Federal procurement platform |
| 835 | [Datamx (community)](https://datamx.io/dataset) | 🟢🇲🇽 | 🟢 | Aggregator de datasets MX |

#### 🇸🇻 El Salvador — [Toolkit completo](https://unishka.substack.com/p/osint-of-el-salvador)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 836 | [DatosElSalvador](https://www.transparencia.gob.sv/datasets) | 🟢🇸🇻 | 🟡 | Portal oficial open data SV |
| 837 | [Edictos Judiciales SV](https://oj.gob.sv) | 🟢🇸🇻 | ❌ | Notices judiciais públicos |
| 838 | [Transparency Portal of Judicial Branch SV](https://www.transparencia.oj.gob.sv) | 🟢🇸🇻 | ❌ | LAI judiciária |
| 839 | [Equity Tool El Salvador](https://www.equitytool.org/el-salvador/) | 🟢🇸🇻 | ❌ | Wealth measurement tool |

#### 🇨🇺 Cuba — [Toolkit completo](https://unishka.substack.com/p/osint-of-cuba)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 840 | [Oficina Nacional de Estadística (ONEI)](http://www.onei.gob.cu) | 🟢🇨🇺 | ❌ | Stats oficial CU |
| 841 | [Cubadebate](http://www.cubadebate.cu) | 🟢🇨🇺 | ❌ | Estatal pró-governo |
| 842 | [14ymedio](https://www.14ymedio.com) | 🟢🇨🇺 | ❌ | Independent journalism (Yoani Sánchez) |
| 843 | [Diario de Cuba](https://diariodecuba.com) | 🟢🇨🇺 | ❌ | Diáspora cubana journalism |

#### 🇳🇮 Nicaragua — [Toolkit completo](https://unishka.substack.com/p/osint-of-nicaragua)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 844 | [Netlas](https://netlas.io) | 🟡 | 🟢 | Internet-wide asset + certificate search |
| 845 | [InSight Crime - Nicaragua](https://insightcrime.org/nicaragua-organized-crime-news/) | 🟢 | ❌ | OC + Sandinismo + state-criminal nexus |
| 846 | [Confidencial](https://confidencial.com.ni) | 🟢🇳🇮 | ❌ | Independent investigative NI |
| 847 | [Divergentes](https://www.divergentes.com) | 🟢🇳🇮 | ❌ | Investigative cross-border Central America |

### 🇪🇺 34.3 Europa

#### 🇬🇧 Reino Unido — [Toolkit completo](https://unishka.substack.com/p/osint-of-united-kingdom)

> Entry mais rico da série, com sub-divisões England/Scotland/Wales/Northern Ireland. Cobertura excepcional de courts, land registry, vehicle/aircraft tracking militar.

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 848 | [Companies House UK](https://find-and-update.company-information.service.gov.uk/) | 🟢🇬🇧 | 🟢 | Registry corporativo padrão-ouro mundial |
| 849 | [Companies House API](https://developer.company-information.service.gov.uk) | 🟢🇬🇧 | 🟢 | API oficial; uma das melhores do mundo |
| 850 | [Disqualified Director Search](https://find-and-update.company-information.service.gov.uk/search/disqualified-officers) | 🟢🇬🇧 | 🟢 | Diretores barred |
| 851 | [Individual Insolvency Register](https://www.insolvencydirect.bis.gov.uk/eiir/search) | 🟢🇬🇧 | ❌ | Falências individuais |
| 852 | [HM Land Registry](https://eservices.landregistry.gov.uk) | 🟢🇬🇧 | 🟢 | Property titles England/Wales |
| 853 | [Scotland Land Registry (Scotlis)](https://scotlis.ros.gov.uk/search) | 🟢🇬🇧 | ❌ | Property records Scotland |
| 854 | [Private Eye Offshore Map](https://private-eye.co.uk/registry) | 🟢🇬🇧 | ❌ | Mapa de imóveis UK por offshores |
| 855 | [Who Owns England?](http://map.whoownsengland.org/) | 🟢🇬🇧 | ❌ | Major landowners England |
| 856 | [BAILII Legal Database](https://www.bailii.org/) | 🟢🇬🇧 | ❌ | 1M+ judgments UK/Ireland/EU |
| 857 | [Find Case Law (National Archives)](https://caselaw.nationalarchives.gov.uk/) | 🟢🇬🇧 | 🟢 | 70k+ records Supreme/Appeal/High Court |
| 858 | [UK Court Sentences Database](https://courtsentences.co.uk/) | 🟢🇬🇧 | ❌ | Searchable sentences |
| 859 | [UK Sanctions List](https://search-uk-sanctions-list.service.gov.uk/) | 🟢🇬🇧 | 🟢 | Sanctions oficial pós-Brexit |
| 860 | [Serious Fraud Office Cases](https://www.gov.uk/sfo-cases) | 🟢🇬🇧 | ❌ | Public ongoing fraud cases |
| 861 | [National Crime Agency Most Wanted](https://www.nationalcrimeagency.gov.uk/most-wanted) | 🟢🇬🇧 | ❌ | Most wanted oficial |
| 862 | [RAF Watch](https://raf.watch) | 🟢🇬🇧 | ❌ | Real-time tracking de Royal Air Force |
| 863 | [Civil Aviation Authority G-INFO](https://www.caa.co.uk/aircraft-register/g-info/search-g-info/) | 🟢🇬🇧 | ❌ | Registry de 18k+ aircraft civis UK |
| 864 | [MOT Check](https://www.check-mot.service.gov.uk/) | 🟢🇬🇧 | 🟢 | Vehicle MOT history |
| 865 | [FreeCarCheck](https://www.freecarcheck.co.uk/) | 🟢🇬🇧 | ❌ | Stolen + finance checks |
| 866 | [FQA Register (fishing)](https://www.fqaregister.service.gov.uk/) | 🟢🇬🇧 | ❌ | Fishing vessel licenses UK |
| 867 | [192.com](http://192.com/) | 🟡🇬🇧 | ❌ | People search electoral roll-based |
| 868 | [FreeBMD / FreeCEN / FreeREG](https://www.freebmd.org.uk/) | 🟢🇬🇧 | ❌ | Genealogy data BMD/census/parish |
| 869 | [data.police.uk](https://data.police.uk/) | 🟢🇬🇧 | 🟢 | Open crime data England/Wales/NI |
| 870 | [Met Police Stats](https://www.met.police.uk/police-forces/metropolitan-police/areas/stats-and-data/) | 🟢🇬🇧 | ❌ | Stop & search + knife crime London |
| 871 | [Drill Map of London](https://www.google.com/maps/d/viewer?mid=1wPFkZJweyfL-zn6pCMzlG2ZVrQjSkO53) | 🟢🇬🇧 | ❌ | Gang territorial control London |
| 872 | [Apps.London.Gov - Public Land](https://apps.london.gov.uk/public-land/) | 🟢🇬🇧 | ❌ | Mapa de terras públicas em Londres |
| 873 | [The Ferret (Scotland)](https://theferret.scot/) | 🟢🇬🇧 | ❌ | Investigative journalism Scotland |
| 874 | [Tax Policy Map - Offshore](https://taxpolicy.org.uk) | 🟢🇬🇧 | ❌ | Mapa de propriedade offshore UK 2026 |
| 875 | [Bureau of Investigative Journalism](https://www.thebureauinvestigates.com/) | 🟢🇬🇧 | ❌ | TBIJ — investigative |
| 876 | [openDemocracy](https://www.opendemocracy.net/en/) | 🟢🇬🇧 | ❌ | Independent global media UK-based |
| 877 | [UK OSINT Community](https://www.osint.uk/) | 🟢🇬🇧 | ❌ | UK-focused OSINT non-profit |
| 878 | [OSINT-Tools-UK (paulpogoda)](https://github.com/paulpogoda/OSINT-Tools-UK) | 🟢🇬🇧 | 🟢 | GitHub toolkit UK |

#### 🇷🇺 Rússia — [Toolkit completo](https://unishka.substack.com/p/osint-of-russia)

> Já detalhado em contexto anterior — sub-toolkit dedicado ao conflito Ucrânia-Rússia adicional.

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 879 | [data.gov.ru](https://data.gov.ru/) | 🟢🇷🇺 | 🟡 | Portal federal open data RU |
| 880 | [Rosstat](https://eng.rosstat.gov.ru) | 🟢🇷🇺 | 🟡 | Federal State Statistics Service |
| 881 | [Clearspending](https://clearspending.ru) | 🟢🇷🇺 | 🟡 | Government spending RU |
| 882 | [EGRUL (nalog.ru)](https://egrul.nalog.ru/index.html) | 🟢🇷🇺 | ❌ | Unified State Register of Legal Entities |
| 883 | [kad.arbitr.ru](https://kad.arbitr.ru) | 🟢🇷🇺 | ❌ | Commercial disputes database |
| 884 | [fssp.gov.ru](https://fssp.gov.ru/iss/ip) | 🟢🇷🇺 | ❌ | Enforcement proceedings (debt collection) |
| 885 | [Scanner Project](https://munscanner.com/dbs/) | 🟢 | 🟢 | Gateway agregador de registries RU/CIS |
| 886 | [SPARK-Interfax](https://spark-interfax.ru) | 🔵🇷🇺 | 🟡 | Paid company analytics platform |
| 887 | [RUPEP.org](https://rupep.org/en/) | 🟢 | 🟢 | PEPs RU/BY/KZ database |
| 888 | [Himera Search](https://himerasearch.info) | 🟡🇷🇺 | 🟡 | Russian-language people/vehicle lookups |
| 889 | [Reveng.ee](https://reveng.ee) | 🟡 | 🟡 | Leak data RU-focused |
| 890 | [PlatesMania](https://platesmania.com/ru/search) | 🟢🇷🇺 | ❌ | Plates RU search |
| 891 | [RussianPlanes](https://russianplanes.net) | 🟢🇷🇺 | ❌ | Russian/Soviet aviation enthusiast portal |
| 892 | [Russian Maritime Register](https://lk.rs-class.org/regbook/regbookVessel?ln=ru) | 🟢🇷🇺 | ❌ | Registry de embarcações russas |
| 893 | [Public cadastral map (RosCadastres)](https://b.roscadastres.com/map) | 🟢🇷🇺 | ❌ | Cadastro público RU |
| 894 | [2GIS](https://2gis.ru/) | 🟢🇷🇺 | 🟡 | Maps + business directory Moscow/RU |
| 895 | [DeepStateMap](https://deepstatemap.live/) | 🟢 | ❌ | Mapa tempo-real frente Ukraine war |
| 896 | [Geoconfirmed](https://geoconfirmed.org/) | 🟢 | ❌ | Crowdsourced geolocation Ukraine war |
| 897 | [MilitaryLand](https://militaryland.net/maps/deployment-map/) | 🟢 | ❌ | Tracking deployment UA/RU units |
| 898 | [Eyes on Russia](https://eyesonrussia.org/) | 🟢 | ❌ | Verified strike information |
| 899 | [VIINA dataset](https://github.com/zhukovyuri/VIINA/) | 🟢 | 🟢 | Violent incident network Ukraine |
| 900 | [Liveuamap](https://liveuamap.com/) | 🟡 | 🟡 | Aggregates incidents UA war |
| 901 | [ISW](https://www.understandingwar.org/) | 🟢 | ❌ | Institute for the Study of War — daily UA reports |
| 902 | [Ukraine War Data Hub](https://ukraine-war-datahub.eu/) | 🟢 | 🟡 | Aggregating + analytical platform |
| 903 | [War & Sanctions Portal (GUR Ukraine)](https://war-sanctions.gur.gov.ua/en) | 🟢 | 🟡 | Defense Intel of Ukraine open portal |
| 904 | [topcargo200.com](https://topcargo200.com/) | 🟢 | ❌ | Fallen Russian officers with bios |
| 905 | [poteru.net](https://poteru.net/) | 🟢🇷🇺 | ❌ | Russian-language fallen soldiers memorial |
| 906 | [Meduza](https://meduza.io/en) | 🟢 | ❌ | Independent RU media (em exílio) |
| 907 | [The Moscow Times](https://www.themoscowtimes.com) | 🟢 | ❌ | English-language RU news (exílio) |
| 908 | [iStories (Важные истории)](https://istories.media) | 🟢 | ❌ | Independent investigative RU |
| 909 | [Proekt Media](https://www.proekt.media/en/home/) | 🟢 | ❌ | Independent investigative RU |
| 910 | [Novaya Gazeta](https://novayagazeta.ru/articles/2021/01/13/88678-russia-explained) | 🟢🇷🇺 | ❌ | Investigative RU veterano |
| 911 | [TV Rain (Дождь)](https://tvrain.tv) | 🟢 | ❌ | Independent broadcaster (Letônia) |

#### 🇮🇹 Itália — [Toolkit completo](https://unishka.substack.com/p/osint-of-italy)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 912 | [Dati.gov.it](https://www.dati.gov.it) | 🟢🇮🇹 | 🟢 | Portal nacional open data IT |
| 913 | [ISTAT (IstatData)](https://www.istat.it) | 🟢🇮🇹 | 🟢 | National Institute of Statistics IT |
| 914 | [Portale dei Servizi Telematici (PST)](https://pst.giustizia.it) | 🟢🇮🇹 | ❌ | Court registries + case status |
| 915 | [Registro Imprese](https://www.registroimprese.it) | 🟡🇮🇹 | 🟡 | Italian business register |
| 916 | [Codice Fiscale verification](https://www.codicefiscaleonline.com) | 🟢🇮🇹 | 🟡 | Italian SSN equivalent |
| 917 | [Catasto Italiano](https://www.agenziaentrate.gov.it/portale/servizi/serviziarea/aree-tematiche/casa/visure-catastali) | 🟢🇮🇹 | ❌ | Cadastro nacional IT |
| 918 | [La Repubblica / Corriere della Sera](https://www.repubblica.it) | 🟢🇮🇹 | ❌ | Principal mídia nacional |

#### 🇪🇸 Espanha — [Toolkit completo](https://unishka.substack.com/p/osint-of-spain)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 919 | [Datos.gob.es](https://datos.gob.es) | 🟢🇪🇸 | 🟢 | Portal central open data ES |
| 920 | [INE España](https://www.ine.es) | 🟢🇪🇸 | 🟢 | National Institute of Statistics ES |
| 921 | [Registro Mercantil Central](https://www.rmc.es) | 🟡🇪🇸 | ❌ | Registry corporativo central ES |
| 922 | [Sede Electrónica del Catastro](https://www.sedecatastro.gob.es) | 🟢🇪🇸 | 🟢 | Cadastro nacional ES |
| 923 | [Boletín Oficial del Estado (BOE)](https://www.boe.es) | 🟢🇪🇸 | 🟢 | Diário oficial ES |
| 924 | [CENDOJ - Centro Doc. Judicial](https://www.poderjudicial.es/search/) | 🟢🇪🇸 | ❌ | Jurisprudência ES |
| 925 | [Maldita.es](https://maldita.es) | 🟢🇪🇸 | ❌ | Fact-checker líder ES |
| 926 | [Newtral](https://www.newtral.es) | 🟢🇪🇸 | 🟡 | Fact-checker + AI (FactFlow) |

#### 🇦🇹 Áustria — [Toolkit completo](https://unishka.substack.com/p/osint-of-austria)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 927 | [data.gv.at](https://www.data.gv.at) | 🟢🇦🇹 | 🟢 | Portal nacional AT (58k+ datasets) |
| 928 | [Statistics Austria Open.data](https://www.statistik.at/services/tools/services/open-data) | 🟢🇦🇹 | 🟢 | Stats oficial AT |
| 929 | [Firmenbuch (FBA)](https://justizonline.gv.at/jop/web/firmenbuch) | 🟡🇦🇹 | ❌ | Austrian company register |
| 930 | [Grundbuch (Land Registry)](https://justizonline.gv.at/jop/web/grundbuch) | 🟡🇦🇹 | ❌ | Austrian land registry |

#### 🇦🇱 Albânia — [Toolkit completo](https://unishka.substack.com/p/osint-of-albania)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 931 | [BIRN spending.data.al](http://spending.data.al) | 🟢🇦🇱 | 🟢 | Balkan Investigative Reporting Network spending AL |
| 932 | [QKB (Albania business register)](https://qkb.gov.al) | 🟢🇦🇱 | ❌ | National Business Centre AL |
| 933 | [amf.gov.al](https://amf.gov.al) | 🟢🇦🇱 | ❌ | Financial Oversight Authority |
| 934 | [Reporter.al (BIRN AL)](https://www.reporter.al) | 🟢🇦🇱 | ❌ | Investigative journalism AL |

#### 🇧🇬 Bulgária — [Toolkit completo](https://unishka.substack.com/p/osint-of-bulgaria)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 935 | [Bulgaria Open Data Portal](https://data.egov.bg) | 🟢🇧🇬 | 🟢 | Open data BG |
| 936 | [NSI (National Statistical Institute)](https://www.nsi.bg) | 🟢🇧🇬 | 🟡 | Stats BG |
| 937 | [European Funds Transparency BG](https://www.eufunds.bg) | 🟢🇧🇬 | ❌ | EU operational programs registry |
| 938 | [Bivol.bg](https://bivol.bg) | 🟢🇧🇬 | ❌ | Investigative journalism BG (OCCRP member) |

#### 🇷🇴 Romênia — [Toolkit completo](https://unishka.substack.com/p/osint-of-romania)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 939 | [data.gov.ro](https://data.gov.ro) | 🟢🇷🇴 | 🟢 | Portal oficial open data RO |
| 940 | [INSSE](https://insse.ro) | 🟢🇷🇴 | 🟡 | Institutul Național de Statistică RO |
| 941 | [ONRC (Trade Register Office)](https://www.onrc.ro) | 🟡🇷🇴 | ❌ | Romanian company registry |
| 942 | [RISE Project](https://www.riseproject.ro) | 🟢🇷🇴 | ❌ | Investigative journalism RO (OCCRP) |

#### 🇧🇾 Belarus — [Toolkit completo](https://unishka.substack.com/p/osint-of-belarus)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 943 | [Unified State Register BY](https://egr.gov.by) | 🟢🇧🇾 | ❌ | Business registry (VPN BY needed) |
| 944 | [Belarusian CCI](https://www.cci.by) | 🟢🇧🇾 | ❌ | Chamber Commerce + import/export |
| 945 | [Cyber Partisans leaks](https://cyberpartisans.org) | 🟢🇧🇾 | ❌ | Hacktivist border-crossing DB leaks |
| 946 | [Belsat](https://belsat.eu) | 🟢🇧🇾 | ❌ | Independent TV (Polônia-based) |
| 947 | [Nasha Niva](https://nashaniva.com) | 🟢🇧🇾 | ❌ | Independent newspaper BY |

#### 🇱🇻 Letônia — [Toolkit completo](https://unishka.substack.com/p/osint-of-latvia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 948 | [data.gov.lv](https://data.gov.lv) | 🟢🇱🇻 | 🟢 | Portal central LV |
| 949 | [Lursoft](https://www.lursoft.lv) | 🟡🇱🇻 | 🟡 | Latvian company register (privado) |
| 950 | [Re:Baltica](https://en.rebaltica.lv) | 🟢🇱🇻 | ❌ | Investigative LV/Baltic |

#### 🇬🇷 Grécia — [Toolkit completo](https://unishka.substack.com/p/osint-of-greece)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 951 | [data.gov.gr](https://data.gov.gr) | 🟢🇬🇷 | 🟢 | Portal nacional GR |
| 952 | [ELSTAT](https://www.statistics.gr) | 🟢🇬🇷 | 🟡 | Hellenic Statistical Authority |
| 953 | [GEMI (Business Register)](https://www.businessportal.gr) | 🟢🇬🇷 | ❌ | Greek companies registry |
| 954 | [Diavgeia](https://diavgeia.gov.gr) | 🟢🇬🇷 | 🟢 | "Transparência" — todos os atos governamentais GR |

### 🌏 34.4 Ásia

#### 🇮🇳 Índia — [Toolkit completo](https://unishka.substack.com/p/osint-of-india)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 955 | [data.gov.in](https://data.gov.in) | 🟢🇮🇳 | 🟢 | National open data portal IN |
| 956 | [Trivedi Centre (Ashoka)](https://trivedicentre.ashoka.edu.in) | 🟢🇮🇳 | 🟡 | Public officials database IN |
| 957 | [GSTIN Verification](https://services.gst.gov.in/services/searchtp) | 🟢🇮🇳 | 🟢 | GST tax ID lookup |
| 958 | [MCA Master Data](https://www.mca.gov.in/mcafoportal/viewCompanyMasterData.do) | 🟢🇮🇳 | ❌ | Ministry Corporate Affairs companies |
| 959 | [DORIS (Delhi)](https://doris.delhigovt.nic.in) | 🟢🇮🇳 | ❌ | Delhi land/property registry |
| 960 | [Mahabhulekh (Maharashtra)](https://bhulekh.mahabhumi.gov.in) | 🟢🇮🇳 | ❌ | Land records Maharashtra |
| 961 | [Parivahan VAHAN/SARATHI](https://parivahan.gov.in) | 🟢🇮🇳 | ❌ | Vehicle + driving licenses |
| 962 | [RERA portals (estado-por-estado)](https://www.rera.up.gov.in) | 🟢🇮🇳 | ❌ | Real Estate Regulatory Authority |
| 963 | [Waqf Properties Database](https://wakf.gov.in) | 🟢🇮🇳 | ❌ | Islamic charitable land registry IN |
| 964 | [The Wire](https://thewire.in) | 🟢🇮🇳 | ❌ | Independent investigative IN |
| 965 | [Newsclick](https://www.newsclick.in) | 🟢🇮🇳 | ❌ | Investigative IN |
| 966 | [Alt News](https://www.altnews.in) | 🟢🇮🇳 | ❌ | Fact-checking IN |
| 967 | [Boom Live](https://www.boomlive.in) | 🟢🇮🇳 | ❌ | Fact-checker IFCN signatory |

#### 🇮🇱 Israel — [Toolkit completo](https://unishka.substack.com/p/osint-of-israel)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 968 | [CBS Israel](https://www.cbs.gov.il/en/Pages/default.aspx) | 🟢🇮🇱 | 🟡 | Central Bureau of Statistics IL |
| 969 | [Open Knesset](https://oknesset.org) | 🟢🇮🇱 | 🟢 | Open-data parliamentary daily updates |
| 970 | [Israeli Corporations Authority](https://www.gov.il/en/departments/corporations_authority) | 🟢🇮🇱 | ❌ | Registrar of Companies IL |
| 971 | [Tax Deductions / VAT lookup IL](https://www.gov.il/en/departments/israel_tax_authority) | 🟢🇮🇱 | ❌ | Tax registration ID lookup (Hebrew) |
| 972 | [Tolaat HaMishpat](https://www.takdin.co.il) | 🟡🇮🇱 | ❌ | "Judicial Worm" — court cases index (Hebrew) |
| 973 | [Doctors Registry IL](https://www.health.gov.il/Subjects/UnitsOfMedicalPro/lic/Pages/default.aspx) | 🟢🇮🇱 | ❌ | Medical professionals registry |
| 974 | [Tagged Animal Registry](https://animals.gov.il) | 🟢🇮🇱 | ❌ | Pet/owner registry with addresses ⚠️ |
| 975 | [Simplex3D](https://www.simplex3d.com) | 🟡🇮🇱 | 🟡 | Hi-res satellite + 3D buildings IL |
| 976 | [Haaretz](https://www.haaretz.com) | 🟡🇮🇱 | ❌ | Center-left mainstream |
| 977 | [Times of Israel](https://www.timesofisrael.com) | 🟢🇮🇱 | ❌ | English-language IL news |
| 978 | [+972 Magazine](https://www.972mag.com) | 🟢🇮🇱 | ❌ | Independent investigative IL/Palestine |

#### 🇦🇪 EAU / UAE — [Toolkit completo](https://unishka.substack.com/p/osint-of-uae)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 979 | [Abu Dhabi Open Data (Bayanat)](https://addata.gov.ae) | 🟢🇦🇪 | 🟡 | Portal oficial UAE government |
| 980 | [Dubai Pulse](https://www.dubaipulse.gov.ae) | 🟢🇦🇪 | 🟢 | Datasets legalmente reconhecidos sob Dubai Data Law |
| 981 | [DIFC Public Register](https://www.difc.ae/register) | 🟢🇦🇪 | ❌ | Dubai International Financial Centre |
| 982 | [DMCC Member Search](https://www.dmcc.ae) | 🟢🇦🇪 | ❌ | Dubai Multi Commodities Centre |
| 983 | [ADGM Public Register](https://www.adgm.com) | 🟢🇦🇪 | ❌ | Abu Dhabi Global Market |
| 984 | [Dubai Land Department](https://dubailand.gov.ae) | 🟢🇦🇪 | ❌ | Property registry Dubai |

#### 🇶🇦 Catar — [Toolkit completo](https://unishka.substack.com/p/osint-of-qatar)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 985 | [Qatar Open Data Portal](https://data.gov.qa) | 🟢🇶🇦 | 🟡 | National data platform QA |
| 986 | [Qatar Min. Justice Open Data](https://www.moj.gov.qa) | 🟢🇶🇦 | ❌ | Real estate + legal info |
| 987 | [Planning & Statistics Authority](https://www.psa.gov.qa) | 🟢🇶🇦 | 🟡 | Census + economic indicators |
| 988 | [Al Jazeera Investigations](https://www.aljazeera.com/investigations) | 🟢🇶🇦 | ❌ | Investigative arm (Doha-based) |

#### 🇮🇶 Iraque — [Toolkit completo](https://unishka.substack.com/p/osint-of-iraq)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 989 | [Iraq Central Statistical Organization](http://cosit.gov.iq) | 🟢🇮🇶 | ❌ | National stats IQ |
| 990 | [Kurdistan Region Statistics (KRSO)](https://krso.gov.krd) | 🟢🇮🇶 | ❌ | Open data Kurdistan region |
| 991 | [ReliefWeb Response Iraq](https://response.reliefweb.int/iraq) | 🟢 | 🟡 | Humanitarian operational data IQ |
| 992 | [Iraqi Network for Investigative Journalism](https://nirij.org) | 🟢🇮🇶 | ❌ | Investigative IQ |

#### 🇸🇾 Síria — [Toolkit completo](https://unishka.substack.com/p/osint-of-syria)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 993 | [Syrian Archive](https://syrianarchive.org) | 🟢🇸🇾 | 🟡 | Visual documentation conflito SY |
| 994 | [SNHR](https://snhr.org) | 🟢🇸🇾 | ❌ | Syrian Network for Human Rights |
| 995 | [Liveuamap Syria](https://syria.liveuamap.com) | 🟡 | 🟡 | Mapa tempo-real SY |
| 996 | [Airwars](https://airwars.org) | 🟢 | ❌ | Tracking ataques aéreos (incl. SY) |

#### 🇰🇵 Coreia do Norte — [Toolkit completo](https://unishka.substack.com/p/osint-of-north-korea)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 997 | [NK News](https://www.nknews.org) | 🟡🇰🇵 | ❌ | Specialist English-language NK news |
| 998 | [NK PRO Leadership Tracker](https://www.nknews.org/pro/) | 🔵🇰🇵 | 🟡 | Paid — key figures + activity tracking |
| 999 | [NK PRO Expert Directory](https://www.nknews.org/pro/) | 🔵🇰🇵 | 🟡 | Paid — DPRK experts directory |
| 1000 | [DPRK Reports Database (RUSI + NK News)](https://www.nknews.org/pro/dprk-reports-database/) | 🟡 | 🟡 | Sanctions + relationships DPRK |
| 1001 | [North Korean Economy Watch](https://www.nkeconwatch.com) | 🟢🇰🇵 | ❌ | DPRK economic dev tracking |
| 1002 | [38 North](https://www.38north.org) | 🟢🇰🇵 | ❌ | Stimson Center DPRK analysis |
| 1003 | [Beyond Parallel (CSIS)](https://beyondparallel.csis.org) | 🟢 | ❌ | DPRK satellite imagery analysis |

#### 🇲🇳 Mongólia — [Toolkit completo](https://unishka.substack.com/p/osint-of-mongolia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1004 | [opendata.gov.mn](https://opendata.gov.mn) | 🟢🇲🇳 | 🟡 | Central open data MN |
| 1005 | [Mongolian Statistical Information Service](https://www.1212.mn) | 🟢🇲🇳 | 🟢 | National Statistics Office data |
| 1006 | [Unified Open Data Portal (cadastre)](https://www.gazar.gov.mn) | 🟢🇲🇳 | 🟡 | General Agency Land/Geodesy/Cartography |
| 1007 | [B2B Mongolia DB](https://b2bmongolia.com) | 🟢🇲🇳 | ❌ | Mongolian Business Database NGO |

#### 🇮🇩 Indonésia — [Toolkit completo](https://unishka.substack.com/p/osint-of-indonesia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1008 | [Portal Satu Data Indonesia](https://data.go.id) | 🟢🇮🇩 | 🟢 | Portal nacional Bappenas |
| 1009 | [Jakarta Open Data](https://data.jakarta.go.id) | 🟢🇮🇩 | 🟢 | Open data Jakarta province |
| 1010 | [AHU Online (Min. Hukum)](https://ahu.go.id) | 🟢🇮🇩 | ❌ | Company filing system ID |
| 1011 | [Direktorat Jenderal Pajak](https://www.pajak.go.id) | 🟢🇮🇩 | ❌ | Tax verification |
| 1012 | [Tempo](https://www.tempo.co/en) | 🟢🇮🇩 | ❌ | Independent investigative ID |
| 1013 | [Tirto.id](https://tirto.id) | 🟢🇮🇩 | ❌ | Data journalism + fact-check ID |

#### 🇵🇭 Filipinas — [Toolkit completo](https://unishka.substack.com/p/osint-of-the-philippines)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1014 | [Open Data Philippines (ODPH)](https://data.gov.ph) | 🟢🇵🇭 | 🟢 | Portal nacional PH |
| 1015 | [PSA OpenSTAT](https://openstat.psa.gov.ph) | 🟢🇵🇭 | 🟢 | Philippine Statistics Authority |
| 1016 | [SEC PH Company Registration](https://www.sec.gov.ph) | 🟢🇵🇭 | ❌ | Securities and Exchange Commission PH |
| 1017 | [Rappler](https://www.rappler.com) | 🟢🇵🇭 | ❌ | Maria Ressa — Pulitzer/Nobel investigative |
| 1018 | [PCIJ](https://pcij.org) | 🟢🇵🇭 | ❌ | Philippine Center Investigative Journalism |
| 1019 | [VERA Files](https://verafiles.org) | 🟢🇵🇭 | ❌ | Fact-checking + investigative |

#### 🇵🇰 Paquistão — [Toolkit completo](https://unishka.substack.com/p/osint-of-pakistan)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1020 | [National Open Data Pakistan](https://data.gov.pk) | 🟢🇵🇰 | 🟡 | Portal oficial PK |
| 1021 | [Pakistan Bureau of Statistics (PBS)](https://www.pbs.gov.pk) | 🟢🇵🇰 | 🟡 | Census + labor force PK |
| 1022 | [SECP eServices](https://eservices.secp.gov.pk) | 🟢🇵🇰 | ❌ | Securities & Exchange Commission PK |
| 1023 | [Dawn](https://www.dawn.com) | 🟢🇵🇰 | ❌ | Newspaper of record PK |
| 1024 | [Geo News](https://www.geo.tv) | 🟢🇵🇰 | ❌ | Major broadcaster PK |

#### 🇧🇩 Bangladesh — [Toolkit completo](https://unishka.substack.com/p/osint-of-bangladesh)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1025 | [Bangladesh National Portal](http://www.bangladesh.gov.bd) | 🟢🇧🇩 | ❌ | Central gateway PM Office BD |
| 1026 | [BBS - Bureau of Statistics](https://www.bbs.gov.bd) | 🟢🇧🇩 | 🟡 | Bangladesh stats |
| 1027 | [RJSC eServices](http://www.roc.gov.bd) | 🟢🇧🇩 | ❌ | Registrar of Joint Stock Companies |
| 1028 | [ScholarsBangladesh NRB-PBO Directory](https://scholarsbangladesh.com) | 🟢🇧🇩 | ❌ | Expatriate professionals directory |
| 1029 | [The Daily Star](https://www.thedailystar.net) | 🟢🇧🇩 | ❌ | English-language BD newspaper |

#### 🇱🇧 Líbano — [Toolkit completo](https://unishka.substack.com/p/osint-of-lebanon)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1030 | [Open Data Lebanon](https://www.databank.com.lb) | 🟢🇱🇧 | ❌ | Aggregator de gov/non-gov datasets LB |
| 1031 | [Central Administration of Statistics LB](http://www.cas.gov.lb) | 🟢🇱🇧 | ❌ | Stats oficial |
| 1032 | [Daraj](https://daraj.media) | 🟢🇱🇧 | ❌ | Independent investigative cross-Arab |
| 1033 | [Megaphone News](https://megaphone.news) | 🟢🇱🇧 | ❌ | Investigative LB |
| 1034 | [The Public Source](https://thepublicsource.org) | 🟢🇱🇧 | ❌ | Beirut-based investigative |

#### 🇳🇵 Nepal — [Toolkit completo](https://unishka.substack.com/p/osint-of-nepal)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1035 | [data.nsonepal](https://data.nsonepal.gov.np) | 🟢🇳🇵 | 🟡 | National Statistics Office NP |
| 1036 | [Open Data Nepal](https://opendatanepal.com) | 🟢🇳🇵 | 🟢 | Community open data portal |
| 1037 | [OCMC Company Search](http://www.ocr.gov.np) | 🟢🇳🇵 | ❌ | Office of Company Registrar |
| 1038 | [Centre for Investigative Journalism Nepal](https://cijnepal.org.np) | 🟢🇳🇵 | ❌ | Investigative journalism NP |

#### 🇬🇪 Geórgia (país) — [Toolkit completo](https://unishka.substack.com/p/osint-of-georgia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1039 | [data.gov.ge](https://data.gov.ge) | 🟢🇬🇪 | 🟡 | Portal nacional GE |
| 1040 | [GeoStat](https://www.geostat.ge) | 🟢🇬🇪 | 🟡 | Stats oficial GE |
| 1041 | [Public Registry NAPR](https://napr.gov.ge) | 🟢🇬🇪 | ❌ | Companies + property registry GE |
| 1042 | [Forest & Land Use Atlas Georgia](https://forestry.gov.ge) | 🟢🇬🇪 | 🟡 | Min. Environment + Agriculture |
| 1043 | [Civil.ge / Civil Georgia](https://civil.ge) | 🟢🇬🇪 | ❌ | English-language GE news |
| 1044 | [iFact](https://ifact.ge) | 🟢🇬🇪 | ❌ | Investigative Georgian |

#### 🇦🇲 Armênia — [Toolkit completo](https://unishka.substack.com/p/osint-of-armenia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1045 | [E-Gov Armenia](https://www.e-gov.am/en/) | 🟢🇦🇲 | ❌ | Digital gov platform AM |
| 1046 | [ArmStat](https://armstat.am/en/) | 🟢🇦🇲 | 🟡 | Statistical Committee RA |
| 1047 | [Companies House Armenia](https://www.companies.am) | 🟢🇦🇲 | ❌ | Business register AM |
| 1048 | [Hetq](https://hetq.am/en) | 🟢🇦🇲 | ❌ | OCCRP-affiliated investigative AM |
| 1049 | [Civilnet](https://www.civilnet.am) | 🟢🇦🇲 | ❌ | Independent broadcaster AM |

#### 🇦🇿 Azerbaijão — [Toolkit completo](https://unishka.substack.com/p/osint-of-azerbaijan)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1050 | [Açıq Məlumatlar Portalı](https://opendata.az) | 🟢🇦🇿 | 🟡 | Open data portal AZ |
| 1051 | [DXR.az E-Services](https://dxr.az) | 🟢🇦🇿 | ❌ | Electronic Services Portal AZ |
| 1052 | [Daşınmaz Əmlakın Reyestri](https://www.e-emdk.gov.az) | 🟡🇦🇿 | ❌ | Real estate registry AZ |
| 1053 | [Azerbaijan Cadastre System](https://azertag.az) | 🟢🇦🇿 | ❌ | Cadastral information AZ |
| 1054 | [Meydan TV](https://www.meydan.tv) | 🟢🇦🇿 | ❌ | Independent investigative AZ (em exílio) |
| 1055 | [Toplum TV](https://www.toplum.tv) | 🟢🇦🇿 | ❌ | Independent investigative AZ |

#### 🇺🇿 Uzbequistão — [Toolkit completo](https://unishka.substack.com/p/osint-of-uzbekistan)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1056 | [data.egov.uz](https://data.egov.uz) | 🟢🇺🇿 | 🟡 | Open data UZ |
| 1057 | [OneID portal](https://oneid.uz) | 🟢🇺🇿 | ❌ | Unified identification → registry access |
| 1058 | [new.birdarcha.uz](https://new.birdarcha.uz) | 🟢🇺🇿 | ❌ | State business registration UZ |
| 1059 | [kontragent.uz](https://kontragent.uz) | 🟡🇺🇿 | ❌ | Check counterparties UZ |
| 1060 | [B2B Map Uzbekistan](https://b2bmap.com/uzbekistan/companies) | 🟢🇺🇿 | ❌ | Manufacturers/exporters UZ |
| 1061 | [Search.uz](https://search.uz) | 🟢🇺🇿 | ❌ | Web directory Uzbek resources |

### 🌍 34.5 África

#### 🇿🇦 África do Sul — [Toolkit completo](https://unishka.substack.com/p/osint-of-south-africa)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1062 | [South Africa Open Data](https://data.gov.za) | 🟢🇿🇦 | 🟡 | Portal central ZA |
| 1063 | [openAFRICA](https://africaopendata.org) | 🟢 | 🟢 | Maior repo independente de open data AFR |
| 1064 | [CIPC eServices](http://www.cipc.co.za) | 🟢🇿🇦 | ❌ | Companies & IP Commission ZA |
| 1065 | [SARS Tax registry](https://www.sars.gov.za) | 🟢🇿🇦 | ❌ | South African Revenue Service |
| 1066 | [SAFLII](http://www.saflii.org) | 🟢🇿🇦 | ❌ | Free access SA court judgments |
| 1067 | [Open By-laws ZA](https://openbylaws.org.za) | 🟢🇿🇦 | 🟢 | Municipality by-laws searchable |
| 1068 | [GCIS](https://www.gcis.gov.za) | 🟢🇿🇦 | ❌ | Government Communication ZA |
| 1069 | [ANCIR (African Network of Centers for Investigative Reporting)](https://investigativecenters.org) | 🟢 | ❌ | Rede africana investigativa (Daily Maverick) |
| 1070 | [amaBhungane](https://amabhungane.org) | 🟢🇿🇦 | ❌ | Investigative ZA |
| 1071 | [Daily Maverick](https://www.dailymaverick.co.za) | 🟢🇿🇦 | ❌ | Investigative + commentary ZA |

#### 🇳🇬 Nigéria — [Toolkit completo](https://unishka.substack.com/p/osint-of-nigeria)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1072 | [OpenAfrica - Nigeria](https://africaopendata.org/dataset?groups=nigeria) | 🟢🇳🇬 | 🟢 | Datasets Nigerianos |
| 1073 | [CAC Nigeria (Corporate Affairs)](https://www.cac.gov.ng) | 🟡🇳🇬 | ❌ | Companies registry NG |
| 1074 | [NBS - National Bureau of Statistics](https://www.nigerianstat.gov.ng) | 🟢🇳🇬 | 🟡 | Stats oficial NG |
| 1075 | [GRID3 Nigeria](https://grid3.org/news?country=Nigeria) | 🟢 | 🟢 | High-res geospatial NG (settlements/health) |
| 1076 | [Asset Recovery Watch DB](https://star.worldbank.org/asset-recovery-watch) | 🟢 | ❌ | Cases recovery NG + global |
| 1077 | [FRSC Vehicle Verification](https://www.frsc.gov.ng) | 🟢🇳🇬 | ❌ | Plate-based vehicle status NG |
| 1078 | [NIID](https://www.niid.com.ng) | 🟢🇳🇬 | ❌ | Nigerian Insurance Industry DB |
| 1079 | [Dominion Africa](https://dominion.africa) ⚠️ | 🟢 | ❌ | Land ownership data (verificar status; org GitHub renomeada) |
| 1080 | [Archivi.ng](https://www.archivi.ng) | 🟢🇳🇬 | ❌ | Digitized Nigerian newspapers 1966-2010 |
| 1081 | [Premium Times](https://www.premiumtimesng.com) | 🟢🇳🇬 | ❌ | Investigative NG |
| 1082 | [SaharaReporters](http://saharareporters.com) | 🟢🇳🇬 | ❌ | Investigative diaspora-rooted |

#### 🇪🇬 Egito — [Toolkit completo](https://unishka.substack.com/p/osint-of-egypt)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1083 | [CAPMAS](https://www.capmas.gov.eg) | 🟢🇪🇬 | 🟡 | Central Agency Public Mobilization & Stats |
| 1084 | [Egyptian Exchange (EGX)](https://www.egx.com.eg) | 🟢🇪🇬 | 🟡 | Listed companies + financials EG |
| 1085 | [ITIDA Registry](https://www.itida.gov.eg) | 🟢🇪🇬 | ❌ | Information Technology Industry Development |
| 1086 | [Mada Masr](https://www.madamasr.com/en/) | 🟢🇪🇬 | ❌ | Independent investigative EG |

#### 🇲🇦 Marrocos — [Toolkit completo](https://unishka.substack.com/p/osint-of-morocco)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1087 | [data.gov.ma](https://data.gov.ma) | 🟢🇲🇦 | 🟡 | Portal central open data MA |
| 1088 | [HCP - Haut-Commissariat au Plan](https://www.hcp.ma) | 🟢🇲🇦 | 🟡 | Stats agência independente MA |
| 1089 | [OMPIC Registry](https://www.directinfo.ma) | 🟡🇲🇦 | ❌ | Office Marocain de la Propriété Industrielle |
| 1090 | [Le Desk](https://ledesk.ma) | 🟢🇲🇦 | ❌ | Independent investigative MA |

#### 🇩🇿 Argélia — [Toolkit completo](https://unishka.substack.com/p/osint-of-algeria)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1091 | [ONS - Office National des Statistiques](https://www.ons.dz) | 🟢🇩🇿 | ❌ | Stats nacional DZ |
| 1092 | [CNRC - Centre National Registre Commerce](https://sidjilcom.cnrc.dz) | 🟡🇩🇿 | ❌ | Commercial registry DZ |
| 1093 | [TSA - Tout sur l'Algérie](https://www.tsa-algerie.com) | 🟢🇩🇿 | ❌ | Independent journalism DZ |

#### 🇸🇩 Sudão — [Toolkit completo](https://unishka.substack.com/p/osint-of-sudan)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1094 | [Sudan Open Data](https://sudanopendataportal.com) | 🟢🇸🇩 | 🟡 | Stats + socio-econ datasets |
| 1095 | [Commercial Registrations Dept (MoJ)](https://moj.gov.sd) | 🟡🇸🇩 | ❌ | Official commercial register SD |
| 1096 | [Sudan Shahid](https://sudanshahid.org) | 🟢 | ❌ | Visual documentation of violence SD |
| 1097 | [Sudanese Archive](https://sudanesearchive.org) | 🟢 | 🟡 | HR violations archive |
| 1098 | [Sudan Witness (Centre Info Resilience)](https://centreforinformationresilience.org/sudan-witness/) | 🟢 | ❌ | Monitoring conflict SD |
| 1099 | [OpenStreetMap HOT](https://www.hotosm.org) | 🟢 | 🟢 | Humanitarian mapping (Khartoum + other) |

#### 🇹🇿 Tanzânia — [Toolkit completo](https://unishka.substack.com/p/osint-of-tanzania)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1100 | [NBS Tanzania](https://www.nbs.go.tz) | 🟢🇹🇿 | 🟡 | National stats + census info |
| 1101 | [BRELA](https://onlinetbs.brela.go.tz) | 🟢🇹🇿 | ❌ | Business Registrations & Licensing TZ |
| 1102 | [Min. of Lands TZ](https://www.lands.go.tz) | 🟢🇹🇿 | ❌ | Land registry TZ |
| 1103 | [Tanzania Land Portal](https://landportal.org/book/profile/tanzania) | 🟢🇹🇿 | ❌ | Land laws + policy repo |
| 1104 | [TRA Taxpayer Portal](https://www.tra.go.tz) | 🟢🇹🇿 | ❌ | Tanzania Revenue Authority |
| 1105 | [Ramani Huria](https://ramanihuria.org) | 🟢🇹🇿 | 🟢 | Community-led mapping TZ |
| 1106 | [TZ-CERT](https://www.tzcert.go.tz) | 🟢🇹🇿 | ❌ | Computer Emergency Response TZ |
| 1107 | [CHRAGG](https://www.chragg.go.tz) | 🟢🇹🇿 | ❌ | Commission Human Rights & Good Gov |

#### 🇹🇿 Zanzibar — [Toolkit completo](https://unishka.substack.com/p/osint-of-zanzibar)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1108 | [Ikulu Zanzibar (Presidência)](http://www.ikulu.go.tz) | 🟢🇹🇿 | ❌ | President's Office Zanzibar |
| 1109 | [Zan Vibali](https://www.zanvibali.go.tz) | 🟢🇹🇿 | ❌ | Foreign travel permits system ZNZ |
| 1110 | [OCGS - Office Chief Government Statistician](http://www.ocgs.go.tz) | 🟢🇹🇿 | ❌ | Stats Zanzibar |

### 🇦🇺 34.6 Oceania

#### 🇦🇺 Austrália — [Toolkit completo](https://unishka.substack.com/p/osint-of-australia)

| # | Ferramenta | Tipo | API | Descrição |
|---|---|---|---|---|
| 1111 | [data.gov.au](https://data.gov.au) | 🟢🇦🇺 | 🟢 | Portal central open data AU |
| 1112 | [Geoscience Australia](https://www.ga.gov.au) | 🟢🇦🇺 | 🟢 | Spatial datasets + satellite imagery |
| 1113 | [DataWA](https://data.wa.gov.au) | 🟢🇦🇺 | 🟢 | WA government data (2500+ datasets) |
| 1114 | [AGOR - Aust Gov Orgs Register](https://www.directory.gov.au) | 🟢🇦🇺 | 🟡 | 1346 govt entities |
| 1115 | [ASIC Connect](https://asic.gov.au) | 🟡🇦🇺 | 🟡 | Australian Securities & Investments Commission |
| 1116 | [ABR (Australian Business Register)](https://www.abr.business.gov.au) | 🟢🇦🇺 | 🟢 | ABN lookup, free |
| 1117 | [ASX](https://www.asx.com.au) | 🟢🇦🇺 | 🟡 | Listed companies AU |
| 1118 | [Main Roads WA Open Data](https://data.mainroads.wa.gov.au) | 🟢🇦🇺 | 🟢 | Traffic + heavy vehicles WA |
| 1119 | [Crikey](https://www.crikey.com.au) | 🟡🇦🇺 | ❌ | Investigative AU subscription |
| 1120 | [Michael West Media](https://michaelwest.com.au) | 🟢🇦🇺 | ❌ | Investigative AU |
| 1121 | [The Conversation AU](https://theconversation.com/au) | 🟢🇦🇺 | 🟢 | Academic journalism AU |

---

### 📊 PRI-WORLD — Estatísticas e estrutura

```
40 países cobertos pela série UNISHKA OSINT World Series

América do Sul:  Brasil, Peru, Argentina, Ecuador, Venezuela, Colombia*
América Central: México, El Salvador, Cuba, Nicarágua
Europa:          UK, Itália, Espanha, Áustria, Albânia, Bulgária, Romênia,
                 Bielorrússia, Letônia, Grécia, Rússia
Ásia:            Índia, Israel, EAU, Catar, Iraque, Síria, Coreia do Norte,
                 Mongólia, Indonésia, Filipinas, Paquistão, Bangladesh,
                 Líbano, Nepal, Geórgia, Armênia, Azerbaijão, Uzbequistão
África:          África do Sul, Nigéria, Egito, Marrocos, Argélia, Sudão,
                 Tanzânia, Zanzibar
Oceania:         Austrália

* Colombia coberto pelo Mikel Viteri mas não citado nas URLs específicas
```

### 🧭 Como usar a seção PRI-WORLD

1. **Investigação cross-border**: Encontre o "junta comercial / company registry" oficial de cada país antes de cair em Aleph/OpenSanctions. Os dados primários estão **sempre** lá.

2. **VPN considerations**: Vários sistemas (Belarus EGR, India state-level land records, Russia portals após sanctions) exigem IP local. Use VPN comercial confiável (Mullvad, ProtonVPN) e considere implicações legais.

3. **Translation pipeline**: Combinar com seção 31 (LINGINT) — DeepL para idiomas europeus principais; NLLB-200 + Tesseract+PaddleOCR para árabe/persa/cirílico/CJK/hindi. Para georgiano/armênio/uzbeke, considerar Google Translate API ou self-host com Argos.

4. **Court records são país-específicos por design**: Brasil tem CNJ + JusBrasil; UK tem BAILII + Find Case Law; Rússia tem kad.arbitr.ru; EUA tem PACER. Não existe registro judicial global — a lista por país é insubstituível.

5. **Conflitos ativos** (Ukraine, Sudan, Syria, Israel-Palestine): há **toolkits especializados de tempo-real** linkados em cada país (DeepStateMap, Sudan Shahid, Airwars, +972 Magazine). Cruzar com ACLED para ground truth.

6. **Cuidado com captura de dados**: muitos registros nacionais (RENIEC PE, RENAPER AR, CPF/SUS BR) têm fricções intencionais para acesso massa. Não automatizar scraping — usa OpenSanctions/Aleph como abstração.

---



## 🔗 PIPELINE DE REFERÊNCIA (arquitetura) 🆕

> Como amarrar tudo numa stack coerente. Não é "a" arquitetura única — é **uma** arquitetura de referência que cobre as principais disciplinas listadas.

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                       INTELLIGENCE PIPELINE (REF v3)                          │
└───────────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
  │   COLLECTION LAYER  │    │  PROCESSING LAYER   │    │  ANALYSIS LAYER     │
  │  (DATAINT + INTs)   │───▶│  (LINGINT + AI)     │───▶│  (CTI + DARKINT)    │
  └─────────┬───────────┘    └──────────┬──────────┘    └──────────┬──────────┘
            │                           │                          │
            ▼                           ▼                          ▼
  • Subfinder / Amass         • spaCy NER                • OpenCTI graph
  • Shodan / Censys API       • DeepL / LibreTranslate   • Neo4j entity res
  • TorBot / Ahmia            • Whisper (audio→text)     • Maltego transforms
  • Telegram (Telethon)       • Tesseract OCR            • MISP IOC sharing
  • crt.sh + CTstream         • BERTopic                 • Hamilton 2.0
  • Sentinel/Earthdata        • Embeddings → Qdrant      • Bot Sentinel
  • USGS / FIRMS              • Sentiment analysis       • Botometer X
  • B3 / FAOSTAT API          • Image hashing            • LLM reasoning
                                                          (Claude/GPT/Llama)
                                       │
                                       ▼
            ┌──────────────────────────────────────────────────────┐
            │              STORAGE & ORCHESTRATION                  │
            │  Airflow / Prefect ──▶ Kafka ──▶ MinIO / DuckDB      │
            │  Postgres + pgvector + AGE  ───▶ Neo4j (graph)        │
            │  Qdrant / Weaviate (vector)  ───▶ Elasticsearch       │
            └────────────────────────┬─────────────────────────────┘
                                     │
                                     ▼
            ┌──────────────────────────────────────────────────────┐
            │            PRESENTATION & ACTION LAYER                │
            │  Grafana / Superset / Metabase dashboards            │
            │  Streamlit/Dash apps por analista                    │
            │  Alerting → Slack / TheHive cases                     │
            │  Takedowns → BRINT vendors (ZeroFox / Group-IB)       │
            └──────────────────────────────────────────────────────┘
```

### Stack mínima viável (MVP self-hosted)

Para começar pequeno:

```
Ingestion       │  Airflow / Prefect
Coleta OSINT    │  Subfinder + Amass + theHarvester (CYBINT)
Coleta dark     │  TorBot + OnionScan (DWINT)
Coleta social   │  Telethon + snscrape (SOCMINT)
NLP             │  spaCy + LibreTranslate + Whisper
Storage         │  Postgres + pgvector + AGE  (tudo em um)
Vector / RAG    │  Qdrant (separado quando crescer)
Graph           │  Apache AGE (extensão do Postgres) — não precisa Neo4j ainda
CTI orchestr.   │  MISP + OpenCTI (dois containers)
Dashboards      │  Grafana + Superset
LLM layer       │  Ollama (local) → LangChain → Claude/GPT API (cloud)
```

### Sinais de "hora de escalar"

| Sinal | O que adicionar |
|---|---|
| >10M docs/dia | Trocar Postgres+pgvector por Qdrant + Elasticsearch dedicados |
| >100M edges | Migrar Apache AGE → Neo4j ou TigerGraph |
| Multi-time-zone team | Adicionar Kafka como event bus |
| Auditoria regulatória | Adicionar dbt + lineage (Marquez/OpenLineage) |
| LLM costs altos | Self-host Llama 3.1 / Qwen2.5 via vLLM ou Ollama em GPU dedicada |

---

## 📊 ESTATÍSTICAS FINAIS



```
═══════════════════════════════════════════════════════════
  📈 TOTAL DE FERRAMENTAS:  1121
═══════════════════════════════════════════════════════════

  🟢 Open source / free com API:    ~660  (≈ 59%)
  🟡 Freemium (free + paid tier):    ~280  (≈ 25%)
  🔵 Pago / Enterprise (com API):    ~95   (≈ 8%)
  ❌ Sem API (web/dataset apenas):   ~86   (≈ 8%)

═══════════════════════════════════════════════════════════
  📊 POR DISCIPLINA (v3.1):
═══════════════════════════════════════════════════════════

  OSINT (frameworks)              ┃  65 ferramentas
  CYBINT (infra/scanning)         ┃  57 ferramentas
  GEOINT / VISINT                 ┃  53 ferramentas
  ENVINT                          ┃  10 ferramentas
  AGRINT                          ┃   8 ferramentas
  FININT                          ┃  39 ferramentas
  IDINT                           ┃  12 ferramentas
  SOCMINT                         ┃  24 ferramentas
  TECHINT                         ┃  30 ferramentas
  DWINT (infra)                   ┃  12 ferramentas
  DARKINT (analytical)            ┃  15 ferramentas
  MASINT                          ┃  22 ferramentas
  LEAKINT                         ┃  18 ferramentas
  SINT (search/dorking)           ┃  16 ferramentas
  SIGINT                          ┃  15 ferramentas
  CTI platforms                   ┃  15 ferramentas
  DFIR                            ┃  11 ferramentas
  HARDINT                         ┃  10 hardware
  AI-OSINT                        ┃  19 ferramentas
  Telegram Bots & channels        ┃  (overview)
  PRI (Brasil)                    ┃  14 ferramentas
  Operating Systems               ┃  13 distros
  Public APIs                     ┃  14 sources
  Developer Toolkit               ┃  33 repos
  Frameworks & Lists              ┃  20 curated repos

  ─── v3 NEW DISCIPLINES ───
  HUMINT (cyber/digital)          ┃  25 ferramentas
  MEDINT                          ┃  24 ferramentas
  BRINT (Brand/DRP)               ┃  20 ferramentas
  DISINT (Disinfo/FIMI)           ┃  32 ferramentas
  LOGINT (Supply chain)           ┃  34 ferramentas
  LINGINT (NLP)                   ┃  34 ferramentas
  TRVINT (Travel)                 ┃  12 ferramentas
  DATAINT (Data engineering)      ┃  54 ferramentas

  ─── 🆕 v3.1 PRI-WORLD (UNISHKA) ───
  América do Sul (5 países)       ┃  42 ferramentas
  América Central + MX (4)        ┃  22 ferramentas
  Europa (12 países)              ┃  92 ferramentas
  Ásia (18 países)                ┃ 117 ferramentas
  África (8 países)               ┃  49 ferramentas
  Oceania (Austrália)             ┃  11 ferramentas
  ────────────────────────────────────
  TOTAL PRI-WORLD                 ┃ 333 ferramentas
                                    em 40 países
═══════════════════════════════════════════════════════════
```
```

---

## 🧱 OBSERVAÇÕES ARQUITETURAIS (v3 expandida)

### 1. DWINT vs DARKINT — diferença sutil mas operacional

- **DWINT** responde *"como acessar e indexar o darknet"* → Tor, Ahmia, TorBot.
- **DARKINT** responde *"que sinais de risco emergem do darknet (e canais adjacentes)"* → DarkOwl Vision, Flashpoint, Recorded Future, Hudson Rock.

Em pipelines reais, DWINT alimenta DARKINT.

### 2. MASINT é majoritariamente **fechado**

A maior parte do MASINT real (radar de mísseis, IR signatures de jatos, ELINT específico) está em sistemas classificados ($DIA, NSA, NRO$). O que listamos são **proxies abertos funcionalmente equivalentes**: USGS para sismologia, ADS-B Exchange para tracking aéreo, Safecast para radiação. Útil para verificação por *open source enthusiasts* (Bellingcat-style), não substitui MASINT estatal.

### 3. AI-OSINT é multiplicador, não substituto

LLMs como Claude e GPT são excelentes para *síntese, hipótese e geração de queries*; péssimos para *coleta primária* (não navegam tools com API key sem agente). Para pipelines, combine: LangChain/CrewAI orquestrando agentes → APIs (Shodan/Censys/etc.) → embeddings → grafo (Neo4j) → análise final por LLM.

### 4. Hardware OSINT é fronteira física

Flipper Zero, Proxmark3 e Pineapple não são "intel digital" — são extensões físicas de TECHINT/SIGINT. Útil em red team físico, perícia in loco, RFID research. ⚖️ Em muitas jurisdições o uso ofensivo é crime; pesquisa em ativos próprios sempre.

### 5. Telegram virou principal canal adjacente

Em 2024-2026 Telegram superou Twitter/X como canal preferido de threat actors, leaks e operações de influência (Russia/Ukraine war). Monitoramento de TG (via TGStat, Telethon, Telepathy) é hoje camada **obrigatória** de qualquer CTI maduro.

### 6. Não existe "Palantir open source"

Plataformas comerciais (Palantir, Babel Street, Maltego, Cellebrite) combinam UI + orchestration + datasets proprietários. O equivalente open source é montado: **MISP + OpenCTI + IntelOwl + Neo4j + LangChain + dashboards Grafana**. Custo: tempo de engenharia, não licença.

### 7. LGPD/GDPR pesa cada vez mais ⚖️

Bots TG de "consulta CPF" e similares operam ilegalmente sob LGPD. Plataformas listadas aqui sem 🇧🇷 e que extraem dados de cidadãos brasileiros (Pipl, Clearbit em pessoa física) podem violar LGPD em uso comercial. Consulte DPO antes de produção.

### 8. HUMINT digital ≠ HUMINT clássico 🆕

Operações cyber HUMINT via sock puppets parecem "OSINT++" mas operacionalmente são uma disciplina diferente: exigem **OPSEC rigorosa** (browser isolation, identidades nascidas com legend de meses), **legal review** prévia e governança de prova (chain of custody via Hunchly). Sem isso, evidências caem em processo. Em Brasil, vHUMINT contra targets locais é zona cinza ampla — sempre validar com jurídico.

### 9. DISINT vai além de fact-check 🆕

Hamilton 2.0, EUvsDisinfo e Botometer são pontas visíveis de uma camada profunda de **counter-FIMI**. A maturidade de uma operação DISINT mede-se por: (a) tempo de detecção de CIB, (b) atribuição (quem está por trás), (c) narrativa explicada ao público. Apenas debunkar fact-by-fact perdeu valor — narrativa adversária precisa ser desmontada estruturalmente.

### 10. LOGINT é o "novo FININT" geopolítico 🆕

Pós-Ukraine, sanctions enforcement passou a depender pesadamente de tracking de **carga física** (containers, AIS spoofing, dark fleets). Vizion, project44 e MarineTraffic não são só ferramentas comerciais de logística — são camadas de inteligência usadas por OFAC, EEAS e jornalismo investigativo (Bellingcat). Combine com OpenCorporates + GLEIF para mapear o **dono** por trás da carga.

### 11. LINGINT viabiliza tudo o resto 🆕

Sem boa MT (DeepL, NLLB) e NER multi-language (spaCy + transformers), todo OSINT em russo, chinês, árabe, persa cai em ruído. LINGINT não é opcional para qualquer operação séria fora do espaço anglófono. Self-host de LibreTranslate + LLM local (Qwen2.5 forte em CN) reduz custos e evita exfiltrar conteúdo sensível para APIs cloud.

### 12. DATAINT é o "esqueleto invisível" 🆕

Pipelines de intel falham mais por engenharia de dados ruim do que por falta de ferramentas. Airflow mal configurado, vector DB sem hybrid search (semântico + keyword), graph sem entity resolution decente — qualquer um derruba a operação. A regra: **80% do orçamento de uma intel platform vai para DATAINT**; 20% para as INT-tools listadas. Quem inverte isso constrói brinquedo, não plataforma.

---

## 🚀 PRÓXIMOS PASSOS SUGERIDOS

- **Pipeline unificado**: Airflow/Prefect chamando subset destas APIs
- **Graph DB central** (Neo4j) para entity resolution e link analysis
- **API gateway** `/intel/query` agregando OSINT + CYBINT + FININT + GEOINT + DARKINT
- **Dashboard situational awareness** (Grafana / Kibana)
- **AI orchestration layer**: agentes LangChain/CrewAI/AutoGen consultando o stack
- **Compliance layer**: LGPD/GDPR + ToS enforcement antes de cada coleta
- **Self-hosted alternativas comerciais**:
  - Shodan → IVRE
  - Maltego → OpenCTI graph view
  - DarkOwl → MISP + custom TorBot pipeline + LLM clustering

---

## ⚖️ AVISO LEGAL

Este documento é **referência educacional**. O uso de qualquer ferramenta aqui listada deve respeitar:

- Leis locais (LGPD no Brasil, GDPR na UE, CFAA nos EUA, CCPA na Califórnia, etc.)
- Termos de Serviço de cada plataforma
- Direitos individuais à privacidade
- Princípios éticos de pesquisa em segurança
- Autorização explícita por escrito para qualquer assessment ativo

**Reconhecimento, monitoramento, ou correlação de dados sobre indivíduos sem base legal pode constituir crime.** Hardware como Pineapple e Bash Bunny pode caracterizar interceptação ilegal em diversas jurisdições. Bots TG que retornam dados pessoais de cidadãos via número/email violam LGPD/GDPR e podem expor o operador a sanções.

---

## 📝 FONTES E CRÉDITOS

Esta v3 incorpora ativamente (cumulativo desde v1):

**Repositórios core:**
- [rawfilejson/awesome-osint-arsenal](https://github.com/rawfilejson/awesome-osint-arsenal) — 1100+ tools, 50+ categorias
- [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) — Claude skills para offensive recon
- [public-apis/public-apis](https://github.com/public-apis/public-apis) — diretório universal de APIs
- [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) — lista canônica OSINT
- [osintambition/Social-Media-OSINT-Tools-Collection](https://github.com/osintambition/Social-Media-OSINT-Tools-Collection) — SOCMINT específico

**Fontes doutrinárias e analíticas:**
- ODNI MASINT Primer (2022) — definição doutrinária de MASINT
- [DarkOwl](https://www.darkowl.com) — definição e produto do DARKINT™
- [Grey Dynamics](https://greydynamics.com) — primers em MASINT, SOCMINT, HUMINT
- [Intel 471 cyber HUMINT series](https://www.intel471.com/blog) — cyber HUMINT applied
- [RDCTD](https://rdctd.pro) — tradecraft HUMINT prático
- [CrowdStrike HUMINT cybersecurity primer](https://www.crowdstrike.com/cybersecurity-101/threat-intelligence/human-intelligence-humint/)
- Bellingcat Online Investigations Toolkit (2024)
- [EUvsDisinfo](https://euvsdisinfo.eu) — operação anti-disinfo EU East StratCom
- [EEAS FIMI Toolkit (2024)](https://euvsdisinfo.eu/how-to-use-osint-tools-to-investigate-identity-based-disinformation-fimi/)
- [Hamilton 2.0 (GMF)](https://securingdemocracy.gmfus.org/hamilton-dashboard/)
- [RAND — Tools that Fight Disinformation](https://www.rand.org/research/projects/truth-decay/fighting-disinformation/search.html)
- [PNNL MedINT](https://www.pnnl.gov/projects/medint) — definição operacional moderna de MEDINT
- [Taylor & Francis MEDINT special issue](https://think.taylorandfrancis.com/special_issues/medical-intelligence-history-theory-and-practice/)
- [ShadowDragon OSINT Techniques (2026)](https://shadowdragon.io/blog/osint-techniques/) — Nico Dekens

**Vendor & industry intelligence:**
- ZeroFox, Group-IB, Cyberint, Fortra (PhishLabs), EBRAND, Allure Security, BrandShield, Corsearch, Red Points — para BRINT
- Vizion, project44, FourKites, Flexport, Maersk Spot, Cirium — para LOGINT
- DeepL, Hugging Face, NLP Cloud, Eden AI — para LINGINT
- DarkOwl, Recorded Future, Flashpoint, Hudson Rock, KELA, Constella — para DARKINT
- Apify (Immigration & Travel MCP) — para TRVINT
- Chainalysis, TRM Labs, Elliptic, CipherTrace — para FININT crypto

**🆕 PRI-WORLD série (v3.1):**
- [UNISHKA Research Service](https://unishka.com) — Aram Bawer (abawer@unishka.com), Alaska-based anti-corruption research org. **OSINT World Series** ([sumário](https://unishka.com/osint-world-series/)) cobre ~40 países gratuitamente sob CC.
- **Mikel Viteri** (LATAM) — toolkits Venezuela, Colômbia, Argentina, Peru, Brasil. [LinkedIn](https://www.linkedin.com/in/mikel-viteri-0704611ab/).
- **Tausif Akbar** — Bangladesh toolkit.
- **Clara Rodriguez Chirino** — Spain toolkit.
- **David-Alex Mendelsohn** — UK toolkit. [LinkedIn](https://www.linkedin.com/in/davidmendels0hn/).
- **OSINT-for-Countries v2.0 project** — fonte dos toolkits Síria/UAE/outros (citado pela UNISHKA).
- Toolkits país-específicos derivados: [OSINT Brazuca](https://fellipematos.github.io/osint-brazuca-mkdocs/) (Fellipe Matos, BR), [OSINT MX](https://github.com/e-m3din4/osintximss), [paulpogoda OSINT-CSE](https://github.com/paulpogoda/OSINT-CSE) (RU CSEs), [OSINT-Tools-UK](https://github.com/paulpogoda/OSINT-Tools-UK), [OSINT-Tools-Israel](https://github.com/ranlo/OSINT-Tools-Israel) (ranlo).

**Listas auxiliares:**
- Lista de 40 repos GitHub "realmente úteis" (developer toolkit + AI agents)
- [Public APIs](https://github.com/public-apis/public-apis) categorização

---

> 📌 **Mantenedor**: snapshot Maio/2026. URLs, status de API, licenças e legalidade mudam frequentemente — sempre verifique antes de implantar em produção.
>
> 🔄 **Próxima atualização sugerida** (v4): trimestral, com foco em:
> - DARKINT/CTI (cenário move-se rápido)
> - Novos modelos AI-OSINT (especialmente agentes browser-use e agentic RAG)
> - **Counter-deepfake** (Reality Defender, Intel FakeCatcher amadurecendo)
> - **Sat-AI fusion** (modelos VLM ground/sat combinados — fronteira de pesquisa)
> - **MCP servers** para intel (padrão de Anthropic ganhando tração — Apify já listado, mais virão)

---

## 🩺 HEALTH CHECK — Verificação de Integridade do Repo

> **Snapshot Maio/2026**: 1151 URLs únicas neste README foram testadas automaticamente em paralelo (HTTP HEAD/GET, timeout 15s, follow redirects).

### Metodologia usada

```bash
# Script Python async com aiohttp (incluído em /home/claude/intel_stack/check_urls.py)
# Saída: TSV com URL | status | final_url | error
# Concorrência: 30 conexões simultâneas
# Headers: User-Agent Chrome/120 + Accept padrão
```

### Resultados agregados

```
✅ CONFIRMED OK (2xx):                 183    (GitHub repos validados diretamente)
⚠️ ENV-BLOCKED (proxy 403):           930    (sites reais cujo proxy do ambiente
                                              bloqueia; precisam validação manual)
🌐 DNS uncertain:                       26    (DNS pode ser bloqueado pelo ambiente
                                              ou domínio realmente extinto)
❌ CONFIRMED DEAD:                       8    (verificado externamente)
⏭️ SKIPPED (onion/local):                2
```

### ❌ URLs Confirmadas Mortas ou com Problemas — CORRIGIDAS NESTA VERSÃO

| Tool # | Original (errado) | Corrigido / Status |
|---|---|---|
| 13 | `i3visio/osrframework` | Repo sequestrado em 2024-25 (redireciona p/ solana-mev-bot). Usar mirror `Cdaprod/OSINT.osrframework` |
| 54 | `erfanoabdi/ExifLooter` | URL correta: `aydinnyunus/exifLooter` |
| 117 | `jakewarren/certstream-server` | URL correta: `CaliDog/certstream-server` |
| 220 | `ciphertrace.com` | Produtos Armada/Inspector/Sentry **descontinuados em 03/2024** (Mastercard) |
| 260 | `Alb-310/TeleGram-OSINTer` | Nome real é `Alb-310/Geogramint` (archived Sep/2024) |
| 801 | `amallulla.pe` | URL real era `redamallulla.pe`; **rede descontinuada após 2024** |
| 1079 | `github.com/dominion-africa` | Org renomeada; usar `dominion.africa` (site) |

### ⚠️ URLs com DNS uncertain — REQUEREM VALIDAÇÃO MANUAL pelo usuário

Estes domínios deram falha de DNS no nosso ambiente de teste. **Podem estar OK em rede normal** (vários gov sites bloqueiam ranges IP de cloud providers), ou **podem realmente estar offline**. Validar antes de usar:

```
🌐 Possivelmente OK (gov + ativos conhecidos, bloqueio por IP filter):
   - data.gov.za, data.gov.qa, data.mainroads.wa.gov.au
   - gripe.fiocruz.br, bdqueimadas.inpe.br (Fiocruz/INPE bloqueiam cloud)
   - lupa.uol.com.br (confirmed alive via search — Cloudflare-protected)
   - developer.maerskline.com
   - www.pajak.go.id, www.rera.up.gov.in (gov com geo-blocking)
   - trivedicentre.ashoka.edu.in (Ashoka University)

⚠️ Status duvidoso (verificar antes de citar):
   - animals.gov.il (Tagged Animal Registry — sensível LGPD/Privacy)
   - cendes-ucv.edu.ve (UCV — academic VE pode estar com infra problemática)
   - sudanopendataportal.com (Sudão em guerra desde 2023)
   - confidencial.com.ni (Nicarágua — perseguição política a jornalistas)
   - oneid.uz, onlinetbs.brela.go.tz, www.zanvibali.go.tz (gov pequenos)
   - www.companies.am, www.niid.com.ng (registries nacionais)
   - www.toplum.tv (Azerbaijan — outlet em exílio, instável)
   - cyberpartisans.org (Belarus hacktivist — pode estar com mirror em rotação)
   - observatoriovenezolanofakenews.com (VE — pressão estatal)
   - centreforinformationresilience.org/sudan-witness/ (CIR — verificar path)
   - darksearch.io (motor de busca darkweb — pode ter encerrado)
```

### 🛠️ Como rodar sua própria verificação periódica

**Recomendação**: re-rodar trimestralmente. URLs deste setor (intel/OSINT/gov) têm taxa de mortalidade ~10-15% ao ano.

```bash
# 1. Extrair URLs do README
grep -oE 'https?://[^)"`> ]+' README.md | sed 's/[).,:]*$//' | sort -u > urls.txt

# 2. Script async (Python 3.10+)
pip install aiohttp
python3 check_urls.py > url_status.tsv

# 3. Filtrar reais 4xx/5xx (excluindo seu proxy se houver)
awk -F'\t' '$2 ~ /^(404|410|451)$/' url_status.tsv

# 4. Para URLs gov bloqueadas por IP filter: 
#    - usar VPN comercial residencial (não datacenter)
#    - testar via navegador real (Mullvad Browser preferido)
#    - validar via Wayback Machine se site removido:
#      https://web.archive.org/web/*/URL
```

### 📦 Limitações conhecidas desta validação

1. **Proxy environment**: nosso ambiente de teste tem outbound HTTP restrito a um whitelist de domínios (github.com, pypi.org, npmjs.com, archive.ubuntu.com, etc.). URLs fora dessa whitelist retornam 403 do proxy, **não do site real**. Por isso 930 dos 1151 deram "403" — falso positivo de mortalidade.

2. **HEAD requests**: alguns servidores retornam 405 (Method Not Allowed) para HEAD. Fizemos fallback automático para GET, mas alguns CDN agressivos (Cloudflare, Akamai) bloqueiam mesmo GET sem cookies/JS.

3. **DNS environment**: o resolver DNS local pode não ter acesso a TLDs exóticos ou domínios novos. DNS_FAIL ≠ domínio morto. Sempre validar externamente.

4. **Resposta dinâmica**: sites Substack, Notion, Cloudflare-protected podem retornar HTTP 403/503 para bots mesmo válidos. Usar Wayback Machine como cross-check.

5. **Decay rate**: este README contém URLs de **2019-2026**; ~5-10% delas devem ter migrado entre o write-time e a leitura.

### 🔍 Próximas ações sugeridas

| Prioridade | Ação |
|---|---|
| 🔴 Alta | Validar manualmente as 26 URLs DNS-uncertain (browser real) |
| 🟡 Média | Adicionar `archived_at` field em cada tool (Wayback URL fallback) |
| 🟡 Média | Script CI mensal que abre Issues quando URLs morrem (GitHub Actions cron + linkchecker) |
| 🟢 Baixa | Mover validação para tool dedicado tipo [lychee](https://github.com/lycheeverse/lychee) ou [linkchecker](https://linkchecker.github.io/linkchecker/) |

---

## 🗺️ ROADMAP CONCEITUAL (v4+)

Áreas que devem entrar em futuras versões mas hoje ainda são muito incipientes ou closed-source para listagem útil:

- **QUANTINT** — Quantum Intelligence (criptoanálise post-quantum, sensing quântico)
- **NEUROINT** — Neurotech intelligence (BCIs, EEG-based authentication)
- **SPACEINT** — Space domain awareness comercial (LeoLabs, Slingshot, ExoAnalytic)
- **CULTINT** — Cultural intelligence (anthropological OSINT estruturado)
- **OPSINT** — Operational security intelligence (counter-surveillance digital)
- **DEEPFAKE-INT** — Disciplina dedicada (hoje subset de DISINT)

Sugestões e PRs são bem-vindos.
