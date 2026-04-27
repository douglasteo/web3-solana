# 📋 Checklist de Progresso - Web3/Solana Study Plan

> Imprima esta página ou marque digitalmente conforme avança.

---

## 📅 SEMANA 1: Fundamentos de Blockchain

### Dia 1 - O que é Blockchain?
- [ ] Estudei conceito de ledger distribuído
- [ ] Entendi blocos, hashes e cadeia de blocos
- [ ] Compreendi PoH + PoS da Solana
- [ ] Li diferenças entre Bitcoin, Ethereum, Solana
- [ ] Criei conta no Solana Explorer
- [ ] Explorei transações recentes no explorer

### Dia 2 - Wallets e Chaves
- [ ] Estudei chaves públicas e privadas
- [ ] Entendi seed phrases e segurança
- [ ] Compreendi assinatura de transações
- [ ] Entendi o modelo de contas da Solana
- [ ] Instalei Phantom Wallet
- [ ] Criei nova wallet (seed anotada em papel!)
- [ ] Recebi SOL devnet do faucet
- [ ] Enviei SOL para outra carteira
- [ ] Verifiquei transação no explorer

### Dia 3 - Transações e RPC
- [ ] Estudei estrutura de transação Solana
- [ ] Entendi signers, instructions, fees
- [ ] Compreendi o que é RPC endpoint
- [ ] Entendi diferença mainnet/devnet/testnet
- [ ] Configurei Solana CLI localmente
- [ ] Apontei CLI para devnet
- [ ] Executei `solana address`
- [ ] Executei `solana balance`
- [ ] Executei `solana transfer`
- [ ] Executei `solana confirm`

### Dia 4 - Contas e Programas
- [ ] Estudei modelo de contas da Solana
- [ ] Entendi contas de sistema vs programas
- [ ] Compreendi rent e rent-exempt
- [ ] Entendi owner field e permissões
- [ ] Olhei conta de programa no explorer
- [ ] Identifiquei campos: owner, lamports, data

### Dia 5 - Configuração do Ambiente
- [ ] Instalei Solana Tool Suite
- [ ] Verifiquei com `solana --version`
- [ ] Instalei Node.js (v18+)
- [ ] Instalei Yarn
- [ ] Instalei Rust (curl rustup)
- [ ] Configurei `solana config set --url devnet`
- [ ] Gerei keypair com `solana-keygen new`
- [ ] Testei conexão com `solana cluster-date`

### Dia 6 - TypeScript + Web3.js
- [ ] Criei pasta semana1
- [ ] Instalei @solana/web3.js, typescript, ts-node
- [ ] Criei arquivo check-balance.ts
- [ ] Script lê saldo de uma wallet
- [ ] Script roda sem erros

### Dia 7 - Revisão + Mini Projeto
- [ ] Reli anotações da semana
- [ ] Expliquei em voz alta "o que é conta Solana?"
- [ ] Script lê saldo na devnet
- [ ] Script transfere 0.01 SOL
- [ ] Script confirma transação
- [ ] Script imprime signature e link explorer

### ✅ Checkpoints Semana 1
- [ ] Phantom wallet configurada
- [ ] Solana CLI instalada e funcionando
- [ ] Ambiente Node.js + TypeScript pronto
- [ ] Entendo diferença entre mainnet/devnet
- [ ] Sei o que é uma conta na Solana
- [ ] Consigo enviar transação via CLI e código
- [ ] Completei mini projeto

---

## 📅 SEMANA 2: TypeScript para Web3

### Dia 1 - TypeScript Básico
- [ ] Estudei tipos primitivos
- [ ] Entendi type annotations e inference
- [ ] Aprendi interfaces e Type Aliases
- [ ] Entendi por que Web3 usa TypeScript
- [ ] Criei arquivo types.ts com exemplos

### Dia 2 - Arrays, Objects e Generics
- [ ] Estudei arrays e tuplas
- [ ] Pratiquei objects e destructuring
- [ ] Entendi generics básicos
- [ ] Usei Utility types (Partial, Pick, Omit)
- [ ] Criei exemplos práticos

### Dia 3 - Async/Await e Promises
- [ ] Estudei event loop
- [ ] Pratiquei Promise com .then() e async/await
- [ ] Usei try/catch com APIs
- [ ] Usei Promise.all()
- [ ] Criei exemplos com connection.getBalance()

### Dia 4 - Connection API
- [ ] Estudei Connection class
- [ ] Usei PublicKey para endereços
- [ ] Executei getBalance, getSlot, getRecentBlockhash
- [ ] Entendi sendTransaction e confirmTransaction
- [ ] Criei connection-examples.ts

### Dia 5 - Keypair e Assinatura
- [ ] Estudei Keypair: generate, import, export
- [ ] Entendi assinatura de mensagens
- [ ] Usei Transaction class
- [ ] Compreendi signers
- [ ] Criei exemplo de transferência assinada

### Dia 6 - Tokens SPL
- [ ] Estudei SPL Token Program
- [ ] Entendi token accounts vs ATA
- [ ] Instalei @solana/spl-token
- [ ] Criei exemplo de mint
- [ ] Criei exemplo de transfer

### Dia 7 - Projeto Semana 2
- [ ] Projeto: Dashboard de Wallet
- [ ] Conecta na devnet
- [ ] Lê saldo SOL
- [ ] Lê saldo de tokens SPL
- [ ] Lista últimas 5 transações
- [ ] Exporta relatório JSON
- [ ] Código todo tipado
- [ ] Tem tratamento de erros

### ✅ Checkpoints Semana 2
- [ ] Entendo tipos básicos de TypeScript
- [ ] Sei usar interfaces e generics
- [ ] Domino async/await com Promises
- [ ] Conecto na Solana via web3.js
- [ ] Gero e importo Keypairs
- [ ] Envio transações programaticamente
- [ ] Trabalho com tokens SPL
- [ ] Completei dashboard de wallet

---

## 📅 SEMANA 3: Conceitos Web3

### Dia 1 - Tokens e Tokenomics
- [ ] Estudei o que é token vs moeda nativa
- [ ] Entendi SPL e ERC-20
- [ ] Aprendi tokenomics (supply, emission, vesting)
- [ ] Estudei casos: governance, utility, stablecoins
- [ ] Pesquisei 3 tokens da Solana
- [ ] Criei documento comparativo

### Dia 2 - NFTs na Solana
- [ ] Estudei o que é NFT
- [ ] Entendi Metaplex padrão
- [ ] Compreendi metadata e URI
- [ ] Estudei casos: arte, gaming, identity
- [ ] Criei conta no Magic Eden ou Tensor
- [ ] Explorei coleções famosas
- [ ] Analisei metadata de um NFT

### Dia 3 - DeFi - DEXs e AMMs
- [ ] Estudei o que é DeFi
- [ ] Entendi DEX vs CEX
- [ ] Compreendi AMM e liquidity pools
- [ ] Estudei slippage e price impact
- [ ] Aprendi yield farming e staking
- [ ] Acessei Raydium
- [ ] Fiz swap na devnet
- [ ] Adicionei liquidez em pool
- [ ] Observei cálculo de preço e fees

### Dia 4 - Stablecoins e Oracles
- [ ] Estudei stablecoins (USDC, USDT)
- [ ] Entendi collateralized vs algorithmic
- [ ] Estudei oracles Pyth e Switchboard
- [ ] Compreendi importância para DeFi
- [ ] Identifiquei stablecoins na Solana
- [ ] Verifiquei pares no DexScreener
- [ ] Explorei Pyth Price Feeds

### Dia 5 - DApps - Como Funcionam
- [ ] Estudei arquitetura de DApp
- [ ] Entendi wallet connection
- [ ] Compreendi frontend → wallet → blockchain
- [ ] Diferenciei assinatura vs execução
- [ ] Conectei wallet no Jupiter
- [ ] Conectei wallet no Marginfi
- [ ] Conectei wallet no Jito
- [ ] Anotei permissões solicitadas

### Dia 6 - Segurança em Web3
- [ ] Estudei golpes: rug pulls, phishing, fake airdrops
- [ ] Aprendi identificar contratos maliciosos
- [ ] Estudei best practices
- [ ] Verifiquei permissões no revoke.cash
- [ ] Identifiquei 3 golpes comuns
- [ ] Configurei wallet separada (teste vs mainnet)

### Dia 7 - Projeto Semana 3
- [ ] Escolhi protocolo para analisar
- [ ] Entendi o que o protocolo faz
- [ ] Identifiquei tokens envolvidos
- [ ] Desenhei flow de funcionamento
- [ ] Encontrei endereços dos programas
- [ ] Identifiquei riscos
- [ ] Avaliei UX/DX
- [ ] Documento tem 1-2 páginas

### ✅ Checkpoints Semana 3
- [ ] Entendo tokenomics e casos de uso
- [ ] Sei o que é NFT e Metaplex
- [ ] Compreendo AMMs e liquidity pools
- [ ] Conheço stablecoins e oracles
- [ ] Já conectei wallet em múltiplos DApps
- [ ] Sei identificar golpes comuns
- [ ] Completei análise de protocolo

---

## 📅 SEMANA 4: DApp Prático

### Dia 1 - React + Vite
- [ ] Criei projeto com Vite
- [ ] Instalei dependências npm
- [ ] Instalei Tailwind CSS
- [ ] Instalei @solana/wallet-adapter-react
- [ ] Instalei @solana/wallet-adapter-wallets
- [ ] Instalei @solana/web3.js
- [ ] Configurei tailwind.config.js
- [ ] Configurei src/index.css

### Dia 2 - Wallet Connection
- [ ] Estudei Wallet Adapter
- [ ] Entendi WalletProvider e context
- [ ] Aprendi hook useWallet
- [ ] Criei WalletContextProvider.tsx
- [ ] Envolveu App no provider
- [ ] Criou componente WalletConnect.tsx
- [ ] Botão conecta/desconecta

### Dia 3 - Lendo Dados
- [ ] Estudei hook useConnection
- [ ] Implementei leitura de saldo SOL
- [ ] Implementei loading states
- [ ] Implementei error handling
- [ ] Criei componente WalletBalance.tsx
- [ ] Saldo atualiza ao conectar

### Dia 4 - Enviando Transações
- [ ] Estudei sendTransaction
- [ ] Usei Transaction e SystemProgram
- [ ] Implementei feedback de status
- [ ] Adicionei link para explorer
- [ ] Criei componente TransferForm.tsx
- [ ] Formulário envia SOL na devnet

### Dia 5 - Programa Existente
- [ ] Estudei Instruction e Program ID
- [ ] Entendi como usar contratos terceiros
- [ ] Integrei com Jupiter API
- [ ] Criei componente SwapForm.tsx
- [ ] Swap funciona (mesmo valor mínimo)

### Dia 6 - Estilização e UX
- [ ] Criei componentes reutilizáveis
- [ ] Adicionei loading spinners
- [ ] Criei toast notifications
- [ ] Testei em mobile

### Dia 7 - Projeto Final
- [ ] Connect wallet funciona
- [ ] Mostrar saldo SOL funciona
- [ ] Form de envio funciona
- [ ] Histórico de transações aparece
- [ ] Swap integrado funciona
- [ ] Links para explorer funcionam
- [ ] Código está no GitHub
- [ ] README explica como rodar
- [ ] (Bônus) Deploy em produção

### ✅ Checkpoints Semana 4
- [ ] Projeto React + Vite configurado
- [ ] Wallet Adapter integrado
- [ ] Lê saldo da wallet
- [ ] Envia transações SOL
- [ ] Integra com API externa (Jupiter)
- [ ] Tratamento de erros e loading
- [ ] DApp completo no GitHub
- [ ] (Bônus) Deploy em produção

---

## 🎯 RESUMO DO MÊS 1

| Semana | Status |
|--------|--------|
| Semana 1 | ⬜ |
| Semana 2 | ⬜ |
| Semana 3 | ⬜ |
| Semana 4 | ⬜ |

**Total de checkboxes:** ~150 tarefas

---

## 📝 Anotações

Use este espaço para anotações gerais:

```
Data de início: ___/___/_____

Data prevista de término do Mês 1: ___/___/_____

Observações:
- 
- 
- 
```

---

## 🏆 Conquistas

Marque quando atingir:

- [ ] Primeira transação na devnet
- [ ] Primeiro DApp rodando localmente
- [ ] Primeiro deploy em produção
- [ ] Primeira contribuição no GitHub
- [ ] Primeiro projeto completo no portfólio

---

> **Dica:** Revise este checklist toda sexta-feira para acompanhar seu progresso!
