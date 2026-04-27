// SWORD Rewards Telegram Bot
// Watches a Sui wallet for outgoing $SWORD transfers and posts them to Telegram.
//
// Required env vars:
//   TELEGRAM_BOT_TOKEN  - from @BotFather
//
// Optional env vars (defaults shown):
//   TELEGRAM_CHAT_ID    = "@swordsui"
//   WATCHED_WALLET      = "0x7576805e80d42679a1bdb55933710f0e4226e8b21c71e2029974916c94843f6a"
//   POLL_INTERVAL_MS    = 30000
//   BOT_LINK            = "https://t.me/Swordkombot"

import { readFile } from "node:fs/promises";
import path from "node:path";
import { fileURLToPath } from "node:url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

// ---------- Config ----------
const SUI_RPC_URL = "https://fullnode.mainnet.sui.io:443";
const SWORD_COIN_TYPE =
  "0x89a87e33c337f5093a78bb1e9451a62d9b29c791c8fa639ba032f398d1a513cc::sword::SWORD";
const SWORD_DECIMALS = 6;

const WATCHED_WALLET =
  process.env.WATCHED_WALLET ||
  "0x7576805e80d42679a1bdb55933710f0e4226e8b21c71e2029974916c94843f6a";
const TELEGRAM_CHAT_ID = process.env.TELEGRAM_CHAT_ID || "@swordsui";
const POLL_INTERVAL_MS = Number(process.env.POLL_INTERVAL_MS || 30_000);
const BOT_LINK = process.env.BOT_LINK || "https://t.me/Swordkombot";
const REWARDS_IMAGE_PATH = path.join(__dirname, "assets", "rewards-claimed.jpg");

const TELEGRAM_BOT_TOKEN = process.env.TELEGRAM_BOT_TOKEN;
if (!TELEGRAM_BOT_TOKEN) {
  console.error("ERROR: TELEGRAM_BOT_TOKEN environment variable is required.");
  process.exit(1);
}

// ---------- Telegram ----------
const TELEGRAM_API_BASE = "https://api.telegram.org";

async function sendTelegramPhoto({ chatId, photo, filename, caption, parseMode }) {
  const url = `${TELEGRAM_API_BASE}/bot${TELEGRAM_BOT_TOKEN}/sendPhoto`;
  const form = new FormData();
  form.append("chat_id", chatId);
  if (caption) form.append("caption", caption);
  if (parseMode) form.append("parse_mode", parseMode);
  const blob = new Blob([new Uint8Array(photo)], { type: "image/jpeg" });
  form.append("photo", blob, filename || "image.jpg");

  const res = await fetch(url, { method: "POST", body: form });
  if (!res.ok) {
    const errText = await res.text().catch(() => "<no body>");
    throw new Error(`Telegram API error ${res.status}: ${errText}`);
  }
}

// ---------- Sui RPC ----------
async function rpcCall(method, params) {
  const res = await fetch(SUI_RPC_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ jsonrpc: "2.0", id: 1, method, params }),
  });
  if (!res.ok) throw new Error(`Sui RPC HTTP ${res.status}`);
  const json = await res.json();
  if (json.error) throw new Error(`Sui RPC error ${json.error.code}: ${json.error.message}`);
  return json.result;
}

async function fetchTxsFromWallet(cursor, limit) {
  return rpcCall("suix_queryTransactionBlocks", [
    {
      filter: { FromAddress: WATCHED_WALLET },
      options: {
        showBalanceChanges: true,
        showInput: false,
        showEvents: false,
        showEffects: false,
      },
    },
    cursor,
    limit,
    true, // descending — newest first
  ]);
}

// ---------- Helpers ----------
function getOwnerAddress(owner) {
  if (!owner || typeof owner === "string") return null;
  return owner.AddressOwner || null;
}

function formatTokenAmount(rawAmount, decimals) {
  const negative = rawAmount < 0n;
  const abs = negative ? -rawAmount : rawAmount;
  const divisor = 10n ** BigInt(decimals);
  const whole = abs / divisor;
  const frac = abs % divisor;
  const wholeStr = whole.toLocaleString("en-US");
  if (frac === 0n) return `${negative ? "-" : ""}${wholeStr}`;
  let fracStr = frac.toString().padStart(decimals, "0").replace(/0+$/, "");
  if (fracStr.length === 0) return `${negative ? "-" : ""}${wholeStr}`;
  return `${negative ? "-" : ""}${wholeStr}.${fracStr}`;
}

function shortAddr(addr) {
  if (addr.length <= 14) return addr;
  return `${addr.slice(0, 8)}...${addr.slice(-6)}`;
}

function escapeMarkdown(s) {
  return s.replace(/([_*`\[])/g, "\\$1");
}

function extractSwordRewards(tx) {
  const out = [];
  if (!tx.balanceChanges) return out;
  for (const ch of tx.balanceChanges) {
    if (ch.coinType !== SWORD_COIN_TYPE) continue;
    const recipient = getOwnerAddress(ch.owner);
    if (!recipient) continue;
    if (recipient === WATCHED_WALLET) continue;
    let amt;
    try {
      amt = BigInt(ch.amount);
    } catch {
      continue;
    }
    if (amt <= 0n) continue;
    out.push({ recipient, amount: amt });
  }
  return out;
}

let cachedImage = null;
async function loadRewardsImage() {
  if (cachedImage) return cachedImage;
  cachedImage = await readFile(REWARDS_IMAGE_PATH);
  return cachedImage;
}

async function postRewardMessage(transfer, txDigest) {
  const amountStr = formatTokenAmount(transfer.amount, SWORD_DECIMALS);
  const recipientShort = shortAddr(transfer.recipient);
  const txUrl = `https://suiscan.xyz/mainnet/tx/${txDigest}`;
  const walletUrl = `https://suiscan.xyz/mainnet/account/${transfer.recipient}`;

  const caption =
    `🗡️ *REWARDS CLAIMED* 🗡️\n` +
    `\n` +
    `💰 *${escapeMarkdown(amountStr)} $SWORD*\n` +
    `\n` +
    `👛 Wallet: [${escapeMarkdown(recipientShort)}](${walletUrl})\n` +
    `🔗 [View on SuiScan](${txUrl})\n` +
    `\n` +
    `⚔️ [Click & Earn](${BOT_LINK}) — @Swordkombot`;

  const photo = await loadRewardsImage();
  await sendTelegramPhoto({
    chatId: TELEGRAM_CHAT_ID,
    photo,
    filename: "rewards-claimed.jpg",
    caption,
    parseMode: "Markdown",
  });
}

// ---------- Polling loop ----------
let lastSeenDigest = null;

async function processNewTransactions() {
  const newTxs = [];
  let cursor = null;
  const PAGE = 20;
  const MAX_PAGES = 5;

  outer: for (let page = 0; page < MAX_PAGES; page++) {
    const result = await fetchTxsFromWallet(cursor, PAGE);
    if (!result?.data || result.data.length === 0) break;
    for (const tx of result.data) {
      if (tx.digest === lastSeenDigest) break outer;
      newTxs.push(tx);
    }
    if (!result.hasNextPage || !result.nextCursor) break;
    cursor = result.nextCursor;
  }

  if (newTxs.length === 0) return;
  newTxs.reverse();

  for (const tx of newTxs) {
    const transfers = extractSwordRewards(tx);
    for (const t of transfers) {
      try {
        await postRewardMessage(t, tx.digest);
        console.log(
          `[${new Date().toISOString()}] Posted reward: ${formatTokenAmount(
            t.amount,
            SWORD_DECIMALS,
          )} SWORD -> ${t.recipient} (tx ${tx.digest})`,
        );
      } catch (err) {
        console.error(
          `[${new Date().toISOString()}] Failed to post reward (tx ${tx.digest}):`,
          err.message,
        );
      }
    }
    lastSeenDigest = tx.digest;
  }
}

async function pollOnce() {
  try {
    await processNewTransactions();
  } catch (err) {
    console.error(`[${new Date().toISOString()}] Poll failed:`, err.message);
  }
}

async function main() {
  console.log(
    `[${new Date().toISOString()}] SWORD Rewards Bot starting...\n` +
      `  watched wallet : ${WATCHED_WALLET}\n` +
      `  telegram chat  : ${TELEGRAM_CHAT_ID}\n` +
      `  poll interval  : ${POLL_INTERVAL_MS}ms`,
  );

  // Mark the most recent tx as already seen so we only post NEW rewards.
  try {
    const initial = await fetchTxsFromWallet(null, 1);
    const first = initial?.data?.[0];
    if (first) {
      lastSeenDigest = first.digest;
      console.log(
        `[${new Date().toISOString()}] Initialized at digest ${lastSeenDigest}`,
      );
    } else {
      console.log(
        `[${new Date().toISOString()}] No prior transactions; will post the first new one.`,
      );
    }
  } catch (err) {
    console.error(
      `[${new Date().toISOString()}] Init failed; will retry on first poll:`,
      err.message,
    );
  }

  setInterval(pollOnce, POLL_INTERVAL_MS);
}

main().catch((err) => {
  console.error("Fatal error:", err);
  process.exit(1);
});
