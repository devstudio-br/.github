
# Guia de Contribuição

Bem-vindo à Dev Studio!

Este documento estabelece as diretrizes de contribuição,
desenvolvimento, versionamento e qualidade de software
dos projetos da organização.

## 1. Princípios de desenvolvimento

Os projetos da Dev Studio adotam, quando aplicável:

- Clean Code
- SOLID
- Object Calisthenics
- Clean Architecture
- Separation of Concerns
- DRY — Don't Repeat Yourself
- KISS — Keep It Simple
- YAGNI — You Aren't Gonna Need It

O código deve priorizar legibilidade, testabilidade,
segurança, organização e facilidade de manutenção.

## 2. Fluxo de desenvolvimento

Toda alteração relevante deverá estar associada a uma
Issue, seguindo o fluxo:

1. Criar ou selecionar uma Issue.
2. Definir os critérios de aceitação.
3. Criar uma branch de desenvolvimento.
4. Implementar a solução.
5. Desenvolver e executar os testes aplicáveis.
6. Atualizar a documentação.
7. Abrir um Pull Request.
8. Validar as alterações.
9. Integrar a branch.

## 3. Estratégia de branches

Utilizamos uma estratégia inspirada no Git Flow.

| Branch | Finalidade |
| --- | --- |
| main | Versão estável da aplicação |
| develop | Integração das funcionalidades |
| feature/* | Novas funcionalidades |
| fix/* | Correção de erros |
| hotfix/* | Correções urgentes |
| refactor/* | Refatoração de código |
| docs/* | Documentação |
| test/* | Implementação de testes |
| chore/* | Configurações e manutenção |
| release/* | Preparação de versões |

### Nomenclatura

Utilize nomes descritivos, em inglês, com letras
minúsculas e palavras separadas por hífen.

Exemplos:

- feature/12-flight-price-analysis
- fix/25-invalid-date-filter
- docs/30-api-documentation
- refactor/42-price-calculation
- test/51-price-service

## 4. Conventional Commits

Os commits devem seguir o padrão Conventional Commits.

Formato:

    type(scope): description

O escopo é opcional.

| Tipo | Finalidade |
| --- | --- |
| feat | Nova funcionalidade |
| fix | Correção de erro |
| docs | Documentação |
| style | Formatação de código |
| refactor | Refatoração |
| test | Testes |
| chore | Manutenção e configuração |
| build | Build e dependências |
| ci | Integração e entrega contínua |
| perf | Melhoria de desempenho |
| revert | Reversão de alterações |

Exemplos:

    feat(api): implement price analysis
    fix(frontend): validate search filters
    docs: update installation guide
    test(domain): add price calculation tests
    ci: configure automated testing
    chore: configure docker environment

## 5. Qualidade de código

Antes de abrir um Pull Request:

- Verifique as convenções de nomenclatura.
- Evite duplicações desnecessárias.
- Mantenha responsabilidades bem definidas.
- Evite funções e classes excessivamente grandes.
- Utilize tipagem adequada.
- Trate erros e exceções.
- Remova códigos não utilizados.
- Não exponha credenciais ou informações sensíveis.
- Considere as regras do Object Calisthenics
  quando aplicáveis à arquitetura utilizada.

## 6. Testes

As alterações devem possuir testes compatíveis com
seu escopo e impacto.

Os projetos poderão utilizar:

- Testes unitários.
- Testes de integração.
- Testes End-to-End.
- Testes de ambiente.
- Testes de regressão.
- Testes de aceitação.

Todos os testes aplicáveis deverão ser executados
antes da integração das alterações.

## 7. Pull Requests

Todo Pull Request deverá:

- Possuir título descritivo.
- Referenciar a Issue relacionada, quando existente.
- Descrever as alterações realizadas.
- Apresentar evidências dos testes.
- Atender aos critérios de aceitação.
- Respeitar o template da organização.
- Passar pelas verificações automatizadas configuradas.

## 8. Definition of Done

Uma demanda será considerada concluída quando:

- [ ] Os critérios de aceitação forem atendidos.
- [ ] O código estiver implementado e revisado.
- [ ] Os testes aplicáveis estiverem aprovados.
- [ ] A documentação estiver atualizada.
- [ ] O build for executado com sucesso.
- [ ] As verificações de CI estiverem aprovadas, quando aplicáveis.
- [ ] O Pull Request estiver integrado.

## 9. Gestão de projetos

A organização utiliza GitHub Issues, GitHub Projects,
Milestones e Pull Requests para acompanhar:

- Product Backlog.
- Sprint Backlog.
- Prioridades.
- Estimativas.
- Progresso das atividades.
- Entregas e versões.
- Métricas de desenvolvimento.

## 10. Documentação

As alterações relevantes devem ser acompanhadas
da atualização da documentação correspondente.

Os padrões técnicos serão mantidos no Engineering
Handbook da organização.

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
