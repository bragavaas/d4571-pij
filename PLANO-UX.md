# Plano de UX a partir do estudo "Encante o jovem, depois convença os pais"

Avaliação do estudo de UX/UI do site do Intercâmbio de Jovens do D4571
(dezembro de 2026) comparado ao protótipo deste repositório. Os fatos do estudo
foram conferidos nos documentos oficiais em `docs/` antes de entrar no site.

## 1. Fatos do estudo conferidos

| Fato | Resultado | Onde foi conferido |
|---|---|---|
| Longa Duração: de 15 anos a 17 anos e 6 meses no embarque, cursando o Ensino Médio | Confirmado | Edital 007, item B.3 |
| Regulamento fala em até 18 anos incompletos | Confirmado, e diverge do edital | Regulamento, itens 4.1 e 4.3 |
| Taxa de inscrição de R$ 1.000, paga após aprovação do clube, sem devolução | Confirmado | Edital 007, item E.1 |
| R$ 16.500 de custos fixos em até 6 vezes no cartão, incluindo a mesada de R$ 400 por mês (até 11 meses) do jovem estrangeiro recebido | Confirmado | Edital 007, itens D.2 e E.2 |
| Seguro de US$ 800 a US$ 1.600 e fundo de emergência de no mínimo US$ 400 | Confirmado | Edital 007, itens G e H |
| Só clubes certificados, no máximo 2 candidatos por clube, 29 clubes certificados em 2025/26 | Confirmado | Edital 007, item A.2 e item 18 |
| Pontuação de 300 (candidato), 100 (família) e 100 (clube); indicação de 3 famílias e 1 adicional vale 35 dos 100 da família | Confirmado | Edital 007, anexo de critérios |
| Recusar a vaga na sua vez desclassifica; EUA, Canadá e Austrália exigem certificado de inglês | Confirmado | Edital 007, itens F.2 e F.3 |
| Seleção presencial, com data anunciada 30 dias antes e viagem paga pela família | Confirmado | Edital 007, itens A.7 e A.8 |
| Proibições durante o intercâmbio: álcool (mesmo com idade legal), drogas, dirigir, namoro, dívidas, tatuagens e piercings, faltar à escola e aos eventos, desrespeito | Confirmado | Regulamento, item 3.3 |
| Família anfitriã por 3 a 4 meses; certidões de todos os moradores com 18 anos ou mais, inclusive empregados, emitidas há menos de 6 meses | Confirmado | Regulamento, item 4.9 |
| Pagamento integral até 30 dias antes do embarque; seguro até 15 dias antes | Confirmado | Regulamento, itens 5.1 e 8.4 |
| Fundo e passaporte entregues ao chair anfitrião; retorno antecipado custeado pela família | Confirmado | Regulamento, itens 8.7.3 e 8.6.7 |
| O Rotary não valida os estudos feitos no exterior | Confirmado | Regulamento, item 4.4; Edital 007, item B.6 |
| Clube patrocinador da cidade do candidato ou a até 50 km | Confirmado | Regulamento, itens 2.2.4 e 4.3 |
| Jovem Destaque: 1 vaga, renda de até 3 salários mínimos, isenção de taxas, passagem e seguro pagos pelo distrito, vaga na América do Sul, Central ou México | Confirmado | Edital 008 e Regulamento, item 6 |
| NGSE deixou de ser programa oficial do RI em julho de 2024 | Confirmado por busca (aviso do RI de 20/05/2024) | rotary.org |
| Intercâmbio reconhecido como programa oficial do Rotary em 1975; clubes em mais de 100 países | Confirmado por busca | rotary.org |
| "Cerca de 7.500 jovens por ano" | Não confirmado: as fontes variam de 7.500 a 9.000 | Removido do site |
| 87 clubes e 1.509 associados em 30/11/2026 | Não conferido (fonte secundária) | No site com marcador de pendência |
| Itens do Código de Normas do RI (coberturas mínimas de seguro, regras de visita dos pais, oficial de proteção), regras estaduais de reclassificação escolar, autorização de viagem pelo e-Notariado | Não conferidos; o próprio estudo pede checagem no PDF oficial | Não publicados |

## 2. O que o protótipo já fazia de acordo com o estudo

- Topo que fala ao jovem e respostas rápidas para os pais logo abaixo (idade,
  custos, países).
- Custos em duas colunas (o que a rede cobre e o que a família paga) e valores
  de 2025/26 com fonte.
- Linha do tempo do processo com status de cada etapa.
- Site que muda com o estado do ciclo: "Avise-me" quando fechado, inscrição
  quando aberto, contagem regressiva só até o prazo real.
- Sem banner de cookies e sem pop-ups.
- Formulários com resumo de erros que leva ao campo, validação de idade por
  modalidade e confirmação clara.
- Acordeões no padrão do W3C; países em texto, sem bandeiras.
- Página de Proteção à Juventude e páginas para famílias anfitriãs e clubes.
- Fotos em WebP com carregamento tardio; zoom liberado no celular.

## 3. Aplicado nesta rodada

**Conteúdo corrigido com os documentos oficiais**

- Regras de conduta reescritas pelo Regulamento (item 3.3). O protótipo dizia
  que álcool era permitido com idade legal e que namoro era só desaconselhado;
  os dois são proibidos.
- Página de inbounds (PT, EN, ES): "regras do Distrito 4571" no lugar de "4 Ds
  de todo o Rotary".
- Idade da Longa Duração pela regra do edital, com a divergência do regulamento
  sinalizada; teste de idade do formulário de interesse ajustado à data de
  embarque.
- Custos com os valores e prazos do edital 2025/26, item a item, e a troca que
  o Rotary pede ("O que o Rotary pede em troca"), sem a frase sem fonte sobre
  agências custarem "múltiplos".
- Passo a passo com os fatos do edital: provas, pontuação, escolha da vaga,
  Guarantee Form, prazos de pagamento e seguro.
- Perguntas frequentes atualizadas e quatro novas: regras, viagem para a
  seleção, desistência e escola do estudante recebido.
- Família anfitriã: 3 a 4 meses por família, certidões de todos os moradores
  com 18 anos ou mais, vaga escolar em até 7 dias.
- Clubes: lista dos 29 clubes certificados em 2025/26, usada também na busca
  de clube (com a regra dos 50 km para cidades sem clube) e no seletor da
  inscrição.
- NGSE fora das modalidades para adolescentes, com nota para maiores de 18.
- Faixa de números com fonte: 100+ países, 1975, 29 clubes certificados e
  2 estados, no lugar de "8.000+" e "75+ anos", que não tinham fonte.

**Marca Rotary**

- Títulos em Open Sans condensada e pesada e citações em Georgia, as
  alternativas que o Brand Center indica para Frutiger e Sentinel. A Archivo
  saiu porque não tem respaldo na marca.
- Dourado só como fundo de texto preto ou sobre azul; no branco, o botão
  dourado ganhou contorno azul e os detalhes dourados viraram azul.
- Preto e cinzas trocados pelas cores oficiais (Black, Charcoal, Silver, Smoke,
  Powder Blue).
- Topo das páginas internas com bloco azul sólido ao lado da foto, sem texto
  sobre a imagem.
- Botões em caixa normal (caixa alta só cabe em rótulos de até três palavras).

**Melhorias rápidas de experiência**

- Formulário de interesse: três autorizações separadas e desmarcadas (aviso de
  abertura, contato do clube e WhatsApp com o nome do remetente), e-mail ou
  WhatsApp em vez dos dois, "Como conheceu" opcional.
- "Abrir todas as respostas" nas perguntas frequentes, e as respostas abertas
  na impressão.
- Selos informativos na página de proteção e "Canal de proteção" no rodapé.
- Atalho "Sou pai, mãe ou responsável" no topo da Home.
- "Mandar para meus pais no WhatsApp" no passo a passo da Home.

## 4. Onde o estudo diverge das escolhas atuais (decisão do André)

| Tema | O estudo recomenda | Situação no protótipo |
|---|---|---|
| Caixa dos títulos | Caixa normal; caixa alta só em sobretítulos e botões curtos | Caixa alta nos títulos curtos (referência visual escolhida), caixa normal nos longos |
| Sobretítulos | Caixa alta espaçada em Cranberry ou Violet | Não usados: o André pediu para evitar esse sinal de design feito por IA |
| Cores de energia | Cranberry, Violet, Orange, Turquoise e Sky Blue em blocos, sempre com o texto no contraste certo | Ainda não usadas; podem dar mais vibração jovem sem sair da marca |
| Navegação | Seis itens por tarefa (Programas, Como participar, Custos, Segurança, Histórias, Dúvidas) e o atalho "Para pais e responsáveis" | Sete itens que misturam tarefa e público |
| Rótulo "Inbounds" | "Jovens do mundo aqui", com glossário | Mantido "Inbounds (EN/ES)" |
| Inscrição | Pré-inscrição de três etapas, sem CPF, dados de saúde ou fotos; a inscrição oficial segue com o clube | Assistente de cinco etapas com CPF, RG, endereço, histórico, fotos e vídeo |
| Contato do responsável | Obrigatório abaixo de 16, opcional aos 16 e 17 | Obrigatório abaixo de 18 até validação jurídica |

## 5. Próximos passos sugeridos, em ordem

1. Feito: página "Para pais e responsáveis" (`#pais`) com resumo, diagrama
   interativo "quem cuida do seu filho" (cinco anéis no país anfitrião e três
   camadas no Brasil, cada uma com a regra que a sustenta), regras, antes do
   embarque, durante o ano, custos, escola, se algo der errado e perguntas de
   pais. Atalhos no topo da Home, na barra superior, no menu do celular e no
   rodapé.
2. Trocar o assistente de inscrição por uma pré-inscrição de três etapas
   ("Sobre você", "Seus responsáveis", "Seu clube"), com a primeira pergunta
   "Quem está preenchendo?".
3. Componente único "Ciclo atual": datas, valores e idades em um só lugar, com
   "última atualização" visível em todas as páginas que os mostram.
4. Comparativo Rotary e agência comercial, com os mesmos itens dos dois lados,
   faixas publicadas, data e fonte.
5. Teste de elegibilidade de um minuto, sem dados pessoais até o resultado.
6. Navegação por tarefas com seis itens e glossário (Rotex, conselheiro,
   Guarantee Form, inbound e outbound).
7. Barra de ação fixa no celular e WhatsApp no mesmo lugar em todas as páginas.
8. Histórias em vídeo vertical legendado, com ex-intercambistas adultos e pais.
9. Sessão online para famílias, gravada e legendada.
10. Política de privacidade em linguagem simples para adolescentes.

## 6. Critérios para publicar (do estudo)

- Nenhum link "#", nenhum texto de modelo, nenhuma idade, data ou valor fora do
  componente central de dados.
- Carimbo de atualização visível e um responsável por ciclo, com troca de
  conteúdo a cada ano rotário, em julho.
- WCAG 2.2 AA e ABNT NBR 17225; LCP de até 2,5 s, INP de até 200 ms e CLS de
  até 0,1 no celular.
- Nenhum cookie de publicidade nem pixel de remarketing; nenhuma urgência
  fabricada.
