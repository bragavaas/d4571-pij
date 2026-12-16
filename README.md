# Intercâmbio de Jovens | Rotary Distrito 4571 (PIJ)

Protótipo do portal público do Programa de Intercâmbio de Jovens do Rotary,
Distrito 4571 (Rio de Janeiro e São Paulo).

- **`index.html`**: o site completo em um único arquivo (HTML, CSS e JS puros,
  sem dependências, estado apenas em memória).
- **`assets/`**: logo oficial, fontes (`fonts/`) e fotos ilustrativas
  (`fotos/`).
- **`docs/`**: documentos oficiais do ciclo 2025/26 recuperados do site
  anterior (Edital 007 LTEP, Edital 008 Jovem Destaque, errata, Regulamento
  P.I.I.J. assinado e fichas e termos em DOCX), as applications 2026
  (Longa Duração, STEP Família a Família, Camp e NGSE), os manuais e guias do RI em
  português (prefixo `ri-`), as diretrizes de camps da EEMA e o kit de
  documentos do inbound da ABIJ.
- **`PENDENCIAS.md`**: conteúdo a preencher ou validar pela Comissão Distrital
  antes da publicação oficial, incluindo as divergências entre edital e
  regulamento.
- **`PLANO-UX.md`**: avaliação do estudo de UX/UI, fatos conferidos nos
  documentos oficiais, o que já foi aplicado e os próximos passos.

## Como visualizar

Abra `index.html` no navegador, ou acesse a versão publicada no GitHub Pages.
No rodapé, o botão "Painel do protótipo" mostra o portal com inscrições
abertas, encerrando, encerradas ou ainda não abertas, e liga o destaque do
conteúdo pendente.

## Avisos importantes

- **Protótipo**: os formulários não enviam dados; validação e confirmações são
  simuladas no navegador. A inscrição formal em produção exigirá backend
  seguro e conformidade com a LGPD e o ECA Digital para dados de menores.
- **Logo**: o cabeçalho e o rodapé usam o lockup oficial em PNG fornecido pela
  Comissão (`assets/logo-oficial.png`).
- **Fontes**: Open Sans (títulos condensados e texto) e Georgia (citações), as
  alternativas gratuitas que o Brand Center do Rotary indica para Frutiger e
  Sentinel. A Open Sans fica em `assets/fonts/` com a licença OFL.
- **Fotos**: imagens ilustrativas do Unsplash em `assets/fotos/` (créditos em
  `assets/fotos/CREDITOS.md`), a substituir por fotos do distrito com termo de
  autorização de uso de imagem.
- Site mantido por voluntários do Distrito 4571 do Rotary International.
