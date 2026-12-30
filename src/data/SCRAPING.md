# Speedway Standings Scraper Snippets (2027)

Open the official standings URL in Chrome or Firefox, press **F12 → Console** (type `allow pasting` first if prompted), and paste the **Universal Auto-Detect Snippet** below.

## Official Standings URLs

* `pge-ekstraliga`: `https://ekstraliga.pl`
* `sgb-premiership`: `https://britishspeedway.co.uk`
* `sgb-championship`: `https://britishspeedway.co.uk`
* `speedwayligaen`: `https://speedwayligaen.dk`
* `elitserien`: `https://svemo.se` *(Speedway → Elitserien → Tabell)*
* `sgp`: `https://fimspeedway.com` *(Select 2027)*

---

## Universal Auto-Detect Console Snippet (All Leagues)

```javascript
(() => {
  const host = location.hostname;
  const toInt = (s) => parseInt((s || '0').replace(/[^\d-]/g, ''), 10) || 0;
  let teams = [];

  // 1. POLISH PGE EKSTRALIGA (ekstraliga.pl)
  if (host.includes('ekstraliga.pl')) {
    const divs = [...document.querySelectorAll('div')].filter((el) => {
      const lines = el.innerText.split('\n').map((s) => s.trim()).filter(Boolean);
      return lines.length >= 9 && lines.length <= 12 && /^\d+\.\$/.test(lines[0]) && el.querySelector('img');
    });
    const rows = divs.filter((el) => !divs.some((other) => other !== el && el.contains(other)));
    teams = rows.map((el, i) => {
      const l = el.innerText.split('\n').map((s) => s.trim()).filter(Boolean);
      const nums = l.slice(2).filter((v) => /^-?\d+\$/.test(v));
      return {
        pos: toInt(l[0]) || i + 1,
        name: l[1].replace(/\s+/g, ' '),
        m: toInt(nums[0]),
        w: toInt(nums[1]),
        d: toInt(nums[2]),
        l: toInt(nums[3]),
        bp: toInt(nums[4]),
        diff: nums[6] ?? '0',
        pts: toInt(nums[5]),
      };
    });
  }

  // 2. BRITISH PREMIERSHIP & CHAMPIONSHIP (britishspeedway.co.uk)
  else if (host.includes('britishspeedway.co.uk')) {
    const rows = [...(document.querySelector('table')?.querySelectorAll('tr') || [])]
      .map((tr) => [...tr.querySelectorAll('td')].map((td) => td.innerText.trim()))
      .filter((c) => c.length >= 14 && /^\d+\$/.test(c[0]));
    teams = rows.map((c, i) => ({
      pos: toInt(c[0]) || i + 1,
      name: c[1].replace(/\s+/g, ' '),
      m: toInt(c[2]),
      w: toInt(c[3]) + toInt(c[6]),
      d: toInt(c[4]) + toInt(c[7]),
      l: toInt(c[5]) + toInt(c[8]),
      f: toInt(c[9]),
      a: toInt(c[10]),
      pts: toInt(c[11]),
      totalPts: toInt(c[14] ?? c[11]),
    }));
  }

  // 3. DANISH SPEEDWAYLIGAEN (speedwayligaen.dk)
  else if (host.includes('speedwayligaen.dk')) {
    const logoNames = {
      seslogo: 'Sønderjylland Elite Speedway',
      a5e4a83d: 'Slangerup',
      d40a8d76: 'Team Fjelsted',
      holsted: 'Holsted Tigers',
      '96e1c4fe': 'GSK Liga (Grindsted)',
      e5cc9c4d: 'Esbjerg Vikings',
      'bsc-logo': 'Nordjysk Elite Speedway',
      'region-varde': 'Region Varde Elitesport',
    };
    const rows = [...(document.querySelector('table')?.querySelectorAll('tr') || [])]
      .filter((tr) => tr.querySelectorAll('td').length >= 8);
    teams = rows.map((tr, i) => {
      const tds = [...tr.querySelectorAll('td')];
      const img = tds[0].querySelector('img');
      const src = (img?.src || '').toLowerCase();
      const matched = Object.entries(logoNames).find(([k]) => src.includes(k))?.[1];
      const c = tds.map((td) => td.innerText.trim());
      return {
        pos: i + 1,
        name: (img?.title || img?.alt || matched || tds[0].innerText.trim() || `Team ${i + 1}`).trim(),
        m: toInt(c[1]),
        w: toInt(c[2]),
        d: toInt(c[3]),
        l: toInt(c[4]),
        bp: toInt(c[7]),
        diff: c[5],
        pts: toInt(c[8]),
      };
    });
  }

  // 4. FIM SGP WORLD CHAMPIONSHIP (fimspeedway.com)
  else if (host.includes('fimspeedway.com')) {
    const getCountry = (el) => {
      const src = decodeURIComponent([...el.querySelectorAll('img')].map((i) => i.src).join(' '));
      if (src.includes('#012169') && src.includes('10080')) return 'Australia';
      if (src.includes('#012169')) return 'Great Britain';
      if (src.includes('#dc143c')) return 'Poland';
      if (src.includes('#c60c30')) return 'Denmark';
      if (src.includes('#006aa7')) return 'Sweden';
      if (src.includes('#9E3039')) return 'Latvia';
      if (src.includes('#11457e')) return 'Czech Republic';
      if (src.includes('#FFCE00')) return 'Germany';
      if (src.includes('#005BBB')) return 'Ukraine';
      return '';
    };
    const candidates = [...document.querySelectorAll('main div, main tr, main li')].filter((el) => {
      const hasFlag = [...el.querySelectorAll('img')].some((img) => img.src.startsWith('data:image/svg+xml'));
      if (!hasFlag) return false;
      const lines = el.innerText.split('\n').map((s) => s.trim()).filter(Boolean);
      return lines.length >= 4 && lines.length <= 25 && /^\d+\$/.test(lines[0]) && /^[A-Za-zÀ-ž]/.test(lines[1]);
    });
    const rows = candidates.filter((el) => !candidates.some((other) => other !== el && el.contains(other)));
    teams = rows.map((row, i) => {
      const lines = row.innerText.split('\n').map((s) => s.trim()).filter(Boolean);
      return {
        pos: parseInt(lines[0], 10) || i + 1,
        name: lines[1] || '',
        country: getCountry(row),
        pts: parseInt(lines[lines.length - 1], 10) || 0,
      };
    });
  }

  // 5. SWEDISH ELITSERIEN (svemo.se)
  else {
    let rows = [...document.querySelectorAll('table tr')]
      .map((tr) => [...tr.querySelectorAll('td')].map((td) => td.innerText.trim()))
      .filter((c) => c.length >= 6 && /^\d+\.?\$/.test(c[0]));
    if (rows.length === 0) {
      const divs = [...document.querySelectorAll('main div, section div')].filter((el) => {
        const lines = el.innerText.split('\n').map((s) => s.trim()).filter(Boolean);
        return lines.length >= 6 && lines.length <= 12 && /^\d+\.?\$/.test(lines[0]) && /^[A-Za-zÅÄÖ]/.test(lines[1]);
      });
      rows = divs
        .filter((el) => !divs.some((other) => other !== el && el.contains(other)))
        .map((el) => el.innerText.split('\n').map((s) => s.trim()).filter(Boolean));
    }
    teams = rows.map((c, i) => ({
      pos: toInt(c[0]) || i + 1,
      name: c[1].replace(/\s+/g, ' '),
      m: toInt(c[2]),
      w: toInt(c[3]),
      d: toInt(c[4]),
      l: toInt(c[5]),
      bp: c.length >= 9 ? toInt(c[6]) : 0,
      diff: c.length >= 8 ? c[c.length - 2] : '0',
      pts: toInt(c[c.length - 1]),
    }));
  }

  const out = JSON.stringify(teams, null, 2);
  console.log(out);
  if (typeof copy === 'function') copy(out);
  else navigator.clipboard?.writeText(out);
  console.log(`Copied ${teams.length} entries from ${host}!`);
})();
```
