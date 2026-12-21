[index.html](https://github.com/user-attachments/files/36672204/index.html)
<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="utf-8">
<title>Väder, buss och tåg – Uppsala</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{--bg:#f4f6f8;--card:#fff;--text:#14202b;--muted:#5b6b7a;--line:#e2e8ee;--accent:#0b5cad;--ok:#17703a;--okbg:#e3f5ea;--warn:#a15c00;--warnbg:#fff1d6;--bad:#b3261e;--badbg:#fde7e5;color-scheme:light dark}
@media (prefers-color-scheme:dark){:root{--bg:#0f161d;--card:#18222c;--text:#eaf0f5;--muted:#9bacbb;--line:#2a3846;--accent:#6db1ff;--ok:#6fd49a;--okbg:#14301f;--warn:#f2b45a;--warnbg:#3a2b0d;--bad:#ff8f87;--badbg:#3d1815}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.4 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
main{max-width:720px;margin:0 auto;padding:12px;display:grid;gap:12px}
section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px}
h2{margin:0 0 10px;font-size:1.05rem;display:flex;justify-content:space-between;align-items:baseline;gap:8px}
h2 small{font-weight:400;color:var(--muted);font-size:.8rem}
ul{list-style:none;margin:0;padding:0}
li{display:flex;align-items:center;gap:12px;padding:10px 0;border-top:1px solid var(--line)}
li:first-child{border-top:0}
.badge{min-width:44px;text-align:center;padding:6px 8px;border-radius:8px;background:var(--accent);color:#fff;font-weight:700}
@media (prefers-color-scheme:dark){.badge{color:#06121f}}
.grow{flex:1;min-width:0}
.dest{font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.sub{color:var(--muted);font-size:.85rem}
.min{font-size:1.7rem;font-weight:700;text-align:right;min-width:72px;font-variant-numeric:tabular-nums}
.min span{font-size:.85rem;font-weight:400;color:var(--muted)}
.time{font-size:1.4rem;font-weight:700;font-variant-numeric:tabular-nums;text-align:right}
.late{color:var(--warn)} .cancel{color:var(--bad);text-decoration:line-through}
.tag{font-size:.75rem;font-weight:700;padding:2px 7px;border-radius:6px;border:1px solid var(--line)}
.tag.sj{color:var(--bad)} .tag.mt{color:var(--accent)}
.status{padding:10px 12px;border-radius:10px;font-weight:600}
.ok{background:var(--okbg);color:var(--ok)} .warn{background:var(--warnbg);color:var(--warn)}
.msg{padding:10px 0;border-top:1px solid var(--line)} .msg:first-of-type{border-top:0}
.err{color:var(--bad);font-size:.9rem;margin-top:8px}
table.w{width:100%;border-collapse:collapse}
table.w th{text-align:left;color:var(--muted);font-size:.75rem;font-weight:600;padding:0 4px 6px}
table.w td{padding:7px 4px;border-top:1px solid var(--line);vertical-align:middle}
table.w th.n,table.w td.n{text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
table.w td.tm{font-weight:700;font-variant-numeric:tabular-nums;white-space:nowrap}
.wx{display:flex;align-items:center;gap:8px}
.ico{font-size:1.5rem;line-height:1}
.temp{font-size:1.2rem;font-weight:700}
footer{color:var(--muted);font-size:.8rem;text-align:center;padding:4px 0 16px}
a{color:var(--accent)}
</style>
</head>
<body>
<main>
  <section aria-labelledby="h-wx">
    <h2 id="h-wx">Väder i Uppsala <small id="u-wx" aria-live="polite"></small></h2>
    <table class="w">
      <thead><tr><th>Tid</th><th>Väder</th><th class="n">Nederbörd</th><th class="n">Vind (by)</th></tr></thead>
      <tbody id="wx"><tr><td colspan="4" class="sub">Laddar…</td></tr></tbody>
    </table>
    <div id="e-wx" class="err" role="alert"></div>
  </section>

  <section aria-labelledby="h-bus">
    <h2 id="h-bus">Buss mot stan från Svartbäckens vårdcentral <small id="u-bus" aria-live="polite"></small></h2>
    <ul id="bus" aria-live="polite"><li class="sub">Laddar…</li></ul>
    <div id="e-bus" class="err" role="alert"></div>
  </section>

  <section aria-labelledby="h-dis">
    <h2 id="h-dis">Störningar Uppsala–Stockholm <small id="u-dis"></small></h2>
    <div id="dis" aria-live="polite"><div class="status ok">Laddar…</div></div>
    <div id="e-dis" class="err" role="alert"></div>
  </section>

  <section aria-labelledby="h-tr">
    <h2 id="h-tr">Tåg Uppsala C → Stockholm C <small id="u-tr"></small></h2>
    <ul id="tr" aria-live="polite"><li class="sub">Laddar…</li></ul>
    <div id="e-tr" class="err" role="alert"></div>
  </section>
</main>
<footer>Data från <a href="https://www.trafiklab.se" target="_blank" rel="noopener">Trafiklab.se</a>, Trafikverket och <a href="https://www.smhi.se" target="_blank" rel="noopener">SMHI</a>.</footer>

<script>
const API = "https://svartbacken.markus-l-uppsala.workers.dev";

const $ = id => document.getElementById(id);
const esc = s => String(s ?? "").replace(/[&<>"]/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const clock = () => new Date().toLocaleTimeString("sv-SE");
const fmt = (v, dec) => v == null ? "–" : Number(v).toLocaleString("sv-SE", {minimumFractionDigits: dec, maximumFractionDigits: dec});

async function load(path, key, render) {
  try {
    const r = await fetch(API + path, { cache: "no-store" });
    const d = await r.json();
    if (!r.ok || d.error) throw new Error(d.error || r.status);
    render(d);
    $("u-" + key).textContent = "Uppdaterad " + clock();
    $("e-" + key).textContent = "";
  } catch (e) {
    const last = $("u-" + key).textContent;
    $("e-" + key).textContent = "Kunde inte hämta data just nu" + (last ? " (" + last.toLowerCase() + ")" : "") + ". Försöker igen…";
  }
}

const renderWx = d => {
  $("wx").innerHTML = d.rows.length ? d.rows.map((r, i) => `
    <tr>
      <td class="tm">${esc(r.time)}</td>
      <td><div class="wx"><span class="ico" aria-hidden="true">${r.icon}</span>
        <div><span class="temp">${fmt(r.temp, 0)}°</span><div class="sub">${esc(r.text)}</div></div></div></td>
      <td class="n">${r.precip > 0 ? fmt(r.precip, 1) + " mm/h" : "–"}</td>
      <td class="n">${fmt(r.wind, 0)} <span class="sub">(${fmt(r.gust, 0)})</span> m/s</td>
    </tr>`).join("") : '<tr><td colspan="4" class="sub">Ingen prognos just nu.</td></tr>';
};

const renderBus = d => {
  $("bus").innerHTML = d.buses.length ? d.buses.map(b => `
    <li>
      <div class="badge" aria-label="Linje ${esc(b.line)}">${esc(b.line)}</div>
      <div class="grow">
        <div class="dest ${b.canceled ? "cancel" : ""}">${esc(b.direction)}</div>
        <div class="sub">Avgår ${esc(b.time)}${b.delayMin > 0 ? ` · <span class="late">${b.delayMin} min sen</span>` : ""}${b.live ? "" : " · tidtabell"}${b.canceled ? " · INSTÄLLD" : ""}</div>
      </div>
      <div class="min">${b.minutes < 1 ? "Nu" : b.minutes + " <span>min</span>"}</div>
    </li>`).join("") : '<li class="sub">Inga avgångar den närmaste timmen.</li>';
};

const renderTrains = d => {
  $("tr").innerHTML = d.trains.length ? d.trains.map(t => {
    const mt = t.operator === "Mälartåg";
    return `<li>
      <div class="grow">
        <div><span class="tag ${mt ? "mt" : "sj"}">${esc(t.operator)}</span> <span class="sub">Tåg ${esc(t.id)}${t.track ? " · spår " + esc(t.track) : ""}</span></div>
        <div class="sub">${t.canceled ? '<b class="cancel" style="text-decoration:none">INSTÄLLT</b>' : t.estimated ? `<span class="late">Ny tid ${esc(t.estimated)} (${t.delayMin > 0 ? "+" : ""}${t.delayMin} min)</span>` : "I tid"}</div>
      </div>
      <div class="time ${t.canceled ? "cancel" : t.estimated ? "late" : ""}">${esc(t.planned)}</div>
    </li>`;
  }).join("") : '<li class="sub">Inga avgångar hittades.</li>';
};

const renderDis = d => {
  $("dis").innerHTML = d.items.length
    ? '<div class="status warn">Det finns störningar på sträckan</div>' + d.items.map(m =>
        `<div class="msg"><b>${esc(m.title)}</b><div>${esc(m.text)}</div><div class="sub">${m.updated ? "Uppdaterad " + esc(m.updated) : ""}</div></div>`).join("")
    : '<div class="status ok">Inga kända störningar</div>';
};

const tick = () => {
  load("/weather", "wx", renderWx);
  load("/buses", "bus", renderBus);
  load("/trains", "tr", renderTrains);
  load("/disruptions", "dis", renderDis);
};
let n = 0;
tick();
setInterval(() => {
  n++;
  load("/buses", "bus", renderBus);
  if (n % 4 === 0) load("/trains", "tr", renderTrains);
  if (n % 8 === 0) load("/disruptions", "dis", renderDis);
  if (n % 40 === 0) load("/weather", "wx", renderWx);
}, 15000);
document.addEventListener("visibilitychange", () => { if (!document.hidden) tick(); });
</script>
</body>
</html>
