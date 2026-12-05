# Catálogo Nexo v1: poses para a Biblioteca CIATA (aguardando aprovação)

Registro das 21 poses de `imagens/institucional/Nexo/` usadas nas telas e estados da Biblioteca CIATA (Android, iOS e web). Seguem o [esquema de metadados](esquema-de-metadados-do-nexo.md).

Todas entram como `rascunho`. A mudança para `aprovado` exige revisão humana e a [ficha de aprovação](ficha-de-aprovacao-de-imagem.md), com `data_aprovacao` preenchida. As descrições abaixo foram feitas por inspeção visual das imagens.

Regras de uso nas interfaces: o texto alternativo deve descrever o estado no contexto da tela, ou a imagem deve ser decorativa quando o texto ao lado já informa o estado. A imagem nunca é a única fonte da informação. A marca "ciata" no peito faz parte da identidade do Nexo e não carrega informação da tela.

```yaml
- id: nexo-autenticacao-segura-v1
  arquivo: imagens/institucional/Nexo/nexo-autenticacao-segura-v1.png
  versao_identidade: "1.0"
  estado: autenticacao
  finalidade: entrada segura na conta
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo sorridente segurando uma chave dourada em uma mão e um cadeado na outra.
  uso_recomendado: [login, entrada na conta]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-otp-verificacao-v1
  arquivo: imagens/institucional/Nexo/nexo-otp-verificacao-v1.png
  versao_identidade: "1.0"
  estado: verificacao
  finalidade: código de verificação em duas etapas
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo sorridente com um escudo de verificação marcado e uma chave dourada.
  uso_recomendado: [segundo fator, código OTP]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-sessao-expirada-v1
  arquivo: imagens/institucional/Nexo/nexo-sessao-expirada-v1.png
  versao_identidade: "1.0"
  estado: atencao
  finalidade: avisar que a sessão terminou e é preciso entrar de novo
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo sorridente com um relógio com marca de erro em uma mão e o gesto de atualizar na outra.
  uso_recomendado: [sessão expirada, volta ao login]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-checklist-simples-v1
  arquivo: imagens/institucional/Nexo/nexo-checklist-simples-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: apresentar passos de uma tarefa
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo apontando para uma lista de verificação com itens marcados.
  uso_recomendado: [cadastro em fases, instruções por etapas]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-instrucao-clara-v1
  arquivo: imagens/institucional/Nexo/nexo-instrucao-clara-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: dar uma dica ou instrução curta
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com o dedo levantado e uma lâmpada acesa ao lado, de braços abertos.
  uso_recomendado: [dicas contextuais]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-arquivos-e-compartilhamento-v1
  arquivo: imagens/institucional/Nexo/nexo-arquivos-e-compartilhamento-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: indicar envio de arquivo
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo apontando um documento que sai de sua mão aberta, com uma seta azul.
  uso_recomendado: [envio do laudo no cadastro]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-processamento-v1
  arquivo: imagens/institucional/Nexo/nexo-processamento-v1.png
  versao_identidade: "1.0"
  estado: carregamento
  finalidade: indicar que algo está sendo processado
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo pensativo, com a mão no queixo e um indicador de carregamento ao lado.
  uso_recomendado: [carregando, cadastro em análise]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-acesso-restrito-v1
  arquivo: imagens/institucional/Nexo/nexo-acesso-restrito-v1.png
  versao_identidade: "1.0"
  estado: atencao
  finalidade: explicar que o conteúdo ou a conta ainda não tem acesso
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo sorridente com um cadeado em uma mão e a outra aberta, convidando a continuar.
  uso_recomendado: [conta pendente, acesso restrito]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-biblioteca-v1
  arquivo: imagens/institucional/Nexo/nexo-biblioteca-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: representar a Biblioteca e a leitura
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo lendo um livro azul aberto, com uma lâmpada acesa ao lado.
  uso_recomendado: [início, Estante, listas vazias]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-escolha-orientada-v1
  arquivo: imagens/institucional/Nexo/nexo-escolha-orientada-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: apresentar duas opções ou resultado sem itens
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo de braços abertos, com uma marca de certo em uma mão e uma marca de erro na outra.
  uso_recomendado: [busca sem resultado, escolhas]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-confirmacao-importante-v1
  arquivo: imagens/institucional/Nexo/nexo-confirmacao-importante-v1.png
  versao_identidade: "1.0"
  estado: sucesso
  finalidade: confirmar uma ação concluída
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo sorridente com uma marca de confirmação verde em uma mão e um dedo levantado na outra.
  uso_recomendado: [download concluído, confirmações]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-permissao-negada-v1
  arquivo: imagens/institucional/Nexo/nexo-permissao-negada-v1.png
  versao_identidade: "1.0"
  estado: erro
  finalidade: explicar que a ação não é permitida
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com expressão séria, uma mão aberta de pare e uma placa de proibido na outra.
  uso_recomendado: [limite diário de downloads, ação não permitida]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-educacao-acessivel-v1
  arquivo: imagens/institucional/Nexo/nexo-educacao-acessivel-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: representar leitura e aprendizagem acessível
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com o dedo levantado, segurando um livro aberto com ícones de estudo.
  uso_recomendado: [leitor de livros]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-audio-e-voz-v1
  arquivo: imagens/institucional/Nexo/nexo-audio-e-voz-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: representar áudio e voz
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com a mão junto ao fone de ouvido e ondas sonoras ao lado.
  uso_recomendado: [player de audiolivro]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-sem-conexao-v1
  arquivo: imagens/institucional/Nexo/nexo-sem-conexao-v1.png
  versao_identidade: "1.0"
  estado: erro
  finalidade: avisar que não há conexão com a internet
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo confuso, com a mão na cabeça e um ícone de Wi-Fi com erro na outra mão.
  uso_recomendado: [sem conexão]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-rede-instavel-v1
  arquivo: imagens/institucional/Nexo/nexo-rede-instavel-v1.png
  versao_identidade: "1.0"
  estado: atencao
  finalidade: avisar de conexão fraca ou falha de rede
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo apontando para um ícone de Wi-Fi com marca de erro.
  uso_recomendado: [rede instável, falha ao baixar]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-dados-protegidos-v1
  arquivo: imagens/institucional/Nexo/nexo-dados-protegidos-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: explicar proteção de dados
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com um escudo com cadeado em uma mão e um banco de dados na outra.
  uso_recomendado: [conta, dados pessoais, senha]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-exclusao-segura-v1
  arquivo: imagens/institucional/Nexo/nexo-exclusao-segura-v1.png
  versao_identidade: "1.0"
  estado: atencao
  finalidade: pedir cuidado em uma exclusão
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com uma lixeira azul em uma mão e um sinal de alerta na outra.
  uso_recomendado: [exclusão de conta]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-comunidade-inclusiva-v1
  arquivo: imagens/institucional/Nexo/nexo-comunidade-inclusiva-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: representar a comunidade CIATA
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo de braços abertos cercado por figuras coloridas conectadas.
  uso_recomendado: [tela Sobre]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-manutencao-v1
  arquivo: imagens/institucional/Nexo/nexo-manutencao-v1.png
  versao_identidade: "1.0"
  estado: atencao
  finalidade: avisar de manutenção do serviço
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo segurando uma chave de boca, ao lado de uma engrenagem e uma máquina.
  uso_recomendado: [serviço em manutenção]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

- id: nexo-atualizacao-v1
  arquivo: imagens/institucional/Nexo/nexo-atualizacao-v1.png
  versao_identidade: "1.0"
  estado: orientacao
  finalidade: avisar de atualização disponível
  status: rascunho
  classificacao: informativo
  fundo: transparente
  texto_embutido: nao
  descricao_curta: Nexo com o polegar para cima e o ícone de atualizar na outra mão.
  uso_recomendado: [atualização do app]
  plataformas: [Web, Android, iOS]
  origem: geracao assistida por IA

```
