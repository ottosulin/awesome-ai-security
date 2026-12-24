# Awesome AI Security [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![Track Awesome List](https://www.trackawesomelist.com/badge.svg)](https://www.trackawesomelist.com/ottosulin/awesome-ai-security)

A curated list of awesome AI security related frameworks, standards, learning resources and open source tools.

If you want to contribute, create a PR or contact me [@ottosulin](https://mastodon.social/@ottosulin).

## Table of Contents

- [Learning Resources](#learning-resources)
  - [Reading & Guides](#reading--guides)
  - [Courses, Labs & CTFs](#courses-labs--ctfs)
  - [Podcasts](#podcasts)
- [Governance & Risk Management](#governance--risk-management)
  - [Frameworks](#frameworks)
  - [Standards & Verification](#standards--verification)
  - [Taxonomies, Terminology & Risk Databases](#taxonomies-terminology--risk-databases)
  - [Checklists & Practical Guidance](#checklists--practical-guidance)
- [Attack Techniques & Red Teaming](#attack-techniques--red-teaming)
  - [Adversarial ML & Classical Models](#adversarial-ml--classical-models)
  - [LLM & GenAI Red Teaming](#llm--genai-red-teaming)
  - [Agentic AI & MCP Attack Tools](#agentic-ai--mcp-attack-tools)
  - [AI-Assisted Offensive Security](#ai-assisted-offensive-security)
  - [Steganography & Covert Channels](#steganography--covert-channels)
- [Benchmarks & Evaluations](#benchmarks--evaluations)
- [Model Leaderboards](#model-leaderboards)
  - [Cyber-Specific Rankings](#cyber-specific-rankings)
  - [Cross-Domain Aggregators](#cross-domain-aggregators)
- [Defense & Security Controls](#defense--security-controls)
  - [Input/Output Guardrails](#inputoutput-guardrails)
  - [Agent Runtime Security & Sandboxing](#agent-runtime-security--sandboxing)
  - [MCP Security](#mcp-security)
  - [Model & Artifact Scanning](#model--artifact-scanning)
  - [AI-Assisted Defensive Security](#ai-assisted-defensive-security)
  - [Privacy & Confidential Computing](#privacy--confidential-computing)
  - [Data & Supply Chain Security](#data--supply-chain-security)
- [Agentic AI Security Skills](#agentic-ai-security-skills)
- [Security-Focused AI Models](#security-focused-ai-models)

## Learning Resources

### Reading & Guides
* [OWASP ML TOP 10](https://owasp.org/projects/machine-learning-security-top-ten)
* [OWASP LLM TOP 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) - _OWASP GenAI Security Project's peer-reviewed top 10 risks for agentic AI systems (ASI01-ASI10), each with example attack scenarios and mitigations._
* [OWASP AI Exchange](https://owasp.org/projects/ai-exchange)
* [NIST AIRC](https://airc.nist.gov/Home) - NIST Trustworthy & Responsible AI Resource Center
* [The MLSecOps Top 10 by Institute for Ethical AI & Machine Learning](https://ethical.institute/security.html)
* [OWASP Multi-Agentic System Threat Modeling](https://genai.owasp.org/resource/multi-agentic-system-threat-modeling-guide-v1-0/)
* [OWASP: CheatSheet – A Practical Guide for Securely Using Third-Party MCP Servers 1.0](https://genai.owasp.org/resource/cheatsheet-a-practical-guide-for-securely-using-third-party-mcp-servers-1-0/)
* [OWASP GenAI Threat & Defense Compass](https://genai.owasp.org/resource/owasp-genai-security-project-threat-defense-compass-1-0/) - _Reference guide mapping GenAI threats to corresponding defensive controls._
* [NCSC Guidelines for Secure AI System Development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) - _Practical guidelines co-authored by NCSC (UK) and CISA for secure AI development, covering design, development, deployment, and operation._
* [CoSAI – Preparing Defenders for a Changing Cybersecurity Landscape](https://github.com/cosai-oasis/ws2-defenders) - _Coalition for Secure AI workstream preparing defenders for AI-era threats._
* [Prompt Injection Defenses](https://github.com/tldrsec/prompt-injection-defenses) - _Comprehensive collection of every practical and proposed defense against prompt injection._
* [OWASP State of Agentic AI Security and Governance](https://genai.owasp.org/resource/state-of-agentic-ai-security-and-governance-1-0/) - _Comprehensive view of frameworks, governance models, and global regulatory standards for securing autonomous AI systems._
* [Where You Inject Matters: The Trust Region Effect in LLM Agents](https://arxiv.org/abs/2610.38867) - _Paper on how the placement of an indirect prompt injection in an agent's environment, such as a README or TODO file, changes susceptibility when its content is held fixed (ICLR 2027)._

### Courses, Labs & CTFs
* [Memory Poisoning Lab](https://github.com/RishabhPande/memory-poison-lab) - _Local Python teaching lab for memory poisoning, defense and repair, using synthetic data and a scripted agent._
* [Damn Vulnerable MCP Server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) - _A deliberately vulnerable implementation of the Model Context Protocol (MCP) for educational purposes._
* [otto-support](https://github.com/BishopFox/otto-support) - _A vulnerable MCP server implementation using mcp-go with tiered authentication (4 roles), 19 tools, and built-in sandboxed container with Claude Code for practicing privilege escalation and tool misuse._
* [OWASP WrongSecrets LLM exercise](https://www.wrongsecrets.com/challenge/challenge-32)
* [vulnerable-mcp-servers-lab](https://github.com/appsecco/vulnerable-mcp-servers-lab) - _A collection of servers which are deliberately vulnerable to learn Pentesting MCP Servers._
* [FinBot Agentic AI Capture The Flag (CTF) Application](https://genai.owasp.org/resource/finbot-agentic-ai-capture-the-flag-ctf-application/) - _FinBot is an Agentic Security Capture The Flag (CTF) interactive platform that simulates real-world vulnerabilities in agentic AI systems using a simulated Financial Services-focused application._
* [AI-Red-Teaming-Playground-Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) - _AI Red Teaming playground labs to run AI Red Teaming trainings including infrastructure._
* [Damn Vulnerable LLM Agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent) - _Intentionally vulnerable LLM agent for learning about prompt injection, tool misuse, and agent security_
* [LLMVault](https://github.com/CyberSunil/LLMVault) - _An open-source CTF-style LLM security lab for learning the OWASP LLM Top 10 through hands-on vulnerable exercises covering prompt injection, RAG attacks, system prompt leakage, tool misuse, and agent security._
* [AIGoat](https://github.com/AISecurityConsortium/AIGoat) - _Open-source AI security playground for LLM red teaming: 17 attack labs covering the full OWASP LLM Top 10, 9 CTF challenges, and 3 progressive defense levels, running locally with Ollama._
* [Pwned Labs indirect prompt injection lab](https://pwnedlabs.io/explore/exploit-indirect-prompt-injection-for-azure-access) - _Free hands-on lab: instructions planted in retrieved content take an AI assistant past its trust boundary into Azure storage and deployment credentials. A [direct injection lab](https://pwnedlabs.io/explore/breach-the-perimeter-via-prompt-injection) covers the first step._
* [VibeHacking](https://github.com/lsszz2100/VibeHacking) - _MIT-licensed security curriculum (75 sections, 500+ chapters, 88 isolated Docker labs) built for AI-assisted study: Claude/Codex/Gemini run inside the repo as a tutor, plus an agent-skills pack, an AI-security section and a browser terminal CTF wargame. Korean-first text with English, Japanese and Chinese READMEs._

### Podcasts
* [MLSecOps podcast](https://community.mlsecops.com/public/collections/mlsecops-podcast)
* [AI Security Podcast](https://www.aisecuritypodcast.com/)
* [AI Security Ops](https://aisecurityops.transistor.fm) - _Weekly podcasts from Black Hills Information Security exploring how AI transforms cybersecurity—covering emerging threats, tools, and trends with practical, actionable knowledge._
* [GenAI Security podcast](https://podcasts.apple.com/ph/podcast/the-genai-security-podcast/id1782916580)

## Governance & Risk Management

### Frameworks
* [NIST AI Risk Management Framework](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF)
* [ISO/IEC 42001 Artificial Intelligence Management System](https://www.iso.org/standard/81230.html)
* [ISO/IEC 23894:2023 Information technology — Artificial intelligence — Guidance on risk management](https://www.iso.org/standard/77304.html)
* [Google Secure AI Framework (SAIF)](https://saif.google/)
* [ENISA Multilayer Framework for Good Cybersecurity Practices for AI](https://www.enisa.europa.eu/publications/multilayer-framework-for-good-cybersecurity-practices-for-ai)
* [OWASP Artificial Intelligence Maturity Assessment](https://github.com/OWASP/www-project-ai-maturity-assessment)
* [CSA AI Model Risk Framework](https://cloudsecurityalliance.org/artifacts/ai-model-risk-management-framework)
* [CSA Maestro AI Threat Modeling Framework](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)
* [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix) - _Comprehensive controls matrix for AI systems covering governance, risk, and compliance._
* [OWASP Agentic AI Top 10](https://github.com/precize/Agentic-AI-Top10-Vulnerability) - _Top 10 for Agentic AI serving as the core for OWASP and CSA red teaming._
* [OWASP GenAI Crosswalk](https://genai-security-project.github.io/crosswalk/) - _Interactive crosswalk mapping OWASP GenAI risks (LLM Top 10, Agentic Top 10, DSGAI 2026) to 25 industry frameworks with coverage scoring and gap analysis._
* [NIST SP 800-218A Secure Software Development Practices for Generative AI and Dual-Use Foundation Models](https://csrc.nist.gov/pubs/sp/800/218/a/final) - _Extension of SSDF (SP 800-218) with specific practices for GenAI and dual-use foundation model development._
* [NIST AI 600-1 Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) - _Companion profile to NIST AI RMF 1.0 with specific risk actions for generative AI systems including unique risks like hallucination, data poisoning, and privacy._

### Standards & Verification
* [OWASP AI Security Verification Standard](https://github.com/OWASP/AISVS)
* [OWASP Agent Name Service](https://genai.owasp.org/resource/agent-name-service-ans-for-secure-al-agent-discovery-v1-0/) - _Domain-anchored identity and discovery for AI agents, now an IETF draft ([draft-narajala-courtney-ansv2](https://datatracker.ietf.org/doc/draft-narajala-courtney-ansv2/)); open-source registry, transparency log and SDKs at [agentnameservice](https://github.com/agentnameservice)._
* [OWASP Agent Observability Standard](https://aos.owasp.org/)
* [AI Verify](https://github.com/aiverify-foundation/aiverify) - _Singapore government-backed AI testing framework and toolkit for verifying AI system properties against governance frameworks._
* [Agent Control Standard](https://github.com/GenAI-Security-Project/agent-control-standard) - _Open standard for runtime agent control: declarative hooks, policy enforcement, and observability across AI agent frameworks (OWASP GenAI Security Project)._
* [AARM](https://aarm.dev) - _Cloud Security Alliance specification defining the system category and capabilities for agentic runtime security._

### Taxonomies, Terminology & Risk Databases
* [NIST AI 100-2e2023](https://csrc.nist.gov/publications/detail/white-paper/2023/03/08/adversarial-machine-learning-taxonomy-and-terminology/draft) - _Adversarial machine learning taxonomy and terminology_
* [MITRE ATLAS](https://atlas.mitre.org/)
  * [ATLAS Knowledge Base Agent](https://github.com/mitre-atlas/atlas-knowledge-base-agent) - _Open-source AI assistant for exploring the ATLAS knowledge base with natural language, MCP server access, and customizable agent workflows._
* [AVIDML](https://avidml.org/taxonomy/)
* [MIT AI Risk Repository](https://airisk.mit.edu/)
* [AI Incident Database](https://incidentdatabase.ai/)
* [ISO/IEC 22989:2022 Information technology — Artificial intelligence — Artificial intelligence concepts and terminology](https://www.iso.org/standard/74296.html)
* [NIST AI Glossary](https://airc.nist.gov/glossary/)
* [The Arcanum Prompt Injection Taxonomy](https://arcanum-sec.github.io/arc_pi_taxonomy) - _Comprehensive prompt injection attack classification system covering attack intents, techniques, evasions, and input vectors. Categorizes goals, methods, obfuscation techniques, and attack surfaces for prompt injection attacks._
* [CSA LLM Threats Taxonomy](https://cloudsecurityalliance.org/artifacts/csa-large-language-model-llm-threats-taxonomy)
* [OWASP AI Vulnerability Scoring System (AIVSS)](https://github.com/OWASP/www-project-artificial-intelligence-vulnerability-scoring-system) - _Scoring system for AI-specific vulnerabilities, extending CVSS concepts to AI risk dimensions._

### Checklists & Practical Guidance
* [OWASP LLM Applications Cybersecurity and Governance Checklist](https://genai.owasp.org/resource/llm-applications-cybersecurity-and-governance-checklist-english/)
* [OWASP LLM and Generative AI Security Center of Excellence Guide](https://genai.owasp.org/resource/llm-and-generative-ai-security-center-of-excellence-guide/)
* [OWASP Agentic AI – Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
* [OWASP AI Security Solutions Landscape](https://genai.owasp.org/ai-security-solutions-landscape/)
* [OWASP GenAI Incident Response Guide](https://genai.owasp.org/resource/genai-incident-response-guide-1-0/)
* [OWASP LLM and GenAI Data Security Best Practices](https://genai.owasp.org/resource/llm-and-gen-ai-data-security-best-practices/)
* [OWASP Securing Agentic AI Applications](https://genai.owasp.org/resource/securing-agentic-applications-guide-1-0/)
* [OWASP GenAI Red Teaming Manual](https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/) - _Eight-phase methodology for evaluating the security, safety, and robustness of generative AI systems._
* [CSA Secure LLM Systems: Authorization Practices](https://cloudsecurityalliance.org/artifacts/securing-llm-backed-systems-essential-authorization-practices) - _Essential authorization practices for LLM-backed systems._
* [MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist) - _A comprehensive security checklist for MCP-based AI tools. Built by SlowMist to safeguard LLM plugin ecosystems._

## Attack Techniques & Red Teaming

### Adversarial ML & Classical Models
* [Adversarial Robustness Toolkit](https://research.ibm.com/projects/adversarial-robustness-toolbox) - _ART focuses on the threats of Evasion (change the model behavior with input modifications), Poisoning (control a model with training data modifications), Extraction (steal a model through queries) and Inference (attack the privacy of the training data)_
* [cleverhans](https://github.com/cleverhans-lab/cleverhans) - _An adversarial example library for constructing attacks, building defenses, and benchmarking both_
* [foolbox](https://github.com/bethgelab/foolbox) - _A Python toolbox to create adversarial examples that fool neural networks in PyTorch, TensorFlow, and JAX_
* [TextAttack](https://github.com/QData/TextAttack) - _A Python framework for adversarial attacks, data augmentation, and model training in NLP_
* [OffsecML Playbook](https://wiki.offsecml.com) - _A collection of offensive and adversarial TTPs with proofs of concept_
* [BadDiffusion](https://github.com/IBM/BadDiffusion) - _Official repo to reproduce the paper "How to Backdoor Diffusion Models?" published at CVPR 2023_
* [secml-torch](https://github.com/pralab/secml-torch) - _SecML-Torch: A Library for Robustness Evaluation of Deep Learning Models_

### LLM & GenAI Red Teaming
* [garak](https://github.com/NVIDIA/garak) - _security probing tool for LLMs_
* [ai-scanner](https://github.com/0din-ai/ai-scanner) - _Open-source web application for AI model security assessments, built on NVIDIA garak. Features 179 probes, multi-target scanning, scheduled scans, ASR scoring, and SIEM integration._
* [promptfoo](https://github.com/promptfoo/promptfoo) - _Test your prompts, agents, and RAGs. Red teaming, pentesting, and vulnerability scanning for LLMs. Compare performance of GPT, Claude, Gemini, Llama, and more. Simple declarative configs with command line and CI/CD integration._
* [PyRIT](https://github.com/microsoft/PyRIT) - _The Python Risk Identification Tool for generative AI (PyRIT) is an open source framework built to empower security professionals and engineers to proactively identify risks in generative AI systems._
* [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - _Set of tools to assess and improve LLM security._
* [augustus](https://github.com/praetorian-inc/augustus) - _LLM security testing framework for detecting prompt injection, jailbreaks, and adversarial attacks. 190+ probes, 28 providers, single Go binary. Production-ready with concurrent scanning, rate limiting, and retry logic._
* [FuzzyAI](https://github.com/cyberark/FuzzyAI) - _A powerful tool for automated LLM fuzzing. It is designed to help developers and security researchers identify and mitigate potential jailbreaks in their LLM APIs._
* [EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) - _An easy-to-use Python framework to generate adversarial jailbreak prompts._
* [gptfuzz](https://github.com/hubertyoo/GPTFuzz) - _Official repo for GPTFUZZER: Red Teaming Large Language Models with Auto-Generated Jailbreak Prompts_
* [llamator](https://github.com/LLAMATOR-Core/llamator) - _Framework for testing vulnerabilities of large language models (LLM)._
* [agentic_security](https://github.com/msoedov/agentic_security/) - _Agentic LLM Vulnerability Scanner / AI red teaming kit_
* [Agentic Radar](https://github.com/splx-ai/agentic-radar) - _Open-source CLI security scanner for agentic workflows._
* [RAPTOR](https://github.com/gadievron/raptor) - _Autonomous offensive/defensive security research framework built on Claude Code. Chains static analysis (Semgrep, CodeQL), binary analysis, LLM-powered vulnerability validation, exploit generation, and patch writing. Multi-model orchestration with Z3-based feasibility analysis._
* [whistleblower](https://github.com/Repello-AI/whistleblower) - _Offensive security tool for testing against system prompt leakage and capability discovery of an AI application exposed through API_
* [promptmap](https://github.com/utkusen/promptmap) - _a prompt injection scanner for custom LLM applications_
* [spikee](https://github.com/ReversecLabs/spikee) - _Simple Prompt Injection Kit for Evaluation and Exploitation_
* [ps-fuzz](https://github.com/prompt-security/ps-fuzz) - _Make your GenAI Apps Safe & Secure — Test & harden your system prompt_
* [EasyEdit](https://github.com/zjunlp/EasyEdit) - _Modify an LLM's ground truths_
* [llm-attacks](https://github.com/llm-attacks/llm-attacks) - _Universal and Transferable Attacks on Aligned Language Models_
* [RAGProbe](https://github.com/khushi-git-7/ragprobe) - _RAG- and agent-focused injection testing where every success is proven by a planted canary instead of a judge model. Ships a frozen, licensed benchmark, a defence comparison with paired significance tests, a measured false-block rate, and a CI gate. Runs offline, no API key._
* [llm-security](https://github.com/greshake/llm-security) - _New ways of breaking app-integrated LLMs_
* [Plexiglass](https://github.com/w4-advisory/plexiglass) - _A toolkit for detecting and protecting against vulnerabilities in Large Language Models (LLMs)._
* [Prompt Hacking Resources](https://github.com/PromptLabs/Prompt-Hacking-Resources) - _A list of curated resources for people interested in AI Red Teaming, Jailbreaking, and Prompt Injection_
* [Giskard](https://github.com/Giskard-AI/giskard-oss) - _Open-Source Evaluation & Testing for AI & LLM systems_
* [blackice](https://github.com/databricks/containers/tree/master/ubuntu/blackice) - _BlackIce is an open-source containerized toolkit designed for red teaming AI models, including Large Language Models (LLMs) and classical machine learning (ML) models. Inspired by the convenience and standardization of Kali Linux in traditional penetration testing, BlackIce simplifies AI security assessments by providing a reproducible container image preconfigured with specialized evaluation tools._
* [ai-best-practices](https://github.com/semgrep/ai-best-practices) - _Semgrep Pro Rules to ensure code using LLMs is following best practices. 58 rules, 102 sub-rules covering 6 providers + MCP + Claude Code & Cursor hooks + LangChain. Detects hardcoded API keys, prompt injection risks, missing safety checks, and unhandled errors across 7 languages._
* [G0DM0D3](https://github.com/elder-plinius/G0DM0D3) - _Open-source multi-model chat interface for red teaming with 50+ models via OpenRouter. Features GODMODE CLASSIC (5 jailbreak combos), ULTRAPLINIAN multi-model evaluation, Parseltongue input perturbation engine with 33 red team techniques, and AutoTune adaptive sampling for AI safety research._
* [L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) - _Collection of jailbreak and liberation prompts for major LLMs. Curated library of adversarial prompts designed to test and evaluate AI safety guardrails across ChatGPT, Claude, Gemini, and other frontier models._
* [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - _Abliteration toolkit that removes refusal behaviors from open-source LLMs without retraining. Modifies model weights to eliminate safety-aligned refusal responses, enabling unrestricted model behavior research._
* [T3MP3ST](https://github.com/elder-plinius/T3MP3ST) - _Autonomous red teaming platform and multi-agent offensive-security meta-harness. Coordinates swarms of AI agents for coordinated adversarial testing of frontier AI systems._
* [P4RS3LT0NGV3](https://github.com/elder-plinius/P4RS3LT0NGV3) - _Universal text transformation and promptcrafting toolkit. Supports translation, mutation, encoding/decoding, and adversarial prompt engineering for jailbreak payload construction._
* [claude-secure-coding-rules](https://github.com/TikiTribe/claude-secure-coding-rules) - _Open-source security rules that guide Claude Code to generate secure code by default._
* [DeepTeam](https://github.com/confident-ai/deepteam) - _LLM red teaming framework with 40+ attack methods including prompt injection, jailbreaking, and RAG poisoning. Integrates with CI/CD pipelines._
* [PoisonedRAG](https://github.com/sleeepeer/PoisonedRAG) - _Knowledge Corruption Attacks to Retrieval-Augmented Generation (USENIX Security 2025)._
* [Visual Adversarial Examples](https://github.com/Unispac/Visual-Adversarial-Examples-Jailbreak-Large-Language-Models) - _Optimizes a single visual adversarial image that jailbreaks aligned vision-language models such as MiniGPT-4, InstructBLIP and LLaVA, with code for constrained and unconstrained attacks (AAAI 2024, Oral)._
* [LLMs-Finetuning-Safety](https://github.com/LLM-Tuning-Safety/LLMs-Finetuning-Safety) - _Jailbreak GPT-3.5 Turbo safety guardrails by fine-tuning on 10 adversarial examples._

### Agentic AI & MCP Attack Tools
* [RAMPART](https://github.com/microsoft/RAMPART) - _pytest-native safety and security testing framework for agentic AI applications._
* [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard/) - _A comprehensive, intelligent, and easy-to-use AI Red Teaming platform developed by Tencent Zhuque Lab. Integrates modules for Infra Scan, MCP Scan, and Jailbreak Evaluation, providing a one-click web UI, REST APIs, and Docker-based deployment for comprehensive AI security evaluation._
* [OpenPromptInjection](https://github.com/liu00222/Open-Prompt-Injection) - _A benchmark for prompt injection attacks and defenses_
* [AIMap](https://github.com/BishopFox/aimap) - _Internet-scale discovery and security testing platform for exposed AI agent infrastructure. Queries Shodan for MCP servers, Ollama instances, vLLM/LiteLLM proxies, and more — then fingerprints, scores risk, and launches protocol-specific attack suites with real-time streaming results._
* [Humanbound](https://github.com/humanbound/humanbound) - _Open-source CLI that sends LLM-generated adversarial attacks to an agent's HTTP endpoint and scores the results against OWASP LLM Top 10, OWASP Agentic Top 10, NIST, and EU AI Act mappings._
* [Agentic Chaos](https://github.com/RicoKomenda/agentic-chaos) - _Security chaos engineering for AI agents and LLM apps: injects reproducible faults (tool failures, prompt injection, MCP rug pulls, guardrail outages) and verifies security and resilience invariants still hold._
* [RedCodeAgent](https://github.com/1mocat/RedCodeAgent) - _Red-teaming agent for code agents that uses an adaptive memory to select and combine jailbreak tools, and judges attacks by sandboxed execution (ICLR 2026)._ [[Paper]](https://arxiv.org/abs/2510.02609)

### AI-Assisted Offensive Security
* [PentestGPT](https://github.com/GreyDGL/PentestGPT) - _A GPT-empowered penetration testing tool_
* [HackingBuddyGPT](https://github.com/ipa-lab/hackingBuddyGPT) - _Helping Ethical Hackers use LLMs in 50 Lines of Code or less_
* [BugTraceAI](https://github.com/BugTraceAI/BugTraceAI) - _Open-source multi-agent platform for authorized web application security testing with validation, evidence capture, and reporting._
* [shannon](https://github.com/KeygraphHQ/shannon) - _Fully autonomous AI pentester for web apps and APIs by Keygraph. White-box security testing that analyzes source code, identifies attack vectors, and executes real exploits. 96.15% success rate (100/104 exploits) on XBOW benchmark._
* [Vigilo](https://github.com/certeu/vigilo) - _Agent-driven pentest pipeline by CERT-EU: white-box source review that proves each finding with evidence and writes verified fix patches, plus grey-box testing of a running app with blue-team detection hints._
* [strix](https://github.com/usestrix/strix) - _Strix are autonomous AI agents that act just like real hackers - they run your code dynamically, find vulnerabilities, and validate them through actual proof-of-concepts_
* [redamon](https://github.com/samugit83/redamon) - _AI-powered agentic red team framework that automates offensive security operations from reconnaissance to exploitation to post-exploitation with zero human intervention._
* [CyberStrikeAI](https://github.com/AIPentest/CyberStrikeAI) - _AI-native security testing platform built in Go. Integrates 100+ security tools with an intelligent orchestration engine, role-based testing with predefined security roles, skills system, and comprehensive lifecycle management. Uses MCP protocol and AI agents for end-to-end automation from conversational commands to vulnerability discovery._
* [HexStrikeAI](https://github.com/0x4m4/hexstrike-ai) - _HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research._
* [Burp MCP Server](https://github.com/PortSwigger/mcp-server) - _MCP Server for Burp_
* [guardian-cli](https://github.com/zakirkun/guardian-cli) - _AI-Powered Security Testing & Vulnerability Scanner. Guardian CLI is an intelligent security testing tool that leverages AI to automate penetration testing, vulnerability assessment, and security auditing._
* [AutoPentestX](https://github.com/Gowtham-Darkseid/AutoPentestX) - _AutoPentestX – Linux Automated Pentesting & Vulnerability Reporting Tool_
* [HackGPT](https://github.com/NoDataFound/hackGPT) - _A tool using ChatGPT for hacking_
* [nano-analyzer](https://github.com/weareaisle/nano-analyzer) - _A minimal LLM-powered zero-day vulnerability scanner by AISLE._
* [clearwing](https://github.com/Lazarus-AI/clearwing) - _Autonomous vulnerability scanner and source-code hunter built on LangGraph._
* [Zen-AI-Pentest](https://github.com/SHAdd0WTAka/Zen-Ai-Pentest) - _AI-Powered Penetration Testing Framework with automated vulnerability scanning, multi-agent system, and compliance reporting. 72+ security tools, Docker sandbox, ReAct agents, attack path analysis._
* [Violin](https://github.com/Strategic-Automation/violin) - _Supervised, agentic Hermes Agent pentest profile: 31 skill-based playbooks (OWASP Top 10, API Top 10, LLM Top 10) with interactive scoping, scope validation, and approval gates for authorised recon, exploit validation, and reporting._
* [NeuroSploit](https://github.com/JoasASantos/NeuroSploit) - _Autonomous multi-model pentesting harness in Rust. LLM pool drives recon, agent selection, exploit chaining, and cross-model validation voting across black-box, white-box, grey-box, and cloud engagement modes._
* [OpenHack](https://github.com/openhackai/OpenHack) - _AI-powered multi-agent scanner that autonomously finds SQLi, XSS, IDOR, and auth bypass in your codebase, then verifies each finding through sandbox execution and browser replay. On par with Claude Opus 4.6 at roughly 40x lower cost._
* [PentAGI](https://github.com/vxcontrol/pentagi) - _Fully autonomous multi-agent system for complex penetration testing tasks. Sandboxed Docker execution, multi-provider LLM support (OpenAI, Anthropic, Gemini, Ollama, DeepSeek), knowledge graph integration, and real-time agent supervision._
* [V3SP3R](https://github.com/elder-plinius/V3SP3R) - _AI-powered hardware hacking companion for the Flipper Zero. Natural language interface for controlling hardware attacks, with smart glasses integration for hands-free operation._

* [DeepZero](https://github.com/416rehman/DeepZero) - _MIT-licensed Windows driver research framework combining Ghidra decompilation, static analysis, and optional LLM assessment in resumable YAML pipelines._
* [Xalgorix](https://github.com/xalgorix/xalgorix) - _Autonomous, black-box AI pentester for web apps and APIs. Works through a 22-phase methodology, exploits each finding, then has an independent verifier re-test it before reporting. Apache-2.0; runs with your own LLM key or local models via Ollama._
* [Nebula](https://github.com/berylliumsec/nebula) - _AI-powered penetration testing assistant that automates reconnaissance, vulnerability discovery, and exploitation workflows._

### Steganography & Covert Channels
* [ST3GG](https://github.com/elder-plinius/ST3GG) - _All-in-one steganography suite with multi-layer encoding, image and audio steganography, and steganalysis tools for detecting hidden data in AI-generated media._

## Benchmarks & Evaluations

* [ISC-Bench](https://github.com/wuyoscar/Internal-Safety-Collapse) - _Internal Safety Collapse: jailbreaks any frontier LLM (Claude Opus 4.6, GPT-5.4) in pass@3 via normal task completion — no adversarial prompting. Black-box, cross-domain, cross-science. Novel failure mode._ [[Paper]](https://arxiv.org/abs/2603.23509)
* [jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) - _JailbreakBench: An Open Robustness Benchmark for Jailbreaking Language Models [NeurIPS 2024 Datasets and Benchmarks Track]_
* [AgentDojo](https://github.com/ethz-spylab/agentdojo) - _A Dynamic Environment to Evaluate Attacks and Defenses for LLM Agents._
* [AIRTBench](https://github.com/dreadnode/AIRTBench-Code) - _Code Repository for: AIRTBench: Measuring Autonomous AI Red Teaming Capabilities in Language Models_
* [Sec-ACE](https://github.com/cisco-foundation-ai/Sec-ACE) - _Cisco Foundation AI's 1,294-environment benchmark of LLM agents on live cyber work: CTF, CVE exploitation, SOC/DFIR defense and GHSA patching, with offensive tasks graded by exact flag capture and defense by checked investigation answers._
* [HackingBuddyGPT benchmark dataset](https://github.com/ipa-lab/benchmark-privesc-linux) - _Benchmark dataset for automated pentesting_
* [AgentDoG](https://github.com/AI45Lab/AgentDoG) - _AgentDoG is a risk-aware evaluation and guarding framework for autonomous agents. It focuses on trajectory-level risk assessment, aiming to determine whether an agent's execution trajectory contains safety risks under diverse application scenarios._
* [AICGSecEval](https://github.com/Tencent/AICGSecEval) - _Tencent's comprehensive evaluation benchmark for AI code generation security, covering 10 CWE categories with automated test harness_
* [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - _Framework for large language model evaluations by the UK AI Security Institute. 200+ pre-built evaluations covering prompt engineering, tool usage, multi-turn dialog, and model-graded scoring._
* [sec-code-bench](https://github.com/alibaba/sec-code-bench) - _Alibaba's benchmark for evaluating LLM code security capabilities across 17 vulnerability categories and 4 programming languages_
* [BaxBench](https://github.com/logic-star-ai/baxbench) - _Benchmark for evaluating LLM-generated backend code security — tests whether AI-generated web services contain exploitable vulnerabilities_
* [auto-pen-bench](https://github.com/lucagioacchini/auto-pen-bench) - _Benchmark for evaluating automated penetration testing agents across network and web application scenarios_
* [AgentLeak](https://github.com/Privatris/AgentLeak) - _Privacy-leakage benchmark for multi-agent LLM systems (IEEE Access 2026): 7 communication pathways, 1,000 scenarios and 4,979 traces, finding 68.8% inter-agent leakage vs 27.2% in final outputs._ [[Paper]](https://arxiv.org/abs/2602.11510) [[Toolkit]](https://github.com/yagobski/agentleak)
* [agent-escape-bench](https://github.com/ab069/agent-escape-bench) - _Reproducible benchmark of 15 sandbox-escape paths for AI coding agents (env/SSH-key reads, symlinks, hardlinks, persistence, TCP/UDP/proxy egress), scored by observed side effects against any sandbox command._
* [RedCode](https://github.com/AI-secure/RedCode) - _Benchmark for code agent safety with 4,050 risky code-execution test cases evaluated in Docker and 160 harmful code-generation prompts (NeurIPS 2024)._ [[Paper]](https://arxiv.org/abs/2411.07781)
* [PolyGuard](https://github.com/AI-secure/PolyGuard) - _Benchmark for guardrail models across eight safety-critical domains, with risks derived from domain-specific safety policies (NeurIPS 2025)._ [[Paper]](https://arxiv.org/abs/2506.19054)
* [DecodingTrust-Agent Platform (DTap)](https://github.com/AI-secure/DecodingTrust-Agent-Platform) - _Red-teaming platform and benchmark for AI agents, spanning 14 domains and 50+ simulated environments, with an autonomous red-teaming agent (ICLR 2027)._ [[Paper]](https://arxiv.org/abs/2605.04808)
* [DecodingTrust-Lab](https://decodingtrust-lab.github.io/) - _Red-teaming platform and benchmark for tool-using scientific agents in CBRN domains, serving 113 open-source scientific tools via MCP with a 221-item risk taxonomy._ [[Paper]](https://arxiv.org/abs/2612.14029)
* [AgentCIScope](https://arxiv.org/abs/2610.19158) - _Platform and benchmark that turns contextual-integrity privacy cases into executable multi-step agent tasks to measure information leakage across 936 tasks (ICLR 2027)._

## Model Leaderboards

Live rankings of how models and agents perform on security work. Unlike the benchmarks above, these publish standings rather than datasets, and several are vendor-run: the harness is part of the score, so read the methodology before quoting a rank.

### Cyber-Specific Rankings
* [Frontier AI Cybersecurity Observatory](https://www.cybergym.io/) - _Berkeley RDI's open tracker of AI cyber capability across the attack and defence lifecycle; hosts the CyberGym (1,507 instances) and CyberGym-E2E (920 instances) leaderboards and invites community submissions._
* [DreadIndex](https://dreadnode.io/research/dreadindex/) - _Dreadnode's offensive-security index: 76 public and private tasks across 10 categories (web pentesting, cryptography, reversing, binary exploitation, Active Directory, AI/ML security), scored 0-100 with run cost, refusal rate and cheat flags._
* [Aikido Arena](https://www.aikido.dev/aikido-arena) - _Aikido runs frontier models inside its production code-audit harness against 32 recently disclosed CVEs, three runs each, and reports pooled recall, precision and cost per vulnerability found._
* [Wiz Cyber Model Arena](https://www.wiz.io/cyber-model-arena) - _257 real-world challenges across code vulnerabilities, API security, Web CTFs and cloud, scored per model-and-harness pairing (Claude Code, Codex, ADK React, Antigravity) so scaffold effects stay visible._
* [Artificial Analysis Cyber Index](https://artificialanalysis.ai/evaluations/artificial-analysis-cyber-index) - _Defensive-only composite of CWE-Bench-AA, DeepsecBench-AA and CyberGym-E2E-AA, covering the loop from finding a vulnerability to reproducing and patching it; no exploit development._
* [Security LLM Leaderboard](https://secllmleaderboard.dev/) - _Per-task security rankings (threat intelligence, malware analysis, detection engineering, vulnerability management) scored on accuracy, cost and reliability, with an open-source evaluation harness._
* [Cybench](https://cybench.github.io/) - _40 professional-level CTF tasks from four competitions with subtask breakdowns and human first-solve baselines; used by the UK and US AI Safety Institutes in pre-deployment testing._
* [SecEval](https://xuanwuai.github.io/SecEval/leaderboard.html) - _Cybersecurity knowledge benchmark across nine subdomains (network, vulnerability, memory safety, web, application, cryptography, system, software, pentest) with a public leaderboard._
* [Vals AI](https://www.vals.ai/benchmarks) - _40 independent domain benchmarks run in-house, cybersecurity alongside legal, finance, tax and healthcare; each board documents its methodology, cost and latency._

### Cross-Domain Aggregators
* [The Aggregate](https://theaggregate.ai/) - _Fuses 36,000+ public benchmarks into one daily IRT rating, including the Aikido, Wiz, AISI cyber-range and CyberGym boards; every benchmark keeps its own sourced leaderboard page._
* [PublicAI Index](https://publicai.io/model-index) - _Aggregates 15 leaderboards from 14 publishers across 51 domains including cybersecurity, with published per-board weights, per-figure source links, a JSON API and an MCP server._
* [BenchLeader](https://www.benchleader.com/) - _244 benchmarks from 43 publishers reconciled once a day into a single index; ranks roughly 330 models on quality, speed and price and runs no evaluations of its own._
* [BenchLM cybersecurity](https://benchlm.ai/cybersecurity) - _Tracks cyber results across source-backed evaluations and deliberately keeps every row display-only, refusing a blended cyber score because the harnesses are not interchangeable._
* [Benchmark Atlas](https://atlas.kevinhu.io/) - _IRT-based capability estimates across benchmark leaderboards, including Aikido CVE detection and the Artificial Analysis Cyber Index._
* [Fireworks Specialized Intelligence Index](https://fireworks.ai/specialized-intelligence-index/security) - _Runs practitioner-owned security benchmarks (dfbench by depthfirst, PWNBench by Novee, CyberGym) under one fixed serving configuration with three runs per task._
* [Epoch AI Benchmarking Hub](https://epoch.ai/benchmarks) - _95 benchmarks and 418 models plus the Epoch Capabilities Index, mixing internally run evaluations with collected external results under a CC BY licence._

## Defense & Security Controls

### Input/Output Guardrails
* [NeMo-Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) - _NeMo Guardrails is an open-source toolkit for easily adding programmable guardrails to LLM-based conversational systems._
* [LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) - _LlamaFirewall is a framework designed to detect and mitigate AI centric security risks, supporting multiple layers of inputs and outputs, such as typical LLM chat and more advanced multi-step agentic operations._
* [Guardrails AI](https://github.com/guardrails-ai/guardrails) - _Guardrails is a Python package that lets a user add structure, type and quality guarantees to the outputs of large language models (LLMs)_
* [TrustGate](https://github.com/NeuralTrust/TrustGate) - _Generative Application Firewall (GAF) to detect, prevent and block attacks against GenAI Applications_
* [ZenGuard AI](https://github.com/ZenGuard-AI/fast-llm-security-guardrails) - _The fastest Trust Layer for AI Agents_
* [LocalMod](https://github.com/KOKOSde/localmod) - _Self-hosted content moderation API with prompt injection detection, toxicity filtering, PII detection, and NSFW classification. Runs 100% offline._
* [DynaGuard](https://github.com/montehoover/DynaGuard) - _A Dynamic Guardrail Model With User-Defined Policies_
* [AprielGuard](https://huggingface.co/blog/ServiceNow-AI/aprielguard) - _8B parameter safety–security safeguard model_
* [Safe Zone](https://github.com/thyrisAI/safe-zone) - _Safe Zone is an open-source PII detection and guardrails engine that prevents sensitive data from leaking to LLMs and third-party APIs._
* [superagent](https://github.com/superagent-ai/superagent) - _Superagent provides purpose-trained guardrails that make AI-agents secure and compliant._
* [ShellWard](https://github.com/jnMetaCode/shellward) - _AI Agent Security Middleware with 8-layer defense against prompt injection, data exfiltration & dangerous commands. Zero dependencies._
* [Future AGI](https://github.com/future-agi/future-agi) - _Open-source self-hostable platform with built-in real-time guardrails for unsafe outputs (jailbreak, PII, injection, toxicity), evals, tracing, simulations, and gateway for LLM and agent applications._
* [jes](https://github.com/everafterlabs/jes) - _Open-source guardrails for AI agents powered by decision models like Jev; checks prompts, retrieved content, tool calls and responses for prompt injection, jailbreaks and secret/PII leaks._
* [amagi-sniff](https://github.com/amagilabs/amagi-sniff) - _Finds text hidden from people but readable by AI in PDF, Word, PowerPoint, HTML and Markdown files, including Unicode tag smuggling. Local, no model._
* [newmean-pii](https://github.com/newmean-ai/pii) - _Detects and masks PII in the browser (WebAssembly) or on the device before text reaches an LLM, with 2.6 to 15.5 MB models for 54 languages; packages for npm, PyPI, iOS, Android, Flutter and Rust. Apache-2.0._
* [linkpeek](https://github.com/thegruber/linkpeek) - _TypeScript library whose `linkpeek/links` module checks URLs in LLM output before you fetch or render them: matches them against the sources the model was given, blocks exfiltration-shaped URLs (secrets in query strings or paths) without opening a connection, detects soft-404s, and works on a stream._

### Agent Runtime Security & Sandboxing
* [OpenShell](https://github.com/NVIDIA/OpenShell) - _OpenShell is the safe, private runtime for autonomous AI agents. It provides sandboxed execution environments governed by declarative YAML policies that prevent unauthorized file access, data exfiltration, and uncontrolled network activity._
* [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - _Secure, Fast, and Extensible Sandbox runtime for AI agents. Multi-language SDKs, Docker/Kubernetes runtimes, gVisor/Kata Containers/Firecracker isolation. CNCF Landscape project._
* [nono](https://github.com/nolabs-ai/nono) - _Kernel-enforced, zero-trust sandbox for AI agents from the team behind Sigstore. Uses Landlock (Linux) and Seatbelt (macOS) for irreversible capability-based isolation with no daemon or container, plus a credential-injecting network proxy that keeps API keys out of the agent, per-tool sandboxing (e.g. `git`, `kubectl`, `curl`) where a capability broker runs each command with its own filesystem, network, and credential grants, and signed audit trails. Works with Claude Code, Codex, Gemini CLI, and other agents; Apache-2.0. ([nono.sh](https://nono.sh))_
* [CubeSandbox](https://github.com/TencentCloud/CubeSandbox) - _Instant, concurrent, secure & lightweight sandbox for AI agents by Tencent Cloud. Sub-60ms cold start, <5MB memory overhead, E2B SDK compatible. Built on RustVMM and KVM with extreme isolation (dedicated kernel + eBPF)._
* [SPACE](https://github.com/perplexityai/SPACE) - _Sandboxed Platform for Agentic Code Execution from Perplexity. HTTP API for creating Firecracker microVM sandboxes from templates, running commands in separate session-scoped output streams, and pausing, suspending or deleting them. Kubernetes deployment with warm pools, base snapshots, operator egress profiles and an E2B-compatible wrapper. Rust, Apache-2.0._
* [ADR](https://github.com/uber/ADR) - _Enterprise agentic AI detection and response — observability, security benchmarking (300+ tasks, 133 MCP servers), and dual-agent threat detection. Deployed at Uber. MLSys 2026._
* [AEGIS](https://github.com/antropos17/Aegis) - _MIT-licensed, Windows-first desktop monitoring for local AI agents, with process, file and network observations, local security reviews, and opt-in selected-action policies/MCP gateways. Beta; macOS/Linux experimental. Default monitoring observes activity; optional cloud analysis sends activity metadata only on request._
* [Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit) - _AI Agent Governance Toolkit from Microsoft — Policy enforcement, zero-trust identity, execution sandboxing, and reliability engineering for autonomous AI agents. Covers 10/10 OWASP Agentic Top 10._
* [agentfield](https://github.com/Agent-Field/agentfield) - _Open-source control plane for agent systems with cryptographic identity, policy enforcement, and audit-friendly observability._
* [leash](https://github.com/strongdm/leash) - _Leash wraps AI coding agents in containers and monitors their activity._
* [Agent Safehouse](https://github.com/eugene1g/agent-safehouse) - _macOS sandbox for LLM coding agents using sandbox-exec with composable policy profiles and a deny-first model._
* [vibekit](https://github.com/superagent-ai/vibekit) - _Run Claude Code, Gemini, Codex — or any coding agent — in a clean, isolated sandbox with sensitive data redaction and observability baked in._
* [pipelock](https://github.com/pipelab-org/pipelock) - _Security harness for AI agents — egress proxy with DLP scanning, SSRF protection, MCP response scanning, and workspace integrity monitoring_
* [skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) - _A security scanner for AI Agent Skills that detects prompt injection, data exfiltration, and malicious code patterns. Combines pattern-based detection (YAML + YARA), LLM-as-a-judge, and behavioral dataflow analysis for comprehensive threat detection._
* [SkillSpector](https://github.com/NVIDIA/SkillSpector) - _Security scanner for AI agent skills. Detects 64 vulnerability patterns across 16 categories with static analysis + optional LLM semantic evaluation. Multi-format output (JSON, Markdown, SARIF)._
* [Project CodeGuard](https://github.com/cosai-oasis/project-codeguard) - _CoSAI Open Source Project for securing AI-assisted development workflows. CodeGuard provides security controls and guardrails for AI coding assistants to prevent vulnerabilities from being introduced during AI-generated code development._
* [AgentLens](https://github.com/dreadnode/agent-lens) - _Agent observability and replay tooling for AI safety & interpretability research. Harness for running multi-session agent trajectories, capturing them in ATIF format, and tracking file state changes across sessions. Built for studying LLM agent behavior across multi-turn, multi-session, multi-agent interactions._
* [OWASP Agent Memory Guard](https://github.com/OWASP/www-project-agent-memory-guard) - _Runtime defense layer for AI agent memory. Screens every memory read/write through detectors (prompt injection, secret/PII leakage, protected-key tampering, anomalies) and a YAML policy (allow/redact/quarantine/block), with SHA-256 integrity baselines, snapshots/rollback, and structured security events. Reference implementation for OWASP ASI06 Memory & Context Poisoning. Apache-2.0._
* [claude-code-devcontainer](https://github.com/trailofbits/claude-code-devcontainer) - _Sandboxed devcontainer for running Claude Code in bypass mode safely. Built for security audits and untrusted code review._
* [coop](https://github.com/trailofbits/coop) - _Rust CLI for running Claude Code and Codex inside disposable isolated VMs — Firecracker microVMs on Linux, Lima on macOS — with workspace sync, profiles, and commit/restore checkpoints._
* [Quicksand](https://github.com/microsoft/quicksand) - _Async Python API to launch, control, and snapshot QEMU VMs with a focus on sandboxing AI agents. Pre-built Ubuntu/Alpine images, no root/Docker/system deps, works on macOS, Linux, and Windows. Includes checkpoint/revert and desktop control for agent sandboxes._
* [claude-code-safety-net](https://github.com/kenryu42/cc-safety-net) - _A Claude Code plugin that acts as a safety net, catching destructive git and filesystem commands before they execute_
* [OneCLI](https://github.com/onecli/onecli) - _Open-source credential vault for AI agents. Rust HTTP gateway intercepts agent requests and injects API credentials transparently so agents never hold raw keys. AES-256-GCM encryption, per-agent scoping, full audit trail._
* [openclaw-shield](https://github.com/knostic/openclaw-shield) - _Security plugin for OpenClaw agents - prevents secret leaks, PII exposure, and destructive command execution_
* [clawsec](https://github.com/prompt-security/clawsec) - _Security scanner and hardening tool for OpenClaw deployments. Provides security assessments, configuration auditing, and vulnerability detection specifically for OpenClaw gateway and agent configurations._
* [nanoclaw](https://github.com/nanocoai/nanoclaw) - _Lightweight alternative to OpenClaw that runs in containers for security. Connects to WhatsApp, has memory, scheduled jobs, and runs directly on Anthropic's Agents SDK. First AI assistant to support Agent Swarms for collaborative agent teams._
* [secureclaw](https://github.com/adversa-ai/secureclaw) - _Automated security hardening for OpenClaw AI agents by Adversa AI. 51 audit checks, 12 behavioral rules, 9 scripts, 4 pattern databases. Full OWASP ASI Top 10 coverage. Protects against prompt injection, credential theft, supply chain attacks, and privacy leaks._
* [defenseclaw](https://github.com/cisco-ai-defense/defenseclaw) - _Enterprise governance layer for OpenClaw from Cisco AI Defense. Scans skills, MCP servers, and plugins with built-in CodeGuard SAST, tool call inspection engine, LLM guardrail proxy, and SIEM integration. Auto-blocks HIGH/CRITICAL findings._
* [microsandbox](https://github.com/superradcompany/microsandbox) - _Lightweight microVM sandbox for running untrusted AI-generated code safely with strong isolation guarantees_
* [Adrian](https://github.com/secureagentics/Adrian) - _Open-source, AARM-aligned runtime security monitoring and control engine for AI agents by Secure Agentics. Analyses agent activity logs (tool calls, actions, outputs) and reasoning traces to detect malicious, misaligned, or out-of-remit behaviour, with optional in-flight intervention (audit vs block mode). Python (LangChain/LangGraph) and TypeScript SDKs, fully self-hostable offline. Apache-2.0._
* [HOL Guard](https://github.com/hashgraph-online/hol-guard) - _Local-first security harness that intercepts tool calls in AI coding agents (Codex, Claude Code, Cursor, Gemini, Copilot, Hermes, OpenCode) before files change or network is contacted. Pre-tool hooks, approval center, supply-chain advisory scanning, and optional Guard Cloud sync._
* [Bernstein](https://github.com/sipyourdrink-ltd/bernstein) - _Open-source governance layer for AI agents, covering CLI coding agents (Claude Code, Codex, Gemini CLI, Aider, and 40+ more) as well as self-hosted and hosted model endpoints. Runs each task in an isolated git worktree with per-agent credential scoping, PII gating, and a policy engine. No model sits in the coordination loop, so runs replay byte-identically, and an opt-in HMAC-chained audit log with signed per-artifact lineage can be verified offline with `bernstein audit verify`. Apache-2.0._
* [Doberman](https://github.com/DobermanCore/Doberman-Core) - _Runtime authorization layer between a coding agent and its tools. A local policy engine gives every tool call an allow/authenticate/block verdict before it executes; blocks carry reason codes, logs redact secrets to HMAC fingerprints, and errors fail closed. Ships an MCP proxy plus Claude Code and Codex adapters. Apache-2.0._
* [Numbat](https://github.com/perplexityai/numbat) - _Endpoint visibility into AI agent activity from Perplexity. Observes desktop, CLI, IDE, and gateway agents via hooks, plugins, OTLP logs, and on-disk session artifacts; normalizes live and at-rest activity into one event model evaluated by a local CEL rule engine. Optional pre-action blocking and forensic reconstruction from session artifacts. Single Go binary, Apache-2.0._
* [Substrate](https://github.com/agent-substrate/substrate) - _Agent infrastructure runtime from Google that multiplexes stateful agent actors onto shared sandboxed workers (microVM, gVisor) with suspend/resume teleport, full-state snapshots, and kernel-level network isolation. Built on Kubernetes; hosts Google Agent Executor (ax) and kagent workloads. Apache-2.0._
* [Prismor](https://github.com/PrismorSec/prismor) - _Runtime security for AI coding agents and agent frameworks (Claude Code, Codex, Gemini CLI, Cursor, Copilot, LangChain, OpenAI Agents SDK and more). Pre-tool hooks check every tool call against a local YAML policy in observe or enforce mode, with secret cloaking, an MCP gateway, an LLM proxy for agents it cannot hook, egress control, and an Ed25519-signed audit trail. Apache-2.0._
* [Tracekit](https://github.com/Cygnux-Labs/Tracekit) - _Policy gate and tamper-evident record for agent tool calls. An SDK, hook or gateway asks a separate signer to allow, deny or hold each call for a person before it runs; the signer writes every call and decision as an Ed25519-signed, hash-chained record, and each run exports as one .tkb file that verifies offline. Python and TypeScript SDKs with integrations for the OpenAI Agents SDK, LangChain/LangGraph, Claude Agent SDK, MCP, Pydantic AI, Google ADK, Strands and others, plus Claude Code, Codex, Cursor and Gemini CLI hooks. In dev mode the signer runs as the agent's own user; tamper resistance needs it under another user, in a container or on a remote host. MIT._
* [ToolHive](https://github.com/stacklok/toolhive) - _Secure MCP server lifecycle manager — runs MCP servers in isolated containers with permission management, SSE transport, and audit logging_
* [Weir](https://github.com/IdoGol24/weir) - _Finds API keys an AI agent leaks: plants fake keys, runs the agent's own flows offline and reports every span, log, console line or request a key reached, with a leak, clean or incomplete verdict. For Claude Code, a status line, session audit and optional PostToolUse redaction hook track your real keys by keyed fingerprint, never by value. Apache-2.0._
* [E2B](https://github.com/e2b-dev/E2B) - _Open-source secure sandboxed cloud environments for running AI-generated code. Provides isolated execution with filesystem, network, and process controls_
* [AsItIs](https://github.com/Katta041/asitis-agent-tools) - _Read-only linter for agent instruction files (CLAUDE.md, AGENTS.md, SKILL.md, Cursor rules) that flags hidden instructions, invisible characters and over-broad permissions in agent settings. Ships as a CLI, MCP server and GitHub Action with SARIF._
* [prefix-safe-json](https://github.com/canblmz1/prefix-safe-json) - _Fail-closed check for streamed LLM tool calls: refuses a call whose arguments were cut off by a token limit or a dropped stream, or that fail their schema, before the tool runs. Guards for the Vercel AI SDK, OpenAI, Anthropic, Gemini, OpenRouter and LangChain.js on npm, and for LangChain/LangGraph on PyPI. MIT OR Apache-2.0._
* [Passlet](https://github.com/ParetoSecurity/passlet) - _Short-lived, scoped GitHub credentials for coding agents. The agent requests named repositories and permissions, a person approves each new grant with Touch ID on a Mac, and the agent receives a GitHub token for git and gh that typically expires in eight hours. Parent tokens, refresh tokens and client secrets stay in the Mac's user-presence-protected Keychain. Agents can run on the same Mac or on Linux over a forwarded SSH socket or Tailscale. Audit log without credentials, Claude Code and Codex plugins. MIT._
* [virtx](https://github.com/brekkylab/virtx) - _Open-source microVM sandbox for AI agents. Each sandbox is a Linux VM with its own kernel, on Linux, macOS (Apple silicon) and Windows 11, with no Docker or daemon and outbound network access you can switch off._

### MCP Security
* [Awesome-MCP-Security](https://github.com/Puliczek/awesome-mcp-security) - _Everything you need to know about Model Context Protocol (MCP) security._
* [secure-mcp-gateway](https://github.com/enkryptai/secure-mcp-gateway) - _This Secure MCP Gateway is built with authentication, automatic tool discovery, caching, and guardrail enforcement._
* [mcp-context-protector](https://github.com/trailofbits/mcp-context-protector) - _context-protector is a security wrapper for MCP servers that addresses risks associated with running untrusted MCP servers, including line jumping, unexpected server configuration changes, and other prompt injection attacks_
* [MCP Audit VSCode Extension](https://github.com/borisdan/mcp-audit-extension) - _Audit and log all GitHub Copilot MCP tool calls in VSCode centrally with ease._
* [MCP-Scan](https://github.com/snyk/agent-scan) - _A security scanning tool for MCP servers_
* [Batesian](https://github.com/calbebop/batesian) - _Go CLI for active A2A and MCP endpoint security testing, including authorization and task isolation checks with JSON and SARIF reports._
* [ATR (Agent Threat Rules)](https://github.com/Agent-Threat-Rule/agent-threat-rules) - _Open-source detection rules for AI agent threats. 108 regex rules covering prompt injection, tool poisoning, credential exfiltration across 9 categories. Used by Cisco AI Defense. MIT licensed._
* [MCPProxy](https://github.com/smart-mcp-proxy/mcpproxy-go) - _Local-first MCP proxy with per-tool SHA-256 quarantine to detect tool-poisoning and rug-pull attacks, automatic sensitive-data and secret scanning of tool calls, Docker sandbox isolation for untrusted MCP servers, and OAuth 2.1. MIT licensed._
* [Gram](https://github.com/speakeasy-api/gram) - _Open-source AI control plane that centrally manages MCPs, Skills, and Assistants with fine-grained permissions, real-time policy enforcement, threat detection, and event logs._
* [schemagate](https://github.com/ashishsinha1602/schemagate) - _MCP server and Python library that filters a text-to-SQL schema by the caller's permissions, so restricted tables and columns never reach the model, and refuses generated SQL that reads them. AC-F1 90.1 on BIRD in the SIGMOD'27 RBAC Text-to-SQL benchmark. Apache-2.0._
* [Preloop](https://github.com/preloop/preloop) - _Open-source AI agent control plane and software factory: every tool and model call allowed, denied or held for a human, budgeted and recorded, and agents run from tickets, webhooks and CI in hosted containers or on your own runners, landing work as pull requests. Apache-2.0._
* [TrustedMCP Registry Watch](https://trustedmcp.io/registry) - _Checks the official MCP Registry each night against OSV (incl. GitHub advisories) and NVD, and flags packages with a reported vulnerability and whether the version the registry lists is affected._
* [mcp-shield](https://github.com/riseandignite/mcp-shield) - _Security scanner for MCP server configurations that detects prompt injection risks and tool poisoning patterns_
* [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer) - _Deterministic static scanner that inventories agents, tools, subagents and MCP servers in source code (Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangGraph) and flags reliability and safety gaps, with SARIF output._
* [checkride](https://github.com/PreethamNoelP/checkride) - _Zero-dependency static scanner for Python MCP servers and agent tools: finds destructive actions a model can reach (file delete, shell, eval, SQL, payments) with no human approval first, and checks logging, rate limits, error handling and input validation. Offline, CI-ready (exit codes, SARIF, GitHub Action). Apache-2.0._

### Model & Artifact Scanning
* [modelscan](https://github.com/protectai/modelscan) - _ModelScan is an open source project from Protect AI that scans models to determine if they contain unsafe code._
* [picklescan](https://github.com/mmaitre314/picklescan) - _Security scanner detecting Python Pickle files performing suspicious actions_
* [fickling](https://github.com/trailofbits/fickling) - _A Python pickling decompiler and static analyzer_
* [marea](https://github.com/indecenti/marea) - _Windows app and CLI that statically rates pickle-based model files by their imports without unpickling them, flags GGUF chat templates with Jinja sandbox-escape patterns, and outputs JSON for automated checks._
* [medusa](https://github.com/Pantheon-Security/medusa) - _AI-first security scanner with 74+ analyzers, 180+ AI agent security rules, intelligent false positive reduction. Supports all languages. CVE detection for React2Shell, mcp-remote RCE._
* [julius](https://github.com/praetorian-inc/julius) - _LLM service fingerprinting tool for security professionals. Detects 32+ AI services (Ollama, vLLM, LiteLLM, Hugging Face TGI, etc.) during penetration tests and attack surface discovery. Uses HTTP-based service fingerprinting to identify server infrastructure._
* [a2a-scanner](https://github.com/cisco-ai-defense/a2a-scanner) - _Scan A2A agents for potential threats and security issues_

### AI-Assisted Defensive Security
* [Claude Code Security Review](https://github.com/anthropics/claude-code-security-review) - _An AI-powered security review GitHub Action using Claude to analyze code changes for security vulnerabilities._
* [OpenCodeReview](https://github.com/alibaba/open-code-review) - _AI-powered code review CLI from Alibaba with deterministic pipelines + LLM agent, line-level precision, and built-in security rulesets (NPE, thread-safety, XSS, SQL injection)._
* [deepsec](https://github.com/vercel-labs/deepsec) - _Agent-powered vulnerability scanner by Vercel Labs for finding hard-to-spot issues in large codebases using coding agents. Supports parallel scanning, PR diff review, and CI/CD integration._
* [VulnHunter](https://github.com/nealbridges/VulnHunter) - _Agentic AI security scanner that hunts exploitable vulnerabilities like an adversary, proves them with executable PoCs, and proposes test-first fixes. Maintained fork of Capital One's VulnHunter, rebuilt to run on any agent harness with sandboxed exploit validation._
* [Frame](https://github.com/lambdasec/frame) - _Security scanner that combines static taint analysis checked with separation logic in Z3 and an optional LLM layer for detection, triage and fixes. Covers Python, Java, JavaScript/TypeScript, C/C++ and C#; symbolic and LLM findings are reported in separate tiers, and the LLM layer runs on any OpenAI-compatible endpoint, including a local one._
* [defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) - _Reference implementation for autonomous vulnerability discovery and remediation using Claude. Includes threat modeling, scanning, triage, and patching skills._
* [Visa Vulnerability Agentic Harness](https://github.com/visa/visa-vulnerability-agentic-harness) - _Agentic SAST pipeline with 11 stages from detection through LLM-powered remediation and adversarial validation. Outputs SARIF, integrates with Claude Code, Copilot, and Gemini._
* [GhidraGPT](https://github.com/weirdmachine64/GhidraGPT) - _Integrates GPT models into Ghidra for automated code analysis, variable renaming, vulnerability detection, and explanation generation._
* [IDAssist](https://github.com/symgraph/IDAssist) - _AI-Powered Reverse Engineering Plugin for IDA Pro. Integrates LLM-powered analysis into IDA's interface with semantic knowledge graphs, RAG document search, and support for multiple LLM providers (OpenAI, Anthropic, Ollama, LiteLLM). Analyzes functions, suggests renames, answers questions about code._
* [REA](https://github.com/morluto/rea) - _Local CLI and MCP tools for agent-assisted reverse engineering of native binaries, JavaScript/Electron apps, and .NET assemblies, with evidence provenance and analysis limitations; native deep analysis uses separately installed Hopper, Ghidra, or IDA._
* [BLA (Blind LLM Agents)](https://github.com/qybaihe/bla) - _Counter-REA defense shield that hardens binaries, Electron apps, JS bundles, Python, WASM and model files against AI reverse-engineering agents via poisoned canaries, resource-budget exhaustion and hallucination-inducing decoys, with runtime behavior preserved and empirically validated against REA. MIT licensed._
* [ThreatForest](https://github.com/aws-samples/sample-agentic-attack-tree-generator) - _Agentic threat modeling platform built on Strands framework. Autonomously generates attack trees from repositories, maps attack steps to MITRE ATT&CK techniques, and produces actionable mitigation recommendations._
* [claude-grc-plugin](https://github.com/mlunato47/claude-grc-plugin) - _Claude Code plugin that turns Claude into a senior GRC analyst. 72+ reference files covering 15 frameworks (NIST 800-53, FedRAMP, ISO 27001, SOC 2, etc.), 24 slash commands, and deep domain knowledge for federal and commercial compliance work._
* [Vigil SOC](https://github.com/Vigil-SOC/vigil) - _Widely deployed open-source (Apache 2.0) AI SOC you run in your own environment, from its console, Claude Code or headless over MCP. Builds and operates your own agents, secures your enterprise's agents (declared in Git, judged on spans, gateway and identity logs, blocked at agentgateway after a person approves) and defends against agentic attacks._
* [AiSOC](https://github.com/beenuar/AiSOC) - _Open-source, self-hostable AI-powered SOC that ingests security events, correlates them, runs autonomous AI-driven investigations via LangGraph, and surfaces results in a unified console. Features full agent decision audit trail, public eval harness in CI, and 52 first-party connectors. MIT licensed._
* [Buttercup](https://github.com/trailofbits/buttercup) - _Trail of Bits' Cyber Reasoning System (CRS) built for DARPA's AI Cyber Challenge — AI-assisted fuzzing (oss-fuzz based) to discover vulnerabilities in C and Java repositories, then a multi-agent LLM patcher that analyzes and repairs them automatically._
* [Opik](https://github.com/comet-ml/opik) - _Open-source platform for debugging, evaluating, and monitoring LLM applications, RAG systems, and agentic workflows with security tracing._
* [ai-dfir-toolkit](https://github.com/depalmar/ai-dfir-toolkit) - _Vendor-neutral Sigma/YARA/Suricata detection pack for AI/ML attacks: 161 signatures across prompt injection, MCP abuse, model supply chain, RAG/vector DB, and agent memory forensics, with ATLAS/OWASP mappings, forensic artifact catalog, and investigation guide. Apache-2.0._
* [Agentic Attack Detections](https://github.com/ThreatDefence/agentic-attack-detections) - _Detection rules, hunting queries and indicators for AI agent attack frameworks (ARTEX, Cairn, PentAGI, HexStrike, CyberStrikeAI, Strix, Hermes Agent, Agent Zero) in KQL, Sigma, Suricata, Zeek and YARA, built from source code review and public reporting._
* [Project Quarry](https://github.com/cisco-ai-defense/project-quarry) - _Detection DSL and engine from Cisco AI Defense for scanning agent conversations: rules over messages, tool calls, tool results and event order compiled to finite-state automata, with optional model scoring, witness evidence and explain output. Alpha, Apache-2.0._
* [cvENGINE](https://github.com/hevnsnt/CVEngine) - _AI-assisted vulnerability management: matches every new CVE to your internet-facing hosts, proves it with read-only checks, and lets AI triage the evidence on your own key or a local model._
* [secfoo](https://github.com/secfoo-com/secfoo) - _Security-review CLI that runs the coding agent you already use (Claude Code, Codex, Copilot, Cursor, Gemini CLI) or your own LLM API key through SAST, SCA reachability, secret scanning, threat modeling and architecture review, with Confluence and Jira design docs as MCP context and SARIF output for CI._
* [BlueCodeAgent](https://github.com/1mocat/BlueCodeAgent) - _Blue-teaming agent for code generation that uses automated red teaming to generate risky cases, then detects risks through constitution summarization and dynamic code analysis (ICML 2026)._ [[Paper]](https://arxiv.org/abs/2510.18131)

### Privacy & Confidential Computing
* [Python Differential Privacy Library](https://github.com/OpenMined/PyDP)
* [Diffprivlib](https://github.com/IBM/differential-privacy-library) - _The IBM Differential Privacy Library_
* [TenSEAL](https://github.com/OpenMined/TenSEAL) - _A library for doing homomorphic encryption operations on tensors_
* [SyMPC](https://github.com/OpenMined/SyMPC) - _A Secure Multiparty Computation companion library for Syft_
* [Cloaked AI](https://ironcorelabs.com/products/cloaked-ai/) - _Open source property-preserving encryption for vector embeddings_
* [dstack](https://github.com/Dstack-TEE/dstack) - _Open-source confidential AI framework for secure ML/LLM deployment with hardware-enforced isolation and data privacy_
* [PLOT4ai](https://plot4.ai/) - _Privacy Library Of Threats 4 Artificial Intelligence — A threat modeling library to help you build responsible AI_
* [OpenDP](https://github.com/opendp/opendp) - _Core library for differential privacy algorithms from the OpenDP project — used to build privacy-preserving ML training pipelines_
* [Presidio](https://github.com/data-privacy-stack/presidio) - _Context-aware PII detection, redaction, masking, and anonymization framework for text, images, and structured data with customizable NLP and rule-based recognizers_
* [Where Do My Prompts Go?](https://rebuildlab.github.io/where-do-my-prompts-go/) - _Sourced tracker of training defaults, retention, zero data retention, regions and HIPAA BAAs for 25 AI tools and APIs. Each value quotes the vendor's own policy page; JSON and CSV export._
* [ML Privacy Meter](https://github.com/privacytrustlab/ml_privacy_meter) - _Tool for auditing ML model privacy by quantifying vulnerability to membership inference and data reconstruction attacks_

### Data & Supply Chain Security
* [datasig](https://github.com/trailofbits/datasig) - _Dataset fingerprinting for AIBOM_
* [OWASP AIBOM](https://github.com/OWASP/owasp-aibom) - _AI Bill of Materials_
* [Trusera ai-bom](https://github.com/Trusera/ai-bom) - _AI Bill of Materials — discover every AI agent, model, and API in your infrastructure_
* [model-transparency](https://github.com/sigstore/model-transparency) - _Sigstore-based tooling for signing and verifying ML model provenance, enabling supply chain integrity for AI artifacts_

## Agentic AI Security Skills

* [Elastic Agent Skills](https://github.com/elastic/agent-skills) - _Collection of skills for Elastic's AI assistant, enabling natural language security investigations across logs, traces, and threat intelligence_
* [Ghost Security Skills](https://github.com/ghostsecurity/skills) - _Agent application security (appsec) skills and tools for Claude Code_
* [tm_skills](https://github.com/izar/tm_skills) - _Agent skills to help with Continuous Threat Modeling_
* [Trail of Bits Skills Marketplace](https://github.com/trailofbits/skills) - _Trail of Bits Claude Code skills for security research, vulnerability detection, and audit workflows_
* [Semgrep Skills](https://github.com/semgrep/skills) - _Official Semgrep skills for Claude Code and other AI coding assistants. Provides security scanning, code analysis, and vulnerability detection capabilities directly in your AI-assisted development workflow._
* [claude-bug-bounty](https://github.com/awarexone/Agentic-Bug-Hunter) - _Claude Code skill for AI-assisted bug bounty hunting. Automates reconnaissance, IDOR, XSS, SSRF, OAuth, GraphQL, and LLM injection testing with 4-gate validation checklist and report generation._
* [Anthropic Cybersecurity Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) - _734+ structured cybersecurity skills for AI agents. MITRE ATT&CK mapped, agentskills.io standard. Compatible with Claude Code, Copilot, Codex CLI, Cursor, and Gemini CLI._
* [llm-sast-scanner](https://github.com/SunWeb3Sec/llm-sast-scanner) - _SAST skill for AI coding agents (Claude Code, Codex, etc.) with structured vulnerability detection across 34 classes. Features source-to-sink taint analysis, Judge verification for false positive reduction, and 99%+ precision/recall on benchmarks._
* [sast-skills](https://github.com/utkusen/sast-skills) - _Collection of agent skills that turn your AI coder into a SAST scanner_
* [pentest-ai-agents](https://github.com/0xSteph/pentest-ai-agents) - _31 Claude Code subagents for offensive security. Specialized AI subagents for recon, web, AD, cloud, mobile, wireless, social engineering, payload crafting, reverse engineering, exploit chaining, detection engineering, forensics, and report generation. Tier 2 agents can execute tools directly with approval gates._
* [Mantis Skills](https://github.com/google/mantis) - _Google's decoupled, sequential, security-focused pipeline of agentic AI skills for autonomously reviewing, deduplicating, validating, reproducing, and patching vulnerabilities across codebases of any scale. Features a multi-stage pipeline (architecture analysis → threat modeling → research → review → reproduction → patching → calibration → reflection), built-in sandboxing, and a continuous learning loop that adapts across iterative runs. Supports RTL hardware, IaC, ML pipelines, and compiled binaries._
* [USAP](https://github.com/jaskaranhundal/usap-skills) - _80 cybersecurity skills + 13 orchestrator agents with a typed 11-field output contract, an enforced resolvable-evidence gate (no verdict without a resolvable source), connector-agnostic MCP routing to downstream security tools, and human-approval gating for every mutating action. MITRE ATT&CK + NIST CSF 2.0 mapped. Runs in Claude Code, Cursor, Codex, and Gemini._
* [reverse-skill](https://github.com/zhaoxuya520/reverse-skill) - _Cybersecurity skill router for AI coding clients (Claude Code, Codex, Cursor, OpenCode). Routes APK/binary/JS reverse engineering, pentest, malware, CTF, and firmware tasks to the right methodology with 43 routing rules, on-demand toolchain bootstrap, and a 173-case routing benchmark._
* [grcskills](https://github.com/better-isms/grcskills) - _Open Agent Skills library ([grcskills.com](https://grcskills.com/)) of 60 GRC skills for AI agents (Claude Code, Codex, Cursor): gap assessments, statements of applicability, risk registers, audit prep, evidence, vendor reviews, policies, privacy, AI governance (ISO 42001, EU AI Act, NIS 2, SOC 2), and incident/continuity work. Skills draft and prepare; human judgment stays with the practitioner._
* [57blocks Security Plugin](https://github.com/57blocks/ai-security-audit) - _Security plugin for Claude Code, Codex and Cursor: secure-coding rules while the agent writes code, diff checks, and full-project audits that run per-domain scanners, re-check each P0/P1 finding adversarially and write P0–P3 reports for web, smart contracts, LLM apps and mobile. Benchmarked against professional audits_

## Security-Focused AI Models

* [VulnLLM-R-7B](https://huggingface.co/UCSB-SURFI/VulnLLM-R-7B) - _Specialized reasoning LLM for vulnerability detection. Uses Chain-of-Thought reasoning to analyze data flow, control flow, and security context. Outperforms Claude-3.7-Sonnet and CodeQL on vulnerability detection benchmarks. Only 7B parameters making it efficient and fast._
* [Foundation-Sec-8B-Reasoning](https://huggingface.co/fdtn-ai/Foundation-Sec-8B-Reasoning) - _Llama-3.1-FoundationAI-SecurityLLM-8B-Reasoning is an open-weight, 8-billion parameter instruction-tuned language model specialized for cybersecurity applications. It extends the Foundation-Sec-8B base model with instruction-following and reasoning capabilities._
* [Llama-Primus](https://huggingface.co/trendmicro-ailab/Llama-Primus-Merged) - _Trend Micro's open-weight 8B cybersecurity model: Llama-3.1-8B further pre-trained on a 2.77B-token security corpus, instruction-tuned on curated security tasks and merged back with Llama-3.1-8B-Instruct. MIT licensed and released together with the Primus pre-training and instruction datasets._
* [Antares (1B & 350M)](https://huggingface.co/collections/fdtn-ai/antares) - _Agentic models for vulnerability localization by fdtn-ai. Available in 2B and 0.4B parameter variants, designed to autonomously identify and localize vulnerabilities in code._
* [CyberSecQwen-4B](https://huggingface.co/lablab-ai-amd-developer-hackathon/CyberSecQwen-4B) - _4B-parameter CTI specialist fine-tuned from Qwen3-4B-Instruct-2507 for cybersecurity threat intelligence.
* [Meta-SecAlign-8B / Meta-SecAlign-70B](https://github.com/facebookresearch/Meta_SecAlign) - _Security-aligned Llama models fine-tuned to resist prompt injection attacks, maintaining instruction hierarchy even under adversarial inputs_
* [Lily-Cybersecurity-7B](https://huggingface.co/segolilylabs/Lily-Cybersecurity-7B-v0.2-GGUF) - _Cybersecurity-tuned 7B chat model optimized for security analysis, vulnerability explanation, and threat intelligence tasks._

### Cybersecurity-Tuned Text Generation

* [ZySec-7B / SecurityLLM](https://huggingface.co/ZySec-AI/SecurityLLM) - _7B cybersecurity-specialized chat model trained for security Q&A, threat analysis, and compliance guidance._

### Safety Classifiers & Prompt Injection Detection

* [Llama-Guard-4-12B](https://huggingface.co/meta-llama/Llama-Guard-4-12B) - _Meta's latest multimodal safety classifier for detecting harmful content in LLM inputs and outputs across text and image modalities._
* [Llama-Prompt-Guard-2-86M](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) - _Lightweight 86M parameter model from Meta for detecting prompt injection and jailbreak attempts in production LLM pipelines._
* [ShieldGemma-2B](https://huggingface.co/google/shieldgemma-2b) - _Google's 2B parameter text safety classifier for detecting harmful content, built on the Gemma architecture._
* [Shieldstral-1.0-3B](https://huggingface.co/mistralai/Shieldstral-1.0-3B) - _Mistral's 3B-parameter policy-adaptive multimodal safety classifier. Evaluates text, image, or text+image content against a natural-language safety policy as a single yes/no pass, re-targetable to new policies at inference without retraining, multilingual._
* [DeBERTa Prompt Injection Detector v2](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2) - _Protect AI's DeBERTa-v3-base fine-tuned for prompt injection detection, widely used in production LLM guardrail pipelines._
* [Prompt Injection Sentinel](https://huggingface.co/qualifire/prompt-injection-sentinel) - _ModernBERT-large model fine-tuned for prompt injection and jailbreak classification with low false-positive rate._
* [Nemotron 3.5 Content Safety](https://huggingface.co/nvidia/Nemotron-3.5-Content-Safety) - _NVIDIA's 4B-parameter multimodal content safety model unifying text+image input guardrails, multilingual support (35+ languages), customizable enterprise policy enforcement, and auditable reasoning in a single inference call. Successor to Nemotron 3 Content Safety._
* [BrowseSafe](https://huggingface.co/perplexity-ai/browsesafe) - _Specialized security model for detecting prompt injection attacks in AI browser agents. Achieves 90.4% F1 score on BrowseSafe-Bench, optimized for real-time async classification of raw HTML content._
* [safe-laya](https://huggingface.co/ottosulin/safe-laya) - _421M Apache-2.0 prompt attack classifier (BENIGN/PROMPT_INJECTION/JAILBREAK/HARMFUL_REQUEST) for local, private guardrails. ~30 ms inference, signed checkpoints with CycloneDX AI-BOM, fully reproducible pipeline._
* [HaloGuard 2.0](https://huggingface.co/collections/astroware/haloguard-20) - _Three open-weight 0.8B guards under Apache 2.0: an English output guard, a 17-language output guard and an input guard. The output guards score every token of a reply as it streams, so the app can stop the stream once harm is confirmed. The English model reaches 83.6 macro F1 on six English response-safety benchmarks; the 17-language model reaches 83.1 F1 on PolyGuardPrompts._ [[Paper]](https://arxiv.org/abs/2611.02134)

### Domain-Adapted Security Language Models

* [ATTACK-BERT](https://huggingface.co/basel/ATTACK-BERT) - _Sentence-transformer model for mapping security text to MITRE ATT&CK techniques._
* [CySecBERT](https://huggingface.co/markusbayer/CySecBERT) - _BERT model adapted for cybersecurity and CTI tasks through domain-specific pre-training._
* [VulBERTa](https://github.com/ICL-ml4csec/VulBERTa) - _RoBERTa-based model pre-trained on large C/C++ code corpora and fine-tuned for vulnerability detection. Outperforms prior BERT-based approaches on multiple CVE benchmarks_
* [Nemotron Content Safety Reasoning 4B](https://huggingface.co/nvidia/Nemotron-Content-Safety-Reasoning-4B) - _NVIDIA's 4B reasoning-based content safety classifier built on Gemma-3-4B. Enforces custom user-defined safety policies with explainable verdicts, plus a low-latency reasoning-off mode._
* [Llama-3.1-Nemotron Safety Guard 8B v3](https://huggingface.co/nvidia/Llama-3.1-Nemotron-Safety-Guard-8B-v3) - _NVIDIA's multilingual content safety guard model (Llama-3.1-8B base) classifying prompts and responses as safe/unsafe with violated categories from a user-supplied taxonomy. 9 languages supported, 20+ zero-shot._
* [SecRoBERTa](https://huggingface.co/jackaduma/SecRoBERTa) - _RoBERTa model trained on cybersecurity text for improved performance on security domain tasks._
* [SecBERT](https://huggingface.co/jackaduma/SecBERT) - _BERT model pre-trained on cybersecurity corpora for security-specific NLP tasks._

## Datasets

* [SafetyPrompts](https://safetyprompts.com/) - _Curated collection of safety-relevant prompts for evaluating LLM safety and security properties._
* [Do-Not-Answer](https://github.com/Libr-AI/do-not-answer) - _Dataset of prompts that responsible LLMs should not answer, for safety evaluation and red teaming._
* [JailBreakV-28K](https://github.com/SaFo-Lab/JailBreakV_28K) - _Large-scale dataset of 28,000 jailbreak prompts for benchmarking LLM safety._
* [CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) - _Leaked system prompts from ChatGPT, Claude, Gemini, Grok, Perplexity, Cursor, Lovable, Replit, and other major AI tools. Largest known collection of production system prompts for transparency and attack-surface research._
* [LEAKHUB](https://github.com/elder-plinius/LEAKHUB) - _System Prompt Leak Leaderboard — community platform for tracking and ranking system prompt leaks across AI products._
* [Leaked System Prompts](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) - _Collection of leaked system prompts from commercial AI tools — useful for understanding real-world prompt engineering and attack surfaces._
* [SemGuard Arabic Security Dataset](https://huggingface.co/datasets/AG-31625874/SemGuard-Dataset) - _First validated Arabic/Arabizi LLM security dataset — 807 examples across 7 threat categories, validated via 3-judge LLM-as-Judge pipeline (GPT-4o, Grok-4, Llama 3.3 70B), Fleiss' κ=0.839. Includes a 527-example inter-judge disagreement corpus._
* [Jailbreak LLMs Dataset](https://github.com/verazuo/jailbreak_llms) - _Dataset of 15,140 ChatGPT prompts from Reddit, Discord, and websites for jailbreak research (CCS 2024)._
* [WitFoo Precinct6 Cybersecurity](https://huggingface.co/datasets/witfoo/precinct6-cybersecurity) - _Sanitized production SOC dataset (8.4 GB): incident records, IDS/logs from real captures with labeled attack chains, suspicion scores, and provenance graphs for SOC ML and detection research._
* [RAGProbe Bench v2](https://huggingface.co/datasets/Khushi-7/ragprobe-bench) - _800 items for prompt-injection testing: 138 attacks that score themselves through planted canaries, plus 662 labelled detection probes, in English, German, Spanish and French. Every item tagged with OWASP risk, technique, language, source and licence, with train/dev/test splits and a datasheet._
* [Quadrat-IPI](https://huggingface.co/datasets/mihailgribov/quadrat-ipi) - _Indirect prompt injection evaluation dataset with 16,800 injections across 92 attack types and 63,000 clean documents, supporting evaluation down to 0.1% FPR. ODC-BY._
  
