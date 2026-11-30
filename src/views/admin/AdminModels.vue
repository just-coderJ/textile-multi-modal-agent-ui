<template>
  <div class="models-page">
    <div class="page-head">
      <div>
        <h1>模型管理</h1>
        <p>统一查看模型平台、调用用量、服务到期时间与启停状态</p>
      </div>
      <div class="page-actions">
        <span class="demo-badge"><i></i>静态演示</span>
        <button class="btn" :disabled="usageLoading" @click="refreshUsage">
          <AppIcon :name="usageLoading ? 'tasks' : 'history'" :size="14" />
          {{ usageLoading ? '刷新中…' : '刷新用量' }}
        </button>
        <button class="btn primary" @click="showConnectTip">
          <AppIcon name="plus" :size="14" />
          接入平台
        </button>
      </div>
    </div>

    <!-- 当前运行模型 -->
    <section class="current-card">
      <div class="current-main">
        <div class="current-eyebrow"><i class="live-dot"></i>当前多模态模型</div>

        <template v-if="currentModel">
          <div class="current-model">
            <span class="provider-logo" :style="{ background: currentProvider.color }">{{ currentProvider.short }}</span>
            <div class="current-model-copy">
              <div class="current-title-row">
                <h2>{{ currentModel.name }}</h2>
                <span class="status-pill live">服务中</span>
              </div>
              <p>{{ currentModel.description }} · {{ currentProvider.name }}</p>
            </div>
          </div>

          <div class="current-meta">
            <div><span>模型平台</span><strong>{{ currentProvider.name }}</strong></div>
            <div><span>模型类型</span><strong>{{ currentModel.type }}</strong></div>
            <div><span>上下文长度</span><strong>{{ currentModel.context }}</strong></div>
            <div><span>最近调用</span><strong>{{ currentModel.lastCall }}</strong></div>
          </div>
        </template>

        <div v-else class="current-empty">
          <div>
            <strong>当前没有启用的多模态模型</strong>
            <p>启用下方模型后，可重新指定为当前运行模型。</p>
          </div>
          <button class="btn small" @click="enableDefaultMultiModal">启用多模态模型</button>
        </div>
      </div>

      <div v-if="currentModel" class="current-usage">
        <div class="usage-head"><span>本月多模态用量</span><strong>{{ currentUsagePercent }}%</strong></div>
        <div class="usage-number">
          {{ formatTokens(currentModel.usedTokens) }}
          <small>/ {{ formatTokens(currentModel.tokenQuota) }} tokens</small>
        </div>
        <div class="usage-track large"><span :style="{ width: currentUsagePercent + '%' }"></span></div>
        <div class="usage-foot">
          <span>到期时间 {{ currentModel.expiresAt }}</span>
          <span>{{ daysUntil(currentModel.expiresAt) }} 天后到期</span>
        </div>
        <div class="usage-updated">用量更新于 {{ lastUpdated }}</div>
      </div>
    </section>

    <!-- 概览指标 -->
    <section class="overview-grid">
      <article v-for="card in overviewCards" :key="card.label" class="overview-card">
        <div class="overview-head">
          <span>{{ card.label }}</span>
          <AppIcon :name="card.icon" :size="16" />
        </div>
        <strong>{{ card.value }}</strong>
        <div class="overview-hint"><span :class="['hint-dot', card.tone]"></span>{{ card.hint }}</div>
      </article>
    </section>

    <!-- 平台 -->
    <section class="panel">
      <div class="panel-head">
        <div>
          <h2>模型平台</h2>
          <p>分别管理不同平台的空间、余额、用量与有效期</p>
        </div>
        <div class="filter-tabs">
          <button
            v-for="tab in platformTabs"
            :key="tab.id"
            :class="{ active: providerFilter === tab.id }"
            @click="providerFilter = tab.id"
          >
            {{ tab.label }}
          </button>
        </div>
      </div>

      <div class="platform-grid">
        <article
          v-for="platform in visiblePlatforms"
          :key="platform.id"
          :class="['platform-card', { connected: platform.connected }]"
        >
          <div class="platform-head">
            <span class="provider-logo" :style="{ background: platform.color }">{{ platform.short }}</span>
            <div class="platform-title">
              <strong>{{ platform.name }}</strong>
              <small>{{ platform.description }}</small>
            </div>
            <span :class="['status-pill', platform.connected ? 'connected' : 'pending']">
              {{ platform.connected ? '已接入' : '未接入' }}
            </span>
          </div>

          <template v-if="platform.connected">
            <div class="platform-metrics">
              <div>
                <span>本月 Token 用量</span>
                <strong>{{ formatTokens(platform.usedTokens) }}<small> / {{ formatTokens(platform.tokenQuota) }}</small></strong>
              </div>
              <div>
                <span>账户可用余额</span>
                <strong>{{ platform.balance }}</strong>
              </div>
            </div>
            <div class="usage-track"><span :style="{ width: platformUsage(platform) + '%' }"></span></div>
            <div class="platform-usage-line">
              <span>用量配额使用 {{ platformUsage(platform) }}%</span>
              <span>{{ platform.account }}</span>
            </div>
            <div class="platform-footer">
              <span class="expiry-text">
                服务到期 <strong>{{ platform.expiresAt }}</strong>
                <em>{{ daysUntil(platform.expiresAt) }} 天</em>
              </span>
              <div class="platform-actions">
                <button @click="showPlaceholder('API Key 管理')">管理密钥</button>
                <button @click="showPlaceholder('账单明细')">查看账单</button>
              </div>
            </div>
          </template>

          <template v-else>
            <div class="platform-placeholder">
              <span class="placeholder-line wide"></span>
              <span class="placeholder-line"></span>
              <p>接入后即可统一查看模型、调用用量与服务到期时间。</p>
            </div>
            <div class="platform-footer">
              <span class="pending-note">尚未配置 API Key</span>
              <button class="connect-link" @click="showConnectTip">接入平台</button>
            </div>
          </template>
        </article>
      </div>
    </section>

    <!-- 模型清单 -->
    <section class="panel models-panel">
      <div class="panel-head models-head">
        <div>
          <h2>模型清单</h2>
          <p>按类型查看模型状态；支持单独启用或停用，当前模型会同步显示在页面顶部</p>
        </div>
        <div class="model-tools">
          <label class="search-box">
            <AppIcon name="search" :size="14" />
            <input v-model="keyword" type="text" placeholder="搜索模型名称…" />
          </label>
          <select v-model="modelProviderFilter" aria-label="按平台筛选">
            <option value="all">全部平台</option>
            <option v-for="platform in platforms" :key="platform.id" :value="platform.id">
              {{ platform.name }}
            </option>
          </select>
          <select v-model="modelTypeFilter" aria-label="按类型筛选">
            <option value="all">全部类型</option>
            <option v-for="type in modelTypes" :key="type" :value="type">{{ type }}</option>
          </select>
        </div>
      </div>

      <div class="table-wrap">
        <table class="model-table">
          <thead>
            <tr>
              <th>模型</th>
              <th>平台</th>
              <th>类型</th>
              <th>本月用量</th>
              <th>到期时间</th>
              <th>状态</th>
              <th class="align-right">启用</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="!filteredModels.length">
              <td colspan="7" class="empty-cell">没有符合筛选条件的模型</td>
            </tr>
            <tr v-for="model in filteredModels" v-else :key="model.id">
              <td>
                <div class="model-cell">
                  <span class="model-glyph" :style="{ color: providerOf(model.providerId).color }">
                    <AppIcon :name="model.type === '多模态' ? 'image' : 'sparkle'" :size="15" />
                  </span>
                  <div class="model-name">
                    <div>
                      <strong>{{ model.name }}</strong>
                      <span v-if="model.current && model.enabled" class="current-flag">当前</span>
                    </div>
                    <small>{{ model.description }}</small>
                  </div>
                </div>
              </td>
              <td><span class="provider-chip">{{ providerOf(model.providerId).name }}</span></td>
              <td><span class="type-chip">{{ model.type }}</span></td>
              <td>
                <template v-if="model.connected">
                  <div class="table-usage">
                    <strong>{{ formatTokens(model.usedTokens) }}</strong>
                    <span>/ {{ formatTokens(model.tokenQuota) }}</span>
                  </div>
                  <div class="usage-track mini"><span :style="{ width: modelUsage(model) + '%' }"></span></div>
                </template>
                <span v-else class="muted">接入后显示</span>
              </td>
              <td>
                <template v-if="model.connected">
                  <div class="date-cell">{{ model.expiresAt }}</div>
                  <small>{{ daysUntil(model.expiresAt) }} 天后到期</small>
                </template>
                <span v-else class="muted">—</span>
              </td>
              <td><span :class="['tag', modelStatus(model).tone]">{{ modelStatus(model).text }}</span></td>
              <td class="align-right">
                <button
                  :class="['switch', { on: model.enabled }]"
                  :disabled="!model.connected"
                  :aria-checked="model.enabled"
                  :title="model.connected ? (model.enabled ? '点击停用' : '点击启用') : '请先接入该平台'"
                  role="switch"
                  @click="toggleModel(model)"
                >
                  <span class="knob"></span>
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="static-note">
        <AppIcon name="bulb" :size="15" />
        <span>当前为静态演示数据。启用/停用仅改变本页状态；后端接口完成后可替换为平台查询、模型启停与到期提醒接口。</span>
      </div>
    </section>

    <transition name="toast">
      <div v-if="toast" :class="['models-toast', toast.tone]">{{ toast.text }}</div>
    </transition>
  </div>
</template>

<script>
import AppIcon from '../../components/AppIcon.vue'

const PLATFORMS = [
  {
    id: 'bailian',
    name: '阿里云百炼',
    short: '百',
    color: '#5b5bd6',
    description: 'Model Studio',
    connected: true,
    account: 'textile-agent-prod',
    balance: '¥ 428.60',
    usedTokens: 1366600,
    tokenQuota: 3300000,
    expiresAt: '2026-11-30'
  },
  {
    id: 'volcengine',
    name: '火山引擎方舟',
    short: '火',
    color: '#2f6fed',
    description: 'Ark Platform',
    connected: false,
    account: '',
    balance: '—',
    usedTokens: 0,
    tokenQuota: 0,
    expiresAt: ''
  },
  {
    id: 'siliconflow',
    name: '硅基流动',
    short: '硅',
    color: '#1d9e75',
    description: 'SiliconCloud',
    connected: false,
    account: '',
    balance: '—',
    usedTokens: 0,
    tokenQuota: 0,
    expiresAt: ''
  }
]

const MODELS = [
  {
    id: 'qwen3-omni-flash',
    name: 'qwen3-omni-flash',
    providerId: 'bailian',
    connected: true,
    type: '多模态',
    description: '多模态理解与语音对话',
    context: '128K',
    usedTokens: 812400,
    tokenQuota: 1000000,
    expiresAt: '2026-11-30',
    enabled: true,
    current: true,
    lastCall: '2 分钟前'
  },
  {
    id: 'qwen3-max',
    name: 'qwen3-max',
    providerId: 'bailian',
    connected: true,
    type: '对话',
    description: '复杂推理与长文本问答',
    context: '256K',
    usedTokens: 318200,
    tokenQuota: 800000,
    expiresAt: '2026-11-30',
    enabled: true,
    current: false,
    lastCall: '8 分钟前'
  },
  {
    id: 'text-embedding-v4',
    name: 'text-embedding-v4',
    providerId: 'bailian',
    connected: true,
    type: '向量',
    description: '知识库文档向量化',
    context: '8K',
    usedTokens: 154000,
    tokenQuota: 1000000,
    expiresAt: '2026-11-30',
    enabled: true,
    current: false,
    lastCall: '31 分钟前'
  },
  {
    id: 'qwen3-asr-flash',
    name: 'qwen3-asr-flash',
    providerId: 'bailian',
    connected: true,
    type: '语音',
    description: '语音识别与转写',
    context: '—',
    usedTokens: 82000,
    tokenQuota: 500000,
    expiresAt: '2026-11-30',
    enabled: true,
    current: false,
    lastCall: '1 小时前'
  },
  {
    id: 'doubao-seed-1.6',
    name: 'doubao-seed-1.6',
    providerId: 'volcengine',
    connected: false,
    type: '对话',
    description: '火山方舟通用对话模型',
    context: '256K',
    usedTokens: 0,
    tokenQuota: 0,
    expiresAt: '',
    enabled: false,
    current: false,
    lastCall: '—'
  },
  {
    id: 'deepseek-v3',
    name: 'deepseek-v3',
    providerId: 'siliconflow',
    connected: false,
    type: '对话',
    description: '硅基流动托管推理模型',
    context: '128K',
    usedTokens: 0,
    tokenQuota: 0,
    expiresAt: '',
    enabled: false,
    current: false,
    lastCall: '—'
  }
]

export default {
  name: 'AdminModels',
  components: { AppIcon },
  data() {
    return {
      platforms: PLATFORMS.map(item => ({ ...item })),
      models: MODELS.map(item => ({ ...item })),
      providerFilter: 'all',
      modelProviderFilter: 'all',
      modelTypeFilter: 'all',
      modelTypes: ['多模态', '对话', '向量', '语音'],
      keyword: '',
      lastUpdated: '今日 10:32',
      usageLoading: false,
      toast: null,
      toastTimer: null,
      refreshTimer: null
    }
  },
  computed: {
    currentModel() {
      return this.models.find(model => model.enabled && model.current && model.type === '多模态') || null
    },
    currentProvider() {
      return this.currentModel ? this.providerOf(this.currentModel.providerId) : null
    },
    currentUsagePercent() {
      return this.currentModel ? this.modelUsage(this.currentModel) : 0
    },
    platformTabs() {
      return [
        { id: 'all', label: '全部平台' },
        ...this.platforms.map(platform => ({ id: platform.id, label: platform.name }))
      ]
    },
    visiblePlatforms() {
      if (this.providerFilter === 'all') return this.platforms
      return this.platforms.filter(platform => platform.id === this.providerFilter)
    },
    filteredModels() {
      const keyword = this.keyword.trim().toLowerCase()
      return this.models.filter(model => {
        if (this.modelProviderFilter !== 'all' && model.providerId !== this.modelProviderFilter) return false
        if (this.modelTypeFilter !== 'all' && model.type !== this.modelTypeFilter) return false
        if (keyword && !model.name.toLowerCase().includes(keyword)) return false
        return true
      })
    },
    connectedPlatformCount() {
      return this.platforms.filter(platform => platform.connected).length
    },
    enabledModelCount() {
      return this.models.filter(model => model.enabled).length
    },
    totalUsedTokens() {
      return this.models
        .filter(model => model.connected)
        .reduce((sum, model) => sum + model.usedTokens, 0)
    },
    totalTokenQuota() {
      return this.models
        .filter(model => model.connected)
        .reduce((sum, model) => sum + model.tokenQuota, 0)
    },
    totalUsagePercent() {
      if (!this.totalTokenQuota) return 0
      return Math.min(100, Math.round((this.totalUsedTokens / this.totalTokenQuota) * 100))
    },
    overviewCards() {
      const primaryPlatform = this.platforms.find(platform => platform.connected)
      return [
        {
          label: '已接入平台',
          value: `${this.connectedPlatformCount} / ${this.platforms.length}`,
          hint: primaryPlatform ? `${primaryPlatform.name}运行正常` : '暂无已接入平台',
          icon: 'layers',
          tone: 'purple'
        },
        {
          label: '启用模型',
          value: this.enabledModelCount,
          hint: '覆盖多模态、对话、向量与语音',
          icon: 'sparkle',
          tone: 'green'
        },
        {
          label: '本月 Token 用量',
          value: this.formatTokens(this.totalUsedTokens),
          hint: `配额已使用 ${this.totalUsagePercent}%`,
          icon: 'tasks',
          tone: 'blue'
        },
        {
          label: '服务到期时间',
          value: primaryPlatform ? primaryPlatform.expiresAt : '—',
          hint: primaryPlatform ? `阿里云百炼 · 剩余 ${this.daysUntil(primaryPlatform.expiresAt)} 天` : '请先接入模型平台',
          icon: 'history',
          tone: 'amber'
        }
      ]
    }
  },
  methods: {
    providerOf(providerId) {
      return this.platforms.find(platform => platform.id === providerId) || {
        name: '未知平台',
        short: '?',
        color: '#8b93a7'
      }
    },
    formatTokens(value) {
      const num = Number(value) || 0
      if (num >= 1000000) {
        return `${(num / 1000000).toFixed(2).replace(/\.?0+$/, '')}M`
      }
      if (num >= 1000) {
        return `${(num / 1000).toFixed(1).replace(/\.0$/, '')}K`
      }
      return String(num)
    },
    platformUsage(platform) {
      if (!platform.tokenQuota) return 0
      return Math.min(100, Math.round((platform.usedTokens / platform.tokenQuota) * 100))
    },
    modelUsage(model) {
      if (!model.tokenQuota) return 0
      return Math.min(100, Math.round((model.usedTokens / model.tokenQuota) * 100))
    },
    daysUntil(dateText) {
      if (!dateText) return '—'
      const target = new Date(`${dateText}T23:59:59+08:00`).getTime()
      const days = Math.ceil((target - Date.now()) / 86400000)
      return days > 0 ? days : 0
    },
    modelStatus(model) {
      if (!model.connected) return { text: '待接入', tone: 'off' }
      if (model.current && model.enabled) return { text: '使用中', tone: 'live' }
      if (model.enabled) return { text: '已启用', tone: 'ok' }
      return { text: '已停用', tone: 'off' }
    },
    toggleModel(model) {
      if (!model.connected) {
        this.flash('该平台尚未接入，请先完成平台接入', 'warn')
        return
      }

      if (model.enabled && model.current) {
        model.enabled = false
        model.current = false
        const fallback = this.models.find(item => (
          item.id !== model.id &&
          item.connected &&
          item.enabled &&
          item.type === '多模态'
        ))
        if (fallback) {
          fallback.current = true
          this.flash(`已停用 ${model.name}，当前切换为 ${fallback.name}`, 'warn')
        } else {
          this.flash(`已停用 ${model.name}，当前无可用多模态模型`, 'warn')
        }
        return
      }

      model.enabled = !model.enabled
      if (model.enabled && model.type === '多模态') {
        const hasCurrent = this.models.some(item => item.enabled && item.current && item.type === '多模态')
        if (!hasCurrent) model.current = true
      }
      this.flash(`${model.enabled ? '已启用' : '已停用'} ${model.name}`, model.enabled ? 'ok' : 'warn')
    },
    enableDefaultMultiModal() {
      const model = this.models.find(item => item.connected && item.type === '多模态')
      if (!model) {
        this.flash('当前没有可用的多模态模型', 'warn')
        return
      }
      model.enabled = true
      model.current = true
      this.flash(`已启用 ${model.name}`, 'ok')
    },
    refreshUsage() {
      if (this.usageLoading) return
      this.usageLoading = true
      this.refreshTimer = window.setTimeout(() => {
        const now = new Date()
        const hh = String(now.getHours()).padStart(2, '0')
        const mm = String(now.getMinutes()).padStart(2, '0')
        this.lastUpdated = `今日 ${hh}:${mm}`
        this.usageLoading = false
        this.flash('用量数据已刷新（静态演示）', 'ok')
      }, 520)
    },
    showConnectTip() {
      this.flash('平台接入表单将在后端接口完成后开放', 'info')
    },
    showPlaceholder(name) {
      this.flash(`${name}功能待后端接口接入`, 'info')
    },
    flash(text, tone = 'ok') {
      window.clearTimeout(this.toastTimer)
      this.toast = { text, tone }
      this.toastTimer = window.setTimeout(() => {
        this.toast = null
      }, 2600)
    }
  },
  beforeUnmount() {
    window.clearTimeout(this.toastTimer)
    window.clearTimeout(this.refreshTimer)
  }
}
</script>


<style scoped>
.models-page { display: flex; flex-direction: column; gap: 16px; padding-bottom: 8px; }
.page-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 18px; flex-wrap: wrap; }
.page-head h1 { margin: 0; font-size: 26px; font-weight: 800; color: #1d2333; }
.page-head p { margin: 6px 0 0; font-size: 13px; color: #8b93a7; }
.page-actions { display: flex; align-items: center; gap: 8px; padding-top: 3px; }
.demo-badge { display: inline-flex; align-items: center; gap: 6px; height: 32px; padding: 0 11px; border-radius: 999px; color: #6b7285; background: #fff; border: 1px solid #e4e7ee; font-size: 11.5px; }
.demo-badge i { width: 6px; height: 6px; border-radius: 50%; background: #f0a63a; box-shadow: 0 0 0 3px rgba(240,166,58,.12); }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 34px; padding: 7px 13px; border-radius: 9px; border: 1px solid #e1e4ec; background: #fff; color: #3a4152; font-size: 12.5px; cursor: pointer; transition: all .15s ease; }
.btn:hover:not(:disabled) { border-color: #b9b9ec; color: #5b5bd6; }
.btn:disabled { opacity: .6; cursor: wait; }
.btn.primary { border-color: transparent; background: linear-gradient(135deg,#5b5bd6,#7c4dc4); color: #fff; box-shadow: 0 5px 14px rgba(91,91,214,.2); }
.btn.primary:hover { color: #fff; filter: brightness(1.05); }
.btn.small { min-height: 30px; padding: 5px 11px; font-size: 12px; flex-shrink: 0; }

.current-card { display: grid; grid-template-columns: minmax(0,1.55fr) minmax(280px,.8fr); gap: 28px; padding: 22px 24px; border-radius: 16px; border: 1px solid #ddd9f5; background: radial-gradient(circle at 88% 8%,rgba(124,77,196,.11),transparent 33%), linear-gradient(120deg,#f6f4ff 0%,#fbfbff 56%,#f3f7ff 100%); overflow: hidden; }
.current-main { min-width: 0; }
.current-eyebrow { display: flex; align-items: center; gap: 7px; font-size: 11.5px; font-weight: 700; letter-spacing: .4px; color: #6760b8; }
.live-dot { width: 7px; height: 7px; border-radius: 50%; background: #37a675; box-shadow: 0 0 0 4px rgba(55,166,117,.12); }
.current-model { display: flex; align-items: center; gap: 13px; margin-top: 14px; }
.provider-logo { width: 42px; height: 42px; border-radius: 12px; flex-shrink: 0; display: inline-flex; align-items: center; justify-content: center; color: #fff; font-size: 15px; font-weight: 800; }
.current-model-copy { min-width: 0; }
.current-title-row { display: flex; align-items: center; gap: 9px; flex-wrap: wrap; }
.current-title-row h2 { margin: 0; font-size: 23px; line-height: 1.2; color: #1d2333; letter-spacing: -.3px; }
.current-model-copy p { margin: 5px 0 0; font-size: 12px; color: #7c8397; }
.status-pill { display: inline-flex; align-items: center; height: 22px; padding: 0 8px; border-radius: 999px; font-size: 10.5px; font-weight: 700; white-space: nowrap; }
.status-pill.live,.status-pill.connected { color: #2c8b62; background: #e5f6ed; }
.status-pill.pending { color: #7d8497; background: #eff1f5; }
.current-meta { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 13px; margin-top: 21px; }
.current-meta > div { min-width: 0; padding-right: 10px; border-right: 1px solid rgba(91,91,214,.11); }
.current-meta > div:last-child { border-right: none; padding-right: 0; }
.current-meta span,.usage-head span,.platform-metrics span,.platform-usage-line,.usage-foot,.usage-updated { display: block; font-size: 10.5px; color: #8b93a7; }
.current-meta strong { display: block; margin-top: 5px; font-size: 12.5px; color: #343a4b; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.current-empty { min-height: 90px; margin-top: 14px; display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 16px; border-radius: 12px; background: rgba(255,255,255,.65); border: 1px dashed #cbc7e7; }
.current-empty strong { color: #343a4b; font-size: 14px; }
.current-empty p { margin: 5px 0 0; color: #8b93a7; font-size: 12px; }
.current-usage { min-width: 0; padding: 15px 17px; border-radius: 13px; background: rgba(255,255,255,.72); border: 1px solid rgba(91,91,214,.12); }
.usage-head { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
.usage-head strong { color: #5b5bd6; font-size: 12px; }
.usage-number { margin-top: 9px; font-size: 25px; font-weight: 800; color: #242a3b; letter-spacing: -.6px; }
.usage-number small { font-size: 11.5px; font-weight: 500; color: #8b93a7; }
.usage-track { height: 7px; margin-top: 13px; border-radius: 999px; overflow: hidden; background: #e9eaf2; }
.usage-track.large { margin-top: 12px; }
.usage-track > span { display: block; height: 100%; min-width: 2px; border-radius: inherit; background: linear-gradient(90deg,#5b5bd6,#9a65d8); transition: width .3s ease; }
.usage-foot { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-top: 9px; }
.usage-updated { margin-top: 12px; padding-top: 9px; border-top: 1px solid rgba(91,91,214,.09); }

.overview-grid { display: grid; grid-template-columns: repeat(4,minmax(0,1fr)); gap: 12px; }
.overview-card { min-width: 0; padding: 14px 16px; border: 1px solid #e4e7ee; border-radius: 13px; background: #fbfcfd; }
.overview-head { display: flex; align-items: center; justify-content: space-between; color: #8b93a7; font-size: 11.5px; }
.overview-head svg { color: #a4a9ba; }
.overview-card > strong { display: block; margin-top: 7px; font-size: 21px; color: #1d2333; letter-spacing: -.3px; white-space: nowrap; }
.overview-hint { display: flex; align-items: center; gap: 6px; margin-top: 8px; font-size: 11px; color: #7c8397; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.hint-dot { width: 6px; height: 6px; flex-shrink: 0; border-radius: 50%; background: #5b5bd6; }
.hint-dot.green { background: #37a675; }
.hint-dot.blue { background: #2f6fed; }
.hint-dot.amber { background: #e59b2f; }
.panel { padding: 18px 20px; border-radius: 14px; border: 1px solid #e4e7ee; background: #fff; }
.panel-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; margin-bottom: 15px; flex-wrap: wrap; }
.panel-head h2 { margin: 0; font-size: 15px; color: #2a2f3e; }
.panel-head p { margin: 4px 0 0; font-size: 11.5px; color: #8b93a7; }
.filter-tabs { display: flex; align-items: center; gap: 4px; padding: 3px; border-radius: 9px; background: #f5f6f9; border: 1px solid #ebedf3; }
.filter-tabs button { padding: 5px 10px; border-radius: 7px; color: #7c8397; font-size: 11.5px; white-space: nowrap; }
.filter-tabs button:hover { color: #3a4152; }
.filter-tabs button.active { background: #fff; color: #4f50bf; font-weight: 700; box-shadow: 0 1px 5px rgba(38,42,57,.08); }

.platform-grid { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 12px; }
.platform-card { min-width: 0; padding: 15px; border-radius: 12px; border: 1px solid #e7e9ef; background: #fcfcfd; }
.platform-card.connected { border-color: #dedaf6; background: linear-gradient(150deg,#fbfaff 0%,#fff 66%); }
.platform-head { display: flex; align-items: center; gap: 10px; }
.platform-head .provider-logo { width: 34px; height: 34px; border-radius: 10px; font-size: 12px; }
.platform-title { flex: 1; min-width: 0; }
.platform-title strong { display: block; font-size: 13px; color: #2a2f3e; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.platform-title small { display: block; margin-top: 2px; font-size: 10.5px; color: #9aa1b2; }
.platform-metrics { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 10px; margin-top: 15px; }
.platform-metrics > div { min-width: 0; }
.platform-metrics strong { display: block; margin-top: 5px; font-size: 14px; color: #303647; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.platform-metrics strong small { font-size: 10.5px; font-weight: 500; color: #8b93a7; }
.platform-card .usage-track { height: 5px; margin-top: 13px; }
.platform-usage-line { display: flex; justify-content: space-between; gap: 8px; margin-top: 6px; }
.platform-usage-line span:last-child { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.platform-footer { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-top: 13px; padding-top: 11px; border-top: 1px solid #eff1f5; }
.expiry-text { color: #8b93a7; font-size: 10.5px; white-space: nowrap; }
.expiry-text strong { color: #464d5f; font-weight: 600; }
.expiry-text em { margin-left: 5px; padding: 1px 5px; border-radius: 999px; background: #fdf3e2; color: #bd8120; font-style: normal; font-size: 9.5px; }
.platform-actions { display: flex; align-items: center; gap: 3px; }
.platform-actions button,.connect-link { padding: 3px 5px; color: #5b5bd6; font-size: 10.5px; white-space: nowrap; }
.platform-actions button:hover,.connect-link:hover { color: #4336a8; text-decoration: underline; }
.platform-placeholder { margin-top: 16px; }
.placeholder-line { display: block; width: 58%; height: 6px; border-radius: 999px; background: #eef0f4; }
.placeholder-line.wide { width: 82%; margin-bottom: 8px; }
.platform-placeholder p { margin: 14px 0 0; font-size: 11.5px; line-height: 1.6; color: #9aa1b2; }
.pending-note { font-size: 10.5px; color: #9aa1b2; }
.connect-link { font-weight: 700; }

.models-head { align-items: center; }
.model-tools { display: flex; align-items: center; gap: 7px; flex-wrap: wrap; }
.search-box { display: flex; align-items: center; gap: 6px; width: 190px; height: 32px; padding: 0 10px; border: 1px solid #e1e4ec; border-radius: 8px; background: #fff; color: #9aa1b2; }
.search-box:focus-within { border-color: #9a8ee0; }
.search-box input { width: 100%; min-width: 0; border: none; outline: none; background: transparent; color: #2a2f3e; font-size: 12px; }
.search-box input::placeholder { color: #a8aebe; }
.model-tools select { height: 32px; padding: 0 26px 0 9px; border: 1px solid #e1e4ec; border-radius: 8px; outline: none; background: #fff; color: #4d5466; font-size: 11.5px; }
.table-wrap { overflow-x: auto; }
.model-table { width: 100%; border-collapse: collapse; font-size: 12px; }
.model-table th { padding: 9px 10px; border-bottom: 1px solid #edf0f5; color: #8b93a7; font-size: 10.5px; font-weight: 600; text-align: left; white-space: nowrap; }
.model-table td { padding: 11px 10px; border-bottom: 1px solid #f2f4f8; color: #3f4658; vertical-align: middle; }
.model-table tbody tr:hover { background: #fafbfe; }
.model-table tbody tr:last-child td { border-bottom: none; }
.model-cell { display: flex; align-items: center; gap: 9px; min-width: 205px; }
.model-glyph { width: 29px; height: 29px; flex-shrink: 0; display: inline-flex; align-items: center; justify-content: center; border-radius: 8px; background: #f3f3fa; }
.model-name { min-width: 0; }
.model-name > div { display: flex; align-items: center; gap: 6px; }
.model-name strong { color: #282e3d; font-size: 12.5px; white-space: nowrap; }
.model-name small { display: block; margin-top: 2px; color: #9aa1b2; font-size: 10.5px; white-space: nowrap; }
.current-flag { display: inline-flex; align-items: center; height: 17px; padding: 0 5px; border-radius: 999px; color: #5751bf; background: #eeedff; font-size: 9.5px; font-weight: 700; }
.provider-chip,.type-chip { display: inline-flex; align-items: center; height: 22px; padding: 0 7px; border-radius: 6px; background: #f5f6f9; color: #626a7d; font-size: 10.5px; white-space: nowrap; }
.type-chip { color: #5f5aa8; background: #f1f0fc; }
.table-usage { display: flex; align-items: baseline; gap: 4px; white-space: nowrap; }
.table-usage strong { color: #353b4b; }
.table-usage span { color: #9aa1b2; font-size: 10.5px; }
.usage-track.mini { width: 76px; height: 4px; margin-top: 6px; }
.date-cell { color: #4b5264; white-space: nowrap; }
.model-table td small { display: block; margin-top: 2px; color: #9aa1b2; font-size: 10px; white-space: nowrap; }
.muted { color: #a7adbc; font-size: 11px; white-space: nowrap; }
.tag { display: inline-flex; align-items: center; height: 21px; padding: 0 7px; border-radius: 999px; font-size: 10px; font-weight: 700; white-space: nowrap; }
.tag.live { color: #4f4ab8; background: #efedff; }
.tag.ok { color: #2c8b62; background: #e7f7ee; }
.tag.off { color: #7d8497; background: #f0f1f5; }
.empty-cell { padding: 34px 0 !important; text-align: center; color: #9aa1b2 !important; }
.align-right { text-align: right !important; }
.switch { position: relative; width: 38px; height: 21px; padding: 0; border: none; border-radius: 999px; background: #d7dbe6; cursor: pointer; transition: background .18s ease; }
.switch.on { background: #4caf7d; }
.switch:disabled { opacity: .45; cursor: not-allowed; }
.switch .knob { position: absolute; top: 2px; left: 2px; width: 17px; height: 17px; border-radius: 50%; background: #fff; box-shadow: 0 1px 3px rgba(19,24,38,.18); transition: transform .18s ease; }
.switch.on .knob { transform: translateX(17px); }
.static-note { display: flex; align-items: flex-start; gap: 7px; margin-top: 14px; padding: 9px 11px; border-radius: 8px; background: #f8f8fc; color: #7d8497; font-size: 10.5px; line-height: 1.55; }
.static-note svg { flex-shrink: 0; margin-top: 1px; color: #8e86d6; }
.models-toast { position: fixed; top: 76px; right: 28px; z-index: 30; max-width: 360px; padding: 10px 14px; border-radius: 9px; color: #fff; background: #2f3547; box-shadow: 0 10px 28px rgba(24,28,40,.22); font-size: 12px; }
.models-toast.ok { background: #2f7d5c; }
.models-toast.warn { background: #9b6a1f; }
.models-toast.info { background: #4d4a9e; }
.toast-enter-active,.toast-leave-active { transition: opacity .18s ease, transform .18s ease; }
.toast-enter-from,.toast-leave-to { opacity: 0; transform: translateY(-5px); }
@media (max-width: 1280px) {
  .current-card { grid-template-columns: minmax(0,1.35fr) minmax(270px,.8fr); }
  .overview-grid { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .platform-grid { grid-template-columns: 1fr; }
}
@media (max-width: 900px) {
  .current-card { grid-template-columns: 1fr; }
  .current-meta { grid-template-columns: repeat(2,minmax(0,1fr)); }
  .current-meta > div:nth-child(2) { border-right: none; }
  .page-actions,.model-tools,.search-box { width: 100%; }
}
</style>
