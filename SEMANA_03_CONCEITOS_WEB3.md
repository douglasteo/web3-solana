# Semana 3: Conceitos Web3 - Tokens, NFTs, DeFi e DApps

## 🎯 Objetivo da Semana
Entender o **ecossistema Web3** na prática: como tokens funcionam, o que são NFTs, como DEXs operam, e como usuários interagem com DApps.

> **Diferencial:** Esta semana é mais "uso" que "código". Você vai interagir com protocolos reais para entender padrões que vai implementar depois.

---

## 📅 Dia 1: Tokens e Tokenomics

### O que estudar:
- [ ] O que é um token (vs moeda nativa)
- [ ] Token standards: SPL (Solana), ERC-20 (Ethereum)
- [ ] Tokenomics: supply, emission, vesting, utility
- [ ] Casos de uso: governance, utility, stablecoins, memecoins

### Por que estudar:
> Quase todo projeto Web3 tem um token. Entender tokenomics te ajuda a **avaliar projetos** e criar tokens para seus próprios DApps.

### Recursos:
- [CoinGecko - Tokenomics Guide](https://www.coingecko.com/learn/tokenomics)
- [Solana Tokens](https://solana.com/ecosystem/tokens)

### Tarefa prática:
1. Escolher 3 tokens da Solana (ex: JUP, RAY, BONK)
2. Pesquisar para cada:
   - Supply total e circulante
   - Para que serve o token
   - Como é distribuído
3. Criar documento comparativo

### Ferramentas:
- [CoinGecko](https://www.coingecko.com)
- [DexScreener](https://dexscreener.com/solana)
- [Solscan](https://solscan.io)

---

## 📅 Dia 2: NFTs na Solana

### O que estudar:
- [ ] O que é NFT (non-fungible token)
- [ ] Metaplex: padrão de NFT da Solana
- [ ] Metadata, URI, JSON structure
- [ ] Casos de uso: arte, gaming, identity, tickets

### Por que estudar:
> NFTs não são só arte. São **identidade digital, ingressos, itens de jogo, certificados**. Entender Metaplex é essencial para qualquer projeto NFT em Solana.

### Recursos:
- [Metaplex Docs](https://docs.metaplex.com)
- [Solana NFT Standards](https://docs.solana.com/developing/guides/nft)

### Tarefa prática:
1. Criar conta no [Magic Eden](https://magiceden.io) ou [Tensor](https://tensor.trade)
2. Explorar coleções famosas (Mad Lads, Okay Bears)
3. Analisar metadata de um NFT:
   - Imagem/URL
   - Atributos/traits
   - Creator royalties
4. (Opcional) Comprar NFT de baixo valor se quiser experiência real

### Ferramenta para inspecionar:
```
https://solscan.io/nft/<MINT_ADDRESS>
```

---

## 📅 Dia 3: DeFi - DEXs e AMMs

### O que estudar:
- [ ] O que é DeFi (Decentralized Finance)
- [ ] DEX vs CEX (Raydium vs Binance)
- [ ] AMM (Automated Market Maker)
- [ ] Liquidity pools, slippage, price impact
- [ ] Yield farming e staking

### Por que estudar:
> DeFi é o maior caso de uso de Web3. DEXs como Raydium e Jupiter são **os DApps mais usados**. Entender AMMs é fundamental para criar projetos DeFi.

### Recursos:
- [Uniswap Whitepaper (conceitos aplicam a Solana)](https://uniswap.org/whitepaper.pdf)
- [Raydium Docs](https://docs.raydium.io)
- [Jupiter Docs](https://docs.jup.ag)

### Tarefa prática:
1. Acessar [Raydium](https://raydium.io)
2. Fazer swap de SOL devnet por outro token
3. Adicionar liquidez em um pool (valores mínimos)
4. Observar:
   - Como o preço é calculado
   - O que é slippage
   - Como ganha fees de liquidez

### DEXs para explorar:
- [Raydium](https://raydium.io) - AMM principal
- [Jupiter](https://jup.ag) - Aggregator (melhor preço)
- [Orca](https://orca.so) - DEX com concentrated liquidity

---

## 📅 Dia 4: Stablecoins e Oracles

### O que estudar:
- [ ] O que são stablecoins (USDC, USDT)
- [ ] Collateralized vs Algorithmic
- [ ] Oracles: Pyth, Switchboard
- [ ] Por que oracles são críticos para DeFi

### Por que estudar:
> Stablecoins são a **base do DeFi** (pair de trading, collateral). Oracles trazem dados do mundo real (preços) para a blockchain — sem eles, DeFi não funciona.

### Recursos:
- [Pyth Network](https://pyth.network)
- [Switchboard Oracle](https://switchboard.xyz)

### Tarefa prática:
1. Identificar stablecoins na Solana (USDC, USDT)
2. Verificar pares de trading no DexScreener
3. Explorar [Pyth Price Feeds](https://pyth.network/price-feeds)
4. Entender como um smart contract lê preço de um oracle

### Exemplo de uso:
```
Contrato de lending precisa saber:
- Valor do collateral em USD
- Lê preço via Pyth Oracle
- Se collateral < threshold → liquida
```

---

## 📅 Dia 5: DApps - Como Funcionam

### O que estudar:
- [ ] Arquitetura de um DApp
- [ ] Wallet connection (wallet-adapter)
- [ ] Frontend → Wallet → Blockchain flow
- [ ] Assinatura vs Execução

### Por que estudar:
> DApps são a interface entre usuários e blockchain. Entender o flow completo te ajuda a construir UX melhor e debugar problemas.

### Recursos:
- [Solana Wallet Adapter](https://github.com/solana-labs/wallet-adapter)
- [Build a DApp](https://docs.solana.com/developing/dapps)

### Tarefa prática:
1. Conectar wallet em 3 DApps diferentes:
   - [Jupiter](https://jup.ag) - swap
   - [Marginfi](https://marginfi.com) - lending
   - [Jito](https://jito.network) - staking
2. Para cada um, anotar:
   - O que a wallet pede para assinar
   - Quais permissões são solicitadas
   - Como o DApp mostra o status da transação

### Flow típico:
```
1. Usuário clica "Connect Wallet"
2. DApp pede para assinar mensagem (autenticação)
3. Usuário clica "Swap"
4. DApp constrói transação
5. Wallet pede confirmação
6. Transação enviada → blockchain
7. DApp espera confirmação
8. UI atualiza com resultado
```

---

## 📅 Dia 6: Segurança em Web3

### O que estudar:
- [ ] Golpes comuns: rug pulls, phishing, fake airdrops
- [ ] Como identificar contratos maliciosos
- [ ] Best practices: hardware wallets, burners
- [ ] Revoke permissions e token approvals

### Por que estudar:
> Web3 é **self-custody**. Não há banco para reclamar. Entender golpes pode te salvar de **perder tudo**. Desenvolvedor Web3 precisa saber segurança.

### Recursos:
- [Revoke.cash](https://revoke.cash) - revogar permissões
- [RugDoc](https://rugdoc.io) - audit de projetos
- [Solana Security](https://docs.solana.com/developing/security)

### Tarefa prática:
1. Verificar permissões da sua wallet no [revoke.cash](https://revoke.cash/solana)
2. Identificar 3 golpes comuns em tweets de airdrop
3. Configurar wallet separada para testes (devnet) e uma para mainnet
4. Nunca usar mesma wallet para teste e holdings reais

### Regras de ouro:
- ✅ Seed phrase NUNCA digitalizada
- ✅ Wallet de teste separada da principal
- ✅ Verificar contrato antes de interagir
- ✅ Desconfiar de "airdrop grátis"
- ✅ Hardware wallet para valores altos

---

## 📅 Dia 7: Projeto da Semana 3

### 🎯 Projeto: Análise de Protocolo DeFi

Escolher **um** protocolo da lista e fazer análise completa:

**Opções:**
- [Jupiter](https://jup.ag) - DEX aggregator
- [Marginfi](https://marginfi.com) - Lending
- [Jito](https://jito.network) - Liquid staking
- [Drift Protocol](https://drift.trade) - Perpetuals
- [Kamino](https://kamino.finance) - Yield farming

### Estrutura da análise:

```markdown
# Análise: [Nome do Protocolo]

## O que faz
[Descrição em 2-3 frases]

## Tokens envolvidos
- Token de governance: sim/não, qual
- Tokens aceitos: lista
- Stablecoins: quais

## Como funciona (flow)
1. [Passo 1]
2. [Passo 2]
...

## Contratos/Programas principais
- Programa principal: [endereço]
- Programa de staking: [endereço]

## Riscos identificados
- [Risco 1]
- [Risco 2]

## UX/DX
- Pontos fortes: [...]
- Pontos fracos: [...]

## Links
- Site:
- Docs:
- GitHub:
- Twitter:
```

### Critérios de sucesso:
- [ ] Entende o propósito do protocolo
- [ ] Sabe quais tokens usa e para quê
- [ ] Consegue explicar o flow para outra pessoa
- [ ] Identificou riscos potenciais
- [ ] Documento tem 1-2 páginas

---

## 📝 Checklist Final da Semana 3

- [ ] Entende tokenomics e casos de uso
- [ ] Sabe o que é NFT e Metaplex
- [ ] Compreende AMMs e liquidity pools
- [ ] Conhece stablecoins e oracles
- [ ] Já conectou wallet em múltiplos DApps
- [ ] Sabe identificar golpes comuns
- [ ] Completou análise de protocolo

---

## 💡 Dicas

**"Muita informação, não sei por onde começar"**
> Foque em Jupiter (swap) e Raydium (liquidity) — são os mais usados.

**"Devo gastar dinheiro real?"**
> Não é necessário. Use devnet ou valores simbólicos (< $10).

**"Como sei se um protocolo é seguro?"**
> Verifique: audit report, time doxxed, tempo no mercado, TVL.

---

## 🔗 Links Úteis

- [DeFiLlama - TVL rankings](https://defillama.com/chain/Solana)
- [DexScreener - charts e tokens](https://dexscreener.com/solana)
- [Solana Floor - NFTs](https://solanafloor.com)
- [Solana Compass - analytics](https://solanacompass.com)
