# UnB RU — Sprint 2

## Identificação

| | |
|---|---|
| **Projeto** | UnB RU |
| **Sprint** | Sprint 2 (implementação das 12 funcionalidades especificadas na [Sprint 1](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md)) |
| **Período** | Entrega em 13/11/2026 |
| **Repositório** | [Luisserra99/UnB_RU](https://github.com/Luisserra99/UnB_RU) (fork de trabalho) · [neatzzy/UnB_RU](https://github.com/neatzzy/UnB_RU) (upstream) |
| **Branch de integração** | `sprint-2` |
| **Kanban** | [GitHub Project](https://github.com/users/Luisserra99/projects/1) (lanes: Backlog, Doing, Done, Accepted) |

### Integrantes

| Nome | Matrícula | Papel na Sprint 2 |
|---|---|---|
| Luis Eduardo Curi Serra | 251033574 | Scrum Master |
| Tarsila Marques de Oliveira Alves | 242012029 | Product Owner |
| Daniel Dezan Baby | 232046097 | Desenvolvedor |
| Leonardo Tome Sampaio | 222005448 | Desenvolvedor |
| Weldo Gonçalves da Silva Junior | 222014133 | Desenvolvedor |

Os papéis de Scrum Master e Product Owner mudaram em relação à [Sprint 1](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md), em que Daniel era Scrum Master e Leonardo era Product Owner.

---

## 1. Papéis Scrum

| Papel | Responsável | Atribuições na Sprint 2 |
|---|---|---|
| **Scrum Master** | Luis Eduardo Curi Serra | Montar o GitHub Project com as 4 lanes (Backlog, Doing, Done, Accepted) e revisar as issues de todos: se estão criadas, com responsável e na lane certa. |
| **Product Owner** | Tarsila Marques de Oliveira Alves | Escrever a Home da wiki, aceitar as issues (movê-las para Accepted) e conduzir a entrega: criar a `sprint-2`, abrir o PR e enviar o link do repositório. |

---

## 2. Funcionalidades

As histórias de usuário, as regras de negócio (RN) e os cenários BDD de cada funcionalidade estão na [wiki da Sprint 1](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md). Na Sprint 2, cada integrante implementa as suas funcionalidades de ponta a ponta: migrations e models, controllers e views, cenários BDD com RSpec passando e a própria página na wiki, com seu nome como responsável.

| Funcionalidade | Issue | Cenários BDD | Responsável | Página na wiki | Status |
|---|---|---|---|---|---|
| F01 — Cadastro de estudante | [#1](https://github.com/neatzzy/UnB_RU/issues/1) | [cadastro_usuario.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/cadastro_usuario.feature) | Weldo | [F01](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F01.md) | Implementada |
| F02 — Compra de créditos (PIX/cartão) | [#2](https://github.com/neatzzy/UnB_RU/issues/2) | [recarga_saldo.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/recarga_saldo.feature) | Luis | [F02](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md) | Implementada |
| F03 — Extrato e histórico de refeições | [#3](https://github.com/neatzzy/UnB_RU/issues/3) | [extrato_historico.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/extrato_historico.feature) | Luis | [F03](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md) | Implementada |
| F04 — Login de funcionário | [#4](https://github.com/neatzzy/UnB_RU/issues/4) | [autenticacao_funcionario.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/autenticacao_funcionario.feature) | Weldo | [F04](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F04.md) | Implementada |
| F05 — Configuração do ponto de acesso | [#26](https://github.com/Luisserra99/UnB_RU/issues/26) | [configuracao_ponto_acesso.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/configuracao_ponto_acesso.feature) | Daniel | [F05](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F05.md) | Implementada |
| F06 — Leitura e autorização na catraca | [#27](https://github.com/Luisserra99/UnB_RU/issues/27) | [validacao_entrada.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/validacao_entrada.feature) | Daniel | [F06](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F06.md) | Implementada |
| F07 — Histórico da catraca | [#7](https://github.com/neatzzy/UnB_RU/issues/7) | [historico_local_catraca.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/historico_local_catraca.feature) | Weldo | [F07](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F07.md) | Implementada |
| F08 — Cadastro de restaurante, pisos e catracas | [#8](https://github.com/neatzzy/UnB_RU/issues/8) | [gestao_restaurante_catracas.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/gestao_restaurante_catracas.feature) | Leonardo | [F08](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F08.md) | Implementada |
| F09 — Relatório administrativo/global | [#9](https://github.com/neatzzy/UnB_RU/issues/9) | [relatorio_global_acesso.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/relatorio_global_acesso.feature) | Tarsila | [F09](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F09.md) | Implementada |
| F10 — Consulta de cardápio | [#10](https://github.com/neatzzy/UnB_RU/issues/10) | [cardapio_atual.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/cardapio_atual.feature) | Leonardo | [F10](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F10.md) | Implementada |
| F11 — Extrato do estudante (PDF/CSV) | [#11](https://github.com/neatzzy/UnB_RU/issues/11) | [exportacao_PDF_historico_estudante.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/exportacao_PDF_historico_estudante.feature) | Tarsila | [F11](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F11.md) | Implementada |
| F12 — Relatório do administrador geral | [#12](https://github.com/neatzzy/UnB_RU/issues/12) | [exportacao_pdf_relatorio_operacao.feature](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/features/exportacao_pdf_relatorio_operacao.feature) | Tarsila | [F12](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F12.md) | Implementada |

> O status reflete o que está mergeado na `sprint-2`. Uma issue só vai para Done com os testes verdes. A PO a move para Accepted.

As 12 funcionalidades somam 163 cenários BDD, todos implementados: nenhum está marcado como pendente (`@wip`).

### 2.1 Resumo de cada funcionalidade

A documentação completa de cada uma (regras implementadas, organização do código, rotas, cenários e como testar) está na página indicada.

#### F01 — Cadastro de Estudante

**Responsável:** Weldo Gonçalves da Silva Junior - 222014133

Como estudante, me cadastrar no sistema com minha matrícula para ter acesso à conta do RU. O cadastro cria, numa única transação, o `Usuario` (identificação = matrícula), o `Estudante` e o vínculo com o papel `estudante`. Se qualquer validação falhar, nada é gravado. O modelo segue o diagrama ER da Sprint 1 (`USUARIO`, `PAPEL`, `USUARIO_PAPEL` e `ESTUDANTE`).

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F01.md)

#### F02 — Recarga de Saldo

**Responsável:** Luis Eduardo Curi Serra - 251033574

Como estudante, comprar créditos para Café da Manhã e Almoço/Jantar, pagando com PIX ou Cartão de Crédito, para ter saldo para acessar os restaurantes. O pagamento é simulado: não há gateway real. O modelo segue o diagrama ER da Sprint 1 (`TARIFA_REFEICAO`, `RECARGA`, `ITEM_RECARGA`, `PAGAMENTO` e `MOVIMENTACAO_SALDO`).

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md)

#### F03 — Extrato e Histórico de Refeições

**Responsável:** Luis Eduardo Curi Serra - 251033574

Como estudante, consultar o saldo atual, as últimas recargas, as movimentações do saldo e o histórico de refeições, para ter controle sobre os gastos e as utilizações. A página fica no Portal do Estudante e usa o login criado na [F02](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md).

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md)

#### F04 — Autenticação do Funcionário

**Responsável:** Weldo Gonçalves da Silva Junior - 222014133

Como funcionário do restaurante, fazer login na aplicação de controle para autenticar minha sessão e operar o sistema de forma segura. Só os papéis `funcionario` e `administrador` acessam a aplicação de controle.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F04.md)

#### F05 — Configuração do ponto de acesso

**Responsável:** Daniel Dezan Baby — 232046097 (@Debzzan)

Após autenticar, o operador seleciona um restaurante ativo, carrega suas catracas e confirma uma catraca ativa desse restaurante. A confirmação é validada novamente no servidor. Sem ponto confirmado, as operações de controle permanecem bloqueadas.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F05.md)

#### F06 — Leitura e autorização na catraca

**Responsável:** Daniel Dezan Baby — 232046097 (@Debzzan)

O terminal simula leitura e passagem da catraca. Funcionário/administrador deve estar autenticado, com ponto de acesso confirmado e cadastros ativos. Não há integração com equipamento físico: os comandos são representados por estado persistido e botões de simulação.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F06.md)

#### F07 — Histórico Local da Catraca

**Responsável:** Weldo Gonçalves da Silva Junior - 222014133

Como funcionário, visualizar na aplicação de controle o histórico de todos os acessos registrados apenas na catraca que estou gerenciando, para auditorias e conferências locais de fluxo.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F07.md)

#### F08 — Gestão de Restaurantes e Catracas Físicas

**Responsável:** Leonardo Tome Sampaio - 222005448

Como administrador, cadastrar, editar e remover restaurantes e suas catracas físicas, para que os funcionários possam selecioná-las na aplicação de controle. O modelo segue o diagrama ER da Sprint 1 (`UNIDADE_GESTORA`, `RESTAURANTE`, `PISO` e `CATRACA`).

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F08.md)

#### F09 — Relatório Global de Operação

**Responsável:** Tarsila Marques de Oliveira Alves - 242012029

Como administrador, visualizar o relatório global de operação dos restaurantes do campus, filtrando por data, turno e unidade gestora, para ter uma visão gerencial consolidada de acessos, arrecadação e liquidação. A tela é somente leitura e pode ser exportada em CSV e em PDF oficial.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F09.md)

#### F10 — Cardápio da Refeição Atual

**Responsável:** Leonardo Tome Sampaio - 222005448

Permite ao estudante ver o cardápio da refeição servida no momento, com as opções padrão, ovolactovegetariano e vegetariano estrito. Também permite consultar outra data e refeição. O modelo segue o diagrama ER da Sprint 1 (`TIPO_REFEICAO`, `SERVICO_REFEICAO`, `CARDAPIO`, `OPCAO_CARDAPIO` e `ITEM_CARDAPIO`).

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F10.md)

#### F11 — Exportação do Extrato e Histórico de Refeições (PDF/CSV)

**Responsável:** Tarsila Marques de Oliveira Alves - 242012029

Como estudante, exportar o Extrato e Histórico de Refeições em PDF ou CSV, com os mesmos filtros da tela, para controlar melhor as finanças. A funcionalidade estende a tela de extrato da [F03](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md) com filtros, totais e botões de exportação, e registra cada exportação em `ExportacaoRelatorio`.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F11.md)

#### F12 — Exportação em PDF do Relatório de Operação

**Responsável:** Tarsila Marques de Oliveira Alves - 242012029

Como administrador geral, exportar o Relatório Global de Operação em PDF para auditorias internas dos acessos aos restaurantes. A tela "Acessos registrados" complementa a visão consolidada da [F09](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F09.md): lista cada acesso realizado, com filtros de período, restaurante e catraca, agrupamento opcional e exportação de todos os resultados em PDF.

[Documentação completa](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F12.md)

---

## 3. Divisão da Sprint 2

Cada integrante cria as próprias issues no Kanban e atualiza as lanes (Backlog → Doing → Done). A PO move para Accepted.

| Responsável | Papel | Funcionalidades | Models |
|---|---|---|---|
| Weldo Gonçalves da Silva Junior | Dev: identidade e acesso (base, entregar primeiro) | F01, F04, F07 | `Usuario`, `Papel`, `UsuarioPapel`, `Estudante`, `SessaoAutenticacao`; seeds de papéis e usuários de teste |
| Luis Eduardo Curi Serra | SM: compra de créditos e pagamento | F02, F03 | `TipoRefeicao`, `TarifaRefeicao`, `Recarga`, `ItemRecarga`, `Pagamento`; cria a migration e o model de `MovimentacaoSaldo` (parte de crédito) |
| Daniel Dezan Baby | Dev: operação da catraca | F05, F06 | `ConfiguracaoPontoAcesso`, `RegistroAcesso`, `RateioConsumo`; lógica de débito em cima da `MovimentacaoSaldo` |
| Leonardo Tome Sampaio | Dev: restaurantes e cardápio | F08, F10 | `UnidadeGestora`, `Restaurante`, `Piso`, `Catraca`, `ServicoRefeicao`, `Cardapio`, `OpcaoCardapio`, `ItemCardapio`; import do `cardapio.json` como seed |
| Tarsila Marques de Oliveira Alves | PO: relatórios e entrega | F09, F11, F12 | `ExportacaoRelatorio`, que registra cada exportação em PDF ou CSV com emissor, filtros, totais e o SHA-256 do arquivo |

**Ajuste em relação à divisão inicial:** as atividades de desenvolvimento previstas para Luis (F08, F10, models de restaurante e cardápio e o import do `cardapio.json`) ficaram com Leonardo. Em troca, Luis assumiu as de Leonardo (F02, F03 e os models de compra de créditos). Luis mantém as atividades de Scrum Master, como o Kanban e a revisão das issues.

O model `TipoRefeicao` já foi criado por Leonardo na F10, junto com os models de cardápio. Luis o reutiliza na F02 em vez de recriá-lo.

### 3.1 Dependências e ordem

1. Weldo (`Usuario`/`Estudante`) e Leonardo (`Restaurante`/`Catraca`) sobem os models base nos primeiros dias, porque o resto depende deles. Os dois já estão na `sprint-2`.
2. Luis cria a `MovimentacaoSaldo` antes de Daniel implementar o débito (F06).
3. A F07 (Weldo) usa `Catraca` (F08), `ConfiguracaoPontoAcesso` (F05) e `RegistroAcesso` (F06), já integradas. Ver [F07](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F07.md).
4. O histórico de refeições da F03 mostra o tipo de cada refeição a partir do `RegistroAcesso` gravado pela F06. Ver [F03](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md) e [F02](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md#para-os-outros-integrantes).
5. Os relatórios de Tarsila dependem de todos os anteriores: a F11 lê `MovimentacaoSaldo` (F02) e `RegistroAcesso` (F06); a F09 e a F12 leem `RegistroAcesso`, `RateioConsumo` (F06), `Restaurante` e `Catraca` (F08). A F12 parte da F09, e as três usam o model `ExportacaoRelatorio`.
6. As demais pendências estão na seção "Pendências" de cada página de funcionalidade.

### 3.2 Entregas integradas na `sprint-2`

Cada entrega entrou por um pull request com base na `sprint-2`, revisado por outro integrante. A lista de PRs está em [Pull requests do fork](https://github.com/Luisserra99/UnB_RU/pulls?q=is%3Apr).

| Entrega | Responsável |
|---|---|
| F01 e F04: cadastro de estudante, login de funcionário, models de identidade e visual do Figma ([#16](https://github.com/Luisserra99/UnB_RU/pull/16)) | Weldo |
| F08 e F10: restaurantes, pisos, catracas, cardápio e import do `cardapio.json` ([#17](https://github.com/Luisserra99/UnB_RU/pull/17)) | Leonardo |
| F02 e F03: recarga de saldo, extrato e login do Portal do Estudante | Luis |
| F05 e F06: configuração do ponto de acesso, leitura, autorização e débito na catraca | Daniel |
| F07: histórico local da catraca | Weldo |
| Model `ExportacaoRelatorio`, com validações e seeds | Tarsila |
| F11: filtros, totais e exportação do extrato em PDF e CSV | Tarsila |
| F09: Relatório Global de Operação, com exportação em CSV e PDF | Tarsila |
| F12: acessos detalhados e exportação em PDF para auditoria; alinhamento visual de F09, F11 e F12 ao protótipo | Tarsila |

### 3.3 Correções nos cenários da Sprint 1

Durante a implementação foram encontradas inconsistências nos cenários BDD escritos na Sprint 1. Cada correção está detalhada na página da funcionalidade.

| Funcionalidade | Correção | Motivo |
|---|---|---|
| F09 | Faltava `# language: pt` no início do arquivo | Sem a linha, o Cucumber não lia o arquivo e nenhum cenário do projeto era executado |
| F09 | Valores recalculados com o café da manhã a R$ 2,50. O total global passou de R$ 21.690,00 para R$ 20.390,00 | O contexto dizia R$ 2,50, mas os valores esperados usavam R$ 4,50 para todas as refeições |
| F09 | Linha nova no contexto: o café da manhã e o jantar ocorreram no Restaurante 1 | O contexto dava os acessos por restaurante e por turno, mas não a relação entre os dois |
| F11 | O PDF exibe "Registros auditáveis", sem "assinados digitalmente" | O sistema não tem assinatura digital |
| F11 | Dois cenários novos: exportação em CSV e registro da exportação | A divisão da sprint previa CSV, mas não havia cenário |
| F11 e F12 | O passo "estou na página" virou "abri a página" | O passo original já existia na F08 e abre a tela de restaurantes |

---

## 4. Velocity

Os pontos são os estimados para cada história na [Sprint 1](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md#3-responsáveis-por-funcionalidade-e-velocity). As histórias que estavam sem estimativa foram pontuadas pelo responsável na Sprint 2.

| Funcionalidade | Responsável | Pontos |
|---|---|---|
| F01 | Weldo | 3 |
| F02 | Luis | 8 |
| F03 | Luis | 5 |
| F04 | Weldo | 3 |
| F05 | Daniel | 3 |
| F06 | Daniel | 5 |
| F07 | Weldo | 5 |
| F08 | Leonardo | 5 |
| F09 | Tarsila | 8 |
| F10 | Leonardo | 5 |
| F11 | Tarsila | 5 |
| F12 | Tarsila | 5 |
| | **Total (Velocity da Sprint)** | **60** |

> **Velocity** = soma dos pontos das histórias de usuário concluídas na sprint.

---

## 6. Padrões do Grupo

### 6.1 Padrão de commits

Formato adotado: **Conventional Commits**

```
<tipo>(<escopo opcional>): <descrição curta no imperativo>

<corpo opcional>
```

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação, sem mudança de lógica |
| `test` | Testes |

Exemplo: `feat(cardapio): adiciona listagem do cardápio do dia`
---

## 6. Como rodar

Requisitos: Ruby 3.3.4 e Bundler.

```bash
bundle install
bin/rails db:prepare db:seed
bin/rails server            # http://localhost:3000
bundle exec rspec           # testes RSpec
bundle exec cucumber        # cenários BDD (features/)
```

Para rodar os testes num banco limpo: `RAILS_ENV=test bin/rails db:drop db:create db:schema:load`.

### Usuários de exemplo

Criados por `bin/rails db:seed`:

| Perfil | Entrada | Identificação | Senha |
|---|---|---|---|
| Estudante | `/entrar` (Portal do Estudante: recarga e extrato) | `251033574` | `Estudante@123` |
| Estudante sem saldo | `/entrar` | `222014133` | `Estudante@123` |
| Funcionário | `/controle/login` | `funcionario01` | `senhaCorreta` |
| Administrador | `/controle/login` (inclui "Gestão de Restaurantes" e "Relatório Global") | `admin` | `Admin@1234` |

O estudante `251033574` começa com R$ 22,50 de saldo, e o `222014133` com R$ 0,00. No PIX, use o botão "Simular pagamento" (só em desenvolvimento). No cartão, `4111 1111 1111 1111` é aprovado e `4000 0000 0000 0002` é recusado (qualquer validade futura e CVV de 3 dígitos).

O estudante exporta o extrato em PDF ou CSV na página "Extrato". O administrador abre o "Relatório Global" pelo menu e, dentro dele, os "Acessos Detalhados". O indicador de catracas online conta as catracas com ponto de acesso confirmado por um funcionário logado.

A lista completa de usuários de teste e detalhes da base de identidade estão em [Identidade e Acesso](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-2-Identidade-e-Acesso.md#usuários-de-teste-binrails-dbseed). Cada página de funcionalidade tem a sua seção "Como testar".

---

## 8. Links úteis

**Wiki**

- [Sprint 1 — especificação das funcionalidades](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md)
- [Identidade e Acesso: base comum, usuários de teste e orientações](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-2-Identidade-e-Acesso.md)
- [F01 — Cadastro de Estudante](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F01.md)
- [F02 — Recarga de Saldo](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md)
- [F03 — Extrato e Histórico de Refeições](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md)
- [F04 — Autenticação do Funcionário](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F04.md)
- [F05 — Configuração do Ponto de Acesso](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F05.md)
- [F06 — Leitura e Autorização na Catraca](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F06.md)
- [F07 — Histórico Local da Catraca](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F07.md)
- [F08 — Gestão de Restaurantes e Catracas](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F08.md)
- [F09 — Relatório Global de Operação](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F09.md)
- [F10 — Cardápio da Refeição Atual](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F10.md)
- [F11 — Exportação do Extrato e Histórico de Refeições](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F11.md)
- [F12 — Exportação em PDF do Relatório de Operação](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F12.md)

**Repositório**

- [Kanban da Sprint 2 (GitHub Project)](https://github.com/users/Luisserra99/projects/1)
- [Protótipo no Figma](https://www.figma.com/design/Clozp7Rj1jOBz6l7LoT44t/UnB-RU---Engenharia-de-Software)
- [README](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/README.MD)
- [Issues](https://github.com/neatzzy/UnB_RU/issues)
- [Pull requests do fork](https://github.com/Luisserra99/UnB_RU/pulls)
- [Cenários BDD (features/)](https://github.com/Luisserra99/UnB_RU/tree/sprint-2/features)
- [Relatório da segunda etapa: modelo ER e spike de views Rails](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/docs/sprint-1/relatorio-etapa-2.md) ([PDF](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/docs/sprint-1/relatorio-etapa-2.pdf))

---

## 9. Uso de IA na sprint

- A implementação de F01 e F04 (estrutura do app Rails, models, controllers, views, specs RSpec e steps do Cucumber) e a página [Identidade e Acesso](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-2-Identidade-e-Acesso.md) foram feitas com apoio do **Claude Code (Claude Opus 5.5)**, a partir dos cenários BDD da Sprint 1 e do diagrama ER do grupo. Revisadas pelo responsável.
- A implementação de F08 e F10 e as páginas [F08](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F08.md) e [F10](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F10.md) foram feitas com apoio do **Claude Code (Claude Opus 5.5)**, a partir dos cenários BDD, do `cardapio.json` e do diagrama ER do grupo. Revisadas pelo responsável.
- A implementação de F02 e F03 (models, login do Portal do Estudante, controllers, views, steps e specs), os testes adicionais de QA e as páginas [F01](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F01.md), [F02](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F02.md), [F03](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F03.md), [F04](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F04.md) e [F07](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F07.md) foram feitos com apoio do **Claude Code (Claude Opus 5.5)**, com agentes separados para análise de requisitos, implementação de cada feature, testes e documentação. Revisados pelo responsável.
- A implementação de F09, F11 e F12 (model `ExportacaoRelatorio`, serviços de consulta e de geração de PDF e CSV, controllers, views, steps do Cucumber e specs RSpec) e as páginas [F09](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F09.md), [F11](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F11.md) e [F12](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/F12.md) foram feitas com apoio do **Claude (Claude Fable 5.2)**. Revisadas pela responsável.
- Esta Home da Sprint 2 foi montada com apoio do **Claude Code (Claude Sonnet 5.5)** e atualizada para o fechamento da sprint com apoio do **Claude (Claude Fable 5.2)**, a partir da divisão de tarefas do grupo e das páginas da wiki já existentes. Revisada pela PO.
- O uso de IA na Sprint 1 está registrado na [wiki da Sprint 1](https://github.com/Luisserra99/UnB_RU/blob/sprint-2/wiki/Sprint-1.md#6-uso-de-ia-na-sprint).