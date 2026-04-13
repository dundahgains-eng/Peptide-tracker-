# Peptide-tracker- <!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Research Protocol Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Exo+2:wght@300;400;600;700&display=swap" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --accent: #00ffc8;
    --accent2: #00b8ff;
    --bg: #080c10;
    --card: #0d1318;
    --border: #1a2530;
    --muted: #4a6070;
    --text: #c8dce8;
    --orange: #ff6b35;
    --purple: #c77dff;
    --yellow: #ffd166;
  }
  html { scroll-behavior: smooth; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Share Tech Mono', monospace;
    min-height: 100vh;
    overflow-x: hidden;
  }
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background:
      radial-gradient(ellipse 60% 40% at 20% 10%, rgba(0,255,200,0.04) 0%, transparent 60%),
      radial-gradient(ellipse 40% 30% at 80% 80%, rgba(0,184,255,0.04) 0%, transparent 60%);
    pointer-events: none;
    z-index: 0;
  }
  #root { position: relative; z-index: 1; }

/* Scrollbar */
::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: var(–bg); }
::-webkit-scrollbar-thumb { background: var(–border); border-radius: 2px; }
::-webkit-scrollbar-thumb:hover { background: var(–muted); }

/* Animations */
@keyframes fadeUp {
from { opacity: 0; transform: translateY(16px); }
to   { opacity: 1; transform: translateY(0); }
}
@keyframes pulse {
0%, 100% { opacity: 1; }
50% { opacity: 0.4; }
}
@keyframes scanline {
0% { transform: translateY(-100%); }
100% { transform: translateY(100vh); }
}
.fade-up { animation: fadeUp 0.5s ease forwards; }

/* Scanline overlay */
.scanline {
position: fixed;
top: 0; left: 0; right: 0;
height: 2px;
background: linear-gradient(transparent, rgba(0,255,200,0.03), transparent);
animation: scanline 8s linear infinite;
pointer-events: none;
z-index: 999;
}
</style>

</head>
<body>
<div class="scanline"></div>
<div id="root"></div>

<script type="text/babel">
const { useState, useRef, useEffect, useCallback } = React;

// ── SCHEDULE BUILDER ──────────────────────────────────────────────────────────
const buildSchedule = () => {
  const weeks = [];
  for (let w = 1; w <= 15; w++) {
    const friday = { day: "Friday", injections: [] };
    const tuesday = { day: "Tuesday", injections: [] };

    // GH Secretagogues (weeks 1-10, skip 5)
    if (w <= 10 && w !== 5) {
      const cjcMap = {1:150,2:175,3:200,4:225,6:250,7:300,8:350,9:400,10:450};
      const ipamMap = {1:75,2:87.5,3:100,4:112.5,6:125,7:150,8:175,9:200,10:225};
      friday.injections.push({ compound:"CJC-1295 DAC", dose:`${cjcMap[w]}mcg`, color:"#00ffc8" });
      friday.injections.push({ compound:"Ipamorelin", dose:`${ipamMap[w]}mcg`, color:"#00b8ff" });
      tuesday.injections.push({ compound:"CJC-1295 DAC", dose:`${cjcMap[w]}mcg`, color:"#00ffc8" });
      tuesday.injections.push({ compound:"Ipamorelin", dose:`${ipamMap[w]}mcg`, color:"#00b8ff" });
    }

    // Tirzepatide (weeks 1-8, Friday only)
    if (w <= 8) {
      const tirz = w<=2?"0.5mg":w<=4?"1mg":w<=6?"1.5mg":"2mg";
      friday.injections.push({ compound:"Tirzepatide", dose:tirz, color:"#ff6b35" });
    }

    // Cagrillintide
    if (w === 8) friday.injections.push({ compound:"Cagrillintide", dose:"0.6mg", color:"#c77dff" });
    if (w === 9 || w === 10) friday.injections.push({ compound:"Cagrillintide", dose:"2.2mg", color:"#c77dff" });

    // Melanotan-2 (all 15 weeks)
    const mt2 = w===1?"0.2mg":w===8?"0.8mg":"0.5mg";
    friday.injections.push({ compound:"Melanotan-2", dose:mt2, color:"#ffd166" });
    tuesday.injections.push({ compound:"Melanotan-2", dose:mt2, color:"#ffd166" });

    weeks.push({ week:w, days:[friday, tuesday] });
  }
  return weeks;
};

const COMPOUNDS = {
  "CJC-1295 DAC": "#00ffc8",
  "Ipamorelin": "#00b8ff",
  "Tirzepatide": "#ff6b35",
  "Cagrillintide": "#c77dff",
  "Melanotan-2": "#ffd166",
};

// ── COMPONENTS ────────────────────────────────────────────────────────────────
function InjRow({ inj, checked, onToggle }) {
  return (
    <div style={{display:"flex",alignItems:"center",gap:"6px",marginBottom:"4px"}}>
      <div style={{
        flex:1,display:"flex",justifyContent:"space-between",alignItems:"center",
        borderLeft:`2px solid ${inj.color}`,paddingLeft:"8px",
        opacity: checked ? 0.45 : 1, transition:"opacity 0.2s"
      }}>
        <span style={{fontSize:"11px",color:"var(--text)",textDecoration:checked?"line-through":"none"}}>{inj.compound}</span>
        <span style={{fontSize:"11px",color:inj.color,fontWeight:700,marginLeft:"8px"}}>{inj.dose}</span>
      </div>
      <button onClick={onToggle} style={{
        width:"18px",height:"18px",borderRadius:"3px",flexShrink:0,cursor:"pointer",
        border:`1px solid ${checked?inj.color:"var(--border)"}`,
        background:checked?`${inj.color}33`:"transparent",
        color:checked?inj.color:"transparent",fontSize:"10px",
        display:"flex",alignItems:"center",justifyContent:"center",
        transition:"all 0.15s"
      }}>✓</button>
    </div>
  );
}

function WeekCard({ w, wi, checked, onToggle }) {
  const isBreak = w.days.every(d => d.injections.length === 0);
  const totalInj = w.days.reduce((a,d)=>a+d.injections.length,0);
  const doneInj = w.days.reduce((a,d,di)=>
    a + d.injections.filter((_,ii)=>checked[`${wi}-${di}-${ii}`]).length, 0);
  const pct = totalInj ? Math.round((doneInj/totalInj)*100) : 0;

  return (
    <div className="fade-up" style={{
      animationDelay:`${wi*0.03}s`,
      background:"var(--card)",
      border:`1px solid ${isBreak?"#1a2a1a":"var(--border)"}`,
      borderRadius:"8px",overflow:"hidden",
      transition:"border-color 0.2s, box-shadow 0.2s",
    }}
    onMouseEnter={e=>{e.currentTarget.style.borderColor=isBreak?"#2a3a2a":"#2a3d50";e.currentTarget.style.boxShadow="0 4px 20px rgba(0,0,0,0.4)";}}
    onMouseLeave={e=>{e.currentTarget.style.borderColor=isBreak?"#1a2a1a":"var(--border)";e.currentTarget.style.boxShadow="none";}}
    >
      {/* Card header */}
      <div style={{
        padding:"10px 14px",borderBottom:`1px solid ${isBreak?"#1a2a1a":"var(--border)"}`,
        background:"#0f1820",display:"flex",justifyContent:"space-between",alignItems:"center"
      }}>
        <span style={{fontSize:"10px",letterSpacing:"0.2em",color:"var(--muted)",textTransform:"uppercase"}}>
          Week {w.week}
        </span>
        {!isBreak && (
          <span style={{fontSize:"10px",color:pct===100?"var(--accent)":"var(--muted)",letterSpacing:"0.1em"}}>
            {pct===100?"✓ DONE":`${doneInj}/${totalInj}`}
          </span>
        )}
        {isBreak && <span style={{fontSize:"10px",color:"#4a7a3a",letterSpacing:"0.15em"}}>◯ REST</span>}
      </div>

      {/* Progress bar */}
      {!isBreak && (
        <div style={{height:"2px",background:"var(--border)"}}>
          <div style={{height:"100%",width:`${pct}%`,background:"var(--accent)",transition:"width 0.3s",boxShadow:"0 0 6px var(--accent)"}}/>
        </div>
      )}

      {isBreak ? (
        <div style={{padding:"20px",textAlign:"center",color:"#4a7a3a",fontSize:"10px",letterSpacing:"0.2em",textTransform:"uppercase"}}>
          <div style={{marginBottom:"4px"}}>— Protocol Break —</div>
          <div style={{fontSize:"9px",color:"#3a5a2a"}}>GH Secretagogues paused</div>
        </div>
      ) : (
        w.days.map((day,di) => day.injections.length > 0 && (
          <div key={di} style={{padding:"10px 14px",borderBottom:di<w.days.length-1?"1px solid var(--border)":"none"}}>
            <div style={{fontSize:"9px",letterSpacing:"0.25em",color:"var(--muted)",textTransform:"uppercase",marginBottom:"6px",fontFamily:"'Exo 2',sans-serif"}}>
              {day.day}
            </div>
            {day.injections.map((inj,ii)=>(
              <InjRow key={ii} inj={inj}
                checked={!!checked[`${wi}-${di}-${ii}`]}
                onToggle={()=>onToggle(wi,di,ii)}
              />
            ))}
          </div>
        ))
      )}
    </div>
  );
}

function ChatBot({ schedule, setSchedule }) {
  const [messages, setMessages] = useState([{
    role:"assistant",
    content:"Protocol loaded. I can modify doses, add/remove compounds, adjust timing, or answer questions about your stack. What do you need?"
  }]);
  const [input, setInput] = useState("");
  const [loading, setLoading] = useState(false);
  const chatRef = useRef(null);

  useEffect(()=>{
    if(chatRef.current) chatRef.current.scrollTop = chatRef.current.scrollHeight;
  },[messages]);

  const systemPrompt = `You are a peptide protocol assistant managing a research tracking schedule for 2 subjects.

CURRENT SCHEDULE (JSON):
${JSON.stringify(schedule, null, 2)}

You can modify the schedule when the user requests changes. When making changes respond with:
1. A brief explanation of what changed
2. The COMPLETE updated schedule wrapped in <SCHEDULE></SCHEDULE> tags as valid JSON

Schedule format:
[{ week: number, days: [
  { day: "Friday", injections: [{compound, dose, color}] },
  { day: "Tuesday", injections: [{compound, dose, color}] }
]}]

Colors: CJC-1295 DAC="#00ffc8", Ipamorelin="#00b8ff", Tirzepatide="#ff6b35", Cagrillintide="#c77dff", Melanotan-2="#ffd166"

If just answering a question, no SCHEDULE block needed. Be concise and technical.`;

  const send = async () => {
    if(!input.trim()||loading) return;
    const msg = input.trim();
    setInput("");
    setMessages(p=>[...p,{role:"user",content:msg}]);
    setLoading(true);
    try {
      const hist = messages.map(m=>({role:m.role,content:m.content}));
      const res = await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST",
        headers:{"Content-Type":"application/json"},
        body:JSON.stringify({
          model:"claude-sonnet-4-20250514",
          max_tokens:1000,
          system:systemPrompt,
          messages:[...hist,{role:"user",content:msg}]
        })
      });
      const data = await res.json();
      const raw = data.content?.map(b=>b.text||"").join("")||"No response.";
      const match = raw.match(/<SCHEDULE>([\s\S]*?)<\/SCHEDULE>/);
      let display = raw.replace(/<SCHEDULE>[\s\S]*?<\/SCHEDULE>/g,"").trim();
      if(match){
        try { setSchedule(JSON.parse(match[1].trim())); display+="\n\n✓ Schedule updated."; }
        catch { display+="\n\n⚠ Schedule parse error."; }
      }
      setMessages(p=>[...p,{role:"assistant",content:display}]);
    } catch {
      setMessages(p=>[...p,{role:"assistant",content:"Connection error. Check your API key or try again."}]);
    }
    setLoading(false);
  };

  return (
    <div style={{
      maxWidth:"800px",margin:"0 auto 48px",
      background:"var(--card)",border:"1px solid var(--border)",borderRadius:"12px",overflow:"hidden"
    }}>
      <div style={{
        padding:"14px 20px",borderBottom:"1px solid var(--border)",background:"#0f1820",
        display:"flex",alignItems:"center",gap:"10px"
      }}>
        <div style={{width:"8px",height:"8px",borderRadius:"50%",background:"var(--accent)",
          boxShadow:"0 0 8px var(--accent)",animation:"pulse 2s infinite"}}/>
        <span style={{fontSize:"11px",letterSpacing:"0.2em",color:"var(--accent)",textTransform:"uppercase",fontFamily:"'Exo 2',sans-serif",fontWeight:600}}>
          Protocol Assistant
        </span>
        <span style={{marginLeft:"auto",fontSize:"9px",color:"var(--muted)",letterSpacing:"0.1em"}}>
          AI-POWERED · LIVE SCHEDULE EDITING
        </span>
      </div>

      <div ref={chatRef} style={{height:"260px",overflowY:"auto",padding:"16px",display:"flex",flexDirection:"column",gap:"10px"}}>
        {messages.map((m,i)=>(
          <div key={i} style={{
            maxWidth:"85%",alignSelf:m.role==="user"?"flex-end":"flex-start",
            background:m.role==="user"?"rgba(0,255,200,0.08)":"#111c24",
            border:`1px solid ${m.role==="user"?"rgba(0,255,200,0.25)":"var(--border)"}`,
            borderRadius:"8px",padding:"10px 14px",fontSize:"12px",lineHeight:"1.6",
            color:"var(--text)",whiteSpace:"pre-wrap",wordBreak:"break-word"
          }}>{m.content}</div>
        ))}
        {loading && (
          <div style={{
            maxWidth:"85%",alignSelf:"flex-start",background:"#111c24",
            border:"1px solid var(--border)",borderRadius:"8px",padding:"10px 14px",fontSize:"12px"
          }}>
            <span style={{color:"var(--accent)",animation:"pulse 1s infinite"}}>▋</span> Processing...
          </div>
        )}
      </div>

      <div style={{display:"flex",borderTop:"1px solid var(--border)",background:"#0a1016"}}>
        <input
          value={input}
          onChange={e=>setInput(e.target.value)}
          onKeyDown={e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();send();}}}
          placeholder="Modify doses, ask questions, adjust timing..."
          style={{
            flex:1,background:"transparent",border:"none",outline:"none",
            padding:"14px 16px",color:"var(--text)",fontSize:"12px",
            fontFamily:"'Share Tech Mono',monospace"
          }}
        />
        <button onClick={send} disabled={loading} style={{
          padding:"12px 20px",background:loading?"rgba(0,255,200,0.08)":"rgba(0,255,200,0.12)",
          border:"none",borderLeft:"1px solid var(--border)",
          color:"var(--accent)",cursor:loading?"not-allowed":"pointer",
          fontSize:"11px",letterSpacing:"0.1em",fontFamily:"'Share Tech Mono',monospace",
          transition:"background 0.2s"
        }}>
          {loading?"...":"SEND →"}
        </button>
      </div>
    </div>
  );
}

// ── APP ───────────────────────────────────────────────────────────────────────
function App() {
  const [schedule, setSchedule] = useState(buildSchedule);
  const [checked, setChecked] = useState({});

  const toggle = useCallback((wi,di,ii)=>{
    const k=`${wi}-${di}-${ii}`;
    setChecked(p=>({...p,[k]:!p[k]}));
  },[]);

  const totalAll = schedule.reduce((a,w,wi)=>
    a+w.days.reduce((b,d)=>b+d.injections.length,0),0);
  const doneAll = Object.values(checked).filter(Boolean).length;
  const globalPct = totalAll ? Math.round((doneAll/totalAll)*100) : 0;

  return (
    <div style={{padding:"28px 20px",maxWidth:"1200px",margin:"0 auto"}}>

      {/* Header */}
      <div style={{textAlign:"center",marginBottom:"36px"}}>
        <div style={{fontSize:"10px",letterSpacing:"0.4em",color:"var(--muted)",textTransform:"uppercase",marginBottom:"10px",fontFamily:"'Exo 2',sans-serif"}}>
          Research Protocol
        </div>
        <h1 style={{
          fontSize:"clamp(22px,5vw,38px)",fontWeight:700,letterSpacing:"0.1em",
          color:"var(--accent)",textTransform:"uppercase",textShadow:"0 0 40px rgba(0,255,200,0.3)",
          fontFamily:"'Exo 2',sans-serif",marginBottom:"8px"
        }}>
          ⬡ Injection Tracker
        </h1>
        <p style={{fontSize:"11px",letterSpacing:"0.25em",color:"var(--muted)",textTransform:"uppercase",fontFamily:"'Exo 2',sans-serif"}}>
          15-Week Stack · 2 Subjects · Fri + Tue Schedule
        </p>

        {/* Global progress */}
        <div style={{maxWidth:"400px",margin:"20px auto 0"}}>
          <div style={{display:"flex",justifyContent:"space-between",fontSize:"10px",color:"var(--muted)",marginBottom:"6px",letterSpacing:"0.1em"}}>
            <span>OVERALL PROGRESS</span>
            <span style={{color:globalPct===100?"var(--accent)":"var(--text)"}}>{globalPct}%</span>
          </div>
          <div style={{height:"3px",background:"var(--border)",borderRadius:"2px"}}>
            <div style={{height:"100%",width:`${globalPct}%`,background:"var(--accent)",borderRadius:"2px",
              boxShadow:"0 0 8px var(--accent)",transition:"width 0.4s"}}/>
          </div>
        </div>
      </div>

      {/* Legend */}
      <div style={{display:"flex",flexWrap:"wrap",gap:"16px",justifyContent:"center",marginBottom:"32px"}}>
        {Object.entries(COMPOUNDS).map(([name,color])=>(
          <div key={name} style={{display:"flex",alignItems:"center",gap:"7px",fontSize:"10px",letterSpacing:"0.1em",fontFamily:"'Exo 2',sans-serif"}}>
            <div style={{width:"8px",height:"8px",borderRadius:"50%",background:color,boxShadow:`0 0 6px ${color}`}}/>
            {name}
          </div>
        ))}
      </div>

      {/* Week grid */}
      <div style={{
        display:"grid",
        gridTemplateColumns:"repeat(auto-fill,minmax(260px,1fr))",
        gap:"12px",marginBottom:"44px"
      }}>
        {schedule.map((w,wi)=>(
          <WeekCard key={wi} w={w} wi={wi} checked={checked} onToggle={toggle}/>
        ))}
      </div>

      {/* Section divider */}
      <div style={{display:"flex",alignItems:"center",gap:"16px",marginBottom:"28px",maxWidth:"800px",margin:"0 auto 28px"}}>
        <div style={{flex:1,height:"1px",background:"var(--border)"}}/>
        <span style={{fontSize:"10px",letterSpacing:"0.3em",color:"var(--muted)",textTransform:"uppercase",fontFamily:"'Exo 2',sans-serif",whiteSpace:"nowrap"}}>
          AI Protocol Assistant
        </span>
        <div style={{flex:1,height:"1px",background:"var(--border)"}}/>
      </div>

      <ChatBot schedule={schedule} setSchedule={setSchedule}/>

      <div style={{textAlign:"center",fontSize:"9px",letterSpacing:"0.2em",color:"var(--muted)",paddingBottom:"20px",fontFamily:"'Exo 2',sans-serif"}}>
        FOR RESEARCH PURPOSES ONLY
      </div>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App/>);
</script>

</body>
</html>
