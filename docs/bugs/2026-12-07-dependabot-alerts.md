<!-- Criado em: 07/12/2026 11:09 -->
<!-- Modificado em: 07/12/2026 11:09 -->
# Bug: dependências com vulnerabilidades conhecidas (Dependabot)

- **Origem**: 5 alertas Dependabot abertos em 07/12/2026.
- **Correção**: atualização apenas dos pacotes vulneráveis para a primeira versão corrigida
  (ou mais recente compatível), sem mudar o restante do lockfile/manifesto.

| Pacote | Versão mínima corrigida | Manifesto |
|---|---|---|
| `python-dotenv` | >=1.2.2 | `api/requirements.txt` |
| `qdrant-client` | >=1.9.0 | `api/requirements.txt` |
| `requests` | >=2.33.0 | `api/requirements.txt` |

- **Verificação**: lint/testes/build rodados antes e depois da atualização; nenhuma
  regressão introduzida (falhas pré-existentes, se houver, idênticas nos dois casos).
