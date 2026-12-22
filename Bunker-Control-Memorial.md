# Bunker Control — memorial de desenvolvimento e retomada
**Atualizado:** 22/12/2026 — pausa solicitada pelo usuário  
**Status:** site público e protótipo local atualizados; implantação Cloudflare ainda não iniciada com sucesso.

## 1. Estado do site público
- Site: https://dellsoares.github.io/bunkerbhz/
- Repositório: `dellsoares/bunkerbhz` (GitHub Pages).
- Site independente em HTML; não usa WordPress.
- A versão visual aprovada deve ser preservada. Inclui identidade visual do Bunker, vídeo de abertura pulável, avaliações em faixa, equipamentos apresentados por ilustrações/imagens, Christopher, Mel e SEO.
- A agenda que está no site ainda é demonstrativa. Não está conectada a uma base compartilhada e não recebe reservas reais.
- O domínio próprio poderá ser conectado posteriormente; nessa ocasião revisar canonical, sitemap, metadados, links e origens permitidas pela API.

## 2. Arquitetura definitiva escolhida
O usuário escolheu **Cloudflare Workers + D1 + Durable Objects**, em vez de criar um terceiro projeto Supabase.

- **GitHub Pages:** hospedagem do site público.
- **Cloudflare Workers:** API central e regras de negócio.
- **Cloudflare D1:** banco SQL central.
- **Durable Objects:** coordenação de atualizações em tempo real e WebSockets.
- **Assets do Worker:** hospedagem do painel administrativo em `/admin/`.
- **Web Push:** notificações para Android e computador, a implementar em etapa própria.

Site e painel usarão a mesma API e o mesmo banco. Não haverá duas agendas. A ocupação por sala/data/hora deverá impedir reservas simultâneas conflitantes. O Durable Object será usado para propagar mudanças em tempo real; a integridade da reserva deve continuar garantida no banco/API, não apenas pelo WebSocket.

## 3. Decisões aprovadas e itens adiados
- Não usar Supabase neste projeto.
- Não integrar Google Agenda.
- Não depender do Ensaio Marcado.
- Editor de mensagens WhatsApp aprovado: Christopher edita modelos e abre o WhatsApp com o texto preenchido para envio manual.
- WhatsApp Business API oficial fica para muito depois. Não estimar nem discutir custos por enquanto.
- Pagamentos ficam para a última etapa. Avaliar com Christopher **InfinitePay** e **Banco Inter** antes de escolher; o usuário acredita que InfinitePay pode ser mais simples de sincronizar.
- Não solicitar nem armazenar credenciais bancárias nesta fase.
- Prioridade atual: infraestrutura, agenda única site/Control, MASTER, bloqueios, cancelamentos, descontos, cupons e sincronização em tempo real.

## 4. Regras operacionais confirmadas
| Regra | Sala 1 | Sala 2 |
|---|---|---|
| Capacidade | 6 pessoas | 6 pessoas |
| Preço de referência | R$ 55/h | R$ 55/h |
| Duração | 2–4 horas | 1–4 horas |
| Antecedência mínima | 2 horas | 2 horas |
| Confirmação | Manual, em até 12h | Imediata |
| Cancelamento sem custo | Até 48h antes | Até 24h antes |
| Não comparecimento | Não informado; não presumir taxa | 50% do valor da reserva, conforme regra fornecida |

Horários informados: segunda, terça, quarta e sexta 09h–24h; quinta 09h–19h; sábado e domingo fechados. Fuso `America/Sao_Paulo`.

### 4.1 Política de cancelamento — regras e lacunas confirmadas
- Sala 1: cancelamento sem custo até 48 horas antes do início.
- Sala 2: cancelamento sem custo até 24 horas antes do início.
- Sala 2: não comparecimento gera cobrança de 50% do valor da reserva, paga diretamente ao estúdio.
- Sala 1: não há regra de cobrança por não comparecimento informada; não presumir taxa.
- Cancelamento depois do prazo gratuito: não foi informado valor ou percentual. O sistema deve sinalizar que o prazo terminou, sem calcular ou lançar cobrança automática, e orientar confirmação direta com o estúdio.
- Reembolso/devolução e remarcação: condições ainda não informadas; não inventar regras.
- O prazo deve ser calculado em relação ao horário de início da reserva, usando o fuso `America/Sao_Paulo`.
- No pré-agendamento, o cliente deve marcar que leu e aceita a política da sala selecionada. Registrar data/hora, versão da política e sala aplicável.

Pedidos pendentes da Sala 1 ocupam o horário enquanto aguardam confirmação. A expiração deve ocorrer em até 12h e nunca depois do início do ensaio. A Sala 2 é confirmada imediatamente. Estado da reserva e estado do pagamento são separados; pagamento não será integrado agora.

## 5. Primeira fundação técnica preparada
Pasta do projeto: `Bunker-Control-Cloudflare/`.

Arquivos principais:
- `wrangler.jsonc`: configuração do Worker, binding D1, Durable Object e assets.
- `package.json`: dependências e comandos Wrangler.
- `migrations/0001_initial.sql`: estrutura inicial do D1.
- `src/index.js`: Worker/API, login MASTER, endpoints públicos e administrativos, WebSocket e expiração de pendências.
- `public/admin/index.html`: painel administrativo inicial.
- `setup-windows.ps1`: instalador PowerShell para Windows.
- `README.md`: documentação técnica.
- `docs/PROXIMO-PASSO.md`: instruções de retomada após implantação.
- `.dev.vars.example`: exemplo sem segredos reais.

### Estrutura D1 preparada
- Salas e horários.
- Reservas e bloqueios.
- Registro do aceite da política por reserva: `policy_accepted_at`, `policy_version` e `policy_room_id` (ou campos equivalentes).
- Registro de cancelamento: `cancelled_at` e indicador se ocorreu dentro do prazo gratuito; não criar valor de multa automática para cancelamento tardio sem regra aprovada.
- Registro de não comparecimento: `no_show_at` e valor de referência da cobrança somente para Sala 2, equivalente a 50% da reserva.
- `occupied_slots`, com chave única por sala/data/hora.
- Cupons e resgates, com validação de limite de uso no banco.
- Histórico de operações.
- Modelos de mensagens WhatsApp.
- Assinaturas Push para etapa futura.
- Estrutura de pagamentos para etapa futura.
- Controle de tentativas de login.

### Endpoints previstos no scaffold
- `GET /api/health`
- `GET /api/public/config`
- `GET /api/availability?date=AAAA-MM-DD&roomId=1&duration=2`
- `POST /api/coupons/validate`
- `POST /api/reservations`
- `POST /api/admin/login`
- `GET /api/admin/me`
- `POST /api/admin/logout`
- `GET /api/admin/entries?date=AAAA-MM-DD`
- `POST /api/admin/entries`
- `POST /api/admin/blocks`
- `PATCH /api/admin/entries/:id`
- `DELETE /api/admin/blocks/:id`
- `GET /api/admin/coupons`
- `POST /api/admin/coupons`
- `PATCH /api/admin/coupons/:id`
- `GET /api/admin/templates`
- `PUT /api/admin/templates`
- `GET /ws`

### Painel inicial previsto
- Login MASTER.
- Agenda diária.
- Reservas pendentes, confirmadas e bloqueios.
- Confirmar, rejeitar e cancelar reservas, exibindo o prazo gratuito de cada sala.
- Registrar não comparecimento; para Sala 2, mostrar 50% do valor da reserva como cobrança direta ao estúdio; para Sala 1, não presumir cobrança.
- Consultar a política de cancelamento e o registro de aceite do cliente.
- Lançamento manual.
- Bloqueio de uma ou das duas salas.
- Criar/ativar/desativar cupons.
- Editor de mensagens WhatsApp com envio manual.

### Validações locais anteriores
Foram relatados testes locais de sintaxe, migração SQL em SQLite, health check, disponibilidade, criação de reserva, colisão de horários (409), login MASTER, cupom e bloqueio. Esses testes foram feitos em ambiente local/mock SQLite; não equivalem a testes reais no Cloudflare D1 ou a um deploy.

## 6. Ocorrência na primeira tentativa de instalação — 22/12/2026
- O usuário extraiu o primeiro pacote e abriu PowerShell na pasta correta do projeto.
- Executou `Set-ExecutionPolicy -Scope Process Bypass`, respondeu `S` e depois executou `./setup-windows.ps1`.
- O PowerShell apresentou erro de parser no instalador original: `setup-windows.ps1:46 caractere:110`, `ParserError / TerminatorExpectedAtEndOfString`.
- O erro ocorreu ao interpretar o arquivo do script, antes de iniciar as etapas de instalação. Portanto, **não há confirmação de login na Cloudflare, criação de banco D1, migração, secrets ou deploy**. Não presumir que qualquer recurso foi criado.
- A causa foi um defeito no script entregue pelo assistente, não um erro de procedimento do usuário.
- Foi preparado um instalador corrigido `setup-windows-corrigido.ps1` e um pacote atualizado `Bunker-Control-Cloudflare-v2.zip`.
- **A versão V2 ainda não foi executada pelo usuário.** O trabalho foi pausado antes de nova tentativa.

## 7. Arquivos de retomada
- Pacote atualizado com instalador corrigido: `Bunker-Control-Cloudflare-v2.zip`.
- Instalador isolado corrigido: `setup-windows-corrigido.ps1`.
- Memorial: `Bunker-Control-Memorial.md`.

Não usar o instalador do primeiro ZIP. Também não seguir o arquivo antigo `Bunker-Control-setup.md`, pois ele descreve a alternativa Supabase, que foi descartada.

## 8. Próxima ação exata ao retomar
1. Baixar/extrair `Bunker-Control-Cloudflare-v2.zip` em uma pasta nova, sem misturar com a extração antiga.
2. Abrir PowerShell diretamente na pasta que contém `setup-windows.ps1`.
3. Executar `Set-ExecutionPolicy -Scope Process Bypass` e responder `S`, se solicitado.
4. Executar `./setup-windows.ps1`.
5. Se o script indicar que Node.js 20+ não está instalado, instalar a versão LTS e abrir novo PowerShell.
6. Seguir o login Cloudflare no navegador.
7. Ao criar o D1, copiar o `database_id` para o prompt do instalador.
8. Definir email e senha MASTER e `SESSION_SECRET` diretamente nos prompts do Wrangler. Nunca enviar esses valores no chat.
9. Aguardar o deploy e guardar a URL pública `*.workers.dev`.
10. Testar `/api/health` e `/admin/`; enviar ao assistente apenas a URL pública.

**Não conectar o site público ainda.** Primeiro validar a implantação, health check, autenticação e painel. Depois integrar o site à API única, preservando o HTML aprovado.

## 9. Etapas agrupadas de desenvolvimento
1. **Fundação Cloudflare:** D1, Worker, Durable Object, autenticação MASTER e deploy.
2. **Site + Control:** conectar site e painel à API única; disponibilidade, reservas e atualização em tempo real.
3. **Operação MASTER:** bloqueios, cancelamentos, reservas manuais, descontos, regras/preços e histórico.
4. **Cupons + WhatsApp manual:** criação/gestão de cupons, validação no servidor e editor de mensagens.
5. **Notificações:** Web Push no Android e PC, permissões, dispositivos e preferências.
6. **Homologação:** testes de ponta a ponta, segurança, backups, falhas de conexão e publicação.
7. **Pagamentos (última etapa):** conversar com Christopher e comparar InfinitePay e Banco Inter; só então decidir a integração.
8. **Futuro distante:** WhatsApp Business API oficial, somente se houver necessidade.

## 10. Regra de atualização
Atualizar este memorial a cada etapa com arquivos, migrações, endpoints, deploy, testes, resultados e próxima ação. Nunca registrar senhas, tokens, certificados ou secrets.


## 11. Atualização do protótipo público — 22/12/2026
O pacote público recebido (`bunkerbhz-atualizacao-completa-corrigida.zip`) foi adaptado sem substituir a identidade visual nem remover os recursos existentes.

### Site público
- Criada a página `politica-de-cancelamento.html`, seguindo a identidade visual das páginas legais existentes.
- Link da política incluído no rodapé, no FAQ e no bloco de condições do pré-agendamento.
- O formulário exige aceite explícito da política aplicável à sala escolhida.
- O pré-agendamento registra localmente `policyAccepted`, `policyAcceptedAt`, `policyVersion`, `policyRoom` e a origem do registro.
- A Política de Privacidade foi atualizada para explicar esse armazenamento local.
- O sitemap foi atualizado com a nova página.

### Protótipo Bunker Control
- O protótipo de demonstração embutido em `index.html` agora exibe as regras das duas salas.
- A tabela sinaliza a data/hora limite para cancelamento sem custo e registra se o cancelamento ocorreu dentro ou fora desse prazo.
- Cancelamentos após o prazo não geram multa automática, pois não há valor ou percentual informado para essa hipótese.
- Incluído o comando para registrar não comparecimento. Na Sala 2, o protótipo calcula 50% do valor de referência da reserva; na Sala 1, não atribui cobrança.
- A tabela identifica se houve aceite da política, se o lançamento foi manual ou se pertence a registros antigos sem aceite registrado.
- A liberação de bloqueios é separada do cancelamento de reservas.
- O protótipo continua sendo local, baseado no armazenamento do navegador. Não é o painel Cloudflare em produção e não sincroniza reservas com o site ou com um banco remoto.

### Próxima implementação no Cloudflare
Ao retomar o desenvolvimento do Worker/D1, migrar as regras para o servidor e armazenar os campos de aceite, cancelamento e não comparecimento no banco. O servidor deverá ser a fonte oficial para calcular prazos e validar ações; a interface não poderá decidir sozinha valores de cobrança. Antes de ativar reservas reais, o Bunker deverá confirmar as regras ainda não definidas: cancelamento após o prazo gratuito, no-show da Sala 1, remarcação e reembolso.
