# Bunker Control — memorial de desenvolvimento e retomada
**Data:** 22/12/2026  
**Situação:** site público publicado e aprovado para apresentação; integração administrativa ainda não iniciada em produção.

## 1. Estado atual
- Site: https://dellsoares.github.io/bunkerbhz/
- Repositório: `dellsoares/bunkerbhz`; GitHub Pages; HTML independente, sem WordPress.
- Site aprovado, com vídeo de abertura pulável, identidade, equipamentos, avaliações, Christopher, Mel, agenda demonstrativa e SEO. Preservar esses recursos nas próximas atualizações.
- O proprietário poderá configurar posteriormente domínio próprio. Ao migrar, atualizar URLs canônicas, sitemap, metadados, links e origens autorizadas.
- A agenda e o painel existentes são demonstrações no navegador. Não constituem reservas reais nem compartilham dados entre dispositivos.
- Foi preparado um SQL inicial `bunker-bhz-supabase-schema.sql`, ainda sem confirmação de execução. Ele é uma base preliminar e deverá ser revisado/ampliado antes de ser aplicado a um projeto novo.
- Criação do projeto Supabase ainda não confirmada. Não há conexão de produção confirmada.

## 2. Escopo aprovado
Fonte única de dados no Supabase (PostgreSQL, Auth, RLS, funções transacionais e Realtime). Site público consulta disponibilidade e cria reservas por uma interface de servidor validada; painel privado em `/admin/` administra a mesma base. Atualização dos horários nos dois sentidos, reconexão automática e prevenção de sobreposição pelo banco. Nunca expor contatos dos clientes a visitantes, nem chaves secretas no GitHub.

**Fora do escopo:** Ensaio Marcado, Google Agenda e qualquer sincronização externa de agenda. Não depender de nenhuma dessas plataformas.

## 3. Regras de negócio confirmadas
| Regra | Sala 1 | Sala 2 |
|---|---|---|
| Capacidade | 6 pessoas | 6 pessoas |
| Preço de referência | R$ 55/h | R$ 55/h |
| Duração | 2–4 horas | 1–4 horas |
| Antecedência | 2 horas | 2 horas |
| Confirmação | Manual, até 12h | Imediata |
| Cancelamento gratuito | Até 48h antes | Até 24h antes |
| Não comparecimento | Não informado; não presumir taxa | 50% |

Horários: segunda, terça, quarta e sexta 09h–24h; quinta 09h–19h. Sábado/domingo sem expediente habilitado até decisão contrária. Fuso: America/Sao_Paulo. O MASTER poderá criar exceções explicitamente registradas.

Pedidos pendentes devem ocupar temporariamente o horário. Como a antecedência mínima é de 2h e a confirmação pode levar até 12h, definir prazo máximo de aprovação que não ultrapasse o início do ensaio; política de margem adicional ainda a validar. Pagamentos, quando integrados, terão estados separados da situação da reserva.

## 4. Etapas agrupadas
Estimativas abaixo são referências de esforço humano de implementação/configuração/testes, não prazo prometido de entrega. Dependem de acesso, contas, validações e correções.

### E1 — Fundação Supabase e segurança | 1–2h | Pendente
- Criar projeto `bunker-bhz`, região próxima, guardar senha.
- Revisar e aplicar esquema definitivo, tabelas de salas, horários, reservas/bloqueios, administradores, cupons, descontos, histórico, preferências de notificação e modelos de mensagens.
- Criar conta MASTER com Supabase Auth e desabilitar cadastro público de administradores; políticas RLS; credenciais públicas vs. secretas.
- Criar operações transacionais para disponibilidade, reserva, cancelamento, desconto, conflito e expiração; manter dados pessoais privados; limitação de abuso.
- **Aceite:** login autorizado funciona, visitante não lê dados privados e banco impede sobreposição.

### E2 — Bunker Control + agenda real do site | 6–10h | Pendente
- Criar painel responsivo `/admin/` com dashboard, agenda por sala/dia/semana, reservas, clientes, configurações e histórico.
- MASTER: bloquear sala ou ambas, por horário/dia/período; liberar, cancelar, confirmar/rejeitar, cadastrar reserva manual, aplicar desconto percentual ou fixo, alterar preço e horários e autorizar exceções. Registrar autor, horário e motivo; manter histórico, não excluir reservas silenciosamente.
- Substituir a lógica demonstrativa por consulta e gravação reais no Supabase. Não usar localStorage como fonte de agenda.
- Atualizar painel via Realtime autenticado; site recebe apenas sinal de mudança/consulta de horários, sem dados pessoais. Revalidar na confirmação e reconexão. Tratar falhas de internet.
- **Aceite:** testar dois dispositivos; reserva site -> painel; bloqueio/lançamento/cancelamento painel -> site; dois pedidos concorrentes para mesmo horário (apenas um pode ocupar); regras de ambas as salas e expiração de pendentes.

### E3 — Cupons + editor de WhatsApp | 3–5h | Pendente
- Cupons criados pelo MASTER: código, percentual/valor fixo, validade, uso máximo, sala opcional, ativação e histórico; campo opcional no site.
- Calcular preço e validar cupom no servidor, atomicamente; preservar preço original, desconto e total em cada reserva. Definir se cupons acumulam com descontos manuais (sugestão: não por padrão).
- Editor de mensagens no Control: modelos para convite ao agendamento, confirmação, lembrete, cancelamento e promoção; prévia; variáveis como nome, sala, data, horário, valor e link do site. Copiar ou abrir WhatsApp com mensagem preenchida, envio manual por Christopher. Sem disparo automático/API nesta etapa.
- **Aceite:** cupom ativo funciona; expirado/limite atingido não funciona; cálculo correto; mensagem pode ser editada e enviada manualmente.

### E4 — Notificações e operação mobile | 3–5h | Pendente
- Alertas em tempo real no painel e histórico de notificações com status lido/não lido.
- Web Push via HTTPS, Service Worker, assinaturas por dispositivo e envio no backend; cadastrar/revogar dispositivos, escolher eventos, testar Android e PC com permissão. Eventos: nova reserva, pedido pendente, cancelamento, alterações relevantes; pagamento apenas quando integrado.
- Notificações não devem divulgar dados pessoais na tela bloqueada; clique abre painel autenticado. Prever falha de entrega/assinatura expirada, sem depender do Push para consistência da agenda.
- **Aceite:** receber alerta no painel e testar notificações nos dispositivos reais, inclusive painel fechado em ambiente compatível. Push depende do sistema, navegador, rede e permissões.

### E5 — Homologação e publicação | 2–4h | Pendente
- Testar mobile/desktop, concorrência, horários, bloqueios, descontos, cupons, regras e permissões; revisar privacidade, backups e recuperação.
- Manter site público/SEO aprovado; retirar indicações de demonstração somente após conexão e homologação. Antes disso, não aceitar reservas reais.
- Publicar painel em `/admin/`, impedir indexação via meta noindex (não substitui autenticação). Orientar Christopher para uso cotidiano e entregar instruções de manutenção.
- **Aceite:** aprovação do proprietário; operação básica possível sem pagamento integrado, com recebimentos registrados manualmente se necessário.

### E6 — Pagamento integrado | 4–8h de referência técnica, após escolha/habilitação | Adiado
- Avaliar InfinitePay e Banco Inter com Christopher. Nenhum provedor foi decidido. Verificar API/checkout, custos, elegibilidade, Pix/cartão, webhook ou consulta de status, sandbox e estornos.
- Implementar somente após a agenda estar estável. Definir se pagamento antecipado é obrigatório, sinal ou pagamento no local; tratar reserva pendente da Sala 1 sem cobrar indevidamente antes de aprovação. Expiração de cobrança, conciliação, cancelamento e estorno; processamento idempotente, validação no servidor e nenhuma credencial privada no HTML.
- **Aceite:** cobrança correta após desconto, confirmação confiável pelo provedor, sem duplicidade, teste de cancelamento/estorno e registro no painel.

### Futuro — WhatsApp Business API oficial | Fora do primeiro ciclo
- Adiado por decisão do usuário. Reavaliar volume e benefício após operação real.
- Em 22/12/2026, referências de tarifa brasileira em vigor desde 01/10/2026 indicam R$ 0,035 por mensagem de utilidade tarifável e R$ 0,3217 por mensagem de marketing tarifável. 100 de utilidade: R$ 3,50; 100 de marketing: R$ 32,17. Mensagens de serviço e utilidade elegíveis em resposta dentro da janela de atendimento podem ser gratuitas. Valores de referência, não orçamento contratado; parceiro pode cobrar adicional e tabela pode mudar.
- Exigir consentimento adequado, modelos aprovados quando aplicável, descadastramento e integração oficial. Não usar automação não oficial.
- Fontes: https://business.whatsapp.com/products/platform-pricing ; https://business.whatsapp.com/policy/preview?lang=pt_BR ; https://vectalk.com.br/blog/en/whatsapp-api-pricing-brazil/

## 5. Ponto exato de retomada
**E1 — criação do projeto Supabase.** O próximo passo do usuário é entrar em https://supabase.com/dashboard e criar o projeto `bunker-bhz`. A partir daí, revisar o SQL inicial para abranger o escopo aprovado antes de executá-lo. Obter posteriormente somente Project URL e chave publishable (ou anon legada, quando aplicável). Não compartilhar senha do banco, `service_role`, `sb_secret_...`, certificados bancários ou tokens privados.

Ao retornar, anexar este memorial e informar: “Retomar Bunker Control na E1. Projeto Supabase criado” (ou indicar qual etapa foi concluída e qual teste passou).

## 6. Decisões abertas (não bloqueiam E1)
- Pagamento: InfinitePay ou Inter, modalidade e política de cobrança/estorno.
- Confirmação manual: margem para liberar pedidos antes do início do ensaio.
- Regra de ausência Sala 1; não divulgar taxa inexistente/não confirmada.
- Acúmulo de cupons/descontos; política de exceções e cancelamentos.
- Preferências de Push e dispositivos, depois de testar com Christopher.
- WhatsApp API oficial: somente muito depois, se necessário.

**Registro para manutenção:** a cada etapa, atualizar este memorial com arquivos entregues, alterações SQL aplicadas, versão, testes executados, resultado, pendências e próxima ação; não registrar segredos.
