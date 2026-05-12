# Automações RPA — Governança de Usuários em Sistemas Corporativos

## Related Projects

🔒 Private Repository: `https://github.com/EveMurta/IBM_RPA_Desligamento_Users/`

## 📌 Visão Geral

Este projeto contém um conjunto de automações RPA responsáveis pela governança de usuários em diferentes sistemas corporativos, cobrindo processos de auditoria, bloqueio e exclusão de contas inativas ou desligadas.

As automações implementam três fluxos principais:

1. **Extração de usuários ativos para auditoria**
2. **Bloqueio automático de usuários desligados em sistema web corporativo**
3. **Exclusão de usuários desligados em sistema desktop legado**

Todos os processos seguem uma arquitetura padronizada com:

- Inicialização controlada (bootstrap)
- Tratamento de erros com retry
- Captura de evidências (logs e screenshots)
- Notificações automáticas em caso de falha

---

## 🎯 Objetivo

- Automatizar a governança de identidade em múltiplos sistemas.
- Garantir bloqueio e remoção de usuários desligados.
- Gerar relatórios de auditoria de usuários ativos.
- Reduzir riscos de segurança associados a acessos indevidos.
- Melhorar rastreabilidade e conformidade operacional.

---

## 🛠 Tecnologias Utilizadas

- RPA (Automação Desktop)
- SAP GUI Scripting (conceitual)
- Sistemas web corporativos (administração de usuários)
- Aplicação desktop legada
- Banco de dados relacional (consulta de desligados)
- Automação de planilhas eletrônicas
- AWS CLI (sincronização de arquivos)
- PowerShell
- SMTP corporativo
- Navegadores (automação web)

---

## 🔄 Fluxo Geral do Processo

```text
Inicialização do robô
    ↓
Configuração de ambiente e variáveis
    ↓
Execução das automações sequenciais:

    1. Extração de usuários ativos (auditoria)
    2. Bloqueio de usuários desligados (sistema web)
    3. Exclusão de usuários desligados (sistema desktop)

    ↓
Geração de logs e evidências
    ↓
Encerramento seguro do processo
```

---

## 📂 Estrutura de Diretórios

```text
C:\Temp\RPA\
├── Auditoria de Usuários\
│   └── logs\YYYY\MM\DD\
│   └── arquivo_auditoria.xlsx
├── Bloqueio de Usuários\
│   └── logs\YYYY\MM\DD\
├── Exclusão de Usuários\
│   └── logs\YYYY\MM\DD\
│   ├── pre_execucao\
│   └── pos_execucao\
└── evidencias\
    └── screenshots de erro
```

---

## ⚙️ Configuração de Ambiente

A automação utiliza variável de ambiente para controle de execução:

| Ambiente | Comportamento |
|----------|---------------|
| Produção | Execução com sistemas reais |
| Teste | Execução em ambiente controlado |
| Outros | Comportamento padrão de teste |

---

## 🔐 Credenciais e Segurança

- Todas as credenciais são armazenadas em cofre seguro (vault).
- Nenhuma senha é exposta em código.
- A automação utiliza sessões autenticadas sempre que possível.
- Acesso aos sistemas depende de permissões corporativas.

---

## 📋 Componentes da Automação

| Processo | Função |
|----------|--------|
| Auditoria de Usuários | Extrai usuários ativos para análise |
| Bloqueio de Usuários | Desativa acessos de usuários desligados |
| Exclusão de Usuários | Remove contas de sistemas legados |

---

## 🧩 Detalhamento dos Processos

### 1. Auditoria de Usuários

- Consulta base de usuários ativos
- Filtra registros por último acesso
- Gera relatório em planilha
- Exporta dados para armazenamento externo

---

### 2. Bloqueio de Usuários

- Consulta base de colaboradores desligados
- Acessa console administrativo do sistema web
- Localiza usuários correspondentes
- Executa bloqueio com justificativa operacional
- Registra logs de execução

---

### 3. Exclusão de Usuários

- Consulta base de desligados
- Acessa sistema desktop legado
- Localiza usuários na interface gráfica
- Executa exclusão definitiva
- Gera exportação antes e depois da operação
- Sincroniza evidências para armazenamento externo

---

## 🚨 Tratamento de Erros

- Número máximo de tentativas configurado (retry automático)
- Captura de screenshots em falhas
- Registro detalhado de logs por etapa
- Envio automático de notificações em caso de erro crítico
- Encerramento seguro da execução ao atingir limite de falhas

---

## 📝 Logs e Evidências

A automação gera:

- Logs estruturados por data
- Screenshots de erro
- Relatórios de execução
- Histórico de processamento
- Evidências de antes/depois das operações

---

## 🔧 Dependências Necessárias

- Sistemas corporativos de identidade e acesso
- Banco de dados de colaboradores
- Ferramentas RPA instaladas
- Acesso a aplicações web administrativas
- Aplicação desktop legada
- Ferramenta de automação de planilhas
- Ferramenta de sincronização de arquivos

---

## 🖥 Requisitos de Infraestrutura

- Ambiente Windows
- Resolução compatível com automação de interface
- Navegador atualizado
- Aplicações corporativas instaladas
- Permissões administrativas nos sistemas alvo

---

## 🔐 Segurança Operacional

- Execução controlada por permissões de usuário
- Uso obrigatório de credenciais seguras
- Nenhum dado sensível armazenado em código
- Auditoria completa das ações executadas
- Separação entre ambientes de execução

---

## 👥 Times Envolvidos

- Time de Automação RPA
- Time de Segurança da Informação
- Time de Governança de Acessos
- Infraestrutura de Sistemas
- Auditoria Interna

---

## 📄 Licença

Uso interno corporativo. Proibida redistribuição sem autorização.
