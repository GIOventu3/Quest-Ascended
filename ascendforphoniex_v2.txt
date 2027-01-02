// @description Ascend - Discord Quest tools for Phoenix
// @version 1.2
// @author GIO (credits: syntt_)
// @platform desktop
// @permissions discord messages
(() => {
  var __defProp = Object.defineProperty;
  var __defNormalProp = (obj, key, value) => key in obj ? __defProp(obj, key, { enumerable: true, configurable: true, writable: true, value }) : obj[key] = value;
  var __publicField = (obj, key, value) => __defNormalProp(obj, typeof key !== "symbol" ? key + "" : key, value);

  // phoenix/globals.ts
  var live = /* @__PURE__ */ new Set();
  var lastTimer = 0;
  var HOUR = 36e5;
  async function after(id, ms, fn) {
    do
      await phoenix.sleep(Math.min(ms, HOUR));
    while ((ms -= HOUR) > 0 && live.has(id));
    if (live.has(id)) fn();
  }
  var setTimeout = (fn, ms = 0) => {
    const id = ++lastTimer;
    live.add(id);
    after(id, ms, () => {
      live.delete(id);
      fn();
    });
    return id;
  };
  var setInterval = (fn, ms = 0) => {
    const id = ++lastTimer;
    live.add(id);
    const tick = () => after(id, ms, () => {
      try {
        fn();
      } finally {
        tick();
      }
    });
    tick();
    return id;
  };
  var clearTimeout = (id) => {
    live.delete(id);
  };
  var clearInterval = clearTimeout;
  var print = (level) => (...args) => phoenix.log[level](...args.map((arg) => arg instanceof Error ? `${arg}
${arg.stack}` : arg));
  var console = { debug: print("debug"), log: print("info"), info: print("info"), warn: print("warn"), error: print("error") };
  var AbortController = class {
    constructor() {
      __publicField(this, "listeners", /* @__PURE__ */ new Set());
      __publicField(this, "signal", {
        aborted: false,
        addEventListener: (_, fn) => {
          this.listeners.add(fn);
        },
        removeEventListener: (_, fn) => {
          this.listeners.delete(fn);
        }
      });
    }
    abort() {
      if (this.signal.aborted) return;
      this.signal.aborted = true;
      for (const fn of [...this.listeners]) fn();
      this.listeners.clear();
    }
  };

  // questConfig.ts
  function taskEntries(tasks) {
    if (!tasks) return [];
    if (tasks instanceof Map) return Array.from(tasks.entries());
    if (typeof tasks === "object") return Object.entries(tasks);
    return [];
  }
  function taskForKey(config, key) {
    const tasks = config?.tasks;
    if (tasks instanceof Map) return tasks.get(key);
    return tasks?.[key];
  }
  function selectQuestTaskConfig(config) {
    const current = config?.taskConfigV2;
    if (taskEntries(current?.tasks).length > 0) return current;
    const legacy = config?.taskConfig;
    if (taskEntries(legacy?.tasks).length > 0) return legacy;
    return current ?? legacy ?? null;
  }
  var CONSOLE_ONLY_KEYS = /* @__PURE__ */ new Set(["PLAY_ON_XBOX", "PLAY_ON_PLAYSTATION"]);
  function selectTaskKey(keys, rule) {
    if (rule.prefer) {
      const exact = keys.find((key) => rule.prefer.includes(key));
      if (exact) return exact;
    }
    return keys.find((key) => rule.match(key) && !CONSOLE_ONLY_KEYS.has(key));
  }
  function isConsoleOnly(keys) {
    return keys.length > 0 && keys.every((key) => CONSOLE_ONLY_KEYS.has(key));
  }
  var UNAUTOMATABLE_KEYS = /* @__PURE__ */ new Map([
    ["ACHIEVEMENT_IN_GAME", "That needs the game linked to your account and an achievement earned inside the game itself, which nothing running in Discord can do for you."]
  ]);
  var TASK_FAMILY_ORDER = [
    { match: (key) => key === "ACHIEVEMENT_IN_ACTIVITY", type: "ACHIEVEMENT" },
    { match: (key) => key === "PLAY_ACTIVITY", type: "ACTIVITY" },
    { match: (key) => key.includes("VIDEO"), type: "WATCH_VIDEO", prefer: ["WATCH_VIDEO"] },
    { match: (key) => key.startsWith("PLAY"), type: "GAME", prefer: ["PLAY_ON_DESKTOP"] },
    { match: (key) => key.startsWith("STREAM"), type: "STREAM", prefer: ["STREAM_ON_DESKTOP"] },
    { match: (key) => key.includes("ACTIVITY"), type: "ACTIVITY" }
  ];
  function selectTaskFamily(keys) {
    for (const rule of TASK_FAMILY_ORDER) {
      const keyName = selectTaskKey(keys, rule);
      if (keyName) return { type: rule.type, keyName };
    }
    return void 0;
  }
  function questBlocker(q) {
    if (!q.hasTaskConfig) return `"${q.name}" has no usable task config, so there is nothing to drive.`;
    if (!q.detected) {
      if (!q.keys.length) return `"${q.name}" lists no tasks at all, so there is nothing to drive.`;
      if (isConsoleOnly(q.keys)) return `"${q.name}" is console-only (${q.keys.join(", ")}), so no desktop client can run it.`;
      const named = q.keys.find((key) => UNAUTOMATABLE_KEYS.has(key));
      if (named) {
        return q.keys.length === 1 ? `"${q.name}" offers only ${named}. ${UNAUTOMATABLE_KEYS.get(named)}` : `"${q.name}" offers ${q.keys.join(", ")}, and none of them run here. The one we know about is ${named}. ${UNAUTOMATABLE_KEYS.get(named)}`;
      }
      return `"${q.name}" uses an unsupported task type (${q.keys.join(", ")}).`;
    }
    const { type, target, appId } = q.detected;
    if (!q.isDesktop && (type === "GAME" || type === "STREAM")) {
      return `"${q.name}" needs the official Discord desktop app for its ${type} task.`;
    }
    if (target <= 0) return `"${q.name}" has an invalid target (${target}).`;
    if ((type === "GAME" || type === "STREAM") && !appId) {
      return `"${q.name}" has no application id in its config, so the game cannot be spoofed.`;
    }
    return null;
  }
  function recordOutcome(outcomes, id, outcome) {
    if (outcomes.get(id) === "completed") return;
    outcomes.set(id, outcome);
  }
  function summarizeRun(outcomes, waiting = 0) {
    let finished = 0, blocked = 0, filtered = 0, failed = 0;
    for (const outcome of outcomes.values()) {
      if (outcome === "completed") finished++;
      else if (outcome === "blocked") blocked++;
      else if (outcome === "filtered") filtered++;
      else failed++;
    }
    if (!blocked && !filtered && !failed && !waiting) {
      return { finished, blocked, filtered, failed, line: "All available quests are completed!", playDone: true };
    }
    const parts = [];
    if (finished) parts.push(`${finished} quest(s) finished`);
    if (blocked) parts.push(`${blocked} skipped because this client cannot drive them`);
    if (filtered) parts.push(`${filtered} left out because they pay no Orbs`);
    if (failed) parts.push(`${failed} failed`);
    if (waiting) parts.push(`${waiting} waiting for Discord to accept new quests again`);
    return { finished, blocked, filtered, failed, line: `Nothing left to run. ${parts.join(", ")}.`, playDone: finished > 0 };
  }
  function summarizeSharedGameQuests(tasks) {
    const groups = /* @__PURE__ */ new Map();
    for (const t of tasks) {
      if (t.type !== "GAME") continue;
      const key = String(t.appId ?? "");
      if (!key || key === "0") continue;
      const g = groups.get(key);
      if (g) g.count++;
      else groups.set(key, { name: t.name, count: 1 });
    }
    const lines = [];
    for (const { name, count } of groups.values()) {
      if (count < 2) continue;
      lines.push(`${count} "${name}" quests are the same game, so they share one play session and count as one game. Discord credits them in turns.`);
    }
    return lines;
  }
  function isQuestExpired(questStore2, q) {
    if (typeof questStore2?.isQuestExpired === "function") {
      try {
        return questStore2.isQuestExpired(q.id) === true;
      } catch {
      }
    }
    const ends = new Date(q.config?.expiresAt ?? NaN).getTime();
    return !isNaN(ends) && ends <= Date.now();
  }
  function pickExecutable(executables, cleanName) {
    const loose = (v) => v.replace(/[^a-z0-9]/gi, "").toLowerCase();
    const fallbackExe = `${cleanName.replace(/\s+/g, "")}.exe`;
    const win32 = (Array.isArray(executables) ? executables : []).filter((x) => x?.os === "win32" && typeof x.name === "string" && x.name.length > 0).map((x) => x.name.replace(">", "").replace(/\\/g, "/"));
    if (win32.length === 0) return { exeName: fallbackExe, relPath: `${cleanName}/${fallbackExe}` };
    const rank = (n) => [
      /(^|[-_./ ])test([-_. ]|\.exe$)/i.test(n) ? "1" : "0",
      // an internal build
      /launcher/i.test(n) ? "1" : "0",
      // the launcher, not the game
      n.includes("/") ? "1" : "0",
      // needs a directory guessed
      n
    ].join("");
    const chosen = win32.slice().sort((a, b) => rank(a) < rank(b) ? -1 : rank(a) > rank(b) ? 1 : 0)[0];
    const parts = chosen.split("/").filter(Boolean);
    const exeName = parts[parts.length - 1];
    const dirs = parts.slice(0, -1);
    const alreadyRooted = dirs.length > 0 && loose(dirs[0]) === loose(cleanName);
    return { exeName, relPath: (alreadyRooted ? parts : [cleanName, ...parts]).join("/") };
  }

  // phoenix/host.ts
  var HEARTBEAT_MS = 6e4;
  var Logger = class {
    constructor() {
      __publicField(this, "debug", console.debug);
      __publicField(this, "info", console.info);
      __publicField(this, "warn", console.warn);
      __publicField(this, "error", console.error);
    }
  };
  var logger = new Logger();
  var handlers = /* @__PURE__ */ new Map();
  var FluxDispatcher = {
    subscribe(type, handler) {
      if (!handlers.has(type)) handlers.set(type, /* @__PURE__ */ new Set());
      handlers.get(type).add(handler);
    },
    unsubscribe(type, handler) {
      handlers.get(type)?.delete(handler);
    },
    dispatch(event) {
      for (const handler of [...handlers.get(event.type) ?? []]) {
        try {
          handler(event);
        } catch (e) {
          logger.error(`${event.type} handler failed:`, e);
        }
      }
    }
  };
  function camelize(value) {
    if (Array.isArray(value)) return value.map(camelize);
    if (!value || typeof value !== "object") return value;
    return Object.fromEntries(Object.entries(value).map(([key, v]) => [key.replace(/_([a-z0-9])/g, (_, c) => c.toUpperCase()), camelize(v)]));
  }
  var QuestStore = {
    quests: /* @__PURE__ */ new Map(),
    questEnrollmentBlockedUntil: null,
    questAccessSuspendedUntil: null,
    getQuest(id) {
      return this.quests.get(id);
    }
  };
  function absorb(path, body) {
    if (/^\/quests\/@me(\?|$)/.test(path) && Array.isArray(body?.quests)) {
      QuestStore.quests = new Map(body.quests.map((q) => [String(q.id), camelize(q)]));
      QuestStore.questEnrollmentBlockedUntil = body.quest_enrollment_blocked_until ?? null;
      QuestStore.questAccessSuspendedUntil = body.quest_access_suspended_until ?? null;
      FluxDispatcher.dispatch({ type: "QUESTS_FETCH_CURRENT_QUESTS_SUCCESS" });
      return;
    }
    const [, id, action] = path.match(/^\/quests\/(\d+)\/(enroll|heartbeat|video-progress)(\?|$)/) ?? [];
    const quest = QuestStore.quests.get(id);
    if (!quest || !body?.user_id) return;
    const enrolling = !quest.userStatus?.enrolledAt;
    QuestStore.quests.set(id, { ...quest, userStatus: { ...quest.userStatus, ...camelize(body) } });
    if (action === "enroll" && enrolling) FluxDispatcher.dispatch({ type: "QUESTS_ENROLL_SUCCESS", enrolledQuestUserStatus: camelize(body) });
  }
  async function request(method, { url, body }) {
    const res = await (method === "post" ? phoenix.discord.post(url, body) : phoenix.discord[method](url));
    let parsed = null;
    try {
      parsed = res.json();
    } catch {
    }
    if (!res.ok) throw { status: res.status, body: parsed, message: parsed?.message ?? `HTTP ${res.status}` };
    absorb(url, parsed);
    return { ok: true, status: res.status, body: parsed };
  }
  var RestAPI = {
    get: (options) => request("get", options),
    post: (options) => request("post", options),
    del: (options) => request("delete", options)
  };
  var privateChannels = [];
  async function refreshQuests() {
    await RestAPI.get({ url: "/quests/@me" });
    privateChannels = await RestAPI.get({ url: "/users/@me/channels" }).then((res) => res.body ?? [], () => []);
  }
  var beating = /* @__PURE__ */ new Map();
  function isPlayedBy(quest, game) {
    const config = selectQuestTaskConfig(quest.config);
    const family = selectTaskFamily(taskEntries(config?.tasks).map(([key]) => key));
    if (family?.type !== "GAME" || !quest.userStatus?.enrolledAt || quest.userStatus.completedAt) return false;
    const appId = taskForKey(config, family.keyName)?.applications?.[0]?.id ?? quest.config?.application?.id;
    return String(appId) === String(game.id);
  }
  var sendBeat = (questId, game, terminal) => RestAPI.post({
    url: `/quests/${questId}/heartbeat`,
    body: { application_id: String(game.id), terminal, executable_path: game.exePath.split("/").slice(-2).join("/") }
  });
  async function beat(questId, game) {
    beating.set(questId, game);
    while (beating.get(questId) === game) {
      try {
        await sendBeat(questId, game, false);
        const userStatus = QuestStore.getQuest(questId)?.userStatus;
        if (userStatus?.completedAt) endBeats(questId);
        FluxDispatcher.dispatch({ type: "QUESTS_SEND_HEARTBEAT_SUCCESS", questId, userStatus });
      } catch (error) {
        FluxDispatcher.dispatch({ type: "QUESTS_SEND_HEARTBEAT_FAILURE", questId, error });
      }
      if (beating.get(questId) === game) await phoenix.sleep(HEARTBEAT_MS);
    }
  }
  function endBeats(questId) {
    const game = beating.get(questId);
    beating.delete(questId);
    sendBeat(questId, game, true).catch((e) => logger.debug(`Final heartbeat failed: ${e?.message}`));
  }
  FluxDispatcher.subscribe("RUNNING_GAMES_CHANGE", ({ games }) => {
    for (const [id, game] of beating) if (!games.includes(game)) endBeats(id);
    for (const game of games) {
      for (const quest of QuestStore.quests.values()) {
        if (!beating.has(quest.id) && isPlayedBy(quest, game)) void beat(quest.id, game);
      }
    }
  });
  var accountListeners = /* @__PURE__ */ new Set();
  phoenix.onAccountSwitch(() => {
    QuestStore.quests = /* @__PURE__ */ new Map();
    beating.clear();
    for (const listener of [...accountListeners]) listener();
  });
  var stores = {
    QuestStore,
    RunningGameStore: { getRunningGames: () => [], getGameForPID: () => void 0 },
    ChannelStore: { getSortedPrivateChannels: () => privateChannels },
    UserStore: {
      getCurrentUser: () => {
        const id = phoenix.here().userId;
        return id ? { id } : null;
      },
      addChangeListener: (listener) => accountListeners.add(listener),
      removeChangeListener: (listener) => accountListeners.delete(listener)
    }
  };
  var findStore = (name) => stores[name];
  var find = () => void 0;
  var findByProps = () => void 0;
  phoenix.discord.onResponse({ pathPrefix: "/quests/" }, (res) => {
    if (res.status < 300) absorb(res.path, res.json());
  });
  var OptionType = { BOOLEAN: "switch", SLIDER: "select" };
  var SettingsStore = { addChangeListener() {
  }, removeChangeListener() {
  } };
  var FIXED = { hideActivity: false, playSessionTail: 0, playSound: false, achievementBypass: false };
  function definePluginSettings(schema) {
    const shown = Object.entries(schema).filter(([key]) => !(key in FIXED));
    const chosen = phoenix.settings.define(Object.fromEntries(shown.map(([key, s]) => [key, {
      type: s.type,
      title: key.replace(/^./, (c) => c.toUpperCase()).replace(/([a-z])([A-Z])/g, "$1 $2"),
      description: s.description,
      default: s.markers ? String(s.default) : s.default,
      ...s.onChange && { onChange: s.onChange },
      ...s.markers && { options: s.markers.map((value) => ({ value: String(value) })) }
    }])));
    const store = Object.assign(Object.create(chosen), FIXED);
    for (const [key, s] of shown) if (s.markers) Object.defineProperty(store, key, { get: () => Number(chosen[key]) });
    return { pluginName: "AscendQuests", store };
  }
  var get = async (key) => phoenix.storage.get(key);
  var set = async (key, value) => phoenix.storage.set(key, value);
  var del = async (key) => phoenix.storage.delete(key);
  var getUserSettingLazy = () => void 0;
  var ApplicationCommandInputType = { BUILT_IN: 0 };
  var ApplicationCommandOptionType = { STRING: "text" };
  var sendBotMessage = (channelId, { content }) => phoenix.messages.addLocal(channelId, content, { author: "Ascend", guildId: phoenix.here().guildId });
  var host_default = (plugin) => plugin;

  // companionEvents.ts
  var COMPANION_EVENT_CODES = {
    ENGINE_STARTED: "engine.started",
    ENGINE_START_FAILED: "engine.start_failed",
    ENGINE_FAILED: "engine.failed",
    ENGINE_STOPPED: "engine.stopped",
    QUEST_BLOCKED: "quest.blocked",
    ENROLL_WAITING: "enroll.waiting",
    ENROLL_STARTED: "enroll.started",
    ENROLL_FAILED: "enroll.failed",
    TASK_STARTED: "task.started",
    TASK_COMPLETED: "task.completed",
    TASK_FAILED: "task.failed",
    CLAIM_SUCCEEDED: "claim.succeeded",
    CLAIM_ACTION_REQUIRED: "claim.action_required",
    CLAIM_FAILED: "claim.failed",
    NETWORK_RETRY: "network.retry",
    NETWORK_FAILED: "network.failed",
    HEARTBEAT_FAILURE: "heartbeat.failure",
    HEARTBEAT_GIVE_UP: "heartbeat.give_up",
    ACHIEVEMENT_FALLBACK: "achievement.fallback",
    BYPASS_STARTED: "bypass.started",
    BYPASS_SUCCEEDED: "bypass.succeeded",
    BYPASS_FAILED: "bypass.failed",
    STARTUP_QUEST_LIST_WAITING: "startup.quest_list_waiting",
    STARTUP_QUEST_LIST_ARRIVED: "startup.quest_list_arrived",
    STARTUP_QUEST_LIST_TIMEOUT: "startup.quest_list_timeout",
    CYCLE_STARTED: "cycle.started",
    CYCLE_PROCESSING: "cycle.processing",
    CYCLE_COMPLETED: "cycle.completed",
    CYCLE_FAILED: "cycle.failed",
    SYSTEM_ACCOUNT_CHANGED: "system.account_changed",
    SYSTEM_QUEST_ACCESS_SUSPENDED: "system.quest_access_suspended",
    SYSTEM_ENROLLMENT_BLOCKED: "system.enrollment_blocked",
    SYSTEM_QUEST_LIST_MISSING: "system.quest_list_missing",
    SYSTEM_RUN_SUMMARY: "system.run_summary",
    PATCHER_PRESENCE_RESTORED: "patcher.presence_restored",
    PATCHER_PRESENCE_RESTORE_FAILED: "patcher.presence_restore_failed"
  };
  var COMPANION_EVENT_CODE_STABILITY = Object.freeze({
    [COMPANION_EVENT_CODES.ENGINE_STARTED]: "stable",
    [COMPANION_EVENT_CODES.ENGINE_START_FAILED]: "stable",
    [COMPANION_EVENT_CODES.ENGINE_FAILED]: "stable",
    [COMPANION_EVENT_CODES.ENGINE_STOPPED]: "stable",
    [COMPANION_EVENT_CODES.QUEST_BLOCKED]: "stable",
    [COMPANION_EVENT_CODES.ENROLL_WAITING]: "stable",
    [COMPANION_EVENT_CODES.ENROLL_STARTED]: "stable",
    [COMPANION_EVENT_CODES.ENROLL_FAILED]: "stable",
    [COMPANION_EVENT_CODES.TASK_STARTED]: "stable",
    [COMPANION_EVENT_CODES.TASK_COMPLETED]: "stable",
    [COMPANION_EVENT_CODES.TASK_FAILED]: "stable",
    [COMPANION_EVENT_CODES.CLAIM_SUCCEEDED]: "stable",
    [COMPANION_EVENT_CODES.CLAIM_ACTION_REQUIRED]: "stable",
    [COMPANION_EVENT_CODES.CLAIM_FAILED]: "stable",
    [COMPANION_EVENT_CODES.NETWORK_RETRY]: "stable",
    [COMPANION_EVENT_CODES.NETWORK_FAILED]: "stable",
    [COMPANION_EVENT_CODES.HEARTBEAT_FAILURE]: "stable",
    [COMPANION_EVENT_CODES.HEARTBEAT_GIVE_UP]: "stable",
    [COMPANION_EVENT_CODES.ACHIEVEMENT_FALLBACK]: "stable",
    [COMPANION_EVENT_CODES.BYPASS_STARTED]: "stable",
    [COMPANION_EVENT_CODES.BYPASS_SUCCEEDED]: "stable",
    [COMPANION_EVENT_CODES.BYPASS_FAILED]: "stable",
    [COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_WAITING]: "provisional",
    [COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_ARRIVED]: "provisional",
    [COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_TIMEOUT]: "provisional",
    [COMPANION_EVENT_CODES.CYCLE_STARTED]: "provisional",
    [COMPANION_EVENT_CODES.CYCLE_PROCESSING]: "provisional",
    [COMPANION_EVENT_CODES.CYCLE_COMPLETED]: "provisional",
    [COMPANION_EVENT_CODES.CYCLE_FAILED]: "provisional",
    [COMPANION_EVENT_CODES.SYSTEM_ACCOUNT_CHANGED]: "provisional",
    [COMPANION_EVENT_CODES.SYSTEM_QUEST_ACCESS_SUSPENDED]: "provisional",
    [COMPANION_EVENT_CODES.SYSTEM_ENROLLMENT_BLOCKED]: "provisional",
    [COMPANION_EVENT_CODES.SYSTEM_QUEST_LIST_MISSING]: "provisional",
    [COMPANION_EVENT_CODES.SYSTEM_RUN_SUMMARY]: "provisional",
    [COMPANION_EVENT_CODES.PATCHER_PRESENCE_RESTORED]: "provisional",
    [COMPANION_EVENT_CODES.PATCHER_PRESENCE_RESTORE_FAILED]: "provisional"
  });
  var eventListeners = /* @__PURE__ */ new Set();
  var SECRET_PATTERNS = [
    // JSON/stringified error objects need their own forms because the quote after the key means
    // a plain `key: value` pattern never reaches the colon.
    [/(\[?\s*["']authorization["']\s*:\s*["'])(?:bearer\s+)?[^"']*(["'])/gi, "$1[REDACTED]$2"],
    [/(\[?\s*["'](?:access[_-]?token|auth[_-]?token|proxy[_-]?ticket|discord_proxy_ticket|cookie|oauth[_-]?code|auth[_-]?code|token|ticket)["']\s*:\s*["'])[^"']*(["'])/gi, "$1[REDACTED]$2"],
    [/(authorization\s*[:=]\s*)(?:bearer\s+)?[^\s,;]+/gi, "$1[REDACTED]"],
    [/(access[_-]?token|auth[_-]?token|proxy[_-]?ticket|discord_proxy_ticket|cookie|token|ticket)\s*[:=]\s*[^\s,;&]+/gi, "$1=[REDACTED]"],
    [/(oauth(?:[_\s-]?code)|auth(?:[_\s-]?code))\s*[:=]\s*[^\s,;&]+/gi, "$1=[REDACTED]"],
    [/([?&](?:code|auth_code|oauth_code|token|access_token|auth_token|ticket|proxy_ticket|discord_proxy_ticket)=)[^&#\s]+/gi, "$1[REDACTED]"]
  ];
  function sanitizeCompanionText(value) {
    let text = value;
    for (const [pattern, replacement] of SECRET_PATTERNS) text = text.replace(pattern, replacement);
    return text;
  }
  function finitePositiveInteger(value) {
    if (value == null || !Number.isFinite(value)) return null;
    const normalized = Math.floor(value);
    return normalized > 0 ? normalized : null;
  }
  function finiteHttpStatus(value) {
    const normalized = finitePositiveInteger(value);
    return normalized != null && normalized >= 100 && normalized <= 599 ? normalized : null;
  }
  function companionFailure(input) {
    const attempt = finitePositiveInteger(input.attempt);
    let maxAttempts = finitePositiveInteger(input.maxAttempts);
    if (attempt != null && maxAttempts != null && maxAttempts < attempt) maxAttempts = null;
    return Object.freeze({
      terminal: input.terminal,
      retryable: input.retryable,
      attempt,
      maxAttempts,
      httpStatus: finiteHttpStatus(input.httpStatus),
      upstreamCode: typeof input.upstreamCode === "string" ? sanitizeCompanionText(input.upstreamCode) : typeof input.upstreamCode === "number" ? input.upstreamCode : null,
      reason: typeof input.reason === "string" && input.reason.length > 0 ? sanitizeCompanionText(input.reason) : null
    });
  }
  function subscribeCompanionEvents(listener) {
    eventListeners.add(listener);
    let active = true;
    return () => {
      if (!active) return;
      active = false;
      eventListeners.delete(listener);
    };
  }
  function emitCompanionEvent(input) {
    const sourceFailure = input.failure ?? (input.code === COMPANION_EVENT_CODES.TASK_FAILED ? companionFailure({ terminal: true, retryable: false, reason: input.reason ?? null }) : void 0);
    const failure = sourceFailure ? companionFailure(sourceFailure) : void 0;
    const event = Object.freeze({
      ...input,
      message: sanitizeCompanionText(input.message),
      ...input.reason ? { reason: sanitizeCompanionText(input.reason) } : {},
      timestamp: Number.isFinite(input.timestamp) ? Number(input.timestamp) : Date.now(),
      ...failure ? { failure } : {}
    });
    const listeners = Array.from(eventListeners);
    queueMicrotask(() => {
      for (const listener of listeners) {
        try {
          listener(event);
        } catch (error) {
          console.error("[AscendQuests] Companion event listener threw:", error);
        }
      }
    });
  }

  // hooks.ts
  var onAchievementBypass = null;
  function setAchievementBypassHook(fn) {
    onAchievementBypass = fn;
  }
  function fireAchievementBypassChanged(value) {
    onAchievementBypass?.(value);
  }
  var onOrbQuestsOnly = null;
  function setOrbQuestsOnlyHook(fn) {
    onOrbQuestsOnly = fn;
  }
  function fireOrbQuestsOnlyChanged(value) {
    onOrbQuestsOnly?.(value);
  }
  var onWatchForEnrollments = null;
  function setWatchForEnrollmentsHook(fn) {
    onWatchForEnrollments = fn;
  }
  function fireWatchForEnrollmentsChanged(value) {
    onWatchForEnrollments?.(value);
  }

  // accountIdentity.ts
  function isConfirmedDifferentAccount(currentUserId, expectedUserId) {
    return currentUserId != null && currentUserId !== expectedUserId;
  }

  // settings.ts
  var settings = definePluginSettings({
    autoStart: {
      type: OptionType.BOOLEAN,
      description: "Start the engine automatically when the plugin loads. Otherwise use the /ascend start slash command.",
      default: false
    },
    autoEnroll: {
      type: OptionType.BOOLEAN,
      description: "Accept quests for you before running them. Turn it off to run only the quests you accepted yourself in Discord's Quests page: anything you haven't accepted is left untouched and listed as PENDING in /ascend status, and it starts on the next cycle the moment you accept it, without restarting the engine.",
      default: true
    },
    orbQuestsOnly: {
      type: OptionType.BOOLEAN,
      description: "Run only quests that pay Orbs. Every other quest is left alone for the run: not accepted, not started, and not counted as a failure. A quest counts when any of its rewards carries Orbs, not only the first one, since Discord can list an in-game item ahead of the Orbs. Quests already running when you turn this on are allowed to finish. Turning it off mid-run puts the quests it left out back in on the next cycle.",
      default: false,
      onChange: (value) => fireOrbQuestsOnlyChanged(value)
    },
    watchForEnrollments: {
      type: OptionType.BOOLEAN,
      description: "Watch Discord's quest list while the engine is idle and start it on its own when you accept a quest, instead of you running /ascend start. The engine can then start while you are away from the keyboard, which is a change in exposure under Discord's quest-automation enforcement rather than only a convenience: turning it on is your explicit consent to that. /ascend stop disarms the watcher until the next /ascend start, and disabling the plugin removes it entirely. Note it does not narrow what a run picks up: with auto-enroll also on, accepting one quest wakes the engine and it then enrolls you in every other available quest, so pair this with auto-enroll off if you want only the quests you accepted yourself.",
      default: false,
      onChange: (value) => fireWatchForEnrollmentsChanged(value)
    },
    achievementBypass: {
      type: OptionType.BOOLEAN,
      description: "Auto-complete ACHIEVEMENT_IN_ACTIVITY quests by OAuth-authorizing the quest's app on your account (scopes: identify, applications.commands, applications.entitlements), reporting progress to the activity backend, then revoking the grant right after. This automates your logged-in account and can put the WHOLE account at risk under Discord's quest-automation enforcement. Off by default: turning it on is your explicit consent. Turning it on mid-run puts back any quest that was skipped only because it was off.",
      default: false,
      onChange: (value) => fireAchievementBypassChanged(value)
    },
    tryToClaimReward: {
      type: OptionType.BOOLEAN,
      description: "Try to auto-claim rewards immediately on completion. May trigger a captcha, so disable it if you'd rather click CLAIM in Discord's Quests page manually.",
      default: false
    },
    hideActivity: {
      type: OptionType.BOOLEAN,
      description: "Suppress 'Playing ...' status from your friends list while game quests are running. Turns Discord's own 'Display current activity as a status message' off for the duration and restores it afterwards. The store spoof alone is what Discord builds the status from, so nothing less hides it. Takes effect immediately, including on a quest already in progress.",
      default: false
    },
    playSessionTail: {
      type: OptionType.SLIDER,
      description: "Minutes to keep a game quest's spoofed process running after the quest completes, picked at random between 40% and 100% of this value each time. Without it the fake session ends on the exact heartbeat that crossed the quest's requirement, so its length is always precisely the requirement, on every quest. Real play overshoots by a different amount every time, and r/DiscordQuests' suspension megathread reports that finishing at exactly the quest duration is among the patterns being flagged, though nobody outside Discord has measured what its detector actually weighs. Costs no extra requests: Discord ends the quest heartbeat itself the moment it sees the completion, so this only extends the 'Playing ...' presence. Set to 0 to drop the process immediately. Stop releases it at once either way.",
      markers: [0, 1, 2, 3, 5, 8],
      stickToMarkers: true,
      default: 2
    },
    gameConcurrency: {
      type: OptionType.SLIDER,
      description: "Games running at the same time. Quests of the same game share one play session and count once. Values above 1 risk detection, so keep it at 1 unless you know what you're doing. Read when a lane becomes active, so a change applies after that lane drains rather than to tasks already in flight.",
      markers: [1, 2, 3],
      stickToMarkers: true,
      default: 1
    },
    videoConcurrency: {
      type: OptionType.SLIDER,
      description: "Parallel video quests. Higher values finish faster but make more API calls. Read when a lane becomes active, so a change applies after that lane drains rather than to tasks already in flight.",
      markers: [1, 2, 3, 4],
      stickToMarkers: true,
      default: 2
    },
    playSound: {
      type: OptionType.BOOLEAN,
      description: "Play a soft tone after each quest completes and a 3-note arpeggio when the whole queue finishes. Useful when running with auto-claim off so you can come back to claim before the captcha times out.",
      default: false
    },
    verboseLogging: {
      type: OptionType.BOOLEAN,
      description: "Raise Ascend's debug messages to info level so they show in the console without switching it to Verbose (useful for troubleshooting Discord changes).",
      default: false
    }
  });

  // util.ts
  function debug(logger5, ...args) {
    if (settings.store.verboseLogging) logger5.info(...args);
    else logger5.debug(...args);
  }
  var sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  var rnd = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
  function sanitize(name) {
    return name.replace(/[^a-zA-Z0-9 ]/g, "").trim().replace(/\s+/g, " ");
  }
  function trafficMetadataSealed(questStore2, questId) {
    try {
      return questStore2?.getQuest?.(questId)?.trafficMetadataSealed ?? null;
    } catch {
      return null;
    }
  }

  // patcher.ts
  var logger2 = new Logger("AscendQuests");
  var GAME_DISPATCH = "RUNNING_GAMES_CHANGE";
  var RPC_DISPATCH = "LOCAL_ACTIVITY_UPDATE";
  var ShowCurrentGame = getUserSettingLazy("status", "showCurrentGame");
  var SUPPRESSION_KEY = "AscendQuests_suppressedPresence";
  async function repairSuppressedPresence() {
    try {
      if (!await get(SUPPRESSION_KEY)) return;
      await ShowCurrentGame.updateSetting(true);
      await del(SUPPRESSION_KEY);
      logger2.info("[Patcher] Previous session ended without restoring your Game Activity setting. Turned it back on.");
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.PATCHER_PRESENCE_RESTORED,
        category: "patcher",
        level: "info",
        message: "Ascend restored Discord's Game Activity setting after an unclean previous session."
      });
    } catch (e) {
      const reason = String(e?.message ?? e ?? "unknown error");
      logger2.warn(`[Patcher] Could not restore showCurrentGame from a previous session: ${reason}`);
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.PATCHER_PRESENCE_RESTORE_FAILED,
        category: "patcher",
        level: "warning",
        message: "Ascend could not restore Discord's Game Activity setting from the previous session.",
        reason
      });
    }
  }
  var PATCHED_METHODS = [
    "getRunningGames",
    "getGameForPID",
    "getVisibleGame",
    "getVisibleRunningGames",
    "getRunningDiscordApplicationIds",
    "getCandidateGames"
  ];
  var Patcher = class {
    constructor(stores3, hideActivity) {
      __publicField(this, "games", []);
      __publicField(this, "real", {});
      __publicField(this, "active", false);
      /** Read live, since the user can flip the setting while the engine is running. */
      __publicField(this, "hideActivity");
      /** Value of status.showCurrentGame before we forced it off; null = not suppressed. */
      __publicField(this, "savedShowCurrentGame", null);
      __publicField(this, "stores");
      this.stores = stores3;
      this.hideActivity = hideActivity;
      for (const name of PATCHED_METHODS) {
        if (typeof stores3.RunStore[name] === "function") this.real[name] = stores3.RunStore[name];
      }
      const absent = PATCHED_METHODS.filter((n) => !this.real[n]);
      if (absent.length) debug(logger2, `[Patcher] Store lacks ${absent.join(", ")}, not patching those.`);
    }
    toggle(on) {
      const S = this.stores.RunStore;
      const { real } = this;
      if (on && !this.active) {
        S.getRunningGames = () => [...real.getRunningGames.call(S), ...this.games];
        S.getGameForPID = (pid) => this.games.find((g) => g.pid === pid) || real.getGameForPID.call(S, pid);
        if (real.getVisibleGame) S.getVisibleGame = () => this.games[0] ?? real.getVisibleGame.call(S);
        if (real.getVisibleRunningGames) S.getVisibleRunningGames = () => [...real.getVisibleRunningGames.call(S), ...this.games];
        if (real.getCandidateGames) S.getCandidateGames = () => [...real.getCandidateGames.call(S), ...this.games];
        if (real.getRunningDiscordApplicationIds) {
          S.getRunningDiscordApplicationIds = () => {
            const ids = real.getRunningDiscordApplicationIds.call(S);
            const ours = this.games.map((g) => String(g.id));
            return ids instanceof Set ? /* @__PURE__ */ new Set([...ids, ...ours]) : [...ids ?? [], ...ours];
          };
        }
        this.active = true;
      } else if (!on && this.active) {
        for (const [name, fn] of Object.entries(real)) S[name] = fn;
        this.active = false;
      }
    }
    /**
     * Force status.showCurrentGame off while a fake game is up and hideActivity is on,
     * restore it once the last one goes away. Called on every add/remove, and directly by
     * the engine when the setting itself changes. Waiting for the next add/remove meant a
     * toggle during a game quest did nothing for up to 25 minutes, which reads as broken.
     * Idempotent: the savedShowCurrentGame guard makes a repeat call a no-op.
     */
    syncPresenceSuppression() {
      const shouldSuppress = this.hideActivity() && this.games.length > 0;
      if (shouldSuppress && this.savedShowCurrentGame === null) {
        try {
          this.savedShowCurrentGame = ShowCurrentGame.getSetting();
          if (this.savedShowCurrentGame) {
            set(SUPPRESSION_KEY, true).catch((e) => debug(logger2, `[Patcher] Could not record the suppression breadcrumb: ${e?.message}`));
            ShowCurrentGame.updateSetting(false).catch((e) => logger2.warn(`[Patcher] Could not turn showCurrentGame off, activity stays visible: ${e?.message}`));
          }
        } catch (e) {
          this.savedShowCurrentGame = null;
          logger2.warn(`[Patcher] status.showCurrentGame unavailable, cannot hide activity: ${e?.message}`);
        }
      } else if (!shouldSuppress && this.savedShowCurrentGame !== null) {
        const restore = this.savedShowCurrentGame;
        this.savedShowCurrentGame = null;
        if (restore) {
          try {
            ShowCurrentGame.updateSetting(true).then(() => del(SUPPRESSION_KEY)).catch((e) => logger2.error("[Patcher] Failed to restore showCurrentGame. Re-enable 'Display current activity as a status message' in Discord settings:", e));
          } catch (e) {
            logger2.error("[Patcher] Failed to restore showCurrentGame. Re-enable 'Display current activity as a status message' in Discord settings:", e);
          }
        } else {
          del(SUPPRESSION_KEY).catch(() => {
          });
        }
      }
    }
    add(g) {
      if (this.games.some((x) => x.pid === g.pid)) {
        this.dispatch([], []);
        return;
      }
      this.games.push(g);
      this.toggle(true);
      this.syncPresenceSuppression();
      this.dispatch([g], []);
      this.rpc(g);
    }
    remove(g) {
      const before = this.games.length;
      this.games = this.games.filter((x) => x.pid !== g.pid);
      if (this.games.length === before) return;
      this.dispatch([], [g]);
      this.syncPresenceSuppression();
      if (!this.games.length) {
        this.toggle(false);
        this.rpc(null);
      } else {
        this.rpc(this.games[0]);
      }
    }
    dispatch(added, removed) {
      try {
        this.stores.Dispatcher?.dispatch({
          type: GAME_DISPATCH,
          added,
          removed,
          games: this.stores.RunStore.getRunningGames()
        });
      } catch (e) {
        debug(logger2, `[Patcher] dispatch failed: ${e?.message}`);
      }
    }
    rpc(g) {
      if (this.hideActivity() && g) return;
      try {
        this.stores.Dispatcher?.dispatch({
          type: RPC_DISPATCH,
          socketId: null,
          pid: g ? g.pid : 9999,
          activity: g ? {
            application_id: g.id,
            name: g.name,
            type: 0,
            details: null,
            state: null,
            timestamps: { start: g.start },
            icon: g.icon,
            assets: null
          } : null
        });
      } catch (e) {
        debug(logger2, `[Patcher] rpc dispatch failed: ${e?.message}`);
      }
    }
    clean() {
      this.games = [];
      this.toggle(false);
      this.syncPresenceSuppression();
      this.rpc(null);
    }
  };

  // questRewards.ts
  function isPremiumFeatureModule(candidate) {
    try {
      return candidate != null && candidate[Symbol.toStringTag] !== "IntlMessagesProxy" && Object.hasOwn(candidate, "canUseMoreQuestOrbs") && Object.hasOwn(candidate, "canUseShopDiscounts") && typeof candidate.canUseMoreQuestOrbs === "function" && typeof candidate.canUseShopDiscounts === "function";
    } catch {
      return false;
    }
  }
  function finite(value) {
    return typeof value === "number" && Number.isFinite(value) && value > 0 ? value : 0;
  }
  function questOrbReward(config) {
    const rewards = config?.rewardsConfig?.rewards;
    if (!Array.isArray(rewards)) return null;
    let orbs = 0;
    let premiumOrbs = 0;
    for (const reward of rewards) {
      const base = finite(reward?.orbQuantity);
      if (!base) continue;
      orbs += base;
      premiumOrbs += finite(reward?.premiumOrbQuantity) || base;
    }
    return orbs > 0 ? { orbs, premiumOrbs } : null;
  }
  function totalOrbReward(rewards) {
    let orbs = 0;
    let premiumOrbs = 0;
    for (const reward of rewards) {
      if (!reward) continue;
      orbs += reward.orbs;
      premiumOrbs += reward.premiumOrbs;
    }
    return orbs > 0 ? { orbs, premiumOrbs } : null;
  }
  function formatOrbReward(reward, boosted) {
    if (!reward) return "";
    return `${boosted ? reward.premiumOrbs : reward.orbs} Orbs`;
  }
  function orbBalance(value) {
    return typeof value === "number" && Number.isInteger(value) && value >= 0 ? value : null;
  }
  function formatOrbBalance(balance) {
    return balance === null ? "" : `${balance} Orbs`;
  }

  // schedulerLane.ts
  var createSchedulerLane = ({ getLimit, isRunning, stagger, onError, onBegin = () => {
  }, onEnd = () => {
  } }) => {
    let pending = [];
    const executing = /* @__PURE__ */ new Set();
    let pumping = false;
    let closed = false;
    let limit = 1;
    let laneActive = false;
    function endLane() {
      if (!laneActive) return;
      laneActive = false;
      onEnd();
    }
    function close() {
      if (closed) return;
      closed = true;
      pending = [];
      endLane();
    }
    function busy() {
      return !closed && (pumping || pending.length > 0 || executing.size > 0);
    }
    function kick() {
      if (closed || !isRunning()) {
        close();
        return;
      }
      if (pumping) return;
      pending = pending.filter((task) => task.isActive());
      if (!pending.length || executing.size >= limit) {
        if (!busy()) endLane();
        return;
      }
      pumping = true;
      void pump().catch(onError).finally(() => {
        pumping = false;
        kick();
      });
    }
    async function pump() {
      while (!closed && isRunning() && pending.length && executing.size < limit) {
        const task = pending.shift();
        if (!task || !task.isActive()) continue;
        const work = Promise.resolve().then(() => {
          if (!closed && isRunning() && task.isActive()) return task.run();
        }).catch(onError).finally(() => {
          executing.delete(work);
          kick();
        });
        executing.add(work);
        await stagger();
      }
    }
    function submit(tasks) {
      if (closed || !isRunning()) {
        close();
        return;
      }
      for (const task of tasks) if (task.isActive()) pending.push(task);
      if (pending.length && !laneActive) {
        const configured = getLimit();
        limit = Number.isFinite(configured) ? Math.max(1, Math.floor(configured)) : 1;
        laneActive = true;
        onBegin(limit);
      }
      kick();
    }
    return { submit, busy, close };
  };

  // schedulerMetadata.ts
  function schedulerLaneForTaskType(taskType) {
    return taskType === "WATCH_VIDEO" ? "video" : "game";
  }
  function idleLane() {
    return { token: null, limit: null };
  }
  var SchedulerMetadata = class {
    constructor() {
      __publicField(this, "nextToken", 0);
      __publicField(this, "lanes", {
        game: idleLane(),
        video: idleLane()
      });
      __publicField(this, "listeners", /* @__PURE__ */ new Set());
      __publicField(this, "deliveryQueued", false);
    }
    beginLane(lane, limit) {
      const token = ++this.nextToken;
      this.lanes[lane] = { token, limit: Math.max(1, limit) };
      this.emit();
      return token;
    }
    endLane(lane, token) {
      if (this.lanes[lane].token !== token) return;
      this.lanes[lane] = idleLane();
      this.emit();
    }
    /** Invalidate every current batch token so a stale run cannot clear a replacement run. */
    clear() {
      const changed = this.lanes.game.token != null || this.lanes.video.token != null;
      this.lanes.game = idleLane();
      this.lanes.video = idleLane();
      if (changed) this.emit();
    }
    /** Publish a control-state transition only while at least one scheduler lane is live. */
    notify() {
      if (this.lanes.game.token == null && this.lanes.video.token == null) return;
      this.emit();
    }
    snapshot(tasks) {
      const game = { limit: this.lanes.game.limit, running: 0, waiting: 0 };
      const video = { limit: this.lanes.video.limit, running: 0, waiting: 0 };
      const quests = {};
      const slots = { game: /* @__PURE__ */ new Map(), video: /* @__PURE__ */ new Map() };
      for (const task of tasks) {
        if (!task.active || this.lanes[task.lane].token == null || quests[task.questId]) continue;
        const state = task.started ? "running" : "waiting";
        quests[task.questId] = Object.freeze({ lane: task.lane, state });
        const slot = task.slot ?? task.questId;
        slots[task.lane].set(slot, task.started || slots[task.lane].get(slot) === true);
      }
      for (const started of slots.game.values()) game[started ? "running" : "waiting"]++;
      for (const started of slots.video.values()) video[started ? "running" : "waiting"]++;
      return Object.freeze({
        lanes: Object.freeze({
          game: Object.freeze(game),
          video: Object.freeze(video)
        }),
        quests: Object.freeze(quests)
      });
    }
    subscribe(listener) {
      this.listeners.add(listener);
      let active = true;
      return () => {
        if (!active) return;
        active = false;
        this.listeners.delete(listener);
      };
    }
    emit() {
      if (this.deliveryQueued) return;
      this.deliveryQueued = true;
      queueMicrotask(() => {
        this.deliveryQueued = false;
        for (const listener of Array.from(this.listeners)) {
          try {
            listener();
          } catch (error) {
            console.error("[AscendQuests] Scheduler-state listener threw:", error);
          }
        }
      });
    }
  };
  var schedulerMetadata = new SchedulerMetadata();

  // taskControl.ts
  function waitForTaskDelay(ms, signal) {
    if (signal.aborted) return Promise.resolve(false);
    return new Promise((resolve) => {
      let settled = false;
      const finish = (completed) => {
        if (settled) return;
        settled = true;
        clearTimeout(timer);
        signal.removeEventListener("abort", onAbort);
        resolve(completed);
      };
      const onAbort = () => finish(false);
      const timer = setTimeout(() => finish(true), Math.max(0, ms));
      signal.addEventListener("abort", onAbort, { once: true });
    });
  }
  var TaskControl = class {
    constructor(questId, generation) {
      __publicField(this, "questId", questId);
      __publicField(this, "generation", generation);
      __publicField(this, "cleanups", /* @__PURE__ */ new Set());
      __publicField(this, "cancelled");
      __publicField(this, "controller", new AbortController());
      __publicField(this, "active", true);
      __publicField(this, "started", false);
      /** What holds this quest's lane slot: the quest itself, or the game session it shares. */
      __publicField(this, "slot", this);
      __publicField(this, "resolveCancelled");
      this.cancelled = new Promise((resolve) => {
        this.resolveCancelled = resolve;
      });
    }
    /** One-way cancellation. This is the only transition that resolves `cancelled`. */
    cancel() {
      if (!this.active) return false;
      this.active = false;
      this.controller.abort();
      this.resolveCancelled();
      return true;
    }
    /**
     * Normal task settlement also retires a generation and aborts any forgotten child signal,
     * but it must not masquerade as cancellation. Resolving `cancelled` here can win a worker's
     * Promise.race before a real task rejection propagates and silently turn an exception into
     * a successful cancellation.
     */
    retire() {
      if (!this.active) return false;
      this.active = false;
      this.controller.abort();
      return true;
    }
  };
  var TaskControlRegistry = class {
    constructor() {
      __publicField(this, "nextGeneration", 0);
      __publicField(this, "controls", /* @__PURE__ */ new Map());
      __publicField(this, "paused", /* @__PURE__ */ new Set());
      // A synchronous abort listener/cleanup can re-enter release. The old generation still
      // owns its reservation until the entire cancellation or retirement stack has unwound.
      __publicField(this, "retiring", /* @__PURE__ */ new Set());
      __publicField(this, "excluded", /* @__PURE__ */ new Set());
    }
    create(questId) {
      if (this.isExcluded(questId)) throw new Error(`Quest ${questId} is excluded`);
      if (this.controls.has(questId)) {
        throw new Error(`Quest ${questId} still has an unsettled task generation`);
      }
      const control = new TaskControl(questId, ++this.nextGeneration);
      this.controls.set(questId, control);
      return control;
    }
    get(questId) {
      return this.controls.get(questId);
    }
    markStarted(questId, generation) {
      const control = this.controls.get(questId);
      if (!control || control.generation !== generation || !control.active || control.started || this.isExcluded(questId)) return false;
      control.started = true;
      return true;
    }
    isActive(questId, generation) {
      const current = this.controls.get(questId);
      return current?.generation === generation && current.active && !this.isExcluded(questId);
    }
    signalFor(questId, generation) {
      const current = this.controls.get(questId);
      return current?.generation === generation ? current.controller.signal : null;
    }
    isExcluded(questId) {
      return this.excluded.has(questId);
    }
    /** Replace the entire exclusion policy before cancelling any work. Unlike Pause, exclusion
     * never modifies manual pause intent. Invalid input must not partially replace the policy. */
    replaceExcluded(ids, onCleanupError, canApply = () => true) {
      if (!Array.isArray(ids)) return null;
      const next = /* @__PURE__ */ new Set();
      try {
        for (const id of ids) {
          if (typeof id !== "string" || !id || id.trim() !== id) return null;
          next.add(id);
        }
      } catch {
        return null;
      }
      if (!canApply()) return null;
      if (next.size === this.excluded.size && [...next].every((id) => this.excluded.has(id))) return "unchanged";
      this.excluded = next;
      for (const id of next) {
        if (this.excluded !== next) break;
        const control = this.controls.get(id);
        if (!control?.active) continue;
        this.cancelControl(control, (error) => onCleanupError?.(id, error));
        if (!control.started && this.controls.get(id) === control) this.controls.delete(id);
      }
      return this.excluded === next ? "changed" : null;
    }
    clearExcluded() {
      this.excluded = /* @__PURE__ */ new Set();
    }
    isPaused(questId) {
      return this.paused.has(questId);
    }
    pausedIds() {
      return Array.from(this.paused);
    }
    clearPaused() {
      const removed = Array.from(this.paused);
      this.paused.clear();
      return removed;
    }
    addCleanup(questId, generation, cleanup) {
      const control = this.controls.get(questId);
      if (!control || control.generation !== generation || !control.active) return false;
      control.cleanups.add(cleanup);
      return true;
    }
    removeCleanup(questId, generation, cleanup) {
      const control = this.controls.get(questId);
      if (control?.generation === generation) control.cleanups.delete(cleanup);
    }
    waitForDelay(questId, generation, ms) {
      const control = this.controls.get(questId);
      if (!control || control.generation !== generation || !control.active) return Promise.resolve(false);
      return waitForTaskDelay(ms, control.controller.signal).then(
        (completed) => completed && this.isActive(questId, generation)
      );
    }
    /**
     * Record the user's latest pause intent even when there is no active generation to cancel.
     * This matters after Resume: an old generation may still be settling, or a queued generation
     * may already have been retired. A second Pause must still win immediately instead of forcing
     * the user to wait until the quest becomes RUNNING again.
     */
    pause(questId, onCleanupError) {
      const control = this.controls.get(questId);
      const wasPaused = this.paused.has(questId);
      if (wasPaused && !control?.active) return null;
      this.paused.add(questId);
      if (!control?.active) return { ran: 0, failed: 0 };
      const result = this.cancelControl(control, onCleanupError);
      if (!control.started && this.controls.get(questId) === control) {
        this.controls.delete(questId);
      }
      return result;
    }
    resume(questId) {
      return !this.isExcluded(questId) && this.paused.delete(questId);
    }
    pauseAll(shouldPause = () => true, onCleanupError) {
      let quests = 0;
      let ran = 0;
      let failed = 0;
      for (const questId of Array.from(this.controls.keys())) {
        if (!shouldPause(questId)) continue;
        const result = this.pause(questId, onCleanupError);
        if (!result) continue;
        quests++;
        ran += result.ran;
        failed += result.failed;
      }
      return { quests, cleanups: { ran, failed } };
    }
    resumeAll() {
      let count = 0;
      for (const id of this.pausedIds()) if (this.resume(id)) count++;
      return count;
    }
    /**
     * Global engine shutdown cancels every task without changing the user's paused set.
     * Started generations stay reserved until their underlying async work actually settles;
     * otherwise Stop -> Start could overlap a new quest generation with stale direct I/O or
     * compensating OAuth cleanup from the previous run.
     */
    cancelAll(onCleanupError) {
      let ran = 0;
      let failed = 0;
      for (const [questId, control] of Array.from(this.controls.entries())) {
        if (control.active) {
          const result = this.cancelControl(control, onCleanupError);
          ran += result.ran;
          failed += result.failed;
        }
        if (!control.started && !this.retiring.has(control) && this.controls.get(questId) === control) {
          this.controls.delete(questId);
        }
      }
      return { ran, failed };
    }
    /**
     * Retire a settled worker. Normal settlement deliberately does NOT resolve the cancellation
     * promise; otherwise a rejected worker can be mistaken for a successful cancellation by the
     * scheduler's Promise.race. Any forgotten cleanup is flushed defensively before deletion.
     */
    release(questId, generation, onCleanupError) {
      const control = this.controls.get(questId);
      if (!control || control.generation !== generation || this.retiring.has(control)) return { ran: 0, failed: 0 };
      this.retiring.add(control);
      try {
        control.retire();
        const result = this.runCleanups(control, onCleanupError);
        if (this.controls.get(questId) === control) this.controls.delete(questId);
        return result;
      } finally {
        this.retiring.delete(control);
      }
    }
    prunePaused(validQuestIds) {
      const removed = [];
      for (const questId of this.paused) {
        if (validQuestIds.has(questId)) continue;
        this.paused.delete(questId);
        removed.push(questId);
      }
      return removed;
    }
    cancelControl(control, onCleanupError) {
      if (this.retiring.has(control)) return { ran: 0, failed: 0 };
      this.retiring.add(control);
      try {
        control.cancel();
        return this.runCleanups(control, onCleanupError);
      } finally {
        this.retiring.delete(control);
      }
    }
    runCleanups(control, onCleanupError) {
      let ran = 0;
      let failed = 0;
      const cleanups = Array.from(control.cleanups);
      control.cleanups.clear();
      for (const cleanup of cleanups) {
        ran++;
        try {
          cleanup();
        } catch (error) {
          failed++;
          onCleanupError?.(error);
        }
      }
      return { ran, failed };
    }
  };

  // discordSays.ts
  function discordSaysResponseError(stage, response) {
    let body = response.body;
    if (typeof response.body === "string") {
      try {
        body = JSON.parse(response.body);
      } catch {
      }
    }
    let detail = null;
    if (body && typeof body === "object") {
      const value = body;
      if (typeof value.message === "string" && value.message.trim()) detail = value.message.trim();
      else if (typeof value.error === "string" && value.error.trim()) detail = value.error.trim();
    } else if (typeof body === "string" && body.trim()) {
      detail = body.trim().slice(0, 200);
    }
    const error = new Error(detail ?? `${stage} ${response.status}`);
    error.status = response.status;
    error.body = body;
    return error;
  }

  // gameSession.ts
  var createGameSession = ({ load, add, remove, tail, isRunning, onError }) => {
    const quests = /* @__PURE__ */ new Set();
    let game = null;
    let opening = null;
    let running = false;
    let endTail = () => {
    };
    let settle = () => {
    };
    const settled = new Promise((resolve) => {
      settle = resolve;
    });
    const needed = (except) => [...quests].some((quest) => quest !== except && quest.isActive());
    function open() {
      if (game) add(game);
      opening ?? (opening = load().then((loaded2) => {
        if (!isRunning() || !needed()) return null;
        game = loaded2;
        add(game);
        return game;
      }));
      return opening;
    }
    function leave(quest) {
      quests.delete(quest);
      if (!quests.size) settle();
      if (needed()) return;
      endTail();
      if (!game) return;
      const closing = game;
      game = null;
      remove(closing);
    }
    async function complete(quest) {
      if (needed(quest)) return leave(quest);
      const ms = game ? tail(game) : 0;
      if (ms > 0) await new Promise((resolve) => {
        const timer = setTimeout(resolve, ms);
        endTail = () => {
          clearTimeout(timer);
          resolve();
        };
      });
    }
    function start(quest) {
      const seat = { open, complete: () => complete(quest), leave: () => leave(quest) };
      void quest.run(seat).finally(() => leave(quest)).catch(onError);
    }
    function join(quest) {
      quests.add(quest);
      endTail();
      if (running) start(quest);
    }
    async function run() {
      running = true;
      quests.forEach((quest) => start(quest));
      await settled;
    }
    return { join, run, isActive: () => needed() };
  };

  // heartbeatWatchdog.ts
  var HeartbeatWatchdog = class {
    constructor(options) {
      __publicField(this, "options");
      __publicField(this, "timer", null);
      __publicField(this, "beatCount", 0);
      __publicField(this, "failedBeats", 0);
      __publicField(this, "consecutiveFailures", 0);
      __publicField(this, "lastFailure", null);
      __publicField(this, "settled", false);
      this.options = options;
    }
    /** Credited beats seen so far. */
    get beats() {
      return this.beatCount;
    }
    start() {
      this.arm();
    }
    /** A `QUESTS_SEND_HEARTBEAT_SUCCESS` for this quest. */
    beat() {
      if (this.settled) return;
      this.beatCount++;
      this.consecutiveFailures = 0;
      this.arm();
    }
    /** A `QUESTS_SEND_HEARTBEAT_FAILURE` for this quest, `why` already described. */
    fail(why) {
      if (this.settled) return;
      this.failedBeats++;
      this.consecutiveFailures++;
      this.lastFailure = why;
      const { questName, maxConsecutiveFailures } = this.options;
      if (this.consecutiveFailures >= maxConsecutiveFailures) {
        this.giveUp({
          message: `[Task] Discord's heartbeat for "${questName}" failed ${this.consecutiveFailures} times in a row: ${why}. Giving up rather than waiting out the watchdog.`,
          reason: `Discord could not report progress (${why})`
        });
        return;
      }
      this.options.onFailureNoted(
        `[Task] Discord's heartbeat for "${questName}" failed (${this.consecutiveFailures}/${maxConsecutiveFailures}): ${why}`
      );
      if (this.beatCount > 0) this.arm();
    }
    /** Detach: no verdict can follow, and no timer is left behind. */
    stop() {
      this.settled = true;
      this.disarm();
    }
    arm() {
      this.disarm();
      this.timer = this.options.setTimer(() => {
        this.timer = null;
        this.giveUp(this.silenceVerdict());
      }, this.options.graceMs);
    }
    disarm() {
      if (this.timer != null) this.options.clearTimer(this.timer);
      this.timer = null;
    }
    giveUp(verdict) {
      if (this.settled) return;
      this.settled = true;
      this.disarm();
      this.options.onGiveUp(verdict);
    }
    silenceVerdict() {
      const { questName } = this.options;
      const failed = this.failedBeats;
      const reason = failed > 0 ? `No heartbeat from Discord (${failed} failed beat(s))` : "No heartbeat from Discord";
      if (this.beatCount === 0) {
        return {
          message: failed > 0 ? `[Task] Discord never reported progress for "${questName}". All ${failed} heartbeat(s) it tried failed, the last one ${this.lastFailure}.` : `[Task] Discord never reported progress for "${questName}". It is not accepting the injected process on this client, so there is nothing to wait for.`,
          reason
        };
      }
      const what = failed > 0 ? `after ${this.beatCount} update(s) and ${failed} failed beat(s), the last one ${this.lastFailure}.` : `after ${this.beatCount} update(s).`;
      return {
        message: `[Task] Discord stopped reporting progress for "${questName}" ${what} Giving up instead of idling.`,
        reason
      };
    }
  };

  // oauthLifecycle.ts
  function accountState(currentAccountId, accountId) {
    if (currentAccountId == null) return "unknown";
    return currentAccountId === accountId ? "same" : "changed";
  }
  async function cleanupCreatedOAuthGrants(options) {
    const {
      accountId,
      appId,
      preGrantIds,
      getCurrentAccountId,
      listGrants,
      deleteGrant
    } = options;
    let deleted = 0;
    const stopForOwnership = () => {
      const state = accountState(getCurrentAccountId(), accountId);
      if (state === "same") return null;
      return {
        status: state === "changed" ? "account-changed" : "account-unavailable",
        deleted
      };
    };
    let ownership = stopForOwnership();
    if (ownership) return ownership;
    const listing = listGrants();
    const after2 = await listing;
    ownership = stopForOwnership();
    if (ownership) return ownership;
    const created = after2.filter(
      (grant) => grant.application?.id === appId && !preGrantIds.has(grant.id)
    );
    for (const grant of created) {
      ownership = stopForOwnership();
      if (ownership) return ownership;
      const deletion = deleteGrant(grant.id);
      await deletion;
      deleted++;
    }
    return { status: "cleaned", deleted };
  }

  // tasks.ts
  var logger3 = new Logger("AscendQuests");
  var Native = void 0;
  var HEARTBEAT_EVT = "QUESTS_SEND_HEARTBEAT_SUCCESS";
  var HEARTBEAT_FAIL_EVT = "QUESTS_SEND_HEARTBEAT_FAILURE";
  function heartbeatErrorDetails(payload) {
    const e = payload?.error ?? payload;
    const parts = [];
    const rawStatus = e?.status ?? e?.httpStatus;
    const status = Number.isFinite(rawStatus) ? Number(rawStatus) : null;
    if (status != null) parts.push(`HTTP ${status}`);
    const rawCode = e?.body?.code ?? e?.code;
    const upstreamCode = typeof rawCode === "string" || typeof rawCode === "number" ? rawCode : null;
    if (upstreamCode != null && upstreamCode !== status) parts.push(`code ${upstreamCode}`);
    const message = e?.body?.message ?? e?.message;
    if (message) parts.push(String(message));
    if (!parts.length) {
      try {
        parts.push(JSON.stringify(e).slice(0, 160));
      } catch {
        parts.push(String(e));
      }
    }
    return {
      text: parts.join(", ") || "no detail",
      status,
      upstreamCode,
      retryable: status == null || status === 408 || status === 429 || status >= 500
    };
  }
  function errorFailure(error, options) {
    const rawStatus = error?.status ?? error?.statusCode ?? error?.httpStatus;
    const rawCode = error?.body?.code ?? error?.code;
    const message = options.reason ?? error?.body?.message ?? error?.message ?? null;
    return companionFailure({
      terminal: options.terminal,
      retryable: options.retryable,
      attempt: options.attempt,
      maxAttempts: options.maxAttempts,
      httpStatus: Number.isFinite(rawStatus) ? Number(rawStatus) : null,
      upstreamCode: typeof rawCode === "string" || typeof rawCode === "number" ? rawCode : null,
      reason: message == null ? null : String(message)
    });
  }
  var MAX_TIME = 25 * 60 * 1e3;
  var HEARTBEAT_GRACE = 90 * 1e3;
  var MAX_TASK_FAILURES = 5;
  var BLACKLISTED_QUEST_ID = "1412491570820812933";
  var TaskRunner = class {
    constructor(stores3, traffic, patcher2, runtime, cb, lifecycle) {
      __publicField(this, "skipped", /* @__PURE__ */ new Set());
      __publicField(this, "consentSkipped", /* @__PURE__ */ new Set());
      /** Quests left out only because Orb-only was on, so turning it off can put them back. */
      __publicField(this, "orbFilterSkipped", /* @__PURE__ */ new Set());
      __publicField(this, "stores");
      __publicField(this, "traffic");
      __publicField(this, "patcher");
      __publicField(this, "runtime");
      __publicField(this, "cb");
      __publicField(this, "lifecycle");
      __publicField(this, "streamReal");
      __publicField(this, "streamSpoofs", /* @__PURE__ */ new Map());
      this.stores = stores3;
      this.traffic = traffic;
      this.patcher = patcher2;
      this.runtime = runtime;
      this.cb = cb;
      this.lifecycle = lifecycle;
      this.streamReal = stores3.StreamStore?.getStreamerActiveStreamMetadata;
    }
    isTaskActive(t) {
      if (!this.runtime.running) return false;
      if (t.generation == null || !this.lifecycle) return true;
      return this.lifecycle.isActive(t.id, t.generation);
    }
    /** Bind queue/backoff cancellation to the exact task generation, not a polling clock. */
    enqueue(t, url, body) {
      const signal = t.generation != null && this.lifecycle ? this.lifecycle.signalFor(t.id, t.generation) ?? void 0 : void 0;
      return this.traffic.enqueue(url, body, () => this.isTaskActive(t), signal);
    }
    addCleanup(t, cleanup) {
      if (t.generation != null && this.lifecycle) {
        return this.lifecycle.addCleanup(t.id, t.generation, cleanup);
      }
      this.runtime.cleanups.add(cleanup);
      return true;
    }
    removeCleanup(t, cleanup) {
      if (t.generation != null && this.lifecycle) {
        this.lifecycle.removeCleanup(t.id, t.generation, cleanup);
        return;
      }
      this.runtime.cleanups.delete(cleanup);
    }
    async wait(t, ms) {
      if (!this.isTaskActive(t)) return false;
      if (t.generation != null && this.lifecycle) {
        return this.lifecycle.waitForDelay(t.id, t.generation, ms);
      }
      await sleep(ms);
      return this.isTaskActive(t);
    }
    /**
     * How long a finished quest's spoofed process is held before it is dropped, in ms.
     *
     * A real play session does not end on the second the quest target is reached: the player
     * keeps the game open, or leaves it running and walks away, and the overshoot is different
     * every time. Ascend used to remove the process on the exact heartbeat that crossed the
     * target, which makes the session length a constant equal to the quest requirement, on
     * every quest, forever. That is a gap in the emulation rather than a feature anyone chose.
     *
     * The tail costs no quest traffic. Discord terminates its own heartbeat as soon as it sees
     * completedAt and sends the terminal beat itself, so what the tail extends is the presence
     * the account shows, and nothing else. It is cancellable: Stop drops the process at once.
     */
    tailFor(type, gameName) {
      const maxMinutes = Number(settings.store.playSessionTail ?? 0);
      if (!Number.isFinite(maxMinutes) || maxMinutes <= 0) return 0;
      const maxMs = Math.round(maxMinutes * 60 * 1e3);
      const tailMs = rnd(Math.round(maxMs * 0.4), maxMs);
      debug(logger3, `[Task] Holding ${type} "${gameName}" for ${Math.round(tailMs / 1e3)}s after completion.`);
      return tailMs;
    }
    syncStreamSpoof() {
      if (!this.stores.StreamStore) return;
      let latest;
      for (const spoof of this.streamSpoofs.values()) latest = spoof;
      if (!latest) {
        this.stores.StreamStore.getStreamerActiveStreamMetadata = this.streamReal;
        return;
      }
      const current = latest;
      this.stores.StreamStore.getStreamerActiveStreamMetadata = () => ({
        id: current.id,
        pid: current.pid,
        sourceName: current.sourceName
      });
    }
    emitTaskStarted(q, t, type) {
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.TASK_STARTED,
        category: "task",
        level: "info",
        message: `Started ${type} task for "${t.name}".`,
        questId: q.id,
        questName: t.name,
        taskType: type
      });
    }
    appIdFor(cfg, keyName, legacyAppId) {
      return taskForKey(cfg, keyName)?.applications?.[0]?.id ?? legacyAppId ?? null;
    }
    readProgress(userStatus, key) {
      const p = userStatus?.progress;
      const entry = p instanceof Map ? p.get(key) : p?.[key];
      return entry?.value ?? userStatus?.streamProgressSeconds ?? 0;
    }
    detectType(cfg, applicationId) {
      const entries = taskEntries(cfg?.tasks);
      const keys = entries.map(([key]) => key);
      const family = selectTaskFamily(keys);
      if (family) {
        const task = entries.find(([key]) => key === family.keyName)?.[1];
        return {
          type: family.type,
          keyName: family.keyName,
          target: task?.target ?? 0,
          appId: this.appIdFor(cfg, family.keyName, applicationId)
        };
      }
      if (isConsoleOnly(keys)) return null;
      if (applicationId && entries.length > 0) {
        return {
          type: "GAME",
          keyName: "PLAY_ON_DESKTOP",
          target: entries[0][1]?.target ?? 0,
          appId: applicationId
        };
      }
      return null;
    }
    async fetchGameData(appId, appName) {
      try {
        const res = await this.stores.API.get({ url: `/games?game_ids=${appId}` });
        const game = res?.body?.[0];
        const cleanName = sanitize(game?.name || appName);
        const { exeName, relPath } = pickExecutable(game?.executables, cleanName);
        return {
          name: game?.name || appName,
          icon: game?.icon_hash,
          exeName,
          cmdLine: `C:\\Program Files\\${relPath.replace(/\//g, "\\")}`,
          exePath: `c:/program files/${relPath.toLowerCase()}`,
          id: appId
        };
      } catch (e) {
        debug(logger3, `[Task] Game metadata fallback for ${appName}: ${e?.message ?? e}`);
        const cleanName = sanitize(appName);
        const safeExe = `${cleanName.replace(/\s+/g, "")}.exe`;
        return {
          name: appName,
          exeName: safeExe,
          cmdLine: `C:\\Program Files\\${cleanName}\\${safeExe}`,
          exePath: `c:/program files/${cleanName.toLowerCase()}/${safeExe}`,
          id: appId
        };
      }
    }
    /** The process Discord is shown while a quest of this game runs. */
    async createGame(appId, appName) {
      const gameData = await this.fetchGameData(appId, appName);
      const pid = rnd(2500, 12500) * 4;
      return {
        id: gameData.id,
        name: gameData.name,
        icon: gameData.icon,
        pid,
        pidPath: [pid],
        processName: gameData.name,
        start: Date.now(),
        exeName: gameData.exeName,
        exePath: gameData.exePath,
        cmdLine: gameData.cmdLine,
        executables: [{ os: "win32", name: gameData.exeName, is_launcher: false }],
        windowHandle: 0,
        fullscreenType: 0,
        overlay: true,
        sandboxed: false,
        hidden: false,
        isLauncher: false
      };
    }
    /** A play session of one game, for the scheduler to put that game's quests in. */
    createSession(appId, appName, isRunning) {
      return createGameSession({
        load: () => this.createGame(appId, appName),
        add: (game) => this.patcher.add(game),
        remove: (game) => this.patcher.remove(game),
        tail: (game) => this.tailFor("GAME", game.name),
        isRunning,
        onError: (error) => logger3.error("[Task] Worker rejected unexpectedly:", error)
      });
    }
    async claimReward(questId) {
      return this.stores.API.post({
        url: `/quests/${questId}/claim-reward`,
        body: {
          platform: 0,
          location: 11,
          is_targeted: false,
          metadata_sealed: null,
          traffic_metadata_sealed: trafficMetadataSealed(this.stores.QuestStore, questId)
        }
      });
    }
    failTask(q, t, reason, failure) {
      if (!this.isTaskActive(t)) return;
      this.cb.onProgress(q.id, { name: t.name, type: t.type, cur: 0, max: t.target, status: "FAILED", reason });
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.TASK_FAILED,
        category: "task",
        level: "error",
        message: `Task failed for "${t.name}".`,
        questId: q.id,
        questName: t.name,
        taskType: t.type,
        reason,
        ...failure ? { failure } : {}
      });
      logger3.error(`[Task] Aborted "${t.name}": ${reason}`);
      this.skipped.add(q.id);
      recordOutcome(this.runtime.outcomes, q.id, "failed");
    }
    async VIDEO(q, t, s) {
      if (!this.isTaskActive(t)) return;
      let cur = this.readProgress(s, t.keyName);
      let failCount = 0;
      this.cb.onProgress(q.id, { name: t.name, type: "WATCH_VIDEO", cur, max: t.target, status: "RUNNING" });
      if (!this.isTaskActive(t)) return;
      this.emitTaskStarted(q, t, "WATCH_VIDEO");
      const startTime = Date.now();
      while (cur < t.target && this.isTaskActive(t)) {
        const delayMs = rnd(7e3, 9500);
        if (!await this.wait(t, delayMs)) return;
        const elapsedSec = delayMs / 1e3 + (Math.random() * 0.02 - 0.01);
        cur += elapsedSec;
        const payloadTs = Number(Math.min(t.target, cur).toFixed(6));
        try {
          const r = await this.enqueue(t, `/quests/${q.id}/video-progress`, { timestamp: payloadTs });
          if (!this.isTaskActive(t)) return;
          const serverVal = r?.body?.progress?.[t.keyName]?.value ?? r?.body?.progress?.WATCH_VIDEO?.value;
          if (serverVal !== void 0 && serverVal > cur) cur = Math.min(t.target, serverVal);
          if (r?.body?.completed_at) break;
          failCount = 0;
        } catch (e) {
          if (!this.isTaskActive(t)) return;
          failCount++;
          if (e?.status && [400, 403, 404, 409, 410].includes(e.status)) {
            logger3.warn(`[Task] Video quest unavailable (HTTP ${e.status}). Skipping.`);
            return this.failTask(q, t, `Client Error ${e.status}`, errorFailure(e, {
              terminal: true,
              retryable: false,
              reason: `Client Error ${e.status}`
            }));
          }
          if (failCount >= MAX_TASK_FAILURES) {
            return this.failTask(q, t, "Too many network failures", errorFailure(e, {
              terminal: true,
              retryable: true,
              attempt: failCount,
              maxAttempts: MAX_TASK_FAILURES,
              reason: "Too many network failures"
            }));
          }
        }
        if (!this.isTaskActive(t)) return;
        this.cb.onProgress(q.id, { name: t.name, type: "WATCH_VIDEO", cur, max: t.target, status: "RUNNING" });
        if (Date.now() - startTime > MAX_TIME) return this.failTask(q, t, "Timeout exceeded");
      }
      if (this.isTaskActive(t)) await this.cb.onComplete(q, t);
    }
    async generic(q, t, type, fallbackKey, seat) {
      if (!this.isTaskActive(t)) return;
      const key = t.keyName || fallbackKey;
      const game = await (seat ? seat.open() : this.createGame(t.appId, t.name));
      if (!game || !this.isTaskActive(t)) return;
      return new Promise((resolve, reject) => {
        if (!this.isTaskActive(t)) {
          resolve();
          return;
        }
        let cleanupHook = () => {
        };
        let cleaned = false;
        let spoofReleased = false;
        let safetyTimer;
        let completionPending = false;
        const subscriptions = /* @__PURE__ */ new Map();
        const unsubscribe = (event, handler) => {
          try {
            this.stores.Dispatcher?.unsubscribe(event, handler);
          } catch (e) {
            debug(logger3, `[System] Dispatcher unsubscribe failed: ${e?.message}`);
          }
        };
        let watchdog = null;
        let heartbeatConsecutiveFailures = 0;
        let lastHeartbeatFailure = null;
        const stopWatching = () => {
          if (cleaned) return;
          cleaned = true;
          clearTimeout(safetyTimer);
          safetyTimer = void 0;
          watchdog?.stop();
          const acquired = [...subscriptions];
          subscriptions.clear();
          for (const [event, handler] of acquired) unsubscribe(event, handler);
        };
        const releaseSpoof = () => {
          if (spoofReleased) return;
          spoofReleased = true;
          try {
            cleanupHook();
          } catch (e) {
            debug(logger3, `[Task] Cleanup: ${e?.message}`);
          }
          this.removeCleanup(t, abort);
        };
        const finish = () => {
          stopWatching();
          releaseSpoof();
        };
        const abort = () => {
          finish();
          if (!completionPending) resolve();
        };
        if (type === "STREAM") {
          if (this.stores.StreamStore) {
            this.streamSpoofs.set(q.id, { id: game.id, pid: game.pid, sourceName: game.name });
            this.syncStreamSpoof();
          }
          cleanupHook = () => {
            if (!this.stores.StreamStore) return;
            this.streamSpoofs.delete(q.id);
            this.syncStreamSpoof();
          };
        } else {
          cleanupHook = () => seat?.leave();
        }
        if (!this.addCleanup(t, abort)) {
          abort();
          return;
        }
        let credited = this.readProgress(q.userStatus, key);
        this.cb.onProgress(q.id, { name: t.name, type, cur: credited, max: t.target, status: "RUNNING" });
        if (!this.isTaskActive(t)) {
          finish();
          resolve();
          return;
        }
        this.emitTaskStarted(q, t, type);
        logger3.info(`[Task] Started ${type}: ${game.name}`);
        const armSafetyTimer = () => {
          clearTimeout(safetyTimer);
          safetyTimer = setTimeout(() => {
            if (this.isTaskActive(t)) this.failTask(q, t, "No progress for 25 minutes");
            finish();
            resolve();
          }, MAX_TIME);
        };
        armSafetyTimer();
        watchdog = new HeartbeatWatchdog({
          questName: t.name,
          graceMs: HEARTBEAT_GRACE,
          maxConsecutiveFailures: MAX_TASK_FAILURES,
          setTimer: (fn, ms) => setTimeout(fn, ms),
          clearTimer: (id) => clearTimeout(id),
          onFailureNoted: (message) => debug(logger3, message),
          onGiveUp: (verdict) => {
            if (cleaned || !this.isTaskActive(t)) return;
            const latest = lastHeartbeatFailure;
            const failure = companionFailure({
              terminal: true,
              retryable: latest?.retryable ?? false,
              attempt: heartbeatConsecutiveFailures || null,
              maxAttempts: latest ? MAX_TASK_FAILURES : null,
              httpStatus: latest?.status,
              upstreamCode: latest?.upstreamCode,
              reason: verdict.reason
            });
            emitCompanionEvent({
              code: COMPANION_EVENT_CODES.HEARTBEAT_GIVE_UP,
              category: "network",
              level: "error",
              message: `Heartbeat reporting stopped for "${t.name}"; the task is giving up.`,
              questId: q.id,
              questName: t.name,
              taskType: type,
              reason: verdict.reason,
              failure
            });
            logger3.error(verdict.message);
            this.failTask(q, t, verdict.reason, failure);
            finish();
            resolve();
          }
        });
        watchdog.start();
        const check = (d) => {
          if (cleaned) return;
          if (!this.isTaskActive(t)) {
            abort();
            return;
          }
          if (d?.questId !== q.id) return;
          heartbeatConsecutiveFailures = 0;
          lastHeartbeatFailure = null;
          watchdog?.beat();
          const prog = this.readProgress(d.userStatus, key);
          if (prog > credited) {
            credited = prog;
            armSafetyTimer();
          }
          this.cb.onProgress(q.id, { name: t.name, type, cur: prog, max: t.target, status: "RUNNING" });
          if (cleaned) return;
          if (prog >= t.target) {
            stopWatching();
            if (!this.isTaskActive(t)) {
              abort();
              return;
            }
            completionPending = true;
            void (async () => {
              try {
                await this.cb.onComplete(q, t);
                if (this.isTaskActive(t)) await (seat ? seat.complete() : this.wait(t, this.tailFor(type, game.name)));
                resolve();
              } catch (error) {
                reject(error);
              } finally {
                completionPending = false;
                releaseSpoof();
              }
            })();
          }
        };
        const onFail = (d) => {
          if (cleaned) return;
          if (!this.isTaskActive(t)) {
            abort();
            return;
          }
          if (d?.questId !== q.id) return;
          const details = heartbeatErrorDetails(d);
          heartbeatConsecutiveFailures++;
          lastHeartbeatFailure = details;
          watchdog?.fail(details.text);
          if (heartbeatConsecutiveFailures >= MAX_TASK_FAILURES || cleaned || !this.isTaskActive(t)) return;
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.HEARTBEAT_FAILURE,
            category: "network",
            level: "warning",
            message: `Discord heartbeat attempt failed for "${t.name}"; Ascend is still waiting for the next heartbeat.`,
            questId: q.id,
            questName: t.name,
            taskType: type,
            failure: companionFailure({
              terminal: false,
              retryable: details.retryable,
              attempt: heartbeatConsecutiveFailures,
              maxAttempts: MAX_TASK_FAILURES,
              httpStatus: details.status,
              upstreamCode: details.upstreamCode,
              reason: details.text
            })
          });
        };
        const subscribe = (event, handler) => {
          if (cleaned || !this.isTaskActive(t)) return;
          subscriptions.set(event, handler);
          try {
            this.stores.Dispatcher?.subscribe(event, handler);
          } finally {
            if (cleaned) unsubscribe(event, handler);
          }
        };
        try {
          subscribe(HEARTBEAT_EVT, check);
          subscribe(HEARTBEAT_FAIL_EVT, onFail);
          if (!this.isTaskActive(t)) abort();
        } catch (e) {
          if (this.isTaskActive(t)) this.failTask(q, t, `Heartbeat subscription failed: ${e?.message ?? e}`);
          abort();
        }
      });
    }
    GAME(q, t, seat) {
      return this.generic(q, t, "GAME", "PLAY_ON_DESKTOP", seat);
    }
    STREAM(q, t) {
      return this.generic(q, t, "STREAM", "STREAM_ON_DESKTOP");
    }
    async ACTIVITY(q, t) {
      if (!this.isTaskActive(t)) return;
      const key = this.streamKey();
      if (!key) return this.failTask(q, t, "No voice channel found");
      const beat2 = { stream_key: key, application_id: String(t.appId || ""), terminal: false };
      let cur = this.readProgress(q.userStatus, t.keyName);
      let failCount = 0;
      let stalledBeats = 0;
      this.cb.onProgress(q.id, { name: t.name, type: "ACTIVITY", cur, max: t.target, status: "RUNNING" });
      if (!this.isTaskActive(t)) return;
      this.emitTaskStarted(q, t, "ACTIVITY");
      const startTime = Date.now();
      while (cur < t.target && this.isTaskActive(t)) {
        try {
          const r = await this.enqueue(t, `/quests/${q.id}/heartbeat`, beat2);
          if (!this.isTaskActive(t)) return;
          const reported = r?.body?.progress?.[t.keyName]?.value ?? r?.body?.progress?.PLAY_ACTIVITY?.value;
          if (typeof reported === "number") {
            cur = reported;
            stalledBeats = 0;
          } else if (++stalledBeats >= MAX_TASK_FAILURES) return this.failTask(q, t, "Discord credited no progress");
          this.cb.onProgress(q.id, { name: t.name, type: "ACTIVITY", cur, max: t.target, status: "RUNNING" });
          failCount = 0;
          if (cur >= t.target) {
            try {
              await this.enqueue(t, `/quests/${q.id}/heartbeat`, { ...beat2, terminal: true });
            } catch (e) {
              if (this.isTaskActive(t)) debug(logger3, `[Task] Final ACTIVITY heartbeat failed: ${e?.message}`);
            }
            break;
          }
        } catch (e) {
          if (!this.isTaskActive(t)) return;
          failCount++;
          if (e?.status && [400, 403, 404, 409, 410].includes(e.status)) {
            logger3.warn(`[Task] Activity quest unavailable (HTTP ${e.status}). Skipping.`);
            return this.failTask(q, t, `Client Error ${e.status}`, errorFailure(e, {
              terminal: true,
              retryable: false,
              reason: `Client Error ${e.status}`
            }));
          }
          if (failCount >= MAX_TASK_FAILURES) {
            return this.failTask(q, t, "Too many network failures", errorFailure(e, {
              terminal: true,
              retryable: true,
              attempt: failCount,
              maxAttempts: MAX_TASK_FAILURES,
              reason: "Too many network failures"
            }));
          }
        }
        if (!this.isTaskActive(t)) return;
        if (Date.now() - startTime > MAX_TIME) return this.failTask(q, t, "Timeout exceeded");
        if (!await this.wait(t, rnd(19e3, 22e3))) return;
      }
      if (this.isTaskActive(t) && cur >= t.target) await this.cb.onComplete(q, t);
    }
    async bypassAchievement(q, t, fallback) {
      let reason = null;
      if (!this.isTaskActive(t)) return { ok: false, reason };
      if (!settings.store.achievementBypass) {
        reason = "Achievement bypass is off in settings";
        logger3.info(`[Bypass] Achievement OAuth bypass is off in settings; skipping "${t.name}". Enable it in AscendQuests settings if you want it.`);
        return { ok: false, reason, disabled: true };
      }
      if (fallback) {
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.ACHIEVEMENT_FALLBACK,
          category: "achievement",
          level: fallback.level,
          message: fallback.message,
          questId: q.id,
          questName: t.name,
          taskType: t.type,
          ...fallback.reason ? { reason: fallback.reason } : {},
          ...fallback.failure ? { failure: fallback.failure } : {}
        });
      }
      const accountId = t.accountId ?? null;
      if (!accountId) {
        reason = "this task has no confirmed Discord account owner, so Ascend refused to create an OAuth grant";
        logger3.warn(`[Bypass] ${reason}.`);
        return { ok: false, reason };
      }
      const getCurrentAccountId = () => {
        try {
          return this.stores.UserStore?.getCurrentUser?.()?.id ?? null;
        } catch {
          return null;
        }
      };
      const requireConfirmedOwner = (stage, retryIfUnknown) => {
        const currentAccountId = getCurrentAccountId();
        if (currentAccountId === accountId) return null;
        reason = currentAccountId == null ? `Discord account identity is temporarily unavailable ${stage}, so Ascend refused to touch OAuth state` : `the Discord account changed ${stage}, so Ascend stopped the OAuth flow`;
        logger3.warn(`[Bypass] ${reason}.`);
        return { ok: false, reason, retryLater: currentAccountId == null && retryIfUnknown };
      };
      const appId = String(t.appId || q.config?.application?.id || "");
      if (!appId) {
        reason = "this quest carries no application id, so there is nothing to authorize against";
        const failure = companionFailure({ terminal: true, retryable: false, reason });
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_FAILED,
          category: "bypass",
          level: "warning",
          message: `Discord Says bypass could not start for "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type,
          reason,
          failure
        });
        return { ok: false, reason, failure };
      }
      if (!/^\d+$/.test(appId)) {
        reason = `the quest's application id ("${appId}") is not numeric, so it was refused before any request went out`;
        const failure = companionFailure({ terminal: true, retryable: false, reason });
        logger3.warn(`[Bypass] Refusing non-numeric appId "${appId}".`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_FAILED,
          category: "bypass",
          level: "warning",
          message: `Discord Says bypass refused invalid application metadata for "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type,
          reason,
          failure
        });
        return { ok: false, reason, failure };
      }
      const beforeSnapshotOwner = requireConfirmedOwner("before the grant snapshot", true);
      if (beforeSnapshotOwner) return beforeSnapshotOwner;
      let preGrantIds;
      try {
        const before = await this.stores.API.get({ url: "/oauth2/tokens" });
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const afterSnapshotOwner = requireConfirmedOwner("after the grant snapshot", true);
        if (afterSnapshotOwner) return afterSnapshotOwner;
        preGrantIds = new Set((before?.body || []).filter((tk) => tk.application?.id === appId).map((tk) => tk.id));
      } catch (e) {
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const snapshotFailureOwner = requireConfirmedOwner("after the grant snapshot failed", true);
        if (snapshotFailureOwner) return snapshotFailureOwner;
        reason = "Ascend could not snapshot existing OAuth grants, so the bypass was aborted before authorization";
        const failure = errorFailure(e, { terminal: true, retryable: false, reason });
        logger3.warn(`[Bypass] Couldn't snapshot existing grants; aborting so we never leave an un-revocable authorization: ${e?.message}`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_FAILED,
          category: "bypass",
          level: "warning",
          message: `Discord Says bypass stopped before authorization for "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type,
          reason,
          failure
        });
        return { ok: false, reason, failure };
      }
      let authorizationStarted = false;
      try {
        if (!this.isTaskActive(t)) return { ok: false, reason };
        if (!settings.store.achievementBypass) {
          reason = "Achievement bypass is off in settings";
          logger3.info(`[Bypass] Achievement OAuth bypass was disabled before authorization; not authorizing "${t.name}".`);
          return { ok: false, reason, disabled: true };
        }
        const beforeAuthorizeOwner = requireConfirmedOwner("before authorization", true);
        if (beforeAuthorizeOwner) return beforeAuthorizeOwner;
        logger3.info(`[Bypass] Trying Discord Says auth flow for "${t.name}"...`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_STARTED,
          category: "bypass",
          level: "info",
          message: `Discord Says bypass started for "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type
        });
        const authRequest = this.stores.API.post({
          url: "/oauth2/authorize",
          query: {
            response_type: "code",
            client_id: appId,
            scope: "identify applications.commands applications.entitlements"
          },
          body: {
            permissions: "0",
            authorize: true,
            integration_type: 1,
            location_context: { guild_id: "10000", channel_id: "10000", channel_type: 1e4 }
          }
        });
        authorizationStarted = true;
        const authRes = await authRequest;
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const location = authRes?.body?.location;
        if (!location) throw new Error("no location in /oauth2/authorize response");
        const authCode = new URL(location).searchParams.get("code");
        if (!authCode) throw new Error("no code in authorize location");
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const ticketRes = await this.stores.API.post({ url: `/applications/${appId}/proxy-tickets`, body: {} });
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const proxyTicket = ticketRes?.body?.ticket;
        if (!proxyTicket) throw new Error("no proxy ticket");
        const referrer = `https://${appId}.discordsays.com/?instance_id=example-cl-instance&platform=desktop&discord_proxy_ticket=${encodeURIComponent(proxyTicket)}`;
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const dsAuthRes = await Native.discordsaysAuthorize({ appId, questId: q.id, authCode, referrer });
        if (!this.isTaskActive(t)) return { ok: false, reason };
        if (!dsAuthRes.ok) {
          throw discordSaysResponseError("discordsays authorize", dsAuthRes);
        }
        let dsToken;
        try {
          dsToken = JSON.parse(dsAuthRes.body).token;
        } catch {
          throw new Error("discordsays returned non-JSON: " + String(dsAuthRes.body).slice(0, 120));
        }
        if (!dsToken) throw new Error("no discordsays token");
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const progRes = await Native.discordsaysProgress({ appId, questId: q.id, token: dsToken, target: t.target, referrer });
        if (!this.isTaskActive(t)) return { ok: false, reason };
        if (!progRes.ok) {
          throw discordSaysResponseError("discordsays progress", progRes);
        }
        logger3.info(`[Bypass] Success. "${t.name}" completed via Discord Says.`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_SUCCEEDED,
          category: "bypass",
          level: "success",
          message: `Discord Says bypass completed "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type
        });
        return { ok: true, reason: null };
      } catch (e) {
        if (!this.isTaskActive(t)) return { ok: false, reason };
        const code = e?.body?.code ?? e?.code;
        if (code === 50165) {
          reason = "the activity is age-gated or delisted, so Discord refuses the proxy ticket on this account";
          const failure2 = errorFailure(e, { terminal: true, retryable: false, reason });
          logger3.warn(`[Bypass] "${t.name}" can't be launched (age-gated or delisted). Discord blocks the proxy ticket, so there is nothing we can do.`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.BYPASS_FAILED,
            category: "bypass",
            level: "warning",
            message: `Discord Says bypass is unavailable for "${t.name}" on this account.`,
            questId: q.id,
            questName: t.name,
            taskType: t.type,
            reason,
            failure: failure2
          });
          return { ok: false, reason, failure: failure2 };
        }
        const parts = [];
        if (e?.status) parts.push(`HTTP ${e.status}`);
        if (code) parts.push(`code ${code}`);
        if (e?.body?.message) parts.push(e.body.message);
        else if (e?.message) parts.push(e.message);
        else if (typeof e === "string") parts.push(e);
        else if (e) {
          try {
            parts.push(JSON.stringify(e).slice(0, 200));
          } catch {
            parts.push(String(e));
          }
        }
        reason = `the Discord Says bypass failed (${parts.join(", ") || "unknown error"})`;
        const failure = errorFailure(e, {
          terminal: true,
          retryable: e?.status === 408 || e?.status === 429 || e?.status >= 500,
          reason
        });
        logger3.warn(`[Bypass] Failed: ${parts.join(", ") || "unknown"}`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.BYPASS_FAILED,
          category: "bypass",
          level: "warning",
          message: `Discord Says bypass failed for "${t.name}".`,
          questId: q.id,
          questName: t.name,
          taskType: t.type,
          reason,
          failure
        });
        return { ok: false, reason, failure };
      } finally {
        if (!preGrantIds) {
          logger3.warn(`[Bypass] OAuth cleanup for "${t.name}" had no pre-authorization grant snapshot; nothing was revoked.`);
        } else if (authorizationStarted) {
          try {
            const cleanup = await cleanupCreatedOAuthGrants({
              accountId,
              appId,
              preGrantIds,
              getCurrentAccountId,
              listGrants: async () => {
                const after2 = await this.stores.API.get({ url: "/oauth2/tokens" });
                return after2?.body || [];
              },
              deleteGrant: async (id) => {
                await this.stores.API.del({ url: `/oauth2/tokens/${id}` });
              }
            });
            if (cleanup.status === "account-changed") {
              logger3.warn(`[Bypass] Account changed while cleaning up "${t.name}"; stopped OAuth grant cleanup rather than touching the new account.`);
            } else if (cleanup.status === "account-unavailable") {
              logger3.warn(`[Bypass] Account identity was unavailable while cleaning up "${t.name}"; stopped OAuth grant cleanup rather than touching unconfirmed OAuth state.`);
            }
          } catch (e) {
            debug(logger3, `[Bypass] Deauthorize cleanup non-fatal: ${e?.message}`);
          }
        }
      }
    }
    async ACHIEVEMENT(q, t) {
      if (!this.isTaskActive(t)) return;
      let cur = this.readProgress(q.userStatus, t.keyName);
      this.cb.onProgress(q.id, { name: t.name, type: "ACHIEVEMENT", cur, max: t.target, status: "RUNNING" });
      if (!this.isTaskActive(t)) return;
      this.emitTaskStarted(q, t, "ACHIEVEMENT");
      let fallback;
      const key = this.streamKey();
      if (key) {
        const beat2 = { stream_key: key, application_id: String(t.appId || ""), terminal: false };
        let failCount = 0;
        logger3.info(`[Task] Attempting heartbeat spoofing for "${t.name}"...`);
        while (cur < t.target && this.isTaskActive(t)) {
          try {
            const r = await this.enqueue(t, `/quests/${q.id}/heartbeat`, beat2);
            if (!this.isTaskActive(t)) return;
            cur = r?.body?.progress?.[t.keyName]?.value ?? r?.body?.progress?.ACHIEVEMENT_IN_ACTIVITY?.value ?? cur;
            this.cb.onProgress(q.id, { name: t.name, type: "ACHIEVEMENT", cur, max: t.target, status: "RUNNING" });
            failCount = 0;
            if (cur >= t.target) {
              try {
                await this.enqueue(t, `/quests/${q.id}/heartbeat`, { ...beat2, terminal: true });
              } catch {
                if (!this.isTaskActive(t)) return;
              }
              break;
            }
          } catch (e) {
            if (!this.isTaskActive(t)) return;
            failCount++;
            if (e?.status && [400, 403, 404, 409, 410].includes(e.status)) {
              logger3.warn(`[Achievement] Heartbeat rejected (HTTP ${e.status}).`);
              fallback = {
                level: "warning",
                message: `Achievement heartbeat was rejected for "${t.name}"; Ascend will try the Discord Says bypass.`,
                failure: errorFailure(e, {
                  terminal: false,
                  retryable: false,
                  attempt: failCount,
                  maxAttempts: failCount,
                  reason: `Heartbeat rejected (HTTP ${e.status})`
                })
              };
              break;
            }
            if (failCount >= MAX_TASK_FAILURES) {
              logger3.warn("[Achievement] Too many heartbeat failures.");
              fallback = {
                level: "warning",
                message: `Achievement heartbeat retries were exhausted for "${t.name}"; Ascend will try the Discord Says bypass.`,
                failure: errorFailure(e, {
                  terminal: false,
                  retryable: true,
                  attempt: failCount,
                  maxAttempts: MAX_TASK_FAILURES,
                  reason: "Achievement heartbeat attempts exhausted"
                })
              };
              break;
            }
          }
          if (!await this.wait(t, rnd(19e3, 22e3))) return;
        }
        if (cur >= t.target && this.isTaskActive(t)) return this.cb.onComplete(q, t);
      } else {
        fallback = {
          level: "info",
          message: `No voice-channel stream key was available for "${t.name}"; Ascend will try the Discord Says bypass.`,
          reason: "No voice channel stream key available for the heartbeat path"
        };
      }
      if (!this.isTaskActive(t)) return;
      const bypass = await this.bypassAchievement(q, t, fallback);
      if (!this.isTaskActive(t)) return;
      if (bypass.ok) return this.cb.onComplete(q, t);
      if (bypass.disabled) {
        this.consentSkipped.add(q.id);
        return this.failTask(q, t, bypass.reason ?? "Achievement bypass is off in settings");
      }
      if (bypass.retryLater) {
        this.cb.onProgress(q.id, {
          name: t.name,
          type: t.type,
          cur,
          max: t.target,
          status: "QUEUE",
          reason: bypass.reason
        });
        logger3.info(`[Task] Deferring "${t.name}" until Discord reports the current account again.`);
        return;
      }
      logger3.warn(`[Task] Skipping "${t.name}". No auto-completion path worked (heartbeat rejected, bypass blocked). Likely age-gated/delisted on your account.`);
      return this.failTask(q, t, bypass.reason ?? "no auto-completion path worked", bypass.failure);
    }
    retryConsentSkipped() {
      let restored = 0;
      for (const id of this.consentSkipped) {
        if (!this.skipped.delete(id)) continue;
        this.runtime.outcomes.delete(id);
        restored++;
      }
      this.consentSkipped.clear();
      return restored;
    }
    /** The Orb-only counterpart of retryConsentSkipped, for when the setting is turned off. */
    retryOrbFilterSkipped() {
      let restored = 0;
      for (const id of this.orbFilterSkipped) {
        if (!this.skipped.delete(id)) continue;
        this.runtime.outcomes.delete(id);
        restored++;
      }
      this.orbFilterSkipped.clear();
      return restored;
    }
    streamKey() {
      try {
        const ownerId = this.stores.UserStore?.getCurrentUser?.()?.id;
        if (!ownerId) return null;
        const dmChan = this.stores.ChanStore?.getSortedPrivateChannels()?.[0]?.id;
        if (dmChan) return `call:${dmChan}:${ownerId}`;
        const guilds = this.stores.GuildChanStore?.getAllGuilds() ?? {};
        for (const g of Object.values(guilds)) {
          const voiceChan = g?.VOCAL?.[0]?.channel;
          if (voiceChan?.id) {
            const guildId = voiceChan.guild_id ?? g?.id;
            if (guildId) return `guild:${guildId}:${voiceChan.id}:${ownerId}`;
          }
        }
        return null;
      } catch (e) {
        debug(logger3, `[Task] Stream key lookup error: ${e?.message}`);
        return null;
      }
    }
    activeQuests(quests) {
      return quests.filter(
        (q) => !q.userStatus?.completedAt && !isQuestExpired(this.stores.QuestStore, q) && q.id !== BLACKLISTED_QUEST_ID && !this.skipped.has(q.id)
      );
    }
  };

  // traffic.ts
  var sleep2 = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
  var rnd2 = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
  var RETRYABLE = /* @__PURE__ */ new Set([429, 500, 502, 503, 504, 408]);
  var CLIENT_ERRORS = /* @__PURE__ */ new Set([400, 403, 404, 409, 410]);
  var MAX_RETRIES = 3;
  var MAX_ATTEMPTS = MAX_RETRIES + 1;
  function classify(error) {
    const status = error?.status ?? error?.statusCode;
    const rawCode = error?.body?.code ?? error?.code;
    return {
      isRetryable: RETRYABLE.has(status),
      isClientError: CLIENT_ERRORS.has(status),
      status,
      upstreamCode: typeof rawCode === "string" || typeof rawCode === "number" ? rawCode : null,
      message: error?.message ?? error?.body?.message ?? `HTTP ${status ?? "UNKNOWN"}`
    };
  }
  function cancelledError() {
    const error = new Error("Task cancelled");
    error.name = "AbortError";
    return error;
  }
  function questIdFromUrl(url) {
    return url.match(/^\/quests\/(\d+)(?:\/|$)/)?.[1];
  }
  function emitNetworkRetry(req, err) {
    const actualAttempt = req.attempts + 1;
    const statusText = err.status != null ? ` after HTTP ${err.status}` : "";
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.NETWORK_RETRY,
      category: "network",
      level: "warning",
      message: `Quest request attempt ${actualAttempt} failed${statusText}; Ascend will retry.`,
      questId: questIdFromUrl(req.url),
      failure: companionFailure({
        terminal: false,
        retryable: true,
        attempt: actualAttempt,
        maxAttempts: MAX_ATTEMPTS,
        httpStatus: err.status,
        upstreamCode: err.upstreamCode,
        reason: err.message
      })
    });
  }
  function emitNetworkFailure(req, err) {
    const actualAttempt = req.attempts + 1;
    const exhaustedRetry = err.isRetryable && req.attempts >= MAX_RETRIES;
    const statusText = err.status != null ? ` (HTTP ${err.status})` : "";
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.NETWORK_FAILED,
      category: "network",
      level: exhaustedRetry || !err.isClientError ? "error" : "warning",
      message: exhaustedRetry ? `Quest request failed after ${actualAttempt} attempts${statusText}.` : `Quest request failed${statusText}.`,
      questId: questIdFromUrl(req.url),
      failure: companionFailure({
        // This is terminal for this queued HTTP operation. The owning task may still choose a
        // fallback (for example ACHIEVEMENT heartbeat -> OAuth bypass), which is represented
        // separately by the task-level events rather than hidden in this request event.
        terminal: true,
        retryable: err.isRetryable,
        attempt: actualAttempt,
        // A non-retryable response may terminate a request after earlier retryable failures.
        // In that case the effective operation budget ended on this actual attempt; never
        // publish an impossible pair such as attempt=2,maxAttempts=1.
        maxAttempts: err.isRetryable ? MAX_ATTEMPTS : actualAttempt,
        httpStatus: err.status,
        upstreamCode: err.upstreamCode,
        reason: err.message
      })
    });
  }
  function isSkippableQuest(error) {
    const status = error?.status;
    return status === 404 || status === 403 || status === 410;
  }
  var Traffic = class {
    constructor(API, isRunning, log) {
      __publicField(this, "queue", []);
      __publicField(this, "processing", false);
      __publicField(this, "API");
      __publicField(this, "isRunning");
      __publicField(this, "log");
      this.API = API;
      this.isRunning = isRunning;
      this.log = log;
    }
    enqueue(url, body, isActive = () => true, signal) {
      if (!this.isRunning()) return Promise.reject(new Error("Stopped"));
      if (!isActive() || signal?.aborted) return Promise.reject(cancelledError());
      return new Promise((resolve, reject) => {
        const req = {
          url,
          body,
          resolve,
          reject,
          attempts: 0,
          isActive,
          signal,
          phase: "queued"
        };
        if (signal) {
          req.abortListener = () => {
            if (req.phase === "inflight" || req.phase === "settled") return;
            this.rejectCancelled(req);
          };
          signal.addEventListener("abort", req.abortListener, { once: true });
        }
        this.queue.push(req);
        this.process();
      });
    }
    requestIsActive(req) {
      return this.isRunning() && req.isActive() && !req.signal?.aborted;
    }
    detachAbort(req) {
      if (req.signal && req.abortListener) {
        req.signal.removeEventListener("abort", req.abortListener);
        req.abortListener = void 0;
      }
      if (req.retryTimer) {
        clearTimeout(req.retryTimer);
        req.retryTimer = void 0;
      }
    }
    settleResolve(req, value) {
      if (req.phase === "settled") return;
      req.phase = "settled";
      this.detachAbort(req);
      req.resolve(value);
    }
    settleReject(req, reason) {
      if (req.phase === "settled") return;
      req.phase = "settled";
      this.detachAbort(req);
      req.reject(reason);
    }
    rejectCancelled(req) {
      this.settleReject(req, this.isRunning() ? cancelledError() : new Error("Shutdown"));
    }
    async process() {
      if (this.processing || this.queue.length === 0) return;
      this.processing = true;
      while (this.queue.length > 0) {
        if (!this.isRunning()) {
          for (const req2 of this.queue) this.settleReject(req2, new Error("Shutdown"));
          this.queue = [];
          this.processing = false;
          return;
        }
        const req = this.queue.shift();
        if (req.phase === "settled") continue;
        if (!this.requestIsActive(req)) {
          this.rejectCancelled(req);
          continue;
        }
        req.phase = "inflight";
        try {
          const res = await this.API.post({ url: req.url, body: req.body });
          if (this.requestIsActive(req)) this.settleResolve(req, res);
          else this.rejectCancelled(req);
        } catch (e) {
          if (!this.requestIsActive(req)) {
            this.rejectCancelled(req);
            continue;
          }
          const err = classify(e);
          if (err.isRetryable && req.attempts < MAX_RETRIES) {
            emitNetworkRetry(req, err);
            req.attempts++;
            const delay = (e.body?.retry_after ?? Math.pow(2, req.attempts)) * 1e3;
            const isGlobal = e.body?.global === true;
            this.log.warn(`[Network] Retry ${req.attempts}/${MAX_RETRIES} in ${(delay / 1e3).toFixed(1)}s (HTTP ${err.status})`);
            const retryJitter = rnd2(200, 800);
            req.phase = "backoff";
            if (isGlobal) {
              this.queue.unshift(req);
              await sleep2(delay + retryJitter);
            } else {
              req.retryTimer = setTimeout(() => {
                req.retryTimer = void 0;
                if (req.phase === "settled") return;
                if (this.requestIsActive(req)) {
                  req.phase = "queued";
                  this.queue.push(req);
                  this.process();
                } else {
                  this.rejectCancelled(req);
                }
              }, delay + retryJitter);
            }
          } else if (err.isClientError) {
            this.log.debug(`[Network] HTTP ${err.status}: ${req.url}`);
            emitNetworkFailure(req, err);
            this.settleReject(req, e);
          } else {
            this.log.error(`[Network] Request to ${req.url} failed: ${err.message}`);
            emitNetworkFailure(req, err);
            this.settleReject(req, e);
          }
        }
        await sleep2(rnd2(1200, 1800));
      }
      this.processing = false;
    }
  };

  // ascend.ts
  var logger4 = new Logger("AscendQuests");
  var IS_DESKTOP = true;
  var Sound = {
    play(type) {
      if (!settings.store.playSound) return;
      try {
        const Ctx = window.AudioContext || window.webkitAudioContext;
        if (!Ctx) return;
        const ctx = new Ctx();
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.connect(g);
        g.connect(ctx.destination);
        o.type = "sine";
        const t0 = ctx.currentTime;
        if (type === "done") {
          o.frequency.setValueAtTime(523.25, t0);
          o.frequency.setValueAtTime(659.25, t0 + 0.12);
          o.frequency.setValueAtTime(783.99, t0 + 0.24);
          g.gain.setValueAtTime(0.55, t0);
          g.gain.exponentialRampToValueAtTime(1e-3, t0 + 0.55);
          o.start(t0);
          o.stop(t0 + 0.6);
        } else {
          o.frequency.value = 880;
          g.gain.setValueAtTime(0.45, t0);
          g.gain.exponentialRampToValueAtTime(1e-3, t0 + 0.18);
          o.start(t0);
          o.stop(t0 + 0.2);
        }
      } catch (_) {
      }
    }
  };
  var RUNTIME = {
    running: false,
    cleanups: /* @__PURE__ */ new Set(),
    skipped: /* @__PURE__ */ new Set(),
    outcomes: /* @__PURE__ */ new Map()
  };
  var nextRunId = 0;
  var activeRunId = 0;
  var activeRuntime = null;
  var taskControls = new TaskControlRegistry();
  var dashboard = /* @__PURE__ */ new Map();
  var dashboardListeners = /* @__PURE__ */ new Set();
  var stores2 = null;
  var patcher = null;
  var questStore = null;
  var userStore = null;
  var virtualCurrencyStore = null;
  var premiumFeatures = null;
  var sessionOwnerUserId = null;
  var lastRunOutcome = null;
  var accountResetInProgress = false;
  var dashboardDispatchDepth = 0;
  var stopQueued = false;
  var stoppingRun = false;
  var replacingExclusions = false;
  function retryableHttpStatus(error) {
    const status = error?.status ?? error?.statusCode ?? error?.httpStatus;
    return status === 408 || status === 429 || status >= 500;
  }
  function failureFromError(error, terminal, retryable, reason) {
    const rawStatus = error?.status ?? error?.statusCode ?? error?.httpStatus;
    const rawCode = error?.body?.code ?? error?.code;
    return companionFailure({
      terminal,
      retryable,
      httpStatus: Number.isFinite(rawStatus) ? Number(rawStatus) : null,
      upstreamCode: typeof rawCode === "string" || typeof rawCode === "number" ? rawCode : null,
      reason
    });
  }
  function isRunActive(runId, runRuntime) {
    return !stopQueued && RUNTIME.running && runRuntime.running && activeRunId === runId && activeRuntime === runRuntime;
  }
  function isTaskActive(runId, runRuntime, t) {
    if (t.accountId && isConfirmedDifferentAccount(getCurrentUserId(), t.accountId)) return false;
    return t.generation != null && isRunActive(runId, runRuntime) && taskControls.isActive(t.id, t.generation);
  }
  async function waitForControlledTaskDelay(runId, runRuntime, t, ms) {
    if (!isTaskActive(runId, runRuntime, t) || t.generation == null) return false;
    const completed = await taskControls.waitForDelay(t.id, t.generation, ms);
    return completed && isTaskActive(runId, runRuntime, t);
  }
  function logTaskCleanupError(questId, error) {
    logger4.error(`[Task] Cleanup for quest ${questId} threw:`, error);
  }
  var hideActivityPath = () => `plugins.${settings.pluginName}.hideActivity`;
  var onHideActivityChanged = () => patcher?.syncPresenceSuppression();
  function subscribeDashboard(fn) {
    dashboardListeners.add(fn);
    return () => dashboardListeners.delete(fn);
  }
  function schedulerTaskViews() {
    const views = [];
    for (const entry of dashboard.values()) {
      const control = taskControls.get(entry.id);
      if (!control) continue;
      const lane = schedulerLaneForTaskType(entry.type);
      views.push({
        questId: entry.id,
        lane,
        active: control.active,
        started: control.started,
        slot: control.slot
      });
    }
    return views;
  }
  function readSchedulerSnapshot() {
    reconcileSessionAccount();
    return schedulerMetadata.snapshot(schedulerTaskViews());
  }
  function subscribeSchedulerState(listener) {
    return schedulerMetadata.subscribe(listener);
  }
  function getQuestStore() {
    if (!questStore) questStore = findStore("QuestStore") || findStore("QuestsStore");
    return questStore;
  }
  function getUserStore() {
    if (!userStore) userStore = findStore("UserStore");
    return userStore;
  }
  function getVirtualCurrencyStore() {
    if (!virtualCurrencyStore) virtualCurrencyStore = findStore("VirtualCurrencyStore");
    return virtualCurrencyStore;
  }
  function canUseMoreQuestOrbs() {
    try {
      const user = getUserStore()?.getCurrentUser?.();
      if (!user) return false;
      if (!premiumFeatures) premiumFeatures = find(isPremiumFeatureModule, { isIndirect: true });
      if (!isPremiumFeatureModule(premiumFeatures)) {
        premiumFeatures = null;
        return false;
      }
      const result = premiumFeatures.canUseMoreQuestOrbs(user);
      if (typeof result === "boolean") return result;
    } catch {
    }
    premiumFeatures = null;
    return false;
  }
  async function readOrbBalance() {
    const account = getCurrentUserId();
    if (!account) throw new Error("no account is signed in");
    const store = getVirtualCurrencyStore();
    const stored = orbBalance(store?.getCurrentBalance?.() ?? store?.balance);
    if (stored !== null) return stored;
    const API = RestAPI || findByProps("get", "post", "del");
    if (!API) throw new Error("RestAPI not found");
    const res = await API.get({ url: "/users/@me/virtual-currency/balance" });
    if (getCurrentUserId() !== account) throw new Error("the account changed during the read");
    return orbBalance(res?.body?.balance);
  }
  function getCurrentUserId() {
    try {
      return getUserStore()?.getCurrentUser?.()?.id ?? null;
    } catch {
      return null;
    }
  }
  function emitDashboard() {
    dashboardDispatchDepth++;
    try {
      for (const fn of dashboardListeners) {
        try {
          fn();
        } catch (e) {
          debug(logger4, `[System] Dashboard listener threw: ${e?.message}`);
        }
      }
    } finally {
      dashboardDispatchDepth--;
      schedulerMetadata.notify();
    }
  }
  function setEntry(id, partial) {
    if (!RUNTIME.running && (partial.status === "RUNNING" || partial.status === "QUEUE")) return;
    if (taskControls.isExcluded(id) && (partial.status === "RUNNING" || partial.status === "QUEUE" || partial.status === "PENDING")) return;
    const prev = dashboard.get(id) ?? { id, claimable: false, actionRequired: null, reason: null };
    const carried = partial.status === "FAILED" || "reason" in partial ? {} : { reason: null };
    dashboard.set(id, { ...prev, id, ...partial, ...carried });
    emitDashboard();
  }
  function removeEntry(id) {
    dashboard.delete(id);
    emitDashboard();
  }
  function resetForAccountChange() {
    if (accountResetInProgress) return;
    const current = getCurrentUserId();
    if (current !== null && current === sessionOwnerUserId) return;
    accountResetInProgress = true;
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.SYSTEM_ACCOUNT_CHANGED,
      category: "system",
      level: "warning",
      message: "Discord account changed; Ascend is clearing account-scoped runtime state."
    });
    try {
      sessionOwnerUserId = null;
      taskControls.clearPaused();
      taskControls.clearExcluded();
      dashboard.clear();
      if (RUNTIME.running || activeRuntime || patcher || stores2) stopAscend();
      else emitDashboard();
    } finally {
      accountResetInProgress = false;
    }
  }
  function reconcileSessionAccount() {
    const current = getCurrentUserId();
    if (!current) return null;
    if (sessionOwnerUserId !== null && sessionOwnerUserId !== current && !accountResetInProgress) {
      resetForAccountChange();
    }
    if (sessionOwnerUserId === null) sessionOwnerUserId = current;
    return current;
  }
  function readDashboard() {
    reconcileSessionAccount();
    return Array.from(dashboard.values());
  }
  function isEngineRunning() {
    reconcileSessionAccount();
    return RUNTIME.running;
  }
  function getLastRunOutcome() {
    return lastRunOutcome;
  }
  function setExcludedQuests(accountId, questIds, ownsPluginLifecycle = () => true) {
    if (!ownsPluginLifecycle() || replacingExclusions || accountResetInProgress || !accountId || getCurrentUserId() !== accountId) return false;
    replacingExclusions = true;
    try {
      if (reconcileSessionAccount() !== accountId || getCurrentUserId() !== accountId) return false;
      const ownsPolicy = () => ownsPluginLifecycle() && !accountResetInProgress && getCurrentUserId() === accountId && sessionOwnerUserId === accountId;
      const result = taskControls.replaceExcluded(questIds, logTaskCleanupError, ownsPolicy);
      if (result === null || !ownsPolicy()) return false;
      if (result === "changed") {
        for (const [id, entry] of dashboard) {
          if (taskControls.isExcluded(id) && (entry.status === "QUEUE" || entry.status === "RUNNING" || entry.status === "PENDING")) {
            dashboard.delete(id);
          }
        }
        emitDashboard();
      }
      return ownsPolicy();
    } finally {
      replacingExclusions = false;
    }
  }
  function clearExcludedQuests() {
    taskControls.clearExcluded();
  }
  function isQuestExcluded(questId) {
    return reconcileSessionAccount() !== null && taskControls.isExcluded(questId);
  }
  function pauseQuest(questId) {
    const account = reconcileSessionAccount();
    if (!account) return { changed: false, cleanupFailures: 0 };
    const entry = dashboard.get(questId);
    if (!entry || entry.status !== "RUNNING" && entry.status !== "QUEUE") {
      return { changed: false, cleanupFailures: 0 };
    }
    const result = taskControls.pause(questId, (error) => logTaskCleanupError(questId, error));
    if (!result) return { changed: false, cleanupFailures: 0 };
    if (sessionOwnerUserId !== account || isConfirmedDifferentAccount(getCurrentUserId(), account) || !taskControls.isPaused(questId)) {
      return { changed: false, cleanupFailures: result.failed };
    }
    dashboard.set(questId, {
      ...entry,
      status: "PAUSED",
      actionRequired: null,
      reason: null
    });
    emitDashboard();
    return { changed: true, cleanupFailures: result.failed };
  }
  function pauseAllQuests() {
    reconcileSessionAccount();
    let changed = 0;
    let cleanupFailures = 0;
    const ids = Array.from(dashboard.values()).filter((entry) => entry.status === "RUNNING" || entry.status === "QUEUE").map((entry) => entry.id);
    for (const id of ids) {
      const result = pauseQuest(id);
      if (!result.changed) continue;
      changed++;
      cleanupFailures += result.cleanupFailures;
    }
    return { changed, cleanupFailures };
  }
  function resumeQuest(questId) {
    if (!reconcileSessionAccount()) return false;
    if (!taskControls.resume(questId)) return false;
    const entry = dashboard.get(questId);
    if (entry?.status === "PAUSED" || entry?.status === "RUNNING" && !taskControls.get(questId)?.active) {
      dashboard.set(questId, {
        ...entry,
        status: "QUEUE",
        actionRequired: null,
        reason: null
      });
      emitDashboard();
    }
    return true;
  }
  function resumeAllQuests() {
    if (!reconcileSessionAccount()) return 0;
    const ids = taskControls.pausedIds();
    let changed = 0;
    for (const id of ids) if (resumeQuest(id)) changed++;
    return changed;
  }
  function loadStores() {
    const QuestStore2 = getQuestStore();
    const RunStore = findStore("RunningGameStore");
    const StreamStore = findStore("ApplicationStreamingStore");
    const ChanStore = findStore("ChannelStore");
    const GuildChanStore = findStore("GuildChannelStore");
    const UserStore = getUserStore();
    const Dispatcher = FluxDispatcher || findByProps("dispatch", "subscribe", "flushWaitQueue");
    const API = RestAPI || findByProps("get", "post", "del");
    if (!QuestStore2) throw new Error("QuestStore not found");
    if (!RunStore) throw new Error("RunningGameStore not found");
    if (!UserStore) throw new Error("UserStore not found");
    if (!Dispatcher) throw new Error("FluxDispatcher not found");
    if (!API) throw new Error("RestAPI not found");
    if (!StreamStore) logger4.warn("StreamStore not found, STREAM quests will be limited");
    if (!ChanStore) logger4.warn("ChannelStore not found, ACTIVITY quests may not find a channel");
    if (!GuildChanStore) logger4.warn("GuildChannelStore not found, ACTIVITY guild fallback unavailable");
    return { QuestStore: QuestStore2, RunStore, StreamStore, ChanStore, GuildChanStore, UserStore, Dispatcher, API };
  }
  function futureDate(raw) {
    try {
      if (!raw) return null;
      const when = raw instanceof Date ? raw : new Date(raw);
      return isNaN(when.getTime()) || when.getTime() <= Date.now() ? null : when;
    } catch {
      return null;
    }
  }
  function enrollmentBlockedUntil(questStoreForRun) {
    return futureDate(questStoreForRun?.questEnrollmentBlockedUntil);
  }
  function questAccessSuspendedUntil(questStoreForRun) {
    const store = questStoreForRun;
    if (!store) return null;
    const explicit = futureDate(store.questAccessSuspendedUntil);
    if (explicit) return explicit;
    return store.isQuestAccessSuspended === true ? /* @__PURE__ */ new Date(0) : null;
  }
  function getQuestsArray(store) {
    const q = store?.quests;
    if (!q) return [];
    if (typeof q.values === "function") return Array.from(q.values());
    if (Array.isArray(q)) return q;
    return Object.values(q);
  }
  function createRunLane(lane, runId, runRuntime) {
    let token = null;
    return createSchedulerLane({
      getLimit: () => lane === "game" ? settings.store.gameConcurrency ?? 1 : settings.store.videoConcurrency ?? 2,
      isRunning: () => isRunActive(runId, runRuntime),
      stagger: () => sleep(rnd(1500, 4e3)),
      onError: (error) => logger4.error("[Task] Worker rejected unexpectedly:", error),
      onBegin: (limit) => {
        token = schedulerMetadata.beginLane(lane, limit);
      },
      onEnd: () => {
        if (token !== null) schedulerMetadata.endLane(lane, token);
        token = null;
      }
    });
  }
  async function onTaskComplete(runId, runRuntime, runTasks, q, t) {
    const controlled = t;
    if (!isTaskActive(runId, runRuntime, controlled)) return;
    setEntry(q.id, { name: t.name, type: t.type, cur: t.target, max: t.target, status: "COMPLETED" });
    recordOutcome(runRuntime.outcomes, q.id, "completed");
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.TASK_COMPLETED,
      category: "task",
      level: "success",
      message: `Task completed for "${t.name}".`,
      questId: q.id,
      questName: t.name,
      taskType: t.type
    });
    logger4.info(`[Task] Completed "${t.name}"!`);
    Sound.play("tick");
    try {
      if (typeof Notification !== "undefined" && Notification.permission === "granted") {
        new Notification("Ascend: Quest Completed", { body: t.name, tag: `ascend-${q.id}` });
      }
    } catch (e) {
      debug(logger4, `[System] Notification: ${e?.message}`);
    }
    if (settings.store.tryToClaimReward) {
      try {
        if (!await waitForControlledTaskDelay(runId, runRuntime, controlled, rnd(2500, 6e3))) return;
        const claimRes = await runTasks.claimReward(q.id);
        if (!isTaskActive(runId, runRuntime, controlled)) return;
        if (claimRes?.body?.claimed_at) {
          logger4.info(`[Claim] Reward for "${t.name}" claimed automatically!`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CLAIM_SUCCEEDED,
            category: "claim",
            level: "success",
            message: `Reward claimed automatically for "${t.name}".`,
            questId: q.id,
            questName: t.name,
            taskType: t.type
          });
          setEntry(q.id, { name: t.name, type: t.type, cur: t.target, max: t.target, status: "CLAIMED" });
          const claimedEntry = dashboard.get(q.id);
          setTimeout(() => {
            if (dashboard.get(q.id) === claimedEntry) removeEntry(q.id);
          }, 2e3);
          return;
        }
      } catch (e) {
        if (!isTaskActive(runId, runRuntime, controlled)) return;
        const needsCaptcha = e?.body?.captcha_key || e?.body?.captcha_sitekey;
        if (needsCaptcha) {
          const reason = "Captcha required; claim the reward in Discord's UI";
          logger4.warn(`[Claim] Captcha required for "${t.name}". Use Discord's UI button.`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CLAIM_ACTION_REQUIRED,
            category: "claim",
            level: "warning",
            message: `Reward claim for "${t.name}" requires user action in Discord.`,
            questId: q.id,
            questName: t.name,
            taskType: t.type,
            reason
          });
        } else {
          const reason = String(e?.body?.message ?? e?.message ?? "Claim request failed");
          logger4.error(`[Claim] Auto-claim failed for "${t.name}": ${reason}`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CLAIM_FAILED,
            category: "claim",
            level: "error",
            message: `Automatic reward claim failed for "${t.name}".`,
            questId: q.id,
            questName: t.name,
            taskType: t.type,
            reason,
            failure: failureFromError(e, true, retryableHttpStatus(e), reason)
          });
        }
      }
    }
    if (isTaskActive(runId, runRuntime, controlled)) {
      setEntry(q.id, { name: t.name, type: t.type, cur: t.target, max: t.target, status: "COMPLETED", claimable: true });
    }
  }
  var QUEST_LIST_EVT = "QUESTS_FETCH_CURRENT_QUESTS_SUCCESS";
  var QUEST_LIST_WAIT_MS = 25e3;
  function awaitQuestList(runId, runRuntime, runStores) {
    if (getQuestsArray(runStores.QuestStore).length > 0) return Promise.resolve();
    logger4.info("[Startup] Discord has not sent its quest list yet. Waiting for it before the first cycle.");
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_WAITING,
      category: "startup",
      level: "info",
      message: "Waiting for Discord to provide the current Quest list before the first cycle."
    });
    const waitingSince = Date.now();
    return new Promise((resolve) => {
      let settled = false;
      let timer = null;
      let poll = null;
      const finish = () => {
        if (settled) return;
        settled = true;
        if (timer) clearTimeout(timer);
        if (poll) clearInterval(poll);
        try {
          runStores.Dispatcher?.unsubscribe?.(QUEST_LIST_EVT, onFetched);
        } catch (e) {
          debug(logger4, `[Startup] Failed to detach the quest list listener: ${e?.message ?? e}`);
        }
        const found = getQuestsArray(runStores.QuestStore).length;
        if (isRunActive(runId, runRuntime) && found > 0) {
          const elapsed = Date.now() - waitingSince;
          logger4.info(`[Startup] Quest list arrived after ${elapsed}ms, ${found} quest(s).`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_ARRIVED,
            category: "startup",
            level: "info",
            message: `Discord provided ${found} Quest(s) after ${elapsed}ms.`
          });
        }
        resolve();
      };
      const onFetched = () => {
        if (getQuestsArray(runStores.QuestStore).length > 0) finish();
      };
      try {
        runStores.Dispatcher?.subscribe?.(QUEST_LIST_EVT, onFetched);
      } catch (e) {
        debug(logger4, `[Startup] Could not listen for the quest list fetch: ${e?.message ?? e}`);
      }
      poll = setInterval(() => {
        if (!isRunActive(runId, runRuntime) || getQuestsArray(runStores.QuestStore).length > 0) finish();
      }, 250);
      timer = setTimeout(() => {
        if (!isRunActive(runId, runRuntime)) {
          finish();
          return;
        }
        const seconds = Math.round(QUEST_LIST_WAIT_MS / 1e3);
        logger4.warn(`[Startup] Discord had not sent a quest list after ${seconds}s. Continuing with what the store holds.`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.STARTUP_QUEST_LIST_TIMEOUT,
          category: "startup",
          level: "warning",
          message: `Discord had not provided a Quest list after ${seconds}s; Ascend is continuing with current store state.`
        });
        finish();
      }, QUEST_LIST_WAIT_MS);
    });
  }
  async function mainLoop(runId, runRuntime, runStores, runTasks, runTraffic, runUserId) {
    await awaitQuestList(runId, runRuntime, runStores);
    const lanes = {
      game: createRunLane("game", runId, runRuntime),
      video: createRunLane("video", runId, runRuntime)
    };
    if (!isRunActive(runId, runRuntime)) return;
    runRuntime.cleanups.add(() => {
      lanes.game.close();
      lanes.video.close();
    });
    const sessions = /* @__PURE__ */ new Map();
    let loopCount = 1;
    let blockReported = false;
    while (isRunActive(runId, runRuntime)) {
      try {
        const currentUserId = getCurrentUserId();
        if (currentUserId == null) {
          await sleep(1e3);
          continue;
        }
        if (currentUserId !== runUserId) {
          logger4.warn("[System] Discord account changed while Ascend was running. Stopping and clearing account-scoped session state.");
          lastRunOutcome = "the Discord account changed, so the run was stopped and its state cleared.";
          resetForAccountChange();
          return;
        }
        const suspendedUntil = questAccessSuspendedUntil(runStores.QuestStore);
        if (suspendedUntil) {
          const when = suspendedUntil.getTime() === 0 ? "for now" : `until ${suspendedUntil.toLocaleString()}`;
          logger4.error(`[System] Discord has suspended quest access on this account ${when}. Its own client refuses to start a quest in this state, so Ascend stops too.`);
          lastRunOutcome = `Discord has suspended quest access on this account ${when}, so nothing was started.`;
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.SYSTEM_QUEST_ACCESS_SUSPENDED,
            category: "system",
            level: "error",
            message: `Discord has suspended Quest access on this account ${when}; Ascend is stopping.`,
            reason: lastRunOutcome
          });
          break;
        }
        const all = getQuestsArray(runStores.QuestStore);
        const runnable = runTasks.activeQuests(all);
        const activeIds = new Set(runnable.map((q) => q.id));
        const blockedUntil = enrollmentBlockedUntil(runStores.QuestStore);
        const active = blockedUntil ? runnable.filter((q) => q.userStatus?.enrolledAt) : runnable;
        const waiting = runnable.length - active.length;
        if (blockedUntil && waiting && !blockReported) {
          blockReported = true;
          const reason = `Discord is not letting this account accept new quests until ${blockedUntil.toLocaleString()}. ${waiting} quest(s) wait for that; the ones already accepted keep running.`;
          logger4.warn(`[System] ${reason}`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.SYSTEM_ENROLLMENT_BLOCKED,
            category: "system",
            level: "warning",
            message: reason,
            reason
          });
        }
        for (const id of taskControls.prunePaused(activeIds)) {
          if (dashboard.get(id)?.status === "PAUSED") removeEntry(id);
        }
        for (const [id, entry] of Array.from(dashboard.entries())) {
          if (entry.status === "QUEUE" && !taskControls.get(id) && !activeIds.has(id)) removeEntry(id);
        }
        if (!active.length) {
          if (lanes.game.busy() || lanes.video.busy()) {
            await sleep(rnd(2500, 4500));
            continue;
          }
          if (!all.length) {
            logger4.warn("[System] Discord has not given this client a quest list, so there is nothing to run. Reload Discord and try again.");
            lastRunOutcome = "Discord never sent a quest list to this client, so there was nothing to run.";
            emitCompanionEvent({
              code: COMPANION_EVENT_CODES.SYSTEM_QUEST_LIST_MISSING,
              category: "system",
              level: "warning",
              message: "Discord did not provide a Quest list, so Ascend has nothing to run.",
              reason: lastRunOutcome
            });
            break;
          }
          const summary = summarizeRun(runRuntime.outcomes, waiting);
          logger4.info(`[System] ${summary.line}`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.SYSTEM_RUN_SUMMARY,
            category: "system",
            level: summary.failed > 0 ? "warning" : "info",
            message: summary.line
          });
          if (summary.blocked || summary.filtered || summary.failed || waiting) {
            const parts = [];
            if (summary.finished) parts.push(`${summary.finished} quest(s) finished`);
            if (summary.blocked) parts.push(`${summary.blocked} were skipped because this client cannot drive them`);
            if (summary.filtered) parts.push(`${summary.filtered} were left out because they pay no Orbs`);
            if (summary.failed) parts.push(`${summary.failed} failed`);
            if (blockedUntil && waiting) parts.push(`${waiting} quest(s) wait until ${blockedUntil.toLocaleString()}, when Discord lets this account accept new ones again`);
            lastRunOutcome = `${parts.join(", ")}.`;
          } else {
            lastRunOutcome = loopCount === 1 ? "every quest you can run is already finished, so there was nothing to farm." : "every quest it could run is now finished.";
          }
          if (summary.playDone) Sound.play("done");
          break;
        }
        const queues = { video: [], game: [] };
        const scheduledInfo = [];
        for (const initialQuest of active) {
          let q = initialQuest;
          if (!isRunActive(runId, runRuntime)) break;
          try {
            if (taskControls.isPaused(q.id) || taskControls.isExcluded(q.id)) continue;
            if (taskControls.get(q.id)) continue;
            const cfg = selectQuestTaskConfig(q.config);
            const questName = q.config?.messages?.questName ?? q.id;
            const hasTaskConfig = !!cfg?.tasks && typeof cfg.tasks === "object";
            const detected = hasTaskConfig ? runTasks.detectType(cfg, q.config?.application?.id) : null;
            if (settings.store.orbQuestsOnly && !questOrbReward(q.config)) {
              logger4.info(`[Quest] "${questName}" pays no Orbs and Orb-only quests is on. Skipping it for the rest of this run.`);
              emitCompanionEvent({
                code: COMPANION_EVENT_CODES.QUEST_BLOCKED,
                category: "quest",
                level: "info",
                message: `Ascend left "${questName}" out of this run because it pays no Orbs and Orb-only quests is on.`,
                questId: q.id,
                questName,
                taskType: detected?.type,
                reason: "Pays no Orbs, and Orb-only quests is on"
              });
              runRuntime.skipped.add(q.id);
              runTasks.skipped.add(q.id);
              runTasks.orbFilterSkipped.add(q.id);
              recordOutcome(runRuntime.outcomes, q.id, "filtered");
              continue;
            }
            const blocker = questBlocker({
              name: questName,
              hasTaskConfig,
              keys: taskEntries(cfg?.tasks).map(([key]) => key),
              detected,
              isDesktop: IS_DESKTOP
            });
            if (blocker) {
              logger4.warn(`[Quest] ${blocker} Skipping it for the rest of this run.`);
              emitCompanionEvent({
                code: COMPANION_EVENT_CODES.QUEST_BLOCKED,
                category: "quest",
                level: "info",
                message: `Ascend left "${questName}" out of this run because this client cannot drive it.`,
                questId: q.id,
                questName,
                taskType: detected?.type,
                reason: blocker
              });
              runRuntime.skipped.add(q.id);
              runTasks.skipped.add(q.id);
              recordOutcome(runRuntime.outcomes, q.id, "blocked");
              continue;
            }
            const { type, keyName, target, appId } = detected;
            const existingStatus = dashboard.get(q.id)?.status;
            if (existingStatus === "RUNNING") continue;
            const t = {
              id: q.id,
              appId: appId ?? 0,
              name: q.config?.messages?.questName ?? "Unknown Quest",
              target,
              type,
              keyName,
              accountId: runUserId
            };
            if (!q.userStatus?.enrolledAt && !settings.store.autoEnroll) {
              if (dashboard.get(q.id)?.status !== "PENDING") {
                logger4.info(`[Enroll] Auto-enroll is off, waiting for you to accept "${t.name}" in Discord.`);
                emitCompanionEvent({
                  code: COMPANION_EVENT_CODES.ENROLL_WAITING,
                  category: "enroll",
                  level: "info",
                  message: `Waiting for you to accept "${t.name}" in Discord.`,
                  questId: q.id,
                  questName: t.name,
                  taskType: t.type,
                  reason: "Auto-enroll is disabled"
                });
              }
              setEntry(t.id, { name: t.name, type: t.type, cur: 0, max: t.target, status: "PENDING", actionRequired: "ENROLL" });
              continue;
            }
            const control = taskControls.create(q.id);
            t.generation = control.generation;
            setEntry(t.id, { name: t.name, type: t.type, cur: 0, max: t.target, status: "QUEUE", actionRequired: null });
            const executeTask = async (seat) => {
              if (!isTaskActive(runId, runRuntime, t)) return;
              if (!q.userStatus?.enrolledAt) {
                logger4.info(`[Enroll] Accepting quest: ${t.name}`);
                emitCompanionEvent({
                  code: COMPANION_EVENT_CODES.ENROLL_STARTED,
                  category: "enroll",
                  level: "info",
                  message: `Accepting "${t.name}" through Discord's Quest API.`,
                  questId: q.id,
                  questName: t.name,
                  taskType: t.type
                });
                try {
                  await runTraffic.enqueue(`/quests/${q.id}/enroll`, {
                    location: 11,
                    is_targeted: false,
                    metadata_sealed: null,
                    traffic_metadata_sealed: trafficMetadataSealed(runStores.QuestStore, q.id)
                  }, () => isTaskActive(runId, runRuntime, t), control.controller.signal);
                  if (!isTaskActive(runId, runRuntime, t)) return;
                  if (!await waitForControlledTaskDelay(runId, runRuntime, t, rnd(800, 1500))) return;
                } catch (e) {
                  if (!isTaskActive(runId, runRuntime, t)) return;
                  const skippable = isSkippableQuest(e);
                  if (skippable) {
                    runRuntime.skipped.add(q.id);
                    runTasks.skipped.add(q.id);
                    logger4.warn(`[Enroll] ${t.name} unavailable (${e.status}). Skipping.`);
                  } else {
                    logger4.error(`[Enroll] Failed for ${t.name}: ${e?.message}`);
                  }
                  const reason = skippable ? `Quest unavailable (HTTP ${e?.status ?? "unknown"})` : "Enrollment failed";
                  const failure = failureFromError(e, true, retryableHttpStatus(e), reason);
                  emitCompanionEvent({
                    code: COMPANION_EVENT_CODES.ENROLL_FAILED,
                    category: "enroll",
                    level: skippable ? "warning" : "error",
                    message: `Enrollment failed for "${t.name}".`,
                    questId: q.id,
                    questName: t.name,
                    taskType: t.type,
                    reason,
                    failure
                  });
                  return runTasks.failTask(q, t, "Enrollment failed", failure);
                }
              }
              if (!isTaskActive(runId, runRuntime, t)) return;
              if (type === "WATCH_VIDEO") return runTasks.VIDEO(q, t, q.userStatus);
              if (type === "ACHIEVEMENT") return runTasks.ACHIEVEMENT(q, t);
              if (type === "STREAM") return runTasks.STREAM(q, t);
              if (type === "ACTIVITY") return runTasks.ACTIVITY(q, t);
              return runTasks.GAME(q, t, seat);
            };
            const scheduled = {
              // Lane membership is generation ownership, not account eligibility.
              // A transient different identity must reach the dispatch gate so it can
              // release its reservation instead of silently disappearing from the lane.
              isActive: () => isRunActive(runId, runRuntime) && taskControls.isActive(q.id, control.generation),
              run: async (seat) => {
                if (!isRunActive(runId, runRuntime) || !taskControls.isActive(q.id, control.generation)) return;
                const discardQueued = () => {
                  if (taskControls.get(q.id) !== control || control.started) return;
                  taskControls.release(q.id, control.generation, (error) => logTaskCleanupError(q.id, error));
                  if (dashboard.get(q.id)?.status === "QUEUE") removeEntry(q.id);
                };
                try {
                  const current = getQuestsArray(runStores.QuestStore).find((candidate) => candidate.id === q.id);
                  const currentConfig = current && selectQuestTaskConfig(current.config);
                  const currentTask = currentConfig?.tasks ? runTasks.detectType(currentConfig, current?.config?.application?.id) : null;
                  if (!current || getCurrentUserId() !== runUserId || questAccessSuspendedUntil(runStores.QuestStore) || !runTasks.activeQuests([current]).length || !current.userStatus?.enrolledAt && (!settings.store.autoEnroll || enrollmentBlockedUntil(runStores.QuestStore)) || !currentTask || currentTask.type !== t.type || currentTask.keyName !== t.keyName || currentTask.target !== t.target || String(currentTask.appId ?? 0) !== String(t.appId)) {
                    discardQueued();
                    return;
                  }
                  q = current;
                } catch (error) {
                  discardQueued();
                  throw error;
                }
                if (!taskControls.markStarted(q.id, control.generation)) return;
                schedulerMetadata.notify();
                const work = executeTask(seat).catch((error) => {
                  if (isTaskActive(runId, runRuntime, t)) {
                    const current = dashboard.get(q.id);
                    const terminal = current?.status === "COMPLETED" || current?.status === "CLAIMED" || current?.status === "FAILED";
                    if (!terminal) {
                      const reason = "Unexpected task error; see console";
                      setEntry(q.id, {
                        name: t.name,
                        type: t.type,
                        cur: current?.cur ?? 0,
                        max: t.target,
                        status: "FAILED",
                        reason
                      });
                      emitCompanionEvent({
                        code: COMPANION_EVENT_CODES.TASK_FAILED,
                        category: "task",
                        level: "error",
                        message: `Task failed unexpectedly for "${t.name}".`,
                        questId: q.id,
                        questName: t.name,
                        taskType: t.type,
                        reason,
                        failure: failureFromError(error, true, retryableHttpStatus(error), reason)
                      });
                      runRuntime.skipped.add(q.id);
                      runTasks.skipped.add(q.id);
                      recordOutcome(runRuntime.outcomes, q.id, "failed");
                    }
                  }
                  throw error;
                });
                const settling = work.finally(() => {
                  const owned = taskControls.get(q.id) === control;
                  const row = dashboard.get(q.id);
                  taskControls.release(q.id, control.generation, (error) => logTaskCleanupError(q.id, error));
                  if (owned && isRunActive(runId, runRuntime) && !taskControls.get(q.id) && row?.status === "RUNNING" && dashboard.get(q.id) === row) {
                    removeEntry(q.id);
                  }
                  schedulerMetadata.notify();
                });
                await Promise.race([settling, control.cancelled]);
              }
            };
            if (type === "GAME") {
              const app = String(t.appId);
              let session = sessions.get(app);
              if (!session?.isActive() || app === "0") {
                session = runTasks.createSession(t.appId, t.name, () => isRunActive(runId, runRuntime) && !isConfirmedDifferentAccount(getCurrentUserId(), runUserId));
                sessions.set(app, session);
                queues.game.push(session);
              }
              control.slot = session;
              session.join(scheduled);
            } else {
              queues[schedulerLaneForTaskType(type)].push(scheduled);
            }
            scheduledInfo.push({ appId: t.appId, name: t.name, type });
          } catch (e) {
            if (isRunActive(runId, runRuntime)) logger4.error(`[Quest] Error processing ${q.id}: ${e?.message}`);
          }
        }
        const total = scheduledInfo.length;
        const games = total - queues.video.length;
        if (total > 0 && isRunActive(runId, runRuntime)) {
          logger4.info(`[Cycle] Starting loop #${loopCount}...`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CYCLE_STARTED,
            category: "cycle",
            level: "info",
            message: `Submitting new work in Quest scan cycle #${loopCount}.`
          });
          logger4.info(`[Cycle] Processing: ${queues.video.length} videos, ${games} games.`);
          for (const note of summarizeSharedGameQuests(scheduledInfo)) logger4.info(`[Cycle] ${note}`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CYCLE_PROCESSING,
            category: "cycle",
            level: "info",
            message: `Cycle #${loopCount} is processing ${queues.video.length} video task(s) and ${games} game-lane task(s).`
          });
          lanes.game.submit(queues.game);
          lanes.video.submit(queues.video);
        } else if (isRunActive(runId, runRuntime)) {
          await sleep(rnd(4e3, 6e3));
        }
        if (!isRunActive(runId, runRuntime)) break;
        if (total > 0) {
          logger4.info(`[Cycle] Loop #${loopCount} complete. Waiting before rescan...`);
          emitCompanionEvent({
            code: COMPANION_EVENT_CODES.CYCLE_COMPLETED,
            category: "cycle",
            level: "info",
            message: `Quest scan cycle #${loopCount} completed.`
          });
        } else {
          logger4.debug(`[Cycle] Loop #${loopCount} complete. No new work.`);
        }
        await sleep(rnd(2500, 4500));
        if (!isRunActive(runId, runRuntime)) break;
        loopCount++;
      } catch (e) {
        if (!isRunActive(runId, runRuntime)) break;
        const reason = String(e?.message ?? e);
        logger4.error(`[Cycle] Error in loop #${loopCount}: ${reason}`);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.CYCLE_FAILED,
          category: "cycle",
          level: "error",
          message: `Quest scan cycle #${loopCount} failed and will be retried.`,
          reason,
          failure: failureFromError(e, false, true, reason)
        });
        await sleep(3e3);
        if (!isRunActive(runId, runRuntime)) break;
        loopCount++;
      }
    }
  }
  async function startAscend() {
    if (stoppingRun || accountResetInProgress) {
      logger4.warn("Ignoring start() during engine teardown; try again after it settles");
      return;
    }
    if (RUNTIME.running) {
      logger4.warn("Already running, ignoring start()");
      return;
    }
    lastRunOutcome = null;
    const startingUserId = reconcileSessionAccount();
    if (RUNTIME.running || stoppingRun || accountResetInProgress) return;
    if (!startingUserId) {
      logger4.error("Cannot start AscendQuests: current Discord user is unavailable.");
      lastRunOutcome = "Discord did not report a logged-in user, so the engine could not start.";
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.ENGINE_START_FAILED,
        category: "system",
        level: "error",
        message: "Ascend could not start because Discord did not report a logged-in user.",
        reason: lastRunOutcome,
        failure: companionFailure({ terminal: true, retryable: true, reason: lastRunOutcome })
      });
      return;
    }
    schedulerMetadata.clear();
    const runId = ++nextRunId;
    const runRuntime = {
      running: true,
      cleanups: /* @__PURE__ */ new Set(),
      skipped: /* @__PURE__ */ new Set(),
      outcomes: /* @__PURE__ */ new Map()
    };
    activeRunId = runId;
    activeRuntime = runRuntime;
    RUNTIME.running = true;
    RUNTIME.cleanups = runRuntime.cleanups;
    RUNTIME.skipped = runRuntime.skipped;
    RUNTIME.outcomes = runRuntime.outcomes;
    for (const [id, e] of dashboard) {
      if (e.status !== "RUNNING" && e.status !== "QUEUE" && e.status !== "PAUSED") dashboard.delete(id);
    }
    emitCompanionEvent({
      code: COMPANION_EVENT_CODES.ENGINE_STARTED,
      category: "system",
      level: "info",
      message: "Ascend engine started."
    });
    emitDashboard();
    if (!isRunActive(runId, runRuntime)) return;
    logger4.info("Starting AscendQuests");
    try {
      const runStores = loadStores();
      const runUserId = runStores.UserStore?.getCurrentUser?.()?.id ?? null;
      if (!runUserId || runUserId !== startingUserId) {
        throw new Error("Discord account changed while Ascend was starting");
      }
      const taskLifecycle = {
        isActive: (questId, generation) => isRunActive(runId, runRuntime) && !isConfirmedDifferentAccount(getCurrentUserId(), runUserId) && taskControls.isActive(questId, generation),
        signalFor: (questId, generation) => taskControls.signalFor(questId, generation),
        addCleanup: (questId, generation, cleanup) => taskControls.addCleanup(questId, generation, cleanup),
        removeCleanup: (questId, generation, cleanup) => taskControls.removeCleanup(questId, generation, cleanup),
        waitForDelay: (questId, generation, ms) => taskControls.waitForDelay(questId, generation, ms)
      };
      const runPatcher = new Patcher(runStores, () => !!settings.store.hideActivity);
      SettingsStore.addChangeListener(hideActivityPath(), onHideActivityChanged);
      const runTraffic = new Traffic(runStores.API, () => isRunActive(runId, runRuntime), {
        warn: (...args) => logger4.warn(...args),
        error: (...args) => logger4.error(...args),
        debug: (...args) => debug(logger4, ...args)
      });
      const runTasks = new TaskRunner(runStores, runTraffic, runPatcher, runRuntime, {
        onProgress: (id, info) => {
          if (isRunActive(runId, runRuntime) && !isConfirmedDifferentAccount(getCurrentUserId(), runUserId)) {
            setEntry(id, info);
          }
        },
        onComplete: (q, t) => onTaskComplete(runId, runRuntime, runTasks, q, t)
      }, taskLifecycle);
      stores2 = runStores;
      patcher = runPatcher;
      setAchievementBypassHook((enabled) => {
        if (!enabled || !isRunActive(runId, runRuntime)) return;
        if (isConfirmedDifferentAccount(getCurrentUserId(), runUserId)) return;
        const restored = runTasks.retryConsentSkipped();
        if (restored > 0) logger4.info(`[System] Achievement bypass enabled, retrying ${restored} skipped quest(s) on the next cycle.`);
      });
      setOrbQuestsOnlyHook((enabled) => {
        if (enabled || !isRunActive(runId, runRuntime)) return;
        if (isConfirmedDifferentAccount(getCurrentUserId(), runUserId)) return;
        const restored = runTasks.retryOrbFilterSkipped();
        if (restored > 0) logger4.info(`[System] Orb-only quests turned off, putting ${restored} quest(s) back in on the next cycle.`);
      });
      try {
        if (typeof Notification !== "undefined" && Notification.permission === "default") {
          Notification.requestPermission();
        }
      } catch (e) {
        debug(logger4, `[System] Notification permission request failed: ${e?.message}`);
      }
      await mainLoop(runId, runRuntime, runStores, runTasks, runTraffic, runUserId);
    } catch (e) {
      if (activeRunId === runId && activeRuntime === runRuntime) {
        const reason = String(e?.message ?? e);
        logger4.error("Fatal:", e);
        emitCompanionEvent({
          code: COMPANION_EVENT_CODES.ENGINE_FAILED,
          category: "system",
          level: "error",
          message: "Ascend encountered a fatal error after publishing the engine as running.",
          reason,
          failure: failureFromError(e, true, retryableHttpStatus(e), reason)
        });
        runRuntime.running = false;
        RUNTIME.running = false;
      } else {
        debug(logger4, `[System] Stale run ${runId} exited after it had already been replaced: ${e?.message ?? e}`);
      }
    } finally {
      if (activeRunId === runId && activeRuntime === runRuntime) stopAscend();
    }
  }
  function stopAscend() {
    if (stoppingRun) return;
    const runRuntime = activeRuntime;
    if (!RUNTIME.running && !patcher && !stores2 && !runRuntime) return;
    if (dashboardDispatchDepth > 0) {
      if (!stopQueued) {
        stopQueued = true;
        const requestedRunId = activeRunId;
        queueMicrotask(() => {
          if (activeRunId !== requestedRunId || activeRuntime !== runRuntime || !stopQueued) return;
          stopQueued = false;
          stopAscend();
        });
      }
      return;
    }
    stopQueued = false;
    stoppingRun = true;
    try {
      activeRunId = 0;
      activeRuntime = null;
      RUNTIME.running = false;
      if (runRuntime) runRuntime.running = false;
      schedulerMetadata.clear();
      let failed = 0;
      taskControls.cancelAll((error) => {
        failed++;
        logger4.error("[System] Task cleanup threw:", error);
      });
      const cleanups = runRuntime?.cleanups ?? RUNTIME.cleanups;
      for (const cleanup of Array.from(cleanups)) {
        try {
          cleanup();
        } catch (e) {
          failed++;
          logger4.error("Cleanup function threw:", e);
        }
      }
      cleanups.clear();
      RUNTIME.cleanups = /* @__PURE__ */ new Set();
      RUNTIME.skipped = /* @__PURE__ */ new Set();
      RUNTIME.outcomes = /* @__PURE__ */ new Map();
      try {
        SettingsStore.removeChangeListener(hideActivityPath(), onHideActivityChanged);
      } catch (e) {
        failed++;
        logger4.error("Settings listener cleanup threw:", e);
      }
      for (const [id, e] of dashboard) {
        if (e.status === "RUNNING" || e.status === "QUEUE" || e.status === "PENDING") {
          dashboard.set(id, { ...e, status: "STOPPED", actionRequired: null });
        }
      }
      setAchievementBypassHook(null);
      setOrbQuestsOnlyHook(null);
      try {
        patcher?.clean();
      } catch (e) {
        failed++;
        logger4.error("Patcher cleanup threw:", e);
      }
      patcher = null;
      stores2 = null;
      const stopMessage = failed > 0 ? `${failed} cleanup(s) threw, see errors above.` : "All cleanups flushed cleanly.";
      logger4.info(`Stopped. ${stopMessage}`);
      emitCompanionEvent({
        code: COMPANION_EVENT_CODES.ENGINE_STOPPED,
        category: "system",
        level: failed > 0 ? "warning" : "info",
        message: `Ascend engine stopped. ${stopMessage}`,
        ...lastRunOutcome ? { reason: lastRunOutcome } : {}
      });
    } finally {
      stoppingRun = false;
    }
    emitDashboard();
  }

  // questTarget.ts
  function resolveQuestTarget(rawTarget, candidates) {
    const target = rawTarget.trim();
    if (!target) return { kind: "not-found" };
    const exactId = candidates.find((candidate) => candidate.id === target);
    if (exactId) return { kind: "match", candidate: exactId };
    const normalized = target.toLowerCase();
    const exactNames = candidates.filter((candidate) => candidate.name.toLowerCase() === normalized);
    if (exactNames.length === 1) return { kind: "match", candidate: exactNames[0] };
    if (exactNames.length > 1) return { kind: "ambiguous", candidates: exactNames };
    const partial = candidates.filter((candidate) => candidate.name.toLowerCase().includes(normalized));
    if (partial.length === 1) return { kind: "match", candidate: partial[0] };
    if (partial.length > 1) return { kind: "ambiguous", candidates: partial };
    return { kind: "not-found" };
  }

  // index.tsx
  var PLUGIN_VERSION = "v1.2";
  var enrollmentWatcherArmed = false;
  var enrollmentStartTimer = null;
  var pendingEnrollmentWake = false;
  var watchedUserStore = null;
  var onCurrentUserChanged = null;
  var knownAccountId = null;
  var pluginLifecycleGeneration = 0;
  var pluginActive = false;
  var pluginReady = false;
  var pluginInitialization = Promise.resolve();
  var pluginInitializationError = null;
  function clearEnrollmentStartTimer() {
    if (enrollmentStartTimer) clearTimeout(enrollmentStartTimer);
    enrollmentStartTimer = null;
  }
  function scheduleEnrollmentStart() {
    if (!pluginActive || !pluginReady || !enrollmentWatcherArmed || !settings.store.watchForEnrollments || isEngineRunning()) return;
    const scheduledAccount = getCurrentUserId();
    if (!scheduledAccount) return;
    clearEnrollmentStartTimer();
    enrollmentStartTimer = setTimeout(() => {
      enrollmentStartTimer = null;
      if (!pluginActive || !pluginReady || !enrollmentWatcherArmed || !settings.store.watchForEnrollments) return;
      if (getCurrentUserId() !== scheduledAccount || isEngineRunning()) return;
      console.log("[AscendQuests] Quest enrollment succeeded in Discord, starting the engine.");
      startAscend();
    }, 150);
  }
  function flushPendingEnrollmentWake() {
    if (!pendingEnrollmentWake) return;
    pendingEnrollmentWake = false;
    if (enrollmentWatcherArmed) scheduleEnrollmentStart();
  }
  function armWatcher() {
    if (!settings.store.watchForEnrollments) return;
    enrollmentWatcherArmed = true;
    if (pluginReady) flushPendingEnrollmentWake();
  }
  function disarmWatcher() {
    enrollmentWatcherArmed = false;
    pendingEnrollmentWake = false;
    clearEnrollmentStartTimer();
  }
  function onEnrollmentSuccess() {
    if (!pluginActive || !settings.store.watchForEnrollments) return;
    if (!pluginReady) {
      pendingEnrollmentWake = true;
      return;
    }
    if (!enrollmentWatcherArmed) return;
    scheduleEnrollmentStart();
  }
  function armAccountWatcher() {
    if (onCurrentUserChanged) return;
    const store = getUserStore();
    if (typeof store?.addChangeListener !== "function") {
      console.warn("[AscendQuests] UserStore has no change listener; account changes fall back to runtime checks.");
      return;
    }
    knownAccountId = getCurrentUserId();
    onCurrentUserChanged = () => {
      const current = getCurrentUserId();
      if (current == null) return;
      if (current === knownAccountId) return;
      knownAccountId = current;
      pendingEnrollmentWake = false;
      clearEnrollmentStartTimer();
      resetForAccountChange();
    };
    watchedUserStore = store;
    watchedUserStore.addChangeListener(onCurrentUserChanged);
  }
  function disarmAccountWatcher() {
    if (onCurrentUserChanged && watchedUserStore) {
      try {
        watchedUserStore.removeChangeListener(onCurrentUserChanged);
      } catch (e) {
        console.error("[AscendQuests] Failed to detach the account watcher:", e);
      }
    }
    onCurrentUserChanged = null;
    watchedUserStore = null;
    knownAccountId = null;
  }
  async function ensureStart() {
    armWatcher();
    if (isEngineRunning()) return "Already running.";
    const run = startAscend().then(() => true, () => true);
    const endedImmediately = await Promise.race([
      run,
      new Promise((resolve) => setTimeout(() => resolve(false), 400))
    ]);
    if (endedImmediately) {
      const outcome = getLastRunOutcome();
      return outcome ? `Started, then stopped straight away: ${outcome}` : "Started, then stopped straight away. The console says why.";
    }
    return "Started.";
  }
  function ensureStop() {
    const wasWatching = enrollmentWatcherArmed;
    disarmWatcher();
    if (!isEngineRunning()) return wasWatching ? "Not running. Stopped watching for accepted quests." : "Not running.";
    stopAscend();
    return wasWatching ? "Stopped, and no longer watching for accepted quests." : "Stopped.";
  }
  async function initializePlugin(generation) {
    try {
      await repairSuppressedPresence();
      if (!pluginActive || generation !== pluginLifecycleGeneration) return;
      armAccountWatcher();
      setWatchForEnrollmentsHook((enabled) => {
        if (enabled) armWatcher();
        else disarmWatcher();
      });
      pluginReady = true;
      if (settings.store.autoStart) {
        await ensureStart();
      } else {
        armWatcher();
        console.log("[AscendQuests] Plugin loaded. Use `/ascend start` to begin (or enable Auto Start in settings).");
      }
      flushPendingEnrollmentWake();
    } catch (error) {
      if (pluginActive && generation === pluginLifecycleGeneration) {
        pluginInitializationError = error;
        pluginReady = false;
      }
      console.error("[AscendQuests] Failed to initialize:", error);
    }
  }
  async function waitForPluginInitialization() {
    const generation = pluginLifecycleGeneration;
    const initialization = pluginInitialization;
    await initialization;
    if (!pluginActive || !pluginReady || generation !== pluginLifecycleGeneration || initialization !== pluginInitialization) {
      throw new Error("AscendQuests plugin initialization was stopped or superseded.");
    }
    if (pluginInitializationError) {
      throw pluginInitializationError instanceof Error ? pluginInitializationError : new Error("AscendQuests plugin initialization failed.");
    }
  }
  async function ensureReadyStart() {
    await waitForPluginInitialization();
    return ensureStart();
  }
  async function ensureReadyStop() {
    await waitForPluginInitialization();
    return ensureStop();
  }
  async function statusSummary() {
    const running = isEngineRunning();
    const entries = readDashboard();
    if (!running && entries.length === 0) {
      const outcome = getLastRunOutcome();
      const idle = outcome ? `Ascend ${PLUGIN_VERSION} idle: ${outcome}
Use \`/ascend start\` to try again.` : `Ascend ${PLUGIN_VERSION} idle. Use \`/ascend start\` to begin.`;
      return `${idle}
${await balanceLine()}`;
    }
    if (entries.length === 0) return `${running ? "Running. No active tasks yet." : "Idle."}
${await balanceLine()}`;
    const tally = /* @__PURE__ */ new Map();
    for (const e of entries) tally.set(e.status, (tally.get(e.status) ?? 0) + 1);
    const breakdown = [...tally.entries()].sort((a, b) => b[1] - a[1]).map(([status, n]) => `${n} ${status.toLowerCase()}`).join(", ");
    const store = getQuestStore();
    const stillUnclaimed = (e) => {
      if (!e.claimable) return false;
      try {
        const q = store?.getQuest?.(e.id);
        return q ? !q.userStatus?.claimedAt : true;
      } catch {
        return true;
      }
    };
    const claimable = entries.filter(stillUnclaimed).length;
    const boosted = canUseMoreQuestOrbs();
    const orbsById = /* @__PURE__ */ new Map();
    for (const e of entries) {
      let reward = null;
      try {
        reward = questOrbReward(store?.getQuest?.(e.id)?.config);
      } catch {
        reward = null;
      }
      orbsById.set(e.id, reward);
    }
    const lines = entries.map((e) => {
      const pct = e.max > 0 ? Math.min(100, e.cur / e.max * 100).toFixed(0) : "?";
      const orbs = formatOrbReward(orbsById.get(e.id) ?? null, boosted);
      const payout = orbs ? ` [${orbs}]` : "";
      const waiting = e.actionRequired === "ENROLL" ? ", waiting for you to accept it in Discord's Quests page" : "";
      const why = e.status === "FAILED" && e.reason ? `, ${e.reason}` : "";
      const reward = stillUnclaimed(e) ? ", reward not claimed yet" : "";
      return `\u2022 ${e.name}: ${e.status} (${pct}%)${payout}${waiting}${why}${reward}`;
    });
    const orbTotal = totalOrbReward([...orbsById.values()]);
    const orbsWaiting = totalOrbReward(entries.filter(stillUnclaimed).map((e) => orbsById.get(e.id) ?? null));
    const header = `Ascend ${PLUGIN_VERSION} ${running ? "running" : "stopped"}, ${entries.length} task(s): ${breakdown}`;
    const footer = claimable > 0 ? [`${claimable} reward(s) waiting. Claim them on Discord's Quests page, or turn on "Try to claim reward" to have Ascend attempt it (claiming often triggers a captcha).`] : [];
    const orbLine = orbTotal ? [`Orbs: ${formatOrbReward(orbTotal, boosted)} across these task(s)${orbsWaiting ? `, ${formatOrbReward(orbsWaiting, boosted)} of it still to claim` : ""}.`] : [];
    return [header, ...lines, ...orbLine, await balanceLine(), ...footer].join("\n");
  }
  async function balanceLine() {
    try {
      const balance = formatOrbBalance(await readOrbBalance());
      return balance ? `Balance: ${balance} on the account.` : "Balance: unavailable, Discord sent no number.";
    } catch (error) {
      return `Balance: unavailable, ${error instanceof Error ? error.message : String(error)}.`;
    }
  }
  function formatCandidates(names) {
    const shown = names.slice(0, 6);
    const suffix = names.length > shown.length ? `, +${names.length - shown.length} more` : "";
    return `${shown.map((name) => `"${name}"`).join(", ")}${suffix}`;
  }
  function resolveCommandQuest(rawTarget, status) {
    const allowedStatuses = status === "pause" ? /* @__PURE__ */ new Set(["RUNNING", "QUEUE"]) : /* @__PURE__ */ new Set(["PAUSED"]);
    const candidates = readDashboard().filter((entry) => allowedStatuses.has(entry.status)).map((entry) => ({ id: entry.id, name: entry.name }));
    const resolution = resolveQuestTarget(rawTarget, candidates);
    if (resolution.kind === "match") return resolution.candidate;
    if (resolution.kind === "ambiguous") {
      return `Quest target is ambiguous. Matches: ${formatCandidates(resolution.candidates.map((candidate) => candidate.name))}.`;
    }
    if (candidates.length === 0) {
      return status === "pause" ? "No queued or running quests can be paused." : "No paused quests can be resumed.";
    }
    return `No ${status === "pause" ? "queued/running" : "paused"} quest matched "${rawTarget}". Current candidates: ${formatCandidates(candidates.map((candidate) => candidate.name))}.`;
  }
  function ensurePause(rawTarget) {
    if (!rawTarget?.trim()) {
      const result2 = pauseAllQuests();
      if (result2.changed === 0) return "No queued or running quests to pause.";
      const warning2 = result2.cleanupFailures > 0 ? ` ${result2.cleanupFailures} cleanup(s) threw; see the console.` : "";
      return `Paused ${result2.changed} quest(s).${warning2}`;
    }
    const target = resolveCommandQuest(rawTarget, "pause");
    if (typeof target === "string") return target;
    const result = pauseQuest(target.id);
    if (!result.changed) return `"${target.name}" is no longer queued or running.`;
    const warning = result.cleanupFailures > 0 ? ` ${result.cleanupFailures} cleanup(s) threw; see the console.` : "";
    return `Paused "${target.name}".${warning}`;
  }
  function ensureResume(rawTarget) {
    if (!rawTarget?.trim()) {
      const changed = resumeAllQuests();
      return changed > 0 ? `Resumed ${changed} quest(s); they are eligible again on the next cycle.` : "No eligible paused quests to resume.";
    }
    const target = resolveCommandQuest(rawTarget, "resume");
    if (typeof target === "string") return target;
    if (isQuestExcluded(target.id)) return `"${target.name}" is excluded; remove the exclusion before resuming.`;
    return resumeQuest(target.id) ? `Resumed "${target.name}"; it is eligible again on the next cycle.` : `"${target.name}" is no longer paused.`;
  }
  async function ensureReadyPause(rawTarget) {
    await waitForPluginInitialization();
    return ensurePause(rawTarget);
  }
  async function ensureReadyResume(rawTarget) {
    await waitForPluginInitialization();
    return ensureResume(rawTarget);
  }
  function companionQuestState(status) {
    if (status === "RUNNING") return "running";
    if (status === "QUEUE") return "queued";
    if (status === "PAUSED") return "paused";
    if (status === "STOPPED") return "stopped";
    return null;
  }
  function companionSnapshot() {
    const quests = {};
    for (const entry of readDashboard()) {
      const state = companionQuestState(entry.status);
      if (state) quests[entry.id] = state;
    }
    return { running: isEngineRunning(), quests };
  }
  async function controlQuestById(questId, action) {
    await waitForPluginInitialization();
    const id = questId.trim();
    if (!id) throw new Error("Quest id is required.");
    const entry = readDashboard().find((candidate) => candidate.id === id);
    const name = entry?.name ?? id;
    if (action === "pause") {
      const result = pauseQuest(id);
      if (!result.changed) return `"${name}" is no longer queued or running.`;
      const warning = result.cleanupFailures > 0 ? ` ${result.cleanupFailures} cleanup(s) threw; see the console.` : "";
      return `Paused "${name}".${warning}`;
    }
    if (isQuestExcluded(id)) return `"${name}" is excluded; remove the exclusion before resuming.`;
    return resumeQuest(id) ? `Resumed "${name}"; it is eligible again on the next cycle.` : `"${name}" is no longer paused.`;
  }
  var index_default = host_default({
    name: "AscendQuests",
    description: "Auto-completes Discord Quests: game, video, stream, activity, and achievement.",
    // version sits below description because UserpluginInstaller reads plugin metadata with a
    // regex that only tolerates whitespace and comments between name and description. Any key in
    // that gap makes the match fail, and the plugin then never appears in its UserPlugins tab,
    // which also takes away its uninstall and update buttons.
    version: PLUGIN_VERSION,
    authors: [{ name: "GIO" }, { name: "syntt_", id: 1419678867005767783n }],
    dependencies: ["UserSettingsAPI"],
    settings,
    // The QuestStore handler for this Flux event is the same semantic success path Discord's
    // own enroll action dispatches. Generic store changes are deliberately not treated as enrolls.
    flux: {
      QUESTS_ENROLL_SUCCESS(event) {
        if (!event?.enrolledQuestUserStatus) return;
        onEnrollmentSuccess();
      }
    },
    // Stable companion surface for UI plugins. It exposes only lifecycle/control state and
    // delegates every mutation back through Ascend's own watcher-aware, generation-safe paths.
    // The legacy engine-only methods stay available so older QuestUI builds remain compatible.
    getEngineRunning() {
      return isEngineRunning();
    },
    subscribeEngineRunning(listener) {
      return subscribeDashboard(listener);
    },
    getControlSnapshot() {
      return companionSnapshot();
    },
    subscribeControlState(listener) {
      return subscribeDashboard(listener);
    },
    // Additive read-only diagnostics capability. Older companions keep using the existing
    // control surface and console fallback; consumers feature-detect this method independently.
    subscribeEvents(listener) {
      return subscribeCompanionEvents(listener);
    },
    // Scheduler facts are kept separate from dashboard/control state: a control-free QUEUE row
    // can mean "eligible next cycle", while this surface reports only the live scheduler batch.
    getSchedulerSnapshot() {
      return readSchedulerSnapshot();
    },
    subscribeSchedulerState(listener) {
      return subscribeSchedulerState(listener);
    },
    // Optional, synchronous companion policy. No companion is needed to use Ascend.
    setExcludedQuests(accountId, questIds) {
      const generation = pluginLifecycleGeneration;
      const ownsLifecycle = () => pluginActive && generation === pluginLifecycleGeneration;
      return ownsLifecycle() && setExcludedQuests(accountId, questIds, ownsLifecycle);
    },
    async controlEngine(action) {
      if (action === "start") return ensureReadyStart();
      if (action === "stop") return ensureReadyStop();
      throw new Error(`Unsupported Ascend engine action: ${String(action)}`);
    },
    async controlAll(action) {
      if (action === "pause") return ensureReadyPause();
      if (action === "resume") return ensureReadyResume();
      throw new Error(`Unsupported Ascend global task action: ${String(action)}`);
    },
    async controlQuest(questId, action) {
      if (action !== "pause" && action !== "resume") {
        throw new Error(`Unsupported Ascend quest action: ${String(action)}`);
      }
      return controlQuestById(questId, action);
    },
    commands: [
      {
        name: "ascend",
        description: "Control the AscendQuests engine",
        inputType: ApplicationCommandInputType.BUILT_IN,
        options: [
          {
            name: "action",
            description: "Action to perform",
            type: ApplicationCommandOptionType.STRING,
            required: true,
            choices: [
              { name: "start", value: "start", label: "Start the engine" },
              { name: "stop", value: "stop", label: "Stop the engine" },
              { name: "status", value: "status", label: "Show running tasks" },
              { name: "pause", value: "pause", label: "Pause one quest, or all when quest is omitted" },
              { name: "resume", value: "resume", label: "Resume one quest, or all when quest is omitted" }
            ]
          },
          {
            name: "quest",
            description: "Quest name, unique name fragment, or ID for pause/resume; omit for all",
            type: ApplicationCommandOptionType.STRING,
            required: false
          }
        ],
        execute: async (args, ctx) => {
          const action = String(args.find((a) => a.name === "action")?.value ?? "status");
          const quest = args.find((a) => a.name === "quest")?.value;
          const target = quest == null ? void 0 : String(quest);
          let response;
          try {
            if (target && action !== "pause" && action !== "resume") {
              response = "The quest option only applies to pause or resume.";
            } else if (action === "start") response = await ensureReadyStart();
            else if (action === "stop") response = await ensureReadyStop();
            else if (action === "pause") response = await ensureReadyPause(target);
            else if (action === "resume") response = await ensureReadyResume(target);
            else response = await statusSummary();
          } catch (error) {
            response = `Control unavailable: ${error instanceof Error ? error.message : String(error)}`;
          }
          sendBotMessage(ctx.channel.id, { content: `**Ascend**
\`\`\`
${response}
\`\`\`` });
        }
      }
    ],
    start() {
      const generation = ++pluginLifecycleGeneration;
      pluginActive = true;
      pluginReady = false;
      pendingEnrollmentWake = false;
      pluginInitializationError = null;
      pluginInitialization = initializePlugin(generation);
    },
    stop() {
      pluginActive = false;
      pluginReady = false;
      pendingEnrollmentWake = false;
      pluginLifecycleGeneration++;
      setWatchForEnrollmentsHook(null);
      disarmAccountWatcher();
      try {
        ensureStop();
      } catch (e) {
        console.error("[AscendQuests] Failed to stop cleanly:", e);
      } finally {
        clearExcludedQuests();
      }
    }
  });

  // phoenix/index.ts
  var [ascend] = index_default.commands;
  phoenix.commands.register({
    name: ascend.name,
    description: ascend.description,
    options: ascend.options.map(({ name, description, type, required, choices }) => ({
      name,
      description,
      type,
      required,
      ...choices && { choices: choices.map(({ name: name2, value }) => ({ name: name2, value })) }
    })),
    async execute(_text, ctx) {
      const args = Object.entries(ctx.options ?? {}).map(([name, value]) => ({ name, value }));
      if (ctx.options?.action === "start") await refreshQuests().catch((e) => phoenix.log.warn(`Could not read the quest list: ${e?.message}`));
      await ascend.execute(args, { channel: { id: ctx.channelId } });
    }
  });
  for (const [event, handler] of Object.entries(index_default.flux ?? {})) FluxDispatcher.subscribe(event, handler);
  var loaded = true;
  phoenix.onUnload(() => {
    loaded = false;
    index_default.stop();
  });
  index_default.start();
  void (async () => {
    while (loaded) {
      try {
        return await refreshQuests();
      } catch (e) {
        if (e?.status) return;
      }
      await phoenix.sleep(5e3);
    }
  })();
})();
