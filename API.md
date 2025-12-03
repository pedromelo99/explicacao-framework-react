# Documentação da API - Brasil API

## O que é a Brasil API?

A **Brasil API** é uma API pública gratuita que fornece dados confiáveis sobre empresas brasileiras, pessoas físicas e outros dados públicos do Brasil.

**URL Base**: `https://brasilapi.com.br/api`

**Documentação Oficial**: https://brasilapi.com.br

---

## Endpoint Utilizado: CNPJ

### 1. **Requisição**

**Método**: GET

**URL**: `https://brasilapi.com.br/api/cnpj/v1/{cnpj}`

**Parâmetros**:
- `cnpj` (string, obrigatório): CNPJ sem formatação (14 dígitos)

**Exemplo**:
```
GET https://brasilapi.com.br/api/cnpj/v1/11222333000181
```

### 2. **Resposta (200 OK)**

```json
{
  "cnpj": "11.222.333/0001-81",
  "razao_social": "EMPRESA EXEMPLO LTDA",
  "nome_fantasia": "EMPRESA EXEMPLO",
  "descricao_situacao_cadastral": "ATIVA",
  "descricao_tipo_logradouro": "RUA",
  "logradouro": "RUA EXEMPLO",
  "numero": "123",
  "complemento": "APTO 101",
  "bairro": "CENTRO",
  "municipio": "SÃO PAULO",
  "uf": "SP",
  "cep": "01310100",
  "ddd_telefone_1": "1133334444",
  "ddd_telefone_2": null,
  "email": "contato@empresa.com.br",
  "cnae_fiscal": "6209100",
  "cnae_fiscal_descricao": "Suporte técnico, manutenção e outros serviços em tecnologia da informação",
  "capital_social": 1000000.00,
  "natureza_juridica": "Sociedade Empresária Limitada",
  "porte": "GRANDE"
}
```

### 3. **Códigos de Erro**

| Código | Descrição |
|--------|-----------|
| 200 | Sucesso - CNPJ encontrado |
| 404 | Não encontrado - CNPJ não existe |
| 429 | Rate limit - Muitas requisições |
| 500 | Erro no servidor |

---

## Implementação no Projeto

### Código da Requisição (App.jsx)

```javascript
const handleConsulta = async (cnpj) => {
  setLoading(true);
  setError(null);
  setCnpjData(null);

  try {
    const data = await fetch(
      `https://brasilapi.com.br/api/cnpj/v1/${cnpj.replace(/\D/g, '')}`
    );

    if (data.status === 404) {
      throw new Error('CNPJ não encontrado na base de dados.');
    }

    if (data.status === 429) {
      throw new Error('Muitas requisições. Aguarde um momento e tente novamente.');
    }

    if (!data.ok) {
      throw new Error('Erro ao consultar CNPJ.');
    }

    const result = await data.json();
    setCnpjData(result);
  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};
```

---

## Campos da Resposta

### Informações Básicas
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `cnpj` | string | CNPJ formatado (XX.XXX.XXX/XXXX-XX) |
| `razao_social` | string | Nome jurídico da empresa |
| `nome_fantasia` | string | Nome comercial (pode ser null) |
| `descricao_situacao_cadastral` | string | Status (ATIVA, CANCELADA, etc) |

### Endereço
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `descricao_tipo_logradouro` | string | Tipo (RUA, AVENIDA, PRAÇA, etc) |
| `logradouro` | string | Nome da rua/avenida |
| `numero` | string | Número do imóvel |
| `complemento` | string | Complemento (apartamento, sala, etc) |
| `bairro` | string | Bairro |
| `municipio` | string | Cidade |
| `uf` | string | Estado (sigla) |
| `cep` | string | CEP (8 dígitos) |

### Contato
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `ddd_telefone_1` | string | Telefone principal (DDD + número) |
| `ddd_telefone_2` | string | Telefone secundário (opcional) |
| `email` | string | Email da empresa |

### Atividade Econômica
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `cnae_fiscal` | string | Código CNAE (Classificação Nacional de Atividades Econômicas) |
| `cnae_fiscal_descricao` | string | Descrição da atividade econômica |

### Dados Adicionais
| Campo | Tipo | Descrição |
|-------|------|-----------|
| `capital_social` | number | Capital social em reais |
| `natureza_juridica` | string | Tipo de sociedade (Ltda, S/A, etc) |
| `porte` | string | Porte da empresa (PEQUENA, MÉDIA, GRANDE) |

---

## Exemplos de Uso

### 1. **Consultar CNPJ Válido**

```javascript
const cnpj = "11222333000181";
const response = await fetch(
  `https://brasilapi.com.br/api/cnpj/v1/${cnpj}`
);
const dados = await response.json();
console.log(dados.razao_social); // "EMPRESA EXEMPLO LTDA"
```

### 2. **Tratamento de Erro (CNPJ não encontrado)**

```javascript
const cnpj = "00000000000000";
const response = await fetch(
  `https://brasilapi.com.br/api/cnpj/v1/${cnpj}`
);

if (response.status === 404) {
  console.log("CNPJ não existe");
}
```

### 3. **Com Validação Prévia**

```javascript
function isValidCNPJ(cnpj) {
  const cleanCNPJ = cnpj.replace(/\D/g, '');
  
  // Verifica 14 dígitos
  if (cleanCNPJ.length !== 14) return false;
  
  // Verifica se não são todos iguais
  if (/^(\d)\1+$/.test(cleanCNPJ)) return false;
  
  return true;
}

if (isValidCNPJ(cnpj)) {
  // Fazer requisição
}
```

---

## Limitações e Considerações

### Rate Limiting
- A API possui limites de requisições para evitar abuso
- Se receber erro 429, aguarde antes de fazer nova requisição
- **Recomendação**: Implementar fila de requisições ou delay entre chamadas

### Dados
- Dados são públicos e vêm de fontes oficiais (Receita Federal)
- Podem não estar 100% atualizados em tempo real
- Alguns campos podem ser `null` se não informados

### CORS (Cross-Origin Resource Sharing)
- A API permite requisições de qualquer origem
- Pode ser acessada diretamente do navegador sem proxy

---

## Fluxo de Integração

```
1. Usuário digita CNPJ
           ↓
2. Validação no frontend
           ↓
3. Requisição GET à API
           ↓
4. API retorna JSON
           ↓
5. Dados são processados (formatação)
           ↓
6. UI renderiza informações
```

---

## Alternativas de API

Caso a Brasil API fique indisponível, existem alternativas:

1. **ReceitaWS** - https://www.receitaws.com.br
2. **API da Receita Federal** - https://servicos.receita.federal.gov.br/

Ambas fornecem dados de CNPJ, mas com formatos e endpoints diferentes.

---

## Melhorias Futuras

1. **Cache de Dados**: Armazenar consultas recentes em localStorage
2. **Histórico**: Manter lista das últimas 10 consultas
3. **Export**: Baixar dados em PDF/CSV
4. **Relatórios**: Comparar múltiplos CNPJs
5. **Backend**: Implementar servidor Node.js com cache próprio

---

## Debugging

### Verificar resposta da API

```javascript
fetch('https://brasilapi.com.br/api/cnpj/v1/11222333000181')
  .then(res => res.json())
  .then(data => console.log(JSON.stringify(data, null, 2)))
  .catch(err => console.error(err));
```

### Usar Postman ou Insomnia
- Ferramenta para testar APIs
- Copiar URL base: `https://brasilapi.com.br/api/cnpj/v1/11222333000181`
- Método: GET
- Enviar e visualizar resposta formatada

---

## Recursos

- **Site Brasil API**: https://brasilapi.com.br
- **GitHub Brasil API**: https://github.com/brazilapi/brazilapi
- **Documentação Swagger**: https://brasilapi.com.br/docs

