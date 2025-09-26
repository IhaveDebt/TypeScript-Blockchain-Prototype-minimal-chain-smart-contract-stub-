/**
 * Mini Blockchain Prototype (minichain.ts)
 *
 * - Very small, educational blockchain: blocks, PoW stub, simple contract registry.
 * - Use for demos only.
 *
 * Usage:
 *  ts-node src/minichain.ts run
 */
import crypto from 'crypto';

type Tx = { from: string; to: string; value: number; data?: any };
type Block = { index: number; prevHash: string; timestamp: number; nonce: number; txs: Tx[]; hash?: string };

function hashBlock(b: Block) {
  const str = JSON.stringify({ index: b.index, prevHash: b.prevHash, timestamp: b.timestamp, nonce: b.nonce, txs: b.txs });
  return crypto.createHash('sha256').update(str).digest('hex');
}

class MiniChain {
  chain: Block[] = [];
  mempool: Tx[] = [];
  contracts: Record<string, any> = {};

  constructor() {
    this.chain.push(this.genesis());
  }
  genesis(): Block {
    const b: Block = { index: 0, prevHash: '0', timestamp: Date.now(), nonce: 0, txs: [] };
    b.hash = hashBlock(b);
    return b;
  }
  newTx(tx: Tx) { this.mempool.push(tx); }
  deployContract(name: string, code: string) { this.contracts[name] = { code, deployedAt: Date.now() }; }
  mine(difficulty = 2) {
    const prev = this.chain[this.chain.length - 1];
    const block: Block = { index: prev.index + 1, prevHash: prev.hash || '', timestamp: Date.now(), nonce: 0, txs: this.mempool.splice(0) };
    while (true) {
      block.hash = hashBlock(block);
      if (block.hash.startsWith('0'.repeat(difficulty))) break;
      block.nonce++;
    }
    this.chain.push(block);
    console.log('Mined block', block.index, 'hash', block.hash);
    return block;
  }
  validate() {
    for (let i=1;i<this.chain.length;i++){
      const b = this.chain[i], p = this.chain[i-1];
      if (b.prevHash !== p.hash) return false;
      if (hashBlock(b) !== b.hash) return false;
    }
    return true;
  }
}

async function demo() {
  const c = new MiniChain();
  c.newTx({ from: 'alice', to: 'bob', value: 10 });
  c.newTx({ from: 'bob', to: 'carol', value: 3 });
  c.deployContract('token', 'code: simple token stub');
  c.mine(3);
  c.newTx({ from: 'alice', to: 'token', value: 0, data: { call: 'mint', args: [ 'alice', 100 ] } });
  c.mine(3);
  console.log('Chain valid?', c.validate());
  console.log('Contracts:', c.contracts);
}

if (require.main === module) demo();
