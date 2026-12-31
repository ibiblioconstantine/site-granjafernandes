# Changelog — Granja Fernandes / GitHub Pages

## 2026-12-31 — Restauração literal do HTML do Guia Sanitário Avícola

- O arquivo `guia-sanitario-aviario.html` foi restaurado para corresponder ao HTML integral enviado pelo usuário na conversa.
- A restauração preserva o conteúdo, a estrutura, os estilos CSS, a tabela, os textos, os filtros, os pop-ups e o JavaScript exatamente como fornecidos, sem revisão editorial ou alteração funcional.
- Os metadados foram mantidos exatamente como no HTML enviado: `noindex, nofollow`.
- A página continua independente e fora dos menus, da Home e dos links de navegação pública.
- O conteúdo técnico (indicações, princípios ativos, doses e períodos de carência) foi preservado como material fornecido pelo usuário e não foi validado nesta operação.

### Rastreabilidade
- `GF-CODE-072` — restauração literal de `guia-sanitario-aviario.html`.


## 2026-09-20 — Correção visual dos produtos e rodapé

### Correção dos cartões de produtos
- Mantido o alinhamento estrutural dos cartões nas páginas **Início** e **Nossos Ovos**.
- Removida a camada HTML/CSS de selo que estava sendo desenhada sobre as imagens dos produtos.
- As etiquetas de **06 OVOS, 10 OVOS, 12 OVOS e 20 OVOS** voltaram a ser exclusivamente as etiquetas originais incorporadas nas próprias imagens dos produtos.
- Com isso, foram restaurados:
  - a cor de fundo original das etiquetas;
  - o ícone original existente dentro das etiquetas;
  - o posicionamento original das informações gráficas das imagens.
- Removidos os estilos `product-badge` e `egg-icon` introduzidos na alteração anterior.

### Rodapé
Foi padronizado o encerramento do rodapé com:
- **© 2026 Granja Fernandes. Todos os direitos reservados.**
- **Granja Fernandes® é uma marca registrada. É proibida a reprodução total ou parcial sem autorização prévia.**

A página **404** também passou a possuir um rodapé mínimo com essas duas informações.

### Rastreabilidade
- Correção dos produtos: `GF-CODE-014`
- Ajuste estrutural/CSS: `GF-CODE-015`
- Aviso de marca nos rodapés: `GF-CODE-016`
- Rodapé da página 404: `GF-CODE-017`

A documentação integral das decisões permanece no repositório privado de controle do projeto.

## 2026-09-20 — Associação das imagens das receitas

- A página `receitas.html` foi corrigida para usar imagens individuais correspondentes às receitas 1 a 8.
- Caminho padronizado: `assets/images/recipes/`.
- Arquivos esperados: `01_farofa_de_ovos.png`, `02_moqueca_de_ovos.png`, `03_ovo_poche.png`, `04_fios_de_ovos.png`, `05_panqueca_banana_aveia.png`, `06_omelete_banho_maria.png`, `07_arroz_de_frigideira.png` e `08_ovos_dourados_tomate_queijo.png`.
- Os oito arquivos de imagem de origem estão disponíveis entre os materiais fornecidos para o projeto; contudo, a ferramenta GitHub disponível nesta execução não permite transferir diretamente os bytes dos PNGs anexados para blobs binários do repositório. Por isso, a associação no HTML foi preparada, mas a presença física dos oito PNGs no repositório ainda precisa ser concluída.

## 2026-09-21 — Validação final das imagens das receitas

- Verificada a árvore `main` do repositório após o upload realizado pelo usuário.
- Confirmados os 8 arquivos PNG em `assets/images/recipes/`.
- Conferidas as 8 referências em `receitas.html`; todas apontam para os respectivos arquivos e os nomes coincidem.
- Confirmado no CSS que `.recipe-media img` aplica largura total e `object-fit: cover`, permitindo a renderização das imagens no layout atual.
- Não foi necessária alteração de caminho ou nomenclatura no HTML nesta etapa.

## 2026-09-21 — Mapa incorporado na página Contato

- Adicionado um quadro próprio para o Google Maps na página `contato.html`, usando exatamente o código de embed fornecido para a localização da Granja Fernandes.
- O iframe recebeu título acessível, carregamento lazy, `allowfullscreen` e `referrerpolicy` conforme o código fornecido.
- Criado estilo responsivo para o quadro, com borda, cantos arredondados, fundo e largura adaptável ao container da página.
- O botão existente **ABRIR NO GOOGLE MAPS** foi mantido.

## 2026-09-21 — Reposicionamento do mapa na página Contato

- O mapa do Google Maps foi retirado do interior do quadro **Entrega**.
- Foi criado um terceiro quadro exclusivo, **Localização da Granja**, abaixo dos dois quadros principais (**Atendimento** e **Entrega**).
- O novo quadro ocupa toda a largura do container, correspondendo à largura conjunta dos dois quadros superiores no desktop, conforme o leiaute solicitado.
- O embed do Google Maps foi mantido sem alteração de URL/parâmetros.
- O botão **ABRIR NO GOOGLE MAPS** permanece dentro do quadro **Entrega**.

## 2026-09-21 — Correção da largura do quadro do Maps

- Revisado o leiaute da página **Contato** após a validação visual.
- O quadro **Localização da Granja** foi explicitamente definido com `width: 100%` para ocupar toda a largura disponível do container.
- O container interno do mapa também recebeu `width: 100%`.
- O iframe passou a ter largura total e altura explícita de 450px, preservando a responsividade horizontal.
- A estrutura permanece: **Atendimento** + **Entrega** na primeira linha e **Localização da Granja / Maps** em um terceiro quadro abaixo, com a largura conjunta dos dois quadros superiores.

## 2026-09-21 — Ajuste final do quadro do Maps

- Removido o título **“Localização da Granja”** do terceiro quadro da página **Contato**.
- O quadro permanece reservado exclusivamente ao mapa incorporado, mantendo a largura integral e o leiaute aprovado.

## 2026-09-22 — Simplificação final da página Contato

- O topo **Contato, Pedidos e Entrega** passou a usar diretamente o mesmo fundo da página, sem o degradê do `page-hero`.
- O quadro **Atendimento** deixou de ter fundo, bordas, raio e sombra, preservando os traços horizontais internos das informações.
- Removido o botão **FAZER PEDIDO** de dentro de Atendimento.
- Adicionada ao final de Atendimento a mensagem centralizada **“Consulte sobre Entregas pelo whatsapp”**, com tamanho de fonte igual ao texto do quadro e destaque por peso tipográfico.
- O quadro **Entrega** foi eliminado integralmente.
- O quadro do **Maps** deixou de ter fundo, bordas, raio e sombra; permanece apenas o mapa incorporado, ocupando a largura do container.
- Atendimento passou a ocupar a mesma largura integral anteriormente usada pelo quadro do Maps.
- Removido o bloco **“Observação sobre a primeira versão”** imediatamente antes do rodapé.

## 2026-09-22 — Atualização das páginas Receitas e Contato

### Receitas
- Adicionadas as receitas **09 — Ovo Mexido com Rap10 (Estilo Burrito Crocante)** e **10 — Ovos com Atum e Batatas ao Molho Cremoso de Mostarda**.
- Associadas às receitas 09 e 10 as imagens já presentes em `assets/images/recipes/`.
- Removida a mensagem de **Nota editorial** do final da página.
- Substituído o CTA **COMPRAR OVOS** por **COMPRAR OVOS FRESCOS DE QUALIDADE** nas 10 receitas.
- CTAs das receitas centralizados horizontalmente dentro de cada card.

### Contato
- Atendimento e Maps reorganizados lado a lado.
- Atendimento ocupa 1/3 da largura e Maps ocupa 2/3 da largura do layout desktop.
- Removidas as informações **Pedidos pelo WhatsApp** e **Todos os dias, em qualquer horário.** do quadro Atendimento.
- O layout permanece responsivo, empilhando os blocos em telas menores.


## 2026-09-29 — Reconstrução visual da página 404

- A página `404.html` foi reconstruída para seguir o layout visual da referência aprovada: identidade da Granja Fernandes no topo, composição central do erro 404 com ovo estilizado, mensagem de página não encontrada e área de ações.
- A logo exibida na página é a **imagem oficial já existente em `assets/images/logo.png`**, preservada sem redesenho, alteração ou recriação.
- A dimensão da logo é controlada por CSS com proporção automática (`height: auto`), incluindo ajuste específico para telas menores.
- O botão **PÁGINA INICIAL** aponta para `index.html`.
- O botão **VOLTAR** usa o histórico do navegador e, quando não houver histórico disponível, direciona para `index.html`.
- Foram adicionados elementos decorativos em CSS para aproximar a composição da referência sem alterar a logo oficial.

### Rastreabilidade
- `GF-CODE-031` — reconstrução estrutural da página 404, uso da logo oficial e navegação funcional.
- `GF-CODE-032` — estilos visuais responsivos da página 404.


## 2026-10-01 — Padronização de indentação e legibilidade do código

### Task 64 — Código human friendly
- Reformatados os arquivos HTML de todas as páginas do site:
  - `index.html`
  - `nossa-historia.html`
  - `nossos-ovos.html`
  - `receitas.html`
  - `contato.html`
  - `404.html`
- Reformatado o CSS global em `assets/css/style.css`.
- Padronizada a indentação hierárquica do JavaScript em `assets/js/main.js`.
- Padrão adotado: **2 espaços**, sem tabs, UTF-8, LF e quebra de linha final.
- Criados `.editorconfig` e `.prettierrc.json` para estabelecer o padrão de formatação do projeto.
- Criado `docs/CODING_STYLE.md` para registrar a regra de manutenção.
- A alteração é exclusivamente de organização/formatação do código, sem mudança intencional de conteúdo, URLs, assets ou comportamento funcional.

### Rastreabilidade
- `GF-CODE-033` a `GF-CODE-039` — formatação inicial dos arquivos HTML e CSS.
- `GF-CODE-040` e `GF-CODE-041` — padronização e correção hierárquica do JavaScript.
- `GF-CODE-042` e `GF-CODE-043` — normalização dos scripts da página 404.
- `GF-CONFIG-001` — `.editorconfig`.
- `GF-CONFIG-002` — `.prettierrc.json`.
- `GF-DOC-048` — documentação do padrão de código.

## 2026-10-01 — Atualizações da página Início

### Task 65 — Ajustes de navegação, hero e CTAs
- Eliminado o botão **CONHEÇA A GRANJA** da área principal da Home.
- O botão **FAÇA SEU PEDIDO** do cabeçalho, menu móvel e área principal agora direciona para `nossos-ovos.html`.
- A imagem `assets/images/hero-granja.png` passou a ocupar toda a largura da viewport e ficou posicionada no topo da área hero, imediatamente após o cabeçalho.
- Eliminada a caixa **Direto da granja — Produção familiar e atendimento direto pelo WhatsApp.**
- Adicionado ícone de WhatsApp aos CTAs que mantêm ação via WhatsApp na página Início.
- Centralizada a mensagem **Compras em maior quantidade: caixa com 30 dúzias sob consulta.**
- Centralizado o botão **CONSULTAR ATACADO**.
- Mantida a ação de consulta via WhatsApp no botão de atacado.
- Ajustes responsivos aplicados para a imagem hero em telas menores.

## 2026-10-01 — Clube e ajustes de CTAs

### Task 66 — Página Clube e ajustes de CTA
- Removido o botão **FAÇA SEU PEDIDO** localizado imediatamente abaixo da frase **É o sabor do campo servido diretamente à sua mesa.** na página Início.
- Redimensionada a tipografia dos CTAs com ação WhatsApp para manter **PEDIR PELO WHATSAPP** em uma única linha dentro dos botões.
- Removida a seta do botão **CONHECER O CLUBE**.
- Atualizada a frase para **Conheça o Clube de Ovos da Granja Fernandes e consulte as possibilidades de frequência.**
- Criada a página **Clube** em `clube.html`, com conteúdo provisório claramente apresentado como condições ainda em definição.
- Os botões relacionados ao Clube existentes na Home e em Nossos Ovos foram direcionados para `clube.html`.


## 2026-10-02 — Verificação final das Tasks 65 e 66

### Conclusão complementar
- Verificada a Home após as implementações das Tasks 65 e 66.
- Identificado que permanecia um terceiro cartão da seção de diferenciais com o título **Direto da granja**; o cartão foi removido integralmente, concluindo a exigência de eliminar a caixa correspondente.
- Removido também o bloco HTML vazio `.hero-actions` que havia permanecido após a retirada do CTA sob o slogan.
- Confirmado que o botão **FAÇA SEU PEDIDO** do cabeçalho e do menu móvel direciona para `nossos-ovos.html`.
- Confirmado que `hero-granja.png` ocupa a largura da viewport no topo do hero.
- Confirmados os ícones de WhatsApp nos CTAs da Home que utilizam ação WhatsApp.
- Confirmados o texto e o botão de atacado centralizados.
- Confirmada a ausência da seta no CTA **CONHECER O CLUBE** e o redirecionamento dos CTAs do Clube para `clube.html`.
- Confirmada a existência da página `clube.html` com conteúdo provisório e indicação de que as condições comerciais definitivas ainda estão em definição.

### Rastreabilidade
- `GF-CODE-046` — conclusão complementar das Tasks 65/66 na Home.


## 2026-10-25 — Preços do catálogo direcionados para consulta

- Removidos os valores unitários publicados nas opções de 06, 10, 12 e 20 ovos nas páginas `index.html` e `nossos-ovos.html`.
- Em cada opção, o preço foi substituído por **“Consulte o preço pelo WhatsApp”**, preservando as embalagens e os CTAs de contato para conduzir o cliente ao atendimento comercial.
- Mantidos os valores que não são preços dos produtos, como a taxa de entrega e as condições de entrega já informadas.
- Commit de código: `GF-CODE-047`.


## 2026-12-10 — Atualização do WhatsApp principal

- Atualizado o número principal de atendimento e vendas para **(41) 99266-9630** em todas as páginas públicas que exibem contato.
- Atualizado o número de destino centralizado em `assets/js/main.js`, garantindo que os CTAs `data-whatsapp` abram a conversa com o número principal.
- Mantidos os textos de mensagem dos botões e os demais elementos visuais.
- Commit de código: `GF-CODE-048`.


## 2026-12-31 — Publicação com domínio personalizado

- Configurado no Registro.br, em modo avançado, o apontamento DNS para o GitHub Pages.
- Criados quatro registros do tipo A para o domínio raiz `granjafernandes.com.br`, apontando para os endereços IPv4 oficiais do GitHub Pages: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`.
- Criado o registro CNAME de `www.granjafernandes.com.br` para `ibiblioconstantine.github.io`.
- Cadastrado no GitHub Pages o domínio personalizado `www.granjafernandes.com.br`; arquivo `CNAME` confirmado no repositório com esse conteúdo.
- Validado pelo GitHub o DNS (mensagem **DNS check successful**).
- Habilitada a opção **Enforce HTTPS** no GitHub Pages.
- Usuário confirmou que os dois endereços, com e sem `www`, abrem o site.
- Nenhuma alteração de conteúdo ou layout das páginas foi realizada nesta etapa; o trabalho concentrou-se na publicação pelo domínio próprio.

### Resultado
O site está acessível pelo domínio personalizado com HTTPS: `https://www.granjafernandes.com.br/` e `https://granjafernandes.com.br/`.

### Rastreabilidade
- `GF-DOC-069` — documentação da configuração DNS, validação GitHub Pages e ativação HTTPS.


## 2026-12-31 — Ativação da página Site em construção

- Criada página temporária responsiva com a identidade visual da Granja Fernandes e a logo oficial existente.
- A página inicial passou a exibir o aviso **Site em construção**.
- Páginas internas conhecidas redirecionam imediatamente à página inicial de manutenção.
- A página 404 também exibe a manutenção para caminhos HTML inexistentes.
- Mantidos WhatsApp principal (41) 99266-9630 e e-mail contato@granjafernandes.com.br.
- Aplicados metadados temporários `noindex, nofollow`.
- Criado `docs/MANUTENCAO_SITE.md` com escopo, comportamento, limitações e procedimento de reversão.
- Identificadores: `GF-CODE-070` e `GF-DOC-070`.


## 2026-12-31 — Página interna de classificação de ovos

- Criada a página independente `classificacao-ovos.html`, destinada ao uso interno da Granja Fernandes.
- A página não foi adicionada ao menu, cabeçalho, rodapé ou demais links de navegação do site.
- Incluídos metadados `noindex, nofollow, noarchive` para orientar mecanismos de busca a não indexarem a página.
- Conferidos os limites de peso no Anexo I da Portaria SDA/MAPA nº 1.179/2024: Médio (38 g a 47,99 g), Grande (48 g a 57,99 g), Extra (58 g a 67,99 g) e Jumbo (mínimo de 68 g).
- Corrigida a equivalência matemática por dúzia para refletir a multiplicação exata dos limites unitários por 12; incluído aviso de que a classificação normativa é individual, por unidade, e não pela média da dúzia.
- Removidas afirmações especulativas sobre idade das aves, espessura da casca, gema dupla e perfil produtivo como se fossem características das classes.
- Incluídos detalhes interativos acessíveis, fechamento por botão, clique fora e tecla Escape, foco inicial no controle de fechar e retorno do foco ao botão acionador.
- Adicionada referência ao PDF oficial disponibilizado pelo Ministério da Agricultura e Pecuária.
- A página é acessível por URL direta; `noindex` não constitui autenticação nem controle de acesso.

### Rastreabilidade
- `GF-CODE-071` — página interna de classificação de ovos.
- `GF-DOC-071` — documentação e validação normativa.


## 2026-12-31 — Guia Sanitário Avícola (página interna)

- Criada a página independente `guia-sanitario-aviario.html`, sem inclusão em menus, Home ou navegação pública.
- Aplicados metadados `noindex, nofollow, noarchive` para solicitar aos mecanismos de busca que não indexem o conteúdo.
- Mantidos os 16 produtos mencionados no material recebido, em uma tabela com busca, filtros e fichas modais.
- Revisão de segurança editorial: removidas da apresentação operacional as doses e carências não verificadas. Os princípios ativos foram mantidos como informações preliminares e marcados para conferência da embalagem/bula.
- Incluído aviso destacado de que a página não é prescrição veterinária e de que nenhuma dose ou carência para ovos foi validada.
- Corrigidos aspectos de interação: botões com estado acessível, fechamento de modal por Escape/clique externo, retorno do foco e filtros funcionais.
- A página não foi adicionada a menus, sitemap ou links da página inicial. O acesso é somente por URL direta; `noindex` não equivale a autenticação ou controle de acesso.
- Identificador de rastreabilidade: `GF-CODE-072 / GF-DOC-072`.
