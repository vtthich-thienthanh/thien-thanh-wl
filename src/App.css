import React, { useMemo, useState } from "react";

const Card = ({ className = "", children }) => <div className={`card ${className}`}>{children}</div>;
const CardContent = ({ className = "", children }) => <div className={className}>{children}</div>;
const Button = ({ className = "", variant, size, children, ...props }) => (
  <button className={`btn ${variant === "outline" ? "btn-outline" : ""} ${variant === "ghost" ? "btn-ghost" : ""} ${size === "icon" ? "btn-icon" : ""} ${className}`} {...props}>{children}</button>
);
const Input = ({ className = "", ...props }) => <input className={`input ${className}`} {...props} />;

const STORAGE_KEY = "wl_timesheet_v2_rows";
const SETTING_KEY = "wl_timesheet_v2_settings";

function toMinutes(time) {
  if (!time) return null;
  const [h, m] = time.split(":").map(Number);
  if (Number.isNaN(h) || Number.isNaN(m)) return null;
  return h * 60 + m;
}

function fmtHours(value) {
  return Number(value || 0).toFixed(2).replace(".", ",");
}

function fmtMoney(value) {
  return Number(value || 0).toFixed(2).replace(".", ",") + " €";
}

function getWeekday(dateString) {
  if (!dateString) return "";
  const d = new Date(dateString + "T12:00:00");
  return ["CN", "T2", "T3", "T4", "T5", "T6", "T7"][d.getDay()];
}

function isSunday(dateString) {
  if (!dateString) return false;
  return new Date(dateString + "T12:00:00").getDay() === 0;
}

function calcRow(row) {
  const start = toMinutes(row.start);
  const end = toMinutes(row.end);
  if (start === null || end === null || end <= start || row.skip) {
    return { total: 0, breakH: 0, work: 0, ot: 0, otBonus: 0, paid: 0 };
  }

  const totalMin = end - start;
  const breakMin = Number(row.breakMin || 60);
  const workMin = Math.max(totalMin - breakMin, 0);

  const sixAM = 6 * 60;
  const otMinRaw = Math.max(Math.min(end, sixAM) - start, 0);
  const otMin = Math.min(otMinRaw, workMin);

  const total = totalMin / 60;
  const breakH = breakMin / 60;
  const work = workMin / 60;
  const ot = otMin / 60;
  const otBonus = ot * 0.25;
  const paid = work + otBonus;

  return { total, breakH, work, ot, otBonus, paid };
}

function downloadCSV(rows, settings, totals, grandTotal) {
  const header = ["Ngay", "Thu", "Gio vao", "Gio ra", "Nghi phut", "Gio thuc", "Tang ca truoc 6h", "OT 25%", "Gio huong luong", "Ghi chu"];
  const body = rows.map((row) => {
    const c = calcRow(row);
    return [
      row.date,
      getWeekday(row.date),
      row.start,
      row.end,
      row.breakMin,
      fmtHours(c.work),
      fmtHours(c.ot),
      fmtHours(c.otBonus),
      fmtHours(c.paid),
      row.note || "",
    ];
  });
  body.push([]);
  body.push(["Tong gio lam thuc te", "", "", "", "", fmtHours(totals.work)]);
  body.push(["Tong gio tang ca", "", "", "", "", fmtHours(totals.ot)]);
  body.push(["OT 25%", "", "", "", "", fmtHours(totals.otBonus)]);
  body.push(["Nghi le huong luong", "", "", "", "", fmtHours(settings.holidayHours)]);
  body.push(["Tong gio huong luong", "", "", "", "", fmtHours(grandTotal)]);
  body.push(["Luong tam tinh", "", "", "", "", fmtMoney(grandTotal * Number(settings.hourRate || 0))]);

  const csv = [header, ...body]
    .map((r) =>
      r
        .map((cell) => `"${String(cell ?? "").replaceAll('"', '""')}"`)
        .join(",")
    )
    .join("\n");
  const blob = new Blob(["﻿" + csv], { type: "text/csv;charset=utf-8;" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = "cham-cong-wl.csv";
  a.click();
  URL.revokeObjectURL(url);
}

export default function ModunChamCongWL() {
  const [rows, setRows] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      return saved ? JSON.parse(saved) : [];
    } catch {
      return [];
    }
  });

  const [settings, setSettings] = useState(() => {
    try {
      const saved = localStorage.getItem(SETTING_KEY);
      return saved
        ? JSON.parse(saved)
        : { holidayHours: 23.4, hourRate: 0, defaultBreak: 60 };
    } catch {
      return { holidayHours: 23.4, hourRate: 0, defaultBreak: 60 };
    }
  });

  const [date, setDate] = useState(() => new Date().toISOString().split("T")[0]);
  const [start, setStart] = useState("");
  const [end, setEnd] = useState("");
  const [breakMin, setBreakMin] = useState(settings.defaultBreak || 60);
  const [note, setNote] = useState("");

  const saveRows = (next) => {
    const sorted = [...next].sort((a, b) => String(a.date).localeCompare(String(b.date)) || String(a.start).localeCompare(String(b.start)));
    setRows(sorted);
    localStorage.setItem(STORAGE_KEY, JSON.stringify(sorted));
  };

  const saveSettings = (next) => {
    setSettings(next);
    localStorage.setItem(SETTING_KEY, JSON.stringify(next));
  };

  const addRow = () => {
    if (!start || !end) return;
    const skip = isSunday(date);
    const next = [
      ...rows,
      {
        id: Date.now(),
        date: date,
        start,
        end,
        breakMin: Number(breakMin || settings.defaultBreak || 60),
        skip,
        note: skip ? "Chủ Nhật - không tính ca" : note,
      },
    ];
    saveRows(next);
    setDate(new Date().toISOString().split("T")[0]);
    setStart("");
    setEnd("");
    setBreakMin(settings.defaultBreak || 60);
    setNote("");
  };

  const removeRow = (id) => saveRows(rows.filter((r) => r.id !== id));
  const clearAll = () => {
    if (confirm("Xóa toàn bộ dữ liệu tháng này?")) saveRows([]);
  };

  const totals = useMemo(() => {
    return rows.reduce(
      (acc, row) => {
        const c = calcRow(row);
        acc.work += c.work;
        acc.ot += c.ot;
        acc.otBonus += c.otBonus;
        acc.paid += c.paid;
        return acc;
      },
      { work: 0, ot: 0, otBonus: 0, paid: 0 }
    );
  }, [rows]);

  const holidayHours = Number(settings.holidayHours || 0);
  const hourRate = Number(settings.hourRate || 0);
  const grandTotal = totals.paid + holidayHours;
  const estimatedPay = grandTotal * hourRate;

  return (
    <div className="min-h-screen bg-slate-50 p-3 md:p-8">
      <div className="mx-auto max-w-6xl space-y-4">
        <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
          <div>
            <h1 className="text-2xl md:text-3xl font-bold">THIEN THANH – WL Arbeitszeiterfassung</h1>
            <p className="text-sm text-slate-600 mt-1">Arbeitszeiterfassung: nhập giờ vào - giờ ra, tự trừ nghỉ, tự tính OT trước 06:00, tự bỏ Chủ Nhật.</p>
          </div>
          <div className="flex gap-2">
            <Button variant="outline" className="rounded-xl" onClick={() => downloadCSV(rows, settings, totals, grandTotal)}>⬇️ Xuất CSV</Button>
            <Button variant="outline" className="rounded-xl" onClick={clearAll}>↻ Xóa tháng</Button>
          </div>
        </div>

        <Card className="rounded-2xl shadow-sm border-blue-100 bg-white">
          <CardContent className="p-4 flex gap-3 items-start">
            <span className="icon">📱</span>
            <div className="text-sm text-slate-700">
              <p className="font-semibold">Bản V2 đã sẵn sàng để đóng gói thành link Web App.</p>
              <p>Sau khi đưa lên Vercel/Netlify/GitHub Pages, anh mở link trên điện thoại rồi chọn “Add to Home Screen” để dùng như app.</p>
            </div>
          </CardContent>
        </Card>

        <Card className="rounded-2xl shadow-sm">
          <CardContent className="p-4 md:p-6 grid grid-cols-2 md:grid-cols-6 gap-3 items-end">
            <div className="col-span-2 md:col-span-1">
              <label className="text-sm font-medium">Ngày (mặc định hôm nay)</label>
              <Input type="date" value={date} onChange={(e) => setDate(e.target.value)} />
              {date && <p className="text-xs text-slate-500 mt-1">{getWeekday(date)}{isSunday(date) ? " - Chủ Nhật sẽ bỏ" : ""}</p>}
            </div>
            <div>
              <label className="text-sm font-medium">Giờ vào (24h)</label>
              <Input type="time" step="60" lang="de-DE" value={start} onChange={(e) => setStart(e.target.value)} placeholder="05:30" />
            </div>
            <div>
              <label className="text-sm font-medium">Giờ ra (24h)</label>
              <Input type="time" step="60" lang="de-DE" value={end} onChange={(e) => setEnd(e.target.value)} placeholder="14:30" />
            </div>
            <div>
              <label className="text-sm font-medium">Giờ nghỉ (phút) - có thể chỉnh từng ngày</label>
              <Input type="number" value={breakMin} onChange={(e) => setBreakMin(e.target.value)} />
            </div>
            <div>
              <label className="text-sm font-medium">Ghi chú</label>
              <Input value={note} onChange={(e) => setNote(e.target.value)} placeholder="VD: ca sáng" />
            </div>
            <Button onClick={addRow} className="rounded-xl col-span-2 md:col-span-1 h-10">+ Thêm ca</Button>
          </CardContent>
        </Card>

        <div className="grid grid-cols-2 md:grid-cols-6 gap-3">
          <Card className="rounded-2xl"><CardContent className="p-4"><p className="text-xs text-slate-600">Giờ làm thực tế</p><p className="text-xl md:text-2xl font-bold">{fmtHours(totals.work)}h</p></CardContent></Card>
          <Card className="rounded-2xl"><CardContent className="p-4"><p className="text-xs text-slate-600">Giờ tăng ca</p><p className="text-xl md:text-2xl font-bold">{fmtHours(totals.ot)}h</p></CardContent></Card>
          <Card className="rounded-2xl"><CardContent className="p-4"><p className="text-xs text-slate-600">OT × 25%</p><p className="text-xl md:text-2xl font-bold">{fmtHours(totals.otBonus)}h</p></CardContent></Card>
          <Card className="rounded-2xl"><CardContent className="p-4"><p className="text-xs text-slate-600">Nghỉ lễ hưởng lương</p><Input type="number" step="0.1" value={settings.holidayHours} onChange={(e) => saveSettings({ ...settings, holidayHours: e.target.value })} /></CardContent></Card>
          <Card className="rounded-2xl"><CardContent className="p-4"><p className="text-xs text-slate-600">Lương €/giờ</p><Input type="number" step="0.01" value={settings.hourRate} onChange={(e) => saveSettings({ ...settings, hourRate: e.target.value })} /></CardContent></Card>
          <Card className="rounded-2xl bg-white"><CardContent className="p-4"><p className="text-xs text-slate-600">Tổng hưởng lương</p><p className="text-xl md:text-2xl font-bold">{fmtHours(grandTotal)}h</p><p className="text-xs text-slate-500">~ {fmtMoney(estimatedPay)}</p></CardContent></Card>
        </div>

        <Card className="rounded-2xl shadow-sm overflow-hidden">
          <CardContent className="p-0">
            <div className="overflow-x-auto">
              <table className="w-full text-sm">
                <thead className="bg-slate-100">
                  <tr>
                    <th className="p-3 text-left">Ngày</th>
                    <th className="p-3 text-left">Thứ</th>
                    <th className="p-3 text-left">Vào - Ra</th>
                    <th className="p-3 text-right">Nghỉ</th>
                    <th className="p-3 text-right">Giờ thực</th>
                    <th className="p-3 text-right">Tăng ca</th>
                    <th className="p-3 text-right">OT 25%</th>
                    <th className="p-3 text-right">Hưởng lương</th>
                    <th className="p-3 text-left">Ghi chú</th>
                    <th className="p-3"></th>
                  </tr>
                </thead>
                <tbody>
                  {rows.length === 0 && <tr><td className="p-4 text-center text-slate-500" colSpan="10">Chưa có dữ liệu. Anh nhập giờ vào và giờ ra rồi bấm “Thêm ca”.</td></tr>}
                  {rows.map((row) => {
                    const c = calcRow(row);
                    return (
                      <tr key={row.id} className={row.skip ? "border-t bg-slate-50 text-slate-400" : "border-t"}>
                        <td className="p-3 whitespace-nowrap">{row.date}</td>
                        <td className="p-3">{getWeekday(row.date)}</td>
                        <td className="p-3 font-medium whitespace-nowrap">{row.start} - {row.end}</td>
                        <td className="p-3 text-right">{fmtHours(c.breakH)}h</td>
                        <td className="p-3 text-right">{fmtHours(c.work)}h</td>
                        <td className="p-3 text-right">{fmtHours(c.ot)}h</td>
                        <td className="p-3 text-right">{fmtHours(c.otBonus)}h</td>
                        <td className="p-3 text-right font-semibold">{fmtHours(c.paid)}h</td>
                        <td className="p-3">{row.note}</td>
                        <td className="p-3 text-right"><Button variant="ghost" size="icon" onClick={() => removeRow(row.id)}>🗑️</Button></td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </div>
          </CardContent>
        </Card>

        <Card className="rounded-2xl">
          <CardContent className="p-4 flex gap-2 items-start">
            <span className="icon">🧮</span>
            <div className="text-sm text-slate-700 space-y-1">
              <p className="font-semibold">Công thức V2</p>
              <p>Giờ thực = Giờ ra - Giờ vào - Nghỉ. Tăng ca = phần làm trước 06:00. OT 25% = Giờ tăng ca × 25%. Tổng hưởng lương = Giờ thực + OT 25% + nghỉ lễ hưởng lương.</p>
              <p>📅 Ngày Chủ Nhật tự đánh dấu và không tính vào tổng.</p>
            </div>
          </CardContent>
        </Card>
      </div>      <style>{`
        * { box-sizing: border-box; }
        body { margin: 0; font-family: Arial, sans-serif; background: #f8fafc; color: #0f172a; }
        .min-h-screen { min-height: 100vh; }
        .bg-slate-50 { background: #f8fafc; }
        .bg-white { background: white; }
        .bg-slate-100 { background: #f1f5f9; }
        .text-slate-400 { color: #94a3b8; }
        .text-slate-500 { color: #64748b; }
        .text-slate-600 { color: #475569; }
        .text-slate-700 { color: #334155; }
        .border-t { border-top: 1px solid #e2e8f0; }
        .border-blue-100 { border-color: #dbeafe; }
        .card { background: white; border: 1px solid #e2e8f0; }
        .rounded-2xl { border-radius: 1rem; }
        .rounded-xl { border-radius: .75rem; }
        .shadow-sm { box-shadow: 0 1px 2px rgba(0,0,0,.05); }
        .p-0 { padding: 0; } .p-3 { padding: .75rem; } .p-4 { padding: 1rem; }
        .mt-0\.5 { margin-top: .125rem; } .mt-1 { margin-top: .25rem; }
        .mr-1 { margin-right: .25rem; } .mr-2 { margin-right: .5rem; }
        .mx-auto { margin-left: auto; margin-right: auto; }
        .max-w-6xl { max-width: 72rem; }
        .space-y-1 > * + * { margin-top: .25rem; }
        .space-y-4 > * + * { margin-top: 1rem; }
        .flex { display: flex; } .grid { display: grid; }
        .flex-col { flex-direction: column; }
        .items-start { align-items: flex-start; } .items-end { align-items: flex-end; }
        .gap-2 { gap: .5rem; } .gap-3 { gap: .75rem; }
        .grid-cols-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
        .col-span-2 { grid-column: span 2 / span 2; }
        .w-4 { width: 1rem; } .h-4 { height: 1rem; } .w-5 { width: 1.25rem; } .h-5 { height: 1.25rem; }
        .h-10 { height: 2.5rem; }
        .text-xs { font-size: .75rem; } .text-sm { font-size: .875rem; }
        .text-xl { font-size: 1.25rem; } .text-2xl { font-size: 1.5rem; }
        .font-medium { font-weight: 500; } .font-semibold { font-weight: 600; } .font-bold { font-weight: 700; }
        .text-left { text-align: left; } .text-right { text-align: right; } .text-center { text-align: center; }
        .whitespace-nowrap { white-space: nowrap; }
        .overflow-hidden { overflow: hidden; } .overflow-x-auto { overflow-x: auto; }
        .inline { display: inline; }
        .icon { font-size: 1.25rem; line-height: 1; }
        table { border-collapse: collapse; min-width: 900px; }
        th { font-weight: 600; }
        .input { width: 100%; padding: .55rem .7rem; border: 1px solid #cbd5e1; border-radius: .6rem; font-size: 1rem; }
        .btn { display: inline-flex; align-items: center; justify-content: center; border: 1px solid #0f172a; background: #0f172a; color: white; padding: .55rem .8rem; cursor: pointer; font-size: .875rem; }
        .btn-outline { background: white; color: #0f172a; border-color: #cbd5e1; }
        .btn-ghost { background: transparent; color: #0f172a; border-color: transparent; }
        .btn-icon { width: 2rem; height: 2rem; padding: 0; }
        @media (min-width: 768px) {
          .md\:p-8 { padding: 2rem; } .md\:p-6 { padding: 1.5rem; }
          .md\:text-3xl { font-size: 1.875rem; } .md\:text-2xl { font-size: 1.5rem; }
          .md\:flex-row { flex-direction: row; } .md\:items-center { align-items: center; }
          .md\:justify-between { justify-content: space-between; }
          .md\:grid-cols-6 { grid-template-columns: repeat(6, minmax(0, 1fr)); }
          .md\:col-span-1 { grid-column: span 1 / span 1; }
        }
      `}</style>
    </div>
  );
}
