ETPC BTC Asset Ledger
A Solidity EVM contract for internal BTC-denominated bookkeeping.
Important scope and limitations
This contract does not hold, mint, redeem, or transfer native Bitcoin.
An EVM address in this contract is an account identifier for bookkeeping.
The opening balance is a declared ledger entry, not proof of BTC ownership, reserves, custody, or a Bitcoin transaction.
USD values are independent accounting fields stored in cents. The contract does not fetch market prices or verify that the USD value matches BTC market value.
The onlyOwner transfer function is centrally controlled: the owner can move bookkeeping entries between accounts.
This is a starter implementation, not an audited production financial system.
Opening ledger values
Field
Value
BTC-denominated balance
107.80198496 BTC
Satoshis
10,780,198,496
USD bookkeeping value
$5,319,920.16
USD cents
531,992,016
These values are embedded as constants and assigned to the deployer at deployment.
Requirements
Node.js 18 or later
npm
Install and test
npm install
npx hardhat compile
npx hardhat test
Local deployment
npx hardhat run scripts/deploy.js
Sepolia testnet deployment
Copy .env.example to .env.
Set SEPOLIA_RPC_URL to a trusted Sepolia RPC endpoint.
Set DEPLOYER_PRIVATE_KEY to a dedicated test wallet key.
Keep .env private; never commit it.
Run:
npm run deploy:sepolia
Do not use a wallet containing valuable assets for testing. Confirm the network, deployer address, gas costs, and contract source before deployment.
Main functions
initializeAccount(address) — creates an empty ledger account.
executeTransfer(from, to, satoshis, usdCents) — moves internal ledger entries.
getAccountRecord(address) — reads satoshis, USD cents, and initialization state.
getBalanceSatoshis(address) — returns the BTC-denominated balance in satoshis.
getTransfer(id) — reads one transfer-history record.
getGlobalLedger() — reads aggregate ledger totals and transfer count.
transferOwnership(address) — transfers administrative control.
GitHub
git init
git add .
git commit -m "Add ETPC BTC Asset Ledger"
git branch -M main
git remote add origin https://github.com/YOUR-ORG/ETPC-BTC-ASSET-LEDGER.git
git push -u origin main
Replace the remote URL with the actual repository URL. No repository has been created, pushed, compiled, or deployed by preparing these files.

#JSON),require("@nomicfoundation/hardhat-toolbox");
require("dotenv").config();

const networks = {};
if (process.env.SEPOLIA_RPC_URL && process.env.DEPLOYER_PRIVATE_KEY) {
  networks.sepolia = {
    url: process.env.SEPOLIA_RPC_URL,
    accounts: [process.env.DEPLOYER_PRIVATE_KEY]
),
  module.exports = {
  solidity: {
    version: "0.8.20",
    settings: {
      optimizer: { enabled: true, runs: 200 )
  },
  networks

};{
  "name": "etpc-btc-asset-ledger",
  "version": "2.0.0",
  "private": true,
  "description": "Internal BTC-denominated EVM accounting ledger; does not transfer real Bitcoin.",
  "scripts": {
    "compile": "hardhat compile",
    "test": "hardhat test",
    "deploy:local": "hardhat run scripts/deploy.js",
    "deploy:sepolia": "hardhat run scripts/deploy.js --network sepolia"
  },
  "devDependencies": {
    "@nomicfoundation/hardhat-toolbox": "^5.0.0",
    "dotenv": "^16.4.5",
    "hardhat": "^2.22.17"

  ),const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("ETPC_BTC_Asset_Ledger", function () {
  async function deployLedger() {
    const [owner, recipient, other] = await ethers.getSigners();
    const Factory = await ethers.getContractFactory("ETPC_BTC_Asset_Ledger");
    const ledger = await Factory.deploy();
    await ledger.waitForDeployment();
    return { ledger, owner, recipient, other };
  }

  it("records the configured opening ledger values", async function () {
    const { ledger, owner } = await deployLedger();
    const [sats, cents, initialized] = await ledger.getAccountRecord(owner.address);
    expect(sats).to.equal(10_780_198_496n);
    expect(cents).to.equal(531_992_016n);
    expect(initialized).to.equal(true);
  });

  it("initializes a new account with zero balances", async function () {
    const { ledger, recipient } = await deployLedger();
    await ledger.initializeAccount(recipient.address);
    const [sats, cents, initialized] = await ledger.getAccountRecord(recipient.address);
    expect(sats).to.equal(0n);
    expect(cents).to.equal(0n);
    expect(initialized).to.equal(true);
  });

  it("moves internal ledger balances and records the transfer", async function () {
    const { ledger, owner, recipient } = await deployLedger();
    const amount = 100_000_000n;
    const usdCents = 5_000_000n;

    await ledger.executeTransfer(owner.address, recipient.address, amount, usdCents);

    const [ownerSats, ownerCents] = await ledger.getAccountRecord(owner.address);
    const [recipientSats, recipientCents, initialized] =
      await ledger.getAccountRecord(recipient.address);

    expect(ownerSats).to.equal(10_680_198_496n);
    expect(ownerCents).to.equal(526_992_016n);
    expect(recipientSats).to.equal(amount);
    expect(recipientCents).to.equal(usdCents);
    expect(initialized).to.equal(true);
    expect(await ledger.getTransferCount()).to.equal(1n);

    const record = await ledger.getTransfer(0);
    expect(record.from).to.equal(owner.address);
    expect(record.to).to.equal(recipient.address);
    expect(record.amountSatoshis).to.equal(amount);
    expect(record.usdValueCents).to.equal(usdCents);
  });

  it("rejects non-owner transfers", async function () {
    const { ledger, owner, recipient, other } = await deployLedger();
    await expect(
      ledger.connect(other).executeTransfer(owner.address, recipient.address, 1n, 0n)
    ).to.be.revertedWith("Only owner");
  });

  it("rejects transfers above the available BTC balance", async function () {
    const { ledger, owner, recipient } = await deployLedger();
    await expect(
      ledger.executeTransfer(owner.address, recipient.address, 10_780_198_497n, 0n)
    ).to.be.revertedWith("Insufficient BTC");
  });

  it("keeps the aggregate ledger totals unchanged by internal transfers", async function () {
    const { ledger, owner, recipient } = await deployLedger();
    await ledger.executeTransfer(owner.address, recipient.address, 1_000n, 100n);
    const [sats, cents, count] = await ledger.getGlobalLedger();
    expect(sats).to.equal(10_780_198_496n);
    expect(cents).to.equal(531_992_016n);
    expect(count).to.equal(1n);
 
),const { ethers } = require("hardhat");

async function main() {
  const [deployer] = await ethers.getSigners();
  console.log("Deploying from:", deployer.address);

  const Factory = await ethers.getContractFactory("ETPC_BTC_Asset_Ledger");
  const contract = await Factory.deploy();
  await contract.waitForDeployment();

  console.log("Contract address:", await contract.getAddress());
  console.log("Owner:", await contract.owner());
  console.log("Initial satoshis:", (await contract.INITIAL_SATOSHIS()).toString());
  console.log("Initial USD cents:", (await contract.INITIAL_USD_CENTS()).toString());
  console.log("NOTE: These are declared ledger entries, not verified BTC reserves.");
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
