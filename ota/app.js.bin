(function () {
  'use strict';

  // 标准六合彩 1~49 号码波色映射
  const RED_NUMS = new Set([1, 2, 7, 8, 12, 13, 18, 19, 23, 24, 29, 30, 34, 35, 40, 45, 46]);
  const BLUE_NUMS = new Set([3, 4, 9, 10, 14, 15, 20, 25, 26, 31, 36, 37, 41, 42, 47, 48]);
  const GREEN_NUMS = new Set([5, 6, 11, 16, 17, 21, 22, 27, 28, 32, 33, 38, 39, 43, 44, 49]);

  const TRAD_TO_SIMP = { '馬': '马', '雞': '鸡', '龍': '龙', '豬': '猪' };
  const SIMP_TO_TRAD = { '马': '馬', '鸡': '雞', '龙': '龍', '猪': '豬' };

  const ZODIAC_CYCLE = ['鼠', '牛', '虎', '兔', '龙', '蛇', '马', '羊', '猴', '鸡', '狗', '猪'];
  const LUNAR_NEW_YEAR_DATES = {
    2020: '2020-01-25', 2021: '2021-02-12', 2022: '2022-02-01',
    2023: '2023-01-22', 2024: '2024-02-10', 2025: '2025-01-29',
    2026: '2026-02-17', 2027: '2027-02-06', 2028: '2028-01-26',
    2029: '2029-02-13', 2030: '2030-02-03'
  };

  const SYNC_START_SEC = 16 * 3600 + 30 * 60; // 每日 16:30:00 (东八区)

  // ==================== 原生双端统一桥接 (iOS WKWebView + Android WebView) ====================
  const androidPending = new Map();
  let androidReqSeq = 1;

  window.__onAndroidReply = function (reqId, resultJson, errorMsg) {
    const entry = androidPending.get(reqId);
    if (!entry) return;
    androidPending.delete(reqId);
    if (errorMsg) {
      entry.reject(new Error(errorMsg));
      return;
    }
    try {
      entry.resolve(resultJson ? JSON.parse(resultJson) : {});
    } catch (e) {
      entry.reject(new Error('解析原生响应失败'));
    }
  };

  // ==================== 网页 PWA 免签桥接 (Safari / 浏览器直接运行) ====================
  const PWA_AUTH_KEY = 'jp_pwa_auth';
  const PWA_SESSION_AUTH_KEY = 'jp_pwa_session_auth';
  const PWA_RELAY_KEY = 'jp_pwa_api_base';
  const LOGIN_REMEMBER_KEY = 'jp_login_remember_v1';
  const LOGIN_SESSION_KEY = 'jp_login_session_active';
  const PWA_DEFAULT_API_BASE = 'https://jp-relay-2026.netlify.app';
  const PWA_DEFAULT_OTA_BASE = 'https://5988047.github.io/jp-app';
  const pwaState = {
    officialYearCache: {},
    authInfo: null,
    sessionCreds: null,
    expiresAt: 0,
    bootWebVersion: '',
    appVersion: '1.1.0',
    dropWarmPromise: null,
    dropWarmAt: 0
  };

  function readRememberPrefs() {
    try {
      const raw = localStorage.getItem(LOGIN_REMEMBER_KEY);
      if (!raw) return { remember: true, explicitFalse: false, username: '', password: '' };
      const obj = JSON.parse(raw);
      if (obj && obj.remember === false) {
        return { remember: false, explicitFalse: true, username: '', password: '' };
      }
      return {
        remember: true,
        explicitFalse: false,
        username: typeof (obj && obj.username) === 'string' ? obj.username : '',
        password: typeof (obj && obj.password) === 'string' ? obj.password : ''
      };
    } catch (_) {
      return { remember: true, explicitFalse: false, username: '', password: '' };
    }
  }

  function saveRememberPrefs(remember, username, password) {
    try {
      if (remember) {
        localStorage.setItem(LOGIN_REMEMBER_KEY, JSON.stringify({
          remember: true,
          username: String(username || '').trim(),
          password: String(password || '').trim()
        }));
      } else {
        localStorage.setItem(LOGIN_REMEMBER_KEY, JSON.stringify({ remember: false }));
      }
    } catch (_) {}
  }

  function markSessionActive(active) {
    try {
      if (active) sessionStorage.setItem(LOGIN_SESSION_KEY, '1');
      else sessionStorage.removeItem(LOGIN_SESSION_KEY);
    } catch (_) {}
  }

  function isSessionActive() {
    try { return sessionStorage.getItem(LOGIN_SESSION_KEY) === '1'; } catch (_) { return false; }
  }

  function hasNativeBridge() {
    if (window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.api) return true;
    if (window.AndroidBridge && typeof window.AndroidBridge.invoke === 'function') return true;
    return false;
  }

  function isBrowserPwa() {
    return !hasNativeBridge() && (location.protocol === 'http:' || location.protocol === 'https:');
  }

  function formatPwaEast8(epochSec) {
    if (!epochSec || epochSec <= 0) return '--';
    const d = new Date((Number(epochSec) + 8 * 3600) * 1000);
    return d.toISOString().replace('T', ' ').slice(0, 16);
  }

  function nowPwaEast8Str() {
    const d = new Date(Date.now() + 8 * 3600 * 1000);
    return d.toISOString().replace('T', ' ').slice(0, 19);
  }

  function normalizePwaRelayUrl(raw) {
    let s = String(raw || '').trim().replace(/\/+$/, '');
    if (!s) return '';
    try {
      const u = new URL(s);
      if (u.protocol !== 'http:' && u.protocol !== 'https:') return null;
      return s;
    } catch (_) {
      return null;
    }
  }

  function getPwaBaseUrl() {
    let saved = '';
    try { saved = localStorage.getItem(PWA_RELAY_KEY) || ''; } catch (_) {}
    return saved || PWA_DEFAULT_API_BASE;
  }

  function readPwaCreds() {
    if (pwaState.sessionCreds && pwaState.sessionCreds.username && pwaState.sessionCreds.password) {
      return pwaState.sessionCreds;
    }
    try {
      const sRaw = sessionStorage.getItem(PWA_SESSION_AUTH_KEY);
      if (sRaw) {
        const sObj = JSON.parse(sRaw);
        if (sObj && sObj.username && sObj.password) {
          pwaState.sessionCreds = sObj;
          return sObj;
        }
      }
    } catch (_) {}
    try {
      const raw = localStorage.getItem(PWA_AUTH_KEY);
      if (!raw) return null;
      const obj = JSON.parse(raw);
      if (obj && obj.username && obj.password) return obj;
    } catch (_) {}
    return null;
  }

  function savePwaCreds(username, password, remember) {
    const payload = { username: username, password: password };
    pwaState.sessionCreds = payload;
    const persist = remember !== false;
    try {
      if (persist) {
        localStorage.setItem(PWA_AUTH_KEY, JSON.stringify(payload));
        sessionStorage.removeItem(PWA_SESSION_AUTH_KEY);
      } else {
        localStorage.removeItem(PWA_AUTH_KEY);
        sessionStorage.setItem(PWA_SESSION_AUTH_KEY, JSON.stringify(payload));
      }
    } catch (_) {}
  }

  function clearPwaAuth() {
    pwaState.authInfo = null;
    pwaState.sessionCreds = null;
    pwaState.expiresAt = 0;
    try { localStorage.removeItem(PWA_AUTH_KEY); } catch (_) {}
    try { sessionStorage.removeItem(PWA_SESSION_AUTH_KEY); } catch (_) {}
  }

  async function pwaPostJson(path, body) {
    const resp = await fetch(getPwaBaseUrl() + path, {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify(body || {}),
      cache: 'no-store'
    });
    const data = await resp.json().catch(() => ({}));
    return { status: resp.status, ok: resp.ok, data: data };
  }

  async function verifyWithCloudAuth(username, password, saveOnSuccess, remember) {
    const user = String(username || '').trim();
    const pwd = String(password || '').trim();
    if (!user || !pwd) {
      return { authenticated: false, reason: '请输入用户名和密码' };
    }
    let resp;
    try {
      resp = await pwaPostJson('/api/auth/verify-expiry', { username: user, password: pwd });
    } catch (_) {
      throw new Error('无法连接验证服务器，请检查网络连接');
    }
    if (!resp.ok || !resp.data || resp.data.ok === false) {
      return {
        authenticated: false,
        reason: (resp.data && resp.data.msg) || '用户名或密码不正确'
      };
    }
    const data = resp.data;
    if (data.permanent) {
      const info = {
        authenticated: true,
        permanent: true,
        username: user,
        expiresAt: 0,
        expiresText: '永久有效',
        remainingDays: -1
      };
      pwaState.authInfo = info;
      pwaState.expiresAt = 0;
      if (saveOnSuccess) savePwaCreds(user, pwd, remember);
      return info;
    }

    const nowSec = Number(data.serverTime || Math.floor(Date.now() / 1000));
    const expSec = Number(data.effectiveExpiresAt || data.cloudExpiresAt || data.tokenExpiresAt || 0);
    if (nowSec >= expSec) {
      clearPwaAuth();
      return {
        authenticated: false,
        reason: '该密码已于 ' + formatPwaEast8(expSec) + ' 过期，请联系管理员续约或获取新密码'
      };
    }
    const remainDays = Math.ceil(Math.max(0, expSec - nowSec) / 86400);
    const info = {
      authenticated: true,
      permanent: false,
      username: user,
      expiresAt: expSec,
      expiresText: formatPwaEast8(expSec),
      remainingDays: remainDays
    };
    pwaState.authInfo = info;
    pwaState.expiresAt = expSec;
    if (saveOnSuccess) savePwaCreds(user, pwd, remember);
    return info;
  }

  async function requirePwaAuth() {
    const creds = readPwaCreds();
    if (!creds) throw new Error('AUTH_REQUIRED: 请先登录');
    if (pwaState.authInfo && pwaState.authInfo.permanent) {
      return pwaState.authInfo;
    }
    if (pwaState.authInfo && pwaState.expiresAt > 0) {
      const nowSec = Math.floor(Date.now() / 1000);
      if (nowSec >= pwaState.expiresAt) {
        clearPwaAuth();
        throw new Error('AUTH_EXPIRED: 密码已过期（' + formatPwaEast8(pwaState.expiresAt) + '），请联系管理员续期');
      }
      return pwaState.authInfo;
    }
    const res = await verifyWithCloudAuth(creds.username, creds.password, false);
    if (!res.authenticated) {
      clearPwaAuth();
      throw new Error('AUTH_EXPIRED: ' + (res.reason || '登录已过期'));
    }
    return res;
  }

  async function ensurePwaDropAccess() {
    const now = Date.now();
    if (now - pwaState.dropWarmAt < 95000) return;
    if (pwaState.dropWarmPromise) return pwaState.dropWarmPromise;
    pwaState.dropWarmPromise = fetch(getPwaBaseUrl() + '/api/v2/drop/access', {
      method: 'POST',
      cache: 'no-store'
    }).then(() => {
      pwaState.dropWarmAt = Date.now();
    }).catch(() => {}).finally(() => {
      pwaState.dropWarmPromise = null;
    });
    return pwaState.dropWarmPromise;
  }

  async function pwaFetchApiJson(pathWithQuery, isProtected) {
    await requirePwaAuth();
    if (isProtected) await ensurePwaDropAccess();
    const resp = await fetch(getPwaBaseUrl() + pathWithQuery, {
      method: 'GET',
      cache: 'no-store'
    });
    if (!resp.ok) {
      throw new Error('HTTP ' + resp.status + ' (' + pathWithQuery + ')');
    }
    return await resp.json();
  }

  async function fetchPwaOtaManifest() {
    const ts = Date.now();
    const candidates = ['./ota/manifest.json?t=' + ts, PWA_DEFAULT_OTA_BASE + '/ota/manifest.json?t=' + ts];
    const fallbackUrl = getPwaBaseUrl() + '/ota/manifest.json?t=' + ts;
    if (!candidates.includes(fallbackUrl)) candidates.push(fallbackUrl);
    let lastErr = null;
    for (const url of candidates) {
      try {
        const resp = await fetch(url, { cache: 'no-store' });
        if (!resp.ok) {
          lastErr = new Error('HTTP ' + resp.status);
          continue;
        }
        const mf = await resp.json();
        if (mf && (mf.webVersion || mf.appVersion)) {
          return mf;
        }
      } catch (err) {
        lastErr = err;
      }
    }
    throw lastErr || new Error('无法连接到云端更新服务器');
  }

  async function initPwaWebVersion() {
    if (pwaState.bootWebVersion) return pwaState.bootWebVersion;
    try {
      const resp = await fetch('./web_meta.json', { cache: 'default' });
      if (resp.ok) {
        const meta = await resp.json();
        if (meta && meta.appVersion) pwaState.appVersion = String(meta.appVersion);
        if (meta && meta.webVersion) {
          pwaState.bootWebVersion = String(meta.webVersion);
          return pwaState.bootWebVersion;
        }
      }
    } catch (_) {}
    try {
      const mf = await fetchPwaOtaManifest();
      if (mf && mf.appVersion) pwaState.appVersion = String(mf.appVersion);
      if (mf && mf.webVersion) pwaState.bootWebVersion = String(mf.webVersion);
    } catch (_) {}
    return pwaState.bootWebVersion || '1';
  }

  function initPwaSupport() {
    if (!isBrowserPwa()) return;
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker.register('./sw.js').catch(() => {});
    }
    const ua = navigator.userAgent || '';
    const isIOS = /iPad|iPhone|iPod/.test(ua) || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
    const isStandalone = window.navigator.standalone === true ||
      (window.matchMedia && window.matchMedia('(display-mode: standalone)').matches);
    const tipEl = $('ios-pwa-install-tip');
    if (tipEl) {
      tipEl.classList.toggle('hidden', !(isIOS && !isStandalone));
    }
  }

  async function webBridgeInvoke(action, params) {
    const p = params || {};
    switch (action) {
      case 'authLogin':
        return await verifyWithCloudAuth(p.username, p.password, true, p.remember !== false);

      case 'authStatus':
      case 'authRefresh': {
        const creds = readPwaCreds();
        if (!creds) return { authenticated: false, reason: '' };
        try {
          const st = await verifyWithCloudAuth(creds.username, creds.password, false);
          if (!st.authenticated) clearPwaAuth();
          return st;
        } catch (err) {
          return { authenticated: false, reason: err.message || '网络验证失败' };
        }
      }

      case 'authLogout':
        clearPwaAuth();
        return { ok: true };

      case 'adminListAccounts': {
        const creds = readPwaCreds();
        if (!creds) throw new Error('请先登录管理员账号');
        const r = await pwaPostJson('/api/admin/accounts', {
          adminUser: creds.username,
          adminPass: creds.password
        });
        if (!r.ok || !r.data || r.data.ok === false) {
          throw new Error((r.data && r.data.msg) || ('获取账号列表失败 (HTTP ' + r.status + ')'));
        }
        return r.data;
      }

      case 'adminRenewAccount': {
        const creds = readPwaCreds();
        if (!creds) throw new Error('请先登录管理员账号');
        const r = await pwaPostJson('/api/admin/renew', {
          adminUser: creds.username,
          adminPass: creds.password,
          username: String(p.username || '').trim(),
          days: Number(p.days || 30)
        });
        if (!r.ok || !r.data || r.data.ok === false) {
          throw new Error((r.data && r.data.msg) || ('续约失败 (HTTP ' + r.status + ')'));
        }
        return r.data;
      }

      case 'getServerConfig': {
        let saved = '';
        try { saved = localStorage.getItem(PWA_RELAY_KEY) || ''; } catch (_) {}
        return { apiBaseUrl: saved, isCustom: Boolean(saved) };
      }

      case 'setServerConfig': {
        const norm = normalizePwaRelayUrl(p.apiBaseUrl);
        if (norm === null) {
          throw new Error('请输入有效的 http:// 或 https:// 中转服务器地址');
        }
        try {
          if (!norm) localStorage.removeItem(PWA_RELAY_KEY);
          else localStorage.setItem(PWA_RELAY_KEY, norm);
        } catch (_) {}
        pwaState.officialYearCache = {};
        pwaState.dropWarmAt = 0;
        return { apiBaseUrl: norm, isCustom: Boolean(norm) };
      }

      case 'testServerConnection': {
        const norm = normalizePwaRelayUrl(p.apiBaseUrl);
        if (norm === null) {
          return { ok: false, latencyMs: 0, message: '地址格式无效，请以 http:// 或 https:// 开头' };
        }
        const targetBase = norm || PWA_DEFAULT_API_BASE;
        const probePath = norm ? '/health' : '/api/official-lottery/latest';
        const started = Date.now();
        try {
          let r = await fetch(targetBase + probePath, { method: 'GET', cache: 'no-store' });
          if (r.status === 404 && probePath === '/health') {
            r = await fetch(targetBase + '/api/official-lottery/latest', { method: 'GET', cache: 'no-store' });
          }
          const ms = Date.now() - started;
          return {
            ok: r.ok,
            latencyMs: ms,
            message: r.ok ? ('连接成功（延迟 ' + ms + ' ms）') : ('服务器返回 HTTP ' + r.status)
          };
        } catch (err) {
          return {
            ok: false,
            latencyMs: Date.now() - started,
            message: err.message || '连接失败'
          };
        }
      }

      case 'getAppUpdateInfo': {
        const wv = await initPwaWebVersion();
        return {
          ok: true,
          platform: 'pwa',
          appVersion: pwaState.appVersion,
          webVersion: wv,
          isOtaActive: false,
          isPwa: true
        };
      }

      case 'checkAppUpdate': {
        const curWeb = await initPwaWebVersion();
        const mf = await fetchPwaOtaManifest();
        const latestWeb = String((mf && mf.webVersion) || curWeb).trim();
        return {
          ok: true,
          platform: 'pwa',
          currentAppVersion: pwaState.appVersion,
          latestAppVersion: (mf && mf.appVersion) || pwaState.appVersion,
          nativeUpdateAvailable: false,
          nativeForceUpdate: false,
          downloadUrl: '',
          releaseNotes: (mf && mf.releaseNotes) || '',
          currentWebVersion: curWeb,
          effectiveWebVersion: latestWeb,
          latestWebVersion: latestWeb,
          webUpdated: Boolean(latestWeb && curWeb && latestWeb !== curWeb)
        };
      }

      case 'applyWebUpdate': {
        if ('caches' in window) {
          try {
            const keys = await caches.keys();
            await Promise.all(keys.map((k) => caches.delete(k)));
          } catch (_) {}
        }
        window.location.reload();
        return { ok: true };
      }

      case 'openExternalUrl': {
        const rawUrl = String(p.url || '').trim();
        if (!rawUrl.startsWith('http://') && !rawUrl.startsWith('https://')) {
          throw new Error('无效的外部链接');
        }
        window.open(rawUrl, '_blank', 'noopener');
        return { ok: true };
      }

      case 'fetchDropHome': {
        const plat = encodeURIComponent(p.platform || '166');
        const tab = encodeURIComponent(p.tab || 'all');
        const mon = encodeURIComponent(p.month || getEast8Now().dateStr.slice(0, 7));
        const j = await pwaFetchApiJson('/api/v2/drop/view/home?platform=' + plat + '&tab=' + tab + '&month=' + mon, true);
        if (j.code !== 200 || !j.data) throw new Error(j.msg || '获取降倍首页异常');
        return j.data;
      }

      case 'fetchDropHistory': {
        const plat = encodeURIComponent(p.platform || '166');
        const src = encodeURIComponent(p.source || 'all');
        const flt = encodeURIComponent(p.filter || 'all');
        const pg = Math.max(1, parseInt(p.page || 1, 10) || 1);
        const j = await pwaFetchApiJson('/api/v2/drop/view/history?platform=' + plat + '&source=' + src + '&filter=' + flt + '&page=' + pg, true);
        if (j.code !== 200 || !j.data) throw new Error(j.msg || '获取历史记录异常');
        return j.data;
      }

      case 'fetchDropCalendarDay': {
        const plat = encodeURIComponent(p.platform || '166');
        const dt = encodeURIComponent(p.date || '');
        const j = await pwaFetchApiJson('/api/v2/drop/view/calendar-day?platform=' + plat + '&date=' + dt, true);
        if (j.code !== 200 || !j.data) throw new Error(j.msg || '获取单日详情异常');
        return j.data;
      }

      case 'fetchOfficialLatest': {
        const j = await pwaFetchApiJson('/api/official-lottery/latest', false);
        if (j.code !== 200 || !j.data) throw new Error(j.message || '获取最新开奖异常');
        return j.data;
      }

      case 'fetchOfficialYear': {
        await requirePwaAuth();
        const y = parseInt(p.year || getEast8Now().dateStr.slice(0, 4), 10) || 2026;
        if (!p.forceRefresh && pwaState.officialYearCache[y]) {
          return pwaState.officialYearCache[y];
        }
        const j = await pwaFetchApiJson('/api/official-lottery/year/' + y, false);
        if (j.code !== 200) throw new Error(j.message || '获取年份开奖异常');
        const rows = Array.isArray(j.data) ? j.data : [];
        const res = { year: y, total: rows.length, list: rows };
        pwaState.officialYearCache[y] = res;
        return res;
      }

      case 'fetchLotteryStatistics': {
        const per = encodeURIComponent(p.period || '100');
        const j = await pwaFetchApiJson('/api/mobile/lottery-statistics?period=' + per, false);
        if (j.code !== 200 || !j.data) throw new Error(j.msg || '获取多维统计异常');
        return j.data;
      }

      case 'syncAll': {
        const creds = readPwaCreds();
        if (!creds) throw new Error('AUTH_REQUIRED: 请先登录');
        const authInfo = await verifyWithCloudAuth(creds.username, creds.password, false);
        if (!authInfo || !authInfo.authenticated) {
          clearPwaAuth();
          throw new Error('AUTH_EXPIRED: ' + ((authInfo && authInfo.reason) || '登录已过期'));
        }
        const errors = {};
        await ensurePwaDropAccess();
        const tasks = [
          { key: 'dropHome', run: () => webBridgeInvoke('fetchDropHome', { platform: p.platform, tab: p.tab, month: p.month }) },
          { key: 'dropHistory', run: () => webBridgeInvoke('fetchDropHistory', { platform: p.platform, source: p.historySource, filter: p.historyFilter, page: p.historyPage || 1 }) },
          { key: 'officialLatest', run: () => webBridgeInvoke('fetchOfficialLatest', {}) },
          { key: 'officialYear', run: () => webBridgeInvoke('fetchOfficialYear', { year: p.year, forceRefresh: p.forceRefreshYear !== false }) },
          { key: 'lotteryStats', run: () => webBridgeInvoke('fetchLotteryStatistics', { period: p.statsPeriod }) }
        ];
        const settled = await Promise.allSettled(tasks.map((t) => t.run()));
        const out = {
          authInfo: authInfo,
          syncedAt: nowPwaEast8Str(),
          errors: errors
        };
        for (let i = 0; i < tasks.length; i++) {
          const item = settled[i];
          if (item.status === 'fulfilled') {
            out[tasks[i].key] = item.value;
          } else {
            const msg = (item.reason && item.reason.message) || '同步失败';
            if (msg.includes('AUTH_EXPIRED') || msg.includes('AUTH_REQUIRED')) {
              throw item.reason;
            }
            errors[tasks[i].key] = msg;
          }
        }
        return out;
      }

      default:
        throw new Error('未知接口: ' + action);
    }
  }

  function callNative(action, params) {
    const payload = params || {};
    if (window.webkit && window.webkit.messageHandlers && window.webkit.messageHandlers.api) {
      return window.webkit.messageHandlers.api.postMessage({ action: action, params: payload });
    }
    if (window.AndroidBridge && typeof window.AndroidBridge.invoke === 'function') {
      return new Promise((resolve, reject) => {
        const reqId = String(androidReqSeq++);
        androidPending.set(reqId, { resolve: resolve, reject: reject });
        try {
          window.AndroidBridge.invoke(reqId, action, JSON.stringify(payload));
        } catch (err) {
          androidPending.delete(reqId);
          reject(err);
        }
      });
    }
    if (location.protocol === 'http:' || location.protocol === 'https:') {
      return webBridgeInvoke(action, payload);
    }
    return Promise.reject(new Error('未检测到手机原生桥接环境'));
  }

  // ==================== 工具函数 ====================
  const $ = (id) => document.getElementById(id);

  function escapeHtml(str) {
    return String(str == null ? '' : str)
      .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }

  function normalizeZodiac(z) {
    return String(z || '').split('').map(ch => TRAD_TO_SIMP[ch] || ch).join('');
  }

  function expandSearchText(q) {
    const s = q.trim().toLowerCase();
    if (!s) return [];
    const alt1 = s.split('').map(c => TRAD_TO_SIMP[c] || c).join('');
    const alt2 = s.split('').map(c => SIMP_TO_TRAD[c] || c).join('');
    return Array.from(new Set([s, alt1, alt2]));
  }

  function pad2(val) {
    const n = parseInt(val, 10);
    if (Number.isNaN(n)) return String(val || '');
    return n < 10 ? '0' + n : String(n);
  }

  function getEast8Now(nowMs) {
    const d = new Date((nowMs == null ? Date.now() : nowMs) + 8 * 3600 * 1000);
    return {
      dateStr: d.toISOString().slice(0, 10),
      secOfDay: d.getUTCHours() * 3600 + d.getUTCMinutes() * 60 + d.getUTCSeconds()
    };
  }

  function getLunarYear(dateStr) {
    const d = (dateStr && /^\d{4}-\d{2}-\d{2}$/.test(dateStr)) ? dateStr : getEast8Now().dateStr;
    const year = parseInt(d.slice(0, 4), 10);
    const lny = LUNAR_NEW_YEAR_DATES[year];
    return (lny && d < lny) ? (year - 1) : year;
  }

  function getZodiacForNumber(num, dateStr) {
    const n = parseInt(num, 10);
    if (Number.isNaN(n) || n < 1 || n > 49) return '';
    const lunarYear = getLunarYear(dateStr);
    const yearIdx = ((lunarYear - 4) % 12 + 12) % 12;
    return ZODIAC_CYCLE[((yearIdx - ((n - 1) % 12)) % 12 + 12) % 12];
  }

  function getWaveClass(numOrWave, explicitWave) {
    const w = String(explicitWave || '').toLowerCase();
    if (w.includes('red') || w.includes('红')) return 'red';
    if (w.includes('blue') || w.includes('蓝')) return 'blue';
    if (w.includes('green') || w.includes('绿')) return 'green';
    const n = parseInt(numOrWave, 10);
    if (RED_NUMS.has(n)) return 'red';
    if (BLUE_NUMS.has(n)) return 'blue';
    if (GREEN_NUMS.has(n)) return 'green';
    return 'gray';
  }

  function getWaveLabel(wave) {
    const cls = getWaveClass('', wave);
    if (cls === 'red') return '红波';
    if (cls === 'blue') return '蓝波';
    if (cls === 'green') return '绿波';
    return '--';
  }

  function renderBall(num, options) {
    const opts = options || {};
    const cls = getWaveClass(num, opts.wave);
    const sizeCls = opts.size ? ' ' + opts.size : '';
    const ringCls = opts.special ? ' special-ring' : '';
    const label = pad2(num);
    const zodiacText = opts.zodiac || getZodiacForNumber(num, opts.date);
    if (zodiacText) {
      return (
        '<span class="ball-wrap">' +
          '<span class="ball ' + cls + sizeCls + ringCls + '">' + escapeHtml(label) + '</span>' +
          '<span class="ball-zodiac">' + escapeHtml(normalizeZodiac(zodiacText)) + '</span>' +
        '</span>'
      );
    }
    return '<span class="ball ' + cls + sizeCls + ringCls + '">' + escapeHtml(label) + '</span>';
  }

  function statusMeta(status) {
    switch (status) {
      case 'hit': return { text: '命中特码', cls: 'hit' };
      case 'zodiac': return { text: '中肖', cls: 'zodiac' };
      case 'miss': return { text: '未中', cls: 'miss' };
      case 'pending': return { text: '待开奖', cls: 'pending' };
      case 'opened':
      case 'result': return { text: '已开奖', cls: 'hit' };
      default: return { text: status || '无记录', cls: 'miss' };
    }
  }

  function isDrawFinishedRecord(today, todayDate) {
    if (!today) return false;
    if (today.date && today.date > todayDate) return true;
    if (today.date === todayDate) {
      return today.lotteryStatus === 'result' || today.lotteryStatus === 'opened' || Boolean(today.special);
    }
    return false;
  }

  function formatDuration(sec) {
    if (sec == null || sec < 0) return '--:--:--';
    const h = Math.floor(sec / 3600);
    const m = Math.floor((sec % 3600) / 60);
    const s = sec % 60;
    return pad2(h) + ':' + pad2(m) + ':' + pad2(s);
  }

  function shiftMonth(ym, delta) {
    const parts = (ym || getEast8Now().dateStr.slice(0, 7)).split('-').map(Number);
    const dt = new Date(Date.UTC(parts[0], parts[1] - 1 + delta, 1));
    return dt.getUTCFullYear() + '-' + pad2(dt.getUTCMonth() + 1);
  }

  // ==================== 全局状态 ====================
  const state = {
    authenticated: false,
    authInfo: null,
    activeView: 'drop-monitor',
    platforms: [
      { platform: '166', label: '166', enabled: true },
      { platform: 'tianzi', label: '天子', enabled: true }
    ],
    monitorPlatform: '166',
    monitorTab: 'all',
    monitorMonth: getEast8Now().dateStr.slice(0, 7),
    dropHome: null,
    histPlatform: '166',
    histSource: 'all',
    histFilter: 'all',
    histLocalStatus: 'all',
    histSearch: '',
    histPage: 1,
    histMaxPage: 1,
    histTotal: 0,
    histHasMore: false,
    histList: [],
    officialLatest: null,
    officialYear: 2026,
    officialYearsData: {},
    officialSearch: '',
    officialPage: 1,
    officialPageSize: 30,
    lsPeriod: '100',
    lsPos: 'special',
    lsDim: 'numbers',
    lsSort: 'count_desc',
    lotteryStats: null,
    isSyncing: false,
    autoIntervalSec: 60,
    nextSyncRemainSec: 60,
    autoWindowStartedDate: null,
    drawCountdownSec: null,
    lastSyncedAt: '尚未同步',
    errors: {},
    adminAccounts: [],
    adminAccFilter: 'all',
    updateInfo: null,
    nativeForceUpdate: false,
    pendingDownloadUrl: ''
  };

  // ==================== 鉴权界面与会话保护 ====================
  function applyRememberedLoginFields() {
    const rem = readRememberPrefs();
    const userEl = $('login-username');
    const pwdEl = $('login-password');
    const chkEl = $('login-remember');
    if (chkEl) chkEl.checked = !!rem.remember;
    if (rem.remember) {
      if (userEl && rem.username) userEl.value = rem.username;
      if (pwdEl && rem.password) pwdEl.value = rem.password;
    } else {
      if (userEl) userEl.value = '';
      if (pwdEl) pwdEl.value = '';
    }
    if (pwdEl) pwdEl.type = 'password';
    if ($('btn-toggle-pwd')) $('btn-toggle-pwd').textContent = '显示';
  }

  function showLoginScreen(errMsg) {
    state.authenticated = false;
    state.authInfo = null;
    $('app-shell').classList.add('hidden');
    $('sync-drawer').classList.add('hidden');
    $('calendar-modal').classList.add('hidden');
    $('login-screen').classList.remove('hidden');
    applyRememberedLoginFields();
    const errEl = $('login-error');
    if (errMsg) {
      errEl.textContent = errMsg;
      errEl.classList.remove('hidden');
    } else {
      errEl.classList.add('hidden');
    }
  }

  function showMainApp(authInfo) {
    state.authenticated = true;
    state.authInfo = authInfo;
    $('login-screen').classList.add('hidden');
    $('app-shell').classList.remove('hidden');
    updateAuthInfoUI();
  }

  function updateAuthInfoUI() {
    const info = state.authInfo || {};
    const isAdmin = !!info.permanent;
    $('auth-username-val').textContent = info.username || '--';
    $('auth-expires-val').textContent = isAdmin ? '永久有效' : (info.expiresText || '--');
    const days = typeof info.remainingDays === 'number' ? info.remainingDays : '--';
    $('auth-remain-val').textContent = isAdmin
      ? '永久有效（管理员）'
      : (typeof days === 'number' ? ('剩余 ' + days + ' 天') : '--');
    $('header-user-badge').textContent = info.username ? info.username.slice(0, 6) : '设置';
    if ($('admin-renew-box')) $('admin-renew-box').classList.toggle('hidden', !isAdmin);
    if ($('user-refresh-row')) $('user-refresh-row').classList.toggle('hidden', isAdmin);
  }

  function buildAdminAccBadge(acc) {
    if (acc.expired) return { cls: 'miss', text: '已过期' };
    if (Number(acc.remainingDays) <= 7) return { cls: 'zodiac', text: '剩' + acc.remainingDays + '天' };
    return { cls: 'hit', text: '剩' + acc.remainingDays + '天' };
  }

  function renderAdminAccountsList() {
    const listEl = $('admin-accounts-list');
    const summaryEl = $('admin-accounts-summary');
    if (!listEl) return;

    const all = Array.isArray(state.adminAccounts) ? state.adminAccounts : [];
    const total = all.length;
    const activeCount = all.filter(a => !a.expired).length;
    const expiringCount = all.filter(a => !a.expired && Number(a.remainingDays) <= 7).length;
    const expiredCount = all.filter(a => a.expired).length;

    if (summaryEl) {
      if (total > 0) {
        summaryEl.innerHTML =
          '<span>共 <b>' + total + '</b> 个账号</span>' +
          '<span>有效 ' + activeCount + ' · 7天内 ' + expiringCount + ' · 过期 ' + expiredCount + '</span>';
        summaryEl.classList.remove('hidden');
      } else {
        summaryEl.classList.add('hidden');
      }
    }

    const filterEl = $('admin-acc-filter');
    if (filterEl) {
      filterEl.querySelectorAll('.seg-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.filter === state.adminAccFilter);
      });
    }

    if (total === 0) {
      listEl.innerHTML = '<div class="card-sub">暂无云端记录，输入上方用户名可直接预先续约</div>';
      return;
    }

    const filtered = all.filter(acc => {
      if (state.adminAccFilter === 'active') return !acc.expired;
      if (state.adminAccFilter === 'expiring') return !acc.expired && Number(acc.remainingDays) <= 7;
      if (state.adminAccFilter === 'expired') return !!acc.expired;
      return true;
    });

    if (filtered.length === 0) {
      listEl.innerHTML = '<div class="card-sub">当前筛选条件下暂无账号</div>';
      return;
    }

    listEl.innerHTML = filtered.map(acc => {
      const badge = buildAdminAccBadge(acc);
      return (
        '<div class="admin-acc-row">' +
          '<div class="admin-acc-meta">' +
            '<span class="admin-acc-name">' + escapeHtml(acc.username) + '</span>' +
            '<span class="admin-acc-exp mono">到期 ' + escapeHtml(acc.expiresText) + ' · 续' + (acc.renewCount || 0) + '次</span>' +
          '</div>' +
          '<div style="display:flex;align-items:center;gap:6px;flex-shrink:0">' +
            '<span class="badge ' + badge.cls + '">' + badge.text + '</span>' +
            '<button type="button" class="btn-secondary xs btn-quick-renew" data-user="' + escapeHtml(acc.username) + '">+30天</button>' +
          '</div>' +
        '</div>'
      );
    }).join('');
    listEl.querySelectorAll('.btn-quick-renew').forEach(btn => {
      btn.addEventListener('click', () => doAdminRenew(btn.dataset.user, 30));
    });
  }

  function renderAdminQueryResult(keyword) {
    const resEl = $('admin-query-result');
    if (!resEl) return;
    const target = String(keyword || '').trim();
    if (!target) {
      resEl.classList.add('hidden');
      resEl.innerHTML = '';
      return;
    }

    const accounts = Array.isArray(state.adminAccounts) ? state.adminAccounts : [];
    const lower = target.toLowerCase();
    const exact = accounts.find(a => a.username === target) ||
      accounts.find(a => String(a.username || '').toLowerCase() === lower);

    if (exact) {
      const badge = buildAdminAccBadge(exact);
      const statusText = exact.expired
        ? '已过期'
        : ('有效 · 剩余 ' + exact.remainingDays + ' 天');
      const updText = exact.updatedText ? (' · 更新于 ' + escapeHtml(exact.updatedText)) : '';
      resEl.innerHTML =
        '<div class="admin-query-card">' +
          '<div class="admin-query-card-head">' +
            '<span class="admin-acc-name">' + escapeHtml(exact.username) + '</span>' +
            '<span class="badge ' + badge.cls + '">' + statusText + '</span>' +
          '</div>' +
          '<div class="admin-query-detail mono">' +
            '到期时间：' + escapeHtml(exact.expiresText) + '<br>' +
            '已续约 ' + (exact.renewCount || 0) + ' 次' + updText +
          '</div>' +
          '<div class="admin-query-actions">' +
            '<button type="button" class="btn-secondary xs btn-query-renew" data-user="' + escapeHtml(exact.username) + '">+30天续约</button>' +
            '<button type="button" class="btn-ghost xs btn-fill-renew" data-user="' + escapeHtml(exact.username) + '">填入续约框</button>' +
          '</div>' +
        '</div>';
    } else if (lower === 'admin') {
      resEl.innerHTML =
        '<div class="admin-query-card">' +
          '<div class="admin-query-card-head">' +
            '<span class="admin-acc-name">admin</span>' +
            '<span class="badge hit">永久有效</span>' +
          '</div>' +
          '<div class="admin-query-detail">内置管理员账号永久有效，无到期限制。</div>' +
        '</div>';
    } else {
      const fuzzy = accounts.filter(a => String(a.username || '').toLowerCase().includes(lower));
      if (fuzzy.length > 0) {
        const rowsHtml = fuzzy.slice(0, 6).map(acc => {
          const badge = buildAdminAccBadge(acc);
          return (
            '<div class="admin-acc-row">' +
              '<div class="admin-acc-meta">' +
                '<span class="admin-acc-name">' + escapeHtml(acc.username) + '</span>' +
                '<span class="admin-acc-exp mono">到期 ' + escapeHtml(acc.expiresText) + ' · 续' + (acc.renewCount || 0) + '次</span>' +
              '</div>' +
              '<div style="display:flex;align-items:center;gap:6px;flex-shrink:0">' +
                '<span class="badge ' + badge.cls + '">' + badge.text + '</span>' +
                '<button type="button" class="btn-secondary xs btn-query-renew" data-user="' + escapeHtml(acc.username) + '">+30天</button>' +
              '</div>' +
            '</div>'
          );
        }).join('');
        resEl.innerHTML =
          '<div class="admin-query-card">' +
            '<div class="admin-query-card-head">' +
              '<span class="card-sub" style="margin:0;color:var(--ink);font-weight:600">未精确匹配“' + escapeHtml(target) + '”，找到 ' + fuzzy.length + ' 个相近账号</span>' +
            '</div>' +
            rowsHtml +
          '</div>';
      } else {
        resEl.innerHTML =
          '<div class="admin-query-card">' +
            '<div class="admin-query-card-head">' +
              '<span class="admin-acc-name" style="color:#b91c1c">未找到账号：' + escapeHtml(target) + '</span>' +
              '<span class="badge miss">无记录</span>' +
            '</div>' +
            '<div class="admin-query-detail">该账号尚未在云端登记（可能刚发码且未首次登录）。可直接填入下方为其预先开通/续约。</div>' +
            '<div class="admin-query-actions">' +
              '<button type="button" class="btn-ghost xs btn-fill-renew" data-user="' + escapeHtml(target) + '">填入下方续约</button>' +
            '</div>' +
          '</div>';
      }
    }

    resEl.classList.remove('hidden');
    resEl.querySelectorAll('.btn-query-renew').forEach(btn => {
      btn.addEventListener('click', () => doAdminRenew(btn.dataset.user, 30));
    });
    resEl.querySelectorAll('.btn-fill-renew').forEach(btn => {
      btn.addEventListener('click', () => {
        if ($('renew-username-input')) {
          $('renew-username-input').value = btn.dataset.user;
          $('renew-username-input').focus();
        }
      });
    });
  }

  async function queryAdminAccount(keyword) {
    const resEl = $('admin-query-result');
    const target = String(keyword !== undefined ? keyword : ($('admin-query-input') ? $('admin-query-input').value : '')).trim();
    if (!resEl) return;
    if (!target) {
      resEl.innerHTML = '<div class="relay-msg" style="color:#b91c1c">请输入要查询的用户名</div>';
      resEl.classList.remove('hidden');
      return;
    }
    resEl.innerHTML = '<div class="relay-msg" style="color:#64748b">正在云端查询 ' + escapeHtml(target) + ' ...</div>';
    resEl.classList.remove('hidden');
    try {
      await loadAdminAccounts(true);
      renderAdminQueryResult(target);
    } catch (err) {
      resEl.innerHTML = '<div class="relay-msg" style="color:#b91c1c">' + escapeHtml(err.message || '查询失败') + '</div>';
      resEl.classList.remove('hidden');
    }
  }

  async function loadAdminAccounts(rethrow) {
    const listEl = $('admin-accounts-list');
    if (listEl) listEl.innerHTML = '<div class="card-sub">正在加载云端账号列表...</div>';
    try {
      const res = await callNative('adminListAccounts', {});
      state.adminAccounts = Array.isArray(res.accounts) ? res.accounts : [];
      renderAdminAccountsList();
      const qEl = $('admin-query-result');
      const qInput = $('admin-query-input');
      if (qEl && !qEl.classList.contains('hidden') && qInput && qInput.value.trim()) {
        renderAdminQueryResult(qInput.value.trim());
      }
      return state.adminAccounts;
    } catch (err) {
      if ($('admin-accounts-summary')) $('admin-accounts-summary').classList.add('hidden');
      if (listEl) {
        listEl.innerHTML = '<div class="relay-msg" style="color:#b91c1c">' + escapeHtml(err.message || '加载失败') + '</div>';
      }
      if (rethrow) throw err;
      return [];
    }
  }

  async function doAdminRenew(username, days) {
    const msgEl = $('admin-renew-msg');
    const target = String(username || '').trim();
    if (!target) {
      msgEl.textContent = '请输入要续约的用户名';
      msgEl.style.color = '#b91c1c';
      msgEl.classList.remove('hidden');
      return;
    }
    msgEl.textContent = '正在为 ' + target + ' 办理云端续约...';
    msgEl.style.color = '#64748b';
    msgEl.classList.remove('hidden');
    try {
      const res = await callNative('adminRenewAccount', { username: target, days: Number(days || 30) });
      msgEl.style.color = '#15803d';
      msgEl.textContent = '✅ ' + res.username + ' 已续约至 ' + res.expiresText + '（剩余 ' + res.remainingDays + ' 天）';
      if ($('renew-username-input') && $('renew-username-input').value.trim() === target) {
        $('renew-username-input').value = '';
      }
      await loadAdminAccounts();
      const qEl = $('admin-query-result');
      const qInput = $('admin-query-input');
      if (qEl && !qEl.classList.contains('hidden') && qInput && qInput.value.trim()) {
        renderAdminQueryResult(qInput.value.trim());
      }
    } catch (err) {
      msgEl.style.color = '#b91c1c';
      msgEl.textContent = err.message || '续约失败';
    }
  }

  function handlePotentialAuthError(err) {
    const msg = (err && err.message) ? err.message : String(err || '');
    if (msg.includes('AUTH_EXPIRED') || msg.includes('AUTH_REQUIRED') || msg.includes('已过期')) {
      showLoginScreen(msg.replace(/^AUTH_(EXPIRED|REQUIRED):?\s*/, '') || '登录已过期，请向管理员获取新密码');
      return true;
    }
    return false;
  }

  async function loadAppVersionInfo() {
    const valEl = $('app-version-val');
    if (!valEl) return;
    try {
      const info = await callNative('getAppUpdateInfo', {});
      state.updateInfo = info;
      const webVer = (info && info.webVersion) || '--';
      if (info && info.isPwa) {
        valEl.textContent = '网页免签版 · 界面 ' + webVer;
      } else {
        const appVer = (info && info.appVersion) || '1.0.0';
        const otaTag = info && info.isOtaActive ? ' (云端热更)' : '';
        valEl.textContent = 'v' + appVer + ' · 界面 ' + webVer + otaTag;
      }
    } catch (err) {
      const msg = (err && err.message) || '';
      valEl.textContent = msg.includes('未知接口') ? '旧版内核（请重装）' : '--';
    }
  }

  function showNativeUpdateModal(res) {
    const modal = $('native-update-modal');
    if (!modal) return;
    state.nativeForceUpdate = !!(res && res.nativeForceUpdate);
    state.pendingDownloadUrl = String((res && res.downloadUrl) || '').trim();

    if ($('native-update-title')) {
      $('native-update-title').textContent = '发现新版本 v' + ((res && res.latestAppVersion) || '');
    }
    let notes = String((res && res.releaseNotes) || '检测到新版本客户端，建议升级以获得完整功能与体验优化。').trim();
    if (!state.pendingDownloadUrl) {
      notes += '\n\n暂未配置直链下载地址，请联系管理员获取最新安装包覆盖安装。';
    }
    if ($('native-update-notes')) {
      $('native-update-notes').textContent = notes;
    }
    if ($('btn-native-update-open')) {
      $('btn-native-update-open').classList.toggle('hidden', !state.pendingDownloadUrl);
    }
    if ($('btn-native-update-later')) {
      $('btn-native-update-later').classList.toggle('hidden', state.nativeForceUpdate);
    }
    modal.classList.remove('hidden');
  }

  async function checkAppUpdates(manual) {
    const msgEl = $('update-check-msg');
    const btnEl = $('btn-check-update');
    if (manual && msgEl) {
      msgEl.textContent = '正在检查云端最新版本...';
      msgEl.style.color = '#64748b';
      msgEl.classList.remove('hidden');
    }
    if (manual && btnEl) btnEl.disabled = true;
    try {
      const res = await callNative('checkAppUpdate', { manual: !!manual });
      await loadAppVersionInfo();

      if (res && res.nativeUpdateAvailable) {
        showNativeUpdateModal(res);
      }

      if (res && res.webUpdated) {
        if ($('ota-banner-text')) {
          $('ota-banner-text').textContent =
            '发现界面更新（' + (res.latestWebVersion || '最新版') + '），点击立即刷新生效';
        }
        if ($('ota-update-banner')) {
          $('ota-update-banner').classList.remove('hidden');
        }
        if (manual && msgEl) {
          msgEl.style.color = '#15803d';
          msgEl.textContent = '✅ 新界面（' + (res.latestWebVersion || '') + '）已就绪，请点击顶部“立即刷新生效”';
          msgEl.classList.remove('hidden');
        }
      } else if (res && res.nativeUpdateAvailable) {
        if (manual && msgEl) {
          msgEl.style.color = '#b45309';
          msgEl.textContent = '发现客户端新版本 v' + (res.latestAppVersion || '') + '，请按弹窗提示升级';
          msgEl.classList.remove('hidden');
        }
      } else if (manual && msgEl) {
        msgEl.style.color = '#15803d';
        msgEl.textContent = '✅ 当前已是最新版本';
        msgEl.classList.remove('hidden');
      }
    } catch (err) {
      const errMsg = (err && err.message) || '检查更新失败';
      if (manual && msgEl) {
        msgEl.style.color = '#b91c1c';
        msgEl.textContent = errMsg.includes('未知接口')
          ? '当前安装包内核不支持在线更新，请覆盖安装最新版'
          : errMsg;
        msgEl.classList.remove('hidden');
      }
    } finally {
      if (manual && btnEl) btnEl.disabled = false;
    }
  }

  async function checkInitialAuth() {
    const rem = readRememberPrefs();
    if (rem.explicitFalse && !isSessionActive()) {
      try { await callNative('authLogout', {}); } catch (_) {}
      showLoginScreen('');
      return;
    }
    if (isBrowserPwa() && rem.remember && !rem.username) {
      const existing = readPwaCreds();
      if (existing && existing.username && existing.password) {
        saveRememberPrefs(true, existing.username, existing.password);
      }
    }
    try {
      const status = await callNative('authStatus', {});
      if (status && status.authenticated) {
        markSessionActive(true);
        showMainApp(status);
        syncAll(true);
      } else {
        showLoginScreen(status && status.reason ? status.reason : '');
      }
    } catch (err) {
      showLoginScreen(err.message || '初始化验证失败');
    }
  }

  // ==================== 平台切换 & 状态栏 ====================
  function renderPlatformSelectors() {
    const list = state.platforms || [];
    const build = (active) => list.map(p => {
      const dis = p.enabled === false;
      return '<button class="seg-btn' + (p.platform === active ? ' active' : '') + (dis ? ' disabled' : '') +
        '" data-platform="' + escapeHtml(p.platform) + '">' + escapeHtml(p.label || p.platform) + (dis ? '(停)' : '') + '</button>';
    }).join('');

    const mWrap = $('monitor-platform-tabs');
    mWrap.innerHTML = build(state.monitorPlatform);
    mWrap.querySelectorAll('.seg-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        if (btn.classList.contains('disabled')) return;
        state.monitorPlatform = btn.dataset.platform;
        renderPlatformSelectors();
        loadMonitorOnly();
      });
    });

    const hWrap = $('hist-platform-tabs');
    hWrap.innerHTML = build(state.histPlatform);
    hWrap.querySelectorAll('.seg-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        if (btn.classList.contains('disabled')) return;
        state.histPlatform = btn.dataset.platform;
        state.histPage = 1;
        renderPlatformSelectors();
        loadHistoryPage(1, false);
      });
    });
  }

  function evaluateSyncSchedule(ctx) {
    if (ctx.autoIntervalSec <= 0) return { phase: 'paused', displayText: '已暂停' };
    const nowInfo = getEast8Now(ctx.nowMs);
    if (nowInfo.secOfDay < SYNC_START_SEC) {
      return { phase: 'before_start', displayText: '16:30 开始 (' + formatDuration(SYNC_START_SEC - nowInfo.secOfDay) + ')' };
    }
    if (isDrawFinishedRecord(ctx.today, nowInfo.dateStr)) {
      return { phase: 'finished', displayText: '今日已开奖 · 明日 16:30' };
    }
    if (ctx.isSyncing || ctx.nextSyncRemainSec <= 0) return { phase: 'syncing', displayText: '同步中...' };
    return { phase: 'active', displayText: ctx.nextSyncRemainSec + 's' };
  }

  function updateNextSyncDisplay() {
    const el = $('next-sync-countdown');
    if (!el) return;
    el.textContent = evaluateSyncSchedule({
      nowMs: Date.now(),
      autoIntervalSec: state.autoIntervalSec,
      isSyncing: state.isSyncing,
      nextSyncRemainSec: state.nextSyncRemainSec,
      today: state.dropHome && state.dropHome.today
    }).displayText;
  }

  function updateSyncStatusUI() {
    const errKeys = Object.keys(state.errors || {});
    const dot = $('drawer-dot');
    const quickBtn = $('btn-quick-sync');
    if (state.isSyncing) {
      dot.className = 'status-dot syncing';
      quickBtn.classList.add('spinning');
      $('btn-sync-now').disabled = true;
      $('sync-btn-spinner').classList.remove('hidden');
      $('sync-btn-text').textContent = '同步中...';
    } else {
      quickBtn.classList.remove('spinning');
      $('btn-sync-now').disabled = false;
      $('sync-btn-spinner').classList.add('hidden');
      $('sync-btn-text').textContent = '立即全量同步';
      dot.className = 'status-dot ' + (errKeys.length === 0 ? 'ok' : (errKeys.length < 4 ? 'warn' : 'error'));
    }
    $('last-sync-time').textContent = state.lastSyncedAt || '--';
    updateNextSyncDisplay();

    const errBox = $('sync-error-box');
    if (errKeys.length > 0) {
      errBox.classList.remove('hidden');
      errBox.innerHTML = errKeys.map(k => '<div>• ' + escapeHtml(k) + ': ' + escapeHtml(state.errors[k]) + '</div>').join('');
    } else {
      errBox.classList.add('hidden');
      errBox.innerHTML = '';
    }
  }

  function renderTopCountdown() {
    const today = state.dropHome && state.dropHome.today;
    $('top-period-text').textContent = today && today.period ? ('第 ' + today.period + ' 期') : '降赔号码';
    const cdEl = $('top-draw-countdown');
    const isOpened = Boolean(today && (today.lotteryStatus === 'result' || today.lotteryStatus === 'opened' || Boolean(today.special)));
    if (isOpened) cdEl.textContent = '已开奖';
    else if (state.drawCountdownSec != null && state.drawCountdownSec > 0) cdEl.textContent = formatDuration(state.drawCountdownSec);
    else if (today && today.lotteryStatus === 'opening') cdEl.textContent = '开奖中...';
    else cdEl.textContent = '--:--:--';
  }

  // ==================== 视图 1：降倍监控与日历 ====================
  function renderMonitorView() {
    const home = state.dropHome;
    if (!home) return;
    if (Array.isArray(home.platforms) && home.platforms.length) {
      state.platforms = home.platforms;
      renderPlatformSelectors();
    }

    const today = home.today || {};
    $('today-meta').textContent =
      '平台 ' + (state.monitorPlatform === 'tianzi' ? '天子' : state.monitorPlatform) +
      ' · 期号 ' + (today.period || '--') + (today.date ? ' · ' + today.date : '');

    const stMeta = statusMeta(today.lotteryStatus);
    const isOpened = today.lotteryStatus === 'result' || today.lotteryStatus === 'opened' || Boolean(today.special);
    const badgeEl = $('today-status-badge');
    badgeEl.textContent = isOpened ? '已开奖' : (today.lotteryStatus === 'opening' ? '开奖中' : '待开奖');
    badgeEl.className = 'badge ' + (isOpened ? 'hit' : stMeta.cls);

    let html = '';
    if (today.special) {
      html += '<div class="today-result-box"><strong>本期开奖特码：</strong>' +
        renderBall(today.special, { special: true, zodiac: today.zodiac, date: today.date }) + '</div>';
    }

    const renderDropList = (title, tagCls, items) => {
      if (!Array.isArray(items) || items.length === 0) {
        return '<div class="drop-block"><div class="drop-block-head"><span class="badge ' + tagCls + '">' + title + '</span><span class="card-sub">暂无数据</span></div></div>';
      }
      return items.map((item, idx) => {
        const sm = statusMeta(item.status);
        const groups = Array.isArray(item.groups) ? item.groups : [];
        let groupsHtml = '';
        if (groups.length > 0) {
          groupsHtml = groups.map(g => {
            const balls = (g.numbers || []).map(n => renderBall(n, { size: 'sm', date: today.date })).join('');
            return '<div class="drop-group-row"><div class="ball-group">' + balls + '</div><span class="mult-tag">' + escapeHtml(g.multiplier || '--') + ' 倍</span></div>';
          }).join('');
        } else if (Array.isArray(item.numbers) && item.numbers.length > 0) {
          const balls = item.numbers.map(n => renderBall(n, { size: 'sm', date: today.date })).join('');
          groupsHtml = '<div class="drop-group-row"><div class="ball-group">' + balls + '</div><span class="mult-tag">' + escapeHtml(item.multiplier_range || '--') + '</span></div>';
        }
        return '<div class="drop-block"><div class="drop-block-head"><span class="badge ' + tagCls + '">' +
          title + (items.length > 1 ? ' #' + (idx + 1) : '') + '</span><span class="badge ' + sm.cls + '">' + sm.text + '</span></div>' + groupsHtml + '</div>';
      }).join('');
    };

    if (state.monitorTab === 'all' || state.monitorTab === 'initial') html += renderDropList('初始降倍', 'source-initial', today.initial);
    if (state.monitorTab === 'all' || state.monitorTab === 'new') html += renderDropList('盘中新增', 'source-new', today.new);
    $('today-body').innerHTML = html;

    const stats = home.statistics || {};
    const ind = stats.indicators || {};
    const desc = stats.descriptions || {};
    $('stats-meta').textContent = '更新：' + (home.generatedAt ? home.generatedAt.replace('T', ' ').slice(5, 19) : '--');
    $('kpi-grid').innerHTML =
      '<div class="kpi-box"><div class="kpi-label">距上次命中</div><div class="kpi-num">' + escapeHtml(ind.distanceLastHit ?? '--') + ' <small style="font-size:11px">期</small></div><div class="kpi-desc">上次 ' + escapeHtml(desc.lastHitPeriod || '--') + '</div></div>' +
      '<div class="kpi-box"><div class="kpi-label">最长连漏</div><div class="kpi-num">' + escapeHtml(ind.longestMiss ?? '--') + ' <small style="font-size:11px">期</small></div><div class="kpi-desc">' + escapeHtml(desc.longestMissEndPeriod || '--') + '~' + escapeHtml(desc.longestMissStartPeriod || '--') + '</div></div>' +
      '<div class="kpi-box"><div class="kpi-label">近 30 期命中</div><div class="kpi-num" style="color:var(--green)">' + escapeHtml(ind.last30 ?? '--') + ' <small style="font-size:11px">次</small></div><div class="kpi-desc">按当前口径</div></div>' +
      '<div class="kpi-box"><div class="kpi-label">近 100 期命中</div><div class="kpi-num" style="color:var(--blue)">' + escapeHtml(ind.last100 ?? '--') + ' <small style="font-size:11px">次</small></div><div class="kpi-desc">长期参考</div></div>';

    const week = home.week || {};
    const wSum = week.summary || {};
    $('week-rate-badge').textContent = '本周 ' + (wSum.hit ?? 0) + '/' + (wSum.total ?? 7) + ' (' + (wSum.rate || '0%') + ')';
    $('week-days-bar').innerHTML = (week.days || []).map(d => {
      const m = statusMeta(d.status);
      return '<div class="week-day-cell ' + escapeHtml(d.status || 'miss') + '"><div class="week-day-date">' + escapeHtml(String(d.date || '').slice(5)) + '</div><div class="week-day-status">' + escapeHtml(m.text.replace('特码', '')) + '</div></div>';
    }).join('');

    renderSixMonthChart(stats.sixMonth || []);
    renderMonthCalendar(home.calendar, home.month);
  }

  function renderSixMonthChart(rows) {
    const container = $('six-month-chart');
    const legendEl = $('six-month-legend');
    if (!Array.isArray(rows) || rows.length === 0) {
      legendEl.innerHTML = '';
      container.innerHTML = '<div class="empty-state">暂无近 6 个月趋势数据</div>';
      return;
    }
    const isCombined = Object.prototype.hasOwnProperty.call(rows[0], 'initialHit');
    legendEl.innerHTML = isCombined
      ? '<span class="legend-item"><span class="legend-swatch" style="background:#16a34a"></span>初始命中</span><span class="legend-item"><span class="legend-swatch" style="background:#f59e0b"></span>初始中肖</span><span class="legend-item"><span class="legend-swatch" style="background:#8b5cf6"></span>盘中新增</span>'
      : '<span class="legend-item"><span class="legend-swatch" style="background:#16a34a"></span>命中</span><span class="legend-item"><span class="legend-swatch" style="background:#f59e0b"></span>中肖</span>';

    const norm = rows.map(r => isCombined
      ? { month: String(r.month || '').slice(2), a: r.initialHit || 0, b: r.initialZodiac || 0, c: r.newHit || 0 }
      : { month: String(r.month || '').slice(2), a: r.hit || 0, b: r.zodiac || 0, c: null });

    const maxVal = Math.max(4, ...norm.flatMap(x => [x.a, x.b, x.c || 0]));
    const W = 360, H = 190, padL = 26, padR = 8, padT = 18, padB = 28;
    const plotW = W - padL - padR, plotH = H - padT - padB;
    const groupW = plotW / norm.length;

    let svg = '<svg viewBox="0 0 ' + W + ' ' + H + '" style="width:100%;height:190px;display:block">';
    for (let i = 0; i <= 4; i++) {
      const y = padT + (plotH * i) / 4;
      svg += '<line x1="' + padL + '" y1="' + y + '" x2="' + (W - padR) + '" y2="' + y + '" stroke="#e2e8f0" stroke-dasharray="3,3"/>';
      svg += '<text x="' + (padL - 5) + '" y="' + (y + 3) + '" text-anchor="end" font-size="9.5" fill="#94a3b8">' + Math.round(maxVal * (4 - i) / 4) + '</text>';
    }
    norm.forEach((item, idx) => {
      const cx = padL + idx * groupW + groupW / 2;
      const bars = item.c !== null
        ? [{ v: item.a, c: '#16a34a' }, { v: item.b, c: '#f59e0b' }, { v: item.c, c: '#8b5cf6' }]
        : [{ v: item.a, c: '#16a34a' }, { v: item.b, c: '#f59e0b' }];
      const bw = bars.length === 3 ? 10 : 14, gap = 3;
      const sx = cx - (bars.length * bw + (bars.length - 1) * gap) / 2;
      bars.forEach((b, bi) => {
        const bh = Math.max(2, (b.v / maxVal) * plotH);
        const bx = sx + bi * (bw + gap), by = padT + plotH - bh;
        svg += '<rect x="' + bx + '" y="' + by + '" width="' + bw + '" height="' + bh + '" rx="2.5" fill="' + b.c + '"/>';
        if (b.v > 0) svg += '<text x="' + (bx + bw / 2) + '" y="' + (by - 3) + '" text-anchor="middle" font-size="9" font-weight="700" fill="#334155">' + b.v + '</text>';
      });
      svg += '<text x="' + cx + '" y="' + (H - 8) + '" text-anchor="middle" font-size="10" font-weight="600" fill="#475569">' + escapeHtml(item.month) + '</text>';
    });
    svg += '</svg>';
    container.innerHTML = svg;
  }

  function renderMonthCalendar(calendar, monthObj) {
    const monthStr = (calendar && calendar.month) || state.monitorMonth;
    $('cal-month-label').textContent = monthStr;
    const sum = (monthObj && monthObj.summary) || {};
    $('calendar-summary').textContent = '本月：命中 ' + (sum.hit ?? 0) + ' · 中肖 ' + (sum.zodiac ?? 0) + ' · 未中 ' + (sum.miss ?? 0);

    const dayMap = new Map();
    ((calendar && calendar.days) || []).forEach(d => dayMap.set(d.date, d));
    const [y, m] = monthStr.split('-').map(Number);
    const startOffset = (new Date(Date.UTC(y, m - 1, 1)).getUTCDay() + 6) % 7;
    const daysInMonth = new Date(Date.UTC(y, m, 0)).getUTCDate();

    let html = '<div class="cal-grid">' + ['一', '二', '三', '四', '五', '六', '日'].map(w => '<div class="cal-weekday">' + w + '</div>').join('');
    for (let i = 0; i < startOffset; i++) html += '<div class="cal-cell empty"></div>';
    for (let day = 1; day <= daysInMonth; day++) {
      const dateStr = monthStr + '-' + pad2(day);
      const info = dayMap.get(dateStr);
      const st = info ? info.status : '';
      const clickable = info && ['hit', 'zodiac', 'miss', 'pending'].includes(st);
      const tag = st === 'hit' ? '命中' : st === 'zodiac' ? '中肖' : st === 'miss' ? '未中' : st === 'pending' ? '待开' : '';
      html += '<div class="cal-cell ' + st + (clickable ? ' clickable' : '') + '" data-date="' + dateStr + '"><span class="cal-day-num">' + day + '</span><span class="cal-day-tag">' + tag + '</span></div>';
    }
    html += '</div>';
    const wrap = $('calendar-grid-wrap');
    wrap.innerHTML = html;
    wrap.querySelectorAll('.cal-cell.clickable').forEach(cell => cell.addEventListener('click', () => openCalendarDayModal(cell.dataset.date)));
  }

  async function openCalendarDayModal(dateStr) {
    const modal = $('calendar-modal'), body = $('modal-body');
    $('modal-title').textContent = dateStr + ' 降倍明细';
    $('modal-subtitle').textContent = '平台：' + (state.monitorPlatform === 'tianzi' ? '天子' : state.monitorPlatform);
    body.innerHTML = '<div class="empty-state">正在加载当日记录...</div>';
    modal.classList.remove('hidden');

    try {
      const data = await callNative('fetchDropCalendarDay', { platform: state.monitorPlatform, date: dateStr });
      const list = Array.isArray(data.list) ? data.list : [];
      if (list.length === 0) { body.innerHTML = '<div class="empty-state">该日暂无记录</div>'; return; }
      body.innerHTML = list.map(item => {
        const rs = statusMeta(item.resultStatus);
        const renderEntries = (arr, label, tagCls) => (arr || []).map(entry => {
          const es = statusMeta(entry.status);
          const balls = (entry.numbers || []).map(n => renderBall(n, { size: 'sm', date: item.date || dateStr })).join('');
          return '<div class="drop-block"><div class="drop-block-head"><span class="badge ' + tagCls + '">' + label + '</span><span class="mult-tag">' + escapeHtml(entry.multiplier_range || '--') + '</span><span class="badge ' + es.cls + '">' + es.text + '</span></div><div class="ball-group">' + balls + '</div></div>';
        }).join('');
        return '<div class="item-card"><div class="item-card-top"><div><strong>第 ' + escapeHtml(item.period) + ' 期</strong> <span class="card-sub">' + escapeHtml(item.date) + '</span></div><div style="display:flex;align-items:center;gap:8px">' + (item.special ? renderBall(item.special, { size: 'sm', special: true, zodiac: item.zodiac, date: item.date || dateStr }) : '') + '<span class="badge ' + rs.cls + '">' + rs.text + '</span></div></div>' + renderEntries(item.initial, '初始降倍', 'source-initial') + renderEntries(item.new, '盘中新增', 'source-new') + '</div>';
      }).join('');
    } catch (err) {
      if (!handlePotentialAuthError(err)) body.innerHTML = '<div class="sync-error-box">' + escapeHtml(err.message || String(err)) + '</div>';
    }
  }

  // ==================== 视图 2：降倍历史记录 ====================
  function applyDropHistoryData(data, append) {
    if (!data) return;
    state.histPage = data.page || 1;
    state.histMaxPage = data.maxPage || 1;
    state.histTotal = data.total || 0;
    state.histHasMore = !!data.hasMore;
    const rows = Array.isArray(data.list) ? data.list : [];
    if (append) {
      const seen = new Set(state.histList.map(r => r.period));
      rows.forEach(r => { if (!seen.has(r.period)) { state.histList.push(r); seen.add(r.period); } });
    } else {
      state.histList = rows;
    }
    renderHistoryView();
  }

  function renderHistoryView() {
    const qTerms = expandSearchText(state.histSearch);
    const lstatus = state.histLocalStatus;
    const filtered = state.histList.filter(row => {
      const allEntries = [].concat(row.initial || [], row.new || []);
      if (lstatus !== 'all' && !allEntries.map(e => e.status).includes(lstatus)) return false;
      if (qTerms.length > 0) {
        const hay = [row.period, row.date, allEntries.map(e => (e.numbers || []).join(',')).join(' '), allEntries.map(e => e.special + ' ' + e.zodiac).join(' ')].join(' ').toLowerCase();
        if (!qTerms.some(t => hay.includes(t))) return false;
      }
      return true;
    });

    $('hist-summary-text').textContent = '共 ' + state.histTotal + ' 条 · 第 ' + state.histPage + '/' + state.histMaxPage + ' 页 · 显示 ' + filtered.length + ' 条';
    $('btn-hist-prev').disabled = state.histPage <= 1;
    $('btn-hist-next').disabled = !state.histHasMore;
    $('btn-hist-append').disabled = !state.histHasMore;

    const listEl = $('hist-card-list');
    if (filtered.length === 0) { listEl.innerHTML = '<div class="empty-state">当前条件下暂无历史记录</div>'; return; }

    listEl.innerHTML = filtered.map(row => {
      const entries = [];
      (row.initial || []).forEach(e => entries.push({ type: '初始', cls: 'source-initial', data: e }));
      (row.new || []).forEach(e => entries.push({ type: '新增', cls: 'source-new', data: e }));
      const first = entries[0] ? entries[0].data : {};
      const specHtml = first.special
        ? renderBall(first.special, { size: 'sm', special: true, zodiac: first.zodiac, date: row.date })
        : '<span class="badge pending">待开奖</span>';
      const bodyHtml = entries.map(x => {
        const sm = statusMeta(x.data.status);
        const balls = (x.data.numbers || []).map(n => renderBall(n, { size: 'sm', date: row.date })).join('');
        return '<div class="drop-block"><div class="drop-block-head"><span class="badge ' + x.cls + '">' + x.type + '</span><span class="mult-tag">' + escapeHtml(x.data.multiplier_range || '--') + '</span><span class="badge ' + sm.cls + '">' + sm.text + '</span></div><div class="ball-group">' + balls + '</div></div>';
      }).join('');
      return '<div class="item-card"><div class="item-card-top"><div><strong>第 ' + escapeHtml(row.period) + ' 期</strong><div class="card-sub">' + escapeHtml(row.date) + '</div></div>' + specHtml + '</div>' + bodyHtml + '</div>';
    }).join('');
  }

  // ==================== 视图 3：官方开奖历史 ====================
  function renderOfficialHero() {
    const card = $('official-latest-card');
    const latest = state.officialLatest;
    if (!latest || !latest.openCode) { card.innerHTML = '<div class="empty-state">暂无最新开奖数据</div>'; return; }
    const nums = String(latest.openCode).split(',').map(s => s.trim());
    const waves = String(latest.wave || '').split(',').map(s => s.trim());
    const zodiacs = String(latest.zodiac || '').split(',').map(s => s.trim());
    const latestDate = String(latest.openTime || '').slice(0, 10);
    let regHtml = '';
    for (let i = 0; i < nums.length - 1; i++) regHtml += renderBall(nums[i], { wave: waves[i], zodiac: zodiacs[i], date: latestDate, size: 'lg' });
    const li = nums.length - 1;
    const specHtml = renderBall(nums[li], { wave: waves[li], zodiac: zodiacs[li], date: latestDate, size: 'lg', special: true });

    card.innerHTML =
      '<div class="card-header" style="margin-bottom:10px"><div><div class="card-title">最新官方开奖 · 第 ' + escapeHtml(latest.expect) + ' 期</div><div class="card-sub">开奖时间：' + escapeHtml(latest.openTime || '--') + ' · 特码' + escapeHtml(getWaveLabel(waves[li])) + '</div></div></div>' +
      '<div style="display:flex;align-items:center;gap:6px;flex-wrap:wrap">' +
        '<div class="ball-group">' + regHtml + '</div><span class="plus-sign">+</span>' + specHtml +
      '</div>';
  }

  function renderOfficialYearList() {
    const yrPayload = state.officialYearsData[state.officialYear];
    const listEl = $('official-card-list');
    if (!yrPayload) {
      $('official-year-summary').textContent = state.officialYear + ' 年加载中...';
      listEl.innerHTML = '<div class="empty-state">正在加载 ' + state.officialYear + ' 年开奖记录...</div>';
      return;
    }
    const allRows = Array.isArray(yrPayload.list) ? yrPayload.list : [];
    const qTerms = expandSearchText(state.officialSearch);
    const filtered = qTerms.length === 0 ? allRows : allRows.filter(r => qTerms.some(t => [r.expect, r.openTime, r.openCode, r.zodiac].join(' ').toLowerCase().includes(t)));
    const totalPages = Math.max(1, Math.ceil(filtered.length / state.officialPageSize));
    if (state.officialPage > totalPages) state.officialPage = totalPages;
    const slice = filtered.slice((state.officialPage - 1) * state.officialPageSize, state.officialPage * state.officialPageSize);

    $('official-year-summary').textContent = state.officialYear + ' 年共 ' + allRows.length + ' 期 · 匹配 ' + filtered.length + ' 期';
    $('official-page-info').textContent = state.officialPage + '/' + totalPages;
    $('btn-official-prev').disabled = state.officialPage <= 1;
    $('btn-official-next').disabled = state.officialPage >= totalPages;

    if (slice.length === 0) { listEl.innerHTML = '<div class="empty-state">未找到匹配记录</div>'; return; }
    listEl.innerHTML = slice.map(r => {
      const nums = String(r.openCode || '').split(',').map(s => s.trim());
      const waves = String(r.wave || '').split(',').map(s => s.trim());
      const zodiacs = String(r.zodiac || '').split(',').map(s => s.trim());
      const rowDate = String(r.openTime || '').slice(0, 10);
      let regHtml = '';
      for (let i = 0; i < nums.length - 1; i++) regHtml += renderBall(nums[i], { wave: waves[i], zodiac: zodiacs[i], date: rowDate, size: 'sm' });
      const li = nums.length - 1;
      const specHtml = li >= 0 ? renderBall(nums[li], { wave: waves[li], zodiac: zodiacs[li], date: rowDate, size: 'sm', special: true }) : '';
      return '<div class="item-card"><div class="item-card-top"><strong>第 ' + escapeHtml(r.expect) + ' 期</strong><span class="card-sub mono">' + escapeHtml(r.openTime || '--') + '</span></div>' +
        '<div style="display:flex;align-items:center;gap:6px;flex-wrap:wrap"><div class="ball-group">' + regHtml + '</div><span class="plus-sign">+</span>' + specHtml + '</div></div>';
    }).join('');
  }

  // ==================== 视图 4：开奖多维统计 ====================
  function renderLotteryStatsView() {
    const data = state.lotteryStats;
    const listEl = $('ls-stats-list');
    if (!data || !data.unified) { listEl.innerHTML = '<div class="empty-state">正在加载多维统计...</div>'; return; }
    const dr = data.dataRange || {};
    $('ls-range-summary').textContent = (dr.mode || ('近' + data.actualPeriod + '期')) + ' · ' + (dr.oldestIssue || '--') + '~' + (dr.latestIssue || '--');

    const dimNames = { numbers: '号码', zodiacs: '生肖', colors: '波色', heads: '头数', tails: '尾数', elements: '五行' };
    $('ls-card-title').textContent = (state.lsPos === 'special' ? '特码' : '正码') + ' · ' + (dimNames[state.lsDim] || '') + '统计';

    const list = ((data.unified[state.lsDim] || {})[state.lsPos] || []).slice();
    if (state.lsSort === 'count_desc') list.sort((a, b) => (b.count || 0) - (a.count || 0));
    else if (state.lsSort === 'cur_omission_desc') list.sort((a, b) => (b.currentOmission || 0) - (a.currentOmission || 0));
    else if (state.lsSort === 'max_omission_desc') list.sort((a, b) => (b.maxOmission || 0) - (a.maxOmission || 0));

    if (list.length === 0) { listEl.innerHTML = '<div class="empty-state">暂无统计数据</div>'; return; }
    const maxCount = Math.max(1, ...list.map(x => x.count || 0));
    const totalCount = list.reduce((acc, x) => acc + (x.count || 0), 0) || 1;

    listEl.innerHTML = list.map(item => {
      const cnt = item.count || 0;
      const pct = ((cnt / totalCount) * 100).toFixed(1);
      const bw = Math.round((cnt / maxCount) * 100);
      let leftHtml = '<strong>' + escapeHtml(item.display || item.value) + '</strong>';
      if (state.lsDim === 'numbers') {
        const nv = item.display || item.value;
        leftHtml = '<div style="display:flex;align-items:center;gap:8px">' + renderBall(nv, { wave: item.color, size: 'sm' }) + '<span class="card-sub">' + escapeHtml(item.color || '') + '</span></div>';
      } else if (state.lsDim === 'colors') {
        const cls = getWaveClass('', item.color || item.value);
        const dotColor = cls === 'red' ? '#e11d2e' : cls === 'blue' ? '#2563eb' : '#16a34a';
        leftHtml = '<span style="display:inline-flex;align-items:center;gap:7px;font-weight:700"><span style="width:11px;height:11px;border-radius:50%;background:' + dotColor + '"></span>' + escapeHtml(item.display || item.value) + '</span>';
      }
      return '<div class="stat-row"><div class="stat-row-top">' + leftHtml +
        '<div class="stat-meta"><strong>' + cnt + '次 (' + pct + '%)</strong><span class="badge ' + ((item.currentOmission || 0) >= 20 ? 'zodiac' : 'neutral') + '">漏 ' + (item.currentOmission ?? 0) + '期</span><span>最大 ' + (item.maxOmission ?? 0) + '</span></div></div>' +
        '<div class="bar-track"><div class="bar-fill" style="width:' + bw + '%"></div></div></div>';
    }).join('');
  }

  // ==================== 数据同步 ====================
  async function syncAll(forceRefreshYear) {
    if (!state.authenticated || state.isSyncing) return;
    state.isSyncing = true;
    updateSyncStatusUI();
    try {
      const res = await callNative('syncAll', {
        platform: state.monitorPlatform,
        tab: state.monitorTab,
        month: state.monitorMonth,
        historySource: state.histSource,
        historyFilter: state.histFilter,
        historyPage: 1,
        year: state.officialYear,
        statsPeriod: state.lsPeriod,
        forceRefreshYear: forceRefreshYear !== false
      });
      state.errors = res.errors || {};
      state.lastSyncedAt = res.syncedAt || '--';
      if (res.authInfo) { state.authInfo = res.authInfo; updateAuthInfoUI(); }
      if (res.dropHome) {
        state.dropHome = res.dropHome;
        state.drawCountdownSec = typeof (res.dropHome.today || {}).countdownSeconds === 'number' ? res.dropHome.today.countdownSeconds : null;
        renderMonitorView();
      }
      if (res.dropHistory && state.histPlatform === state.monitorPlatform && state.histPage === 1) applyDropHistoryData(res.dropHistory, false);
      if (res.officialLatest) { state.officialLatest = res.officialLatest; renderOfficialHero(); }
      if (res.officialYear) { state.officialYearsData[state.officialYear] = res.officialYear; renderOfficialYearList(); }
      if (res.lotteryStats) { state.lotteryStats = res.lotteryStats; renderLotteryStatsView(); }
      renderTopCountdown();
    } catch (err) {
      if (!handlePotentialAuthError(err)) state.errors = { sync: err.message || String(err) };
    } finally {
      state.isSyncing = false;
      const nowInfo = getEast8Now();
      if (nowInfo.secOfDay >= SYNC_START_SEC) state.autoWindowStartedDate = nowInfo.dateStr;
      if (state.autoIntervalSec > 0) state.nextSyncRemainSec = state.autoIntervalSec;
      updateSyncStatusUI();
    }
  }

  async function loadMonitorOnly() {
    if (!state.authenticated) return;
    try {
      const home = await callNative('fetchDropHome', { platform: state.monitorPlatform, tab: state.monitorTab, month: state.monitorMonth });
      state.dropHome = home;
      state.drawCountdownSec = typeof (home.today || {}).countdownSeconds === 'number' ? home.today.countdownSeconds : null;
      renderMonitorView();
      renderTopCountdown();
    } catch (err) {
      if (!handlePotentialAuthError(err)) {
        state.errors = Object.assign({}, state.errors, { dropHome: err.message || String(err) });
        updateSyncStatusUI();
      }
    }
  }

  async function loadHistoryPage(page, append) {
    if (!state.authenticated) return;
    try {
      const data = await callNative('fetchDropHistory', { platform: state.histPlatform, source: state.histSource, filter: state.histFilter, page: page });
      applyDropHistoryData(data, append);
    } catch (err) {
      if (!handlePotentialAuthError(err)) $('hist-card-list').innerHTML = '<div class="sync-error-box">加载失败: ' + escapeHtml(err.message || String(err)) + '</div>';
    }
  }

  async function loadOfficialYear(year, forceRefresh) {
    if (!state.authenticated) return;
    state.officialYear = year;
    state.officialPage = 1;
    renderOfficialYearList();
    try {
      const res = await callNative('fetchOfficialYear', { year: year, forceRefresh: !!forceRefresh });
      state.officialYearsData[year] = res;
      renderOfficialYearList();
    } catch (err) {
      if (!handlePotentialAuthError(err)) $('official-card-list').innerHTML = '<div class="sync-error-box">加载失败: ' + escapeHtml(err.message || String(err)) + '</div>';
    }
  }

  async function loadLotteryStats(period) {
    if (!state.authenticated) return;
    state.lsPeriod = period;
    try {
      const res = await callNative('fetchLotteryStatistics', { period: period });
      state.lotteryStats = res;
      renderLotteryStatsView();
    } catch (err) {
      if (!handlePotentialAuthError(err)) $('ls-stats-list').innerHTML = '<div class="sync-error-box">加载失败: ' + escapeHtml(err.message || String(err)) + '</div>';
    }
  }

  // ==================== 事件绑定 ====================
  function bindEvents() {
    // 登录表单
    $('btn-toggle-pwd').addEventListener('click', () => {
      const inp = $('login-password');
      const isPwd = inp.type === 'password';
      inp.type = isPwd ? 'text' : 'password';
      $('btn-toggle-pwd').textContent = isPwd ? '隐藏' : '显示';
    });

    if ($('login-remember')) {
      $('login-remember').addEventListener('change', (e) => {
        if (!e.target.checked) {
          saveRememberPrefs(false);
        }
      });
    }

    $('login-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const username = $('login-username').value.trim();
      const password = $('login-password').value.trim();
      const remember = $('login-remember') ? $('login-remember').checked : true;
      const errEl = $('login-error');
      errEl.classList.add('hidden');
      $('btn-login').disabled = true;
      $('login-spinner').classList.remove('hidden');
      $('login-btn-text').textContent = '联网校时与验签中...';
      try {
        const res = await callNative('authLogin', { username: username, password: password, remember: remember });
        if (res && res.authenticated) {
          saveRememberPrefs(remember, username, password);
          markSessionActive(true);
          if (!remember) {
            $('login-username').value = '';
            $('login-password').value = '';
          }
          showMainApp(res);
          syncAll(true);
        } else {
          errEl.textContent = (res && res.reason) || '用户名或密码验证失败';
          errEl.classList.remove('hidden');
        }
      } catch (err) {
        errEl.textContent = err.message || '验证失败，请检查网络连接';
        errEl.classList.remove('hidden');
      } finally {
        $('btn-login').disabled = false;
        $('login-spinner').classList.add('hidden');
        $('login-btn-text').textContent = '验证并进入';
      }
    });

    // 底部导航
    const viewTitles = { 'drop-monitor': '降赔号码', 'drop-history': '降倍历史', 'official-history': '官方开奖', 'lottery-stats': '多维统计' };
    document.querySelectorAll('#main-nav .tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const target = btn.dataset.view;
        state.activeView = target;
        document.querySelectorAll('#main-nav .tab-btn').forEach(b => b.classList.toggle('active', b === btn));
        document.querySelectorAll('.view-section').forEach(sec => sec.classList.toggle('active', sec.id === 'view-' + target));
        $('view-title').textContent = viewTitles[target] || '降赔号码';
        $('content-scroll').scrollTop = 0;
      });
    });

    // 顶部快捷按钮与抽屉
    $('btn-quick-sync').addEventListener('click', () => syncAll(true));
    $('btn-open-drawer').addEventListener('click', () => {
      updateNextSyncDisplay();
      loadAppVersionInfo();
      if ($('update-check-msg')) $('update-check-msg').classList.add('hidden');
      if ($('admin-renew-msg')) $('admin-renew-msg').classList.add('hidden');
      if ($('admin-query-result') && (!$('admin-query-input') || !$('admin-query-input').value.trim())) {
        $('admin-query-result').classList.add('hidden');
      }
      if (state.authInfo && state.authInfo.permanent) {
        loadAdminAccounts();
      }
      $('sync-drawer').classList.remove('hidden');
    });

    // 普通用户手动刷新云端有效期
    if ($('btn-refresh-expiry')) {
      $('btn-refresh-expiry').addEventListener('click', async () => {
        const msgEl = $('user-refresh-msg');
        msgEl.textContent = '正在刷新...';
        try {
          const st = await callNative('authRefresh', {});
          if (st && st.authenticated) {
            state.authInfo = st;
            updateAuthInfoUI();
            msgEl.textContent = '已同步最新到期时间';
          } else {
            showLoginScreen((st && st.reason) || '登录已过期');
          }
        } catch (err) {
          msgEl.textContent = err.message || '刷新失败';
        }
      });
    }

    // 管理员账户查询、筛选与续约操作
    if ($('btn-admin-query')) {
      $('btn-admin-query').addEventListener('click', () => queryAdminAccount());
    }
    if ($('admin-query-input')) {
      $('admin-query-input').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') {
          e.preventDefault();
          queryAdminAccount();
        }
      });
    }
    if ($('admin-acc-filter')) {
      $('admin-acc-filter').querySelectorAll('.seg-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.adminAccFilter = btn.dataset.filter || 'all';
          renderAdminAccountsList();
        });
      });
    }
    if ($('btn-admin-renew')) {
      $('btn-admin-renew').addEventListener('click', () => {
        const u = $('renew-username-input').value.trim();
        const d = parseInt($('renew-days-select').value, 10) || 30;
        doAdminRenew(u, d);
      });
    }
    if ($('btn-admin-refresh-list')) {
      $('btn-admin-refresh-list').addEventListener('click', () => loadAdminAccounts());
    }

    // 抽屉关闭、同步与退出
    $('drawer-close').addEventListener('click', () => $('sync-drawer').classList.add('hidden'));
    $('sync-drawer').addEventListener('click', (e) => { if (e.target === $('sync-drawer')) $('sync-drawer').classList.add('hidden'); });
    $('btn-sync-now').addEventListener('click', () => syncAll(true));
    $('auto-sync-interval').addEventListener('change', (e) => {
      state.autoIntervalSec = parseInt(e.target.value, 10) || 0;
      state.nextSyncRemainSec = state.autoIntervalSec;
      updateNextSyncDisplay();
    });
    $('btn-logout').addEventListener('click', async () => {
      markSessionActive(false);
      try { await callNative('authLogout', {}); } catch (_) {}
      showLoginScreen('已退出登录');
    });

    // 监控口径与日历翻月
    $('monitor-tab-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.monitorTab = btn.dataset.tab;
      $('monitor-tab-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      loadMonitorOnly();
    }));
    $('cal-prev-month').addEventListener('click', () => { state.monitorMonth = shiftMonth(state.monitorMonth, -1); loadMonitorOnly(); });
    $('cal-next-month').addEventListener('click', () => { state.monitorMonth = shiftMonth(state.monitorMonth, 1); loadMonitorOnly(); });
    $('cal-curr-month').addEventListener('click', () => { state.monitorMonth = getEast8Now().dateStr.slice(0, 7); loadMonitorOnly(); });
    $('modal-close').addEventListener('click', () => $('calendar-modal').classList.add('hidden'));
    $('calendar-modal').addEventListener('click', (e) => { if (e.target === $('calendar-modal')) $('calendar-modal').classList.add('hidden'); });

    // 降倍历史
    $('hist-source-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.histSource = btn.dataset.source;
      $('hist-source-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      loadHistoryPage(1, false);
    }));
    $('hist-filter-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.histFilter = btn.dataset.filter;
      $('hist-filter-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      loadHistoryPage(1, false);
    }));
    $('hist-local-status').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.histLocalStatus = btn.dataset.lstatus;
      $('hist-local-status').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      renderHistoryView();
    }));
    $('hist-search-input').addEventListener('input', (e) => { state.histSearch = e.target.value; renderHistoryView(); });
    $('btn-hist-prev').addEventListener('click', () => { if (state.histPage > 1) loadHistoryPage(state.histPage - 1, false); });
    $('btn-hist-next').addEventListener('click', () => { if (state.histHasMore) loadHistoryPage(state.histPage + 1, false); });
    $('btn-hist-append').addEventListener('click', () => { if (state.histHasMore) loadHistoryPage(state.histPage + 1, true); });

    // 官方开奖
    $('official-year-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      $('official-year-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      loadOfficialYear(parseInt(btn.dataset.year, 10), false);
    }));
    $('official-search-input').addEventListener('input', (e) => { state.officialSearch = e.target.value; state.officialPage = 1; renderOfficialYearList(); });
    $('btn-official-refresh-year').addEventListener('click', () => loadOfficialYear(state.officialYear, true));
    $('btn-official-prev').addEventListener('click', () => { if (state.officialPage > 1) { state.officialPage--; renderOfficialYearList(); } });
    $('btn-official-next').addEventListener('click', () => { state.officialPage++; renderOfficialYearList(); });

    // 多维统计
    $('ls-period-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      $('ls-period-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      loadLotteryStats(btn.dataset.period);
    }));
    $('ls-pos-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.lsPos = btn.dataset.pos;
      $('ls-pos-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      renderLotteryStatsView();
    }));
    $('ls-dim-tabs').querySelectorAll('.seg-btn').forEach(btn => btn.addEventListener('click', () => {
      state.lsDim = btn.dataset.dim;
      $('ls-dim-tabs').querySelectorAll('.seg-btn').forEach(b => b.classList.toggle('active', b === btn));
      renderLotteryStatsView();
    }));
    $('ls-sort-select').addEventListener('change', (e) => { state.lsSort = e.target.value; renderLotteryStatsView(); });

    // 版本检查、热更新横幅与原生版本更新弹窗
    if ($('btn-check-update')) {
      $('btn-check-update').addEventListener('click', () => checkAppUpdates(true));
    }
    if ($('btn-ota-apply')) {
      $('btn-ota-apply').addEventListener('click', async () => {
        try {
          await callNative('applyWebUpdate', {});
        } catch (err) {
          if ($('ota-banner-text')) $('ota-banner-text').textContent = (err && err.message) || '刷新失败';
        }
      });
    }
    if ($('btn-ota-dismiss')) {
      $('btn-ota-dismiss').addEventListener('click', () => {
        if ($('ota-update-banner')) $('ota-update-banner').classList.add('hidden');
      });
    }
    if ($('btn-native-update-open')) {
      $('btn-native-update-open').addEventListener('click', async () => {
        if (!state.pendingDownloadUrl) return;
        try {
          await callNative('openExternalUrl', { url: state.pendingDownloadUrl });
        } catch (_) {}
      });
    }
    if ($('btn-native-update-later')) {
      $('btn-native-update-later').addEventListener('click', () => {
        if (!state.nativeForceUpdate && $('native-update-modal')) {
          $('native-update-modal').classList.add('hidden');
        }
      });
    }
    if ($('native-update-modal')) {
      $('native-update-modal').addEventListener('click', (e) => {
        if (e.target === $('native-update-modal') && !state.nativeForceUpdate) {
          $('native-update-modal').classList.add('hidden');
        }
      });
    }

    // Android 返回键钩子
    window.__handleAndroidBack = function () {
      if ($('native-update-modal') && !$('native-update-modal').classList.contains('hidden')) {
        if (!state.nativeForceUpdate) $('native-update-modal').classList.add('hidden');
        return true;
      }
      if (!$('calendar-modal').classList.contains('hidden')) { $('calendar-modal').classList.add('hidden'); return true; }
      if (!$('sync-drawer').classList.contains('hidden')) { $('sync-drawer').classList.add('hidden'); return true; }
      return false;
    };
  }

  function startTickTimer() {
    setInterval(() => {
      if (!state.authenticated) return;
      if (state.drawCountdownSec != null && state.drawCountdownSec > 0) {
        state.drawCountdownSec--;
        renderTopCountdown();
      }
      const nowInfo = getEast8Now();
      if (nowInfo.secOfDay < SYNC_START_SEC) {
        state.autoWindowStartedDate = null;
        updateNextSyncDisplay();
        return;
      }
      if (state.autoIntervalSec <= 0 || isDrawFinishedRecord(state.dropHome && state.dropHome.today, nowInfo.dateStr) || state.isSyncing) {
        updateNextSyncDisplay();
        return;
      }
      if (state.autoWindowStartedDate !== nowInfo.dateStr) {
        state.autoWindowStartedDate = nowInfo.dateStr;
        state.nextSyncRemainSec = 0;
        updateNextSyncDisplay();
        syncAll(false);
        return;
      }
      state.nextSyncRemainSec--;
      if (state.nextSyncRemainSec <= 0) {
        updateNextSyncDisplay();
        syncAll(false);
      } else {
        updateNextSyncDisplay();
      }
    }, 1000);
  }

  document.addEventListener('DOMContentLoaded', () => {
    initPwaSupport();
    applyRememberedLoginFields();
    renderPlatformSelectors();
    bindEvents();
    startTickTimer();
    checkInitialAuth();
    loadAppVersionInfo();
    checkAppUpdates(false);
  });
})();
