# Semana 2: TypeScript Essencial para Web3

## 🎯 Objetivo da Semana
Dominar **TypeScript suficiente** para construir DApps e scripts Web3. Foco no que você **realmente vai usar**.

---

## 📅 Dia 1: TypeScript Básico - Por que TS e não JS?

### O que estudar:
- [ ] Tipos primitivos: `string`, `number`, `boolean`, `null`, `undefined`
- [ ] Type annotations e inference
- [ ] Interfaces e Type Aliases
- [ ] Por que Web3 usa TypeScript (segurança de tipos em transações)

### Por que estudar:
> Em Web3, um tipo errado pode significar **perder dinheiro**. TS te protege de erros bobos como enviar string onde deveria ser número.

### Recursos:
- [TypeScript Handbook - Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- Vídeo: "TypeScript in 100 Seconds" (Fireship)

### Tarefa prática:
Criar arquivo `types.ts`:
```typescript
// Primitivos
let nome: string = "Alice";
let idade: number = 25;
let ativo: boolean = true;

// Interface para uma Conta
interface Conta {
  publicKey: string;
  saldo: number;
  nonce: number;
}

// Type Alias
type PublicKey = string;
type Lamports = number;

// Função tipada
function enviarSol(destino: PublicKey, valor: Lamports): boolean {
  return valor > 0;
}
```

---

## 📅 Dia 2: Arrays, Objects e Generics

### O que estudar:
- [ ] Arrays e tuplas
- [ ] Objects e destructuring
- [ ] Generics básicos (`Array<T>`, `Promise<T>`)
- [ ] Utility types: `Partial<T>`, `Pick<T>`, `Omit<T>`

### Por que estudar:
> Web3.js retorna dados em estruturas complexas. Generics aparecem em **toda** API assíncrona. Utility types ajudam a criar variações de interfaces.

### Tarefa prática:
```typescript
// Arrays
const transacoes: string[] = ["tx1", "tx2"];
const contas: Array<{ pubkey: string; lamports: number }> = [];

// Generics com Promise
async function buscarSaldo(pubkey: string): Promise<number> {
  return 1000000000;
}

// Utility types
interface Programa {
  id: string;
  nome: string;
  descricao: string;
  versao: string;
}

type ProgramaCreate = Omit<Programa, "id">; // sem id
type ProgramaUpdate = Partial<ProgramaCreate>; // tudo opcional
```

---

## 📅 Dia 3: Async/Await e Promises

### O que estudar:
- [ ] Event loop e operações assíncronas
- [ ] Promise: `.then()`, `async/await`
- [ ] Try/catch com APIs
- [ ] `Promise.all()` para chamadas paralelas

### Por que estudar:
> **Toda** interação com blockchain é assíncrona. Ler saldo, enviar transação, confirmar — tudo retorna Promise. Não dominar async = código quebrado.

### Recursos:
- [JavaScript.info - Async/Await](https://javascript.info/async-await)

### Tarefa prática:
```typescript
import { Connection, clusterApiUrl } from '@solana/web3.js';

async function operacoesAssincronas() {
  const connection = new Connection(clusterApiUrl('devnet'));
  
  try {
    // Await em chamadas RPC
    const slot = await connection.getSlot();
    console.log(`Slot atual: ${slot}`);
    
    // Múltiplas chamadas em paralelo
    const [balance, supply] = await Promise.all([
      connection.getBalance('pubkey'),
      connection.getTokenSupply('mint')
    ]);
    
  } catch (error) {
    console.error('Erro na RPC:', error);
  }
}
```

---

## 📅 Dia 4: @solana/web3.js - Connection API

### O que estudar:
- [ ] `Connection`: conectar a um cluster
- [ ] `PublicKey`: representar endereços
- [ ] `getBalance`, `getSlot`, `getRecentBlockhash`
- [ ] `sendTransaction` e `confirmTransaction`

### Por que estudar:
> Connection é sua porta de entrada para a blockchain. 90% das suas leituras passarão por aqui.

### Recursos:
- [web3.js Docs - Connection](https://solana-labs.github.io/solana-web3.js/classes/Connection.html)

### Tarefa prática:
Criar `connection-examples.ts`:
```typescript
import { Connection, PublicKey, clusterApiUrl } from '@solana/web3.js';

const connection = new Connection(clusterApiUrl('devnet'));

// 1. Informações da rede
const slot = await connection.getSlot();
const version = await connection.getVersion();

// 2. Saldo de uma conta
const pubkey = new PublicKey('SEU_ENDERECO');
const balance = await connection.getBalance(pubkey);
console.log(`Saldo: ${balance / 1e9} SOL`);

// 3. Informações de uma transação
const txInfo = await connection.getTransaction('SIGNATURE', { commitment: 'confirmed' });

// 4. Contas de programa
const tokenProgram = new PublicKey('TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA');
const accountInfo = await connection.getAccountInfo(tokenProgram);
```

---

## 📅 Dia 5: Keypair e Assinatura

### O que estudar:
- [ ] `Keypair`: gerar, importar, exportar
- [ ] Assinatura de mensagens
- [ ] `Transaction`: construir e assinar
- [ ] Signers em transações

### Por que estudar:
> Cada transação precisa de signers. Seu frontend assina transações que o usuário envia. Entender Keypair é essencial para wallets e autenticação.

### Tarefa prática:
```typescript
import { Keypair, Transaction, SystemProgram, sendAndConfirmTransaction } from '@solana/web3.js';

// 1. Gerar novo keypair
const novoKeypair = Keypair.generate();
console.log(`Public key: ${novoKeypair.publicKey}`);
console.log(`Secret key: ${Buffer.from(novoKeypair.secretKey).toString('base64')}`);

// 2. Importar de secret key
const secretKey = new Uint8Array([...]); // array de bytes
const keypair = Keypair.fromSecretKey(secretKey);

// 3. Assinar transação
const transaction = new Transaction().add(
  SystemProgram.transfer({
    fromPubkey: keypair.publicKey,
    toPubkey: new PublicKey('DESTINO'),
    lamports: 1000000, // 0.001 SOL
  })
);

transaction.recentBlockhash = (await connection.getRecentBlockhash()).blockhash;
transaction.feePayer = keypair.publicKey;

const signature = await sendAndConfirmTransaction(connection, transaction, [keypair]);
```

---

## 📅 Dia 6: Trabalhando com Tokens SPL

### O que estudar:
- [ ] SPL Token Program
- [ ] Token accounts vs Associated Token Accounts (ATA)
- [ ] `@solana/spl-token` library
- [ ] Mint, transfer, burn tokens

### Por que estudar:
> A maioria dos projetos usa tokens (não apenas SOL). NFTs, stablecoins, governance tokens — tudo é SPL Token.

### Recursos:
- [SPL Token Docs](https://spl.solana.com/token)
- [@solana/spl-token npm](https://www.npmjs.com/package/@solana/spl-token)

### Tarefa prática:
```bash
npm install @solana/spl-token
```

```typescript
import { Token, TOKEN_PROGRAM_ID } from '@solana/spl-token';

// 1. Criar novo token (mint)
const mintAuthority = keypair;
const token = await Token.createMint(
  connection,
  mintAuthority,
  mintAuthority.publicKey,
  null,
  9, // decimals
  TOKEN_PROGRAM_ID
);

// 2. Criar conta de token para usuário
const contaToken = await token.createAccount(keypair.publicKey);

// 3. Mintar tokens
await token.mintTo(contaToken, mintAuthority, [], 1000000000);

// 4. Transferir tokens
await token.transfer(contaToken, contaDestino, keypair, [], 100000000);
```

---

## 📅 Dia 7: Projeto da Semana 2

### 🎯 Projeto: Dashboard de Wallet

Criar um script TypeScript que:

1. **Conecta na devnet** e verifica status
2. **Lê saldo SOL** de uma wallet
3. **Lê saldo de tokens SPL** (USDC, etc.)
4. **Lista últimas 5 transações**
5. **Exporta relatório** em JSON

### Estrutura do projeto:
```
semana2/
├── src/
│   ├── connection.ts      # Configuração da conexão
│   ├── balance.ts         # Funções de saldo
│   ├── transactions.ts    # Histórico de transações
│   └── index.ts           # Main
├── package.json
└── tsconfig.json
```

### Funcionalidades mínimas:
```typescript
// Exemplo de saída esperada
{
  "wallet": "7xKX...abc",
  "solBalance": 1.234,
  "tokenBalances": [
    { "mint": "EPj...USD", "amount": 100.50, "symbol": "USDC" }
  ],
  "recentTransactions": [
    { "signature": "...", "type": "transfer", "amount": 0.5 }
  ]
}
```

### Critérios de sucesso:
- [ ] Código totalmente tipado em TypeScript
- [ ] Tratamento de erros com try/catch
- [ ] Funções separadas por responsabilidade
- [ ] Roda sem erros na devnet
- [ ] JSON de saída é válido

---

## 📝 Checklist Final da Semana 2

- [ ] Entende tipos básicos de TypeScript
- [ ] Sabe usar interfaces e generics
- [ ] Domina async/await com Promises
- [ ] Conecta na Solana via web3.js
- [ ] Gera e importa Keypairs
- [ ] Envia transações programaticamente
- [ ] Trabalha com tokens SPL
- [ ] Completou dashboard de wallet

---

## 💡 Dicas

**"TypeScript está muito difícil"**
> Foque apenas no que usa. Não precisa dominar Types avançados agora.

**"Erro de tipo não sei resolver"**
> Use `any` temporariamente, mas volte depois para tipar corretamente.

**"Promises confundem"**
> Pratique com `async/await` — é mais legível que `.then()`.

---

## 🔗 Links Úteis

- [TypeScript Playground](https://www.typescriptlang.org/play)
- [web3.js GitHub](https://github.com/solana-labs/solana-web3.js)
- [SPL Token Program](https://spl.solana.com/token)
- [Solana Cookbook](https://solanacookbook.com)
