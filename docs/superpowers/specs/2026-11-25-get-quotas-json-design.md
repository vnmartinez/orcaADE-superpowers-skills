# Saída JSON do coletor de cotas

`get-quotas.sh --json` aceita a flag em qualquer posição e imprime um documento JSON UTF-8 seguido de LF. A ajuda lista a flag. A saída padrão de coleta mantém os mesmos bytes e códigos de saída. Arquivo explícito inexistente gera exit 1, diagnóstico em stderr e stdout vazio no modo JSON.

## Esquema

O objeto tem exatamente as quatro chaves abaixo. Os arrays existem mesmo vazios e preservam a ordem de descoberta.

| Chave | Valor |
| --- | --- |
| `source` | string, `orca` para arquivo ou resposta do Orca, `direct-curl` no fallback |
| `installed` | array de `{id: string, default: boolean}`, em que apenas o literal true ativa o default |
| `quotas` | array de `{provider: string, status: string, sessionUsedPercent: number/null, weeklyUsedPercent: number/null, worstWindow: string/null, worstUsedPercent: number/null, planType: string/null}` |
| `buckets` | array de `{provider: string, name: string/null, group: string, windowMinutes: number, usedPercent: number}` |

O provedor mantém a chave de `rateLimits` ou o identificador do fallback. Configurações sem status textual ficam fora. Uma quota com status diferente de `ok` emite `unavailable`, cinco nulls e nenhum bucket. Com status `ok`, valores ausentes ou inválidos viram null. `worstWindow` assume `session` ou `weekly` conforme o maior percentual, com empate em favor de `session`. Sem percentual, os dois campos de maior uso ficam em null. Plano vazio vira null.

Buckets exigem grupo não vazio e os dois números. Nome ausente vira null. Literais numéricos JSON, inclusive zero, decimais e expoentes, são válidos. O fallback mantém o arredondamento atual e tem buckets vazios.

## Implementação e privacidade

Reutilizar as rotas de coleta e os scanners AWK. O modo por linhas continua usando os tokens atuais. No JSON, manter os lexemas de strings com seus escapes originais, inclusive aspas, barra invertida, controles e Unicode. Emitir fragmentos JSON de uma linha com prefixo fixo e separar apenas no primeiro pipe para manter pipes dentro dos nomes. Montar os três arrays ao final. Converter as linhas fixas do fallback no mesmo ponto.

Projetar exclusivamente os campos do esquema nos locais esperados. Excluir contas, IDs de conta, e-mails, caminhos, erros, metadados de autenticação, tokens e cabeçalhos. Os rótulos e identificadores de roteamento pressupõem os valores previstos pelo esquema de origem.

Serializar com Bash e AWK, mantendo os comandos existentes de aquisição. Usar parser independente exclusivamente no teste.
