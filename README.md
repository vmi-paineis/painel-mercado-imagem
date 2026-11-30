# Painel Mercado de Imagem (VMI)

AVISO DE PROVENIÊNCIA — Gerado no ambiente da Prime Holding.
Modelo: Claude Opus 5.5 (claude-opus-5-5)
Solicitante: comercial.ia@vmimedica.com.br

Painel estático de oportunidades em diagnóstico por imagem para os 27 estados. O `index.html` carrega os dados de cada estado sob demanda, da pasta `dados/` (um arquivo por estado, `UF.json`, com municípios, estabelecimentos, equipamentos e malha). Não precisa de servidor próprio nem de build, mas precisa ser aberto por um endereço web (GitHub Pages, Azure Static Web Apps etc.): aberto direto do computador, o navegador bloqueia a leitura da pasta `dados/`.

- Exames e beneficiários: média mensal de set a dez/2025 (DATASUS SIA, ANS TISS e beneficiários)
- Equipamentos: CNES ago/2026
- População: Censo 2022

## Atualizar

Substitua `index.html` e a pasta `dados/` pelas versões novas e faça um novo commit.

## Acesso

Os dados são públicos e agregados, mas o painel é material comercial da VMI. Para distribuir a representantes com acesso por região, use a hospedagem corporativa (ver orientação de acesso por região).
