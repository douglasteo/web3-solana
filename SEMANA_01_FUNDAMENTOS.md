# Semana 1: Fundamentos de Blockchain e Configuração do Ambiente

## 🎯 Objetivo da Semana
Entender **como blockchain funciona** e configurar todo o ambiente de desenvolvimento Solana.

---

## 📅 Dia 1: O que é Blockchain?

### O que estudar:
- [ ] Conceito de ledger distribuído
- [ ] Blocos, hashes e cadeia de blocos
- [ ] Consenso: Proof of History (PoH) + Proof of Stake (PoS) da Solana
- [ ] Diferença entre chains: Bitcoin, Ethereum, Solana

### Por que estudar:
> Sem entender o **porquê** da blockchain existir, você só copia código sem saber o que está fazendo. Todo smart contract lida com estado distribuído — precisa entender as limitações e vantagens.

### Recursos:
- Vídeo: "How Bitcoin Works" (3Blue1Brown no YouTube)
- Docs: [Solana - What is a Blockchain?](https://docs.solana.com/introduction/what-is-a-blockchain)
- Leitura: [Solana Whitepaper (resumo)](https://solana.com/solana-whitepaper.pdf) — apenas seções 1-3

### Tarefa prática:
- Criar conta no [Solana Explorer](https://explorer.solana.com)
- Explorar transações recentes, entender o que cada campo significa

---

## 📅 Dia 2: Wallets e Chaves

### O que estudar:
- [ ] Chaves públicas e privadas (assimetria)
- [ ] Seed phrases (frases de recuperação)
- [ ] Assinatura de transações
- [ ] Contas na Solana (tudo é uma conta)

### Por que estudar:
> Sua wallet é sua identidade em Web3. Cada transação é assinada criptograficamente. Entender chaves é essencial para **não perder fundos** e entender como programas interagem com contas.

### Recursos:
- Docs: [Solana Accounts](https://docs.solana.com/developing/programming-model/accounts)
- Ferramenta: [Phantom Wallet](https://phantom.app)

### Tarefa prática:
1. Instalar extensão Phantom no navegador
2. Criar nova wallet (anotar seed phrase em papel, **nunca digitalizar**)
3. Receber SOL devnet de um faucet
4. Enviar SOL para outra carteira sua (ou amigo)
5. Ver transação no explorer

### Faucets Devnet:
```
https://faucet.solana.com
https://solfaucet.com
```

---

## 📅 Dia 3: Transações e RPC

### O que estudar:
- [ ] Estrutura de uma transação Solana
- [ ] Signers, instructions, fees
- [ ] O que é um RPC endpoint
- [ ] Mainnet-beta vs Devnet vs Testnet

### Por que estudar:
> Toda interação com Solana passa por transações. RPC é como seu código "fala" com a blockchain. Entender redes evita que você deploye na mainnet sem querer (e perca dinheiro).

### Recursos:
- Docs: [Solana Transactions](https://docs.solana.com/developing/programming-model/transactions)
- Docs: [RPC Endpoints](https://docs.solana.com/developing/clients/jsonrpc-api)

### Tarefa prática:
1. Configurar Solana CLI localmente
2. Apontar CLI para devnet
3. Comandos para praticar:
```bash
solana config set --url devnet
solana address                    # ver seu endereço
solana balance                    # ver saldo
solana transfer <endereco> 0.1    # enviar SOL
solana confirm <signature>        # confirmar transação
```

---

## 📅 Dia 4: Contas e Programa na Solana

### O que estudar:
- [ ] Modelo de contas da Solana (tudo é conta)
- [ ] Contas de sistema vs programas (smart contracts)
- [ ] Rent e isenção de rent (rent-exempt)
- [ ] Owner field e permissões

### Por que estudar:
> **Conceito mais importante da Solana.** Diferente da Ethereum, na Solana programas e dados são separados. Seu programa lê/escreve em contas externas. Não entender isso = contratos quebrados.

### Recursos:
- Docs: [Solana Programming Model](https://docs.solana.com/developing/programming-model/overview)
- Vídeo: "Solana Accounts Explained" (Alchemy University)

### Tarefa prática:
- No explorer, olhar uma conta de programa (ex: Token Program)
- Identificar campos: owner, lamports, data
- Entender por que programas não armazenam estado internamente

---

## 📅 Dia 5: Configuração Completa do Ambiente

### O que instalar:

```bash
# 1. Solana Tool Suite
# Baixe de: https://docs.solana.com/cli/install-solana-cli-tools
# Ou via script:
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"

# 2. Verificar instalação
solana --version

# 3. Node.js (v18+)
# Baixe de: https://nodejs.org ou via nvm

# 4. Yarn
npm install -g yarn

# 5. Rust (para meses futuros, já deixe instalado)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Tarefa prática:
1. Instalar tudo acima
2. Configurar Solana CLI:
```bash
solana config set --url devnet
solana-keygen new --outfile ~/.config/solana/id.json
```
3. Testar conexão:
```bash
solana cluster-date
```

---

## 📅 Dia 6: Primeiros Passos com TypeScript + Web3.js

### O que estudar:
- [ ] @solana/web3.js - biblioteca oficial
- [ ] Connection: ler dados da chain
- [ ] Keypair: gerar/importar chaves
- [ ] PublicKey: endereços na Solana

### Por que estudar:
> TypeScript é a língua franca do frontend Web3. Web3.js é como você vai ler dados, enviar transações e interagir com programas do seu DApp.

### Recursos:
- Docs: [@solana/web3.js](https://solana-labs.github.io/solana-web3.js)
- GitHub: [solana-web3.js examples](https://github.com/solana-labs/solana-web3.js/tree/master/examples)

### Tarefa prática:
Criar projeto e script:
```bash
mkdir semana1 && cd semana1
npm init -y
npm install @solana/web3.js typescript ts-node
```

Arquivo `check-balance.ts`:
```typescript
import { Connection, PublicKey, clusterApiUrl } from '@solana/web3.js';

async function main() {
  const connection = new Connection(clusterApiUrl('devnet'));
  const wallet = new PublicKey('SEU_ENDERECO_AQUI');
  
  const balance = await connection.getBalance(wallet);
  console.log(`Saldo: ${balance / 1e9} SOL`);
}

main();
```

---

## 📅 Dia 7: Revisão + Mini Projeto

### Revisão:
- [ ] Releia anotações da semana
- [ ] Explique em voz alta: "o que é uma conta Solana?"
- [ ] Revise transações que fez no explorer

### Mini Projeto da Semana:
Criar um script completo que:
1. Conecta na devnet
2. Lê saldo de uma wallet
3. Transfere 0.01 SOL para outra wallet
4. Confirma a transação
5. Imprime signature e link para explorer

### Critérios de sucesso:
- [ ] Script roda sem erros
- [ ] Transação aparece no explorer
- [ ] Você entende cada linha do código

---

## 📝 Checklist Final da Semana 1

- [ ] Phantom wallet configurada
- [ ] Solana CLI instalada e funcionando
- [ ] Ambiente Node.js + TypeScript pronto
- [ ] Entende diferença entre mainnet/devnet
- [ ] Sabe o que é uma conta na Solana
- [ ] Consegue enviar transação via CLI e código
- [ ] Completou mini projeto

---

## 🚨 Dúvidas Comuns

**"Perdi minha seed phrase, e agora?"**
> Crie nova wallet. Nunca compartilhe seed, nunca digite em sites, nunca tire screenshot.

**"Transação falhou, por quê?"**
> Verifique: saldo suficiente, rede correta (devnet), signature válida.

**"CLI não conecta"**
> `solana config set --url devnet` e verifique internet.

---

## 🔗 Links Úteis

- [Solana Docs](https://docs.solana.com)
- [Solana Explorer](https://explorer.solana.com)
- [Phantom Wallet](https://phantom.app)
- [Devnet Faucet](https://faucet.solana.com)
- [Discord Solana Developers](https://discord.com/invite/solana)
