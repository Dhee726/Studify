<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>StudyHub — Academic Companion</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0' stop-color='%234f46e5'/%3E%3Cstop offset='1' stop-color='%237c3aed'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='64' height='64' rx='18' fill='url(%23g)'/%3E%3Ctext x='32' y='45' font-family='Arial,Helvetica,sans-serif' font-size='38' font-weight='700' fill='%23fff' text-anchor='middle'%3ES%3C/text%3E%3C/svg%3E">
<style>
  /* ============ TOKENS ============ */
  :root{
    --bg:#f5f6fb; --surface:#fff; --ink:#0f1222; --muted:#5b6180;
    --line:#e7e9f2; --brand:#4f46e5; --brand-2:#7c3aed;
    --brand-soft:#eef0ff; --ok:#10b981; --danger:#b42318;
    --radius:18px;
    --shadow:0 1px 2px rgba(16,24,40,.04), 0 14px 34px -16px rgba(16,24,40,.16);
  }
  *{box-sizing:border-box}
  [hidden]{display:none !important}
  html{scroll-behavior:smooth;scroll-padding-top:92px}
  body{
    margin:0; font-family:"Inter",system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
    background:var(--bg); color:var(--ink); line-height:1.55; -webkit-font-smoothing:antialiased;
  }
  body[data-auth="guest"] .only-student{display:none !important}
  body[data-auth="student"] .only-guest{display:none !important}
  img{max-width:100%;display:block}
  .container{width:min(1180px,100% - 40px);margin-inline:auto}
  section{padding:48px 0}
  a{color:inherit}
  .skip{position:absolute;left:-9999px;top:0;background:var(--brand);color:#fff;padding:10px 16px;border-radius:0 0 10px 0;z-index:200}
  .skip:focus{left:0}

  /* ============ ANIMATIONS ============ */
  @keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
  @keyframes pageIn{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
  @keyframes popIn{from{opacity:0;transform:scale(.96)}to{opacity:1;transform:scale(1)}}
  @keyframes float1{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(34px,-22px) scale(1.08)}}
  @keyframes float2{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(-28px,24px) scale(1.05)}}
  @keyframes spin{to{transform:rotate(360deg)}}

  .reveal{opacity:0;transform:translateY(16px);transition:opacity .55s ease,transform .55s cubic-bezier(.2,.7,.2,1)}
  .reveal.in{opacity:1;transform:none}

  @media (prefers-reduced-motion: reduce){
    *,*::before,*::after{animation-duration:.001ms !important;animation-iteration-count:1 !important;transition-duration:.001ms !important}
  }

  /* ============ BUTTONS ============ */
  .btn{
    display:inline-flex;align-items:center;justify-content:center;gap:8px;
    padding:11px 18px;border-radius:12px;border:1px solid transparent;
    font:inherit;font-weight:600;font-size:.9rem;cursor:pointer;
    text-decoration:none;transition:transform .18s,box-shadow .18s,background .18s,color .18s,border-color .18s;
    white-space:nowrap;
  }
  .btn:active{transform:translateY(1px) scale(.99)}
  .btn-sm{padding:8px 13px;font-size:.82rem;border-radius:10px}
  .btn-primary{background:var(--brand);color:#fff;box-shadow:0 8px 20px -8px rgba(79,70,229,.7)}
  .btn-primary:hover{background:#4338ca;transform:translateY(-1px);box-shadow:0 12px 26px -10px rgba(79,70,229,.8)}
  .btn-light{background:#fff;color:var(--ink)}
  .btn-light:hover{background:#f1f2ff;transform:translateY(-1px)}
  .btn-ghost{background:transparent;color:#fff;border-color:rgba(255,255,255,.35)}
  .btn-ghost:hover{background:rgba(255,255,255,.12);transform:translateY(-1px)}
  .btn-outline{background:#fff;color:var(--ink);border-color:var(--line)}
  .btn-outline:hover{border-color:#c9cdee;background:#fafbff;transform:translateY(-1px)}
  .btn-danger{background:#fff;color:var(--danger);border-color:#fecdca}
  .btn-danger:hover{background:#fef3f2}
  .btn-block{width:100%}
  .btn[disabled]{opacity:.55;cursor:not-allowed;transform:none !important}

  /* ============ HEADER / NAV ============ */
  .site-header{
    position:sticky;top:0;z-index:80;
    background:rgba(255,255,255,.88);
    backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
  }
  .nav{display:flex;align-items:center;gap:10px;height:70px}
  .brand{
    display:flex;align-items:center;gap:10px;text-decoration:none;
    font-weight:800;font-size:1.05rem;letter-spacing:-.02em;color:var(--ink);flex:none;
  }
  .brand-mark{
    width:34px;height:34px;border-radius:11px;display:grid;place-items:center;
    background:linear-gradient(135deg,var(--brand),var(--brand-2));
    color:#fff;font-size:.9rem;font-weight:800;
    box-shadow:0 8px 18px -8px rgba(79,70,229,.9);
    transition:transform .3s cubic-bezier(.2,.7,.2,1);
  }
  .brand:hover .brand-mark{transform:rotate(-8deg) scale(1.06)}

  .nav-links{display:flex;gap:1px;list-style:none;margin:0 0 0 8px;padding:0;overflow:hidden}
  .nav-item{
    display:inline-flex;align-items:center;gap:7px;
    padding:9px 10px;border-radius:11px;color:var(--muted);
    text-decoration:none;transition:background .2s,color .2s;
    white-space:nowrap;
  }
  .nav-item svg{width:19px;height:19px;flex:none;transition:transform .25s cubic-bezier(.2,.7,.2,1)}
  .nav-item .nav-label{
    font-size:.82rem;font-weight:600;max-width:0;opacity:0;overflow:hidden;
    transition:max-width .32s cubic-bezier(.2,.7,.2,1),opacity .2s ease .04s;
    white-space:nowrap;
  }
  .nav-item:hover{background:var(--bg);color:var(--ink)}
  .nav-item:hover svg{transform:scale(1.12)}
  .nav-item:hover .nav-label{max-width:150px;opacity:1}
  .nav-item.active{background:var(--brand-soft);color:var(--brand)}
  .nav-item.active .nav-label{max-width:150px;opacity:1}
  .nav-item:focus-visible{outline:2px solid var(--brand);outline-offset:2px}

  .nav-actions{margin-left:auto;display:flex;align-items:center;gap:7px;flex:none}
  .icon-btn{
    width:38px;height:38px;border-radius:11px;display:grid;place-items:center;
    background:#fff;border:1px solid var(--line);color:var(--muted);
    cursor:pointer;transition:.18s;position:relative;
  }
  .icon-btn:hover{color:var(--ink);border-color:#c9cdee;background:#fafbff;transform:translateY(-1px)}
  .icon-btn svg{width:18px;height:18px}
  .dot{position:absolute;top:8px;right:8px;width:8px;height:8px;border-radius:50%;background:#ef4444;border:2px solid #fff;animation:popIn .3s ease}
  .avatar{
    width:38px;height:38px;border-radius:50%;border:1px solid var(--line);
    background:linear-gradient(135deg,var(--brand),var(--brand-2));
    color:#fff;font-weight:700;font-size:.78rem;cursor:pointer;display:grid;place-items:center;
    transition:transform .18s;
  }
  .avatar:hover{transform:scale(1.06)}
  .menu-toggle{display:none}
  .menu-wrap{position:relative}
  .dropdown{
    position:absolute;right:0;top:calc(100% + 12px);width:290px;padding:8px;
    background:#fff;border:1px solid var(--line);border-radius:14px;
    box-shadow:var(--shadow);z-index:90;animation:popIn .18s ease;
  }
  .dd-head{padding:10px 12px;border-bottom:1px solid var(--line);margin-bottom:6px;display:flex;justify-content:space-between;align-items:center;gap:10px}
  .dd-head strong{display:block;font-size:.86rem}
  .dd-head span{font-size:.76rem;color:var(--muted)}
  .dd-link{background:none;border:0;font:inherit;font-size:.76rem;font-weight:600;color:var(--brand);cursor:pointer}
  .dd-link:hover{text-decoration:underline}
  .dd-clear{font-size:.72rem;color:var(--muted)}
  .dd-empty{padding:14px 12px;font-size:.82rem;color:var(--muted);text-align:center;margin:0}
  .dd-item{width:100%;text-align:left;background:none;border:0;font:inherit;font-size:.84rem;padding:10px 12px;border-radius:9px;cursor:pointer;color:var(--ink)}
  .dd-item:hover{background:var(--bg)}

  .notif{display:flex;gap:10px;align-items:flex-start;text-align:left}
  .notif-dot{width:8px;height:8px;border-radius:50%;background:var(--brand);flex:none;margin-top:6px;opacity:0}
  .notif.unread .notif-dot{opacity:1}
  .notif-text{display:grid;gap:2px;min-width:0}
  .notif-text strong{font-size:.82rem;font-weight:600}
  .notif-text span{font-size:.76rem;color:var(--muted)}
  .notif-text em{font-size:.7rem;color:var(--muted);font-style:normal}

  .nav-search{border-top:1px solid var(--line);background:#fff;padding:14px 0;animation:fadeUp .2s ease}
  .nav-search form{display:flex;gap:10px}
  .nav-search input{flex:1;padding:12px 16px;border-radius:12px;border:1px solid var(--line);font:inherit;font-size:.9rem;background:var(--bg)}
  .nav-search input:focus{outline:2px solid var(--brand);outline-offset:1px;background:#fff}

  .mobile-menu{border-top:1px solid var(--line);background:#fff;padding:10px 0 18px;max-height:calc(100vh - 70px);overflow:auto;animation:fadeUp .22s ease}
  .mobile-menu ul{list-style:none;margin:0;padding:0;display:grid;gap:2px}
  .mobile-menu a{display:block;padding:11px 14px;border-radius:11px;text-decoration:none;font-size:.9rem;font-weight:500;color:var(--ink)}
  .mobile-menu a:hover{background:var(--bg)}
  .mobile-menu a.active{background:var(--brand-soft);color:var(--brand)}
  .mobile-menu .m-actions{display:grid;gap:10px;margin-top:12px;padding-top:12px;border-top:1px solid var(--line)}

  /* ============ PAGES ============ */
  .page{display:none}
  .page.active{display:block;animation:pageIn .35s cubic-bezier(.2,.7,.2,1)}

  .page-head{
    background:linear-gradient(135deg,#151a3d,#1d1a52 60%,#131733);
    color:#fff;padding:34px 0 38px;position:relative;overflow:hidden;
  }
  .page-head::after{
    content:"";position:absolute;inset:0;
    background-image:radial-gradient(rgba(255,255,255,.08) 1px, transparent 1px);
    background-size:24px 24px;opacity:.5;pointer-events:none;
  }
  .page-head .inner{position:relative;z-index:1}
  .page-head h1{margin:0 0 6px;font-size:clamp(1.5rem,3vw,2rem);letter-spacing:-.03em;font-weight:800}
  .page-head p{margin:0;color:rgba(255,255,255,.75);font-size:.92rem;max-width:62ch}
  .page-head .inner > *{animation:fadeUp .55s cubic-bezier(.2,.7,.2,1) both}
  .page-head .inner > *:nth-child(2){animation-delay:.08s}

  .section-head{display:flex;align-items:flex-end;justify-content:space-between;gap:16px;margin-bottom:20px;flex-wrap:wrap}
  .section-head h2{margin:0;font-size:1.24rem;letter-spacing:-.02em;font-weight:800}
  .section-head p{margin:5px 0 0;color:var(--muted);font-size:.88rem;max-width:62ch}
  .link-more{display:inline-flex;align-items:center;gap:6px;text-decoration:none;color:var(--brand);font-weight:600;font-size:.85rem}
  .link-more:hover{text-decoration:underline}

  .card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow)}
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
  .grid-2{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
  .grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}

  /* ---------- HERO ---------- */
  .hero{
    position:relative;overflow:hidden;color:#fff;
    background:radial-gradient(1100px 520px at 12% -10%, #6d5cf7 0%, transparent 58%),
               radial-gradient(900px 500px at 92% 8%, #1e9fd8 0%, transparent 52%),
               linear-gradient(150deg,#151a3d 0%,#1d1a52 55%,#131733 100%);
    padding:64px 0 70px;
  }
  .hero::after{content:"";position:absolute;inset:0;background-image:radial-gradient(rgba(255,255,255,.09) 1px, transparent 1px);background-size:26px 26px;opacity:.5;pointer-events:none}
  .hero .orb{position:absolute;border-radius:50%;filter:blur(70px);pointer-events:none;z-index:0}
  .orb-1{width:340px;height:340px;background:rgba(124,58,237,.55);top:-120px;right:8%;animation:float1 14s ease-in-out infinite}
  .orb-2{width:280px;height:280px;background:rgba(14,165,233,.45);bottom:-140px;left:4%;animation:float2 18s ease-in-out infinite}
  .hero-inner{position:relative;z-index:1;max-width:760px}
  .hero-inner > *{animation:fadeUp .7s cubic-bezier(.2,.7,.2,1) both}
  .hero-inner > *:nth-child(2){animation-delay:.08s}
  .hero-inner > *:nth-child(3){animation-delay:.16s}
  .hero-inner > *:nth-child(4){animation-delay:.24s}
  .hero-inner > *:nth-child(5){animation-delay:.32s}
  .hero-inner > *:nth-child(6){animation-delay:.4s}

  .eyebrow{display:inline-block;margin:0 0 14px;padding:6px 14px;border-radius:999px;font-size:.7rem;font-weight:700;letter-spacing:.14em;text-transform:uppercase;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.22)}
  .hero h1{margin:0 0 14px;font-size:clamp(1.9rem,4.4vw,3rem);line-height:1.12;letter-spacing:-.03em;font-weight:800}
  .hero .lead{margin:0 0 24px;font-size:clamp(.96rem,1.5vw,1.04rem);color:rgba(255,255,255,.78);max-width:60ch}
  .hero-search{display:flex;gap:8px;padding:8px;border-radius:16px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);backdrop-filter:blur(6px)}
  .hero-search .field{flex:1;display:flex;align-items:center;gap:10px;padding:0 12px;background:#fff;border-radius:12px;min-width:0}
  .hero-search .field svg{width:18px;height:18px;color:var(--muted);flex:none}
  .hero-search input{flex:1;min-width:0;border:0;background:none;padding:14px 0;font:inherit;font-size:.92rem;color:var(--ink)}
  .hero-search input:focus{outline:none}
  .hero-search .btn{padding:13px 20px}
  .hero-cta{display:flex;flex-wrap:wrap;gap:12px;margin-top:18px}
  .hero-foot{margin:20px 0 0;font-size:.82rem;color:rgba(255,255,255,.6)}

  /* ---------- FEATURE CARDS ---------- */
  .feature{padding:20px;display:flex;flex-direction:column;gap:10px;text-decoration:none;color:inherit;transition:transform .22s cubic-bezier(.2,.7,.2,1),box-shadow .22s,border-color .22s}
  .feature:hover{transform:translateY(-4px);border-color:#d5d8f7;box-shadow:0 22px 46px -22px rgba(79,70,229,.5)}
  .feature .ico{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;background:var(--brand-soft);color:var(--brand);transition:transform .3s cubic-bezier(.2,.7,.2,1)}
  .feature:hover .ico{transform:scale(1.1) rotate(-6deg)}
  .feature .ico svg{width:21px;height:21px}
  .feature h3{margin:0;font-size:.98rem;letter-spacing:-.01em}
  .feature p{margin:0;font-size:.84rem;color:var(--muted)}
  .feature .go{margin-top:auto;padding-top:4px;font-size:.82rem;font-weight:600;color:var(--brand);display:inline-flex;align-items:center;gap:6px}
  .feature .go svg{width:14px;height:14px;transition:transform .2s}
  .feature:hover .go svg{transform:translateX(4px)}

  /* ---------- MATERIALS ---------- */
  .material{overflow:hidden;display:flex;flex-direction:column;transition:transform .22s cubic-bezier(.2,.7,.2,1),box-shadow .22s}
  .material:hover{transform:translateY(-4px);box-shadow:0 22px 46px -22px rgba(16,24,40,.35)}
  .material .thumb{height:100px;display:grid;place-items:center;color:#fff;background:linear-gradient(135deg,#4f46e5,#7c3aed);transition:filter .25s}
  .material:hover .thumb{filter:brightness(1.08)}
  .material:nth-child(2) .thumb{background:linear-gradient(135deg,#0ea5e9,#2563eb)}
  .material:nth-child(3) .thumb{background:linear-gradient(135deg,#f59e0b,#ef4444)}
  .material:nth-child(4) .thumb{background:linear-gradient(135deg,#10b981,#059669)}
  .material .thumb svg{width:32px;height:32px;opacity:.92}
  .material .body{padding:14px 16px 16px;display:flex;flex-direction:column;gap:4px;flex:1}
  .material .meta{font-size:.72rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);margin:0}
  .material h3{margin:0;font-size:.94rem;letter-spacing:-.01em}
  .material .type{font-size:.8rem;color:var(--muted);margin:0}
  .material .m-actions{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap}
  .note{margin-top:14px;font-size:.78rem;color:var(--muted);font-style:italic}

  .empty{padding:36px 24px;text-align:center;display:grid;justify-items:center;gap:10px}
  .empty .ico{width:52px;height:52px;border-radius:15px;display:grid;place-items:center;background:var(--brand-soft);color:var(--brand);margin-bottom:2px}
  .empty .ico svg{width:25px;height:25px}
  .empty h3{margin:0;font-size:.98rem}
  .empty p{margin:0;max-width:52ch;font-size:.86rem;color:var(--muted)}
  .empty .actions{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin-top:8px}
  .chip-row{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:6px}
  .chip{padding:6px 12px;border-radius:999px;background:var(--bg);border:1px solid var(--line);font-size:.76rem;color:var(--muted);font-weight:500;transition:.18s}
  .chip.clickable{cursor:pointer}
  .chip.clickable:hover{border-color:#c9cdee;color:var(--ink);transform:translateY(-1px)}
  .chip.clickable.active{background:var(--brand);border-color:var(--brand);color:#fff}
  .topic-chips{display:flex;flex-wrap:wrap;gap:8px}

  .toolbar{display:flex;gap:12px;flex-wrap:wrap;align-items:center;margin-bottom:18px}
  .toolbar input[type=search], .toolbar select{
    padding:11px 14px;border-radius:12px;border:1px solid var(--line);
    font:inherit;font-size:.86rem;background:#fff;min-width:200px;transition:border-color .18s,box-shadow .18s;
  }
  .toolbar input:focus,.toolbar select:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12)}
  .filters{display:flex;gap:8px;flex-wrap:wrap}

  /* ---------- QUIZ ---------- */
  .quiz{max-width:720px;margin-inline:auto;display:grid;gap:12px}
  .quiz-q{padding:18px 20px;transition:border-color .25s,box-shadow .25s,background .25s}
  .quiz-q p{margin:0 0 12px;font-weight:600;font-size:.92rem}
  .quiz-options{display:grid;gap:8px}
  .quiz-options label{
    display:flex;gap:10px;align-items:center;padding:11px 14px;border-radius:11px;
    border:1px solid var(--line);cursor:pointer;font-size:.87rem;transition:.18s;
  }
  .quiz-options label:hover{border-color:#c9cdee;background:#fafbff}
  .quiz-options input{accent-color:var(--brand)}
  .quiz-q.q-unanswered{border-color:#fecdca;box-shadow:0 0 0 3px rgba(254,205,202,.45)}
  .quiz-q.q-correct{border-color:#a6f4c5;background:#f6fef9}
  .quiz-q.q-wrong{border-color:#fecdca;background:#fffbfa}
  .q-feedback{margin-top:10px;font-size:.82rem;font-weight:600}
  .q-feedback.ok{color:#027a48}
  .q-feedback.bad{color:var(--danger)}
  .quiz-result{padding:20px;text-align:center;animation:popIn .3s ease}
  .quiz-result .score{font-size:2rem;font-weight:800;letter-spacing:-.03em;color:var(--brand)}
  .quiz-result .muted{color:var(--muted);font-size:.86rem;margin:6px 0 14px}

  /* ---------- AI CHAT ---------- */
  .chat-wrap{max-width:820px;margin-inline:auto}
  .chat-window{
    height:430px;overflow-y:auto;padding:18px;display:flex;flex-direction:column;gap:12px;
    background:#fff;border:1px solid var(--line);border-radius:var(--radius) var(--radius) 0 0;
  }
  .msg{max-width:82%;padding:11px 14px;border-radius:14px;font-size:.87rem;line-height:1.5;white-space:pre-wrap;animation:fadeUp .25s ease}
  .msg.user{align-self:flex-end;background:var(--brand);color:#fff;border-bottom-right-radius:4px}
  .msg.ai{align-self:flex-start;background:var(--bg);border:1px solid var(--line);border-bottom-left-radius:4px}
  .msg.typing{color:var(--muted);font-style:italic}
  .chat-input{display:flex;gap:8px;padding:12px;background:#fff;border:1px solid var(--line);border-top:0;border-radius:0 0 var(--radius) var(--radius)}
  .chat-input input{flex:1;padding:12px 14px;border-radius:11px;border:1px solid var(--line);font:inherit;font-size:.88rem;background:var(--bg)}
  .chat-input input:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}
  .prompt-chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}

  /* ---------- TABLES ---------- */
  .table{width:100%;border-collapse:collapse;font-size:.86rem}
  .table th,.table td{padding:11px 12px;text-align:left;border-bottom:1px solid var(--line)}
  .table th{font-size:.74rem;text-transform:uppercase;letter-spacing:.06em;color:var(--muted);font-weight:700}
  .table tr:last-child td{border-bottom:0}
  .table input,.table select{
    width:100%;padding:8px 10px;border-radius:9px;border:1px solid var(--line);
    font:inherit;font-size:.84rem;background:var(--bg);transition:border-color .18s,box-shadow .18s;
  }
  .table input:focus,.table select:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}
  .table-wrap{overflow-x:auto;border-radius:var(--radius)}
  .table-wrap table{min-width:560px}
  .cgpa-actions{display:flex;gap:10px;margin-top:12px;flex-wrap:wrap}
  .field-error{color:var(--danger);font-size:.74rem;margin:6px 0 0;font-weight:600}
  .field{display:grid;gap:5px;font-size:.76rem;color:var(--muted);font-weight:600}
  .field input{margin-top:0;padding:10px 12px;border-radius:10px;border:1px solid var(--line);font:inherit;font-size:.86rem;background:var(--bg)}
  .field input:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}

  .stat-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
  .stat{padding:16px 18px;display:flex;flex-direction:column;gap:3px}
  .stat .label{font-size:.74rem;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:.06em}
  .stat .value{font-size:1.55rem;font-weight:800;letter-spacing:-.03em;color:var(--ink)}
  .stat .hint{font-size:.75rem;color:var(--muted)}
  .data-note{margin-top:14px;display:flex;gap:10px;align-items:flex-start;padding:13px 15px;border-radius:14px;background:#fff8e6;border:1px solid #f5e2b0;font-size:.82rem;color:#7a5a12}
  .data-note svg{width:18px;height:18px;flex:none;margin-top:2px}

  /* ---------- PLANNER ---------- */
  .planner-layout{display:grid;grid-template-columns:1.4fr 1fr;gap:18px}
  .task-form{display:grid;grid-template-columns:1.5fr 1fr 1fr auto;gap:10px;margin-bottom:16px}
  .task-form input,.task-form select{padding:10px 12px;border-radius:11px;border:1px solid var(--line);font:inherit;font-size:.84rem;background:#fff;transition:border-color .18s,box-shadow .18s}
  .task-form input:focus,.task-form select:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12)}
  .task-list{list-style:none;margin:0;padding:0;display:grid;gap:8px}
  .task{display:flex;gap:12px;align-items:center;padding:12px 14px;border:1px solid var(--line);border-radius:13px;background:#fff;transition:.2s;animation:fadeUp .3s ease both}
  .task:hover{border-color:#c9cdee;box-shadow:0 10px 26px -18px rgba(16,24,40,.4)}
  .task.done{opacity:.55;background:var(--bg)}
  .task.done .t-title{text-decoration:line-through}
  .task.overdue{border-left:3px solid #ef4444;background:#fffbfa}
  .task input[type=checkbox]{width:18px;height:18px;accent-color:var(--brand);cursor:pointer;flex:none}
  .task .t-body{flex:1;min-width:0}
  .task .t-title{font-size:.88rem;font-weight:600}
  .task .t-meta{font-size:.75rem;color:var(--muted);display:flex;gap:8px;flex-wrap:wrap;margin-top:3px;align-items:center}
  .task .t-del{background:none;border:0;color:var(--muted);cursor:pointer;font-size:1.1rem;line-height:1;padding:4px;transition:.18s}
  .task .t-del:hover{color:var(--danger);transform:scale(1.15)}
  .priority{display:inline-block;padding:2px 8px;border-radius:999px;font-size:.68rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em}
  .priority.high{background:#fef3f2;color:#b42318}
  .priority.medium{background:#fff8e6;color:#b54708}
  .priority.low{background:#ecfdf3;color:#027a48}
  .badge-overdue{display:inline-block;padding:2px 8px;border-radius:999px;background:#fef3f2;color:#b42318;font-size:.68rem;font-weight:700}
  .badge-today{display:inline-block;padding:2px 8px;border-radius:999px;background:#fff8e6;color:#b54708;font-size:.68rem;font-weight:700}
  .progress{height:8px;border-radius:999px;background:var(--bg);overflow:hidden;margin-top:10px}
  .progress > i{display:block;height:100%;background:linear-gradient(90deg,var(--brand),var(--brand-2));border-radius:999px;transition:width .45s cubic-bezier(.2,.7,.2,1)}

  /* ---------- COMMUNITY ---------- */
  .comm-layout{display:grid;grid-template-columns:1.5fr 1fr;gap:18px}
  .feed{display:grid;gap:14px}
  .post{padding:18px;transition:transform .2s,box-shadow .2s}
  .post:hover{transform:translateY(-2px);box-shadow:0 18px 40px -22px rgba(16,24,40,.3)}
  .post-head{display:flex;gap:10px;align-items:center;margin-bottom:8px}
  .post-avatar{width:36px;height:36px;border-radius:50%;background:var(--brand-soft);color:var(--brand);display:grid;place-items:center;font-weight:700;font-size:.78rem;flex:none}
  .post-author{font-size:.86rem;font-weight:600}
  .post-meta{font-size:.74rem;color:var(--muted)}
  .post-tag{display:inline-block;padding:3px 9px;border-radius:999px;background:var(--brand-soft);color:var(--brand);font-size:.7rem;font-weight:700;margin-bottom:8px}
  .post h3{margin:0 0 6px;font-size:.96rem;letter-spacing:-.01em}
  .post p{margin:0 0 12px;font-size:.85rem;color:var(--muted)}
  .post-actions{display:flex;gap:14px;font-size:.78rem;color:var(--muted)}
  .post-actions button{background:none;border:0;font:inherit;color:inherit;cursor:pointer;display:inline-flex;gap:5px;align-items:center;transition:.18s;padding:4px 6px;border-radius:8px}
  .post-actions button:hover{color:var(--brand);background:var(--brand-soft)}
  .post-actions button.liked{color:var(--brand);font-weight:700}
  .post-replies{margin-top:12px;padding-top:12px;border-top:1px solid var(--line);display:grid;gap:10px;animation:fadeUp .25s ease}
  .reply-list{display:grid;gap:8px}
  .reply{font-size:.82rem;color:var(--muted);background:var(--bg);padding:9px 12px;border-radius:11px}
  .reply strong{color:var(--ink);margin-right:6px}
  .reply-form{display:flex;gap:8px}
  .reply-form input{flex:1;padding:9px 12px;border-radius:10px;border:1px solid var(--line);font:inherit;font-size:.84rem;background:var(--bg)}
  .reply-form input:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}

  /* ---------- LIBRARY ---------- */
  .library-layout{display:grid;grid-template-columns:230px 1fr;gap:18px}
  .tree{padding:14px}
  .tree h4{margin:0 0 8px;font-size:.74rem;text-transform:uppercase;letter-spacing:.08em;color:var(--muted)}
  .tree ul{list-style:none;margin:0 0 14px;padding:0;display:grid;gap:2px}
  .tree button{
    width:100%;text-align:left;background:none;border:0;font:inherit;font-size:.84rem;
    padding:8px 10px;border-radius:9px;cursor:pointer;color:var(--muted);transition:.15s;
  }
  .tree button:hover{background:var(--bg);color:var(--ink)}
  .tree button.active{background:var(--brand-soft);color:var(--brand);font-weight:600}
  .lib-card{padding:16px;display:flex;gap:14px;align-items:flex-start;transition:transform .2s,box-shadow .2s}
  .lib-card:hover{transform:translateY(-2px);box-shadow:0 18px 40px -22px rgba(16,24,40,.3)}
  .lib-ico{width:44px;height:44px;border-radius:12px;background:var(--brand-soft);color:var(--brand);display:grid;place-items:center;flex:none}
  .lib-ico svg{width:21px;height:21px}
  .lib-body{flex:1;min-width:0}
  .lib-body h3{margin:0 0 3px;font-size:.92rem}
  .lib-body .sub{font-size:.78rem;color:var(--muted);margin:0 0 8px}
  .lib-tags{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px}
  .lib-tags span{padding:3px 9px;border-radius:999px;background:var(--bg);border:1px solid var(--line);font-size:.7rem;color:var(--muted)}

  /* ---------- ACCOUNT ---------- */
  .account-layout{display:grid;grid-template-columns:280px 1fr;gap:18px;align-items:start}
  .profile-card{padding:22px;text-align:center}
  .profile-avatar{width:74px;height:74px;border-radius:50%;margin:0 auto 12px;display:grid;place-items:center;background:linear-gradient(135deg,var(--brand),var(--brand-2));color:#fff;font-size:1.3rem;font-weight:800;box-shadow:0 14px 30px -14px rgba(79,70,229,.8)}
  .profile-card h3{margin:0 0 3px;font-size:1.02rem}
  .profile-card .email{font-size:.8rem;color:var(--muted);margin:0 0 14px}
  .profile-meta{display:grid;gap:8px;text-align:left;margin-top:14px;padding-top:14px;border-top:1px solid var(--line)}
  .profile-meta div{display:flex;justify-content:space-between;font-size:.8rem;gap:10px}
  .profile-meta span:first-child{color:var(--muted)}
  .tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:16px}
  .tab-btn{padding:9px 15px;border-radius:11px;border:1px solid var(--line);background:#fff;font:inherit;font-size:.84rem;font-weight:600;color:var(--muted);cursor:pointer;transition:.18s}
  .tab-btn:hover{border-color:#c9cdee;color:var(--ink);transform:translateY(-1px)}
  .tab-btn.active{background:var(--brand);border-color:var(--brand);color:#fff;box-shadow:0 8px 18px -10px rgba(79,70,229,.8)}
  .tab-panel{padding:18px;animation:fadeUp .25s ease}
  .tab-panel h3{margin:0 0 10px;font-size:.94rem}
  .saved-item{display:flex;gap:12px;align-items:center;padding:12px 0;border-bottom:1px solid var(--line)}
  .saved-item:last-child{border-bottom:0}
  .saved-item .s-ico{width:38px;height:38px;border-radius:10px;background:var(--brand-soft);color:var(--brand);display:grid;place-items:center;flex:none;font-weight:700}
  .saved-item .s-ico svg{width:18px;height:18px}
  .saved-item .s-body{flex:1;min-width:0}
  .saved-item .s-body strong{display:block;font-size:.86rem}
  .saved-item .s-body span{font-size:.76rem;color:var(--muted)}
  .toggle-row{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid var(--line);font-size:.86rem;gap:12px}
  .toggle-row:last-child{border-bottom:0}
  .switch{position:relative;width:42px;height:24px;flex:none;display:inline-block}
  .switch input{opacity:0;width:0;height:0;position:absolute}
  .slider{position:absolute;inset:0;background:#d5d8e8;border-radius:999px;cursor:pointer;transition:.25s}
  .slider::before{content:"";position:absolute;width:18px;height:18px;left:3px;top:3px;background:#fff;border-radius:50%;transition:.25s cubic-bezier(.2,.7,.2,1)}
  .switch input:checked + .slider{background:var(--brand)}
  .switch input:checked + .slider::before{transform:translateX(18px)}
  .pref-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px;padding-top:16px;border-top:1px solid var(--line)}

  /* ---------- SEARCH ---------- */
  .search-group{margin-bottom:28px}
  .search-group h2{font-size:1rem;margin:0 0 12px;display:flex;align-items:center;gap:8px}
  .search-group h2 .count{font-size:.72rem;background:var(--brand-soft);color:var(--brand);padding:2px 8px;border-radius:999px}
  .search-list{display:grid;gap:10px}
  .search-result{display:flex;gap:12px;align-items:center;padding:14px 16px;text-decoration:none;color:inherit;transition:transform .2s,box-shadow .2s,border-color .2s;animation:fadeUp .3s ease both}
  .search-result:hover{transform:translateY(-2px);border-color:#d5d8f7;box-shadow:0 16px 36px -20px rgba(79,70,229,.45)}
  .sr-icon{width:38px;height:38px;border-radius:11px;background:var(--brand-soft);color:var(--brand);display:grid;place-items:center;flex:none}
  .sr-icon svg{width:18px;height:18px}
  .sr-body{flex:1;min-width:0;display:grid;gap:2px}
  .sr-body strong{font-size:.9rem}
  .sr-body span{font-size:.78rem;color:var(--muted)}
  .sr-arrow{color:var(--muted);transition:transform .2s}
  .search-result:hover .sr-arrow{transform:translateX(3px);color:var(--brand)}

  /* ---------- DOCS (support / legal) ---------- */
  .doc-layout{display:grid;grid-template-columns:230px 1fr;gap:18px;align-items:start}
  .doc-nav{padding:16px}
  .doc-nav h4{margin:0 0 8px;font-size:.72rem;text-transform:uppercase;letter-spacing:.08em;color:var(--muted)}
  .doc-nav ul{list-style:none;margin:0 0 16px;padding:0;display:grid;gap:2px}
  .doc-nav a{display:block;padding:8px 11px;border-radius:9px;text-decoration:none;font-size:.84rem;color:var(--muted);transition:.15s}
  .doc-nav a:hover{background:var(--bg);color:var(--ink)}
  .doc-nav a.active{background:var(--brand-soft);color:var(--brand);font-weight:600}
  .doc-content{padding:26px 28px}
  .doc-content h2{font-size:1.05rem;margin:24px 0 10px;letter-spacing:-.01em}
  .doc-content h2:first-child{margin-top:0}
  .doc-content p,.doc-content li{font-size:.88rem;color:var(--muted);line-height:1.7}
  .doc-content a{color:var(--brand);font-weight:600}
  .doc-lead{font-size:.95rem !important;color:var(--ink) !important}
  .doc-list{padding-left:18px;display:grid;gap:8px;margin:0}
  .help-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:18px 0}
  .help-card{display:grid;gap:3px;padding:16px;border:1px solid var(--line);border-radius:14px;text-decoration:none;color:inherit;transition:.2s}
  .help-card:hover{border-color:#d5d8f7;transform:translateY(-3px);box-shadow:0 16px 36px -20px rgba(79,70,229,.4)}
  .help-card strong{font-size:.88rem}
  .help-card span{font-size:.78rem;color:var(--muted)}
  .faq{border:1px solid var(--line);border-radius:12px;margin-bottom:10px;overflow:hidden;background:#fff;transition:border-color .2s}
  .faq[open]{border-color:#d5d8f7}
  .faq summary{padding:13px 16px;cursor:pointer;font-size:.88rem;font-weight:600;list-style:none;display:flex;justify-content:space-between;align-items:center;gap:10px}
  .faq summary::-webkit-details-marker{display:none}
  .faq summary::after{content:'+';font-size:1.1rem;color:var(--muted);transition:transform .25s}
  .faq[open] summary::after{transform:rotate(45deg)}
  .faq p{margin:0;padding:0 16px 14px;font-size:.85rem;color:var(--muted)}
  .doc-form{display:grid;gap:14px;max-width:560px}
  .doc-form label{display:grid;gap:6px;font-size:.78rem;font-weight:600;color:var(--muted)}
  .doc-form input,.doc-form textarea,.doc-form select{padding:11px 13px;border-radius:11px;border:1px solid var(--line);font:inherit;font-size:.88rem;background:var(--bg);transition:border-color .18s,box-shadow .18s}
  .doc-form input:focus,.doc-form textarea:focus,.doc-form select:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}
  .doc-success{padding:18px;border-radius:14px;background:#ecfdf3;border:1px solid #a6f4c5;color:#027a48;font-size:.86rem;animation:popIn .3s ease}
  .doc-success p{margin:6px 0 0;color:#027a48}

  /* ---------- FOOTER ---------- */
  .site-footer{background:#0f1222;color:#c3c7dd;padding:52px 0 24px;margin-top:20px}
  .footer-grid{display:grid;grid-template-columns:1.6fr 1fr 1fr 1fr;gap:32px}
  .site-footer .brand{color:#fff;margin-bottom:12px}
  .site-footer p{margin:0;font-size:.84rem;color:#8e94b4;max-width:38ch;line-height:1.65}
  .site-footer h4{margin:0 0 12px;font-size:.74rem;text-transform:uppercase;letter-spacing:.1em;color:#fff;font-weight:700}
  .site-footer ul{list-style:none;margin:0;padding:0;display:grid;gap:9px}
  .site-footer ul a{text-decoration:none;font-size:.84rem;color:#a9aec9;transition:.18s;display:inline-block}
  .site-footer ul a:hover{color:#fff;transform:translateX(3px)}
  .socials{display:flex;gap:9px;margin-top:16px}
  .socials a{width:36px;height:36px;border-radius:10px;display:grid;place-items:center;background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.1);color:#c3c7dd;transition:.2s}
  .socials a:hover{background:var(--brand);color:#fff;border-color:var(--brand);transform:translateY(-2px)}
  .socials svg{width:16px;height:16px}
  .footer-bottom{margin-top:38px;padding-top:20px;border-top:1px solid rgba(255,255,255,.1);display:flex;justify-content:space-between;gap:14px;flex-wrap:wrap;font-size:.78rem;color:#7d83a3}

  /* ---------- MODALS / TOAST ---------- */
  .modal-backdrop{position:fixed;inset:0;background:rgba(15,18,34,.55);display:grid;place-items:center;padding:20px;z-index:150;backdrop-filter:blur(4px);animation:popIn .2s ease}
  .modal{position:relative;width:min(440px,100%);background:#fff;border-radius:20px;padding:26px;box-shadow:0 30px 80px -20px rgba(0,0,0,.5);max-height:90vh;overflow:auto;animation:popIn .25s cubic-bezier(.2,.7,.2,1)}
  .modal-close{position:absolute;top:13px;right:13px;width:34px;height:34px;border-radius:10px;border:1px solid var(--line);background:#fff;cursor:pointer;color:var(--muted);font-size:1rem;line-height:1;display:grid;place-items:center;transition:.18s}
  .modal-close:hover{background:var(--bg);color:var(--ink)}
  .modal h3{margin:0 0 5px;font-size:1.14rem;letter-spacing:-.02em}
  .modal .muted{margin:0 0 18px;font-size:.85rem;color:var(--muted)}
  .modal label{display:grid;gap:6px;font-size:.78rem;font-weight:600;color:var(--muted);margin-bottom:12px}
  .modal input{width:100%;padding:11px 13px;border-radius:11px;border:1px solid var(--line);font:inherit;font-size:.88rem;background:var(--bg);transition:border-color .18s,box-shadow .18s}
  .modal input:focus{outline:none;border-color:#c9cdee;box-shadow:0 0 0 3px rgba(79,70,229,.12);background:#fff}
  .modal-note{margin:14px 0 8px;font-size:.75rem;color:var(--muted);text-align:center;line-height:1.5}

  .auth-tabs{display:flex;gap:6px;margin-bottom:18px;background:var(--bg);padding:4px;border-radius:12px}
  .auth-tab{flex:1;padding:9px;border-radius:9px;border:0;background:none;font:inherit;font-size:.84rem;font-weight:600;color:var(--muted);cursor:pointer;transition:.2s}
  .auth-tab.active{background:#fff;color:var(--ink);box-shadow:0 2px 8px -2px rgba(16,24,40,.2)}
  .form-error{margin:0 0 12px;padding:10px 12px;border-radius:10px;background:#fef3f2;border:1px solid #fecdca;color:#b42318;font-size:.8rem;font-weight:600}
  .auth-divider{display:flex;align-items:center;gap:12px;margin:16px 0;color:var(--muted);font-size:.74rem;text-transform:uppercase;letter-spacing:.08em}
  .auth-divider::before,.auth-divider::after{content:"";flex:1;height:1px;background:var(--line)}

  .toast{
    position:fixed;left:50%;bottom:26px;transform:translate(-50%,20px);
    background:#0f1222;color:#fff;padding:11px 18px;border-radius:12px;
    font-size:.84rem;z-index:300;opacity:0;pointer-events:none;transition:.28s cubic-bezier(.2,.7,.2,1);
    box-shadow:0 18px 40px -12px rgba(0,0,0,.5);max-width:90vw;text-align:center;
  }
  .toast.show{opacity:1;transform:translate(-50%,0)}

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:1180px){
    .nav-links{display:none}
    .menu-toggle{display:grid}
  }
  @media (max-width:980px){
    .grid-3,.grid-4{grid-template-columns:repeat(2,1fr)}
    .stat-grid{grid-template-columns:repeat(2,1fr)}
    .planner-layout,.comm-layout,.library-layout,.account-layout,.doc-layout{grid-template-columns:1fr}
    .footer-grid{grid-template-columns:1fr 1fr;gap:28px}
    .help-grid{grid-template-columns:1fr}
  }
  @media (max-width:640px){
    section{padding:36px 0}
    .container{width:min(1180px,100% - 32px)}
    .grid-3,.grid-2,.grid-4{grid-template-columns:1fr}
    .hero{padding:46px 0 54px}
    .hero-search{flex-direction:column;padding:10px}
    .hero-search .btn{width:100%}
    .task-form{grid-template-columns:1fr}
    .footer-grid{grid-template-columns:1fr}
    .section-head{align-items:flex-start}
    .chat-window{height:360px}
    .doc-content{padding:20px}
  }
</style>
</head>
<body data-auth="guest">

<a class="skip" href="#main">Skip to content</a>

<!-- ============================================================
     HEADER
============================================================ -->
<header class="site-header">
  <nav class="nav container" aria-label="Primary">
    <a class="brand" href="#/home">
      <span class="brand-mark" aria-hidden="true">S</span>
      <span>StudyHub</span>
    </a>

    <ul class="nav-links" id="desktopNav">
      <li><a class="nav-item" href="#/home" data-nav="home">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 10.5 12 3l9 7.5"/><path d="M5 9.5V21h14V9.5"/></svg>
        <span class="nav-label">Home</span>
      </a></li>
      <li><a class="nav-item" href="#/materials" data-nav="materials">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>
        <span class="nav-label">Study Materials</span>
      </a></li>
      <li><a class="nav-item" href="#/past-questions" data-nav="past-questions">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 2h6a2 2 0 0 1 2 2v1h1a2 2 0 0 1 2 2v13a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h1V4a2 2 0 0 1 2-2z"/><path d="m9 13 2 2 4-4"/></svg>
        <span class="nav-label">Past Questions</span>
      </a></li>
      <li><a class="nav-item" href="#/ai" data-nav="ai">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l1.9 5.1L19 10l-5.1 1.9L12 17l-1.9-5.1L5 10l5.1-1.9z"/><path d="M18.5 15.5l.7 1.9 1.8.6-1.8.6-.7 1.9-.7-1.9-1.8-.6 1.8-.6z"/></svg>
        <span class="nav-label">AI Assistant</span>
      </a></li>
      <li><a class="nav-item" href="#/cgpa" data-nav="cgpa">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M8 6h8"/><path d="M8 11h.01M12 11h.01M16 11h.01M8 15h.01M12 15h.01M16 15h.01M8 19h.01M12 19h.01M16 19h.01"/></svg>
        <span class="nav-label">CGPA Calculator</span>
      </a></li>
      <li><a class="nav-item" href="#/planner" data-nav="planner">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 11h18"/></svg>
        <span class="nav-label">Study Planner</span>
      </a></li>
      <li><a class="nav-item" href="#/community" data-nav="community">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9.5" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.9"/></svg>
        <span class="nav-label">Community</span>
      </a></li>
      <li><a class="nav-item" href="#/library" data-nav="library">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 7v10a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V7"/><path d="M3 7l2-4h14l2 4"/><path d="M9 11h6"/></svg>
        <span class="nav-label">Digital Library</span>
      </a></li>
      <li><a class="nav-item" href="#/account" data-nav="account">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        <span class="nav-label">My Account</span>
      </a></li>
    </ul>

    <div class="nav-actions">
      <button class="icon-btn" id="navSearchBtn" aria-label="Search" aria-expanded="false">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg>
      </button>

      <div class="menu-wrap">
        <button class="icon-btn" id="notifBtn" aria-label="Notifications" aria-expanded="false">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8a6 6 0 1 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.7 21a2 2 0 0 1-3.4 0"/></svg>
          <span class="dot" id="notifDot" hidden></span>
        </button>
        <div class="dropdown" id="notifMenu" hidden></div>
      </div>

      <div class="menu-wrap">
        <button class="btn btn-primary only-guest" id="loginBtn">Log in</button>
        <button class="avatar only-student js-avatar" id="avatarBtn" aria-label="Account menu" aria-expanded="false">SH</button>
        <div class="dropdown" id="profileMenu" hidden>
          <div class="dd-head">
            <div>
              <strong class="js-user-name">Student</strong>
              <span class="js-user-email">student@studyhub.app</span>
            </div>
          </div>
          <a class="dd-item" href="#/account" style="display:block;text-decoration:none">My Account</a>
          <button class="dd-item js-logout">Sign out</button>
        </div>
      </div>

      <button class="icon-btn menu-toggle" id="menuToggle" aria-label="Open menu" aria-expanded="false" aria-controls="mobileMenu">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M4 7h16M4 12h16M4 17h16"/></svg>
      </button>
    </div>
  </nav>

  <div class="nav-search" id="navSearch" hidden>
    <div class="container">
      <form role="search" id="navSearchForm">
        <input type="search" id="navSearchInput" placeholder="Search courses, notes, topics…" aria-label="Search courses, notes and topics">
        <button class="btn btn-primary" type="submit">Search</button>
      </form>
    </div>
  </div>

  <div class="mobile-menu" id="mobileMenu" hidden>
    <div class="container">
      <ul>
        <li><a href="#/home" data-nav="home">Home</a></li>
        <li><a href="#/materials" data-nav="materials">Study Materials</a></li>
        <li><a href="#/past-questions" data-nav="past-questions">Past Questions</a></li>
        <li><a href="#/ai" data-nav="ai">AI Study Assistant</a></li>
        <li><a href="#/cgpa" data-nav="cgpa">CGPA Calculator</a></li>
        <li><a href="#/planner" data-nav="planner">My Study Planner</a></li>
        <li><a href="#/community" data-nav="community">Community</a></li>
        <li><a href="#/library" data-nav="library">Digital Library</a></li>
        <li><a href="#/account" data-nav="account">My Account</a></li>
      </ul>
      <div class="m-actions">
        <button class="btn btn-primary btn-block only-guest js-open-login">Log in / Create account</button>
        <button class="btn btn-outline btn-block only-student js-logout">Sign out</button>
      </div>
    </div>
  </div>
</header>

<main id="main">

  <!-- ============================================================
       HOME
  ============================================================ -->
  <section class="page active" id="page-home">
    <div class="hero">
      <div class="orb orb-1" aria-hidden="true"></div>
      <div class="orb orb-2" aria-hidden="true"></div>
      <div class="container hero-inner">
        <p class="eyebrow">Your academic companion</p>
        <h1>Study smarter. Prepare with confidence.</h1>
        <p class="lead">Access study materials, practise past questions, organize your learning, and get explanations from an AI study assistant.</p>

        <form class="hero-search" id="heroSearchForm" role="search">
          <div class="field">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg>
            <input id="heroSearchInput" type="search" placeholder="Search courses, notes, topics..." aria-label="Search courses, notes and topics">
          </div>
          <button class="btn btn-primary" type="submit">Search</button>
        </form>

        <div class="hero-cta">
          <a class="btn btn-light" href="#/materials">Explore materials →</a>
          <a class="btn btn-ghost" href="#/ai">Try AI Assistant</a>
        </div>
        <p class="hero-foot">Learn at your pace. Prepare with confidence.</p>
      </div>
    </div>

    <section>
      <div class="container">
        <div class="section-head">
          <div><h2>Quick access</h2><p>Your core study tools, one tap away.</p></div>
        </div>
        <div class="grid-3">
          <a class="card feature" href="#/materials">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></span>
            <h3>Study Materials</h3><p>Notes, textbooks and summaries.</p>
            <span class="go">Explore →</span>
          </a>
          <a class="card feature" href="#/past-questions">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/><path d="M8 13h8M8 17h5"/></svg></span>
            <h3>Past Questions</h3><p>Prepare with previous exams.</p>
            <span class="go">Practise →</span>
          </a>
          <a class="card feature" href="#/ai">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l1.9 5.1L19 10l-5.1 1.9L12 17l-1.9-5.1L5 10l5.1-1.9z"/><path d="M18.5 15.5l.7 1.9 1.8.6-1.8.6-.7 1.9-.7-1.9-1.8-.6 1.8-.6z"/></svg></span>
            <h3>AI Assistant</h3><p>Get explanations and summaries.</p>
            <span class="go">Ask AI →</span>
          </a>
          <a class="card feature" href="#/cgpa">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="2" width="16" height="20" rx="2"/><path d="M8 6h8"/><path d="M8 11h.01M12 11h.01M16 11h.01M8 15h.01M12 15h.01M16 15h.01M8 19h.01M12 19h.01M16 19h.01"/></svg></span>
            <h3>CGPA Calculator</h3><p>Calculate your academic performance.</p>
            <span class="go">Calculate →</span>
          </a>
          <a class="card feature" href="#/planner">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 11h18"/></svg></span>
            <h3>Study Planner</h3><p>Organize your study schedule.</p>
            <span class="go">Plan →</span>
          </a>
          <a class="card feature" href="#/community">
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9.5" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.9"/></svg></span>
            <h3>Community</h3><p>Connect with fellow students.</p>
            <span class="go">Join →</span>
          </a>
        </div>
      </div>
    </section>

    <section>
      <div class="container">
        <div class="section-head">
          <div><h2>Continue where you left off</h2><p>Your recent activity, synced to your account.</p></div>
        </div>
        <div class="card empty only-guest">
          <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20v-6"/><path d="M4 20h16"/><path d="M6 20V9l6-5 6 5v11"/></svg></span>
          <h3>Create a free account to save your progress</h3>
          <p>Keep your opened materials, quiz history, saved notes and in-progress courses in one place.</p>
          <div class="actions"><button class="btn btn-primary js-open-login">Create free account</button></div>
        </div>
        <div class="card empty only-student">
          <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></span>
          <h3>Your learning activity will appear here</h3>
          <p>Open a material, attempt a quiz or save a note and it will show up in this space.</p>
          <div class="chip-row"><span class="chip">Recently opened materials</span><span class="chip">Last attempted quiz</span><span class="chip">Saved notes</span><span class="chip">In-progress courses</span></div>
        </div>
      </div>
    </section>

    <section>
      <div class="container">
        <div class="section-head">
          <div><h2>Popular study materials</h2><p>Recently added and most-accessed resources.</p></div>
          <a class="link-more" href="#/materials">View all →</a>
        </div>
        <div class="grid-3">
          <article class="card material">
            <div class="thumb"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></div>
            <div class="body"><p class="meta">ACC 101 · PDF Notes</p><h3>Introduction to Financial Accounting</h3><p class="type">Notes, worked examples and chapter summaries.</p></div>
          </article>
          <article class="card material">
            <div class="thumb"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/><path d="M8 13h8M8 17h5"/></svg></div>
            <div class="body"><p class="meta">ECO 101 · Study Guide</p><h3>Principles of Economics</h3><p class="type">Micro and macro fundamentals with revision checklists.</p></div>
          </article>
          <article class="card material">
            <div class="thumb"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M8 9h8M8 13h5"/></svg></div>
            <div class="body"><p class="meta">BUS 101 · Course Summary</p><h3>Introduction to Business Management</h3><p class="type">Condensed summary covering all core modules.</p></div>
          </article>
        </div>
        <p class="note">Illustrative examples, not actual uploaded resources.</p>
      </div>
    </section>
  </section>

  <!-- ============================================================
       STUDY MATERIALS
  ============================================================ -->
  <section class="page" id="page-materials">
    <div class="page-head">
      <div class="container inner">
        <h1>Study Materials</h1>
        <p>Notes, guides, textbooks and summaries — organised by course code and type.</p>
      </div>
    </div>
    <section>
      <div class="container">
        <div class="toolbar">
          <input type="search" id="matSearch" placeholder="Search by title, course code or topic…" aria-label="Search materials">
          <div class="filters" id="matFilters">
            <button class="chip clickable active" data-type="all">All</button>
            <button class="chip clickable" data-type="notes">Notes</button>
            <button class="chip clickable" data-type="guide">Guides</button>
            <button class="chip clickable" data-type="textbook">Textbooks</button>
            <button class="chip clickable" data-type="summary">Summaries</button>
          </div>
        </div>
        <div class="grid-3" id="matGrid"></div>
        <div class="card empty" id="matEmpty" hidden>
          <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg></span>
          <h3>No materials match your search</h3>
          <p>Try a different keyword or clear the filters.</p>
          <div class="actions"><button class="btn btn-outline" id="matClear">Clear filters</button></div>
        </div>
        <p class="note">Materials are illustrative samples. Connect your backend to serve real uploads.</p>
      </div>
    </section>
  </section>

  <!-- ============================================================
       PAST QUESTIONS
  ============================================================ -->
  <section class="page" id="page-past-questions">
    <div class="page-head">
      <div class="container inner">
        <h1>Past Questions</h1>
        <p>Practise with previous exams and short practice tests.</p>
      </div>
    </div>
    <section>
      <div class="container">
        <div class="grid-2">
          <div>
            <div class="section-head"><div><h2>Past papers</h2><p>Filter by course code or year.</p></div></div>
            <div class="toolbar">
              <input type="search" id="pqSearch" placeholder="Search course code or title…" aria-label="Search past questions">
              <select id="pqYear" aria-label="Filter by year">
                <option value="all">All years</option>
                <option value="2024">2024</option>
                <option value="2023">2023</option>
                <option value="2022">2022</option>
              </select>
            </div>
            <div class="feed" id="pqList"></div>
          </div>

          <div>
            <div class="section-head"><div><h2>Practice quiz</h2><p>Attempt a short sample test and see your score.</p></div></div>
            <div id="quizBox"></div>
          </div>
        </div>
      </div>
    </section>
  </section>

  <!-- ============================================================
       AI STUDY ASSISTANT
  ============================================================ -->
  <section class="page" id="page-ai">
    <div class="page-head">
      <div class="container inner">
        <h1>AI Study Assistant</h1>
        <p>Ask questions, request summaries, and generate practice prompts. Mock responses are used in this demo.</p>
      </div>
    </div>
    <section>
      <div class="container chat-wrap">
        <div class="prompt-chips">
          <button class="chip clickable" data-prompt="Summarise the difference between fixed and variable costs.">Summarise: fixed vs variable costs</button>
          <button class="chip clickable" data-prompt="Explain the accounting equation with an example.">Explain accounting equation</button>
          <button class="chip clickable" data-prompt="Give me 3 practice questions on business management.">3 practice questions</button>
          <button class="chip clickable" data-prompt="Create a 7-day study plan for ACC 101.">7-day study plan</button>
        </div>

        <div class="chat-window" id="chatWindow" aria-live="polite">
          <div class="msg ai">Hi 👋 I'm your StudyHub assistant. Ask me to explain a concept, summarise a topic, or generate practice questions.</div>
        </div>

        <form class="chat-input" id="chatForm">
          <input type="text" id="chatInput" placeholder="Ask a study question…" aria-label="Ask the AI assistant">
          <button class="btn btn-primary" type="submit">Send</button>
        </form>
        <p class="note">This is a front-end demo. Connect a real AI endpoint to replace the mocked replies.</p>
      </div>
    </section>
  </section>

  <!-- ============================================================
       CGPA CALCULATOR
  ============================================================ -->
  <section class="page" id="page-cgpa">
    <div class="page-head">
      <div class="container inner">
        <h1>CGPA Calculator</h1>
        <p>Add your courses, credits and grades to calculate semester GPA and cumulative CGPA.</p>
      </div>
    </div>
    <section>
      <div class="container">
        <div class="grid-2">
          <div>
            <div class="section-head"><div><h2>Course results</h2><p>Grade points follow a standard 5.0 scale.</p></div></div>
            <div class="card table-wrap">
              <table class="table">
                <thead><tr><th>Course</th><th>Credits</th><th>Grade</th><th></th></tr></thead>
                <tbody id="cgpaRows"></tbody>
              </table>
            </div>
            <div class="cgpa-actions">
              <button class="btn btn-outline" id="cgpaAdd">+ Add course</button>
              <button class="btn btn-danger" id="cgpaClear">Clear all</button>
            </div>
          </div>

          <div>
            <div class="section-head"><div><h2>Result</h2><p>Updates automatically as you edit.</p></div></div>
            <div class="stat-grid" style="grid-template-columns:1fr 1fr">
              <div class="card stat"><span class="label">Semester GPA</span><span class="value" id="gpaVal">—</span><span class="hint" id="gpaHint">Add courses to calculate</span></div>
              <div class="card stat"><span class="label">Total credits</span><span class="value" id="credVal">—</span><span class="hint">Across listed courses</span></div>
            </div>
            <div class="card" style="padding:18px;margin-top:14px">
              <h3 style="margin:0 0 10px;font-size:.94rem">Cumulative CGPA</h3>
              <p style="margin:0 0 10px;font-size:.82rem;color:var(--muted)">Enter your previous CGPA and total credits to combine with this semester.</p>
              <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
                <div class="field">
                  <label for="prevCgpa">Previous CGPA</label>
                  <input id="prevCgpa" type="number" step="0.01" min="0" max="5" placeholder="e.g. 3.45">
                  <p class="field-error" id="prevCgpaError" hidden>Must be between 0.00 and 5.00</p>
                </div>
                <div class="field">
                  <label for="prevCred">Previous credits</label>
                  <input id="prevCred" type="number" step="1" min="0" placeholder="e.g. 60">
                  <p class="field-error" id="prevCredError" hidden>Must be greater than 0</p>
                </div>
              </div>
              <button class="btn btn-primary btn-block" id="cgpaCombine" style="margin-top:12px">Recalculate CGPA</button>
              <div class="stat" style="margin-top:12px;border:1px solid var(--line);border-radius:14px">
                <span class="label">Cumulative CGPA</span>
                <span class="value" id="cumVal">—</span>
              </div>
            </div>

            <div class="data-note" style="margin-top:14px">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 8h.01M11 12h1v4h1"/></svg>
              <span>Calculations run entirely in your browser. Nothing is sent to a server.</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </section>

  <!-- ============================================================
       MY STUDY PLANNER
  ============================================================ -->
  <section class="page" id="page-planner">
    <div class="page-head">
      <div class="container inner">
        <h1>My Study Planner</h1>
        <p>Keep track of deadlines, assignments and study sessions.</p>
      </div>
    </div>
    <section>
      <div class="container planner-layout">
        <div>
          <div class="section-head"><div><h2>Tasks &amp; deadlines</h2><p>Sorted by date — overdue items are highlighted.</p></div></div>
          <form class="task-form" id="taskForm">
            <input type="text" id="taskTitle" placeholder="Task title (e.g. ACC 101 assignment)" required>
            <input type="date" id="taskDate" required>
            <select id="taskPriority"><option value="medium">Medium priority</option><option value="high">High priority</option><option value="low">Low priority</option></select>
            <button class="btn btn-primary" type="submit">Add</button>
          </form>

          <div class="card" style="padding:16px">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:4px">
              <strong style="font-size:.86rem">Progress</strong>
              <span style="font-size:.78rem;color:var(--muted)" id="taskCount">0 / 0 done</span>
            </div>
            <div class="progress"><i id="taskProgress" style="width:0%"></i></div>
          </div>

          <ul class="task-list" id="taskList" style="margin-top:14px"></ul>
          <div class="card empty" id="taskEmpty" hidden>
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 11h18"/></svg></span>
            <h3>No tasks yet</h3>
            <p>Add your first assignment or study session above.</p>
          </div>
        </div>

        <div>
          <div class="section-head"><div><h2>Weekly timetable</h2><p>A simple weekly study grid.</p></div></div>
          <div class="card" style="padding:16px">
            <div class="grid-2" style="grid-template-columns:repeat(2,1fr);gap:10px">
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Monday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">ACC 101 · 6–8pm</p></div>
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Tuesday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">ECO 101 · 5–7pm</p></div>
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Wednesday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">Revision · 7–9pm</p></div>
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Thursday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">BUS 101 · 6–8pm</p></div>
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Friday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">Practice quiz · 4–5pm</p></div>
              <div class="card" style="padding:12px;box-shadow:none"><strong style="font-size:.8rem">Saturday</strong><p style="margin:4px 0 0;font-size:.78rem;color:var(--muted)">Group study · 10am–12pm</p></div>
            </div>
            <p class="note">Sample timetable. In a full build, sessions can be added and edited.</p>
          </div>
        </div>
      </div>
    </section>
  </section>

  <!-- ============================================================
       COMMUNITY
  ============================================================ -->
  <section class="page" id="page-community">
    <div class="page-head">
      <div class="container inner">
        <h1>Community</h1>
        <p>Discussions, answered questions and study groups from fellow students.</p>
      </div>
    </div>
    <section>
      <div class="container comm-layout">
        <div>
          <div class="section-head"><div><h2>Discussion feed</h2><p>Trending and recent conversations.</p></div></div>
          <form class="task-form" id="postForm" style="grid-template-columns:1fr 1fr auto">
            <input type="text" id="postTitle" placeholder="Ask a question or start a discussion…" required>
            <select id="postTag"><option>Study Tips</option><option>Accounting</option><option>Economics</option><option>Business</option><option>Exam Prep</option></select>
            <button class="btn btn-primary" type="submit">Post</button>
          </form>
          <div class="feed" id="feed"></div>
        </div>

        <aside>
          <div class="card" style="padding:18px;margin-bottom:14px">
            <h3 style="margin:0 0 10px;font-size:.9rem">Trending topics</h3>
            <div class="topic-chips">
              <span class="chip">Financial Accounting</span><span class="chip">Microeconomics</span><span class="chip">Exam Technique</span><span class="chip">Time Management</span><span class="chip">Research Writing</span>
            </div>
          </div>
          <div class="card" style="padding:18px">
            <h3 style="margin:0 0 10px;font-size:.9rem">Study groups</h3>
            <ul style="list-style:none;margin:0;padding:0;display:grid;gap:10px;font-size:.84rem">
              <li><strong>ACC 101 Evening Revision</strong><br><span style="color:var(--muted);font-size:.76rem">24 members</span></li>
              <li><strong>Economics Problem-Solving</strong><br><span style="color:var(--muted);font-size:.76rem">18 members</span></li>
              <li><strong>Business Management Circle</strong><br><span style="color:var(--muted);font-size:.76rem">15 members</span></li>
            </ul>
          </div>
        </aside>
      </div>
    </section>
  </section>

  <!-- ============================================================
       DIGITAL LIBRARY
  ============================================================ -->
  <section class="page" id="page-library">
    <div class="page-head">
      <div class="container inner">
        <h1>Digital Library</h1>
        <p>Organised learning resources — browse by faculty or search by title.</p>
      </div>
    </div>
    <section>
      <div class="container library-layout">
        <aside class="card tree">
          <h4>Faculties</h4>
          <ul id="libTree">
            <li><button class="active" data-cat="all">All resources</button></li>
            <li><button data-cat="business">Business &amp; Management</button></li>
            <li><button data-cat="science">Science &amp; Engineering</button></li>
            <li><button data-cat="arts">Arts &amp; Humanities</button></li>
            <li><button data-cat="tech">Technology</button></li>
          </ul>
          <h4>Resource type</h4>
          <ul id="libTypeTree">
            <li><button class="active" data-type="all">All types</button></li>
            <li><button data-type="textbook">Textbooks</button></li>
            <li><button data-type="journal">Journals</button></li>
            <li><button data-type="video">Videos</button></li>
          </ul>
        </aside>

        <div>
          <div class="toolbar">
            <input type="search" id="libSearch" placeholder="Search library…" aria-label="Search library">
          </div>
          <div class="feed" id="libList"></div>
          <div class="card empty" id="libEmpty" hidden>
            <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg></span>
            <h3>No resources found</h3>
            <p>Try another category or search term.</p>
          </div>
        </div>
      </div>
    </section>
  </section>

  <!-- ============================================================
       MY ACCOUNT
  ============================================================ -->
  <section class="page" id="page-account">
    <div class="page-head">
      <div class="container inner">
        <h1>My Account</h1>
        <p>Your profile, saved materials and preferences.</p>
      </div>
    </div>
    <section>
      <div class="container">
        <div class="card empty only-guest">
          <span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg></span>
          <h3>Sign in to view your account</h3>
          <p>Your profile, saved materials and preferences are only available after logging in.</p>
          <div class="actions"><button class="btn btn-primary js-open-login">Log in</button></div>
        </div>

        <div class="account-layout only-student">
          <aside class="card profile-card">
            <div class="profile-avatar js-profile-avatar">SH</div>
            <h3 class="js-user-name">Student</h3>
            <p class="email js-user-email">student@studyhub.app</p>
            <button class="btn btn-outline btn-sm btn-block" id="editProfileBtn">Edit profile</button>
            <div class="profile-meta">
              <div><span>University</span><span class="js-user-uni">Not set</span></div>
              <div><span>Programme</span><span class="js-user-prog">Not set</span></div>
              <div><span>Level</span><span class="js-user-level">Not set</span></div>
            </div>
          </aside>

          <div>
            <div class="tabs" id="accountTabs">
              <button class="tab-btn active" data-tab="saved">Saved materials</button>
              <button class="tab-btn" data-tab="quizzes">Quiz history</button>
              <button class="tab-btn" data-tab="prefs">Preferences</button>
            </div>

            <div class="card tab-panel" id="tab-saved">
              <h3>Saved materials</h3>
              <div id="savedList"></div>
              <div class="empty" id="savedEmpty" style="padding:20px">
                <p style="margin:0;font-size:.84rem;color:var(--muted)">Nothing saved yet. Use the Save button on any material or library resource.</p>
              </div>
            </div>

            <div class="card tab-panel" id="tab-quizzes" hidden>
              <h3>Quiz history</h3>
              <div id="quizHistory"></div>
              <p style="margin:10px 0 0;font-size:.82rem;color:var(--muted)" id="quizHistoryEmpty">No quiz attempts yet. Try the practice quiz under Past Questions.</p>
            </div>

            <div class="card tab-panel" id="tab-prefs" hidden>
              <h3>Preferences</h3>
              <div id="prefsPanel"></div>
              <div class="pref-actions">
                <button class="btn btn-outline js-logout">Sign out</button>
                <button class="btn btn-danger" id="deleteAccountBtn">Delete account</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </section>

  <!-- ============================================================
       SEARCH RESULTS
  ============================================================ -->
  <section class="page" id="page-search">
    <div class="page-head">
      <div class="container inner">
        <h1>Search</h1>
        <p id="searchMeta">Search across materials, past questions, the library, community and help articles.</p>
        <form class="hero-search" id="searchPageForm" style="margin-top:18px;max-width:640px" role="search">
          <div class="field">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg>
            <input id="searchPageInput" type="search" placeholder="Search courses, notes, topics…" aria-label="Search">
          </div>
          <button class="btn btn-primary" type="submit">Search</button>
        </form>
      </div>
    </div>
    <section>
      <div class="container" id="searchResults"></div>
    </section>
  </section>

  <!-- ============================================================
       DOC PAGES (support / legal)
  ============================================================ -->
  <section class="page" id="page-doc">
    <div class="page-head">
      <div class="container inner">
        <h1 id="docTitle">Help Centre</h1>
        <p id="docSub"></p>
      </div>
    </div>
    <section>
      <div class="container doc-layout">
        <aside class="card doc-nav" id="docNav"></aside>
        <div class="card doc-content" id="docContent"></div>
      </div>
    </section>
  </section>

</main>

<!-- ============================================================
     FOOTER
============================================================ -->
<footer class="site-footer">
  <div class="container">
    <div class="footer-grid">
      <div>
        <a class="brand" href="#/home"><span class="brand-mark" aria-hidden="true">S</span> StudyHub</a>
        <p>StudyHub is a study platform built for university students — materials, past questions, AI explanations, planning tools and a community in one place.</p>
        <div class="socials">
          <a href="#/support/contact" aria-label="StudyHub on X"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.2 2H21l-6.5 7.4L22 22h-6.3l-4.9-6.4L5 22H2.2l7-8L2 2h6.4l4.5 5.9zM17 20h1.6L7 4H5.3z"/></svg></a>
          <a href="#/support/contact" aria-label="StudyHub on Instagram"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg></a>
          <a href="#/support/contact" aria-label="StudyHub on LinkedIn"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M4.98 3.5A2.5 2.5 0 1 0 5 8.5a2.5 2.5 0 0 0 0-5zM3 9h4v12H3zM9 9h3.8v1.7h.05c.53-1 1.83-2.05 3.77-2.05C20.4 8.65 21 11 21 14.1V21h-4v-6.2c0-1.5-.03-3.4-2.07-3.4-2.07 0-2.39 1.62-2.39 3.3V21H9z"/></svg></a>
          <a href="#/support/contact" aria-label="StudyHub on YouTube"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M23 12s0-3.5-.45-5.2a2.7 2.7 0 0 0-1.9-1.9C18.9 4.5 12 4.5 12 4.5s-6.9 0-8.65.4a2.7 2.7 0 0 0-1.9 1.9C1 8.5 1 12 1 12s0 3.5.45 5.2a2.7 2.7 0 0 0 1.9 1.9c1.75.4 8.65.4 8.65.4s6.9 0 8.65-.4a2.7 2.7 0 0 0 1.9-1.9C23 15.5 23 12 23 12zM9.75 15.5v-7l6 3.5z"/></svg></a>
        </div>
      </div>
      <div>
        <h4>Platform</h4>
        <ul>
          <li><a href="#/materials">Study Materials</a></li>
          <li><a href="#/past-questions">Past Questions</a></li>
          <li><a href="#/ai">AI Study Assistant</a></li>
          <li><a href="#/cgpa">CGPA Calculator</a></li>
          <li><a href="#/planner">My Study Planner</a></li>
        </ul>
      </div>
      <div>
        <h4>Support</h4>
        <ul>
          <li><a href="#/support/help">Help Centre</a></li>
          <li><a href="#/support/faq">Frequently Asked Questions</a></li>
          <li><a href="#/support/contact">Contact Us</a></li>
          <li><a href="#/support/about">About StudyHub</a></li>
        </ul>
      </div>
      <div>
        <h4>Legal</h4>
        <ul>
          <li><a href="#/legal/privacy">Privacy Policy</a></li>
          <li><a href="#/legal/terms">Terms and Conditions</a></li>
          <li><a href="#/legal/cookies">Cookie Settings</a></li>
          <li><a href="#/legal/report">Report a Problem</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year">2025</span> StudyHub. All rights reserved.</span>
      <span>Built for university students.</span>
    </div>
  </div>
</footer>

<!-- ============================================================
     AUTH MODAL (log in / create account)
============================================================ -->
<div class="modal-backdrop" id="authModal" hidden>
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="authTitle">
    <button class="modal-close" data-close-modal aria-label="Close">✕</button>

    <div class="auth-tabs">
      <button class="auth-tab active" data-auth-tab="login">Log in</button>
      <button class="auth-tab" data-auth-tab="signup">Create account</button>
    </div>

    <h3 id="authTitle">Welcome back</h3>
    <p class="muted" id="authSub">Sign in to sync your materials, quizzes and study plan.</p>

    <form id="loginForm" class="auth-form">
      <label>Email<input id="loginEmail" type="email" autocomplete="email" required placeholder="you@university.edu"></label>
      <label>Password<input id="loginPass" type="password" autocomplete="current-password" required placeholder="••••••••"></label>
      <p class="form-error" id="loginError" hidden></p>
      <button class="btn btn-primary btn-block" type="submit">Log in</button>
    </form>

    <form id="signupForm" class="auth-form" hidden>
      <label>Full name<input id="suName" type="text" autocomplete="name" required placeholder="Ada Lovelace"></label>
      <label>Email<input id="suEmail" type="email" autocomplete="email" required placeholder="you@university.edu"></label>
      <label>Password<input id="suPass" type="password" autocomplete="new-password" required minlength="6" placeholder="At least 6 characters"></label>
      <label>Confirm password<input id="suPass2" type="password" autocomplete="new-password" required placeholder="Repeat password"></label>
      <p class="form-error" id="signupError" hidden></p>
      <button class="btn btn-primary btn-block" type="submit">Create account</button>
    </form>

    <div class="auth-divider"><span>or</span></div>
    <button class="btn btn-outline btn-block" id="demoLogin">Continue with demo account</button>
    <p class="modal-note">Demo credentials: demo@studyhub.app · demo1234</p>
  </div>
</div>

<!-- ============================================================
     EDIT PROFILE MODAL
============================================================ -->
<div class="modal-backdrop" id="profileModal" hidden>
  <div class="modal" role="dialog" aria-modal="true">
    <button class="modal-close" data-close-modal aria-label="Close">✕</button>
    <h3>Edit profile</h3>
    <p class="muted">Update your details. Changes are saved to this device.</p>
    <form id="profileForm">
      <label>Full name<input id="pfName" type="text" required placeholder="Ada Lovelace"></label>
      <label>University<input id="pfUni" type="text" placeholder="e.g. University of Lagos"></label>
      <label>Programme<input id="pfProg" type="text" placeholder="e.g. B.Sc. Accounting"></label>
      <label>Level<input id="pfLevel" type="text" placeholder="e.g. 300"></label>
      <button class="btn btn-primary btn-block" type="submit">Save changes</button>
    </form>
  </div>
</div>

<!-- ============================================================
     CONFIRM MODAL
============================================================ -->
<div class="modal-backdrop" id="confirmModal" hidden>
  <div class="modal" role="dialog" aria-modal="true">
    <h3 id="confirmTitle">Are you sure?</h3>
    <p class="muted" id="confirmText"></p>
    <div style="display:flex;gap:10px;justify-content:flex-end">
      <button class="btn btn-outline" id="confirmCancel">Cancel</button>
      <button class="btn btn-danger" id="confirmOk">Confirm</button>
    </div>
  </div>
</div>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
(function () {
  "use strict";

  /* ============================================================
     UTILITIES
  ============================================================ */
  const $  = (sel, root = document) => root.querySelector(sel);
  const $$ = (sel, root = document) => Array.from(root.querySelectorAll(sel));
  const esc = (v) => String(v == null ? "" : v).replace(/[&<>"']/g, (m) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
  const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 7);

  const LS = {
    get(key, fallback) {
      try { const raw = localStorage.getItem(key); return raw ? JSON.parse(raw) : fallback; }
      catch (e) { return fallback; }
    },
    set(key, value) { try { localStorage.setItem(key, JSON.stringify(value)); } catch (e) {} },
    del(key) { try { localStorage.removeItem(key); } catch (e) {} }
  };

  let toastTimer;
  function toast(msg) {
    const el = $("#toast");
    if (!el) return;
    el.textContent = msg;
    el.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.remove("show"), 2600);
  }

  function isoDate(d) {
    const y = d.getFullYear();
    const m = String(d.getMonth() + 1).padStart(2, "0");
    const day = String(d.getDate()).padStart(2, "0");
    return y + "-" + m + "-" + day;
  }
  function daysFromNow(n) { const d = new Date(); d.setDate(d.getDate() + n); return isoDate(d); }
  function todayIso() { return isoDate(new Date()); }
  function fmtDate(iso) {
    const d = new Date(iso + "T00:00:00");
    if (isNaN(d.getTime())) return iso;
    return d.toLocaleDateString(undefined, { weekday: "short", day: "numeric", month: "short" });
  }
  function timeAgo(ts) {
    const s = Math.floor((Date.now() - ts) / 1000);
    if (s < 60) return "just now";
    const m = Math.floor(s / 60); if (m < 60) return m + "m ago";
    const h = Math.floor(m / 60); if (h < 24) return h + "h ago";
    const d = Math.floor(h / 24); return d + "d ago";
  }

  /* ============================================================
     AUTH
  ============================================================ */
  const USERS_KEY = "studyhub.users";
  const SESSION_KEY = "studyhub.session";

  function hashPass(str) {
    let h = 2166136261;
    for (let i = 0; i < str.length; i++) { h ^= str.charCodeAt(i); h = Math.imul(h, 16777619); }
    return (h >>> 0).toString(16);
  }
  function getUsers() { return LS.get(USERS_KEY, []); }
  function saveUsers(u) { LS.set(USERS_KEY, u); }

  const state = {
    user: null,
    data: null,
    route: "home",
    sub: null,
    params: new URLSearchParams()
  };

  function dataKey() {
    return "studyhub.data." + (state.user ? state.user.email.toLowerCase() : "guest");
  }

  function defaultData() {
    return {
      saved: [],
      likes: [],
      tasks: null,
      posts: null,
      notifications: null,
      prefs: { deadlineEmail: true, weeklySummary: true, replyNotif: false },
      cookies: { necessary: true, analytics: true, marketing: false },
      cgpa: {
        rows: [
          { course: "ACC 101", credits: 3, grade: "A" },
          { course: "ECO 101", credits: 3, grade: "B" },
          { course: "BUS 101", credits: 2, grade: "B" }
        ],
        prevGpa: "",
        prevCred: ""
      },
      quizHistory: []
    };
  }

  function seedTasks() {
    return [
      { id: uid(), title: "ACC 101 assignment submission", date: daysFromNow(3), priority: "high", done: false },
      { id: uid(), title: "ECO 101 revision session", date: daysFromNow(7), priority: "medium", done: false },
      { id: uid(), title: "Group project meeting", date: daysFromNow(-1), priority: "medium", done: false }
    ];
  }
  function seedNotifications() {
    return [
      { id: uid(), title: "Welcome to StudyHub 👋", body: "Your account is ready. Start by exploring study materials.", time: Date.now() - 5 * 60000, read: false },
      { id: uid(), title: "Deadline approaching", body: "ACC 101 assignment is due in 3 days.", time: Date.now() - 2 * 3600000, read: false },
      { id: uid(), title: "Weekly summary", body: "You completed 2 study sessions this week. Keep it up!", time: Date.now() - 26 * 3600000, read: true }
    ];
  }
  function seedPosts() {
    return [
      { id: uid(), author: "Amina K.", avatar: "AK", tag: "Study Tips",
        title: "How do you balance coursework with exam revision?",
        body: "I always feel behind. Looking for practical routines that actually work.",
        likes: 12,
        replies: [
          { author: "Tunde O.", text: "Try time-blocking — 45 min study, 15 min break.", time: Date.now() - 3 * 3600000 }
        ] },
      { id: uid(), author: "Tunde O.", avatar: "TO", tag: "Accounting",
        title: "Best way to summarise a 40-page chapter quickly",
        body: "Any templates or methods for condensing long readings?",
        likes: 7, replies: [] }
    ];
  }

  function loadData() {
    const base = defaultData();
    const raw = LS.get(dataKey(), null);
    const d = raw ? {
      ...base, ...raw,
      prefs: { ...base.prefs, ...(raw.prefs || {}) },
      cookies: { ...base.cookies, ...(raw.cookies || {}) },
      cgpa: { ...base.cgpa, ...(raw.cgpa || {}) }
    } : base;

    if (!Array.isArray(d.tasks)) d.tasks = seedTasks();
    if (!Array.isArray(d.posts)) d.posts = seedPosts();
    if (!Array.isArray(d.notifications)) d.notifications = state.user ? seedNotifications() : [];

    state.data = d;
    saveData();
  }
  function saveData() {
    try { localStorage.setItem(dataKey(), JSON.stringify(state.data)); } catch (e) {}
  }

  function setSession(user) {
    state.user = user;
    LS.set(SESSION_KEY, user.email);
    loadData();
    refreshUI();
  }

  function logout() {
    state.user = null;
    LS.del(SESSION_KEY);
    loadData();
    refreshUI();
    toast("Signed out");
    if (state.route === "account") location.hash = "#/home";
  }

  function ensureDemoUser() {
    const users = getUsers();
    let u = users.find((x) => x.email === "demo@studyhub.app");
    if (!u) {
      u = {
        id: uid(), name: "Demo Student", email: "demo@studyhub.app",
        pass: hashPass("demo1234"), uni: "Demo University",
        programme: "B.Sc. Accounting", level: "300", createdAt: Date.now()
      };
      users.push(u);
      saveUsers(users);
    }
    return u;
  }

  function refreshUI() {
    const u = state.user;
    document.body.dataset.auth = u ? "student" : "guest";

    if (u) {
      const initials = (u.name || "S H").split(/\s+/).filter(Boolean).map((s) => s[0]).join("").slice(0, 2).toUpperCase() || "SH";
      $$(".js-avatar").forEach((el) => (el.textContent = initials));
      $$(".js-profile-avatar").forEach((el) => (el.textContent = initials));
      $$(".js-user-name").forEach((el) => (el.textContent = u.name || "Student"));
      $$(".js-user-email").forEach((el) => (el.textContent = u.email || ""));
      $$(".js-user-uni").forEach((el) => (el.textContent = u.uni || "Not set"));
      $$(".js-user-prog").forEach((el) => (el.textContent = u.programme || "Not set"));
      $$(".js-user-level").forEach((el) => (el.textContent = u.level || "Not set"));
    }

    renderNotifications();
    renderAccount();
    if (state.route === "planner") renderTaskList();
    if (state.route === "community") renderFeed();
  }

  /* ============================================================
     DROPDOWNS
  ============================================================ */
  function closeAllDropdowns(except) {
    ["#notifMenu", "#profileMenu"].forEach((id) => {
      const el = $(id); if (el && el !== except) el.hidden = true;
    });
    ["#notifBtn", "#avatarBtn"].forEach((id) => {
      const el = $(id); if (el) el.setAttribute("aria-expanded", "false");
    });
  }
  function toggleDropdown(menuId, btnId) {
    const menu = $(menuId), btn = $(btnId);
    if (!menu || !btn) return false;
    const open = menu.hidden;
    closeAllDropdowns(menu);
    menu.hidden = !open;
    btn.setAttribute("aria-expanded", String(open));
    return open;
  }

  $("#notifBtn").addEventListener("click", (e) => {
    e.stopPropagation();
    const opened = toggleDropdown("#notifMenu", "#notifBtn");
    if (opened) {
      const unread = (state.data.notifications || []).filter((n) => !n.read).length;
      if (unread) setTimeout(() => markAllRead(true), 700);
    }
  });
  $("#avatarBtn").addEventListener("click", (e) => {
    e.stopPropagation();
    toggleDropdown("#profileMenu", "#avatarBtn");
  });
  document.addEventListener("click", (e) => {
    if (!e.target.closest(".menu-wrap")) closeAllDropdowns();
  });
  document.addEventListener("keydown", (e) => {
    if (e.key === "Escape") {
      closeAllDropdowns();
      $$(".modal-backdrop").forEach((m) => (m.hidden = true));
    }
  });

  /* ============================================================
     NOTIFICATIONS
  ============================================================ */
  function renderNotifications() {
    const list = state.data.notifications || [];
    const unread = list.filter((n) => !n.read).length;
    const dot = $("#notifDot");
    if (dot) dot.hidden = unread === 0;

    const menu = $("#notifMenu");
    if (!menu) return;
    menu.innerHTML =
      '<div class="dd-head"><strong>Notifications</strong>' +
      (unread
        ? '<button class="dd-link" id="notifReadAll">Mark all read</button>'
        : '<span class="dd-clear">All caught up</span>') +
      '</div>' +
      (list.length
        ? list.map((n) =>
            '<button class="dd-item notif ' + (n.read ? "" : "unread") + '" data-notif="' + n.id + '">' +
              '<span class="notif-dot"></span>' +
              '<span class="notif-text">' +
                '<strong>' + esc(n.title) + '</strong>' +
                '<span>' + esc(n.body) + '</span>' +
                '<em>' + timeAgo(n.time) + '</em>' +
              '</span>' +
            '</button>'
          ).join("")
        : '<p class="dd-empty">You\'re all caught up. Reminders and replies will show up here.</p>');
  }

  function markAllRead(silent) {
    let changed = false;
    (state.data.notifications || []).forEach((n) => { if (!n.read) { n.read = true; changed = true; } });
    if (!changed) return;
    saveData();
    renderNotifications();
    if (!silent) toast("All notifications marked as read");
  }
  function markRead(id) {
    const n = (state.data.notifications || []).find((x) => x.id === id);
    if (!n || n.read) return;
    n.read = true;
    saveData();
    renderNotifications();
  }
  function addNotification(title, body) {
    state.data.notifications.unshift({ id: uid(), title, body, time: Date.now(), read: false });
    state.data.notifications = state.data.notifications.slice(0, 30);
    saveData();
    renderNotifications();
  }

  $("#notifMenu").addEventListener("click", (e) => {
    if (e.target.closest("#notifReadAll")) { markAllRead(false); return; }
    const item = e.target.closest("[data-notif]");
    if (item) markRead(item.dataset.notif);
  });

  /* ============================================================
     MOBILE MENU
  ============================================================ */
  const menuToggle = $("#menuToggle"), mobileMenu = $("#mobileMenu");
  menuToggle.addEventListener("click", () => {
    const open = mobileMenu.hidden;
    mobileMenu.hidden = !open;
    menuToggle.setAttribute("aria-expanded", String(open));
    menuToggle.setAttribute("aria-label", open ? "Close menu" : "Open menu");
  });
  mobileMenu.addEventListener("click", (e) => {
    if (e.target.closest("a")) {
      mobileMenu.hidden = true;
      menuToggle.setAttribute("aria-expanded", "false");
      menuToggle.setAttribute("aria-label", "Open menu");
    }
  });

  /* ============================================================
     NAV SEARCH
  ============================================================ */
  const navSearchBtn = $("#navSearchBtn"), navSearch = $("#navSearch");
  navSearchBtn.addEventListener("click", () => {
    const open = navSearch.hidden;
    navSearch.hidden = !open;
    navSearchBtn.setAttribute("aria-expanded", String(open));
    if (open) navSearch.querySelector("input").focus();
  });

  function globalSearch(q) {
    const query = (q || "").trim();
    if (!query) { toast("Type something to search"); return false; }
    const hash = "#/search?q=" + encodeURIComponent(query);
    navSearch.hidden = true;
    if (location.hash === hash) renderSearch(query);
    else location.hash = hash;
    return true;
  }

  $("#navSearchForm").addEventListener("submit", (e) => {
    e.preventDefault();
    globalSearch($("#navSearchInput").value);
    $("#navSearchInput").value = "";
  });
  $("#heroSearchForm").addEventListener("submit", (e) => {
    e.preventDefault();
    globalSearch($("#heroSearchInput").value);
  });
  $("#searchPageForm").addEventListener("submit", (e) => {
    e.preventDefault();
    globalSearch($("#searchPageInput").value);
  });

  /* ============================================================
     MODALS
  ============================================================ */
  const authModal = $("#authModal");
  const profileModal = $("#profileModal");
  const confirmModal = $("#confirmModal");

  function openAuth(tab) {
    authModal.hidden = false;
    switchAuthTab(tab || "login");
    const f = authModal.querySelector(tab === "signup" ? "#suName" : "#loginEmail");
    if (f) setTimeout(() => f.focus(), 60);
  }
  function switchAuthTab(tab) {
    $$(".auth-tab").forEach((b) => b.classList.toggle("active", b.dataset.authTab === tab));
    $("#loginForm").hidden = tab !== "login";
    $("#signupForm").hidden = tab !== "signup";
    $("#authTitle").textContent = tab === "signup" ? "Create your account" : "Welcome back";
    $("#authSub").textContent = tab === "signup"
      ? "Join StudyHub to save materials, track quizzes and plan your studies."
      : "Sign in to sync your materials, quizzes and study plan.";
    $("#loginError").hidden = true;
    $("#signupError").hidden = true;
  }

  $$(".js-open-login").forEach((b) => b.addEventListener("click", () => {
    mobileMenu.hidden = true;
    openAuth("login");
  }));
  $("#loginBtn").addEventListener("click", () => openAuth("login"));
  $$("[data-auth-tab]").forEach((b) => b.addEventListener("click", () => switchAuthTab(b.dataset.authTab)));
  $$("[data-close-modal]").forEach((b) => b.addEventListener("click", () => {
    b.closest(".modal-backdrop").hidden = true;
  }));
  $$(".modal-backdrop").forEach((m) => m.addEventListener("click", (e) => {
    if (e.target === m) m.hidden = true;
  }));

  function showFormError(el, msg) {
    el.textContent = msg;
    el.hidden = false;
  }

  $("#loginForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const email = $("#loginEmail").value.trim();
    const pass = $("#loginPass").value;
    const err = $("#loginError");

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return showFormError(err, "Enter a valid email address.");
    if (!pass) return showFormError(err, "Enter your password.");

    const user = getUsers().find((u) => u.email.toLowerCase() === email.toLowerCase());
    if (!user) return showFormError(err, "No account found with that email. Try creating one.");
    if (user.pass !== hashPass(pass)) return showFormError(err, "Incorrect password. Please try again.");

    err.hidden = true;
    authModal.hidden = true;
    $("#loginForm").reset();
    setSession(user);
    toast("Welcome back, " + (user.name || "student") + "!");
  });

  $("#signupForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const name = $("#suName").value.trim();
    const email = $("#suEmail").value.trim();
    const pass = $("#suPass").value;
    const pass2 = $("#suPass2").value;
    const err = $("#signupError");

    if (name.length < 2) return showFormError(err, "Please enter your full name.");
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return showFormError(err, "Enter a valid email address.");
    if (pass.length < 6) return showFormError(err, "Password must be at least 6 characters.");
    if (pass !== pass2) return showFormError(err, "Passwords do not match.");

    const users = getUsers();
    if (users.some((u) => u.email.toLowerCase() === email.toLowerCase())) {
      return showFormError(err, "An account with this email already exists. Try logging in.");
    }

    const user = {
      id: uid(), name, email,
      pass: hashPass(pass),
      uni: "", programme: "", level: "",
      createdAt: Date.now()
    };
    users.push(user);
    saveUsers(users);

    err.hidden = true;
    authModal.hidden = true;
    $("#signupForm").reset();
    setSession(user);
    toast("Account created. Welcome to StudyHub, " + name.split(" ")[0] + "!");
  });

  $("#demoLogin").addEventListener("click", () => {
    const u = ensureDemoUser();
    authModal.hidden = true;
    setSession(u);
    toast("Signed in as demo student");
  });

  $$(".js-logout").forEach((b) => b.addEventListener("click", logout));

  /* ============================================================
     CONFIRM DIALOG
  ============================================================ */
  let confirmCb = null;
  function askConfirm(title, text, cb) {
    $("#confirmTitle").textContent = title;
    $("#confirmText").textContent = text;
    confirmCb = cb;
    confirmModal.hidden = false;
  }
  $("#confirmCancel").addEventListener("click", () => { confirmModal.hidden = true; confirmCb = null; });
  $("#confirmOk").addEventListener("click", () => {
    const cb = confirmCb;
    confirmModal.hidden = true;
    confirmCb = null;
    if (cb) cb();
  });

  /* ============================================================
     PROFILE EDIT
  ============================================================ */
  $("#editProfileBtn").addEventListener("click", () => {
    if (!state.user) return;
    $("#pfName").value = state.user.name || "";
    $("#pfUni").value = state.user.uni || "";
    $("#pfProg").value = state.user.programme || "";
    $("#pfLevel").value = state.user.level || "";
    profileModal.hidden = false;
    setTimeout(() => $("#pfName").focus(), 60);
  });
  $("#profileForm").addEventListener("submit", (e) => {
    e.preventDefault();
    if (!state.user) return;
    const name = $("#pfName").value.trim();
    if (name.length < 2) { toast("Please enter your full name"); return; }

    state.user.name = name;
    state.user.uni = $("#pfUni").value.trim();
    state.user.programme = $("#pfProg").value.trim();
    state.user.level = $("#pfLevel").value.trim();

    const users = getUsers().map((u) => (u.email === state.user.email ? state.user : u));
    saveUsers(users);

    profileModal.hidden = true;
    refreshUI();
    toast("Profile updated");
  });

  /* ============================================================
     DELETE ACCOUNT
  ============================================================ */
  $("#deleteAccountBtn").addEventListener("click", () => {
    if (!state.user) return;
    askConfirm(
      "Delete your account?",
      "This will remove your profile, saved materials, planner tasks and quiz history from this device. This cannot be undone.",
      () => {
        const email = state.user.email.toLowerCase();
        saveUsers(getUsers().filter((u) => u.email.toLowerCase() !== email));
        LS.del("studyhub.data." + email);
        state.user = null;
        LS.del(SESSION_KEY);
        loadData();
        refreshUI();
        location.hash = "#/home";
        toast("Account deleted");
      }
    );
  });

  /* ============================================================
     DATA: MATERIALS / PAST / LIBRARY
  ============================================================ */
  const MATERIALS = [
    { id: "m1", code: "ACC 101", title: "Introduction to Financial Accounting", type: "notes", typeLabel: "PDF Notes", desc: "Notes, worked examples and chapter summaries." },
    { id: "m2", code: "ECO 101", title: "Principles of Economics", type: "guide", typeLabel: "Study Guide", desc: "Micro and macro fundamentals with revision checklists." },
    { id: "m3", code: "BUS 101", title: "Introduction to Business Management", type: "summary", typeLabel: "Course Summary", desc: "Condensed summary covering all core modules." },
    { id: "m4", code: "ACC 201", title: "Intermediate Financial Reporting", type: "textbook", typeLabel: "Textbook", desc: "Comprehensive textbook with IFRS updates." },
    { id: "m5", code: "ECO 202", title: "Macroeconomics: Theory & Policy", type: "guide", typeLabel: "Study Guide", desc: "Key models, diagrams and exam-style questions." },
    { id: "m6", code: "MTH 101", title: "Mathematics for Business & Economics", type: "notes", typeLabel: "PDF Notes", desc: "Calculus and linear algebra with applications." },
    { id: "m7", code: "BUS 202", title: "Organisational Behaviour", type: "summary", typeLabel: "Course Summary", desc: "Key theories and case study summaries." },
    { id: "m8", code: "STA 101", title: "Introduction to Statistics", type: "textbook", typeLabel: "Textbook", desc: "Descriptive statistics and probability basics." }
  ];

  const PAST = [
    { code: "ACC 101", title: "Financial Accounting — First Semester Exam", year: "2024", pages: 4 },
    { code: "ECO 101", title: "Principles of Economics — Mid-Semester Test", year: "2023", pages: 3 },
    { code: "BUS 101", title: "Business Management — End of Semester Exam", year: "2024", pages: 5 },
    { code: "ACC 201", title: "Intermediate Financial Reporting — Exam", year: "2022", pages: 6 },
    { code: "ECO 202", title: "Macroeconomics — First Semester Exam", year: "2023", pages: 4 }
  ];

  const LIBRARY = [
    { id: "l1", title: "Financial Accounting: IFRS Edition", author: "Weygandt et al.", year: 2022, cat: "business", type: "textbook" },
    { id: "l2", title: "Principles of Economics", author: "Mankiw", year: 2021, cat: "business", type: "textbook" },
    { id: "l3", title: "Journal of Business Research", author: "Various", year: 2024, cat: "business", type: "journal" },
    { id: "l4", title: "Introduction to Algorithms", author: "CLRS", year: 2022, cat: "tech", type: "textbook" },
    { id: "l5", title: "Statistics for Engineers — Video Series", author: "StudyHub", year: 2024, cat: "science", type: "video" },
    { id: "l6", title: "Organisational Behaviour Reader", author: "Various", year: 2023, cat: "business", type: "journal" },
    { id: "l7", title: "History of Economic Thought", author: "Rima", year: 2020, cat: "arts", type: "textbook" }
  ];

  const GRADES = [
    { g: "A", p: 5 }, { g: "B", p: 4 }, { g: "C", p: 3 },
    { g: "D", p: 2 }, { g: "E", p: 1 }, { g: "F", p: 0 }
  ];

  /* ---- Save / bookmark ---- */
  function isSaved(id) { return (state.data.saved || []).includes(id); }
  function allSaveable() {
    return [
      ...MATERIALS.map((m) => ({ id: m.id, title: m.title, sub: m.code + " · " + m.typeLabel })),
      ...LIBRARY.map((l) => ({ id: l.id, title: l.title, sub: l.author + " · " + l.year }))
    ];
  }
  function findSaveable(id) { return allSaveable().find((x) => x.id === id); }
  function toggleSave(id) {
    const arr = state.data.saved;
    const i = arr.indexOf(id);
    let nowSaved;
    if (i >= 0) { arr.splice(i, 1); nowSaved = false; toast("Removed from saved"); }
    else { arr.push(id); nowSaved = true; toast("Saved to your account"); }
    saveData();
    renderMaterials();
    renderLibrary();
    renderAccount();
    $$('[data-save="' + id + '"]').forEach((b) => (b.textContent = nowSaved ? "Saved ✓" : "Save"));
  }

  /* ============================================================
     STUDY MATERIALS
  ============================================================ */
  let matFilter = "all", matQuery = "";

  function renderMaterials() {
    const grid = $("#matGrid"), empty = $("#matEmpty");
    if (!grid) return;
    const list = MATERIALS.filter((m) => {
      const okType = matFilter === "all" || m.type === matFilter;
      const hay = (m.title + " " + m.code + " " + m.desc).toLowerCase();
      const okQ = !matQuery || hay.includes(matQuery);
      return okType && okQ;
    });
    empty.hidden = list.length > 0;
    grid.innerHTML = list.map((m, i) =>
      '<article class="card material reveal" style="transition-delay:' + (i * 45) + 'ms">' +
        '<div class="thumb"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></div>' +
        '<div class="body">' +
          '<p class="meta">' + esc(m.code) + ' · ' + esc(m.typeLabel) + '</p>' +
          '<h3>' + esc(m.title) + '</h3>' +
          '<p class="type">' + esc(m.desc) + '</p>' +
          '<div class="m-actions">' +
            '<button class="btn btn-primary btn-sm" data-open="' + m.id + '">Open</button>' +
            '<button class="btn btn-outline btn-sm" data-save="' + m.id + '">' + (isSaved(m.id) ? "Saved ✓" : "Save") + '</button>' +
          '</div>' +
        '</div>' +
      '</article>'
    ).join("");
    setupReveals(grid);
  }

  $("#matSearch").addEventListener("input", (e) => { matQuery = e.target.value.trim().toLowerCase(); renderMaterials(); });
  $("#matFilters").addEventListener("click", (e) => {
    const btn = e.target.closest("button[data-type]");
    if (!btn) return;
    matFilter = btn.dataset.type;
    $$("#matFilters button").forEach((b) => b.classList.toggle("active", b === btn));
    renderMaterials();
  });
  $("#matClear").addEventListener("click", () => {
    matFilter = "all"; matQuery = "";
    $("#matSearch").value = "";
    $$("#matFilters button").forEach((b) => b.classList.toggle("active", b.dataset.type === "all"));
    renderMaterials();
  });
  $("#matGrid").addEventListener("click", (e) => {
    const openBtn = e.target.closest("[data-open]");
    const saveBtn = e.target.closest("[data-save]");
    if (openBtn) toast("Opening material (demo)");
    if (saveBtn) toggleSave(saveBtn.dataset.save);
  });

  /* ============================================================
     PAST QUESTIONS
  ============================================================ */
  let pqQuery = "", pqYear = "all";

  function renderPast() {
    const list = $("#pqList");
    if (!list) return;
    const items = PAST.filter((p) => {
      const okY = pqYear === "all" || p.year === pqYear;
      const okQ = !pqQuery || (p.code + " " + p.title).toLowerCase().includes(pqQuery);
      return okY && okQ;
    });
    if (!items.length) {
      list.innerHTML = '<div class="card empty" style="padding:24px"><p style="margin:0;font-size:.84rem;color:var(--muted)">No past papers match your filters.</p></div>';
      return;
    }
    list.innerHTML = items.map((p, i) =>
      '<article class="card" style="padding:16px;display:flex;gap:12px;align-items:center;transition-delay:' + (i * 35) + 'ms">' +
        '<div class="lib-ico" style="width:40px;height:40px;border-radius:10px"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/></svg></div>' +
        '<div style="flex:1;min-width:0">' +
          '<strong style="font-size:.88rem;display:block">' + esc(p.code) + ' · ' + esc(p.title) + '</strong>' +
          '<span style="font-size:.76rem;color:var(--muted)">' + esc(p.year) + ' · ' + p.pages + ' pages</span>' +
        '</div>' +
        '<button class="btn btn-outline btn-sm" data-pq="' + esc(p.code) + '">Open</button>' +
      '</article>'
    ).join("");
  }
  $("#pqSearch").addEventListener("input", (e) => { pqQuery = e.target.value.trim().toLowerCase(); renderPast(); });
  $("#pqYear").addEventListener("change", (e) => { pqYear = e.target.value; renderPast(); });
  $("#pqList").addEventListener("click", (e) => {
    const b = e.target.closest("[data-pq]");
    if (b) toast("Opening " + b.dataset.pq + " past paper (demo)");
  });

  /* ============================================================
     PRACTICE QUIZ
  ============================================================ */
  const QUIZ = [
    {
      id: "q1",
      q: "Which financial statement shows a company's assets, liabilities and equity at a point in time?",
      options: [
        { v: "a", t: "Income statement" },
        { v: "b", t: "Cash flow statement" },
        { v: "c", t: "Balance sheet" }
      ],
      answer: "c"
    },
    {
      id: "q2",
      q: "In economics, the opportunity cost of a choice is:",
      options: [
        { v: "a", t: "The money paid for a good" },
        { v: "b", t: "The value of the next best alternative forgone" },
        { v: "c", t: "The total cost of production" }
      ],
      answer: "b"
    },
    {
      id: "q3",
      q: "Which function of management involves monitoring performance and taking corrective action?",
      options: [
        { v: "a", t: "Planning" },
        { v: "b", t: "Organising" },
        { v: "c", t: "Controlling" }
      ],
      answer: "c"
    }
  ];

  function renderQuiz() {
    const box = $("#quizBox");
    if (!box) return;

    box.innerHTML = '<div class="quiz">' +
      QUIZ.map((item, i) =>
        '<div class="quiz-q card" data-qid="' + item.id + '">' +
          '<p>' + (i + 1) + '. ' + esc(item.q) + '</p>' +
          '<div class="quiz-options">' +
            item.options.map((o) =>
              '<label><input type="radio" name="' + item.id + '" value="' + o.v + '"> <span>' + esc(o.t) + '</span></label>'
            ).join("") +
          '</div>' +
          '<div class="q-feedback" hidden></div>' +
        '</div>'
      ).join("") +
      '<button class="btn btn-primary btn-block" id="quizSubmit">Submit answers</button>' +
      '<div class="quiz-result card" id="quizResult" hidden>' +
        '<div class="score" id="quizScore"></div>' +
        '<p class="muted" id="quizMsg"></p>' +
        '<button class="btn btn-outline" id="quizRetry">Try again</button>' +
      '</div>' +
    '</div>';

    $("#quizSubmit").addEventListener("click", submitQuiz);
    $("#quizRetry").addEventListener("click", renderQuiz);
  }

  function submitQuiz() {
    const box = $("#quizBox");

    // 1. Warn about unanswered questions
    const unanswered = QUIZ.filter((item) => !document.querySelector('input[name="' + item.id + '"]:checked'));
    if (unanswered.length) {
      unanswered.forEach((item) => {
        const qEl = box.querySelector('.quiz-q[data-qid="' + item.id + '"]');
        if (qEl) qEl.classList.add("q-unanswered");
      });
      toast("Please answer all questions — " + unanswered.length + " unanswered");
      const first = box.querySelector('.quiz-q[data-qid="' + unanswered[0].id + '"]');
      if (first) first.scrollIntoView({ behavior: "smooth", block: "center" });
      return;
    }

    // 2. Grade and show which answers were wrong
    let score = 0;
    QUIZ.forEach((item) => {
      const qEl = box.querySelector('.quiz-q[data-qid="' + item.id + '"]');
      const selected = document.querySelector('input[name="' + item.id + '"]:checked').value;
      const fb = qEl.querySelector(".q-feedback");

      qEl.classList.remove("q-unanswered");
      fb.hidden = false;

      if (selected === item.answer) {
        score++;
        qEl.classList.add("q-correct");
        fb.classList.add("ok");
        fb.classList.remove("bad");
        fb.textContent = "✓ Correct";
      } else {
        qEl.classList.add("q-wrong");
        fb.classList.add("bad");
        fb.classList.remove("ok");
        const correct = item.options.find((o) => o.v === item.answer);
        fb.textContent = "✗ Incorrect — correct answer: " + correct.t;
      }
    });

    // 3. Lock inputs
    box.querySelectorAll('input[type="radio"]').forEach((i) => (i.disabled = true));
    const submitBtn = $("#quizSubmit");
    if (submitBtn) submitBtn.hidden = true;

    // 4. Show result
    $("#quizScore").textContent = score + " / " + QUIZ.length;
    $("#quizMsg").textContent =
      score === QUIZ.length ? "Excellent — all correct!" :
      score >= QUIZ.length - 1 ? "Good effort — review the one you missed." :
      "Keep practising — review the topic and try again.";
    $("#quizResult").hidden = false;

    // 5. Save to history + notify
    const hist = state.data.quizHistory || [];
    hist.unshift({ date: new Date().toLocaleDateString(), score, total: QUIZ.length });
    state.data.quizHistory = hist.slice(0, 20);
    saveData();
    addNotification("Quiz completed", "You scored " + score + "/" + QUIZ.length + " on the practice quiz.");
    renderAccount();
  }

  $("#quizBox").addEventListener("change", (e) => {
    const q = e.target.closest(".quiz-q");
    if (q) q.classList.remove("q-unanswered");
  });

  /* ============================================================
     AI ASSISTANT
  ============================================================ */
  const chatWindow = $("#chatWindow");
  const chatForm = $("#chatForm");
  const chatInput = $("#chatInput");

  const AI_REPLIES = [
    { match: /fixed|variable/i, reply: "Fixed costs stay constant regardless of output (e.g. rent). Variable costs change with output (e.g. raw materials). Together they make up total cost: TC = FC + VC." },
    { match: /accounting equation|assets.*liabilities/i, reply: "The accounting equation is Assets = Liabilities + Equity. Example: a company buys equipment worth ₦5m with a bank loan — assets increase by ₦5m and liabilities increase by ₦5m." },
    { match: /practice|questions/i, reply: "Here are 3 practice questions:\n1. Define 'span of control'.\n2. List two advantages of a flat organisational structure.\n3. Explain the difference between leadership and management." },
    { match: /study plan|7-day|timetable/i, reply: "7-day ACC 101 plan:\nDay 1–2: Read chapters 1–2 + summarise.\nDay 3: Worked examples.\nDay 4: Practice questions.\nDay 5: Review mistakes.\nDay 6: Mock test.\nDay 7: Light revision + rest." },
    { match: /summar/i, reply: "I can summarise any topic you paste here. In this demo I'll respond with a short structured summary: key definition, main points, and one exam tip." },
    { match: /explain/i, reply: "Sure — I'll explain it step by step: 1) definition, 2) why it matters, 3) a simple example, 4) a common exam pitfall to avoid." }
  ];

  function addMsg(text, who) {
    const div = document.createElement("div");
    div.className = "msg " + who;
    div.textContent = text;
    chatWindow.appendChild(div);
    chatWindow.scrollTop = chatWindow.scrollHeight;
    return div;
  }
  function aiReply(prompt) {
    const found = AI_REPLIES.find((r) => r.match.test(prompt));
    return found ? found.reply :
      "I don't have a specific answer for that yet, but here's a framework: define the key term, list 2–3 main points, then give one example. Try asking about fixed vs variable costs, the accounting equation, or a 7-day study plan.";
  }

  chatForm.addEventListener("submit", (e) => {
    e.preventDefault();
    const text = chatInput.value.trim();
    if (!text) return;
    addMsg(text, "user");
    chatInput.value = "";
    const typing = addMsg("Assistant is typing…", "ai typing");
    setTimeout(() => {
      typing.classList.remove("typing");
      typing.textContent = aiReply(text);
      chatWindow.scrollTop = chatWindow.scrollHeight;
    }, 650);
  });

  $$("[data-prompt]").forEach((btn) => {
    btn.addEventListener("click", () => {
      chatInput.value = btn.dataset.prompt;
      chatInput.focus();
    });
  });

  /* ============================================================
     CGPA CALCULATOR
  ============================================================ */
  function gradePoint(g) {
    const f = GRADES.find((x) => x.g === g);
    return f ? f.p : 0;
  }

  function computeGpa() {
    let cred = 0, pts = 0, valid = 0;
    state.data.cgpa.rows.forEach((r) => {
      const c = Number(r.credits) || 0;
      if (c > 0) {
        valid++;
        cred += c;
        pts += c * gradePoint(r.grade);
      }
    });
    return { cred, pts, gpa: cred ? pts / cred : 0, valid };
  }

  function renderCgpa() {
    const rows = state.data.cgpa.rows;
    const tbody = $("#cgpaRows");
    if (!tbody) return;

    tbody.innerHTML = rows.map((r, i) =>
      '<tr>' +
        '<td><input type="text" value="' + esc(r.course) + '" data-cgpa="course" data-i="' + i + '" aria-label="Course name"></td>' +
        '<td><input type="number" min="0" max="12" value="' + (Number(r.credits) || 0) + '" data-cgpa="credits" data-i="' + i + '" aria-label="Credits" style="width:80px"></td>' +
        '<td><select data-cgpa="grade" data-i="' + i + '" aria-label="Grade">' +
          GRADES.map((g) => '<option value="' + g.g + '"' + (g.g === r.grade ? " selected" : "") + '>' + g.g + " (" + g.p + ")</option>").join("") +
        '</select></td>' +
        '<td><button class="t-del" data-cgpa-del="' + i + '" aria-label="Remove course">✕</button></td>' +
      '</tr>'
    ).join("");

    $("#prevCgpa").value = state.data.cgpa.prevGpa || "";
    $("#prevCred").value = state.data.cgpa.prevCred || "";
    updateCgpaDisplay();
    validatePrevFields();
  }

  function validatePrevFields() {
    const pgRaw = $("#prevCgpa").value.trim();
    const pcRaw = $("#prevCred").value.trim();

    const pgErr = $("#prevCgpaError");
    const pcErr = $("#prevCredError");

    if (pgRaw === "") {
      pgErr.hidden = true;
    } else {
      const pg = Number(pgRaw);
      pgErr.hidden = isFinite(pg) && pg >= 0 && pg <= 5;
    }

    if (pcRaw === "") {
      pcErr.hidden = true;
    } else {
      const pc = Number(pcRaw);
      pcErr.hidden = isFinite(pc) && pc > 0;
    }
  }

  function updateCgpaDisplay() {
    const { cred, pts, gpa, valid } = computeGpa();
    const gpaVal = $("#gpaVal"), credVal = $("#credVal"), gpaHint = $("#gpaHint"), cumVal = $("#cumVal");

    if (!cred) {
      gpaVal.textContent = "—";
      credVal.textContent = "—";
      gpaHint.textContent = "Add courses to calculate";
      cumVal.textContent = "—";
      return;
    }

    gpaVal.textContent = gpa.toFixed(2);
    credVal.textContent = cred;
    gpaHint.textContent = "Based on " + valid + " course" + (valid === 1 ? "" : "s");

    // Cumulative: valid only when previous CGPA is 0–5 and credits > 0
    const pgRaw = ($("#prevCgpa").value || "").trim();
    const pcRaw = ($("#prevCred").value || "").trim();
    const pg = Number(pgRaw);
    const pc = Number(pcRaw);

    if (
      pgRaw !== "" && pcRaw !== "" &&
      isFinite(pg) && pg >= 0 && pg <= 5 &&
      isFinite(pc) && pc > 0
    ) {
      const cum = (pg * pc + pts) / (pc + cred);
      cumVal.textContent = cum.toFixed(2);
    } else {
      cumVal.textContent = "—";
    }
  }

  function saveCgpaRows() { saveData(); }

  $("#cgpaRows").addEventListener("input", (e) => {
    const el = e.target.closest("[data-cgpa]");
    if (!el) return;
    const i = Number(el.dataset.i);
    const field = el.dataset.cgpa;
    if (field === "credits") state.data.cgpa.rows[i].credits = Math.max(0, Number(el.value) || 0);
    else state.data.cgpa.rows[i][field] = el.value;
    saveCgpaRows();
    updateCgpaDisplay();
  });
  $("#cgpaRows").addEventListener("change", (e) => {
    const el = e.target.closest('select[data-cgpa="grade"]');
    if (!el) return;
    state.data.cgpa.rows[Number(el.dataset.i)].grade = el.value;
    saveCgpaRows();
    updateCgpaDisplay();
  });
  $("#cgpaRows").addEventListener("click", (e) => {
    const del = e.target.closest("[data-cgpa-del]");
    if (!del) return;
    state.data.cgpa.rows.splice(Number(del.dataset.cgpaDel), 1);
    saveCgpaRows();
    renderCgpa();
  });

  $("#cgpaAdd").addEventListener("click", () => {
    state.data.cgpa.rows.push({ course: "", credits: 3, grade: "B" });
    saveCgpaRows();
    renderCgpa();
  });
  $("#cgpaClear").addEventListener("click", () => {
    state.data.cgpa.rows = [];
    state.data.cgpa.prevGpa = "";
    state.data.cgpa.prevCred = "";
    saveCgpaRows();
    renderCgpa();
    toast("Cleared");
  });

  $("#prevCgpa").addEventListener("input", (e) => {
    state.data.cgpa.prevGpa = e.target.value;
    saveData();
    validatePrevFields();
    updateCgpaDisplay();
  });
  $("#prevCred").addEventListener("input", (e) => {
    state.data.cgpa.prevCred = e.target.value;
    saveData();
    validatePrevFields();
    updateCgpaDisplay();
  });

  $("#cgpaCombine").addEventListener("click", () => {
    const { cred } = computeGpa();
    if (!cred) { toast("Add at least one course with credits first"); return; }

    const pgRaw = $("#prevCgpa").value.trim();
    const pcRaw = $("#prevCred").value.trim();

    if (pgRaw === "") { toast("Enter your previous CGPA"); return; }
    const pg = Number(pgRaw);
    if (!isFinite(pg) || pg < 0 || pg > 5) {
      toast("Previous CGPA must be between 0.00 and 5.00");
      return;
    }

    if (pcRaw === "") { toast("Enter your previous total credits"); return; }
    const pc = Number(pcRaw);
    if (!isFinite(pc) || pc <= 0) {
      toast("Previous credits must be greater than 0");
      return;
    }

    state.data.cgpa.prevGpa = pgRaw;
    state.data.cgpa.prevCred = pcRaw;
    saveData();
    updateCgpaDisplay();
    toast("Cumulative CGPA updated");
  });

  /* ============================================================
     STUDY PLANNER
  ============================================================ */
  function updateTaskProgress() {
    const tasks = state.data.tasks || [];
    const done = tasks.filter((t) => t.done).length;
    $("#taskCount").textContent = done + " / " + tasks.length + " done";
    $("#taskProgress").style.width = tasks.length ? (done / tasks.length * 100) + "%" : "0%";
  }

  function renderTaskList() {
    const tasks = state.data.tasks || [];
    const sorted = tasks.slice().sort((a, b) => {
      if (a.done !== b.done) return a.done ? 1 : -1;
      const da = a.date || "", db = b.date || "";
      if (da !== db) return da.localeCompare(db);
      return 0;
    });

    const list = $("#taskList"), empty = $("#taskEmpty");
    if (!list) return;

    if (!sorted.length) {
      list.innerHTML = "";
      empty.hidden = false;
      updateTaskProgress();
      return;
    }
    empty.hidden = true;

    const today = todayIso();
    list.innerHTML = sorted.map((t, i) => {
      const overdue = !t.done && t.date && t.date < today;
      const dueToday = !t.done && t.date === today;
      return (
        '<li class="task ' + (t.done ? "done " : "") + (overdue ? "overdue" : "") + '" style="animation-delay:' + (i * 35) + 'ms">' +
          '<input type="checkbox" data-task-toggle="' + t.id + '"' + (t.done ? " checked" : "") + ' aria-label="Mark task done">' +
          '<div class="t-body">' +
            '<div class="t-title">' + esc(t.title) + '</div>' +
            '<div class="t-meta">' +
              '<span>' + fmtDate(t.date) + '</span>' +
              (overdue ? '<span class="badge-overdue">Overdue</span>' : "") +
              (dueToday ? '<span class="badge-today">Due today</span>' : "") +
              '<span class="priority ' + t.priority + '">' + t.priority + '</span>' +
            '</div>' +
          '</div>' +
          '<button class="t-del" data-task-del="' + t.id + '" aria-label="Delete task">✕</button>' +
        '</li>'
      );
    }).join("");

    updateTaskProgress();
  }

  $("#taskForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const title = $("#taskTitle").value.trim();
    const date = $("#taskDate").value;
    if (!title || !date) return;
    state.data.tasks.push({
      id: uid(), title, date,
      priority: $("#taskPriority").value,
      done: false
    });
    saveData();
    $("#taskTitle").value = "";
    renderTaskList();
    toast("Task added");
  });

  $("#taskList").addEventListener("change", (e) => {
    const cb = e.target.closest("[data-task-toggle]");
    if (!cb) return;
    const id = cb.dataset.taskToggle;
    const t = state.data.tasks.find((x) => x.id === id);
    if (t) {
      t.done = cb.checked;
      saveData();
      renderTaskList();
    }
  });
  $("#taskList").addEventListener("click", (e) => {
    const del = e.target.closest("[data-task-del]");
    if (!del) return;
    state.data.tasks = state.data.tasks.filter((x) => x.id !== del.dataset.taskDel);
    saveData();
    renderTaskList();
  });

  /* ============================================================
     COMMUNITY
  ============================================================ */
  let openReplies = new Set();

  function renderFeed() {
    const feed = $("#feed");
    if (!feed) return;
    const posts = state.data.posts || [];
    const likes = state.data.likes || [];

    feed.innerHTML = posts.map((p, i) => {
      const liked = likes.includes(p.id);
      const count = p.likes + (liked ? 1 : 0);
      const replies = p.replies || [];
      const open = openReplies.has(p.id);

      return (
        '<article class="card post" style="animation-delay:' + (i * 40) + 'ms">' +
          '<div class="post-head">' +
            '<div class="post-avatar">' + esc(p.avatar || "U") + '</div>' +
            '<div>' +
              '<div class="post-author">' + esc(p.author) + '</div>' +
              '<div class="post-meta">' + esc(p.tag) + '</div>' +
            '</div>' +
          '</div>' +
          '<span class="post-tag">' + esc(p.tag) + '</span>' +
          '<h3>' + esc(p.title) + '</h3>' +
          (p.body ? '<p>' + esc(p.body) + '</p>' : "") +
          '<div class="post-actions">' +
            '<button data-like="' + p.id + '" class="' + (liked ? "liked" : "") + '">▲ ' + count + '</button>' +
            '<button data-replies="' + p.id + '">💬 ' + replies.length + ' replies</button>' +
          '</div>' +
          '<div class="post-replies" data-replies-box="' + p.id + '"' + (open ? "" : " hidden") + '>' +
            '<div class="reply-list">' +
              (replies.length
                ? replies.map((r) =>
                    '<div class="reply"><strong>' + esc(r.author) + '</strong>' + esc(r.text) + '</div>'
                  ).join("")
                : '<p style="margin:0;font-size:.8rem;color:var(--muted)">No replies yet — be the first.</p>') +
            '</div>' +
            '<form class="reply-form" data-reply-form="' + p.id + '">' +
              '<input placeholder="Write a reply…" aria-label="Reply">' +
              '<button class="btn btn-primary btn-sm" type="submit">Reply</button>' +
            '</form>' +
          '</div>' +
        '</article>'
      );
    }).join("");
  }

  $("#postForm").addEventListener("submit", (e) => {
    e.preventDefault();
    const title = $("#postTitle").value.trim();
    if (!title) return;
    state.data.posts.unshift({
      id: uid(),
      author: state.user ? state.user.name : "Guest",
      avatar: state.user
        ? (state.user.name || "G").split(/\s+/).map((s) => s[0]).join("").slice(0, 2).toUpperCase()
        : "GU",
      tag: $("#postTag").value,
      title, body: "",
      likes: 0, replies: []
    });
    state.data.posts = state.data.posts.slice(0, 30);
    saveData();
    $("#postTitle").value = "";
    renderFeed();
    toast("Posted to community");
  });

  $("#feed").addEventListener("click", (e) => {
    // Like
    const likeBtn = e.target.closest("[data-like]");
    if (likeBtn) {
      const id = likeBtn.dataset.like;
      const likes = state.data.likes;
      const i = likes.indexOf(id);
      if (i >= 0) { likes.splice(i, 1); toast("Like removed"); }
      else { likes.push(id); toast("Liked"); }
      saveData();
      renderFeed();
      return;
    }

    // Toggle replies
    const replyBtn = e.target.closest("[data-replies]");
    if (replyBtn) {
      const id = replyBtn.dataset.replies;
      if (openReplies.has(id)) openReplies.delete(id);
      else openReplies.add(id);
      renderFeed();
    }
  });

  $("#feed").addEventListener("submit", (e) => {
    const form = e.target.closest("[data-reply-form]");
    if (!form) return;
    e.preventDefault();
    const input = form.querySelector("input");
    const text = input.value.trim();
    if (!text) return;
    const id = form.dataset.replyForm;
    const post = state.data.posts.find((p) => p.id === id);
    if (!post) return;
    if (!Array.isArray(post.replies)) post.replies = [];
    post.replies.push({
      author: state.user ? state.user.name : "Guest",
      text,
      time: Date.now()
    });
    openReplies.add(id);
    saveData();
    renderFeed();
    toast("Reply posted");
  });

  /* ============================================================
     DIGITAL LIBRARY
  ============================================================ */
  let libCat = "all", libType = "all", libQuery = "";

  function renderLibrary() {
    const list = $("#libList"), empty = $("#libEmpty");
    if (!list) return;
    const items = LIBRARY.filter((r) => {
      const okC = libCat === "all" || r.cat === libCat;
      const okT = libType === "all" || r.type === libType;
      const okQ = !libQuery || (r.title + " " + r.author).toLowerCase().includes(libQuery);
      return okC && okT && okQ;
    });

    empty.hidden = items.length > 0;
    list.innerHTML = items.map((r, i) =>
      '<article class="card lib-card reveal" style="transition-delay:' + (i * 40) + 'ms">' +
        '<div class="lib-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></div>' +
        '<div class="lib-body">' +
          '<h3>' + esc(r.title) + '</h3>' +
          '<p class="sub">' + esc(r.author) + ' · ' + r.year + '</p>' +
          '<div class="lib-tags"><span>' + esc(r.cat) + '</span><span>' + esc(r.type) + '</span></div>' +
          '<div class="m-actions">' +
            '<button class="btn btn-primary btn-sm" data-lib-open="' + r.id + '">Open</button>' +
            '<button class="btn btn-outline btn-sm" data-save="' + r.id + '">' + (isSaved(r.id) ? "Saved ✓" : "Save") + '</button>' +
          '</div>' +
        '</div>' +
      '</article>'
    ).join("");
    setupReveals(list);
  }

  $("#libTree").addEventListener("click", (e) => {
    const b = e.target.closest("button[data-cat]");
    if (!b) return;
    libCat = b.dataset.cat;
    $$("#libTree button").forEach((x) => x.classList.toggle("active", x === b));
    renderLibrary();
  });
  $("#libTypeTree").addEventListener("click", (e) => {
    const b = e.target.closest("button[data-type]");
    if (!b) return;
    libType = b.dataset.type;
    $$("#libTypeTree button").forEach((x) => x.classList.toggle("active", x === b));
    renderLibrary();
  });
  $("#libSearch").addEventListener("input", (e) => { libQuery = e.target.value.trim().toLowerCase(); renderLibrary(); });
  $("#libList").addEventListener("click", (e) => {
    const open = e.target.closest("[data-lib-open]");
    const save = e.target.closest("[data-save]");
    if (open) toast("Opening resource (demo)");
    if (save) toggleSave(save.dataset.save);
  });

  /* ============================================================
     ACCOUNT
  ============================================================ */
  function renderPrefs() {
    const panel = $("#prefsPanel");
    if (!panel || !state.data) return;
    const p = state.data.prefs;
    panel.innerHTML =
      '<div class="toggle-row"><span>Email reminders for deadlines</span>' +
        '<label class="switch"><input type="checkbox" data-pref="deadlineEmail"' + (p.deadlineEmail ? " checked" : "") + '><span class="slider"></span></label></div>' +
      '<div class="toggle-row"><span>Weekly study summary</span>' +
        '<label class="switch"><input type="checkbox" data-pref="weeklySummary"' + (p.weeklySummary ? " checked" : "") + '><span class="slider"></span></label></div>' +
      '<div class="toggle-row"><span>Community reply notifications</span>' +
        '<label class="switch"><input type="checkbox" data-pref="replyNotif"' + (p.replyNotif ? " checked" : "") + '><span class="slider"></span></label></div>';
  }

  function renderAccount() {
    if (!state.data) return;

    // Saved
    const savedIds = state.data.saved || [];
    const items = savedIds.map(findSaveable).filter(Boolean);
    const list = $("#savedList"), empty = $("#savedEmpty");
    if (list) {
      if (!items.length) { list.innerHTML = ""; empty.hidden = false; }
      else {
        empty.hidden = true;
        list.innerHTML = items.map((it) =>
          '<div class="saved-item">' +
            '<div class="s-ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></div>' +
            '<div class="s-body"><strong>' + esc(it.title) + '</strong><span>' + esc(it.sub) + '</span></div>' +
            '<button class="t-del" data-unsave="' + it.id + '" aria-label="Remove from saved">✕</button>' +
          '</div>'
        ).join("");
      }
    }

    // Quiz history
    const hist = state.data.quizHistory || [];
    const qh = $("#quizHistory"), qhe = $("#quizHistoryEmpty");
    if (qh) {
      if (!hist.length) { qh.innerHTML = ""; qhe.hidden = false; }
      else {
        qhe.hidden = true;
        qh.innerHTML = hist.map((h) =>
          '<div class="saved-item">' +
            '<div class="s-ico">✓</div>' +
            '<div class="s-body"><strong>Practice quiz — ' + h.score + '/' + h.total + '</strong><span>' + esc(h.date) + '</span></div>' +
          '</div>'
        ).join("");
      }
    }

    renderPrefs();
  }

  $("#savedList").addEventListener("click", (e) => {
    const b = e.target.closest("[data-unsave]");
    if (!b) return;
    toggleSave(b.dataset.unsave);
  });

  $("#accountTabs").addEventListener("click", (e) => {
    const b = e.target.closest("button[data-tab]");
    if (!b) return;
    $$("#accountTabs .tab-btn").forEach((x) => x.classList.toggle("active", x === b));
    ["saved", "quizzes", "prefs"].forEach((t) => {
      const panel = document.getElementById("tab-" + t);
      if (panel) panel.hidden = t !== b.dataset.tab;
    });
    renderAccount();
  });

  $("#prefsPanel").addEventListener("change", (e) => {
    const cb = e.target.closest("[data-pref]");
    if (!cb) return;
    state.data.prefs[cb.dataset.pref] = cb.checked;
    saveData();
    toast("Preference saved");
  });

  /* ============================================================
     SEARCH
  ============================================================ */
  const PAGE_INDEX = [
    { type: "page", title: "Home", sub: "Overview and quick access", route: "#/home" },
    { type: "page", title: "Study Materials", sub: "Notes, guides and textbooks", route: "#/materials" },
    { type: "page", title: "Past Questions", sub: "Exams and practice tests", route: "#/past-questions" },
    { type: "page", title: "AI Study Assistant", sub: "Smart learning tools", route: "#/ai" },
    { type: "page", title: "CGPA Calculator", sub: "Academic calculations", route: "#/cgpa" },
    { type: "page", title: "My Study Planner", sub: "Timetable and deadlines", route: "#/planner" },
    { type: "page", title: "Community", sub: "Student discussions", route: "#/community" },
    { type: "page", title: "Digital Library", sub: "Organized learning resources", route: "#/library" },
    { type: "page", title: "My Account", sub: "Profile and saved materials", route: "#/account" }
  ];

  const TYPE_LABELS = {
    page: "Pages",
    material: "Study Materials",
    past: "Past Questions",
    library: "Digital Library",
    community: "Community",
    help: "Help & Support"
  };
  const TYPE_ORDER = ["page", "material", "past", "library", "community", "help"];

  function buildIndex() {
    const idx = [];

    PAGE_INDEX.forEach((p) => idx.push({
      type: "page", title: p.title, sub: p.sub, route: p.route,
      keywords: p.title + " " + p.sub
    }));

    MATERIALS.forEach((m) => idx.push({
      type: "material", title: m.title, sub: m.code + " · " + m.typeLabel,
      route: "#/materials?q=" + encodeURIComponent(m.code),
      keywords: m.title + " " + m.code + " " + m.desc
    }));

    PAST.forEach((p) => idx.push({
      type: "past", title: p.code + " · " + p.title, sub: p.year + " · " + p.pages + " pages",
      route: "#/past-questions?q=" + encodeURIComponent(p.code),
      keywords: p.code + " " + p.title + " " + p.year
    }));

    LIBRARY.forEach((l) => idx.push({
      type: "library", title: l.title, sub: l.author + " · " + l.year,
      route: "#/library?q=" + encodeURIComponent(l.title),
      keywords: l.title + " " + l.author + " " + l.cat
    }));

    DOC_NAV.forEach((d) => {
      const doc = DOCS[d.key];
      if (doc) idx.push({
        type: "help", title: doc.title, sub: doc.subtitle,
        route: "#/" + d.key,
        keywords: doc.title + " " + doc.subtitle
      });
    });

    (state.data && state.data.posts ? state.data.posts : []).forEach((p) => idx.push({
      type: "community", title: p.title, sub: p.tag,
      route: "#/community",
      keywords: p.title + " " + p.tag + " " + (p.body || "")
    }));

    return idx;
  }

  function searchAll(q) {
    const query = q.trim().toLowerCase();
    if (!query) return [];
    const terms = query.split(/\s+/).filter(Boolean);
    return buildIndex().filter((item) => {
      const hay = (item.title + " " + item.sub + " " + item.keywords).toLowerCase();
      return terms.every((t) => hay.includes(t));
    });
  }

  function renderSearch(q) {
    const wrap = $("#searchResults");
    const meta = $("#searchMeta");
    const input = $("#searchPageInput");
    if (!wrap) return;

    if (input) input.value = q;
    const query = (q || "").trim();

    if (!query) {
      meta.textContent = "Type a keyword above to search across materials, past questions, the library and help articles.";
      wrap.innerHTML = '<div class="card empty"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg></span><h3>Start searching</h3><p>Try “accounting”, “economics”, “past questions” or “privacy”.</p></div>';
      return;
    }

    const results = searchAll(query);
    meta.textContent = results.length + " result" + (results.length === 1 ? "" : "s") + " for “" + query + "”";

    if (!results.length) {
      wrap.innerHTML = '<div class="card empty"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.6-3.6"/></svg></span><h3>No results found</h3><p>Try a different keyword, or browse Study Materials and Digital Library directly.</p><div class="actions"><a class="btn btn-outline" href="#/materials">Browse materials</a></div></div>';
      return;
    }

    const groups = {};
    results.forEach((r) => {
      (groups[r.type] = groups[r.type] || []).push(r);
    });

    const ICON = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6"/></svg>';

    wrap.innerHTML = TYPE_ORDER.filter((t) => groups[t]).map((type) =>
      '<section class="search-group">' +
        '<h2>' + TYPE_LABELS[type] + ' <span class="count">' + groups[type].length + '</span></h2>' +
        '<div class="search-list">' +
          groups[type].map((r, i) =>
            '<a class="card search-result" href="' + r.route + '" style="animation-delay:' + (i * 30) + 'ms">' +
              '<span class="sr-icon">' + ICON + '</span>' +
              '<span class="sr-body"><strong>' + esc(r.title) + '</strong><span>' + esc(r.sub) + '</span></span>' +
              '<span class="sr-arrow">→</span>' +
            '</a>'
          ).join("") +
        '</div>' +
      '</section>'
    ).join("");
  }

  /* ============================================================
     DOCS (Support + Legal)
  ============================================================ */
  const DOC_NAV = [
    { key: "support/help", label: "Help Centre" },
    { key: "support/faq", label: "FAQ" },
    { key: "support/contact", label: "Contact Us" },
    { key: "support/about", label: "About StudyHub" },
    { key: "legal/privacy", label: "Privacy Policy" },
    { key: "legal/terms", label: "Terms & Conditions" },
    { key: "legal/cookies", label: "Cookie Settings" },
    { key: "legal/report", label: "Report a Problem" }
  ];

  const DOCS = {
    "support/help": {
      title: "Help Centre",
      subtitle: "Guides, answers and support for every part of StudyHub.",
      html:
        '<p class="doc-lead">Find quick answers to common questions, or browse the guides below.</p>' +
        '<div class="help-grid">' +
          '<a class="help-card" href="#/support/faq"><strong>Frequently Asked Questions</strong><span>Quick answers about accounts, materials and quizzes.</span></a>' +
          '<a class="help-card" href="#/support/contact"><strong>Contact Us</strong><span>Reach the support team with a question or issue.</span></a>' +
          '<a class="help-card" href="#/legal/report"><strong>Report a Problem</strong><span>Tell us about a bug, broken link or incorrect content.</span></a>' +
          '<a class="help-card" href="#/support/about"><strong>About StudyHub</strong><span>Learn what StudyHub is and how it works.</span></a>' +
        '</div>' +
        '<h2>Popular guides</h2>' +
        '<ul class="doc-list">' +
          '<li><strong>Getting started:</strong> create an account, set your programme and level, then explore study materials.</li>' +
          '<li><strong>Saving resources:</strong> use the Save button on any material or library item to keep it in My Account.</li>' +
          '<li><strong>Practice quizzes:</strong> attempt a quiz under Past Questions and review your score in My Account.</li>' +
          '<li><strong>Planning your week:</strong> add deadlines in My Study Planner and mark them done as you go.</li>' +
          '<li><strong>Calculating CGPA:</strong> enter your courses, credits and grades in the CGPA Calculator.</li>' +
        '</ul>' +
        '<h2>Still need help?</h2>' +
        '<p>Use the <a href="#/support/contact">Contact Us</a> page and we will get back to you.</p>'
    },

    "support/faq": {
      title: "Frequently Asked Questions",
      subtitle: "The questions students ask most often.",
      html:
        '<details class="faq"><summary>How do I create an account?</summary><p>Click <strong>Log in</strong> in the top bar, switch to the <strong>Create account</strong> tab, and fill in your name, email and password. Your account is stored on this device only.</p></details>' +
        '<details class="faq"><summary>Is my data sent to a server?</summary><p>No. This demo stores everything in your browser\'s localStorage. Nothing leaves your device.</p></details>' +
        '<details class="faq"><summary>How do I save a material?</summary><p>Open <strong>Study Materials</strong> or <strong>Digital Library</strong> and click <strong>Save</strong> on any resource. Saved items appear under <strong>My Account → Saved materials</strong>.</p></details>' +
        '<details class="faq"><summary>Why do my quiz scores not appear?</summary><p>Quiz attempts are saved to the account you were signed in with. Check <strong>My Account → Quiz history</strong>.</p></details>' +
        '<details class="faq"><summary>Can I use StudyHub without an account?</summary><p>Yes. You can browse materials, practise quizzes and use the planner as a guest. Creating an account lets you keep your saved items and history in one place.</p></details>' +
        '<details class="faq"><summary>How is CGPA calculated?</summary><p>Each course contributes <em>credits × grade point</em>. GPA is the total points divided by total credits. Cumulative CGPA combines your previous CGPA and credits with the current semester.</p></details>' +
        '<details class="faq"><summary>What if I enter a CGPA above 5.00?</summary><p>The calculator only accepts values between 0.00 and 5.00 on the 5.0 scale. Anything outside that range is rejected with a message.</p></details>'
    },

    "support/contact": {
      title: "Contact Us",
      subtitle: "We usually reply within 1–2 working days.",
      html:
        '<p class="doc-lead">Have a question, suggestion or issue? Send us a message.</p>' +
        '<form class="doc-form" id="contactForm">' +
          '<label>Your name<input type="text" required placeholder="Ada Lovelace"></label>' +
          '<label>Email<input type="email" required placeholder="you@university.edu"></label>' +
          '<label>Subject<input type="text" required placeholder="How can we help?"></label>' +
          '<label>Message<textarea rows="4" required placeholder="Tell us more…"></textarea></label>' +
          '<button class="btn btn-primary" type="submit">Send message</button>' +
        '</form>' +
        '<div class="doc-success" id="contactSuccess" hidden><strong>Message sent ✅</strong><p>Thanks for reaching out. We usually reply within 1–2 working days.</p></div>' +
        '<h2>Other ways to reach us</h2>' +
        '<ul class="doc-list">' +
          '<li><strong>Support email:</strong> support@studyhub.app</li>' +
          '<li><strong>Community:</strong> post in the <a href="#/community">Community</a> feed</li>' +
          '<li><strong>Bug reports:</strong> use <a href="#/legal/report">Report a Problem</a></li>' +
        '</ul>'
    },

    "support/about": {
      title: "About StudyHub",
      subtitle: "A study platform built for university students.",
      html:
        '<p class="doc-lead">StudyHub brings materials, past questions, AI explanations, planning tools and a community into one focused workspace.</p>' +
        '<h2>What we offer</h2>' +
        '<ul class="doc-list">' +
          '<li><strong>Study Materials</strong> — notes, guides, textbooks and summaries organised by course code.</li>' +
          '<li><strong>Past Questions</strong> — previous exams plus short practice tests with instant feedback.</li>' +
          '<li><strong>AI Study Assistant</strong> — explanations, summaries and generated practice prompts.</li>' +
          '<li><strong>CGPA Calculator</strong> — semester GPA and cumulative CGPA on a 5.0 scale.</li>' +
          '<li><strong>My Study Planner</strong> — deadlines, tasks and a weekly timetable.</li>' +
          '<li><strong>Community</strong> — discussions, replies and study groups.</li>' +
          '<li><strong>Digital Library</strong> — resources organised by faculty and type.</li>' +
        '</ul>' +
        '<h2>How it works</h2>' +
        '<p>Create a free account to save materials, track quiz scores and keep your planner in sync. Everything is stored locally in your browser — no server is required for this demo.</p>' +
        '<h2>Our principles</h2>' +
        '<ul class="doc-list">' +
          '<li>Keep the student in control of their data.</li>' +
          '<li>Never show fabricated statistics or fake progress.</li>' +
          '<li>Make every tool fast, clear and accessible.</li>' +
        '</ul>'
    },

    "legal/privacy": {
      title: "Privacy Policy",
      subtitle: "How StudyHub handles your information.",
      html:
        '<p class="doc-lead">This demo stores all data locally in your browser. No information is transmitted to a server.</p>' +
        '<h2>Information we store</h2>' +
        '<ul class="doc-list">' +
          '<li>Your name, email and optional profile details (university, programme, level).</li>' +
          '<li>Your saved materials, planner tasks, quiz history and preferences.</li>' +
          '<li>Your community posts and replies.</li>' +
        '</ul>' +
        '<h2>Where it is stored</h2>' +
        '<p>All data is saved in your browser\'s <code>localStorage</code>. It stays on your device and is not shared with third parties.</p>' +
        '<h2>Your choices</h2>' +
        '<ul class="doc-list">' +
          '<li>You can edit your profile at any time.</li>' +
          '<li>You can delete your account from <strong>My Account → Preferences → Delete account</strong>.</li>' +
          '<li>Clearing your browser data removes everything StudyHub has stored.</li>' +
        '</ul>' +
        '<h2>Cookies</h2>' +
        '<p>StudyHub does not set tracking cookies. See <a href="#/legal/cookies">Cookie Settings</a> for preferences.</p>' +
        '<h2>Contact</h2>' +
        '<p>Questions about privacy? Use the <a href="#/support/contact">Contact Us</a> page.</p>'
    },

    "legal/terms": {
      title: "Terms and Conditions",
      subtitle: "The rules for using StudyHub.",
      html:
        '<p class="doc-lead">By using StudyHub you agree to these terms.</p>' +
        '<h2>Use of the platform</h2>' +
        '<p>StudyHub is provided for personal study and revision. You agree not to misuse the platform or attempt to disrupt it.</p>' +
        '<h2>Content</h2>' +
        '<ul class="doc-list">' +
          '<li>Study materials and past questions are illustrative samples in this demo.</li>' +
          '<li>You are responsible for the content you post in the community.</li>' +
          '<li>Do not post harmful, abusive or misleading content.</li>' +
        '</ul>' +
        '<h2>Account responsibility</h2>' +
        '<p>You are responsible for keeping your account details safe. In this demo, accounts are stored on your device.</p>' +
        '<h2>Limitation of liability</h2>' +
        '<p>StudyHub is provided “as is” without warranties of any kind. We are not liable for any loss arising from use of the platform.</p>' +
        '<h2>Changes</h2>' +
        '<p>We may update these terms from time to time. Continued use means you accept the updated terms.</p>' +
        '<h2>Contact</h2>' +
        '<p>Questions about these terms? Use the <a href="#/support/contact">Contact Us</a> page.</p>'
    },

    "legal/cookies": {
      title: "Cookie Settings",
      subtitle: "Choose which cookies StudyHub may use.",
      html:
        '<p class="doc-lead">StudyHub uses browser storage to keep your account and preferences working. You can choose which categories to allow.</p>' +
        '<div id="cookiePanel"></div>' +
        '<button class="btn btn-primary" id="cookieSave" style="margin-top:16px">Save preferences</button>' +
        '<h2>About cookies</h2>' +
        '<p>Essential storage is required for your account, saved items and preferences to work. Analytics and marketing cookies are optional and only store your choice locally in this demo.</p>'
    },

    "legal/report": {
      title: "Report a Problem",
      subtitle: "Tell us about a bug, broken link or incorrect content.",
      html:
        '<p class="doc-lead">We aim to fix reported issues quickly. Please include as much detail as you can.</p>' +
        '<form class="doc-form" id="reportForm">' +
          '<label>What is the problem?<select required>' +
            '<option value="">Select a category</option>' +
            '<option>Broken link</option>' +
            '<option>Incorrect content</option>' +
            '<option>Bug or error</option>' +
            '<option>Accessibility issue</option>' +
            '<option>Other</option>' +
          '</select></label>' +
          '<label>Where did it happen?<input type="text" placeholder="e.g. Study Materials → ACC 101"></label>' +
          '<label>Describe the issue<textarea rows="4" required placeholder="What did you expect to happen, and what happened instead?"></textarea></label>' +
          '<label>Your email (optional)<input type="email" placeholder="you@university.edu"></label>' +
          '<button class="btn btn-primary" type="submit">Submit report</button>' +
        '</form>' +
        '<div class="doc-success" id="reportSuccess" hidden><strong>Report received ✅</strong><p>Thanks for helping us improve StudyHub. We will review your report.</p></div>'
    }
  };

  function renderCookies() {
    const panel = $("#cookiePanel");
    if (!panel) return;
    const c = state.data.cookies;
    panel.innerHTML =
      '<div class="toggle-row"><span><strong>Essential</strong><br><small style="color:var(--muted)">Required for accounts, saved items and preferences.</small></span>' +
        '<label class="switch"><input type="checkbox" checked disabled><span class="slider"></span></label></div>' +
      '<div class="toggle-row"><span><strong>Analytics</strong><br><small style="color:var(--muted)">Helps us understand how the site is used.</small></span>' +
        '<label class="switch"><input type="checkbox" data-cookie="analytics"' + (c.analytics ? " checked" : "") + '><span class="slider"></span></label></div>' +
      '<div class="toggle-row"><span><strong>Marketing</strong><br><small style="color:var(--muted)">Used to personalise recommendations.</small></span>' +
        '<label class="switch"><input type="checkbox" data-cookie="marketing"' + (c.marketing ? " checked" : "") + '><span class="slider"></span></label></div>';
  }

  function renderDoc(path, sub) {
    let key = path + "/" + (sub || "");
    if (!DOCS[key]) key = path === "legal" ? "legal/privacy" : "support/help";

    const doc = DOCS[key];
    $("#docTitle").textContent = doc.title;
    $("#docSub").textContent = doc.subtitle;
    $("#docContent").innerHTML = doc.html;
    document.title = doc.title + " — StudyHub";

    $("#docNav").innerHTML =
      '<h4>Support</h4><ul>' +
        DOC_NAV.filter((d) => d.key.startsWith("support")).map((d) =>
          '<li><a href="#/' + d.key + '" class="' + (d.key === key ? "active" : "") + '">' + d.label + '</a></li>'
        ).join("") +
      '</ul>' +
      '<h4>Legal</h4><ul>' +
        DOC_NAV.filter((d) => d.key.startsWith("legal")).map((d) =>
          '<li><a href="#/' + d.key + '" class="' + (d.key === key ? "active" : "") + '">' + d.label + '</a></li>'
        ).join("") +
      '</ul>';

    bindDocForms(key);
  }

  function bindDocForms(key) {
    const contact = $("#contactForm");
    if (contact) {
      contact.addEventListener("submit", (e) => {
        e.preventDefault();
        contact.hidden = true;
        const ok = $("#contactSuccess");
        if (ok) ok.hidden = false;
        toast("Message sent — we will get back to you");
      });
    }

    const report = $("#reportForm");
    if (report) {
      report.addEventListener("submit", (e) => {
        e.preventDefault();
        report.hidden = true;
        const ok = $("#reportSuccess");
        if (ok) ok.hidden = false;
        toast("Report submitted");
      });
    }

    if (key === "legal/cookies") {
      renderCookies();
      const panel = $("#cookiePanel");
      if (panel) {
        panel.addEventListener("change", (e) => {
          const cb = e.target.closest("[data-cookie]");
          if (!cb) return;
          state.data.cookies[cb.dataset.cookie] = cb.checked;
          saveData();
          toast("Cookie preference updated");
        });
      }
      const save = $("#cookieSave");
      if (save) save.addEventListener("click", () => {
        saveData();
        toast("Cookie preferences saved");
      });
    }
  }

  /* ============================================================
     REVEAL ON SCROLL
  ============================================================ */
  let revealObserver = null;

  function setupReveals(root = document) {
    const els = $$(".reveal:not(.in)", root);
    if (!("IntersectionObserver" in window)) {
      els.forEach((el) => el.classList.add("in"));
      return;
    }
    if (!revealObserver) {
      revealObserver = new IntersectionObserver((entries) => {
        entries.forEach((en) => {
          if (en.isIntersecting) {
            en.target.classList.add("in");
            revealObserver.unobserve(en.target);
          }
        });
      }, { rootMargin: "0px 0px -60px 0px", threshold: 0.05 });
    }
    els.forEach((el) => revealObserver.observe(el));
  }

  function enhanceReveals(root = document) {
    $$(".section-head, main .card, .page-head .inner > *", root).forEach((el) => el.classList.add("reveal"));
    setupReveals(root);
  }

  /* ============================================================
     ROUTER
  ============================================================ */
  function parseHash() {
    const raw = location.hash.replace(/^#\/?/, "");
    const parts = raw.split("?");
    const pathParts = parts[0].split("/").filter(Boolean);
    return {
      path: pathParts[0] || "home",
      sub: pathParts[1] || null,
      params: new URLSearchParams(parts[1] || "")
    };
  }

  const PAGE_TITLES = {
    home: "Home",
    materials: "Study Materials",
    "past-questions": "Past Questions",
    ai: "AI Study Assistant",
    cgpa: "CGPA Calculator",
    planner: "My Study Planner",
    community: "Community",
    library: "Digital Library",
    account: "My Account",
    search: "Search"
  };

  function showPage(path, sub, params) {
    let id = "page-" + path;
    if (path === "support" || path === "legal") id = "page-doc";

    const target = document.getElementById(id) || document.getElementById("page-home");
    $$(".page").forEach((p) => p.classList.toggle("active", p === target));
    $$("[data-nav]").forEach((a) => a.classList.toggle("active", a.dataset.nav === path));

    if (path === "support" || path === "legal") renderDoc(path, sub);
    if (path === "search") renderSearch(params.get("q") || "");

    // Reset + re-observe reveals inside the shown page
    target.querySelectorAll(".reveal").forEach((el) => {
      el.classList.remove("in");
      if (revealObserver) revealObserver.unobserve(el);
    });
    requestAnimationFrame(() => {
      if (target.classList.contains("active")) setupReveals(target);
    });

    // Title
    if (path === "support" || path === "legal") {
      // handled in renderDoc
    } else {
      document.title = (PAGE_TITLES[path] || "StudyHub") + " — StudyHub";
    }

    mobileMenu.hidden = true;
    menuToggle.setAttribute("aria-expanded", "false");
    menuToggle.setAttribute("aria-label", "Open menu");
  }

  function applyParams(path, params) {
    const q = params.get("q");

    if (path === "materials") {
      matQuery = q ? q.toLowerCase() : "";
      const el = $("#matSearch");
      if (el) el.value = q || "";
      renderMaterials();
    } else if (path === "library") {
      libQuery = q ? q.toLowerCase() : "";
      const el = $("#libSearch");
      if (el) el.value = q || "";
      renderLibrary();
    } else if (path === "past-questions") {
      pqQuery = q ? q.toLowerCase() : "";
      const el = $("#pqSearch");
      if (el) el.value = q || "";
      renderPast();
    }
  }

  function router() {
    const { path, sub, params } = parseHash();
    state.route = path;
    state.sub = sub;
    state.params = params;

    showPage(path, sub, params);

    // Per-page renders
    if (path === "materials") renderMaterials();
    if (path === "past-questions") renderPast();
    if (path === "library") renderLibrary();
    if (path === "community") renderFeed();
    if (path === "planner") renderTaskList();
    if (path === "cgpa") renderCgpa();
    if (path === "account") renderAccount();

    applyParams(path, params);

    window.scrollTo(0, 0);
  }

  window.addEventListener("hashchange", router);

  /* ============================================================
     INIT
  ============================================================ */
  function init() {
    // Restore session
    const email = LS.get(SESSION_KEY, null);
    if (email) {
      const u = getUsers().find((x) => x.email.toLowerCase() === String(email).toLowerCase());
      if (u) state.user = u;
    }

    loadData();
    refreshUI();

    // Static content renders
    renderQuiz();
    renderCgpa();
    renderTaskList();
    renderFeed();
    renderLibrary();
    renderMaterials();
    renderPast();

    // Page title + routing
    $("#year").textContent = new Date().getFullYear();
    router();

    enhanceReveals(document);
  }

  init();
})();
</script>
</body>
</html>
