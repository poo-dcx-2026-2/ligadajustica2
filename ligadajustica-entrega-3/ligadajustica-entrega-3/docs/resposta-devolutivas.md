# Resposta às devolutivas

As devolutivas do professor estão em [`devolutiva-entrega-1.md`](devolutiva-entrega-1.md) e [`devolutiva-entrega-2.md`](devolutiva-entrega-2.md). Este arquivo diz onde cada ajuste foi feito.

## Devolutiva da Entrega 2

A devolutiva avaliou este repositório **até 17/11/2026**. Nessa versão, empréstimos,
reservas e persistência ainda eram esqueleto (`EmprestimosNaoImplementados`). A
implementação da Entrega 2 existia, mas o pull request foi aberto por engano no
repositório de origem do fork (`poo-dcx-2026-2/ligadajustica`, PR #2, com a revisão do
Guilherme registrada como comentário) e nunca chegou à `main` deste repositório. Ela
entra aqui junto com a Entrega 3. A tabela mostra onde cada ajuste está e qual teste o
comprova. Todos os testes citados rodam em `mvn -B verify`.

| Ajuste sugerido | Situação | Onde está | Evidência (testes) |
|---|---|---|---|
| Implementar os métodos `[E2]` conforme a seção 3 | Feito. Nenhum método das E1 e E2 lança `UnsupportedOperationException`; só `importarItensEmLote` (E3, não cobrado) | `inicial/EmprestimosEmMemoria.java` (emprestar, devolver, listar, atrasados, reservar, listar e cancelar reservas); `AcervoEmMemoria` (busca por categoria, baixa); `UsuariosEmMemoria` (desativar, reativar); `BibliotecaInicial.salvar/carregar` | `Entrega2Test` (17 cenários: prazo, limite de 3, validações, atraso a partir do dia seguinte, ordem dos empréstimos, fila de reservas, cancelamento, desativação, baixa de reservado) |
| `Emprestimo` e `Reserva` como entidades com identidade e comportamento | Feito | `dominio/Emprestimo.java` (id, cálculo do prazo, `devolver` valida a data antes de mudar o estado); `dominio/Reserva.java` (id, situação ATIVA/ATENDIDA/CANCELADA, separar, atender, cancelar) | `emprestarEDevolver`, `errosAoDevolver`, `cicloDeReserva`, `cancelarReserva`, `reservaAtendidaNaoPodeSerCancelada` em `Entrega2Test` |
| Persistir o estado completo em `biblioteca.dados` e preservar a memória se o carregamento falhar | Feito. O diretório vem da propriedade `biblioteca.dados` (padrão `dados/`). A escrita usa arquivo temporário e troca atômica. O carregamento monta um contexto separado e só troca o estado se tudo for válido | `inicial/PersistenciaBiblioteca.java`; `ContextoBiblioteca.substituirPor` | `PersistenciaBibliotecaTest`: ida e volta de catálogo, usuários, empréstimos e fila; arquivo ausente; **arquivo corrompido não altera o estado atual**; falha de escrita; relatórios depois de `carregar()` (novo na E3) |
| Suíte mínima da seção 2.4 (empréstimo, reserva, persistência) | Feito; ampliada na E3 | `src/test/java/...` | 82 testes no total: 53 das E1 e E2, 28 em `RelatoriosTest` e 1 novo em `PersistenciaBibliotecaTest` |
| Documentar decisões e extensão autoral; atualizar o UML | Feito | `docs/decisoes.md` (composição, GRASP, fachada, persistência, reservas, extensão e Streams na E3); README, seção "Nossa extensão"; `docs/modelo.puml` | — |
| Registrar contribuições e revisões dos dois integrantes em PRs | Na Entrega 3, os PRs entram neste repositório, e cada um é revisado pelo outro integrante com *Review changes → Approve* | Aba *Pull requests* deste repositório | A revisão da E2 está em `poo-dcx-2026-2/ligadajustica#2` |

## Devolutiva da Entrega 1

| Ajuste sugerido | Situação |
|---|---|
| Registrar a revisão de colega no PR | Os PRs da Entrega 3 são revisados pela aba *Files changed → Review changes*, com comentário e *Approve*, pelo integrante que não escreveu o código |
| Confirmar que o pipeline roda e fica verde | `.github/workflows/build.yml` está no repositório e roda `mvn -B verify` a cada push e PR; o merge só é feito com o check verde |
| Dividir a implementação entre os integrantes | Na Entrega 3, cada integrante tem PRs próprios (um relatório e seus testes por pessoa) e revisa os do outro |

### Cheiros de código corrigidos na Entrega 3

- **Conversão duplicada para visões:** `AcervoEmMemoria` e `UsuariosEmMemoria` tinham cada
  um seu `paraView`, e os relatórios exigiriam uma terceira cópia. A conversão agora
  fica só em `inicial/Visoes.java`.
- **Nomes totalmente qualificados no meio do código** (`br.ufpb...StatusExemplar.EMPRESTADO`,
  `java.util.Collections.reverse`) foram trocados por imports em `AcervoEmMemoria` e
  `EmprestimosEmMemoria`.

Não corrigido, com motivo: `listarEmprestimosDoUsuario` ainda inverte os grupos de datas
iguais com um laço manual. Mexer nessa ordem é arriscado: ela é verificada pela bateria
da E2 (o empréstimo registrado por último aparece primeiro no empate), e ela não é
cobrada na E3.
