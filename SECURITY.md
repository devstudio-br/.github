
# Política de Segurança

## Compromisso com a segurança

A Dev Studio considera a segurança uma parte
fundamental do ciclo de desenvolvimento de software.

Os projetos devem adotar práticas de prevenção,
identificação e correção de vulnerabilidades.

## Versões suportadas

Cada projeto deverá informar individualmente
as versões que recebem atualizações de segurança.

Na ausência de uma política específica, consulte
o mantenedor do respectivo repositório.

## Comunicação de vulnerabilidades

Vulnerabilidades de segurança não devem ser
publicadas em Issues abertas.

Sempre que disponível, utilize a funcionalidade
Private Vulnerability Reporting do GitHub.

Caso essa funcionalidade não esteja disponível,
solicite um canal privado ao mantenedor sem
divulgar detalhes da vulnerabilidade publicamente.

## Informações recomendadas

Ao comunicar uma vulnerabilidade, informe:

- Projeto afetado.
- Versão da aplicação.
- Descrição da vulnerabilidade.
- Impacto identificado.
- Passos para reprodução.
- Evidências relevantes.
- Possíveis recomendações de correção.

Não inclua dados pessoais, credenciais ou
informações de terceiros desnecessárias.

## Boas práticas de segurança

Os projetos da organização devem considerar:

- Validação e sanitização de entradas.
- Autenticação e autorização adequadas.
- Princípio do menor privilégio.
- Proteção de informações sensíveis.
- Armazenamento seguro de senhas.
- Comunicação criptografada em produção.
- Atualização de dependências.
- Tratamento seguro de exceções.
- Monitoramento de vulnerabilidades.
- Revisão de código.

## Gerenciamento de credenciais

É proibido versionar:

- Senhas.
- Tokens de autenticação.
- Chaves privadas.
- Chaves de API.
- Credenciais de banco de dados.
- Arquivos .env com informações sensíveis.

Utilize variáveis de ambiente e mecanismos
seguros de gerenciamento de secrets.

Arquivos .env.example poderão ser versionados
desde que não contenham credenciais reais.

## Segurança no CI/CD

Sempre que aplicável, os pipelines deverão considerar:

- Análise de dependências.
- Análise estática de código.
- Detecção de secrets.
- Verificação de imagens Docker.
- Execução automatizada de testes.

## Divulgação responsável

As vulnerabilidades devem ser comunicadas
de maneira responsável, permitindo sua avaliação
e correção antes da divulgação pública.

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
