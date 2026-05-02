# Money-Tracker
import { useState, useEffect } from “react”;

const fmt = n => new Intl.NumberFormat(“en-US”, { style: “currency”, currency: “USD” }).format(n);
const STORAGE_KEY = “money-transactions”;

export default function App() {
const [transactions, setTransactions] = useState([]);
const [loaded, setLoaded] = useState(false);
const [screen, setScreen] = useState(“home”); // “home” | “list”
const [input, setInput] = useState({ amount: “”, note: “”, type: null }); // type: “income”|“expense”

// Load from storage on mount
useEffect(() => {
async function load() {
try {
const result = await window.storage.get(STORAGE_KEY);
if (result?.value) setTransactions(JSON.parse(result.value));
} catch { /* first run — nothing saved yet */ }
setLoaded(true);
}
load();
}, []);

// Save to storage whenever transactions change (after initial load)
useEffect(() => {
if (!loaded) return;
window.storage.set(STORAGE_KEY, JSON.stringify(transactions)).catch(() => {});
}, [transactions, loaded]);

const totalIncome  = transactions.filter(t => t.type === “income” ).reduce((s, t) => s + t.amount, 0);
const totalExpense = transactions.filter(t => t.type === “expense”).reduce((s, t) => s + t.amount, 0);
const balance      = totalIncome - totalExpense;

function addIncome()  { openSheet(“income”);  }
function addExpense() { openSheet(“expense”); }
function openSheet(type) { setInput({ amount: “”, note: “”, type }); }
function closeSheet()    { setInput({ amount: “”, note: “”, type: null }); }

function confirmAdd() {
const amt = parseFloat(input.amount);
if (!amt || isNaN(amt) || amt <= 0) return;
setTransactions(prev => [
{ id: Date.now(), type: input.type, amount: amt, note: input.note.trim() || “—”, date: new Date().toLocaleDateString(“en-US”, { month: “short”, day: “numeric” }) },
…prev,
]);
closeSheet();
}

function deleteTransaction(id) {
setTransactions(prev => prev.filter(t => t.id !== id));
}

if (!loaded) return null;

const isIncome  = input.type === “income”;
const isExpense = input.type === “expense”;
const accent    = isIncome ? “#16a34a” : “#dc2626”;

return (
<div style={{ minHeight: “100vh”, background: “#fafaf8”, fontFamily: “‘Instrument Sans’, ‘Georgia’, serif”, color: “#1a1a1a” }}>
<style>{`@import url('https://fonts.googleapis.com/css2?family=Instrument+Sans:wght@400;500;600;700&family=Instrument+Serif:ital@0;1&display=swap'); * { box-sizing: border-box; margin: 0; padding: 0; } button { cursor: pointer; font-family: inherit; } input  { font-family: inherit; outline: none; } .row:active { background: #f0efec; }`}</style>

```
  {/* ── HOME SCREEN ── */}
  {screen === "home" && (
    <div style={{ maxWidth: 390, margin: "0 auto", padding: "0 0 40px" }}>

      {/* Balance */}
      <div style={{ padding: "64px 28px 48px", textAlign: "center" }}>
        <div style={{ fontSize: 13, fontWeight: 600, letterSpacing: 2, textTransform: "uppercase", color: "#9ca3af", marginBottom: 12 }}>Balance</div>
        <div style={{ fontSize: 56, fontWeight: 700, fontFamily: "'Instrument Serif', serif", letterSpacing: -2, color: balance < 0 ? "#dc2626" : "#111" }}>
          {fmt(balance)}
        </div>
        <div style={{ display: "flex", justifyContent: "center", gap: 28, marginTop: 20 }}>
          <span style={{ fontSize: 14, color: "#16a34a" }}>↑ {fmt(totalIncome)}</span>
          <span style={{ fontSize: 14, color: "#9ca3af" }}>·</span>
          <span style={{ fontSize: 14, color: "#dc2626" }}>↓ {fmt(totalExpense)}</span>
        </div>
      </div>

      {/* + / − Buttons */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, padding: "0 20px 24px" }}>
        <button onClick={addIncome} style={{ padding: "18px 0", borderRadius: 14, border: "none", background: "#16a34a", color: "white", fontSize: 22, fontWeight: 700 }}>+</button>
        <button onClick={addExpense} style={{ padding: "18px 0", borderRadius: 14, border: "none", background: "#dc2626", color: "white", fontSize: 22, fontWeight: 700 }}>−</button>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, padding: "0 20px" }}>
        <div style={{ textAlign: "center", fontSize: 12, fontWeight: 600, color: "#9ca3af", letterSpacing: 1, textTransform: "uppercase" }}>Income</div>
        <div style={{ textAlign: "center", fontSize: 12, fontWeight: 600, color: "#9ca3af", letterSpacing: 1, textTransform: "uppercase" }}>Expense</div>
      </div>

      {/* History link */}
      {transactions.length > 0 && (
        <button onClick={() => setScreen("list")} style={{ display: "block", margin: "40px auto 0", background: "none", border: "1px solid #e5e4e0", borderRadius: 10, padding: "10px 24px", fontSize: 13, color: "#6b7280", fontWeight: 500 }}>
          View {transactions.length} transaction{transactions.length !== 1 ? "s" : ""} →
        </button>
      )}
    </div>
  )}

  {/* ── LIST SCREEN ── */}
  {screen === "list" && (
    <div style={{ maxWidth: 390, margin: "0 auto" }}>
      <div style={{ display: "flex", alignItems: "center", padding: "20px 20px 12px", gap: 12 }}>
        <button onClick={() => setScreen("home")} style={{ background: "none", border: "none", fontSize: 22, color: "#6b7280", padding: "4px 8px 4px 0" }}>←</button>
        <div style={{ fontFamily: "'Instrument Serif', serif", fontSize: 22, fontWeight: 400 }}>Transactions</div>
      </div>

      {transactions.length === 0 && (
        <div style={{ textAlign: "center", color: "#9ca3af", padding: "80px 20px", fontSize: 15 }}>Nothing yet.</div>
      )}

      <div>
        {transactions.map(t => (
          <div key={t.id} className="row" style={{ display: "flex", alignItems: "center", padding: "14px 20px", borderBottom: "1px solid #f0efec", transition: "background .1s" }}>
            <div style={{ width: 28, height: 28, borderRadius: "50%", background: t.type === "income" ? "#dcfce7" : "#fee2e2", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 14, marginRight: 12, flexShrink: 0 }}>
              {t.type === "income" ? "↑" : "↓"}
            </div>
            <div style={{ flex: 1, minWidth: 0 }}>
              <div style={{ fontSize: 14, fontWeight: 500, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{t.note}</div>
              <div style={{ fontSize: 12, color: "#9ca3af", marginTop: 1 }}>{t.date}</div>
            </div>
            <div style={{ fontWeight: 700, fontSize: 15, color: t.type === "income" ? "#16a34a" : "#dc2626", marginRight: 12 }}>
              {t.type === "income" ? "+" : "−"}{fmt(t.amount)}
            </div>
            <button onClick={() => deleteTransaction(t.id)} style={{ background: "none", border: "none", color: "#d1d5db", fontSize: 16, padding: "4px", lineHeight: 1 }}>✕</button>
          </div>
        ))}
      </div>
    </div>
  )}

  {/* ── BOTTOM SHEET ── */}
  {input.type && (
    <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,.4)", zIndex: 50, display: "flex", alignItems: "flex-end" }} onClick={e => e.target === e.currentTarget && closeSheet()}>
      <div style={{ background: "#fff", borderRadius: "20px 20px 0 0", padding: "28px 20px 48px", width: "100%", maxWidth: 390, margin: "0 auto" }}>
        <div style={{ fontSize: 18, fontFamily: "'Instrument Serif', serif", marginBottom: 20, color: accent }}>
          {isIncome ? "Add Income" : "Add Expense"}
        </div>

        <input
          autoFocus
          type="number"
          inputMode="decimal"
          placeholder="0.00"
          value={input.amount}
          onChange={e => setInput(f => ({ ...f, amount: e.target.value }))}
          onKeyDown={e => e.key === "Enter" && confirmAdd()}
          style={{ width: "100%", fontSize: 36, fontWeight: 700, border: "none", borderBottom: `2px solid ${accent}`, padding: "8px 0 10px", marginBottom: 16, color: "#111", background: "transparent" }}
        />

        <input
          type="text"
          placeholder="Note"
          value={input.note}
          onChange={e => setInput(f => ({ ...f, note: e.target.value }))}
          onKeyDown={e => e.key === "Enter" && confirmAdd()}
          style={{ width: "100%", fontSize: 16, border: "none", borderBottom: "1px solid #e5e4e0", padding: "8px 0 10px", marginBottom: 24, color: "#374151", background: "transparent" }}
        />

        <button onClick={confirmAdd} style={{ width: "100%", padding: "16px", borderRadius: 12, border: "none", background: accent, color: "white", fontSize: 16, fontWeight: 700 }}>
          Save
        </button>
      </div>
    </div>
  )}
</div>
```

);
}