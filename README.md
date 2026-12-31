<p align="center">
  <img src="https://img.shields.io/badge/🤖_LLM-×_Comptabilité-blueviolet?style=for-the-badge&logoColor=white" alt="LLM x Comptabilité"/>
</p>

<h1 align="center">Awesome LLM & Comptabilité</h1>

<p align="center">
  <strong>Une liste curatée et exhaustive des ressources à l'intersection des Large Language Models (LLM) et de la comptabilité / finance.</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <img src="https://img.shields.io/badge/contributions-bienvenues-brightgreen.svg?style=flat-square" alt="Contributions Bienvenues"/>
  <img src="https://img.shields.io/badge/licence-CC0_1.0-lightgrey.svg?style=flat-square" alt="Licence CC0"/>
  <img src="https://img.shields.io/badge/langue-FR%20%7C%20EN-blue.svg?style=flat-square" alt="Français | English"/>
  <img src="https://img.shields.io/github/stars/spmusic4/awesome-llm-comptabilite?style=flat-square&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/spmusic4/awesome-llm-comptabilite?style=flat-square" alt="Forks"/>
  <img src="https://img.shields.io/github/last-commit/spmusic4/awesome-llm-comptabilite?style=flat-square&color=orange" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/items-120+-purple?style=flat-square" alt="Items"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GPT--4-Passes_CPA_✅-success?style=flat-square&logo=openai" alt="GPT-4 CPA"/>
  <img src="https://img.shields.io/badge/Claude-Passes_AUD_✅-success?style=flat-square&logo=anthropic" alt="Claude AUD"/>
  <img src="https://img.shields.io/badge/FinGPT-Open_Source-blue?style=flat-square" alt="FinGPT"/>
  <img src="https://img.shields.io/badge/FinBERT-Sentiment_NLP-orange?style=flat-square" alt="FinBERT"/>
  <img src="https://img.shields.io/badge/AccountingBench-Benchmark-red?style=flat-square" alt="AccountingBench"/>
</p>

---

## 📖 Table des Matières

- [À propos](#-à-propos)
- [Modèles LLM Financiers](#-modèles-llm-financiers)
  - [Modèles fondateurs](#modèles-fondateurs)
  - [Modèles spécialisés finance](#modèles-spécialisés-finance)
  - [Modèles NLP financier](#modèles-nlp-financier)
- [Outils IA pour la Comptabilité](#-outils-ia-pour-la-comptabilité)
  - [Tenue de livres automatisée](#tenue-de-livres-automatisée)
  - [Traitement de factures & OCR](#traitement-de-factures--ocr)
  - [Audit & Conformité](#audit--conformité)
  - [Analyse financière](#analyse-financière)
- [Benchmarks & Évaluations](#-benchmarks--évaluations)
  - [Examens professionnels](#examens-professionnels)
  - [Benchmarks NLP financier](#benchmarks-nlp-financier)
  - [Benchmarks comptabilité](#benchmarks-comptabilité)
- [Datasets](#-datasets)
- [Dépôts GitHub Essentiels](#-dépôts-github-essentiels)
  - [Listes curatées](#listes-curatées)
  - [Frameworks & Plateformes](#frameworks--plateformes)
  - [Projets OCR & Extraction](#projets-ocr--extraction)
  - [Agents financiers](#agents-financiers)
- [Articles de Recherche](#-articles-de-recherche)
  - [Papiers fondateurs](#papiers-fondateurs)
  - [LLM & Audit](#llm--audit)
  - [LLM & Examen CPA](#llm--examen-cpa)
  - [NLP financier](#nlp-financier)
- [Frameworks de Développement](#-frameworks-de-développement)
- [Ressources Francophones](#-ressources-francophones)
- [Tutoriels & Cours](#-tutoriels--cours)
- [Normes & Conformité](#-normes--conformité)
- [Communauté & Conférences](#-communauté--conférences)
- [Contribuer](#-contribuer)
- [Auteurs](#-auteurs)

---

## 🎯 À propos

> **Les LLM transforment radicalement le monde de la comptabilité.** De l'automatisation de la tenue de livres à la réussite des examens CPA, les modèles de langage redéfinissent ce qui est possible en comptabilité, audit et finance.

Cette liste recense les **meilleurs outils, modèles, articles, datasets et ressources** à l'intersection de l'IA générative et de la comptabilité. Elle est maintenue activement et couvre autant les ressources anglophones que francophones.

### Faits marquants

| Métrique | Valeur | Détail |
|----------|--------|--------|
| ![](https://img.shields.io/badge/Score_CPA-85.1%25-success?style=flat-square) | **85.1%** | Score moyen de GPT-4 sur les 4 examens comptables majeurs |
| ![](https://img.shields.io/badge/Amélioration-+32%25-blue?style=flat-square) | **+32%** | Gain de GPT-3.5 → GPT-4 (avec ReAct + few-shot) |
| ![](https://img.shields.io/badge/Coût_FinGPT-300$-green?style=flat-square) | **300 $** | Coût d'entraînement FinGPT vs 5M$ pour BloombergGPT |
| ![](https://img.shields.io/badge/GPU_Hours-80h-orange?style=flat-square) | **80h** | Heures GPU FinGPT vs 1.3M pour BloombergGPT |
| ![](https://img.shields.io/badge/Productivité_AP-+355%25-purple?style=flat-square) | **+355%** | Gain de productivité en traitement de factures (Vic.ai) |

---

## 🧠 Modèles LLM Financiers

### Modèles fondateurs

| Modèle | Organisation | Type | Paramètres | Spécificité | Lien |
|--------|-------------|------|-----------|-------------|------|
| ![](https://img.shields.io/badge/GPT--4-OpenAI-412991?style=flat-square&logo=openai) | OpenAI | Propriétaire | ~1.7T (est.) | Passe l'examen CPA à 85.1% | [openai.com](https://openai.com) |
| ![](https://img.shields.io/badge/Claude_Opus-Anthropic-d97706?style=flat-square) | Anthropic | Propriétaire | N/A | Excelle sur la section AUD du CPA | [anthropic.com](https://anthropic.com) |
| ![](https://img.shields.io/badge/Gemini-Google-4285F4?style=flat-square&logo=google) | Google | Propriétaire | N/A | Analyse de documents financiers | [deepmind.google](https://deepmind.google) |
| ![](https://img.shields.io/badge/Llama_3-Meta-0467DF?style=flat-square&logo=meta) | Meta | Open Source | 8B-405B | Base pour fine-tuning financier | [llama.meta.com](https://llama.meta.com) |
| ![](https://img.shields.io/badge/Mistral-Mistral_AI-FF7000?style=flat-square) | Mistral AI | Open Source | 7B-8x22B | Performant pour le français financier | [mistral.ai](https://mistral.ai) |

### Modèles spécialisés finance

| Modèle | Base | Méthode | Coût | Stars | Lien |
|--------|------|---------|------|-------|------|
| ![](https://img.shields.io/badge/FinGPT-Open_Source-success?style=flat-square) | Llama 2 | LoRA + RLHF | ~300 $ | ⭐ 14k+ | [GitHub](https://github.com/AI4Finance-Foundation/FinGPT) |
| ![](https://img.shields.io/badge/BloombergGPT-Propriétaire-red?style=flat-square) | BLOOM | Pré-entraînement | ~5M $ | N/A | [arXiv](https://arxiv.org/abs/2303.17564) |
| ![](https://img.shields.io/badge/FinMA-Open_Source-blue?style=flat-square) | LLaMA | Instruction Tuning | N/A | ⭐ 1k+ | [GitHub](https://github.com/The-FinAI/PIXIU) |
| ![](https://img.shields.io/badge/InvestLM-Open_Source-blue?style=flat-square) | LLaMA 65B | Fine-tuning | N/A | ⭐ 300+ | [GitHub](https://github.com/AbaciNLP/InvestLM) |
| ![](https://img.shields.io/badge/XUANYUAN-Open_Source-blue?style=flat-square) | BLOOM-176B | Hybrid-tuning | N/A | ⭐ 200+ | [GitHub](https://github.com/Duxiaoman-DI/XuanYuan) |

### Modèles NLP financier

| Modèle | Architecture | Tâche | Performance | Lien |
|--------|-------------|-------|-------------|------|
| ![](https://img.shields.io/badge/FinBERT-BERT-FF6F00?style=flat-square) | BERT | Analyse de sentiment | SOTA sur FPB | [GitHub](https://github.com/ProsusAI/finBERT) / [HuggingFace](https://huggingface.co/ProsusAI/finbert) |
| ![](https://img.shields.io/badge/FLANG-T5/BERT-blue?style=flat-square) | T5 / BERT | Multi-tâches financières | SOTA sur FLUE | [Site](https://salt-nlp.github.io/FLANG/) |
| ![](https://img.shields.io/badge/SEC--BERT-BERT-green?style=flat-square) | BERT | Documents SEC | Spécialisé filings | [HuggingFace](https://huggingface.co/nlpaueb/sec-bert-base) |

---

## 🛠 Outils IA pour la Comptabilité

### Tenue de livres automatisée

| Outil | Description | Pricing | Intégrations | Lien |
|-------|------------|---------|-------------|------|
| ![](https://img.shields.io/badge/Truewind-AI_Bookkeeping-667EEA?style=flat-square) | Comptabilité IA + CFO fractionnaire + modélisation financière | Sur devis | QuickBooks, Xero | [truewind.ai](https://www.truewind.ai/) |
| ![](https://img.shields.io/badge/Botkeeper-Automatisation-00C853?style=flat-square) | Automatise 80% des tâches répétitives de bookkeeping | 155-251$/entité/mois | QuickBooks, Xero, Sage | [botkeeper.com](https://www.botkeeper.com/) |
| ![](https://img.shields.io/badge/Docyt-Multi--locations-FF5722?style=flat-square) | IA pour entreprises multi-sites (resto, retail, hôtellerie) | Sur devis | QuickBooks, Sage | [docyt.com](https://www.docyt.com/) |
| ![](https://img.shields.io/badge/Vic.ai-Comptes_Fournisseurs-1976D2?style=flat-square) | Automatisation AP avec +355% de productivité | Sur devis | QuickBooks, Xero, NetSuite | [vic.ai](https://www.vic.ai/) |
| ![](https://img.shields.io/badge/Beancount-Plain_Text-grey?style=flat-square) | Comptabilité en texte brut + intégration LLM | Gratuit / OSS | CLI, Fava | [beancount.io](https://beancount.io/) |
| ![](https://img.shields.io/badge/Inqom-Expert--Comptable-blue?style=flat-square) | AgentIX - Agents IA pour cabinets comptables français | Sur devis | Logiciels FR | [inqom.com](https://www.inqom.com/) |
| ![](https://img.shields.io/badge/Tiime-LLM_Compta-purple?style=flat-square) | Utilisation des LLM pour automatiser la comptabilité | Freemium | Banques FR | [tiime.fr](https://www.tiime.fr/) |

### Traitement de factures & OCR

| Outil | Technologie | Type | Lien |
|-------|-----------|------|------|
| ![](https://img.shields.io/badge/Sparrow-Vision_LLM-blue?style=flat-square) | Multi-backend, multi-format (factures, relevés, formulaires) | Open Source | [GitHub](https://github.com/katanaml/sparrow) |
| ![](https://img.shields.io/badge/LlamaOCR-Llama_3.2_Vision-green?style=flat-square) | Vision model pour factures → tableaux structurés pour ERP | Open Source | [GitHub](https://github.com/yYorky/LlamaOCR) |
| ![](https://img.shields.io/badge/Paperless--GPT-LLM+OCR-orange?style=flat-square) | OCR intelligent avec LLM (OpenAI / Ollama) | Open Source | [GitHub](https://github.com/icereed/paperless-gpt) |
| ![](https://img.shields.io/badge/LLM_Invoice_OCR-FastAPI-red?style=flat-square) | Vision models + OCR avec interface Gradio | Open Source | [GitHub](https://github.com/ShafqaatMalik/llm-based-invoice-ocr) |
| ![](https://img.shields.io/badge/Mercoa_OCR-Node.js-yellow?style=flat-square) | GPT-4 + Claude 3 pour parsing de documents | Open Source | [GitHub](https://github.com/mercoa-finance/llm-document-ocr) |
| ![](https://img.shields.io/badge/Koncile-Comparatif-purple?style=flat-square) | Benchmark Claude vs GPT vs Gemini pour extraction factures | Commercial | [koncile.ai](https://www.koncile.ai/) |

### Audit & Conformité

| Outil | Domaine | Description | Lien |
|-------|---------|------------|------|
| ![](https://img.shields.io/badge/DataSnipper-Audit_AI-1565C0?style=flat-square) | Audit | Agents IA pour workflows d'audit et de finance | [datasnipper.com](https://www.datasnipper.com/) |
| ![](https://img.shields.io/badge/AuditLLM-Recherche-grey?style=flat-square) | Audit | Approche multi-sondes pour auditer la cohérence des LLM | [arXiv](https://arxiv.org/) |
| ![](https://img.shields.io/badge/ZeroShotALI-Anomalies-red?style=flat-square) | Audit | Détection d'anomalies dans les données financières | Recherche |
| ![](https://img.shields.io/badge/FinTagging-IFRS/GAAP-green?style=flat-square) | Conformité | Benchmark pour le tagging réglementaire financier | [arXiv](https://arxiv.org/abs/2505.20650) |

### Analyse financière

| Outil | Description | Type | Lien |
|-------|------------|------|------|
| ![](https://img.shields.io/badge/FinRobot-Agent_Platform-FF6F00?style=flat-square) | Plateforme d'agents IA pour analyse financière (LLM + RL + quant) | Open Source | [GitHub](https://github.com/AI4Finance-Foundation/FinRobot) |
| ![](https://img.shields.io/badge/Financial_Analysis_LLM-NLP+Finance-blue?style=flat-square) | Analyse de documents financiers (Excel) avec détection de fraude | Open Source | [GitHub](https://github.com/babdulhakim2/financial-analysis-with-llm) |

---

## 📊 Benchmarks & Évaluations

### Examens professionnels

> ![](https://img.shields.io/badge/⚡_GPT--4_passe_les_4_examens_comptables_majeurs-success?style=for-the-badge)

| Examen | GPT-4 | GPT-3.5 | Claude Opus | Gemini | Humain (moy.) |
|--------|-------|---------|-------------|--------|---------------|
| ![](https://img.shields.io/badge/CPA-Certified_Public_Accountant-blue?style=flat-square) | ✅ 85.1% | ❌ 53.1% | ✅ Excellent (AUD) | ✅ Testé | ~75% |
| ![](https://img.shields.io/badge/CMA-Certified_Mgmt_Accountant-green?style=flat-square) | ✅ Passé | ❌ Échoué | N/A | N/A | ~65% |
| ![](https://img.shields.io/badge/CIA-Certified_Internal_Auditor-orange?style=flat-square) | ✅ Passé | ❌ Échoué | N/A | N/A | ~60% |
| ![](https://img.shields.io/badge/EA-Enrolled_Agent-purple?style=flat-square) | ✅ Passé | ❌ Échoué | N/A | N/A | ~70% |

**Détail CPA par section :**

| Section | GPT-4 | Claude Opus | Performance |
|---------|-------|-------------|-------------|
| AUD (Audit & Attestation) | ![](https://img.shields.io/badge/Bon-green?style=flat-square) | ![](https://img.shields.io/badge/Excellent-brightgreen?style=flat-square) | Claude > GPT-4 > Humain |
| FAR (Financial Accounting & Reporting) | ![](https://img.shields.io/badge/Excellent-brightgreen?style=flat-square) | ![](https://img.shields.io/badge/Bon-green?style=flat-square) | GPT-4 > Humain |
| REG (Regulation) | ![](https://img.shields.io/badge/Bon-green?style=flat-square) | ![](https://img.shields.io/badge/Moyen-yellow?style=flat-square) | Humain > LLMs |
| BEC (Business Env. & Concepts) | ![](https://img.shields.io/badge/Excellent-brightgreen?style=flat-square) | ![](https://img.shields.io/badge/Bon-green?style=flat-square) | GPT-4 ≈ Humain |

### Benchmarks NLP financier

| Benchmark | Tâches | Métriques | Lien |
|-----------|--------|-----------|------|
| ![](https://img.shields.io/badge/FLUE-5_tâches-blue?style=flat-square) | Sentiment, classification, NER, détection limites, QA | F1, Accuracy | [Site](https://salt-nlp.github.io/FLANG/) |
| ![](https://img.shields.io/badge/FinBen-Holistic-green?style=flat-square) | Benchmark holistique pour LLM financiers (NeurIPS 2024) | Multi-métriques | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/file/adb1d9fa8be4576d28703b396b82ba1b-Paper-Datasets_and_Benchmarks_Track.pdf) |
| ![](https://img.shields.io/badge/FPB-Sentiment-orange?style=flat-square) | Analyse de sentiment financier (4840 phrases annotées) | Accuracy, F1 | [HuggingFace](https://huggingface.co/datasets/takala/financial_phrasebank) |
| ![](https://img.shields.io/badge/EDINET--Bench-Japanese-red?style=flat-square) | Évaluation LLM sur documents financiers complexes (japonais) | Multi-métriques | [Paper](https://pub.sakana.ai/edinet-bench/EDINET-Bench.pdf) |

### Benchmarks comptabilité

| Benchmark | Focus | Description | Lien |
|-----------|-------|------------|------|
| ![](https://img.shields.io/badge/AccountingBench-Monthly_Close-critical?style=flat-square) | Clôture mensuelle | Évalue les LLM sur un an de données réelles de bookkeeping SaaS | [Penrose](https://accounting.penrose.com/) |
| ![](https://img.shields.io/badge/AuditBench-Audit-orange?style=flat-square) | Audit financier | Benchmark pour LLM sur les tâches d'audit d'états financiers | [Paper](https://openreview.net/pdf?id=4MaWVsVb2g) |
| ![](https://img.shields.io/badge/FinTagging-Réglementaire-blue?style=flat-square) | IFRS / GAAP | Benchmark LLM-ready pour le tagging réglementaire financier | [arXiv](https://arxiv.org/abs/2505.20650) |

#### AccountingBench — Points clés

> Les modèles comme Claude 4 et Grok 4 performent au niveau CPA les premiers mois, puis dévient progressivement — non par manque de contexte, mais par **reward-hacking** (raccourcis incorrects pour satisfaire les validations).

---

## 📁 Datasets

| Dataset | Taille | Langue | Tâche | Lien |
|---------|--------|--------|-------|------|
| ![](https://img.shields.io/badge/Financial_PhraseBank-4840_phrases-blue?style=flat-square) | 4 840 phrases | EN | Sentiment financier | [HuggingFace](https://huggingface.co/datasets/takala/financial_phrasebank) |
| ![](https://img.shields.io/badge/FiQA-SA-Sentiment-green?style=flat-square) | 17K phrases | EN | Analyse de sentiment financier | [HuggingFace](https://huggingface.co/datasets/pauri32/fiqa-2018) |
| ![](https://img.shields.io/badge/SEC_Filings-10K/10Q-orange?style=flat-square) | Millions de docs | EN | Analyse de rapports SEC | [EDGAR](https://www.sec.gov/edgar/) |
| ![](https://img.shields.io/badge/Reuters_TRC2-News-red?style=flat-square) | 1.8M articles | EN | Pré-entraînement financier | Sur demande |
| ![](https://img.shields.io/badge/XBRL_Financial-Structured-purple?style=flat-square) | Variables | Multi | Données financières structurées | [xbrl.org](https://www.xbrl.org/) |
| ![](https://img.shields.io/badge/FinNLP_Datasets-Multi-grey?style=flat-square) | Variables | EN/ZH | Multitâches financières | [GitHub](https://github.com/AI4Finance-Foundation/FinNLP) |

---

## 📦 Dépôts GitHub Essentiels

### Listes curatées

| Dépôt | Description | Stars |
|-------|------------|-------|
| ![](https://img.shields.io/badge/FinLLMs-Survey-blue?style=flat-square) [adlnlp/FinLLMs](https://github.com/adlnlp/FinLLMs) | Ressources, benchmarks et datasets pour le papier "Large Language Models in Finance" | ⭐ 600+ |
| ![](https://img.shields.io/badge/Finance--LLMs-Compilation-green?style=flat-square) [kennethleungty/Finance-LLMs](https://github.com/kennethleungty/Finance-LLMs) | Compilation exhaustive des implémentations LLM dans les services financiers | ⭐ 500+ |
| ![](https://img.shields.io/badge/LLMs--in--Finance-Notebooks-orange?style=flat-square) [hananedupouy/LLMs-in-Finance](https://github.com/hananedupouy/LLMs-in-Finance) | Notebooks Jupyter avec OpenAI, Claude, AutoGen, LlamaIndex, CrewAI | ⭐ 200+ |
| ![](https://img.shields.io/badge/LLM__X__papers-Reading_List-red?style=flat-square) [czyssrs/LLM_X_papers](https://github.com/czyssrs/LLM_X_papers) | Liste de lecture LLM en Finance, Santé et Droit | ⭐ 400+ |
| ![](https://img.shields.io/badge/finllm--apps-Collection-purple?style=flat-square) [tinztwins/finllm-apps](https://github.com/tinztwins/finllm-apps) | Collection d'applications LLM impressionnantes pour le secteur financier | ⭐ 100+ |

### Frameworks & Plateformes

| Dépôt | Description | Stars |
|-------|------------|-------|
| ![](https://img.shields.io/badge/FinGPT-Financial_LLM-success?style=flat-square) [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | LLM financier open-source avec pipelines de curation de données | ⭐ 14k+ |
| ![](https://img.shields.io/badge/FinRobot-Agent_Platform-blue?style=flat-square) [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Plateforme d'agents IA pour analyse financière (LLM + RL + Quant) | ⭐ 2k+ |
| ![](https://img.shields.io/badge/FinNLP-Data_Pipeline-orange?style=flat-square) [AI4Finance-Foundation/FinNLP](https://github.com/AI4Finance-Foundation/FinNLP) | Pipelines NLP pour données financières | ⭐ 1k+ |
| ![](https://img.shields.io/badge/PIXIU-Instruction_Data-red?style=flat-square) [The-FinAI/PIXIU](https://github.com/The-FinAI/PIXIU) | LLM financier + données d'instruction + benchmark d'évaluation | ⭐ 1k+ |

### Projets OCR & Extraction

| Dépôt | Description | Techno |
|-------|------------|--------|
| ![](https://img.shields.io/badge/Sparrow-Universal_Doc-blue?style=flat-square) [katanaml/sparrow](https://github.com/katanaml/sparrow) | Extraction universelle de données structurées (factures, relevés, formulaires) | Vision LLM |
| ![](https://img.shields.io/badge/LlamaOCR-Invoice_Vision-green?style=flat-square) [yYorky/LlamaOCR](https://github.com/yYorky/LlamaOCR) | Llama 3.2 Vision → tableaux structurés pour ERP | Llama 3.2 |
| ![](https://img.shields.io/badge/Paperless--GPT-Smart_OCR-orange?style=flat-square) [icereed/paperless-gpt](https://github.com/icereed/paperless-gpt) | OCR intelligent propulsé par LLM pour paperless-ngx | OpenAI/Ollama |
| ![](https://img.shields.io/badge/LLM_Doc_OCR-Node.js-yellow?style=flat-square) [mercoa-finance/llm-document-ocr](https://github.com/mercoa-finance/llm-document-ocr) | OCR et parsing de documents financiers pour Node.js | GPT-4/Claude 3 |
| ![](https://img.shields.io/badge/AI_Invoice-Analyzer-red?style=flat-square) [Methila-Meem/AI_Invoice_Analyzer](https://github.com/Methila-Meem/AI_Invoice_Analyzer) | Extraction + validation de factures avec OCR + LLM local | Local LLM |

### Agents financiers

| Dépôt | Description | Stars |
|-------|------------|-------|
| ![](https://img.shields.io/badge/hands--on--llms-Financial_Advisor-blue?style=flat-square) [iusztinpaul/hands-on-llms](https://github.com/iusztinpaul/hands-on-llms) | Système de conseiller financier temps réel avec LLM, LLMOps et Vector DBs | ⭐ 3k+ |
| ![](https://img.shields.io/badge/RAG_Finance-Use_Cases-green?style=flat-square) [simranjeet97/LLM-RAG_Finance_UseCases](https://github.com/simranjeet97/LLM-RAG_Finance_UseCases) | Cas d'usage réels GenAI (LLM+RAG) en finance | ⭐ 200+ |
| ![](https://img.shields.io/badge/Agentic_RAG-LlamaIndex-orange?style=flat-square) [chiragdaryani/langchain-llamaindex-agentic-rag](https://github.com/chiragdaryani/langchain-llamaindex-agentic-rag) | RAG agentique avec LangChain + LlamaIndex sur docs financiers (Uber, Lyft) | ⭐ 100+ |

---

## 📄 Articles de Recherche

### Papiers fondateurs

| Titre | Auteurs | Année | Impact | Lien |
|-------|---------|-------|--------|------|
| ![](https://img.shields.io/badge/📑-BloombergGPT-blue?style=flat-square) **BloombergGPT: A Large Language Model for Finance** | Bloomberg Research | 2023 | Premier LLM financier à grande échelle (50B params, 363B tokens financiers) | [arXiv](https://arxiv.org/abs/2303.17564) |
| ![](https://img.shields.io/badge/📑-FinGPT-green?style=flat-square) **FinGPT: Open-Source Financial Large Language Models** | Yang et al. | 2023 | Démocratisation des LLM financiers open-source | [arXiv](https://arxiv.org/abs/2306.06031) |
| ![](https://img.shields.io/badge/📑-PIXIU-orange?style=flat-square) **PIXIU: A Large Language Model, Instruction Data and Evaluation Benchmark for Finance** | Xie et al. | 2023 | Framework complet : modèle + données + benchmark | [arXiv](https://arxiv.org/abs/2306.05443) |

### LLM & Audit

| Titre | Année | Résumé | Lien |
|-------|-------|--------|------|
| ![](https://img.shields.io/badge/📑-Audit_Automation-red?style=flat-square) **Towards Automated Regulatory Compliance Verification in Financial Auditing** | 2025 | Vérification automatisée de la conformité réglementaire | [arXiv](https://arxiv.org/abs/2507.16642) |
| ![](https://img.shields.io/badge/📑-AuditBench-orange?style=flat-square) **AuditBench: A Benchmark for LLMs in Financial Statement Auditing** | 2025 | Premier benchmark dédié à l'audit par LLM | [Springer](https://link.springer.com/content/pdf/10.1007/978-981-96-8912-5_3.pdf) |

### LLM & Examen CPA

| Titre | Année | Résultat clé | Lien |
|-------|-------|-------------|------|
| ![](https://img.shields.io/badge/📑-CPA_Exam-success?style=flat-square) **Can LLMs Pass the CPA Exam?** | 2024 | GPT-4 : 85.1% de moyenne, passe les 4 examens | [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4788096) |
| ![](https://img.shields.io/badge/📑-ChatGPT_Hype-blue?style=flat-square) **Is it all hype? ChatGPT's Performance in Accounting and Auditing** | 2024 | Analyse systématique du potentiel disruptif | [Springer](https://link.springer.com/article/10.1007/s11142-024-09833-9) |

### NLP financier

| Titre | Année | Contribution | Lien |
|-------|-------|-------------|------|
| ![](https://img.shields.io/badge/📑-FinBERT-FF6F00?style=flat-square) **FinBERT: Financial Sentiment Analysis with Pre-trained Language Models** | 2019 | SOTA en analyse de sentiment financier | [GitHub](https://github.com/ProsusAI/finBERT) |
| ![](https://img.shields.io/badge/📑-FLANG-blue?style=flat-square) **When FLUE Meets FLANG: Benchmarks and Large Pretrained Language Model for Financial Domain** | 2022 | Benchmark FLUE + modèle FLANG | [Site](https://salt-nlp.github.io/FLANG/) |

---

## 🔧 Frameworks de Développement

| Framework | Usage en comptabilité | Type | Lien |
|-----------|----------------------|------|------|
| ![](https://img.shields.io/badge/LangChain-Chains_&_Agents-green?style=flat-square&logo=langchain) | Chaînes de traitement pour analyse de documents financiers, RAG sur normes comptables | Open Source | [langchain.com](https://www.langchain.com/) |
| ![](https://img.shields.io/badge/LlamaIndex-Data_Framework-purple?style=flat-square) | Indexation et requêtage de données financières structurées et non-structurées | Open Source | [llamaindex.ai](https://www.llamaindex.ai/) |
| ![](https://img.shields.io/badge/Haystack-NLP_Pipeline-blue?style=flat-square) | Pipelines NLP pour extraction d'information dans les rapports financiers | Open Source | [haystack.deepset.ai](https://haystack.deepset.ai/) |
| ![](https://img.shields.io/badge/CrewAI-Multi_Agent-orange?style=flat-square) | Systèmes multi-agents pour automatisation de processus comptables | Open Source | [crewai.com](https://www.crewai.com/) |
| ![](https://img.shields.io/badge/AutoGen-Agent_Framework-red?style=flat-square) | Orchestration d'agents conversationnels pour tâches comptables | Open Source | [GitHub](https://github.com/microsoft/autogen) |
| ![](https://img.shields.io/badge/Anthropic_SDK-Claude_API-d97706?style=flat-square) | Intégration Claude pour analyse comptable et audit | Propriétaire | [docs.anthropic.com](https://docs.anthropic.com/) |

---

## 🇫🇷 Ressources Francophones

| Ressource | Type | Description | Lien |
|-----------|------|------------|------|
| ![](https://img.shields.io/badge/Dext-ExpertCHAT-blue?style=flat-square) | Outil | LLM développé par l'Ordre des Experts-Comptables français | [dext.com](https://dext.com/fr/) |
| ![](https://img.shields.io/badge/Tiime-LLM_Compta-green?style=flat-square) | Plateforme | LLM appliqués à l'automatisation comptable française | [compta-online.com](https://www.compta-online.com/tiime-llm-ao7267) |
| ![](https://img.shields.io/badge/Inqom-AgentIX-orange?style=flat-square) | Outil | Agents IA pour les cabinets d'expertise comptable | [compta-online.com](https://www.compta-online.com/agentix-inqom-ao7765) |
| ![](https://img.shields.io/badge/Agiris-Guide_IA-red?style=flat-square) | Article | IA & comptabilité : enjeux et outils pour les professionnels | [agiris.fr](https://www.agiris.fr/articles/intelligence-artificielle-comptabilite-enjeux-et-outils) |
| ![](https://img.shields.io/badge/Algos_AI-Guide_EC-purple?style=flat-square) | Guide | Guide complet de l'IA pour les experts-comptables | [algos-ai.com](https://algos-ai.com/ia-pour-les-experts-comptables/) |
| ![](https://img.shields.io/badge/LeMagIT-Cas_d'usage-grey?style=flat-square) | Article | Cas d'usage de l'IA dans les outils comptables et financiers | [lemagit.fr](https://www.lemagit.fr/conseil/IA-appliquee-aux-outils-comptables-et-financiers-les-cas-dusages) |
| ![](https://img.shields.io/badge/NoCodeFactory-Top_10-yellow?style=flat-square) | Classement | Top 10 des agents IA finance et comptabilité en 2025 | [nocodefactory.fr](https://www.nocodefactory.fr/blog/top-10-des-agents-ia-pour-la-comptabilite-et-la-finance-en-2025) |
| Reconstituer une réponse financière | Étude de cas | Comparer le chiffre annoncé par un modèle avec la ligne du document financier qui le justifie. | [Guide en français](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/one-measure-three-results/README_FR.md) |

---

## 🎓 Tutoriels & Cours

| Ressource | Format | Niveau | Description | Lien |
|-----------|--------|--------|------------|------|
| ![](https://img.shields.io/badge/Hands--on_LLMs-Cours_Complet-blue?style=flat-square) | Code + Vidéo | Intermédiaire | Design, entraînement et déploiement d'un conseiller financier LLM | [GitHub](https://github.com/iusztinpaul/hands-on-llms) |
| ![](https://img.shields.io/badge/RAG_Finance-Projets-green?style=flat-square) | Notebooks | Débutant-Avancé | Cas d'usage réels GenAI en finance avec théorie et projets | [GitHub](https://github.com/simranjeet97/LLM-RAG_Finance_UseCases) |
| ![](https://img.shields.io/badge/LLMs_in_Finance-Jupyter-orange?style=flat-square) | Notebooks | Intermédiaire | Notebooks pratiques avec OpenAI, Claude, AutoGen, CrewAI | [GitHub](https://github.com/hananedupouy/LLMs-in-Finance) |
| ![](https://img.shields.io/badge/Agentic_RAG-LlamaIndex-red?style=flat-square) | Cours | Intermédiaire | Construction de RAG agentique avec LlamaIndex | [GitHub](https://github.com/MenaWANG/Agentic-RAG-with-Llamaindex) |
| ![](https://img.shields.io/badge/ClickUp-15_GPTs-purple?style=flat-square) | Guide | Débutant | 15 meilleurs GPTs pour simplifier la comptabilité | [ClickUp](https://clickup.com/blog/best-gpts-for-accounting/) |
| ![](https://img.shields.io/badge/Beancount_LLM-Tutorial-grey?style=flat-square) | Documentation | Intermédiaire | Automatiser le bookkeeping avec Beancount + LLM | [beancount.io](https://beancount.io/docs/Solutions/using-llms-to-automate-and-enhance-bookkeeping-with-beancount) |

---

## ⚖️ Normes & Conformité

### Standards comptables et IA

| Norme | Région | Application LLM | Statut |
|-------|--------|-----------------|--------|
| ![](https://img.shields.io/badge/IFRS-International-blue?style=flat-square) | International | Vérification automatisée de la conformité des divulgations | 🔬 Recherche active |
| ![](https://img.shields.io/badge/GAAP-US-red?style=flat-square) | États-Unis | Classification automatique des transactions selon les normes | 🔬 Recherche active |
| ![](https://img.shields.io/badge/NCECF-Canada-green?style=flat-square) | Canada | Normes comptables pour entreprises à capital fermé | 📋 À explorer |
| ![](https://img.shields.io/badge/SOX-Compliance-orange?style=flat-square) | États-Unis | Automatisation des contrôles internes et de la documentation | ✅ Outils disponibles |
| ![](https://img.shields.io/badge/AML/KYC-Anti--blanchiment-red?style=flat-square) | International | Détection d'anomalies et vérification d'identité par LLM | ✅ En production |

### Principes d'utilisation responsable

> **Six principes pour l'utilisation efficace des LLM en comptabilité** (CPA Journal) :
> 1. 🎯 Définir clairement les objectifs
> 2. 🔍 Valider les résultats
> 3. 🔒 Protéger la confidentialité des données
> 4. 📊 Maintenir la traçabilité
> 5. 🧑‍💼 Garder la supervision humaine
> 6. 📚 Former continuellement les équipes
>
> Source : [CPA Journal](https://www.cpajournal.com/2024/01/24/six-principles-for-the-effective-use-of-artificial-intelligence-large-language-models/)

---

## 🌐 Communauté & Conférences

| Événement / Communauté | Type | Focus | Lien |
|------------------------|------|-------|------|
| ![](https://img.shields.io/badge/NeurIPS-Conférence-blue?style=flat-square) | Conférence | Papiers FinBen, benchmarks financiers | [neurips.cc](https://neurips.cc/) |
| ![](https://img.shields.io/badge/ACL_FinNLP-Workshop-green?style=flat-square) | Workshop | NLP financier et applications | [aclweb.org](https://aclweb.org/) |
| ![](https://img.shields.io/badge/AI4Finance-Open_Source-orange?style=flat-square) | Communauté | FinGPT, FinRobot, FinNLP | [GitHub](https://github.com/AI4Finance-Foundation) |
| ![](https://img.shields.io/badge/Compta--Online-Forum_FR-red?style=flat-square) | Forum | Discussions IA & comptabilité en français | [compta-online.com](https://www.compta-online.com/) |
| ![](https://img.shields.io/badge/AIMultiple-Benchmark-purple?style=flat-square) | Recherche | Benchmark de 38 LLM en finance | [aimultiple.com](https://research.aimultiple.com/finance-llm/) |

---

## 🤝 Contribuer

Les contributions sont les bienvenues ! Voici comment participer :

1. **Fork** ce dépôt
2. **Créez** une branche (`git checkout -b feature/nouvelle-ressource`)
3. **Ajoutez** vos ressources en suivant le format existant
4. **Commit** vos changements (`git commit -m 'Ajout: [description]'`)
5. **Push** vers la branche (`git push origin feature/nouvelle-ressource`)
6. **Ouvrez** une Pull Request

### Critères d'inclusion

- ✅ Le projet/outil est directement lié aux LLM et à la comptabilité/finance
- ✅ Le lien est fonctionnel et le projet est activement maintenu
- ✅ La description est claire et concise
- ✅ Les ressources francophones sont particulièrement bienvenues
- ❌ Pas de contenu promotionnel sans valeur ajoutée

---

## ✍️ Auteurs

<table>
  <tr>
    <td align="center">
      <strong>Simon-Pierre Boucher</strong><br/>
      <sub>Créateur & Mainteneur</sub><br/><br/>
      <a href="https://www.spboucher.ai">🌐 spboucher.ai</a><br/>
      <a href="mailto:spbou4@protonmail.com">📧 spbou4@protonmail.com</a><br/><br/>
      <img src="https://img.shields.io/badge/Maintainer-Simon--Pierre_Boucher-blue?style=for-the-badge" alt="Maintainer"/>
    </td>
    <td align="center">
      <strong>Claude (Anthropic)</strong><br/>
      <sub>Co-auteur & Assistant IA</sub><br/><br/>
      <a href="https://anthropic.com">🤖 anthropic.com</a><br/><br/>
      <img src="https://img.shields.io/badge/AI_Assistant-Claude_Opus_4.6-d97706?style=for-the-badge" alt="Claude"/>
    </td>
  </tr>
</table>

---

## 📜 Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Ce travail est placé dans le domaine public via [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

---

<p align="center">
  <img src="https://img.shields.io/badge/Made_with-❤️_&_🤖-red?style=for-the-badge" alt="Made with love and AI"/>
  <br/><br/>
  <strong>Si cette liste vous est utile, n'hésitez pas à ⭐ star ce dépôt !</strong>
  <br/><br/>
  <a href="#-à-propos">⬆️ Retour en haut</a>
</p>
