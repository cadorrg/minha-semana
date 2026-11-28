# Minha Semana — MVP v1.1 (proposta PWA)

Primeira melhoria de instalação para GitHub Pages, sem alterar a lógica das tarefas, metas, hábitos, revisões, Pomodoro ou a chave dos dados locais.

## Arquivos
- `index.html`: mantém a aplicação e adiciona favicon SVG.
- `manifest.webmanifest`: nome, cores, URL inicial e escopo.
- `icon.svg`: ícone vetorial.
- `sw.js`: cache offline inicial e rede-primeiro para atualizações.

**Limitação:** o ícone é apenas SVG nesta proposta; alguns navegadores exigem PNG 192×192 e 512×512 para oferecer a instalação PWA, e o iOS pode precisar de Apple Touch PNG. O app continua acessível pelo navegador mesmo nesses casos.

## Dados
Os registros continuam armazenados no navegador (localStorage), sem sincronização entre dispositivos. Antes de testar, exporte um backup em Configurações. Não limpe os dados do site.

## Publicação
Revise e mescle o pull request para a branch main. O GitHub Pages usará os arquivos da branch configurada. Atualize a página para carregar o service worker.

## Novidades da versão 1.5 — tarefas

- **Repetição opcional**: diária, semanal, mensal ou a cada X dias (por exemplo, 15 dias). Uma tarefa recorrente é armazenada como uma regra; o aplicativo mostra as ocorrências quando você abre a agenda, sem criar dezenas de cópias futuras.
- **Checklist**: adicione um item por linha ao criar ou editar a tarefa. A tarefa só poderá ser marcada como concluída depois que todos os itens forem concluídos. Ao concluir todos os itens, a tarefa será marcada automaticamente.
- **Vencimento separado da data planejada**: o prazo é opcional e deve ser igual ou posterior ao dia planejado. A tela Hoje mostra também até quatro compromissos com prazos atrasados ou nos próximos sete dias.
- **Ocorrências independentes**: concluir ou alterar o checklist de uma ocorrência recorrente não conclui automaticamente as demais. A edição oferece opções para alterar só uma ocorrência ou a série inteira. Uma ocorrência pode ser reagendada individualmente; também é possível excluir apenas uma ocorrência.
- Em repetições mensais iniciadas no dia 29, 30 ou 31, os meses mais curtos usam o último dia do mês (ex.: 31 de janeiro gera 28 de fevereiro em ano não bissexto).

**Importante:** repetição não significa agendamento confirmado: crie recorrências apenas para datas conhecidas, especialmente consultas. Os prazos na tela Hoje são lembretes dentro do aplicativo; não são notificações automáticas no celular.

**Compatibilidade:** dados antigos não são alterados. A chave de armazenamento continua `minha-semana-v1`, e os registros de ocorrências recorrentes ficam no campo `taskOccurrences`, exportado junto com o backup.

## Versão 1.7 — gamificação leve e segurança

- A aba Hoje mostra **Missão principal de hoje** (prioridade existente), **XP e nível**; a aba Evolução exibe a mesma progressão.
- Concluir tarefa dá 10 XP; prioridade concluída dá 30 XP; sessão de foco de pelo menos 5 minutos dá 15 XP, limitadas a 3 sessões por data.
- A pontuação é recalculada a partir de tarefas e sessões registradas, sem recompensar o tempo de tela ou adicionar obrigações; desmarcar conclusão reverte os pontos. Cada 150 XP corresponde a um nível.
- Celebrações discretas ao concluir uma tarefa ou sessão de foco válida.
- **Sem autenticação biométrica nesta versão.** O app é hospedado como site estático no GitHub Pages e armazena dados pessoais **em texto legível no localStorage do navegador**. Uma tela que exige digital mas mantém os dados legíveis nesse local não constitui proteção de verdade. Não tratar esse armazenamento como seguro para informações altamente sensíveis.
- Para proteção real no futuro, estudar autenticação por **WebAuthn/passkeys** validada no servidor, armazenamento autenticado e criptografia dos dados em repouso, gerenciamento de sessões e fluxo seguro de recuperação. O desbloqueio depende do autenticador do dispositivo e pode usar digital, reconhecimento facial ou PIN conforme o sistema.
- Antes de compartilhar o computador/celular, lembre que qualquer pessoa com acesso ao mesmo perfil de navegador pode potencialmente acessar os dados locais. Exportações JSON também são legíveis: guardar backups em local protegido.

## Bloqueio local opcional com verificação do aparelho (v1.8)

Em **Configurações → Ativar verificação do aparelho**, o Minha Semana pode registrar uma credencial local via WebAuthn no dispositivo, exigindo verificação do usuário. Ao reabrir o app, a interface permanece bloqueada até que a verificação seja feita. Também há opção **Bloquear agora** e **Desativar bloqueio**.

**Limitações fundamentais:** esta é uma proteção de conveniência na interface, e **não é um login seguro**, pois não existe servidor conferindo a assinatura WebAuthn nem criptografia dos dados em `localStorage`. Um usuário com acesso às ferramentas do navegador ou ao armazenamento do site pode contornar a tela e ler os dados. Não use como proteção de informações sensíveis.

O método disponível é determinado pelo aparelho: **digital, reconhecimento facial ou PIN**, dependendo do sistema e navegador. Precisa de contexto seguro HTTPS e suporte a WebAuthn. A credencial está vinculada à origem onde foi registrada; acessar por outro domínio/navegador pode exigir nova configuração. Se perder a credencial, talvez seja necessário limpar o registro de bloqueio via ferramentas do navegador — **não limpe todos os dados do site**, pois isso também apagará as tarefas. Faça backup antes de ativar.

A credencial de bloqueio fica em uma chave **separada do backup JSON dos dados**. O bloqueio não é transferido junto com as tarefas.
