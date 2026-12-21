# Ministério ADEALGO

Sistema da **Assembleia de Deus Missão de Águas Lindas de Goiás (ADEALGO)**, com três partes:

- **Site público**: apresenta o ministério, os pastores, os cultos, os eventos e as congregações.
- **Painel administrativo**: secretaria da igreja, com cadastro de membros, documentos, carteirinhas, relatórios e o conteúdo do site.
- **Portal do membro**: cada membro consulta os próprios dados, carteirinhas e documentos.

> **Versão 1.2.0** · As telas abaixo foram capturadas em 15/12/2026, num banco de homologação só com dados de teste: nomes, CPFs e telefones são fictícios. Cada tela também aparece no celular, em [Telas no celular](#telas-no-celular).

## Sumário

- [Site público](#site-público)
- [Painel administrativo](#painel-administrativo)
  - [Membros](#membros)
  - [Pastores, congregações e agenda](#pastores-congregações-e-agenda)
  - [EBD, Departamentos, Cantina e Missão](#ebd-departamentos-cantina-e-missão)
  - [Conteúdo do site](#conteúdo-do-site)
  - [Documentos, carteirinhas e relatórios](#documentos-carteirinhas-e-relatórios)
  - [Administração e auditoria](#administração-e-auditoria)
- [Portal do membro](#portal-do-membro)
- [Telas no celular](#telas-no-celular)
- [Perfis e permissões](#perfis-e-permissões)
- [Passo a passo com as telas](#passo-a-passo-com-as-telas)
- [Arquitetura](#arquitetura)
- [Identidade visual](#identidade-visual)
- [Tecnologias](#tecnologias)

---

## Site público

### Página inicial

O banner mostra fotos da igreja sob um degradê e dois botões: "Faça parte da família" e "Encontre uma congregação". O título, a linha de cima e as fotos do fundo são editáveis pelo painel, em **Conteúdo do Site**.

![Página inicial](docs/telas/01-site-inicio.jpg)

### Avisos e destaques

Logo abaixo do topo aparecem os avisos cadastrados no painel, com imagem, texto e botão opcionais. Cada aviso pode ter um período para aparecer (por exemplo, só na semana do evento). Sem nenhum aviso vigente, a seção não aparece.

![Avisos e destaques](docs/telas/01b-site-avisos.jpg)

### História do Ministério

O texto e as fotos que passam ao lado dele são editáveis pelo painel, em **Conteúdo do Site**.

![História do Ministério](docs/telas/02-site-historia.jpg)

### Pastores do Ministério

Clique ou passe o mouse sobre a foto para ler a biografia de cada pastor. Os pastores exibidos são os marcados como **Pastor do Ministério** no cadastro.

![Pastores do Ministério](docs/telas/03-site-pastores-ministerio.jpg)

### Pastores nas Congregações

Carrossel com os pastores ativos. O botão "Ver Biografia" abre a biografia com as redes sociais.

![Pastores nas congregações](docs/telas/04-site-pastores-congregacoes.jpg)

### Cultos

Horários de cada congregação, com link para o mapa e para a transmissão.

![Cultos](docs/telas/05-site-cultos.jpg)

### Eventos

Os próximos eventos em destaque. Eventos que já passaram saem da lista automaticamente. O banner aparece inteiro, sem cortes, em qualquer formato: feed 4:5, quadrado ou stories. Há botão de inscrição quando o evento tem link.

![Eventos](docs/telas/06-site-eventos.jpg)

**Compartilhar:** cada evento tem um botão **Compartilhar**.

- **No celular**, abre o menu do próprio aparelho (WhatsApp, Instagram, Facebook etc.) e envia a **imagem do banner** junto com o título, a data e o link do evento.
- **No computador**, oferece WhatsApp, Facebook, copiar link e baixar o banner.

Tocar no banner abre a **página do evento** (`evento.xhtml?id=N`), com o banner grande e os botões **Compartilhar** e **Baixar banner**. Quando o link é enviado, o WhatsApp e o Facebook mostram uma prévia com o banner e o título.

![Página do evento no celular](docs/telas/06b-site-evento-celular.jpg)

### Congregações

Endereço de cada congregação, com link para o Google Maps. O mapa interativo aparece abaixo dos cards (não aparece na captura).

![Congregações](docs/telas/07-site-congregacoes.jpg)

### Conferir documento

Ofícios e carteirinhas trazem um QR Code que abre a conferência pública do documento: situação, número, data e, no ofício, o assunto e quem assinou. O QR usa um endereço curto (`/v/código`), mais fácil de ler no papel. Se o QR não puder ser lido, a página **Conferir documento** (link no rodapé do site) aceita o código impresso no rodapé do ofício, em maiúsculas ou minúsculas, ou o link colado. Os endereços dos documentos já impressos continuam funcionando.

![Conferir documento](docs/telas/07b-site-conferir.jpg)

### No celular e acesso restrito

O site se adapta a telas pequenas. O botão **Área Restrita** leva ao login.

**App no celular:** o sistema pode ser instalado como aplicativo, no Android e no iPhone, e o ícone abre direto no login (se a pessoa já estiver logada, vai para a área dela).

- **Android (Chrome):** na tela de login aparece **Instalar o app**; ou menu ⋮ > **Instalar app**. O site não mostra o botão, para não tirar a atenção da página inicial.
- **iPhone (Safari):** botão **Compartilhar** > **Adicionar à Tela de Início**. A tela de login mostra esse passo a passo.
- Quem instalou antes de existir o ícone do ministério deve remover o atalho e instalar de novo.
- Sem internet, o app mostra um aviso de "Sem conexão" em vez de uma página de erro. Nenhum dado fica guardado no aparelho.

| Celular | Login |
|---|---|
| ![Site no celular](docs/telas/09-site-celular.jpg) | ![Login](docs/telas/08-login.jpg) |

**Privacidade e cookies:** o rodapé leva à página pública **Privacidade e cookies** (`/privacidade.xhtml`), com o termo em vigor, o encarregado e a lista de cookies. O site usa só cookies necessários (sessão de acesso e, se a pessoa marcar, "lembrar este dispositivo" da verificação em duas etapas); um aviso no rodapé da tela explica isso até a pessoa clicar em **Entendi**.

---

## Painel administrativo

O menu lateral é organizado em grupos: Pessoas, Igreja e Agenda, Documentos e Relatórios, Comunicação e Administração. Cada pessoa vê somente os itens a que tem permissão, e um grupo sem nenhum item liberado não aparece. O menu pode ser recolhido e continua assim nas outras páginas; o desenho no topo dele é escolhido pelo administrador em **Administração › Marca do menu**.

O início do painel reúne:

- **Programação da semana** publicada da congregação, com a escala de consagração e as fotos das pessoas (também no portal do membro).
- **Avisos:** os avisos da congregação de quem vê (e os de todas), cadastrados em **Igreja e Agenda › Avisos do painel**, e os avisos e destaques que estão no site. Os membros recebem o mesmo quadro no início do portal.
- **Missão — Doações do mês:** resumo voluntário e coletivo do mês atual (itens já arrecadados e sugestões do que ainda está precisando para as cestas básicas, sem expor nomes de doadores ou beneficiários), visível também no portal do membro.
- **Aniversariantes do mês**, separados por congregação, com o do dia marcado "Hoje" (para quem vê Membros; pastor e secretário veem só as próprias congregações).
- **Atalhos rápidos** e o card **Contribua com o Ministério**, com a chave PIX (botão de copiar) e os dados bancários. O mesmo card aparece no início do portal do membro; o rodapé do site traz também o QR Code.

- **Tema escuro marsala:** o botão no topo do painel e do portal do membro alterna entre o tema claro e o tema escuro marsala suave (com contraste WCAG AA, carregamento sem piscada e preferência salva no navegador). O site público permanece sempre no tema claro.

| Tema claro | Tema escuro marsala |
|---|---|
| ![Início do painel](docs/telas/10-admin-painel.jpg) | ![Início do painel no tema escuro](docs/telas/10c-admin-painel-escuro.jpg) |

#### Programação da semana

Substitui as duas artes feitas à mão (escala de consagração e programação semanal): o que é preenchido uma vez aparece em todos os lugares. Fica em **Igreja e Agenda › Programação da semana**, por congregação.

- **Abrir a semana:** a partir da agenda fixa da tela Cultos, da semana anterior (copia horários e pessoas; o que estava com **Copiar para a próxima semana** desmarcado fica de fora) ou em branco.
- **Rascunho:** o pastor ou o secretário vai preenchendo durante a semana e clica em **Salvar rascunho**. Enquanto for rascunho, só quem monta vê. Se duas pessoas estiverem com a mesma semana aberta, a segunda a salvar é avisada, para uma não apagar o trabalho da outra.
- **Escala de consagração:** um clique cria de segunda a sexta no horário informado (dá para incluir ou tirar dias). Dia sem pessoa aparece como "A definir".
- **Programação:** para cada dia, horário, culto ou atividade, quem dirige, quem prega, responsável, departamento e observação. Dia sem item aparece como "Livre".
- **Pessoas:** digite e escolha na lista (pastores e membros ativos da congregação) para ligar à pessoa, com o título do cargo eclesiástico e foto: "Pr. Moacir", "Diac. Ana", "Aux. Pedro", "Ir. João", "Irª Maria" (membro sem cargo). Quando o primeiro nome repete, saem os dois primeiros nomes ("Irª Ana Paula"). Pregador visitante ou ficha ainda inativa pode ser digitado: sai só o nome. A mesma sugestão de nomes está na escala da EBD, no Quadro de Liderança, no Patrimônio e no Acompanhamento de visitantes.
- **Cada item tem duas caixas:** **Aparecer no site** (entra no calendário do site) e **Copiar para a próxima semana**. Um item novo numa semana que já tem os cultos fixos vem com a primeira marcada e a segunda desmarcada, como um evento só daquela semana.
- **Publicar:** a semana aparece no início do painel e no portal dos membros da congregação, com o dia de hoje em destaque. No domingo já aparece a semana seguinte, junto com o que ainda há hoje. Dá para corrigir depois de publicada ou voltar para rascunho; essas ações ficam na auditoria.
- **Modo leitura:** a semana em letra grande, para ler no culto de domingo.
- **Site público:** a janela "Nossos Cultos" mostra a semana publicada em curso, só com dia, hora e nome do culto (e quem prega, se já estiver em Pastores). Sem semana publicada, continua a agenda fixa. A escala de consagração e os demais nomes só aparecem depois do login, para os membros da congregação.
- **Portaria:** o registro de visitantes sugere os cultos do dia da semana publicada.
- **Calendário:** o que foi marcado **Aparecer no site** entra no calendário, sem as pessoas. O que veio do próprio Calendário ("Importar do Calendário") não aparece duas vezes.
- **Imagens para o WhatsApp:** depois de publicar, os botões **Imagem da programação** e **Imagem da consagração** geram uma imagem pronta (900 × 1600), no lugar das artes feitas à mão. A letra diminui para caber em semanas cheias.
- **Minhas escalas:** no portal, cada pessoa vê o que tem de hoje em diante nas semanas publicadas, com um card no início.
- **Lembrete por e-mail:** na véspera, a partir das 18h, cada pessoa recebe o que tem no dia seguinte. Fica desligado até ser ligado em **Comunicação › Modelos de e-mail** (modelo **Lembrete de escala**) e segue a escolha de receber e-mails do membro.
- **Sugerir rodízio:** na montagem, preenche os dias vazios da consagração com quem está há mais tempo sem escala nos últimos seis meses. Fica de fora quem está inativo ou em disciplina no dia. É só sugestão: quem monta confere e salva.
- **Foto:** segue a resposta do membro sobre uso de imagem. Quem recusou aparece com as iniciais. Para os outros membros, a foto só aparece depois que a pessoa aceitar a versão do termo que explica a escala; os gestores veem, salvo recusa. O CPF não aparece na página.
- **Permissão:** módulo **Programação da semana** no Controle de Acesso (Visualizar = ver as semanas, inclusive rascunhos; Editar = montar; Emitir = publicar). Pastor e secretário começam com as três, nas próprias congregações.

| Montagem da semana | Modo leitura |
|---|---|
| ![Montagem da semana](docs/telas/69-admin-programacao-montagem.jpg) | ![Modo leitura](docs/telas/70-admin-programacao-leitura.jpg) |

<img src="docs/telas/71-programacao-imagem.png" alt="Imagem da programação para o WhatsApp" width="300">

![Minhas escalas no portal do membro](docs/telas/72-membro-escalas.jpg)

#### Avisos do painel

Recados para a congregação: título, texto, para qual congregação (ou todas) e o período em que aparecem. Vão para o início do painel e para o portal dos membros daquela congregação. Desativar tira o aviso do painel sem apagá-lo. Fora do administrador, cada um só cadastra para as próprias congregações; aviso para todas é só do administrador. Permissão **Avisos do painel** no Controle de Acesso (pastor e secretário começam com Visualizar e Editar).

![Avisos do painel](docs/telas/68-admin-avisos-painel.jpg)

### Membros

#### Lista de membros

A lista abre só com os membros ativos e filtra enquanto o nome é digitado; há também filtros por CPF, congregação e situação. Cada pessoa mostra a sua faixa etária da CPAD, calculada pela data de nascimento e pelo estado civil. Pela lista se acessa a ficha, as consagrações, as movimentações, as disciplinas e a carteirinha de cada membro. O encerramento de cadastro é feito por **inativação** com motivo auditado (a exclusão física fica restrita ao administrador para cadastros duplicados), e um cadastro inativo volta pelo menu da linha, em **Ativar cadastro**. Quem não possui permissão de **dados sensíveis** vê CPF e celular mascarados e a ficha em modo resumido.

![Lista de membros](docs/telas/11-admin-membros.jpg)

#### Importar planilha

**Pessoas › Importar planilha** (permissão *Editar* em Membros) cadastra vários membros de uma vez:

1. **Baixar modelo (CSV)** e preencher uma linha por membro no Excel ou no Google Planilhas. Obrigatórias: `cpf`, `nome`, `nascimento`, `estado_civil`, `congregacao` (nome ou número), `celular` e `email`. Opcionais: `sexo`, `endereco`, `cidade`, `uf`, `cep`, `pai`, `mae`, `ficha`.
2. **Conferir planilha:** o sistema mostra cada linha como *Pronto* ou *Erro*, com o que corrigir (CPF inválido ou já cadastrado, data impossível, congregação de fora etc.). Nada é gravado nessa etapa.
3. **Cadastrar:** entram só as linhas sem erro, pelo mesmo cadastro da tela (histórico de congregação e e-mail de boas-vindas; o acesso ao portal é liberado sob demanda em **Usuários** ou pela ficha). Membro já cadastrado não é alterado.

Aceita `;` ou `,` como separador e arquivos salvos pelo Excel (Windows-1252) ou em UTF-8. Até 2.000 membros por arquivo.

![Importar planilha](docs/telas/62-admin-importar-planilha.jpg)

**Nomes padronizados:** nome do membro, da filiação, dos pais nas apresentações e dos visitantes são gravados com a inicial maiúscula e as partículas minúsculas ("MARIA DAS DORES" vira "Maria das Dores"), digitados na tela ou vindos da planilha.

#### Ficha do membro

Dados pessoais, foto, congregação, estado civil, filiação, contato e endereço. Celular e e-mail são obrigatórios.

![Ficha do membro](docs/telas/12-admin-membro-ficha.jpg)

#### Batismo e consagrações

Registro do batismo nas águas e das consagrações do membro (diácono/diaconisa, presbítero, evangelista, missionário(a), pastor). **É daqui que saem os certificados de batismo, separação, consagração e ordenação.** Cada certificado é numerado (`BT-2026-000012` para batismo, `CS-...` para consagração), usa a arte do seu tipo e traz a data, a congregação e quem apresentou/oficiou (ao digitar, a lista sugere os pastores e demais com cargo, com título e nome completo: "Pr. Moacir de Sousa"). As vias e o cancelamento funcionam como nas apresentações. A função do membro (usada nas cartas e nas carteirinhas) é a consagração mais recente, ignorando o batismo.

![Batismo e consagrações](docs/telas/13-admin-consagracoes.jpg)

![Certificado de batismo](docs/telas/23c-certificado-batismo.jpg)

#### Movimentações

Histórico de admissão, saída e retorno do membro.

![Movimentações](docs/telas/14-admin-movimentacoes.jpg)

#### Visitantes

Registro simples de quem visita a igreja, para apresentar no culto e, mais adiante, ligar e marcar visita.

- **Porteiro:** é um membro com a permissão de **Portaria**. O menu dele ganha a página **Registrar visitante**, feita para o celular.
  - Campos obrigatórios: nome completo e celular com DDD.
  - Campos opcionais: primeira vez na igreja, quem convidou e bairro.
  - **Aceita receber contato:** sem esse "sim", a igreja não liga nem marca visita (LGPD).
  - O culto vem da agenda da congregação (**Igreja e Agenda › Cultos**). O sistema sugere o culto do horário e o porteiro pode trocar.
  - Abaixo, os nomes registrados hoje na congregação, sem telefone, com os botões para corrigir a digitação ou remover um lançamento errado. A Portaria não abre as telas do painel.
- **Mesma pessoa:** o mesmo celular na mesma congregação é a mesma pessoa; quem volta aparece como "2ª visita", "3ª visita" e assim por diante. O mesmo celular não é registrado duas vezes no mesmo dia.
- **Visitantes de hoje (pastor):** menu **Pessoas › Visitantes de hoje**. Só os nomes, em letra grande, separados por culto, com "primeira vez", o número da visita e quem convidou. A página se atualiza sozinha a cada 30 segundos, e um toque no nome marca como apresentado.
- **Acompanhamento (pastor e secretaria):** menu **Pessoas › Acompanhamento de visitantes**.
  - A lista abre nos **pendentes**: quem autorizou contato e ainda não foi visitado. Mostra o celular, os botões **Ligar** e **WhatsApp**, o número de visitas e a última visita.
  - Filtros por nome, congregação, situação e período da última visita.
  - Quem não autorizou contato aparece sem o celular, e não dá para marcar contato nem visita.
  - **Acompanhar** abre a situação (A contatar, Contatado, Visita marcada, Visitado, Não quer contato, Tornou-se membro), o responsável, o dia e a hora da visita marcada e uma anotação. Cada mudança fica no histórico do visitante, com quem fez e quando, junto com as visitas dele.
  - "Não quer contato" retira a autorização; ela volta se o visitante disser "sim" de novo na recepção.
  - **Cadastrar como membro** abre a ficha nova com o nome, o celular e a congregação do visitante.
- **Relatório de visitantes:** menu **Documentos e Relatórios › Relatório de visitantes** (também pelo atalho em **Relatórios**).
  - Período (com os atalhos "Últimos 7 dias", "Este mês" e "Mês passado"), congregação e culto.
  - Números: visitas, pessoas, primeira vez, retornos, quantos aceitaram contato e quantos foram visitados ou viraram membros.
  - Totais por culto (dia, culto, visitantes, primeira vez) e cada registro, com hora, quem convidou e quem registrou: serve de registro de quem entrou na igreja.
  - Sai em **PDF** e em **planilha (CSV)**. O celular só aparece de quem autorizou contato.
- **Início do painel:** quem vê visitantes encontra no topo os visitantes dos últimos 7 dias e quantos estão para contatar, com link para cada lista.
- **Observação de segurança:** campo opcional do registro para anotar alguém que chamou a atenção. Só o pastor e o administrador veem, inclusive no relatório e no PDF. Não se pede foto nem documento: nome, celular e horário já ficam registrados, com quem registrou.
- **Permissão:** módulo **Visitantes** no Controle de Acesso (Visualizar = visitantes de hoje e a lista do acompanhamento, com os celulares; Editar = registrar e corrigir, pelo menu **Registrar visitante**, e registrar o acompanhamento; Emitir = relatório de visitantes). Pastor e secretário começam com as três. Todos ficam na própria congregação, salvo com "Ver todas as congregações".
- **LGPD:** quem passa 2 anos sem voltar tem o nome, o celular, o bairro e as anotações apagados automaticamente. As visitas continuam contando nos totais.

| Registrar visitante (celular do porteiro) | Visitantes de hoje (pastor) |
|---|---|
| ![Registrar visitante](docs/telas/54-recepcao-visitantes.jpg) | ![Visitantes de hoje](docs/telas/55-admin-visitantes-hoje.jpg) |

| Acompanhamento | Relatório |
|---|---|
| ![Acompanhamento de visitantes](docs/telas/56-admin-visitantes-acompanhamento.jpg) | ![Relatório de visitantes](docs/telas/57-admin-visitantes-relatorio.jpg) |

### Pastores, congregações e agenda

#### Pastores

Cadastro vinculado a um membro, escolhido por nome ou CPF: nome, WhatsApp e congregação vêm do cadastro do membro, e só a foto do site é própria. O pastor pode ter **mais de uma congregação**. A opção **Pastor do Ministério** vale para todas as congregações e coloca o pastor no bloco da página inicial (ex.: "Ministério e Sede"). Cada pastor tem ainda cargo, biografia curta e completa, redes sociais e ordem de exibição no site.

| Lista | Edição |
|---|---|
| ![Pastores](docs/telas/15-admin-pastores.jpg) | ![Edição de pastor](docs/telas/16-admin-pastor-edicao.jpg) |

#### Congregações e eventos

Congregações com endereço, coordenadas para o mapa, **cor no calendário**, dados de **PIX** e **Wi-Fi** (com geração de **Placa PIX** EMV e **Placa Wi-Fi** em A4 com QR Code para impressão no templo). **Imprimir placas** gera as placas de várias congregações num PDF só, uma por folha; a congregação sem rede cadastrada fica sem a de Wi-Fi. Eventos com banner, tipo e congregação, e opção de destaque no site. O banner aceita JPG, PNG ou WebP de até 15 MB; um arquivo maior é recusado com aviso já na escolha.

| Congregações | Eventos |
|---|---|
| ![Congregações](docs/telas/17-admin-congregacoes.jpg) | ![Eventos](docs/telas/18-admin-eventos.jpg) |

![Imprimir placas de várias congregações](docs/telas/17b-admin-placas-lote.jpg)

#### Calendário do Ministério

Compromissos de cada congregação e os gerais do Ministério, num calendário mensal com suporte a **séries recorrentes** (semanal, quinzenal, mensal por dia fixo, **mensal por semana do mês** como 1º domingo Santa Ceia, ou anual — até 52 ocorrências, com edição/exclusão só da data clicada ou de toda a série futura). Clicar num dia cadastra; clicar num compromisso altera. Pastor e secretário cadastram só os da própria congregação; os gerais ficam com quem vê todas as congregações. Os eventos do site entram no calendário sozinhos e os compromissos podem ser importados diretamente na **Programação da semana** ou baixados em `.ics`. O mesmo calendário aparece no site, com a legenda de cores (clicar filtra por congregação) e os detalhes ao clicar no compromisso.

| No painel | No site |
|---|---|
| ![Calendário no painel](docs/telas/63-admin-calendario.jpg) | ![Calendário no site](docs/telas/61-site-calendario.jpg) |

#### Cultos

Agenda semanal de cultos de cada congregação.

![Cultos](docs/telas/19-admin-cultos.jpg)

### EBD, Departamentos, Cantina e Missão

#### Escola Bíblica Dominical (EBD)

Gestão completa da EBD em **Igreja e Agenda › Escola Bíblica Dominical**, por congregação:

- **Classes, professores e alunos:** cadastro de classes com as faixas etárias da CPAD que cada uma atende (na matrícula, quem está nessas faixas aparece primeiro e os demais geram só um aviso), vínculo de professores (usuários que passam a fazer a chamada pelo celular sem precisar de perfil administrativo) e matrículas de membros ativos e crianças apresentadas. Visitantes/congregados podem ser incluídos diretamente na hora da chamada.
- **Chamada pelo celular (`/membro/ebd-chamada.xhtml`):** marcação rápida de presença, Bíblias, revistas, visitantes, tema da lição e oferta da classe.
- **Relatório do domingo, alertas e conferência:** consolidado dominical com PDF/CSV, conferência auditada das ofertas e alerta de ausências seguidas para cuidado pastoral.
- **Escala anual de professores:** grade do 1º ao 5º domingo por classe (com PDF oficial) e aviso da próxima escala no portal do professor. Os nomes são sugeridos como nas escalas ("Pr. Bruno", "Diac. Ana"), inclusive no **Gerar rodízio automático** e no "Prof.:" do relatório do domingo.

| Relatório dominical da EBD | Escala anual de professores |
|---|---|
| ![Relatório da EBD](docs/telas/73-admin-ebd.jpg) | ![Escala de professores da EBD](docs/telas/74-admin-ebd-escala.jpg) |

![Chamada da EBD pelo professor](docs/telas/75-membro-ebd-chamada.jpg)

#### Departamentos e Quadro de Liderança

Em **Igreja e Agenda › Departamentos**:

- **Departamentos e integrantes:** cadastro por congregação com nome, sigla e **público** (Infantil, Pré-adolescentes, Adolescentes, Juvenis, Jovens, Adultos, Senhoras, Varões, Casais, Terceira idade ou Todas as idades), liderança com cargos, reuniões/ensaios com lista de presença tátil e exportação em PDF/CSV. O integrante que cuida da cantina é marcado como **operador**, com prazo opcional, sem mudar de cargo.
- **Quadro anual de liderança:** registro das frentes de trabalho da congregação, com auto-preenchimento a partir dos cadastros de Pastores, Departamentos (pelo público) e EBD, e emissão do quadro oficial em PDF e CSV. Os responsáveis saem como nas escalas ("Aux. Pedro / Pr. Bruno"); ao digitar, a lista sugere o nome depois da "/".

| Departamentos e integrantes | Quadro anual de liderança |
|---|---|
| ![Departamentos](docs/telas/76-admin-departamentos.jpg) | ![Quadro de liderança](docs/telas/77-admin-quadro-lideranca.jpg) |

#### Cantina e Caixa

Em **Igreja e Agenda › Cantina e Caixa**:

- **Uma cantina por departamento:** cada departamento tem produtos, vendas e caixa próprios, e a congregação tem a **Cantina da congregação**.
- **Venda pelo celular:** o operador vende no portal (dinheiro, PIX, cartão ou fiado), abre o caixa com o troco e fecha com a contagem, que mostra sobra ou falta. Líder, vice e tesoureiro lançam compras, conferem os caixas e cadastram produtos.
- **Livro-caixa:** entradas (vendas, doações, recebimento de fiado) e saídas (compras de insumos), forma de pagamento, conferência auditada, sempre por outra pessoa, e cancelamento lógico com motivo obrigatório (nunca exclusão física), com prestação de contas em PDF e CSV.
- **Fiado / Caderneta digital vinculada ao membro:** registro de consumo fiado por CPF do membro com recebimento total ou parcial (que entra automaticamente no livro-caixa em regime de caixa) e limite por pessoa. O membro acompanha eventuais pendências e o histórico de pagamentos no portal (`/membro/cantina.xhtml`).
- **Repasse à Tesouraria:** quem cuida da cantina informa o valor entregue, e a Tesouraria aceita ou recusa. Só o aceite, de outra pessoa, lança a saída na cantina e a entrada na Tesouraria.
- **Consolidado:** resultado do período por cantina, por culto ou evento e mês a mês, com o valor repassado, os caixas a conferir e planilha CSV.

| Livro-caixa da Cantina | Consolidado das cantinas |
|---|---|
| ![Cantina e Caixa](docs/telas/78-admin-cantina.jpg) | ![Consolidado das cantinas](docs/telas/78b-admin-cantina-consolidado.jpg) |

![Fiado e histórico no portal do membro](docs/telas/79-membro-cantina.jpg)

#### Missão e Cestas Básicas

Em **Igreja e Agenda › Missão e Cestas**:

- **Compromissos voluntários (Jan–Dez):** cadastro dos itens da cesta básica e acompanhamento mensal de entregas voluntárias, além de doações avulsas e registro das cestas entregues às famílias assistidas, com relatórios oficiais em PDF (paisagem) e CSV.
- **Resumo coletivo na página inicial:** tanto o painel quanto o portal do membro exibem o card voluntário **Missão — Doações do mês**, mostrando o que já foi doado e o que ainda está precisando no mês (somente quantidades agregadas, preservando a privacidade de doadores e beneficiários — LGPD).
- **Portal do membro (`/membro/missao.xhtml`):** cada membro consulta apenas os próprios compromissos e entregas.

| Missão e Cestas no painel | Meus compromissos no Portal do Membro |
|---|---|
| ![Missão e Cestas](docs/telas/81-admin-missao.jpg) | ![Missão no portal do membro](docs/telas/82-membro-missao.jpg) |

#### Tesouraria e Financeiro por Congregação

Em **Igreja e Agenda › Tesouraria / Financeiro**:

- **Livro-caixa mensal por congregação** com separação de saldos entre **Caixa Físico (dinheiro)** e **Conta Bancária / PIX**, transferências internas (depósito em banco e saque sem distorcer receitas/despesas), dupla conferência auditada (quem lançou não confere) e estorno lógico com motivo obrigatório. A aba **Repasses da cantina** recebe os valores entregues pelas cantinas.
- **Fechamento mensal e Consolidado do Ministério:** fechar o mês trava alterações retroativas até reabertura auditada; a visão consolidada reúne todas as congregações do escopo.
- **Prestação de contas (LGPD):** geração de **Balancete Mensal em PDF** (com entradas agregadas por categoria, sem nomes de dizimistas, e 3 linhas de assinatura), **Recibo Individual em PDF** e planilha CSV sem CPF.
- **Meus Dízimos no Portal (`/membro/dizimos.xhtml`):** cada membro visualiza exclusivamente as próprias contribuições vinculadas ao seu CPF e baixa o recibo oficial em PDF. O recurso `financeiro` começa restrito ao administrador (liberação recomendada por usuário individual no Controle de Acesso para tesoureiros).

| Livro-caixa e Tesouraria | Meus Dízimos e recibos no Portal |
|---|---|
| ![Tesouraria e Financeiro](docs/telas/83-admin-financeiro.jpg) | ![Meus Dízimos no portal](docs/telas/84-membro-dizimos.jpg) |

#### Patrimônio e Inventário por Congregação

Em **Igreja e Agenda › Patrimônio**:

- **Cadastro de bens com tombamento automático** (`PAT-CC-NNNN`) ou manual por congregação, categorias de igreja (Som, Instrumentos, Projeção, Informática, Mobiliário, Climatização, Cozinha/Cantina, Imóvel), estado de conservação, valor estimado e responsável.
- **Histórico auditado de movimentações:** empréstimos/retiradas com previsão de retorno, devoluções, envio/retorno de manutenção, transferências entre congregações e baixa lógica com motivo obrigatório.
- **Documentos oficiais:** **Inventário em PDF**, **Termo de Responsabilidade de Empréstimo em PDF** e exportação em CSV.

![Patrimônio e Inventário](docs/telas/85-admin-patrimonio.jpg)

#### Atualizações Cadastrais e Atendimento Pastoral Sigiloso

- **Atualização cadastral e foto pelo membro:** no Portal (`/membro/perfil.xhtml`), o membro propõe alterações de dados e envia nova foto 3×4 (redimensionada automaticamente). A secretaria analisa lado a lado (foto atual × foto proposta) em **Pessoas › Atualizações cadastrais** (`/admin/membros/atualizacoes.xhtml`) para aprovar ou recusar com motivo, sem sobrescrever o cadastro diretamente.
- **Pedidos de Oração e Atendimento Pastoral (`/membro/pastoral.xhtml` e `/admin/pastoral/index.xhtml`):** canal privado onde o membro envia pedidos de oração, aconselhamento ou visita pastoral e acompanha o retorno e agendamento. No painel, o recurso `atendimento_pastoral` começa liberado **apenas para Pastores e Administradores** (sigilo pastoral: mensagens íntimas nunca entram no log geral de auditoria).
- **Alertas no início do painel:** pendências de atualizações cadastrais e pedidos pastorais em aberto aparecem como contadores clicáveis no topo de `/admin/index.xhtml`.

| Fila de atualizações cadastrais (secretaria) | Atendimento Pastoral sigiloso (pastor) |
|---|---|
| ![Atualizações cadastrais](docs/telas/86-admin-atualizacoes-cadastrais.jpg) | ![Atendimento pastoral](docs/telas/87-admin-pastoral.jpg) |

![Oração e Atendimento Pastoral no Portal do Membro](docs/telas/88-membro-pastoral.jpg)

### Conteúdo do site

Tudo o que aparece na página inicial fica em um só lugar, em abas na ordem da página:

- **Topo da página**: título, linha de cima e fotos do fundo. As fotos podem ser enviadas, reordenadas, ocultadas ou removidas; no celular aparece só a primeira.
- **História do Ministério**: texto (parágrafos separados por uma linha em branco) e as fotos de rolagem ao lado dele.
- **Avisos e destaques**: avisos com imagem, link, ordem e período. A lista mostra se cada um está no site, agendado, encerrado ou oculto.
- **Outras seções**: atalhos para os cadastros que alimentam o resto da página (Pastores, Cultos, Eventos e Congregações).

As fotos enviadas são convertidas para JPEG e reduzidas automaticamente, para o site carregar rápido. Cada seção mantém pelo menos uma foto visível. A tela mostra quem fez a última alteração e quando.

| Topo da página | Avisos e destaques |
|---|---|
| ![Conteúdo do site](docs/telas/21-admin-conteudo-site.jpg) | ![Avisos e destaques](docs/telas/20-admin-avisos.jpg) |

### Documentos, carteirinhas e relatórios

#### Carteirinhas

Carteirinhas do Ministério e da Convenção, impressas em PDF e exibidas como carteirinha digital no portal do membro.

- **Layout (2026-10-29):** frente com logos, título, foto, nome em destaque e, em grade, cargo, congregação, ficha, número e emissão; verso com o texto legal, a validade em destaque, os dados pessoais e os registros CGADB e CONFRAMADEGO agrupados, o QR Code com o número e a assinatura. A faixa verde e amarela fica no topo e no canto, sem cruzar os dados. Os modelos `.jrxml` são gerados por `ferramentas/gerar_carteirinhas.py`.

- **Validade de 1 ano a partir da emissão.** Cada carteirinha recebe um número (`MN-2026-000012` no Ministério, `CV-...` na Convenção) e um código aleatório para o QR Code. Reimprimir o PDF mantém o número e o QR da carteirinha válida. Se ela estiver vencida, uma nova é emitida.
- **QR Code de conferência** no verso: o endereço curto `/v/código` abre a página pública `validar.xhtml`, que mostra só a situação, o nome, a função, a congregação, o número e a validade. O CPF não aparece nem no QR nem nessa página, e a página não é indexada por buscadores.
- **Quem pode ter:** membros com congregação ativa. Crianças apresentadas ficam de fora. A carteirinha da **Convenção** é só para quem tem os números de registro da **CGADB** e da **CONFRAMADEGO** no cadastro do membro (campos na ficha).
- **Situação** na lista: *Válida*, *Vencida*, *Suspensa*, *Cancelada*, *Substituída por nova via* ou *Sem vínculo ativo*. Membro em disciplina aparece como suspenso; membro desligado (última movimentação é uma saída) aparece sem vínculo ativo. Isso vale também na conferência pelo QR, que não mostra o motivo.
- **Ações da secretaria:** PDF, *Nova via* (a anterior deixa de valer), *Suspender* e *Cancelar* (com motivo) e *Reativar*. Tudo fica registrado na Auditoria. Os filtros mostram quem ainda não tem carteirinha e quais vencem em 30 dias.
- **Impressão em lote:** **Imprimir em lote** gera folhas A4 com 5 carteirinhas, frente e verso lado a lado, para recortar, dobrar e plastificar. Vale para os marcados ou para a lista filtrada (congregação, cargo, Ministério ou Convenção e "Ainda não impressas pela secretaria"), até 100 por lote. Antes de gerar, o resumo mostra quantas são reimpressão, quantas serão emitidas agora e quem fica de fora, com o motivo.
- A foto só sai na carteirinha se o membro permitir no termo de privacidade (permitido por padrão).
- **Assinatura do secretário:** configurada pelo administrador em **Administração > Assinatura das carteirinhas** (atalho também na tela de carteirinhas). Lá ele envia a **assinatura padrão** (imagem PNG ou JPG, com o nome e o cargo que saem abaixo da linha) e escolhe se ela vale para **todas as carteirinhas** ou se assina **o secretário da congregação do membro** (com a padrão para as congregações sem secretário). No modo por congregação, a congregação com mais de um secretário pode ter o seu escolhido; sem escolha, assina o primeiro. Entram os secretários ativos com assinatura enviada em **Usuários**, e abaixo do nome sai "Secretário(a) - congregação". **Sem nenhuma assinatura**, a carteirinha sai com a linha em branco para assinar à mão e só pela área administrativa (administrador, pastor ou secretário): no portal o membro vê o aviso para pedir o PDF na secretaria, e a carteirinha digital e a Wallet continuam valendo. A configuração vale para as próximas impressões, também das carteirinhas já emitidas.
- **Google Wallet:** com a conta configurada (ver [Google Wallet](#google-wallet)), o membro vê o botão **Adicionar à Google Wallet** na carteirinha válida. O cartão leva nome, função, congregação, número, validade e o mesmo QR Code de conferência, sem CPF e sem foto, e embaixo a faixa verde e amarela com os logos da CGADB e da CONFRAMADEGO e o título da carteirinha impressa (imagens em `resources/images/wallet/`, geradas por `ferramentas/gerar_faixas_wallet.py`; desenho novo pede outro `?v=` em `GoogleWalletService`, porque o Google guarda a imagem em cache). O link de adicionar não altera um cartão que já está salvo no Google: ao adicionar de novo, o sistema atualiza o cartão antes, e o administrador tem na tela de carteirinhas o botão **Atualizar os cartões salvos na Google Wallet**, que leva um desenho novo a todos os cartões já salvos nos celulares. Suspender, reativar, cancelar ou emitir nova via atualiza o cartão já salvo no celular. Se o Google estiver fora do ar, a ação da secretaria vale assim mesmo e a falha fica no log. A tela de carteirinhas mostra se a Google Wallet está ativa.
- **Apple Wallet:** com o certificado configurado (ver [Apple Wallet](#apple-wallet)), o membro baixa o cartão (`.pkpass`) pelo botão **Adicionar à Apple Wallet**. O cartão traz os mesmos dados e o QR Code de conferência, mais a foto se o membro permitir. Suspender, reativar, cancelar ou emitir nova via avisa o iPhone por push, e ele baixa a versão nova sozinho. Suspensa aparece em cinza; cancelada ou substituída fica anulada na Wallet.
- O QR Code aponta para o **endereço do sistema**, definido na instalação (ver [Endereço do sistema](#endereço-do-sistema)).

| Carteirinhas | Assinatura das carteirinhas |
|---|---|
| ![Carteirinhas](docs/telas/22-admin-carteirinhas.jpg) | ![Assinatura das carteirinhas](docs/telas/64-admin-assinatura-carteirinhas.jpg) |

![Resumo antes de imprimir carteirinhas em lote](docs/telas/22b-admin-carteirinhas-lote.jpg)

#### Documentos

**Todo documento é emitido no seu registro de origem**, e não mais a partir de um modelo solto. A origem fica no histórico:

| Documento | Onde é emitido | Número |
|---|---|---|
| Certificado de apresentação | Apresentações | `AP-ano-sequencial` |
| Certificados de batismo, separação, consagração e ordenação | Membros › Batismo e consagrações | `BT-...` / `CS-...` |
| Cartas de mudança e de recomendação | Cartas | `CM-...` / `CR-...` |

Toda emissão segue o mesmo fluxo:

- **Vias:** cada emissão é uma via numerada, com o PDF guardado, hash, quem emitiu, IP e data.
- **Nova emissão:** emitir de novo gera a 2ª via, com histórico.
- **Cancelamento:** registro com documento emitido não é excluído, é cancelado com motivo.
- **Auditoria:** alterações depois da emissão ficam registradas.

O menu **Documentos** é a **pesquisa** de tudo que foi emitido: por membro, CPF, nº do documento, tipo e período. Por ele também se visualiza e reimprime cada documento (a reimpressão é o mesmo PDF e fica registrada).

![Documentos](docs/telas/23-admin-documentos.jpg)

#### Certificados em lote

O botão **Certificados em lote**, em Documentos, lista os batismos e consagrações de todos os membros, com filtros de período, tipo, congregação e situação, e gera um PDF só, com até 50 por vez. Em **Apresentações**, o mesmo botão vale para os certificados das crianças. O resumo mostra, antes de gerar, quantos são 1ª via, quantos são reimpressão, quem sai sem assinatura digitalizada e quem fica de fora. O lote nunca cria outra via de quem já tem certificado.

| Certificados em lote | Resumo antes de gerar |
|---|---|
| ![Certificados em lote](docs/telas/23e-admin-certificados-lote.jpg) | ![Resumo do lote](docs/telas/23f-admin-certificados-resumo.jpg) |

#### Cartas de mudança e recomendação

Cada carta é registrada com destino, cidade, data e, na recomendação, validade (30 dias por padrão), numa tela própria no estilo do ofício (**Nova carta** ou o lápis da lista).

- **Texto editável:** o texto é montado pelo modelo (com a função do membro) e pode ser corrigido à mão antes de emitir. Enquanto não é mexido, acompanha os dados da carta (tipo, destino, cidade, validade); "Refazer o texto pelo modelo" descarta as mudanças. Linha em branco separa parágrafos e `**texto**` sai em negrito; o nome do membro já sai em negrito.
- **Pré-visualizar:** depois de salvar, "Pré-visualizar PDF" mostra a carta como vai sair, sem assinaturas e sem QR Code (não conta como via). A emissão continua pela lista; mudar o texto de uma carta já emitida vale para a próxima via e fica na auditoria.

- **Disciplina:** como atesta plena comunhão, a carta **não é emitida para membro em disciplina**.
- **Validade:** a recomendação vencida também não é emitida.
- **Acesso:** pela lista de membros, o botão de carta já abre o cadastro com o membro.
- **Layout:** igual ao da carta feita à mão. Na coluna "Pertencente à congregação" saem as congregações com o quadradinho (☒ na da carta), o nome em letras condensadas e o endereço abaixo; o texto sai com serifa, o nome do membro em negrito e, abaixo das linhas, o nome e o cargo de quem assina (também na via para assinar à mão).
- **Congregações na carta:** em **Congregações**, cada uma tem "Nome nas cartas" (ex.: JARDIM DA B. II), "Endereço nas cartas" e "Posição" (vazio = não aparece; a congregação da carta aparece sempre). Os valores iniciais vieram da carta em uso.

| Lista de cartas | Carta com o texto editável |
|---|---|
| ![Cartas](docs/telas/23b-admin-cartas.jpg) | ![Edição da carta](docs/telas/65-admin-carta-edicao.jpg) |

![Carta de recomendação](docs/telas/23d-carta-recomendacao.jpg)

#### Ofícios à convenção

Ofícios para a CONFRAMADEGO (separação ao diaconato e ao presbitério, consagração a evangelista, ordenação a pastor, retirada de processo de ordenação, filiação e desligamento), feitos no sistema em vez do Word, com numeração controlada e o histórico de cada um. Fica em **Documentos e Relatórios > Ofícios**.

**Como funciona:**

1. **Rascunho:** quem tem a permissão escolhe o modelo e o membro. O sistema preenche nome, cargo atual (a última consagração), cargo pretendido (Diácono ou Diaconisa, conforme o sexo) e congregação. Falta só a data da assembleia e, se quiser, ajustar o texto. O que ainda precisa ser completado aparece como `[preencher: ...]` e impede o envio. Também há o **ofício livre**, para outros assuntos, e dá para escrever o nome de um obreiro que não é membro.
2. **Aprovação:** o rascunho vai para os **aprovadores** escolhidos pelo administrador (ex.: o pastor presidente). Eles recebem aviso por e-mail (com o envio de e-mails ligado) e veem a quantidade pendente no menu. O aprovador confere o PDF do rascunho (com a marca "RASCUNHO") e **aprova** ou **devolve** dizendo o que corrigir.
3. **Número:** só a aprovação dá o número, no formato dos ofícios em Word (**07/2026**), em sequência por ano, sem pular nem repetir. Ofício aprovado não é excluído: se não valer mais, é **cancelado** com o motivo e o número continua no livro.
4. **PDF:** com o timbre (CGADB, ADEALGO e CONFRAMADEGO, nome e dados da igreja), o nome e o cargo de quem aprovou (e a assinatura digitalizada, se cadastrada) e um **QR Code** que leva à conferência pública do ofício. O rodapé traz também o código do ofício (ex.: `OFPATXY79C2S`) para digitar em **Conferir documento**, caso o QR não possa ser lido.
5. **Envio e resposta:** registra-se quando e como foi enviado à convenção e a resposta (deferido ou indeferido). No deferido, a tela lembra de registrar a consagração na ficha do membro.

**Quem faz o quê:** permissão **Ofícios** no Controle de Acesso (Visualizar = lista e PDF; Editar = criar e enviar para aprovação; Emitir = registrar envio, resposta e cancelar). Quem aprova é escolhido em **Ofícios > Configuração**, e o aprovador acessa os ofícios mesmo sem a permissão do perfil. Pastor e secretário veem os ofícios da própria congregação; aprovadores e o administrador veem todos.

**Configuração (administrador):** os textos dos modelos (com as variáveis `{{nome}}`, `{{cargo_atual}}`, `{{cargo_pretendido}}`, `{{data_assembleia}}`, `{{congregacao}}` e `{{igreja}}`), os aprovadores, o timbre, o destinatário padrão e a **numeração**. Para continuar a sequência feita no Word, informe o número do próximo ofício do ano (ex.: 7, se o último foi o 06/2026).

| Livro de ofícios | Novo ofício |
|---|---|
| ![Livro de ofícios](docs/telas/43-oficios-livro.jpg) | ![Novo ofício](docs/telas/44-oficio-novo.jpg) |

| Aprovação | Configuração |
|---|---|
| ![Aprovação do ofício](docs/telas/45-oficio-aprovacao.jpg) | ![Configuração dos ofícios](docs/telas/47-oficios-configuracao.jpg) |

![Ofício aprovado em PDF](docs/telas/46-oficio-pdf.jpg)

#### Ofícios institucionais (ADEALGO)

Além dos ofícios à convenção (`CONFRAMADEGO`), o sistema conta com livro e modelos prontos exclusivos para documentos institucionais do próprio Ministério (**Documentos e Relatórios › Ofícios ADEALGO**, com permissão própria `oficios_adealgo`): ata/normativas de reunião de líderes e obreiros, convocação, escala de zeladoria/limpeza e comunicado de quadro de liderança, mantendo aprovação, numeração anual e conferência por QR Code.

![Livro de ofícios ADEALGO](docs/telas/80-admin-oficios-adealgo.jpg)

#### Apresentação de crianças

A apresentação é o registro oficial, e **é o único lugar onde o certificado de apresentação é emitido**. Fica no menu **Documentos e Relatórios › Apresentações** e segue o fluxo da carta e do ofício: registrar ou editar abre uma tela própria de elaboração, e a emissão fica na lista.

- **Texto do certificado editável:** sai de um modelo com variáveis (`{{NASCIMENTO}}`, `{{PAI}}`, `{{MAE}}`, `{{DATA}}`, `{{CONGREGACAO}}`, `{{PASTOR}}`, `{{NOME}}`) e pode ser corrigido à mão. Enquanto não é mudado, acompanha os dados; "Refazer o texto pelo modelo" volta ao padrão. O quadro "Como vai sair" mostra o texto com os dados e avisa quando ele fica longo para a arte. Depois de salvar, **Pré-visualizar PDF** abre o certificado sem assinaturas e sem QR Code, só para conferir.
- **Cadastro do bebê** na própria tela: nome, CPF (da certidão), data de nascimento e sexo. A criança fica na categoria *Criança*: não conta como membro, não entra nos relatórios de membros nem recebe carteirinha. A filiação é preenchida a partir dos pais.
- **Mãe obrigatória:** vinculada ao cadastro, se for membro, ou pelo nome completo. O pai é opcional.
- **Certificado numerado** (ex.: `AP-2026-000007`), na arte oficial (azul para menino, rosa para menina). Traz filiação, data, congregação, pastor, número da via e data de emissão.
- **Rastreável (mesmo fluxo dos demais documentos):**
  - Cada emissão é uma via registrada; uma nova emissão vira **2ª via**, com histórico.
  - O certificado aparece em **Documentos** e no portal da **criança, do pai e da mãe**.
  - Alterar os dados depois da emissão fica na auditoria.
  - Uma apresentação com certificado emitido não é excluída, só **cancelada**, com motivo.

| Lista de apresentações | Apresentação com o texto do certificado editável |
|---|---|
| ![Apresentações](docs/telas/24-admin-apresentacoes.jpg) | ![Edição da apresentação](docs/telas/67-admin-apresentacao-edicao.jpg) |

![Certificado de apresentação](docs/telas/24b-certificado-apresentacao.jpg)

#### Relatórios

Relatórios em PDF, nas cores do sistema, sempre só com as congregações que o usuário pode ver:

- **Membros**: ativos, inativos ou todos, com filtros de congregação, cargo e faixa etária. Os inativos saem com a data e o motivo.
- **Aniversariantes**: de um mês ou do ano inteiro, com a idade que a pessoa completa.
- **Usuários do sistema**: login, perfil, e-mail, congregações, se está ligado a um membro e se está ativo. Aparece para quem tem acesso a Usuários; senhas nunca aparecem, e o administrador só aparece para outro administrador.

![Relatórios](docs/telas/25-admin-relatorios.jpg)

#### Modelos de documento

Modelos JasperReports com versão, situação e o perfil que pode emitir cada um.

![Modelos de documento](docs/telas/26-admin-modelos-documento.jpg)

#### Tipos de consagração

![Tipos de consagração](docs/telas/27-admin-tipos-consagracao.jpg)

### Administração e auditoria

#### Usuários

Usuários do sistema com perfil (Administrador, Pastor, Secretário ou Membro), e-mail, congregação e situação.

- **Hierarquia:** só o administrador vê, edita, exclui ou manda link de senha para outro administrador, e só ele dá esse perfil. Os demais só dão perfis até o próprio (o secretário cria secretário e membro; o pastor, até pastor), só veem e editam usuários das próprias congregações e não mudam o próprio perfil nem as próprias congregações. Tentativa negada fica na Auditoria geral. "Novo usuário" começa como Membro.

- **E-mail:** usado em "Esqueci minha senha" e nos avisos da conta. Não pode se repetir entre usuários.
- **Acesso seguro sem senha definida pela secretaria:** a secretaria não digita senha para outro usuário. Com o envio de e-mails ligado, o sistema envia um link (válido por 48 horas) para o usuário definir a própria senha; para quem não tem e-mail, gera uma **senha provisória** exibida uma única vez, com troca obrigatória no primeiro acesso. Na edição, "Enviar link de nova senha" reenvia o link.
- **Senha:** mínimo de 8 caracteres, com letras e números (vale também para Minha conta e para os links do e-mail).
- **Vínculo com membro e liberação de acesso:** o CPF do membro é obrigatório para Membro, Pastor e Secretário e opcional para o Administrador. Com o vínculo, o usuário ganha a "Minha área" do portal. Cadastrar ou importar um membro não cria o acesso automaticamente: quem possui permissão de **liberar acesso** cria os usuários em lote em **Usuários › Liberar acesso de membros** ou individualmente pela ficha do membro (com aviso no início do painel quando há membros aguardando acesso).
- **Congregações:** ao escolher Pastor ou Secretário aparecem a **congregação principal** (a dos documentos que ele assina) e **"Também atende"**, para marcar outras congregações. O alcance de leitura (próprias congregações ou todas) é definido por módulo no Controle de acesso; alterações de perfil, congregações ou situação refletem automaticamente nas sessões ativas.

![Usuários](docs/telas/28-admin-usuarios.jpg)

#### Servidor de e-mail

Somente o administrador acessa (**Administração > Servidor de e-mail**). A tela define a conta que envia os e-mails do sistema: conta criada, esqueci minha senha e senha alterada.

- **Gmail:** servidor `smtp.gmail.com`, porta 587, STARTTLS. Use uma **senha de app** (Conta Google > Segurança > Senhas de app, com a verificação em duas etapas ligada), não a senha normal. O limite é de cerca de 500 envios por dia.
- **Hostinger:** servidor `smtp.hostinger.com`, porta 465, SSL. Crie uma caixa no painel da Hostinger (ex.: `nao-responda@adealgo.com.br`) e use o endereço completo e a senha dessa caixa. Os e-mails saem com o domínio da igreja.
- **Senha da conta:** fica **cifrada** no banco com a chave do servidor (`MINISTERIO_CHAVE_SEGREDOS`) e nunca volta para a tela. Para mantê-la ao salvar de novo, deixe o campo em branco.
- **Ordem recomendada:** salvar, enviar o **e-mail de teste**, conferir que chegou e só então marcar **Enviar e-mails**. Se o servidor recusar o usuário ou a senha, a tela explica o motivo.

![Servidor de e-mail](docs/telas/39-admin-servidor-email.jpg)

#### Controle de acesso

Matriz de permissões granulares por perfil e módulo (visualizar, editar e emitir), com definição de **alcance de leitura por módulo** (coluna **Ver em**: próprias congregações ou todas) e permissões dedicadas para **Portaria**, **Liberar acesso** e **Dados sensíveis**. Na aba **Por usuário**, exceções individuais exigem **motivo obrigatório**, aceitam **prazo de validade** (*Vale até*) com expiração automática diária e exibem aviso das exceções afetadas caso o perfil do usuário seja alterado.

- **Grupos:** conjuntos de permissões editáveis, como Tesouraria, Secretaria e Mídia. Cada pessoa pode ter vários. Vale, nesta ordem: bloqueio individual, permissão individual, grupo e perfil.
- **Membros:** mostra o que um Membro pode receber. Quem recebe um módulo, como o Backup, passa a vê-lo no menu depois de ativar a verificação em duas etapas, só com os dados da própria congregação, salvo se o administrador marcar todas. Usuários, dados sensíveis, atendimento pastoral e auditorias nunca entram.
- **Bloqueio por padrão:** tela sem permissão definida fica fechada para todos, menos o administrador.

| Por perfil | Grupos |
|---|---|
| ![Controle de acesso](docs/telas/29-admin-controle-acesso.jpg) | ![Grupos de permissões](docs/telas/29b-admin-grupos.jpg) |

#### Log de emissões e auditorias

Registro de cada documento emitido, das tentativas de login e das alterações críticas, com filtros e paginação direta no banco. Todas aceitam período **De/Até**, com atalhos (hoje, 7 dias, 30 dias, este mês, todo o período), os mesmos das listas de Cartas, Apresentações, Atendimento pastoral, Atualizações cadastrais, Pedidos (LGPD) e histórico de e-mails. A **Auditoria geral** inclui a aba **Permissões**, com histórico imutável (antes, depois e motivo) de toda alteração na matriz ou nas exceções individuais.

A **Auditoria de autenticação** tem três abas: Acessos, IPs com mais falhas e Controle de IP. Nela aparece a origem de cada IP (Brasil ou exterior) e os IPs com mais falhas. O login e as áreas restritas só aceitam acessos do Brasil; o site continua aberto a qualquer país. Um IP ou faixa pode ser **bloqueado** (ex.: quem tenta vários e-mails) ou **liberado** (ex.: membro viajando) na mesma tela.

| Log de emissões | Autenticação | Auditoria geral |
|---|---|---|
| ![Log de emissões](docs/telas/30-admin-log-emissoes.jpg) | ![Log de autenticação](docs/telas/31-admin-log-autenticacao.jpg) | ![Auditoria](docs/telas/32-admin-auditoria.jpg) |

#### Privacidade (LGPD)

Menu **Administração › Privacidade (LGPD)**, com permissão própria (**termo_privacidade**) no Controle de Acesso. No começo só o administrador acessa. Ao liberar para pastor ou secretário:

- **Visualizar:** termo em vigor, versões, aceites e pedidos do titular.
- **Editar:** rascunho do termo, encarregado, aceite em papel e atender pedidos.
- **Emitir:** publicar uma nova versão.

O termo é **versionado**:

1. **Rascunho.** Parte da versão em vigor. Os membros continuam vendo a versão em vigor até a publicação. Uma linha em branco separa os parágrafos e `**texto**` fica em negrito; HTML digitado aparece como texto.
2. **Pré-visualizar e comparar.** A comparação com a versão em vigor mostra riscado o que sai e em verde o que entra.
3. **Publicar.** É preciso dizer o que mudou. Há duas opções:
   - **Exigir novo aceite:** todos os membros, inclusive quem já está logado, são levados ao termo no próximo acesso e veem o resumo das mudanças;
   - **Ajuste sem novo aceite:** os aceites anteriores continuam valendo.

   Com novo aceite, a opção **Avisar por e-mail** (marcada por padrão) põe na fila um aviso para os membros com acesso ao portal, com o resumo das mudanças e o botão **Ler o termo**. Por ser um aviso do serviço, vai também para quem não recebe comunicados. O texto fica em **Comunicação › Modelos de e-mail** ("Termo de privacidade atualizado").

Uma versão publicada não muda mais. A aba **Versões** guarda todas, com quem publicou, quando e o texto de cada uma. Cada publicação também entra na **Auditoria geral**.

Na aba **Encarregado (DPO)** ficam o nome, o e-mail e o telefone do encarregado pelos dados (pessoa ou setor). Eles aparecem no fim do termo, no portal.

A aba **Aceites** mostra a situação de cada membro (sem crianças e sem desligados):

- **Números:** membros, quantos aceitaram a versão exigida, quantos estão com novo aceite pendente ou sem aceite, quantos não autorizam o uso de imagem e quantos não querem foto na carteirinha.
- **Filtros:** nome, congregação, situação e "não autorizam imagem". O botão de histórico mostra todos os aceites do membro.
- **Planilhas (CSV):** a tabela com os filtros e a **lista para a mídia**, só com quem não autoriza o uso de imagem, por congregação. As planilhas não levam CPF. O link `admin/privacidade.xhtml?aba=imagem` abre a aba já filtrada.
- **Aceite em papel:** para quem assinou o termo impresso na secretaria. Informe o membro, a versão assinada, a data da assinatura e as escolhas (foto, imagem, e-mails), e anexe o termo assinado digitalizado (PDF, JPG ou PNG, até 10 MB; o tipo é conferido pelo conteúdo do arquivo). O aceite fica como **Papel**, com quem registrou e quando, vale no portal como o aceite do próprio membro e entra na **Auditoria geral**. O termo assinado abre pela tabela, pelo histórico e pela ficha do membro.

O histórico de cada membro tem o **comprovante do aceite** em PDF: nome, CPF mascarado, versão aceita, como e quando (portal, com usuário e IP, ou papel, com quem registrou), as escolhas e o **texto integral** da versão aceita. O membro baixa o dele no portal.

A aba **Pedidos** reúne os **pedidos do titular** (LGPD, art. 18):

- **Tipos:** cópia dos dados, correção, exclusão, informação sobre o uso e outro. Correção e "outro" pedem a descrição.
- **Origem:** o membro pede pelo portal, em **Privacidade**, ou a secretaria registra o pedido feito pessoalmente (**Registrar pedido feito na secretaria**).
- **Prazo:** 15 dias. A tabela vem ordenada pelo prazo e mostra "faltam N dias", "vence hoje" ou "vencido há N dias". O filtro mostra os em aberto, os vencidos, os encerrados ou todos. O link `admin/privacidade.xhtml?aba=pedidos` abre a aba.
- **Atender:** situação (aberto, em andamento, atendido, recusado), responsável e a **resposta ao membro**, obrigatória para encerrar. O membro vê a resposta no portal. Para a cópia dos dados, a linha tem o atalho para a **ficha cadastral** em PDF.
- **Início do painel:** quem vê a privacidade vê quantos pedidos estão em aberto e quantos estão vencidos.

Cada pedido e cada atendimento entram na **Auditoria geral**.

Pastor e secretário veem e registram só os membros da própria congregação, salvo com "Ver todas as congregações".

| Aceites | Aceite em papel |
|---|---|
| ![Aceites do termo](docs/telas/52-admin-privacidade-aceites.jpg) | ![Aceite em papel](docs/telas/53-admin-aceite-papel.jpg) |

| Pedidos do titular | Comprovante do aceite |
|---|---|
| ![Pedidos do titular](docs/telas/58-admin-privacidade-pedidos.jpg) | ![Comprovante do aceite](docs/telas/59-comprovante-lgpd.jpg) |

Na **ficha do membro**, um selo mostra se ele aceitou a versão exigida, se o novo aceite está pendente ou se ainda não aceitou, junto com as autorizações de foto, de imagem e de e-mails. O botão **Histórico** lista todos os aceites, com versão, origem, usuário e IP. O selo é **só leitura**: as escolhas são do próprio membro, no portal.

| Termo: rascunho e comparação | Versões | Selo na ficha do membro |
|---|---|---|
| ![Rascunho e comparação](docs/telas/48-admin-privacidade-termo.jpg) | ![Versões do termo](docs/telas/49-admin-privacidade-versoes.jpg) | ![Selo LGPD na ficha](docs/telas/50-admin-membro-lgpd.jpg) |

#### Comunicação por e-mail

Menu **Comunicação**, com permissão própria (**comunicacao**) no Controle de Acesso. No começo só o administrador acessa. Ao liberar para pastor ou secretário:

- **Visualizar:** modelos e histórico.
- **Editar:** textos e parâmetros.
- **Emitir:** lançar envios.

Pastor e secretário só enviam para a própria congregação e veem só os envios que lançaram.

**Modelos de e-mail.** Todo e-mail do sistema tem um texto padrão que pode ser personalizado: assunto, mensagem e texto do botão. A tela mostra a pré-visualização com dados de exemplo e tem os botões "Enviar teste para mim" e "Restaurar padrão". As variáveis entre chaves duplas viram os dados de cada pessoa: `{{nome}}`, `{{primeiro_nome}}`, `{{congregacao}}`, `{{igreja}}` e, no evento, `{{evento_titulo}}`, `{{evento_data}}`, `{{evento_local}}` e `{{evento_descricao}}`. Variável que não existe no modelo é recusada ao salvar.

| Modelo | Quando sai |
|---|---|
| Aniversário | Todo dia, na hora definida, para os aniversariantes. Quem nasceu em 29/02 recebe em 28/02 nos anos não bissextos. |
| Boas-vindas ao membro | Quando um membro é cadastrado com e-mail. |
| Novo evento | Quando um evento é cadastrado (vai para a congregação do evento ou para todos) ou ao divulgar um evento. |
| Comunicado | Texto inicial dos comunicados lançados em Envios. |
| Termo de privacidade atualizado | Ao publicar uma versão do termo que exige novo aceite, com "Avisar por e-mail" marcado. Vai para os membros com acesso ao portal. |
| Conta criada, Esqueci minha senha, Senha alterada | E-mails da conta, sempre enviados. |

Os três primeiros têm uma chave **liga/desliga** e começam **desligados**.

| Modelos de e-mail | Edição com pré-visualização |
|---|---|
| ![Modelos de e-mail](docs/telas/41-admin-modelos-email.jpg) | ![Edição de modelo](docs/telas/42-admin-modelo-edicao.jpg) |

**Envios de e-mail.** A tela tem três abas: Novo envio, Histórico e Parâmetros.

- **Lançar:** um comunicado ou a divulgação de um evento (a lista de eventos tem o botão "Divulgar por e-mail").
- **Para quem:** todos os membros, membros de uma congregação, usuários do sistema ou só você (teste).
- **Conferir antes:** "Conferir destinatários e prévia" mostra quantas pessoas recebem e como o e-mail chega.
- **Fila:** os e-mails saem em segundo plano, com pausa entre um e outro e limite por dia (o restante segue no dia seguinte). A fila continua depois de reiniciar o servidor.
- **Histórico:** mostra o progresso de cada envio e quem recebeu, com os botões cancelar e "reenviar os que falharam".

![Envios de e-mail](docs/telas/40-admin-envios-email.jpg)

**Parâmetros:** hora do e-mail de aniversário (padrão 08:00), limite por dia (padrão 450, abaixo do limite do Gmail) e pausa entre e-mails (padrão 1,5 s).

**Quem recebe:** membros com e-mail na ficha, que aceitam receber, de congregação ativa e não desligados. Crianças não recebem. O e-mail do membro fica na ficha (secretaria) e em **Meu Perfil** (o próprio membro).

**LGPD:** aniversário, eventos e comunicados levam o link **"não quero mais receber"**, que pede confirmação antes de gravar. O membro também escolhe em **Privacidade**, no portal; essa opção entrou no termo, que por isso pede um novo aceite. Os e-mails da conta não têm descadastro.

#### Minha conta e "Esqueci minha senha"

- **Minha conta:** clicar no nome do usuário, no topo de qualquer tela, abre a página. Lá ele altera nome, e-mail e foto e troca a senha, informando a senha atual. Login, perfil, congregação e vínculo de membro aparecem só para leitura: quem altera é a secretaria.
- **Ver a senha digitada:** o ícone de olho, no campo de senha do login, de Minha conta e da troca de senha, mostra ou esconde o que foi digitado.
- **Esqueci minha senha:** fica na tela de login. O usuário informa o login ou o e-mail e recebe um link válido por 1 hora.
  - A resposta é sempre a mesma, para não revelar quais contas existem.
  - São no máximo 3 pedidos por hora para cada conta.
  - O link vale uma vez, e o banco guarda só o hash do token.
  - Ao trocar a senha, os outros links pendentes deixam de valer e o usuário recebe o aviso "sua senha foi alterada".
  - Sem servidor de e-mail ligado, a tela orienta procurar a secretaria.
- **Verificação em duas etapas:** em Minha conta, "Ativar verificação em duas etapas" mostra um QR Code para o aplicativo autenticador do celular (Google Authenticator, Microsoft Authenticator ou Authy). Depois disso, o login pede a senha e o código de 6 dígitos do aplicativo.
  - Na ativação aparecem 10 **códigos de recuperação**, uma única vez: cada um entra uma vez se a pessoa ficar sem o celular. Em Minha conta dá para gerar códigos novos ou desativar, informando um código.
  - Na tela do código: **Lembrar este dispositivo por 30 dias** (não pede o código nesse computador ou celular) e **Receber um código por e-mail** (vale 10 minutos).
  - Cinco códigos errados seguidos voltam para a senha. Trocar a senha faz todos os aparelhos lembrados pedirem o código de novo.
  - **Obrigatória para administrador, pastor e secretário** a partir da data definida no servidor: até lá o painel mostra um aviso; depois, quem não ativou só volta a usar o painel depois de ativar. Membros podem ativar, sem obrigação, a não ser que recebam um módulo do painel.
  - Quem perdeu o celular e os códigos: o administrador usa **Desativar 2 etapas** no cadastro do usuário (tela Usuários, coluna "2 etapas"), e a pessoa ativa de novo.

| Minha conta | Ativar a verificação em duas etapas |
|---|---|
| ![Minha conta](docs/telas/38-minha-conta.jpg) | ![Verificação em duas etapas](docs/telas/66-minha-conta-dois-fatores.jpg) |

#### No celular

O painel também funciona no celular. O menu lateral vira um menu recolhível.

![Painel no celular](docs/telas/33-admin-celular.jpg)

---

## Portal do membro

O membro entra com o próprio login e usa o mesmo menu lateral do painel.

Administrador, pastor e secretário também podem ser membros. Se o usuário tiver um cadastro de membro vinculado (em **Usuários**), o menu do painel ganha a seção **Minha área** com Meu Perfil, Minha Carteirinha, Meus Documentos e Privacidade, e o início do painel mostra os mesmos atalhos. No portal, um link leva de volta ao **Painel administrativo**. Esses perfis também aceitam o termo de privacidade no primeiro acesso ao portal e emitem, baixam e adicionam à Wallet a própria carteirinha, como qualquer membro. Sem cadastro vinculado, as páginas do portal levam de volta ao painel.

| Início (tema claro) | Início (tema escuro) | Meu Perfil |
|---|---|---|
| ![Início do portal](docs/telas/34-membro-inicio.jpg) | ![Início do portal no tema escuro](docs/telas/34b-membro-inicio-escuro.jpg) | ![Meu perfil](docs/telas/35-membro-perfil.jpg) |

**Privacidade (LGPD)**: no primeiro acesso, o membro lê o termo de privacidade e confirma as autorizações:

- foto na carteirinha;
- uso de imagem em cultos, transmissões e redes sociais.

As duas vêm marcadas por padrão. Enquanto o termo não for aceito, as páginas do portal levam a ele. As escolhas podem ser mudadas depois pelo menu **Privacidade**. Cada aceite fica registrado com data, usuário, IP e versão do termo.

O texto inicial é um **modelo**, a ser padronizado com o jurídico. Ele é editado no painel, em [Privacidade (LGPD)](#privacidade-lgpd). Quando uma nova versão exige novo aceite, o portal mostra ao membro o que mudou desde o último aceite.

![Novo aceite do termo](docs/telas/51-membro-novo-aceite.jpg)

Na mesma página ficam o link **Baixar o comprovante do seu aceite (PDF)** e a seção **Seus direitos sobre os seus dados**. Nela o membro pede uma cópia dos dados, a correção de um dado errado, a exclusão de dados ou informações sobre o uso, e acompanha cada pedido: situação, prazo de resposta (15 dias) e a resposta da igreja. Essa seção não depende do aceite do termo. Para evitar excessos, cada membro tem até 5 pedidos em andamento ao mesmo tempo.

![Seus direitos no portal](docs/telas/60-membro-pedidos.jpg)

**Carteirinha**: a carteirinha digital mostra nome, função, congregação, número, validade, situação e o QR Code de conferência. O membro emite ou renova a própria carteirinha e baixa o PDF. A carteirinha da Convenção só fica disponível para quem tem os registros CGADB e CONFRAMADEGO no cadastro. Os cartões da Google Wallet e da Apple Wallet vêm numa próxima etapa e serão oferecidos só a membros com usuário no portal.

![Carteirinha](docs/telas/36-membro-carteirinha.jpg)

**Meus Documentos** reúne:

- os certificados e documentos emitidos para o membro;
- os certificados de apresentação dos filhos (ou o próprio, quando o membro foi apresentado), na via mais recente emitida pela secretaria;
- o histórico de carteirinhas.

Cada membro só consegue baixar os próprios documentos.

![Meus documentos](docs/telas/37-membro-documentos.jpg)

## Telas no celular

O site, o painel e o portal do membro funcionam no celular (e podem ser instalados como aplicativo, ver [No celular e acesso restrito](#no-celular-e-acesso-restrito)). No painel, o menu lateral abre pelo botão do topo, os filtros ficam recolhidos e as tabelas largas rolam para o lado dentro da própria caixa. Em tela de toque, os botões de ação das tabelas têm 44 × 44 px.

| | | | |
|---|---|---|---|
| **Site** | **Eventos no site** | **Calendário no site** | **Login** |
| ![Site](docs/telas/celular/01-site-inicio.jpg) | ![Eventos no site](docs/telas/celular/06-site-eventos.jpg) | ![Calendário no site](docs/telas/celular/61-site-calendario.jpg) | ![Login](docs/telas/celular/08-login.jpg) |
| **Início do painel** | **Menu do painel** | **Membros** | **Ficha do membro** |
| ![Início do painel](docs/telas/celular/10-admin-painel.jpg) | ![Menu do painel](docs/telas/celular/10b-admin-menu.jpg) | ![Membros](docs/telas/celular/11-admin-membros.jpg) | ![Ficha do membro](docs/telas/celular/12-admin-membro-ficha.jpg) |
| **Batismo e consagrações** | **Portaria: registrar visitante** | **Visitantes de hoje** | **Acompanhamento de visitantes** |
| ![Batismo e consagrações](docs/telas/celular/13-admin-consagracoes.jpg) | ![Portaria: registrar visitante](docs/telas/celular/54-recepcao-visitantes.jpg) | ![Visitantes de hoje](docs/telas/celular/55-admin-visitantes-hoje.jpg) | ![Acompanhamento de visitantes](docs/telas/celular/56-admin-visitantes-acompanhamento.jpg) |
| **Calendário do Ministério** | **Programação da semana** | **EBD (Painel)** | **Chamada da EBD** |
| ![Calendário do Ministério](docs/telas/celular/63-admin-calendario.jpg) | ![Programação da semana](docs/telas/celular/69-admin-programacao-montagem.jpg) | ![EBD no celular](docs/telas/celular/73-admin-ebd.jpg) | ![Chamada da EBD no celular](docs/telas/celular/75-membro-ebd-chamada.jpg) |
| **Departamentos** | **Cantina e Caixa** | **Missão e Cestas** | **Tesouraria / Financeiro** |
| ![Departamentos no celular](docs/telas/celular/76-admin-departamentos.jpg) | ![Cantina no celular](docs/telas/celular/78-admin-cantina.jpg) | ![Missão no celular](docs/telas/celular/81-admin-missao.jpg) | ![Tesouraria no celular](docs/telas/celular/83-admin-financeiro.jpg) |
| **Patrimônio** | **Atendimento Pastoral** | **Portal: Oração e Pastoral** | **Carteirinhas** |
| ![Patrimônio no celular](docs/telas/celular/85-admin-patrimonio.jpg) | ![Pastoral no celular](docs/telas/celular/87-admin-pastoral.jpg) | ![Portal: Oração e Pastoral](docs/telas/celular/88-membro-pastoral.jpg) | ![Carteirinhas](docs/telas/celular/22-admin-carteirinhas.jpg) |
| **Documentos** | **Cartas** | **Ofícios** | **Apresentações** |
| ![Documentos](docs/telas/celular/23-admin-documentos.jpg) | ![Cartas](docs/telas/celular/23b-admin-cartas.jpg) | ![Ofícios](docs/telas/celular/43-oficios-livro.jpg) | ![Apresentações](docs/telas/celular/24-admin-apresentacoes.jpg) |
| **Relatórios** | **Usuários** | **Privacidade (LGPD)** | **Portal: início** |
| ![Relatórios](docs/telas/celular/25-admin-relatorios.jpg) | ![Usuários](docs/telas/celular/28-admin-usuarios.jpg) | ![Privacidade (LGPD)](docs/telas/celular/52-admin-privacidade-aceites.jpg) | ![Portal: início](docs/telas/celular/34-membro-inicio.jpg) |
| **Portal: carteirinha** | **Portal: documentos** | **Portal: pedidos do titular** | **Minha conta** |
| ![Portal: carteirinha](docs/telas/celular/36-membro-carteirinha.jpg) | ![Portal: documentos](docs/telas/celular/37-membro-documentos.jpg) | ![Portal: pedidos do titular](docs/telas/celular/60-membro-pedidos.jpg) | ![Minha conta](docs/telas/celular/38-minha-conta.jpg) |

---

## Perfis e permissões

| Perfil | Acesso |
|---|---|
| **Administrador** | Todo o painel. Somente ele acessa o controle de acesso e os modelos de documento, e só ele pode liberar as auditorias, para consulta, a pastor e secretário. |
| **Pastor** | Painel conforme a matriz de **Controle de Acesso**. |
| **Secretário** | Painel conforme a matriz de **Controle de Acesso**. |
| **Membro** | Portal do membro (incluindo **Meu departamento** para líderes e vice-líderes ativos e chamadas da EBD para professores), além do que receber por grupo ou permissão individual, como a **Portaria** (página **Registrar visitante**, da própria congregação) e a cantina do departamento que opera. |

Qualquer perfil vinculado a um cadastro de membro também tem o portal do membro para os próprios dados (seção **Minha área**).

Regras para pastor e secretário:

- Veem apenas as **próprias congregações** (a principal e as marcadas em "Também atende" no usuário): membros, documentos, carteirinhas, apresentações, pastores, cultos, eventos, relatórios e log de emissões.
- Com a permissão **"Ver todas as congregações"**, **veem** todas, mas **cadastram, alteram, excluem e emitem** só nas próprias. As listas de escolha de congregação nos cadastros mostram só as próprias. Compromissos e eventos gerais do Ministério, e criar ou excluir congregações, ficam com o administrador.
- Registrar visitantes na porta depende da permissão *Editar* em Visitantes, para qualquer perfil.
- Emitem carteirinhas somente para membros da própria congregação, e só se tiverem a permissão de *Emitir*.
- Para que o filtro por congregação funcione, os usuários com esses perfis precisam ter a congregação vinculada no cadastro.

---

## Passo a passo com as telas

O [roteiro do vídeo](docs/roteiro-video/README.md) mostra, em 50 passos, como usar cada função: entrar, cadastrar congregação, membro, consagração, movimentação, pastor, usuário, evento, cultos, calendário, apresentação, carta e ofício, registrar visitante na recepção e usar o portal do membro. Cada passo tem o print no computador e no celular e o texto para a narração. Os prints vêm de uma simulação real do uso do sistema com dados de teste, e os CPFs aparecem cobertos.

## Arquitetura

Uma aplicação Spring Boot (JSF + PrimeFaces) empacotada como WAR e servida pelo Tomcat atrás do Traefik. Os diagramas abaixo são SVG sem dependências externas, em `docs/arquitetura/`.

![Arquitetura](docs/arquitetura/camadas.svg)

Toda requisição passa pelas mesmas portas, nesta ordem. A quinta separa o que se **lê** do que se **altera**:

![Fluxo de permissões](docs/arquitetura/permissoes.svg)

![Casos de uso por perfil](docs/arquitetura/casos-de-uso.svg)

Onde fica cada parte: telas em `src/main/webapp` (um menu lateral único em `WEB-INF/includes/menu-lateral.xhtml`), beans em `view/<domínio>`, regras em `service/`, filtros em `security/`, migrações em `src/main/resources/db/migration` e `src/main/java/db/migration`. As decisões e armadilhas ficam nas notas de `src/docs/memorys ia/`.

---

## Identidade visual

Site, painel, portal, e-mails e carteirinhas digitais usam a cor **Marsala** (Pantone 18-1438, `#955251`).

| Uso | Cor |
|-----|-----|
| Marsala (cor principal, botões e links) | `#955251` |
| Marsala escuro (cabeçalho, menu lateral, rodapé) | `#351c1c` / `#4e2928` |
| Dourado-areia (destaques sobre fundo escuro) | `#d9b77e` |
| Texto | `#2b2322` |
| Fundo das páginas | `#f6f1f0` |
| Sucesso / aviso / erro | `#2e7d4f` / `#b7791f` / `#b42318` |

- A paleta completa fica em variáveis CSS no início de `src/main/webapp/resources/css/adealgo.css`. Use as variáveis em vez de cores soltas no código.
- Os componentes PrimeFaces usam o tema próprio **marsala** (`src/main/webapp/resources/primefaces-marsala/theme.css`). Ele é gerado a partir do tema Saga pelo script `ferramentas/gerar_tema_marsala.py`. Ao atualizar o PrimeFaces, rode o script de novo.
- **Ícones:** somente [PrimeIcons](https://primereact.org/icons/) (`<i class="pi pi-..."></i>` ou `icon="pi pi-..."`).
- **Emojis:** não são usados em nenhuma tela, mensagem ou e-mail do sistema.
- Exceções: as cores oficiais das redes sociais (nos botões flutuantes) e o botão preto da Apple e do Google Wallet.

## Tecnologias

- **Java 25 LTS**, **Spring Boot 4.2** (aplicação empacotada como WAR `ROOT.war` para Tomcat 11)
- **JoinFaces 6.2** com **Jakarta Faces 4.1 (Mojarra)** e **PrimeFaces 16.0.4**
- **Spring Security 7.2**: login, 2FA, perfis e filtro de permissões por URL
- **Spring Data JPA / Hibernate 7.4** com **MySQL 8.4 LTS** (compatível com Percona e MariaDB LTS)
- **Flyway 12.11** para as migrações do banco (`src/main/resources/db/migration` e `src/main/java/db/migration`)
- **JasperReports 7.1.1** para carteirinhas, certificados, cartas e relatórios em PDF
- **ZXing 3.5.4** para o QR Code de conferência das carteirinhas e documentos

---

Desenvolvido por **[4c3rt0](https://4c3rt0.com.br/)**.

