# Documentação do Framework React

## O que é React?

React é uma biblioteca JavaScript desenvolvida pelo Facebook para construir interfaces de usuário (UI) usando componentes reutilizáveis. É baseada em **programação declarativa** e utiliza o conceito de **Virtual DOM** para otimizar atualizações.

## Versão Utilizada

- **React**: 18.2.0
- **React DOM**: 18.2.0
- **React Scripts**: 5.0.1 (Create React App)

## Conceitos Fundamentais

### 1. **Componentes**

Um componente é uma unidade reutilizável que encapsula lógica e UI.

**Tipos de Componentes**:

#### a) **Componentes Funcionais** (usado no projeto)
```javascript
function Header() {
  return (
    <header>
      <h1>Consultas de CNPJ</h1>
      <p>Site não oficial!</p>
    </header>
  );
}
```

#### b) **Componentes de Classe**
```javascript
class Header extends React.Component {
  render() {
    return <header>...</header>;
  }
}
```

---

### 2. **JSX**

JSX é uma extensão de sintaxe que permite escrever HTML-like code em JavaScript.

```javascript
// JSX
<header>
  <h1>Título</h1>
</header>

// Equivalente em JavaScript puro
React.createElement('header', null,
  React.createElement('h1', null, 'Título')
);
```

---

### 3. **Props (Propriedades)**

Props são argumentos passados para componentes, similares a parâmetros de função.

```javascript
function CNPJForm({ onConsulta, loading }) {
  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      onConsulta(cnpj);
    }}>
      <button disabled={loading}>Consultar</button>
    </form>
  );
}

// Uso
<CNPJForm onConsulta={handleConsulta} loading={isLoading} />
```

**Características**:
- Props são **read-only** (imutáveis)
- Fluxo de dados é **top-down** (pai para filho)
- Mudança de props causa re-render do componente

---

### 4. **State (Estado)**

Estado é um objeto que contém dados que podem mudar durante a vida do componente.

**Hook useState**:
```javascript
import { useState } from 'react';

function CNPJForm({ onConsulta, loading }) {
  const [cnpj, setCnpj] = useState('');
  
  const handleChange = (e) => {
    setCnpj(e.target.value);
  };
  
  return (
    <input
      value={cnpj}
      onChange={handleChange}
      placeholder="Digite o CNPJ"
    />
  );
}
```

**Características**:
- `useState()` retorna um array `[valor, setter]`
- Chamar o setter causa re-render
- Estado é **local** ao componente (exceto se passado como prop)

---

### 5. **Hooks**

Funções especiais que permitem usar estado e outros recursos em componentes funcionais.

#### a) **useState**
Gerencia estado local do componente.

```javascript
const [value, setValue] = useState(initialValue);
```

#### b) **useEffect**
Executa efeitos colaterais (side effects) após render.

```javascript
useEffect(() => {
  // Código executado após render
  console.log('Componente montado');
  
  // Cleanup (opcional)
  return () => {
    console.log('Componente desmontado');
  };
}, []); // Dependências
```

Dependências:
- `[]` → Executa uma vez (ao montar)
- `[value]` → Executa quando `value` muda
- Sem array → Executa a cada render

---

### 6. **Renderização Condicional**

Renderizar componentes ou elementos baseado em condições.

```javascript
// Usando operador ternário
{loading ? <p>Carregando...</p> : null}

// Usando &&
{error && <div className="error">{error}</div>}

// Usando if dentro de função
function renderInfo() {
  if (cnpjData) {
    return <CNPJInfo data={cnpjData} />;
  }
  return null;
}
```

---

### 7. **Event Handling**

Lidar com eventos do usuário (clicks, input, etc).

```javascript
function CNPJForm() {
  const handleSubmit = (e) => {
    e.preventDefault(); // Previne comportamento padrão
    // Lógica aqui
  };
  
  const handleChange = (e) => {
    const value = e.target.value;
    setCnpj(value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} />
      <button type="submit">Enviar</button>
    </form>
  );
}
```

**Eventos Comuns**:
- `onClick` - Clique do mouse
- `onChange` - Mudança em input
- `onSubmit` - Envio de formulário
- `onFocus` - Foco em elemento
- `onBlur` - Perda de foco

---

### 8. **Componentes Controlados vs Não Controlados**

#### Controlado (com estado)
```javascript
function CNPJForm() {
  const [cnpj, setCnpj] = useState('');
  
  return (
    <input
      value={cnpj}
      onChange={(e) => setCnpj(e.target.value)}
    />
  );
}
```

#### Não Controlado (sem estado)
```javascript
function CNPJForm() {
  const inputRef = useRef();
  
  return (
    <input ref={inputRef} />
  );
}
```

---

## Virtual DOM

React utiliza um Virtual DOM para otimizar atualizações:

1. Quando estado muda, React cria um novo Virtual DOM
2. Compara com o Virtual DOM anterior (reconciliation)
3. Identifica mudanças (diffing)
4. Atualiza apenas o DOM real com as mudanças

**Vantagem**: Performance melhorada, especialmente em aplicações grandes.

---

## Ciclo de Vida de Componentes

### Em Componentes Funcionais com Hooks:

```
Montagem
   ↓
setState() / Re-render
   ↓
Desmontagem
```

```javascript
useEffect(() => {
  console.log('Montou');
  return () => console.log('Desmontou');
}, []);

useEffect(() => {
  console.log('Re-renderizou ou [dependency] mudou');
}, [dependency]);
```

---

## Estrutura de Pastas Recomendada

```
src/
├── components/        # Componentes reutilizáveis
│   ├── Header.jsx
│   ├── Footer.jsx
│   ├── CNPJForm.jsx
│   └── CNPJInfo.jsx
├── utils/            # Funções utilitárias
│   └── cnpjValidator.js
├── services/         # Chamadas à API (futuro)
│   └── cnpjService.js
├── App.jsx           # Componente raiz
├── App.css
├── index.jsx         # Entry point
└── index.css
```

---

## Package.json

Define dependências e scripts da aplicação.

**Scripts disponíveis**:
```bash
npm start     # Inicia dev server (porta 3000)
npm build     # Cria build otimizado para produção
npm test      # Executa testes
npm eject     # Expõe configurações (irreversível)
```

---

## Create React App

Ferramenta padrão para criar aplicações React sem configuração complexa.

**Características**:
- Webpack pré-configurado
- Babel para transpilação de JSX
- Live reload em desenvolvimento
- Builds otimizados para produção

---

## Boas Práticas

1. **Componentes pequenos e reutilizáveis**: Cada componente deve ter uma responsabilidade única
2. **Props imutáveis**: Não modifique props dentro do componente
3. **Estado local**: Mantenha estado no nível mais alto necessário
4. **Nomes descritivos**: Use nomes claros para componentes, props e funções
5. **Evitar prop drilling**: Passe apenas props necessárias
6. **Usar Keys em listas**: Ao renderizar arrays, use keys únicas
7. **Memoização**: Use `React.memo()` para evitar re-renders desnecessários

---

## Diferenças: React vs JavaScript Vanilla

| Aspecto | Vanilla JS | React |
|--------|-----------|-------|
| Renderização | Manual (document.getElementById) | Declarativa (JSX) |
| Atualizações DOM | Manual com innerHTML | Automático via Virtual DOM |
| Estado | Variáveis globais/localStorage | Hook useState |
| Re-render | Manual/Eventos | Automático quando estado muda |
| Componentes | Funções/Classes simples | Componentes React |
| Debugging | Mais difícil | React DevTools |

---

## Recursos Úteis

- **Documentação Oficial**: https://react.dev
- **React DevTools**: Extensão para Chrome/Firefox
- **Create React App Docs**: https://create-react-app.dev

