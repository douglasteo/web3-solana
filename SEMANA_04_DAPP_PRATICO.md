# Semana 4: Criando Seu Primeiro DApp Completo

## 🎯 Objetivo da Semana
Construir um **DApp funcional** que conecta wallet, lê dados da blockchain e permite interagir com um smart contract simples.

> **Importante:** Você ainda não vai criar smart contracts próprios (isso vem no Mês 2). Vai usar contratos existentes da Solana.

---

## 📅 Dia 1: Configuração do Projeto React + Vite

### O que estudar:
- [ ] Por que React + Vite (padrão da indústria)
- [ ] Estrutura de projeto frontend moderno
- [ ] Environment variables (.env)
- [ ] Tailwind CSS (estilização rápida)

### Por que estudar:
> 95% dos DApps Solana usam React. Vite é mais rápido que Create React App. Tailwind acelera desenvolvimento.

### Tarefa prática:
```bash
# 1. Criar projeto
npm create vite@latest meu-dapp -- --template react-ts
cd meu-dapp

# 2. Instalar dependências
npm install

# 3. Instalar Tailwind (opcional mas recomendado)
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 4. Instalar Solana dependencies
npm install @solana/wallet-adapter-react
npm install @solana/wallet-adapter-wallets
npm install @solana/wallet-adapter-base
npm install @solana/wallet-adapter-phantom
npm install @solana/web3.js
```

### Configurar `tailwind.config.js`:
```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### Configurar `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## 📅 Dia 2: Wallet Connection (Wallet Adapter)

### O que estudar:
- [ ] Wallet Adapter: padrão para conectar wallets
- [ ] WalletProvider e context
- [ ] Hook `useWallet`
- [ ] Suporte a múltiplas wallets (Phantom, Solflare, etc.)

### Por que estudar:
> **Toda** DApp precisa de wallet connection. Wallet Adapter é o padrão — aprender uma vez, usar em todos os projetos.

### Recursos:
- [Wallet Adapter GitHub](https://github.com/solana-labs/wallet-adapter)
- [Wallet Adapter Demo](https://github.com/solana-labs/wallet-adapter/tree/master/apps/example)

### Tarefa prática:

Criar `src/context/WalletContextProvider.tsx`:
```typescript
import { FC, ReactNode } from 'react';
import { ConnectionProvider, WalletProvider } from '@solana/wallet-adapter-react';
import { PhantomWalletAdapter } from '@solana/wallet-adapter-wallets';
import { WalletModalProvider } from '@solana/wallet-adapter-react-ui';
import { clusterApiUrl } from '@solana/web3.js';

require('@solana/wallet-adapter-react-ui/styles.css');

export const WalletContextProvider: FC<{ children: ReactNode }> = ({ children }) => {
  const endpoint = clusterApiUrl('devnet');
  const wallets = [new PhantomWalletAdapter()];

  return (
    <ConnectionProvider endpoint={endpoint}>
      <WalletProvider wallets={wallets} autoConnect>
        <WalletModalProvider>{children}</WalletModalProvider>
      </WalletProvider>
    </ConnectionProvider>
  );
};
```

Envolver app em `src/main.tsx`:
```typescript
import { WalletContextProvider } from './context/WalletContextProvider';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <WalletContextProvider>
    <App />
  </WalletContextProvider>
);
```

Criar componente de conexão em `src/components/WalletConnect.tsx`:
```typescript
import { useWallet } from '@solana/wallet-adapter-react';
import { WalletMultiButton } from '@solana/wallet-adapter-react-ui';

export function WalletConnect() {
  const { publicKey, connected } = useWallet();

  return (
    <div className="flex justify-between items-center p-4">
      <h1>Meu DApp</h1>
      <WalletMultiButton />
      {connected && (
        <p className="text-sm">
          Conectado: {publicKey?.toString().slice(0, 4)}...{publicKey?.toString().slice(-4)}
        </p>
      )}
    </div>
  );
}
```

---

## 📅 Dia 3: Lendo Dados da Blockchain

### O que estudar:
- [ ] Hook `useConnection`
- [ ] Ler saldo SOL
- [ ] Ler saldo de tokens SPL
- [ ] Loading states e error handling

### Por que estudar:
> DApps precisam mostrar dados em tempo real: saldo, histórico, preços. Usuário espera feedback imediato.

### Tarefa prática:

Criar `src/components/WalletBalance.tsx`:
```typescript
import { useWallet, useConnection } from '@solana/wallet-adapter-react';
import { LAMPORTS_PER_SOL } from '@solana/web3.js';
import { useEffect, useState } from 'react';

export function WalletBalance() {
  const { publicKey } = useWallet();
  const { connection } = useConnection();
  const [balance, setBalance] = useState<number | null>(null);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    async function getBalance() {
      if (!publicKey) {
        setBalance(null);
        return;
      }

      setLoading(true);
      try {
        const bal = await connection.getBalance(publicKey);
        setBalance(bal / LAMPORTS_PER_SOL);
      } catch (error) {
        console.error('Erro ao buscar saldo:', error);
      } finally {
        setLoading(false);
      }
    }

    getBalance();
  }, [publicKey, connection]);

  if (!publicKey) return null;

  return (
    <div className="p-4 bg-gray-100 rounded">
      <h2 className="text-lg font-bold">Saldo</h2>
      {loading ? (
        <p>Carregando...</p>
      ) : (
        <p className="text-2xl">{balance?.toFixed(4)} SOL</p>
      )}
    </div>
  );
}
```

---

## 📅 Dia 4: Enviando Transações

### O que estudar:
- [ ] `sendTransaction` do wallet adapter
- [ ] `Transaction` e `SystemProgram`
- [ ] Feedback de status (pending, confirmed, failed)
- [ ] Explorador links

### Por que estudar:
> Transações são como seu DApp **muda estado** na blockchain. UX de transação é crítica — usuário precisa saber o que está assinando.

### Tarefa prática:

Criar `src/components/TransferForm.tsx`:
```typescript
import { useWallet, useConnection } from '@solana/wallet-adapter-react';
import { Transaction, SystemProgram, PublicKey, LAMPORTS_PER_SOL } from '@solana/web3.js';
import { useState } from 'react';

export function TransferForm() {
  const { publicKey, sendTransaction } = useWallet();
  const { connection } = useConnection();
  const [destination, setDestination] = useState('');
  const [amount, setAmount] = useState('');
  const [status, setStatus] = useState<'idle' | 'sending' | 'confirmed' | 'error'>('idle');
  const [signature, setSignature] = useState('');

  async function handleTransfer(e: React.FormEvent) {
    e.preventDefault();
    if (!publicKey) return;

    setStatus('sending');

    try {
      const transaction = new Transaction().add(
        SystemProgram.transfer({
          fromPubkey: publicKey,
          toPubkey: new PublicKey(destination),
          lamports: parseFloat(amount) * LAMPORTS_PER_SOL,
        })
      );

      const sig = await sendTransaction(transaction, connection);
      setSignature(sig);

      // Esperar confirmação
      const confirmation = await connection.confirmTransaction(sig, 'confirmed');
      
      if (confirmation.value.err) {
        throw new Error('Transação falhou');
      }

      setStatus('confirmed');
    } catch (error) {
      console.error(error);
      setStatus('error');
    }
  }

  return (
    <div className="p-4 border rounded">
      <h2 className="text-lg font-bold mb-4">Enviar SOL</h2>
      <form onSubmit={handleTransfer} className="space-y-4">
        <input
          type="text"
          placeholder="Endereço de destino"
          value={destination}
          onChange={(e) => setDestination(e.target.value)}
          className="w-full p-2 border rounded"
          required
        />
        <input
          type="number"
          placeholder="Quantidade (SOL)"
          value={amount}
          onChange={(e) => setAmount(e.target.value)}
          className="w-full p-2 border rounded"
          step="0.01"
          min="0.001"
          required
        />
        <button
          type="submit"
          disabled={status === 'sending' || !publicKey}
          className="w-full bg-blue-500 text-white p-2 rounded disabled:opacity-50"
        >
          {status === 'sending' ? 'Enviando...' : 'Enviar'}
        </button>
      </form>

      {status === 'confirmed' && (
        <div className="mt-4 p-2 bg-green-100 rounded">
          <a
            href={`https://explorer.solana.com/tx/${signature}?cluster=devnet`}
            target="_blank"
            rel="noopener noreferrer"
            className="text-blue-600 underline"
          >
            Ver transação no Explorer →
          </a>
        </div>
      )}

      {status === 'error' && (
        <p className="mt-4 text-red-500">Erro na transação</p>
      )}
    </div>
  );
}
```

---

## 📅 Dia 5: Interagindo com Programa Existente

### O que estudar:
- [ ] Instruction e Program ID
- [ ] Usar contratos de terceiros
- [ ] Jupiter API (swap) como exemplo
- [ ] Parsing de dados de contas

### Por que estudar:
> Você vai usar muitos contratos de terceiros (tokens, NFTs, DEXs). Saber chamar instruções externas é essencial.

### Tarefa prática:

Integrar com **Jupiter API** para swaps:

```typescript
// src/components/SwapForm.tsx
import { useWallet, useConnection } from '@solana/wallet-adapter-react';
import { PublicKey, Transaction, VersionedTransaction } from '@solana/web3.js';
import { useState } from 'react';

export function SwapForm() {
  const { publicKey, sendTransaction } = useWallet();
  const { connection } = useConnection();
  const [fromMint, setFromMint] = useState('So11111111111111111111111111111111111111112'); // SOL
  const [toMint, setToMint] = useState('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v'); // USDC
  const [amount, setAmount] = useState('');

  async function handleSwap(e: React.FormEvent) {
    e.preventDefault();
    if (!publicKey) return;

    // 1. Pegar quote da Jupiter API
    const quoteResponse = await fetch(
      `https://quote-api.jup.ag/v6/quote?inputMint=${fromMint}&outputMint=${toMint}&amount=${parseFloat(amount) * 1e9}&slippageBps=50`
    );
    const quote = await quoteResponse.json();

    // 2. Pegar transaction da Jupiter
    const txResponse = await fetch('https://quote-api.jup.ag/v6/swap', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        quoteResponse: quote,
        userPublicKey: publicKey.toString(),
        wrapAndUnwrapSol: true,
      }),
    });
    const { swapTransaction } = await txResponse.json();

    // 3. Desserializar e enviar
    const swapTransactionBuf = Buffer.from(swapTransaction, 'base64');
    const transaction = VersionedTransaction.deserialize(swapTransactionBuf);
    
    // 4. Assinar e enviar
    const signature = await sendTransaction(transaction, connection);
    await connection.confirmTransaction(signature, 'confirmed');
    
    console.log('Swap completo!', signature);
  }

  return (
    <form onSubmit={handleSwap}>
      {/* Inputs de swap */}
      <button type="submit">Swap</button>
    </form>
  );
}
```

---

## 📅 Dia 6: Estilização e UX

### O que estudar:
- [ ] Componentes reutilizáveis
- [ ] Loading states
- [ ] Error boundaries
- [ ] Responsive design

### Tarefa prática:
1. Adicionar loading spinners
2. Criar toast notifications para feedback
3. Adicionar dark mode (opcional)
4. Testar em mobile

### Exemplo de Toast:
```typescript
// src/components/Toast.tsx
export function Toast({ message, type }: { message: string; type: 'success' | 'error' }) {
  return (
    <div className={`fixed bottom-4 right-4 p-4 rounded ${
      type === 'success' ? 'bg-green-500' : 'bg-red-500'
    } text-white`}>
      {message}
    </div>
  );
}
```

---

## 📅 Dia 7: Projeto Final da Semana 4

### 🎯 Projeto: DApp de Send/Receive SOL + Swap

**Funcionalidades obrigatórias:**
- [ ] Connect wallet (Phantom)
- [ ] Mostrar saldo SOL
- [ ] Form de envio de SOL
- [ ] Histórico de últimas 3 transações
- [ ] Swap integrado (Jupiter API)
- [ ] Links para explorer

**Funcionalidades bônus:**
- [ ] Saldo de tokens SPL
- [ ] Dark mode
- [ ] Notificações toast
- [ ] Responsive mobile

### Estrutura final:
```
meu-dapp/
├── src/
│   ├── components/
│   │   ├── WalletConnect.tsx
│   │   ├── WalletBalance.tsx
│   │   ├── TransferForm.tsx
│   │   ├── SwapForm.tsx
│   │   └── TransactionHistory.tsx
│   ├── context/
│   │   └── WalletContextProvider.tsx
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── README.md
```

### Critérios de sucesso:
- [ ] DApp roda localmente (`npm run dev`)
- [ ] Conecta wallet corretamente
- [ ] Envia SOL na devnet
- [ ] Swap funciona (mesmo que valor mínimo)
- [ ] Código está no GitHub
- [ ] README explica como rodar

### Deploy (opcional mas recomendado):
```bash
# Vercel (mais fácil)
npm install -g vercel
vercel

# Ou GitHub Pages
npm run build
# Configurar GitHub Actions para deploy
```

---

## 📝 Checklist Final da Semana 4

- [ ] Projeto React + Vite configurado
- [ ] Wallet Adapter integrado
- [ ] Lê saldo da wallet
- [ ] Envia transações SOL
- [ ] Integra com API externa (Jupiter)
- [ ] Tratamento de erros e loading
- [ ] DApp completo no GitHub
- [ ] (Bônus) Deploy em produção

---

## 💡 Dicas

**"Wallet Adapter não conecta"**
> Verifique se o Provider está envolvendo o App corretamente.

**"Transação falha sempre"**
> Confira se está na devnet e tem saldo suficiente.

**"Swap não funciona"**
> Jupiter API muda às vezes — verifique docs atualizados.

---

## 🔗 Links Úteis

- [Wallet Adapter Example](https://github.com/solana-labs/wallet-adapter/tree/master/apps/example)
- [Jupiter API Docs](https://docs.jup.ag)
- [Solana Cookbook - Frontend](https://solanacookbook.com/frontend)
- [Vite Docs](https://vitejs.dev)
- [Tailwind CSS](https://tailwindcss.com)

---

## 🎉 Parabéns! Fim do Mês 1

Ao completar estas 4 semanas, você tem:

✅ Entendimento sólido de blockchain e Solana  
✅ Domínio de TypeScript para Web3  
✅ Conhecimento de tokens, NFTs, DeFi  
✅ **Um DApp funcional no portfólio**

**Próximo passo (Mês 2):** Smart contracts em Rust + Anchor
