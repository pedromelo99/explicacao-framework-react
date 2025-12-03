# Documentação do Frontend

## Visão Geral

O frontend é uma aplicação React moderna e componentizada que permite consultar informações de CNPJ de forma intuitiva e visual.

## Estrutura de Componentes

### 1. **Header**
- **Arquivo**: `src/components/Header.jsx`
- **Responsabilidade**: Exibir o título e subtítulo da aplicação
- **Estilos**: `src/components/Header.css`
- **Props**: Nenhuma
- **Estado**: Nenhum

```jsx
<Header />
```

**Características**:
- Fundo azul (#004aad)
- Texto branco
- Sombra para destaque
- Título: "Consultas de CNPJ"
- Subtítulo: "Site não oficial!"

---

### 2. **CNPJForm**
- **Arquivo**: `src/components/CNPJForm.jsx`
- **Responsabilidade**: Capturar entrada do usuário e validar CNPJ
- **Estilos**: `src/components/CNPJForm.css`
- **Props**: 
  - `onConsulta` (function): Callback chamado ao enviar o formulário
  - `loading` (boolean): Indica se está carregando

```jsx
<CNPJForm onConsulta={handleConsulta} loading={loading} />
```

**Características**:
- Input de texto com placeholder
- Validação de CNPJ antes do envio
- Botão de consulta com estado de loading
- Desabilita inputs durante a requisição
- Limpa o input após envio bem-sucedido

**Validações**:
- Verifica se o CNPJ foi preenchido
- Verifica se tem 14 dígitos
- Verifica se não são todos os mesmos dígitos

---

### 3. **CNPJInfo**
- **Arquivo**: `src/components/CNPJInfo.jsx`
- **Responsabilidade**: Exibir dados do CNPJ em formato organizado
- **Estilos**: `src/components/CNPJInfo.css`
- **Props**:
  - `data` (object): Objeto com dados da empresa retornado pela API

```jsx
<CNPJInfo data={cnpjData} />
```

**Seções de Dados**:

#### a) **Dados da Empresa**
- CNPJ
- Razão Social
- Nome Fantasia
- Status

#### b) **Atividade Econômica**
- CNAE (código)
- Descrição CNAE

#### c) **Endereço**
- Logradouro e número
- Bairro
- Cidade e UF
- CEP

#### d) **Contato**
- Telefone (formatado)
- Email

#### e) **Dados Adicionais**
- Capital Social (formatado em R$)
- Natureza Jurídica
- Porte da empresa

**Formatações Especiais**:
- Moeda: Usa `Intl.NumberFormat` com locale pt-BR
- Telefone: Formata como (XX) XXXXX-XXXX

---

### 4. **Footer**
- **Arquivo**: `src/components/Footer.jsx`
- **Responsabilidade**: Exibir informações sobre a plataforma
- **Estilos**: `src/components/Footer.css`
- **Props**: Nenhuma

```jsx
<Footer />
```

**Características**:
- Fundo cinza-azulado (#738fb4)
- Texto branco
- 3 parágrafos explicativos sobre a plataforma
- Sombra reversa no topo

---

## Componente Principal (App)

- **Arquivo**: `src/App.jsx`
- **Responsabilidade**: Orquestrar a aplicação, gerenciar estado global

**Estados**:
```javascript
const [cnpjData, setCnpjData] = useState(null);      // Dados retornados
const [loading, setLoading] = useState(false);       // Estado de carregamento
const [error, setError] = useState(null);            // Mensagens de erro
```

**Fluxo**:
1. Usuário digita CNPJ e clica em "Consultar"
2. `handleConsulta()` é chamado
3. Requisição é feita à API Brasil API
4. Dados são armazenados em `cnpjData`
5. Componente `CNPJInfo` renderiza os dados

---

## Estilos

### Paleta de Cores
- **Azul Principal**: `#004aad`
- **Cinza-Azulado**: `#738fb4`
- **Fundo**: `rgba(240, 248, 255, 0.726)` (alice blue claro)
- **Texto**: `#333333`
- **Bordas**: `#ccc`

### Responsividade
- Input máximo 320px em desktop
- 100% em mobile (max-width: 100%)
- Layout flexível

---

## Fluxo de Dados

```
User Input (CNPJForm)
         ↓
   handleConsulta()
         ↓
  API Request
         ↓
   setCnpjData()
         ↓
CNPJInfo renderiza
```

---

## Tratamento de Erros

1. **CNPJ vazio**: Alert "Digite um CNPJ"
2. **CNPJ inválido**: Alert "CNPJ inválido"
3. **Não encontrado (404)**: "CNPJ não encontrado na base de dados"
4. **Rate limit (429)**: "Muitas requisições. Aguarde um momento..."
5. **Erro geral**: "Erro ao consultar CNPJ"
6. **Erro de conexão**: "Erro de conexão. Verifique sua internet."

---

## Entrypoint

- **Arquivo**: `src/index.jsx`
- Renderiza o React com `React.StrictMode`
- Target: `#root` no HTML

