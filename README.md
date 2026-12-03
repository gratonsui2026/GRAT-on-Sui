<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GRAT on Sui - Whitepaper</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box}
  body{font-family:'Segoe UI',Arial,sans-serif;background:#070707;color:#fff;line-height:1.75}
  a{color:#ffd700}
  .hero{background:linear-gradient(135deg,#0a1f14 0%,#111827 50%,#000 100%);text-align:center;padding:50px 20px 40px;border-bottom:5px solid #ffd700}
  .hero img{width:220px;height:220px;object-fit:cover;border-radius:50%;border:5px solid #ffd700;box-shadow:0 0 30px #ffd700}
  .hero h1{font-size:54px;letter-spacing:3px;margin-top:18px}
  .hero h1 span{color:#ffd700}
  .hero .tag{font-size:20px;font-weight:700;color:#ffe27a;margin:8px 0}
  .hero p{color:#d1d5db;max-width:750px;margin:10px auto;font-size:16px}
  .badge{display:inline-block;background:#ffd700;color:#000;padding:8px 22px;border-radius:30px;font-weight:800;font-size:13px;margin:5px}
  .badge2{display:inline-block;background:#fff;color:#000;padding:8px 22px;border-radius:30px;font-weight:800;font-size:13px;margin:5px}
  .container{max-width:900px;margin:0 auto;padding:30px 20px 60px}
  .toc{background:#111827;border:2px solid #ffd700;border-radius:18px;padding:28px;margin-bottom:26px}
  .toc h2{color:#ffd700;font-size:26px;margin-bottom:12px}
  .toc ol{padding-left:20px;color:#e5e7eb}
  .toc li{margin:7px 0}
  .card{border-radius:18px;padding:30px;margin-bottom:24px;border:1px solid rgba(255,255,255,.2)}
  .card h2{font-size:27px;margin-bottom:14px}
  .card h3{margin:16px 0 8px}
  .card p{font-size:16px}
  .card ul,.card ol{padding-left:20px;margin:10px 0}
  .card li{margin:7px 0}
  .box{background:rgba(0,0,0,.5);border:1px dashed #fff;border-radius:12px;padding:16px;word-break:break-all;font-size:13px;margin:14px 0}
  .grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:14px}
  .mini{background:rgba(0,0,0,.35);border-radius:12px;padding:18px;text-align:center}
  .mini b{font-size:24px;display:block}
  .mini span{font-size:13px;opacity:.9}
  .btn{display:inline-block;padding:14px 28px;border-radius:30px;font-weight:800;text-decoration:none;margin:8px 5px}
  .center{text-align:center}
  .footer{text-align:center;padding:30px;color:#9ca3af;font-size:13px;border-top:1px solid #333}
  @media(max-width:600px){.hero h1{font-size:34px}.grid{grid-template-columns:1fr}.hero img{width:160px;height:160px}}

  /* 1 GOLD */
  .s1{background:linear-gradient(135deg,#2b1d00,#7c5a00);border-color:#ffd700}
  .s1 h2{color:#ffd700;border-left:6px solid #ffd700;padding-left:12px}
  .s1 b{color:#ffe27a}
  /* 2 GREEN */
  .s2{background:linear-gradient(135deg,#052e16,#0a5c2e);border-color:#22c55e}
  .s2 h2{color:#86efac;border-left:6px solid #22c55e;padding-left:12px}
  .s2 b{color:#d1fae5}
  /* 3 LIGHT BLUE */
  .s3{background:linear-gradient(135deg,#0c4a6e,#0284c7);border-color:#7dd3fc}
  .s3 h2{color:#e0f2fe;border-left:6px solid #7dd3fc;padding-left:12px}
  /* 4 TEAL */
  .s4{background:linear-gradient(135deg,#042f2e,#0f766e);border-color:#2dd4bf}
  .s4 h2{color:#99f6e4;border-left:6px solid #2dd4bf;padding-left:12px}
  .s4 b{color:#ccfbf1}
  /* 5 BLUE */
  .s5{background:linear-gradient(135deg,#0a1a3d,#1e3a8a);border-color:#60a5fa}
  .s5 h2{color:#93c5fd;border-left:6px solid #60a5fa;padding-left:12px}
  .s5 .mini b{color:#dbeafe}
  .s5 .btn{background:#60a5fa;color:#000}
  /* 6 PURPLE */
  .s6{background:linear-gradient(135deg,#2e1065,#7c3aed);border-color:#c084fc}
  .s6 h2{color:#e9d5ff;border-left:6px solid #c084fc;padding-left:12px}
  .s6 b{color:#f5d0fe}
  /* 7 RED */
  .s7{background:linear-gradient(135deg,#450a0a,#b91c1c);border-color:#f87171}
  .s7 h2{color:#fecaca;border-left:6px solid #f87171;padding-left:12px}
  /* 8 DARK GREEN ROADMAP */
  .s8{background:linear-gradient(135deg,#022c22,#14532d);border-color:#4ade80}
  .s8 h2{color:#bbf7d0;border-left:6px solid #4ade80;padding-left:12px}
  .s8 li{list-style:none;background:rgba(0,0,0,.35);padding:12px 16px;border-radius:10px;margin:10px 0;border-left:4px solid #4ade80}
  /* 9 ORANGE */
  .s9{background:linear-gradient(135deg,#431407,#ea580c);border-color:#fb923c}
  .s9 h2{color:#fed7aa;border-left:6px solid #fb923c;padding-left:12px}
  /* 10 CYAN LINKS */
  .s10{background:linear-gradient(135deg,#082f49,#0369a1);border-color:#22d3ee}
  .s10 h2{color:#a5f3fc;border-left:6px solid #22d3ee;padding-left:12px}
  .s10 a{color:#fff;font-weight:700}
  /* 11 PINK EXCHANGE */
  .s11{background:linear-gradient(135deg,#4a044e,#c026d3);border-color:#f0abfc}
  .s11 h2{color:#f5d0fe;border-left:6px solid #f0abfc;padding-left:12px}
  .s11 b{color:#fff}
  /* 12 GOLD LISTING */
  .s12{background:linear-gradient(135deg,#3b2a00,#a16207);border-color:#fde047}
  .s12 h2{color:#fef08a;border-left:6px solid #fde047;padding-left:12px}
  .s12 .btn{background:#ffd700;color:#000}
  .s12 .btn-outline{background:transparent;color:#fff;border:2px solid #fff}
  /* 13 GREY DISCLAIMER */
  .s13{background:#1f2937;border-color:#6b7280}
  .s13 h2{color:#e5e7eb}
  .s13 p{color:#9ca3af;font-size:14px}
</style>
</head>
<body>

<div class="hero">
  <img src="https://files.catbox.moe/kjpxot.jpg" alt="GRAT ON SUI">
  <h1>GRAT <span>ON SUI</span></h1>
  <div class="tag">GRAT = Growth, Reward And Trust</div>
  <p>Community token on Sui Blockchain. Built by the community, for the community.</p>
  <div style="margin-top:16px">
    <span class="badge">200K FIXED SUPPLY</span>
    <span class="badge2">NO MINT</span>
    <span class="badge">VERIFIED CONTRACT ✅</span>
  </div>
  <div style="margin-top:18px">
    <a class="btn" style="background:#ffd700;color:#000" href="https://app.cetus.zone" target="_blank">Buy on Cetus 🚀</a>
    <a class="btn" style="background:transparent;color:#fff;border:2px solid #fff" href="https://gratonsui.com" target="_blank">gratonsui.com</a>
  </div>
  <p style="margin-top:16px">Tokenomics: Total Supply 200,000 GRAT (Fixed) | No Mint | No Burn | Decimals: 9</p>
</div>

<div class="container">

<div class="toc">
  <h2>TABLE OF CONTENTS</h2>
  <ol>
    <li>What Is GRAT?</li><li>Letter From The Team</li><li>Abstract</li><li>Vision & Mission</li><li>Token Information</li><li>Tokenomics & Distribution</li><li>Liquidity Lock & Supply Security</li><li>Roadmap</li><li>How To Buy</li><li>Official Links & Verification Status</li><li>Exchange - From DEX To CEX</li><li>Listing Information</li><li>Disclaimer</li>
  </ol>
</div>

<div class="card s1">
  <h2>1. WHAT IS GRAT?</h2>
  <p><b>GRAT = Growth, Reward And Trust</b></p>
  <ul>
    <li><b>G - Growth:</b> GRAT grows together with the Community. We are not here to disappear, we are here to grow.</li>
    <li><b>R - Reward:</b> Everyone who holds, supports and shares GRAT will be rewarded. Community first.</li>
    <li><b>A - And</b></li>
    <li><b>T - Trust:</b> Truth and trust are our foundation. Contract Verified, Liquidity Locked, Supply Fixed.</li>
  </ul>
  <p><b>GRAT is not just a memecoin. GRAT is a promise.</b></p>
</div>

<div class="card s2">
  <h2>2. LETTER FROM THE TEAM - WHY PEOPLE ARE NOT TRADING YET? WE UNDERSTAND.</h2>
  <p>Many people see GRAT and hesitate. Not because GRAT is not good, but because of one reason: They see "Proceed with caution" in wallet.</p>
  <p style="margin-top:10px">In crypto, people are afraid of scam tokens. We understand that fear. It is normal.</p>
  <p style="margin-top:10px">But here is the truth: GRAT is not here for a quick pump and dump. We are not here to run away.</p>
  <p style="margin-top:10px">We are here for the Community.</p>
  <p style="margin-top:10px"><b>Our Contract is now VERIFIED on SuiVision.</b> Our source code is public for everyone to see. No hidden mint, no hidden functions.</p>
  <p style="margin-top:10px">Our mission is simple: Build <b>Growth</b>, give <b>Reward</b>, earn <b>Trust</b>.</p>
  <p style="margin-top:10px"><i>Verified is not our dream. Verified is our starting point.</i></p>
</div>

<div class="card s3">
  <h2>3. ABSTRACT</h2>
  <p>GRAT on Sui ($GRT) is a community-driven token on the Sui Network. <b>GRAT means Growth, Reward And Trust.</b></p>
  <p style="margin-top:10px">Created for fun, community, and fair distribution. No hidden allocation. Transparent and simple.</p>
  <p style="margin-top:10px">GRAT was built to give everyone a fair chance to participate in the growth of a community token on one of the fastest blockchains in the world.</p>
  <p style="margin-top:10px"><i>Built by the community, for the community.</i></p>
</div>

<div class="card s4">
  <h2>4. VISION & MISSION</h2>
  <p><b>Vision:</b> To build one of the strongest meme communities on Sui, built on Growth, Reward And Trust.</p>
  <p style="margin-top:10px"><b>Mission:</b> Fair chance for everyone to own $GRT, trade easily on Cetus, and grow together with transparency and trust.</p>
</div>

<div class="card s5">
  <h2>5. TOKEN INFORMATION</h2>
  <div class="grid">
    <div class="mini"><b>$GRT</b><span>Ticker</span></div>
    <div class="mini"><b>200,000</b><span>Total Supply</span></div>
    <div class="mini"><b>Sui Network</b><span>Network</span></div>
    <div class="mini"><b>9 Decimals</b><span>Decimals</span></div>
  </div>
  <ul style="margin-top:14px">
    <li><b>Token Name:</b> GRAT on Sui</li>
    <li><b>Ticker:</b> $GRT</li>
    <li><b>Meaning:</b> Growth, Reward And Trust</li>
    <li><b>Network:</b> Sui Network</li>
    <li><b>Standard:</b> Sui Coin Standard</li>
    <li><b>Total Supply:</b> 200,000 $GRT</li>
    <li><b>Decimals:</b> 9</li>
    <li><b>Official Website:</b> https://gratonsui.com</li>
  </ul>
  <h3>Contract Address</h3>
  <div class="box">0x1eb5e3aba930dde9489929b045a9d4f3d63334246e6e6bcdfdf9fc6cc34b6e21::grt::GRT</div>
  <a class="btn" href="https://suivision.xyz/package/0x1eb5e3aba930dde9489929b045a9d4f3d63334246e6e6bcdfdf9fc6cc34b6e21?tab=Code" target="_blank">View Verified Contract ✅</a>
</div>

<div class="card s6">
  <h2>6. TOKENOMICS & DISTRIBUTION</h2>
  <p><b>Total Supply: 200,000 $GRT</b></p>
  <ul>
    <li><b>Community - 75,000 $GRT (37.5%)</b> - For community distribution, airdrops, rewards and growth.</li>
    <li><b>Liquidity Pool - 67,000 $GRT (33.5%)</b> - For trading on Cetus. LOCKED.</li>
    <li><b>Marketers - 50,000 $GRT (25%)</b> - For marketing, partnerships and awareness.</li>
    <li><b>Investors - 7,000 $GRT (3.5%)</b> - 1,750 $GRT x 4 Investors.</li>
    <li><b>Funder - 1,000 $GRT (0.5%)</b> - For initial funding.</li>
  </ul>
  <p><b>Verification:</b> 75,000 + 67,000 + 50,000 + 7,000 + 1,000 = 200,000 $GRT (100%) ✅</p>
  <p>No team wallet holds hidden supply. All allocation is public.</p>
</div>

<div class="card s7">
  <h2>7. LIQUIDITY LOCK & SUPPLY SECURITY</h2>
  <p>🔒 <b>Liquidity Lock:</b> The Liquidity Pool of 67,000 $GRT is LOCKED. No one can remove the Liquidity, not even the Team. Community funds are safe. Status: LOCKED ✅</p>
  <p style="margin-top:10px"><b>Mint & Supply:</b> Total Supply is fixed at 200,000 $GRT. No further minting will occur. Supply is locked, no inflation. No mint authority. This is proven in our Verified Source Code on SuiVision.</p>
</div>

<div class="card s8">
  <h2>8. ROADMAP</h2>
  <ul>
    <li><b>Phase 1 - Launch:</b> Token Creation, Website, Telegram & X Community</li>
    <li><b>Phase 2 - Community:</b> Community Distribution of 75,000 $GRT</li>
    <li><b>Phase 3 - Trading:</b> Liquidity Pool 67,000 $GRT on Cetus - LOCKED 🔒</li>
    <li><b>Phase 4 - Growth:</b> More holders, partnerships, listings, Verification - SuiVision Verified ✅</li>
    <li><b>Phase 5 - Listing:</b> Official Market Listing - 30 November 2026</li>
    <li><b>Phase 6 - Exchange:</b> CEX Listing - From DEX to Centralized Exchange 🚀</li>
  </ul>
  <p><b>Verification Goal:</b> SuiVision Verified ✅, Sui Wallet Verified, Cetus Verified, CoinGecko Listing, CoinMarketCap Listing.</p>
</div>

<div class="card s9">
  <h2>9. HOW TO BUY</h2>
  <ol>
    <li>Download Sui Wallet</li>
    <li>Buy SUI</li>
    <li>Go to Cetus - https://app.cetus.zone</li>
    <li>Paste Contract Address</li>
    <li>Swap SUI for $GRT</li>
  </ol>
  <p>Always verify you are using the official Contract Address above. Beware of fake tokens. Check our Verified Contract on SuiVision before buying.</p>
</div>

<div class="card s10">
  <h2>10. OFFICIAL LINKS & VERIFICATION STATUS</h2>
  <ul>
    <li><b>Website:</b> https://gratonsui.com</li>
    <li><b>Linktree:</b> https://linktr.ee/gratcoins</li>
    <li><b>Telegram:</b> https://t.me/GRATonSui_Official</li>
    <li><b>X (Twitter):</b> https://x.com/GRATonSui</li>
    <li><b>Buy on Cetus:</b> https://app.cetus.zone</li>
    <li><b>Verified Contract (SuiVision):</b> https://suivision.xyz/package/0x1eb5e3aba930dde9489929b045a9d4f3d63334246e6e6bcdfdf9fc6cc34b6e21?tab=Code</li>
  </ul>
  <p><b>Verification Status:</b> ✅ VERIFIED on SuiVision. Application in progress for Sui Registry, Cetus, CoinGecko and CoinMarketCap.</p>
</div>

<div class="card s11">
  <h2>11. EXCHANGE - FROM DEX TO CEX 🚀</h2>
  <p>GRAT starts on Cetus (DEX). That is our first market.</p>
  <p style="margin-top:10px">But GRAT will not stop there. After Verification, GRAT will move to Centralized Exchange (CEX).</p>
  <h3>Our Exchange Journey:</h3>
  <p><b>Step 1:</b> Cetus (DEX) - Already Live</p>
  <p><b>Step 2:</b> Verification - SuiVision Verified ✅, CoinGecko & CoinMarketCap in progress</p>
  <p><b>Step 3:</b> CEX Listing - MEXC, Gate.io, Bitget, KuCoin</p>
  <h3>Why Exchange?</h3>
  <ul>
    <li>So people everywhere can buy GRAT with Naira, Dollar, USDT, without Sui Wallet stress</li>
    <li>So GRAT becomes known around the world</li>
    <li>So GRAT price becomes stronger</li>
  </ul>
  <p>We did not come to stay only on Cetus. We came to go to Exchange. We came for the Community. We came to stay in the world.</p>
  <p><b>GRAT on Exchange is our next destination.</b></p>
</div>

<div class="card s12 center">
  <h2>12. LISTING INFORMATION</h2>
  <p><b style="font-size:26px">30 November 2026</b></p>
  <p>6:00 PM WAT (Nigeria) / 12:00 PM EST (New York, USA) / 9:00 AM PST (California, USA)</p>
  <p>Platform: Cetus - https://app.cetus.zone</p>
  <br>
  <a class="btn" href="https://t.me/GRATonSui_Official" target="_blank">Join Telegram</a>
  <a class="btn btn-outline" href="https://x.com/GRATonSui" target="_blank">Follow on X</a>
</div>

<div class="card s13">
  <h2>13. DISCLAIMER</h2>
  <p>Crypto is volatile. $GRT is a meme token for community and fun. Not financial advice. Do your own research. Only invest what you can afford to lose.</p>
</div>

</div>

<div class="footer">
  GRAT = Growth, Reward And Trust | https://gratonsui.com<br>
  © 2026 GRAT on Sui. All rights reserved.
</div>

</body>
</html>
