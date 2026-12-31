# Controle de Pendências — Granja Fernandes

Documento de acompanhamento da primeira versão do site publicada via GitHub Pages.

> **Nota de segurança:** este repositório é público. Por isso, este documento registra apenas informações de projeto apropriadas para exposição pública. Dados internos, contatos alternativos, informações regulatórias ainda não validadas e detalhes administrativos não devem ser armazenados aqui.

| ID | Categoria | Pendência | Prioridade | Status |
|---:|---|---|---|---|
| 1 | Localização | Endereço exato da granja | Crítica | Confirmado |
| 2 | Localização | Link oficial do Google Maps | Alta | Confirmado |
| 3 | Entrega | Cidades/regiões atendidas | Crítica | Confirmado |
| 4 | Entrega | Periodicidade das entregas | Crítica | Confirmado |
| 5 | Entrega | Horário/turno de atendimento e retirada | Alta | Confirmado |
| 6 | Entrega | Taxa de entrega | Crítica | Confirmado |
| 7 | Entrega | Pedido mínimo | Alta | Confirmado |
| 8 | Pagamento | Formas de pagamento | Alta | Confirmado |
| 9 | Clube | Preço dos planos | Crítica | Em revisão |
| 10 | Clube | Quantidade por entrega | Crítica | Em revisão |
| 11 | Clube | Dia da entrega | Alta | Em revisão |
| 12 | Clube | Taxa de entrega do clube | Alta | Confirmado |
| 13 | Clube | Forma de pagamento do clube | Alta | Em revisão |
| 14 | Clube | Cancelamento/fidelidade | Média | Confirmado |
| 15 | Atendimento | Segundo WhatsApp | Média | Confirmado |
| 16 | Produção | Sistema real de criação | Crítica | Confirmado |
| 17 | Produção | Alimentação | Crítica | Confirmado |
| 18 | Produção | Hormônios/promotores de crescimento | Crítica | Confirmado |
| 19 | Produção | Coleta diária | Alta | Confirmado |
| 20 | Produção | Termos de bem-estar | Alta | Confirmado |
| 21 | Regularização | Registro/inspeção | Crítica | Em revisão |
| 22 | Produtos | Lista final de produtos | Crítica | Confirmado |
| 23 | Produtos | Venda de galinhas de postura | Alta | Confirmado |
| 24 | Produtos | Caixa atacado 30 dúzias | Alta | Confirmado |
| 25 | Produtos | Preço/condição da caixa atacado | Média | Confirmado |
| 26 | Conteúdo | Texto institucional definitivo | Alta | Pendente |
| 27 | Conteúdo | Receitas iniciais | Média | Confirmado |
| 28 | Conteúdo | Dicas/educação | Média | Pendente |
| 29 | Mídias | Fotos institucionais reais | Alta | Confirmado |
| 30 | Mídias | Imagem oficial do Header | Alta | Pendente |
| 31 | Mídias | Ícones do rodapé | Média | Pendente |
| 32 | Redes Sociais | Instagram oficial | Média | Pendente |
| 33 | Redes Sociais | Facebook oficial | Média | Pendente |
| 34 | Legal | Política de Privacidade | Alta | Pendente |
| 35 | Legal | Termos de Uso | Alta | Pendente |
| 36 | Domínio | Domínio operacional e DNS | Média | Confirmado |
| 37 | E-mail | Caixa postal institucional | Média | Em revisão |
| 38 | Arquitetura | Estrutura final de páginas | Alta | Confirmado |
| 39 | Identidade | Favicon | Baixa | Em revisão |
| 40 | Medição | Google Analytics | Média | Em revisão |
| 41 | Medição | Google Search Console | Média | Em revisão |
| 42 | Código | CTA “Falar Conosco” → WhatsApp | Alta | Confirmado |
| 43 | Código | Horários no código | Alta | Confirmado |
| 44 | Código | Região no código | Alta | Confirmado |
| 45 | Código | Catálogo no código | Crítica | Em revisão |

## Regra de atualização

Quando uma pendência for validada, atualizar o status e registrar a alteração em um commit do repositório.

Estados utilizados:

- **Confirmado** — informação aprovada para implementação/publicação.
- **Em revisão** — existe definição parcial ou depende de validação complementar.
- **Pendente** — informação ainda não fornecida/aprovada.

## Situação da V1

A primeira versão do site está publicada em GitHub Pages e utiliza HTML, CSS e JavaScript estáticos.

A implementação deve continuar somente com informações confirmadas. Itens pendentes ou em revisão não devem ser transformados em conteúdo definitivo sem nova validação.

## Controle interno vinculado

A matriz integral, com respostas/anotações e demais informações internas do projeto, é mantida no repositório privado:

https://github.com/ibiblioconstantine/site-granjafernandes-interno

## Atualizações posteriores

- **46** — Rodapé padronizado com `© 2026 Granja Fernandes. Todos os direitos reservados.`
- **47** — Hierarquia do título principal da Home ajustada para “Ovos Caipiras” + “da Granja Fernandes”.
- **49** — Produto “Galinhas de Postura Caipira” removido do catálogo.
- **50** — Alinhamento dos cartões de produtos ajustado nas páginas Início e Nossos Ovos.
- **51** — A tentativa de criar um selo HTML/CSS com ícone ovalado foi posteriormente revertida por decisão de preservar os selos originais incorporados nas imagens dos produtos.
- **52** — Oito receitas foram estruturadas na página Receitas; a associação definitiva dos arquivos PNG ainda permanece em revisão técnica.
- **53** — Removida a sobreposição dos selos HTML/CSS, restaurando cor e ícone originais das etiquetas das imagens dos produtos.
- **54** — Adicionado ao rodapé: `© 2026 Granja Fernandes. Todos os direitos reservados.` e `Granja Fernandes® é uma marca registrada. É proibida a reprodução total ou parcial sem autorização prévia.`

A matriz integral e atualizada permanece no repositório privado de controle do projeto.

- **55** — Os oito PNGs das receitas foram adicionados ao repositório e validados contra as referências de `receitas.html`; pendência técnica encerrada.

- **56** — Mapa incorporado na página Contato com o código de embed fornecido pelo usuário; botão externo do Google Maps preservado. Status: **Confirmado**.

- **57** — Mapa reposicionado para um terceiro quadro abaixo de Atendimento e Entrega, ocupando toda a largura do container. Status: **Confirmado**.

- **58** — Corrigida a largura do terceiro quadro do Maps para ocupar 100% da largura do container, abaixo dos quadros Atendimento e Entrega. Status: **Confirmado**.

- **59** — Removido o texto “Localização da Granja” do terceiro quadro da página Contato; quadro permanece dedicado ao embed do Maps. Status: **Confirmado**.

- **60** — Simplificação estrutural da página Contato: fundos/bordas removidos, quadro Entrega eliminado, mensagem de consulta de entregas adicionada em Atendimento, mapa mantido sem moldura e bloco de observação removido. Status: **Confirmado**.

- **61** — Receitas 09 e 10 adicionadas com imagens, Nota editorial removida e CTAs atualizados/centralizados. Status: **Confirmado**.
- **62** — Contato reorganizado com Atendimento e Maps lado a lado na proporção 1:2; informações sobre pedidos pelo WhatsApp removidas do quadro. Status: **Confirmado**.


- **63** — Página 404 reconstruída conforme a referência visual: logo oficial existente em `assets/images/logo.png` utilizada diretamente e preservada; composição 404 estilizada em CSS; botão **PÁGINA INICIAL** com destino funcional para `index.html`; botão **VOLTAR** com histórico do navegador e fallback para a Home. Status: **Confirmado**.


- **64** — Código human friendly: HTML de todas as páginas, CSS global e JavaScript padronizados com indentação de 2 espaços; adicionados `.editorconfig`, `.prettierrc.json` e documentação do padrão. Alteração de formatação sem mudança intencional de conteúdo ou comportamento. Status: **Confirmado**.

- **65** — Página Início: removido **CONHEÇA A GRANJA**; **FAÇA SEU PEDIDO** passou a direcionar para `nossos-ovos.html`; `hero-granja.png` passou a ocupar toda a largura no topo do hero; o cartão/caixa **Direto da granja** foi eliminado integralmente; ícones de WhatsApp adicionados aos CTAs com ação WhatsApp; mensagem de compras em maior quantidade e botão **CONSULTAR ATACADO** centralizados. Status: **Confirmado**.

- **66** — Clube e CTAs: removido CTA principal sob o slogan da Home; bloco HTML vazio remanescente também eliminado; ajustada tipografia dos CTAs WhatsApp para uma linha; removida seta do botão do Clube; texto do Clube atualizado; criada `clube.html` com conteúdo provisório; botões relacionados ao Clube direcionados à nova página. Status: **Confirmado**.

- **67** — Catálogo / Estratégia comercial: removidos os preços dos pacotes de 06, 10, 12 e 20 ovos nas páginas Início e Nossos Ovos; cada opção agora exibe “Consulte o preço pelo WhatsApp” e mantém o CTA de contato. Valores de entrega não foram alterados. Status: **Confirmado**.

- **68** — Atendimento / WhatsApp: atualizado o número principal de atendimento e vendas para **(41) 99266-9630** em todas as páginas públicas e no script central de geração dos links WhatsApp. Status: **Confirmado**.

| 69 | Publicação / Domínio | Configuração do domínio personalizado e HTTPS | Conectar `granjafernandes.com.br` ao GitHub Pages e validar acesso seguro com e sem www. | DNS configurado no Registro.br; quatro registros A e um CNAME; domínio `www.granjafernandes.com.br` cadastrado no GitHub; DNS check successful; Enforce HTTPS ativado; usuário confirmou abertura dos dois endereços. | Alta | Concluído em 2026-12-31. Não houve alteração de conteúdo/layout do site. | Confirmado |

| 70 | Publicação / Manutenção | Página Site em construção | Exibir uma página temporária em todos os acessos às páginas HTML do site enquanto o conteúdo é revisado. | Página implementada em index.html e 404.html; páginas internas redirecionam para a raiz; WhatsApp e e-mail preservados; instruções de reversão em docs/MANUTENCAO_SITE.md. | Alta | Ativada em 2026-12-31. Arquivos anteriores recuperáveis pelo histórico Git. | Confirmado |


| 71 | Conteúdo interno / Classificação | Página de classificação de ovos por peso | Criar página independente, fora da navegação pública, com faixas conferidas na Portaria SDA/MAPA nº 1.179/2024. | `classificacao-ovos.html` criada; sem links no menu; metadados noindex/nofollow; limites do Anexo I conferidos; equivalência por dúzia identificada como cálculo auxiliar. | Média | Concluído em 2026-12-31. Página acessível por URL direta; não possui autenticação. | Confirmado |


| 72 | Conteúdo interno / Sanidade avícola | Guia Sanitário Avícola — aves de postura | Criar página independente e oculta, com busca/filtros e fichas de revisão dos produtos citados. | `guia-sanitario-aviario.html` criada sem links na navegação; metadados noindex/nofollow/noarchive; doses e carências não validadas retiradas da apresentação operacional; aviso veterinário destacado; 16 produtos listados para conferência de bula. | Alta | Implantado em 2026-12-31. Acesso por URL direta; não possui senha ou autenticação. | Confirmado |
