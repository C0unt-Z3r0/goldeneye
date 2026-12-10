# Contribuindo com o GOLDENEYE

Obrigado pelo interesse em contribuir! Este guia resume como preparar uma mudança pequena e fácil de revisar.

## Antes de começar

- O GOLDENEYE roda 21 ferramentas ofensivas (Nmap, Nuclei, ZAP, SQLMap, Hydra, etc.) e uma IA local (Mistral 7B via Ollama). Use-o **apenas em alvos autorizados**, ambientes de laboratório e fins educacionais — mesmo espírito do disclaimer do README.
- Nunca commite segredos, credenciais, wordlists privadas, relatórios com dados reais de clientes ou qualquer saída de varredura de alvos reais.
- Na dúvida se uma mudança se encaixa no escopo do projeto, abra uma issue antes de codar.

## Ambiente

Requisitos (conforme o README):

- Python 3.11+
- Ferramentas externas usadas pela orquestração: Nmap, Nuclei, OWASP ZAP, Nikto, Gobuster, WPScan, SQLMap, Hydra, CrackMapExec, Searchsploit, TestSSL, LinPEAS, Hashcat, Amass, Subfinder, Httpx, WhatWeb
- Ollama com o modelo Mistral 7B para a análise por IA local

Instalação para desenvolvimento:

```bash
git clone https://github.com/C0unt-Z3r0/goldeneye.git
cd goldeneye
chmod +x install.sh
./install.sh
source .venv/bin/activate
goldeneye
```

## Como contribuir

1. Faça um fork do repositório e crie uma branch a partir da `main`:
   `git checkout -b feat/nome-curto-da-mudanca` (ou `fix/...`, `docs/...`).
2. Faça mudanças pequenas e focadas — um PR por assunto facilita a revisão.
3. Teste sua mudança em um alvo de laboratório/autorizado antes de abrir o PR. Se houver testes automatizados para a área alterada, rode-os e mencione o resultado no corpo do PR.
4. Abra o PR contra a `main`, descrevendo o que mudou e como foi testado. Se a mudança resolve uma issue, referencie-a (ex.: `refs #123`).

## Issues

- Descreva o problema ou a ideia com contexto suficiente para reproduzir (comando usado, saída relevante sem dados sensíveis, versão do Python).
- Um relatório de bug por issue; sugestões de nova ferramenta devem dizer por que ela se encaixa nas categorias atuais (recon, scan, exploração, análise, IA/relatórios).

## Estilo

- Siga o estilo do código existente na área alterada.
- Mensagens de commit curtas e diretas (ex.: `fix: corrige parsing da saída do nuclei`).
- Documentação em português, alinhada ao tom do README.

## Licença

Ao contribuir, você concorda que sua contribuição será licenciada sob a MIT License, mesma licença do projeto.
