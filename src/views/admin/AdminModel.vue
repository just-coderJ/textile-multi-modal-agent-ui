<template>
  <div class="model-page">
    <div class="page-head">
      <div>
        <div class="eyebrow"><span class="pulse-dot"></span> MODEL GATEWAY</div>
        <h1>模型管理</h1>
        <p>按平台统一管理模型接入、额度、到期时间与当前使用状态</p>
      </div>
      <div class="head-actions">
        <button class="ghost-btn" type="button" :disabled="loading" @click="loadData">
          {{ loading ? '同步中...' : '刷新' }}
        </button>
        <button class="primary-btn" type="button" @click="openCreate">
          <AppIcon name="plus" :size="15" />
          接入模型
        </button>
      </div>
    </div>

    <div class="platform-bar">
      <button
        class="platform-tab"
        :class="{ active: activePlatform === 'all' }"
        type="button"
        @click="activePlatform = 'all'"
      >
        <span class="platform-logo all">全</span>
        <span class="platform-copy">
          <strong>全部平台</strong>
          <small>{{ models.length }} 个模型</small>
        </span>
      </button>
      <button
        v-for="platform in platforms"
        :key="platform.code"
        class="platform-tab"
        :class="{ active: activePlatform === platform.code }"
        type="button"
        @click="activePlatform = platform.code"
      >
        <span class="platform-logo">{{ platformMark(platform) }}</span>
        <span class="platform-copy">
          <strong>{{ platform.name }}</strong>
          <small>{{ platform.total }} 个模型</small>
        </span>
      </button>
      <div class="platform-tip">
        <span class="pulse-dot"></span>
        当前运行平台
        <strong>{{ primaryPlatformName }}</strong>
      </div>
    </div>

    <div v-if="error" class="error-banner">
      <span>{{ error }}</span>
      <button type="button" @click="loadData">重试</button>
    </div>

    <div class="summary-grid">
      <article v-for="card in statCards" :key="card.label" class="summary-card" :class="card.tone">
        <div class="summary-label">{{ card.label }}</div>
        <div class="summary-value">{{ card.value }}<small>{{ card.unit }}</small></div>
        <div class="summary-foot">{{ card.hint }}</div>
      </article>
    </div>

    <section class="current-card">
      <div class="section-head">
        <div>
          <h2>当前使用模型</h2>
          <p>不同模型类型各自生效的当前接入配置</p>
        </div>
        <span class="live-tag"><span class="pulse-dot"></span> 实时生效</span>
      </div>
      <div v-if="currentModels.length" class="current-grid">
        <div v-for="item in currentModels" :key="item.id" class="current-item">
          <div class="current-top">
            <span class="type-pill" :class="item.model_type">{{ typeLabel(item.model_type) }}</span>
            <span class="current-flag">使用中</span>
          </div>
          <div class="current-name">{{ item.model_name }}</div>
          <code class="current-code">{{ item.model_code }}</code>
          <div class="current-meta">
            <span>{{ item.platform_name }}</span>
            <span>本月 {{ formatUsage(item) }} {{ usageUnitLabel(item.usage_unit) }}</span>
          </div>
        </div>
      </div>
      <div v-else class="empty-inline">尚未设置当前模型，请在下方模型列表中启用并设为当前。</div>
    </section>

    <section class="model-card">
      <div class="table-toolbar">
        <label class="search-box">
          <AppIcon name="search" :size="14" />
          <input v-model="keyword" type="text" placeholder="搜索模型名称 / 编码" />
        </label>
        <div class="filter-row">
          <select v-model="typeFilter" class="filter-select">
            <option value="all">全部类型</option>
            <option v-for="type in modelTypes" :key="type.value" :value="type.value">{{ type.label }}</option>
          </select>
          <select v-model="statusFilter" class="filter-select">
            <option value="all">全部状态</option>
            <option value="1">已启用</option>
            <option value="0">已停用</option>
          </select>
          <span class="result-count">共 {{ filteredModels.length }} 条</span>
        </div>
      </div>

      <div class="table-scroll">
        <table class="model-table">
          <thead>
            <tr>
              <th>模型</th>
              <th>平台</th>
              <th>模型类型</th>
              <th>剩余额度</th>
              <th>到期时间</th>
              <th>当前使用</th>
              <th>状态</th>
              <th class="col-actions">操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in filteredModels" :key="row.id">
              <td>
                <div class="model-identity">
                  <span class="model-avatar">{{ modelInitial(row) }}</span>
                  <div class="model-copy">
                    <strong>{{ row.model_name }}</strong>
                    <code>{{ row.model_code }}</code>
                  </div>
                </div>
              </td>
              <td><span class="platform-chip">{{ row.platform_name || '阿里云百炼' }}</span></td>
              <td><span class="type-pill" :class="row.model_type">{{ typeLabel(row.model_type) }}</span></td>
              <td class="usage-cell">
                <div class="usage-head">
                  <strong>{{ quotaText(row) }}</strong>
                  <span>本月已用 {{ formatUsage(row) }} {{ usageUnitLabel(row.usage_unit) }}</span>
                </div>
                <div class="usage-track">
                  <span :class="usageTone(row)" :style="{ width: usagePercent(row) + '%' }"></span>
                </div>
              </td>
              <td>
                <div class="expiry-main" :class="expiryTone(row)">{{ expiryText(row) }}</div>
                <div class="expiry-date">{{ formatDate(row.expire_time) }}</div>
              </td>
              <td>
                <span v-if="row.is_current === 1" class="current-badge"><AppIcon name="check" :size="12" /> 当前</span>
                <button
                  v-else-if="row.status === 1"
                  class="text-btn"
                  type="button"
                  @click="setCurrent(row)"
                >设为当前</button>
                <span v-else class="muted-text">—</span>
              </td>
              <td>
                <div class="status-cell">
                  <button
                    class="switch"
                    :class="{ on: row.status === 1 }"
                    type="button"
                    :disabled="row.__saving"
                    :aria-label="row.status === 1 ? '停用模型' : '启用模型'"
                    @click="toggleStatus(row)"
                  ><span></span></button>
                  <span>{{ row.status === 1 ? '已启用' : '已停用' }}</span>
                </div>
              </td>
              <td class="col-actions">
                <button class="text-btn" type="button" @click="openEdit(row)">编辑</button>
                <button class="text-btn danger" type="button" @click="removeModel(row)">删除</button>
              </td>
            </tr>
            <tr v-if="!filteredModels.length">
              <td colspan="8" class="empty-cell">
                {{ loading ? '正在加载模型...' : '没有匹配的模型，试试调整筛选条件' }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <div v-if="showForm" class="modal-mask" @click.self="closeForm">
      <div class="model-modal">
        <div class="modal-head">
          <div>
            <div class="eyebrow">{{ formMode === 'create' ? 'NEW MODEL' : 'EDIT MODEL' }}</div>
            <h3>{{ formMode === 'create' ? '接入新模型' : '编辑模型配置' }}</h3>
          </div>
          <button class="modal-close" type="button" @click="closeForm">×</button>
        </div>
        <div class="modal-body">
          <div class="form-section">
            <div class="form-section-title">基础信息</div>
            <div class="form-grid">
              <label class="form-item">
                <span>模型平台</span>
                <select v-model="form.platform_code" class="form-input" @change="syncPlatformName">
                  <option v-for="platform in platformOptions" :key="platform.value" :value="platform.value">
                    {{ platform.label }}
                  </option>
                </select>
              </label>
              <label class="form-item">
                <span>平台名称</span>
                <input v-model="form.platform_name" class="form-input" type="text" placeholder="阿里云百炼" />
              </label>
              <label class="form-item">
                <span>模型类型</span>
                <select v-model="form.model_type" class="form-input">
                  <option v-for="type in modelTypes" :key="type.value" :value="type.value">{{ type.label }}</option>
                </select>
              </label>
              <label class="form-item">
                <span>模型名称</span>
                <input v-model="form.model_name" class="form-input" type="text" placeholder="Qwen Omni Flash" />
              </label>
              <label class="form-item">
                <span>模型编码</span>
                <input v-model="form.model_code" class="form-input" type="text" placeholder="qwen3-omni-flash" />
              </label>
              <label class="form-item">
                <span>接口地址</span>
                <input v-model="form.base_url" class="form-input" type="text" placeholder="https://dashscope.aliyuncs.com" />
              </label>
            </div>
          </div>

          <div class="form-section">
            <div class="form-section-title">额度与有效期</div>
            <div class="form-grid three">
              <label class="form-item">
                <span>周期额度</span>
                <input v-model.number="form.quota_total" class="form-input" type="number" min="0" />
              </label>
              <label class="form-item">
                <span>额度单位</span>
                <select v-model="form.usage_unit" class="form-input">
                  <option value="tokens">tokens</option>
                  <option value="times">times / 次</option>
                </select>
              </label>
              <label class="form-item">
                <span>到期时间</span>
                <input v-model="form.expire_time" class="form-input" type="date" />
              </label>
              <label class="form-item">
                <span>Temperature</span>
                <input v-model.number="form.temperature" class="form-input" type="number" step="0.1" min="0" max="2" />
              </label>
              <label class="form-item">
                <span>Max Tokens</span>
                <input v-model.number="form.max_tokens" class="form-input" type="number" min="1" />
              </label>
            </div>
          </div>

          <div class="form-section">
            <div class="form-section-title">接入凭证与备注</div>
            <label class="form-item">
              <span>API Key</span>
              <input v-model="form.api_key" class="form-input" type="password" placeholder="留空则沿用 application 配置" />
            </label>
            <label class="form-item">
              <span>备注</span>
              <textarea v-model="form.remark" class="form-input" rows="3" placeholder="例如：综合问答图片理解"></textarea>
            </label>
          </div>

          <div class="form-switches">
            <label class="check-item">
              <input v-model="form.status" type="checkbox" :true-value="1" :false-value="0" />
              启用该模型
            </label>
            <label class="check-item">
              <input v-model="form.is_current" type="checkbox" :true-value="1" :false-value="0" />
              设为该类型当前模型
            </label>
          </div>
          <div v-if="formError" class="form-error">{{ formError }}</div>
        </div>
        <div class="modal-foot">
          <button class="ghost-btn" type="button" :disabled="saving" @click="closeForm">取消</button>
          <button class="primary-btn" type="button" :disabled="saving" @click="submitForm">
            {{ saving ? '保存中...' : '保存配置' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import AppIcon from '../../components/AppIcon.vue'
import { modelApi, fetchModelOverview, updateModelStatus, activateModel } from '../../api/adminApi.js'
import { store } from '../../store/index.js'

const MODEL_TYPES = [
  { value: 'chat', label: '文本模型' },
  { value: 'multimodal', label: '多模态模型' },
  { value: 'pdf', label: '文档理解' },
  { value: 'embedding', label: '向量模型' },
  { value: 'streaming', label: '流式对话' },
  { value: 'asr', label: '语音模型' }
]

const PLATFORM_OPTIONS = [
  { value: 'bailian', label: '阿里云百炼', name: '阿里云百炼' },
  { value: 'openai', label: 'OpenAI', name: 'OpenAI' },
  { value: 'zhipu', label: '智谱 AI', name: '智谱 AI' },
  { value: 'custom', label: '自定义平台', name: '自定义平台' }
]

function dateInputAfterDays(days) {
  const date = new Date()
  date.setDate(date.getDate() + days)
  const pad = value => String(value).padStart(2, '0')
  return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`
}

function createEmptyForm() {
  return {
    platform_code: 'bailian',
    platform_name: '阿里云百炼',
    model_name: '',
    model_code: '',
    model_type: 'chat',
    base_url: '',
    api_key: '',
    temperature: 0.7,
    max_tokens: 2048,
    quota_total: 0,
    usage_unit: 'tokens',
    expire_time: dateInputAfterDays(30),
    status: 1,
    is_current: 0,
    remark: ''
  }
}

export default {
  name: 'AdminModel',
  components: { AppIcon },
  data() {
    return {
      loading: false,
      error: '',
      models: [],
      summary: {},
      platforms: [],
      currentModels: [],
      activePlatform: 'all',
      keyword: '',
      typeFilter: 'all',
      statusFilter: 'all',
      showForm: false,
      formMode: 'create',
      form: createEmptyForm(),
      saving: false,
      formError: ''
    }
  },
  computed: {
    modelTypes() {
      return MODEL_TYPES
    },
    platformOptions() {
      return PLATFORM_OPTIONS
    },
    primaryPlatformName() {
      const current = this.currentModels[0]
      return current && current.platform_name ? current.platform_name : '阿里云百炼'
    },
    filteredModels() {
      const keyword = this.keyword.trim().toLowerCase()
      return this.models.filter(row => {
        if (this.activePlatform !== 'all' && row.platform_code !== this.activePlatform) return false
        if (this.typeFilter !== 'all' && row.model_type !== this.typeFilter) return false
        if (this.statusFilter !== 'all' && String(row.status) !== this.statusFilter) return false
        if (!keyword) return true
        return `${row.model_name || ''} ${row.model_code || ''}`.toLowerCase().includes(keyword)
      })
    },
    statCards() {
      const summary = this.summary || {}
      return [
        {
          label: '已接入模型',
          value: summary.total || 0,
          unit: '个',
          hint: `${summary.enabled || 0} 个已启用 · ${summary.platformCount || 0} 个平台`,
          tone: 'featured'
        },
        {
          label: '当前使用中',
          value: summary.current || 0,
          unit: '个',
          hint: '各类型当前生效的模型',
          tone: ''
        },
        {
          label: '使用率超 50%',
          value: summary.usageWarn || 0,
          unit: '个',
          hint: `其中 ${summary.usageDanger || 0} 个已超 80%`,
          tone: 'warn'
        },
        {
          label: '额度用尽 / 过期',
          value: summary.unavailable || 0,
          unit: '个',
          hint: '建议及时切换或续期',
          tone: 'danger'
        }
      ]
    }
  },
  created() {
    this.loadData()
  },
  methods: {
    async loadData() {
      this.loading = true
      this.error = ''
      try {
        const data = await fetchModelOverview()
        this.models = Array.isArray(data.models) ? data.models : []
        this.summary = data.summary || {}
        this.platforms = Array.isArray(data.platforms) ? data.platforms : []
        this.currentModels = Array.isArray(data.currentModels) ? data.currentModels : []
      } catch (error) {
        this.error = error.message || '模型数据加载失败'
      } finally {
        this.loading = false
      }
    },
    typeLabel(value) {
      const item = MODEL_TYPES.find(type => type.value === value)
      return item ? item.label : value || '未知类型'
    },
    platformMark(platform) {
      const name = platform.name || platform.code || '平'
      return name.slice(0, 1)
    },
    modelInitial(row) {
      const source = row.model_code || row.model_name || 'M'
      const parts = String(source).split(/[-_.]/).filter(Boolean)
      return (parts[0] || 'M').slice(0, 2).toUpperCase()
    },
    formatTokens(value) {
      const num = Number(value || 0)
      if (num >= 100000000) return `${(num / 100000000).toFixed(1)} 亿`
      if (num >= 10000) {
        const text = num / 10000
        return `${text >= 100 ? text.toFixed(0) : text.toFixed(1)} 万`
      }
      return num.toLocaleString('zh-CN')
    },
    formatDate(value) {
      if (value == null || value === '') return '未设置'
      const date = new Date(value)
      if (Number.isNaN(date.getTime())) return String(value)
      const pad = number => String(number).padStart(2, '0')
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`
    },
    toDateInput(value) {
      if (value == null || value === '') return ''
      const date = new Date(value)
      if (Number.isNaN(date.getTime())) return String(value).slice(0, 10)
      const pad = number => String(number).padStart(2, '0')
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`
    },
    usagePercent(row) {
      const quota = Number(row.quota_total || 0)
      if (quota <= 0) return 0
      return Math.min(100, Math.round((this.usedValue(row) / quota) * 100))
    },
    usageTone(row) {
      const percent = this.usagePercent(row)
      if (percent >= 80) return 'danger'
      if (percent >= 50) return 'warn'
      return 'normal'
    },
    quotaText(row) {
      const quota = Number(row.quota_total || 0)
      if (quota <= 0) return '未配置额度'
      const remaining = Math.max(0, quota - this.usedValue(row))
      const unit = this.usageUnitLabel(row.usage_unit)
      return `剩 ${this.formatTokens(remaining)} / 共 ${this.formatTokens(quota)} ${unit}`
    },
    usedValue(row) {
      return row.usage_unit === 'times'
        ? Number(row.call_count || 0)
        : Number(row.used_tokens || 0)
    },
    formatUsage(row) {
      return this.formatTokens(this.usedValue(row))
    },
    usageUnitLabel(unit) {
      return unit === 'times' ? '次' : 'tokens'
    },
    expiryText(row) {
      if (!row.expire_time) return '长期有效'
      const expire = new Date(row.expire_time)
      if (Number.isNaN(expire.getTime())) return '长期有效'
      const today = new Date()
      today.setHours(0, 0, 0, 0)
      expire.setHours(0, 0, 0, 0)
      const days = Math.round((expire.getTime() - today.getTime()) / 86400000)
      if (days < 0) return '已到期'
      if (days === 0) return '今天到期'
      return `剩余 ${days} 天`
    },
    expiryTone(row) {
      if (!row.expire_time) return ''
      const expire = new Date(row.expire_time)
      if (Number.isNaN(expire.getTime())) return ''
      const days = Math.ceil((expire.getTime() - Date.now()) / 86400000)
      if (days < 0) return 'danger'
      if (days <= 7) return 'warn'
      return ''
    },
    syncPlatformName() {
      const platform = PLATFORM_OPTIONS.find(item => item.value === this.form.platform_code)
      if (platform) this.form.platform_name = platform.name
    },
    openCreate() {
      this.formMode = 'create'
      this.form = createEmptyForm()
      this.formError = ''
      this.showForm = true
    },
    openEdit(row) {
      this.formMode = 'edit'
      this.form = {
        id: row.id,
        platform_code: row.platform_code || 'bailian',
        platform_name: row.platform_name || '阿里云百炼',
        model_name: row.model_name || '',
        model_code: row.model_code || '',
        model_type: row.model_type || 'chat',
        base_url: row.base_url || '',
        api_key: row.api_key || '',
        temperature: row.temperature == null ? 0.7 : Number(row.temperature),
        max_tokens: row.max_tokens == null ? 2048 : Number(row.max_tokens),
        quota_total: row.quota_total == null ? 0 : Number(row.quota_total),
        usage_unit: row.usage_unit || 'tokens',
        expire_time: this.toDateInput(row.expire_time),
        status: row.status == null ? 1 : Number(row.status),
        is_current: row.is_current == null ? 0 : Number(row.is_current),
        remark: row.remark || ''
      }
      this.formError = ''
      this.showForm = true
    },
    closeForm() {
      if (this.saving) return
      this.showForm = false
    },
    async submitForm() {
      if (!this.form.model_name.trim() || !this.form.model_code.trim()) {
        this.formError = '模型名称与模型编码不能为空'
        return
      }
      if (!this.form.platform_name.trim()) {
        this.formError = '平台名称不能为空'
        return
      }
      this.saving = true
      this.formError = ''
      const payload = {
        ...this.form,
        temperature: this.form.temperature === '' ? null : Number(this.form.temperature),
        max_tokens: this.form.max_tokens === '' ? null : Number(this.form.max_tokens),
        quota_total: Number(this.form.quota_total || 0),
        status: Number(this.form.status),
        is_current: Number(this.form.is_current),
        expire_time: this.form.expire_time
          ? new Date(`${this.form.expire_time}T23:59:59`).getTime()
          : null
      }
      try {
        if (this.formMode === 'create') {
          await modelApi.create(payload)
          store.notify('模型已接入')
        } else {
          await modelApi.update(payload)
          store.notify('模型配置已更新')
        }
        this.showForm = false
        await this.loadData()
      } catch (error) {
        this.formError = error.message || '保存失败'
      } finally {
        this.saving = false
      }
    },
    async toggleStatus(row) {
      const next = row.status === 1 ? 0 : 1
      if (next === 0 && row.is_current === 1) {
        const confirmed = window.confirm('该模型当前正在使用。停用后将取消当前使用标记，且该模型类型将暂时没有可用模型。确认停用？')
        if (!confirmed) return
      }
      row.__saving = true
      try {
        await updateModelStatus(row.id, next)
        store.notify(next === 1 ? '模型已启用' : '模型已停用')
        await this.loadData()
      } catch (error) {
        store.notify(error.message || '状态更新失败', 'error')
      } finally {
        row.__saving = false
      }
    },
    async setCurrent(row) {
      try {
        await activateModel(row.id)
        store.notify(`${row.model_name} 已设为当前${this.typeLabel(row.model_type)}`)
        await this.loadData()
      } catch (error) {
        store.notify(error.message || '切换失败', 'error')
      }
    },
    async removeModel(row) {
      const tip = row.is_current === 1 ? '该模型正在使用，删除后需重新指定当前模型。' : ''
      const confirmed = window.confirm(`确认删除模型「${row.model_name}」？${tip}`)
      if (!confirmed) return
      try {
        await modelApi.remove(row.id)
        store.notify('模型已删除')
        await this.loadData()
      } catch (error) {
        store.notify(error.message || '删除失败', 'error')
      }
    }
  }
}
</script>

<style scoped>
.model-page {
  color: #1d2333;
}

.page-head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 20px;
}

.eyebrow {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 10.5px;
  font-weight: 700;
  letter-spacing: 1.3px;
  color: #64748b;
  margin-bottom: 8px;
}

.page-head h1 {
  margin: 0;
  font-size: 30px;
  line-height: 1.1;
  font-weight: 800;
  letter-spacing: -0.5px;
  color: #111827;
}

.page-head p {
  margin: 8px 0 0;
  font-size: 13px;
  color: #7b8496;
}

.pulse-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 0 4px rgba(34, 197, 94, 0.12);
  flex-shrink: 0;
}

.head-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.ghost-btn,
.primary-btn {
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  border-radius: 9px;
  padding: 0 16px;
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.16s ease;
}

.ghost-btn {
  color: #3f4a5f;
  background: #fff;
  border: 1px solid #dde2ea;
}

.ghost-btn:hover:not(:disabled) {
  border-color: #93b4ff;
  color: #2563eb;
}

.primary-btn {
  color: #fff;
  background: #2563eb;
  border: 1px solid #2563eb;
  box-shadow: 0 6px 16px rgba(37, 99, 235, 0.18);
}

.primary-btn:hover:not(:disabled) {
  background: #1d4ed8;
  border-color: #1d4ed8;
}

.ghost-btn:disabled,
.primary-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.platform-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 22px;
  padding: 10px;
  border-radius: 14px;
  background: #fff;
  border: 1px solid #e5e9f0;
  overflow-x: auto;
}

.platform-tab {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 8px 13px;
  border-radius: 10px;
  border: 1px solid transparent;
  background: transparent;
  cursor: pointer;
  text-align: left;
  flex-shrink: 0;
  transition: all 0.15s ease;
}

.platform-tab:hover {
  background: #f6f8fc;
}

.platform-tab.active {
  background: #eff5ff;
  border-color: #bfd3ff;
}

.platform-logo {
  width: 30px;
  height: 30px;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 800;
  color: #fff;
  background: linear-gradient(135deg, #2563eb, #7c3aed);
}

.platform-logo.all {
  background: linear-gradient(135deg, #0f172a, #475569);
}

.platform-copy {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.platform-copy strong {
  font-size: 12.5px;
  color: #263044;
  white-space: nowrap;
}

.platform-copy small {
  font-size: 10.5px;
  color: #8a94a6;
}

.platform-tip {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 0 10px;
  font-size: 11.5px;
  color: #8a94a6;
  white-space: nowrap;
}

.platform-tip strong {
  color: #2563eb;
}

.error-banner {
  margin-top: 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 10px 14px;
  border-radius: 10px;
  background: #fff5f5;
  border: 1px solid #fecaca;
  color: #b42318;
  font-size: 12.5px;
}

.error-banner button {
  border: none;
  background: transparent;
  color: #b42318;
  font-weight: 700;
  cursor: pointer;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px;
  margin-top: 16px;
}

.summary-card {
  padding: 17px 18px 16px;
  border-radius: 14px;
  background: #fff;
  border: 1px solid #e5e9f0;
  min-height: 108px;
}

.summary-card.featured {
  background: linear-gradient(145deg, #f2f7ff, #eaf2ff);
  border-color: #bcd2ff;
}

.summary-card.warn {
  background: #fffaf0;
  border-color: #fde7b0;
}

.summary-card.danger {
  background: #fff6f6;
  border-color: #fecaca;
}

.summary-label {
  font-size: 12px;
  color: #6f7a8c;
}

.summary-value {
  margin-top: 12px;
  font-size: 28px;
  line-height: 1;
  font-weight: 800;
  color: #111827;
  letter-spacing: -0.6px;
}

.summary-value small {
  margin-left: 5px;
  font-size: 11px;
  font-weight: 500;
  color: #8a94a6;
}

.summary-foot {
  margin-top: 11px;
  font-size: 11px;
  color: #8a94a6;
}

.current-card,
.model-card {
  margin-top: 16px;
  border-radius: 14px;
  background: #fff;
  border: 1px solid #e5e9f0;
  overflow: hidden;
}

.section-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14px;
  padding: 18px 20px 14px;
}

.section-head h2 {
  margin: 0;
  font-size: 15px;
  font-weight: 700;
  color: #172033;
}

.section-head p {
  margin: 5px 0 0;
  font-size: 12px;
  color: #8a94a6;
}

.live-tag {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 4px 9px;
  border-radius: 999px;
  background: #f0fdf4;
  color: #15803d;
  font-size: 10.5px;
  font-weight: 600;
}

.current-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 12px;
  padding: 0 20px 20px;
}

.current-item {
  padding: 14px;
  border-radius: 11px;
  border: 1px solid #e8edf5;
  background: #fbfcff;
}

.current-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.current-flag {
  font-size: 10.5px;
  font-weight: 700;
  color: #16a34a;
}

.current-name {
  margin-top: 11px;
  font-size: 14px;
  font-weight: 700;
  color: #1d2333;
}

.current-code {
  display: inline-block;
  margin-top: 4px;
  font-size: 11.5px;
  color: #2563eb;
  background: transparent;
}

.current-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px dashed #e6ebf3;
  font-size: 10.5px;
  color: #8a94a6;
}

.empty-inline {
  padding: 0 20px 22px;
  font-size: 12.5px;
  color: #8a94a6;
}

.table-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 14px 18px;
  border-bottom: 1px solid #eef1f6;
}

.search-box {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 270px;
  height: 34px;
  padding: 0 11px;
  border-radius: 9px;
  background: #f6f8fb;
  border: 1px solid #e5e9f0;
  color: #8a94a6;
}

.search-box:focus-within {
  background: #fff;
  border-color: #93b4ff;
}

.search-box input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  background: transparent;
  font-size: 12.5px;
  color: #263044;
}

.filter-row {
  display: flex;
  align-items: center;
  gap: 9px;
}

.filter-select {
  height: 34px;
  padding: 0 9px;
  border-radius: 8px;
  border: 1px solid #e1e6ef;
  background: #fff;
  color: #445067;
  font-size: 12px;
  outline: none;
}

.result-count {
  font-size: 11.5px;
  color: #8a94a6;
}

.table-scroll {
  overflow-x: auto;
}

.model-table {
  width: 100%;
  min-width: 1020px;
  border-collapse: collapse;
}

.model-table th {
  padding: 10px 16px;
  text-align: left;
  font-size: 11px;
  font-weight: 600;
  color: #8a94a6;
  background: #f8fafc;
  border-bottom: 1px solid #eef1f6;
  white-space: nowrap;
}

.model-table td {
  padding: 14px 16px;
  border-bottom: 1px solid #f0f3f8;
  vertical-align: middle;
  font-size: 12.5px;
  color: #3f4a5f;
}

.model-table tbody tr:hover td {
  background: #fbfcff;
}

.model-table tbody tr:last-child td {
  border-bottom: none;
}

.model-identity {
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 190px;
}

.model-avatar {
  width: 32px;
  height: 32px;
  border-radius: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 10.5px;
  font-weight: 800;
  color: #2563eb;
  background: #eff5ff;
  border: 1px solid #dce8ff;
}

.model-copy {
  min-width: 0;
}

.model-copy strong {
  display: block;
  font-size: 12.5px;
  color: #1d2333;
}

.model-copy code {
  display: block;
  margin-top: 3px;
  font-size: 10.5px;
  color: #8a94a6;
}

.platform-chip {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 6px;
  background: #f6f8fb;
  color: #556176;
  font-size: 10.5px;
  white-space: nowrap;
}

.type-pill {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 999px;
  font-size: 10.5px;
  font-weight: 600;
  white-space: nowrap;
  color: #475569;
  background: #f1f5f9;
}

.type-pill.multimodal {
  color: #7c3aed;
  background: #f4efff;
}

.type-pill.pdf {
  color: #b45309;
  background: #fff7e6;
}

.type-pill.embedding {
  color: #0f766e;
  background: #ecfdf5;
}

.type-pill.streaming {
  color: #0369a1;
  background: #eff8ff;
}

.type-pill.asr {
  color: #be123c;
  background: #fff1f3;
}

.usage-cell {
  min-width: 200px;
}

.usage-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.usage-head strong {
  font-size: 11.5px;
  color: #344054;
  font-weight: 600;
}

.usage-head span {
  font-size: 10.5px;
  color: #8a94a6;
  white-space: nowrap;
}

.usage-track {
  height: 5px;
  margin-top: 8px;
  border-radius: 999px;
  background: #eef1f6;
  overflow: hidden;
}

.usage-track span {
  display: block;
  height: 100%;
  border-radius: 999px;
  background: #2563eb;
}

.usage-track span.warn {
  background: #f59e0b;
}

.usage-track span.danger {
  background: #ef4444;
}

.expiry-main {
  font-size: 12px;
  font-weight: 600;
  color: #344054;
  white-space: nowrap;
}

.expiry-main.warn {
  color: #b45309;
}

.expiry-main.danger {
  color: #dc2626;
}

.expiry-date {
  margin-top: 3px;
  font-size: 10.5px;
  color: #8a94a6;
}

.current-badge {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  padding: 3px 8px;
  border-radius: 999px;
  background: #ecfdf5;
  color: #15803d;
  font-size: 10.5px;
  font-weight: 700;
  white-space: nowrap;
}

.status-cell {
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.status-cell span {
  font-size: 11px;
  color: #6f7a8c;
}

.switch {
  width: 34px;
  height: 19px;
  padding: 2px;
  border-radius: 999px;
  border: none;
  background: #d5dbe5;
  cursor: pointer;
  transition: background 0.16s ease;
}

.switch span {
  display: block;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.22);
  transition: transform 0.16s ease;
}

.switch.on {
  background: #2563eb;
}

.switch.on span {
  transform: translateX(15px);
}

.switch:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.text-btn {
  border: none;
  background: transparent;
  color: #2563eb;
  font-size: 11.5px;
  cursor: pointer;
  padding: 2px 5px;
}

.text-btn:hover {
  text-decoration: underline;
}

.text-btn.danger {
  color: #dc2626;
}

.muted-text {
  color: #c1c7d2;
}

.col-actions {
  white-space: nowrap;
  width: 122px;
}

.empty-cell {
  text-align: center;
  padding: 38px 20px !important;
  color: #8a94a6 !important;
}

.modal-mask {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(15, 23, 42, 0.44);
  backdrop-filter: blur(2px);
}

.model-modal {
  width: 680px;
  max-width: calc(100vw - 40px);
  max-height: calc(100vh - 60px);
  overflow: auto;
  border-radius: 16px;
  background: #fff;
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.26);
}

.modal-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14px;
  padding: 20px 22px 16px;
  border-bottom: 1px solid #eef1f6;
}

.modal-head .eyebrow {
  margin-bottom: 5px;
}

.modal-head h3 {
  margin: 0;
  font-size: 18px;
  color: #111827;
}

.modal-close {
  border: none;
  background: transparent;
  color: #8a94a6;
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
}

.modal-body {
  padding: 20px 22px 4px;
}

.form-section {
  margin-bottom: 20px;
}

.form-section-title {
  margin-bottom: 11px;
  font-size: 12px;
  font-weight: 700;
  color: #1d2333;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.form-grid.three {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}

.form-item {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 11.5px;
  color: #5d687b;
}

.form-input {
  width: 100%;
  box-sizing: border-box;
  min-height: 34px;
  padding: 7px 10px;
  border-radius: 8px;
  border: 1px solid #dfe4ed;
  background: #fff;
  color: #263044;
  font-size: 12.5px;
  outline: none;
  font-family: inherit;
}

.form-input:focus {
  border-color: #93b4ff;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.08);
}

textarea.form-input {
  resize: vertical;
}

.form-switches {
  display: flex;
  align-items: center;
  gap: 22px;
  padding: 12px 14px;
  border-radius: 9px;
  background: #f8fafc;
  border: 1px solid #eef1f6;
}

.check-item {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 12px;
  color: #445067;
}

.check-item input {
  accent-color: #2563eb;
}

.form-error {
  margin-top: 12px;
  font-size: 12px;
  color: #dc2626;
}

.modal-foot {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  padding: 16px 22px 20px;
}

@media (max-width: 1100px) {
  .summary-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .platform-tip {
    display: none;
  }
}

@media (max-width: 760px) {
  .page-head {
    align-items: flex-start;
    flex-direction: column;
  }

  .table-toolbar {
    align-items: stretch;
    flex-direction: column;
  }

  .search-box {
    width: auto;
  }

  .form-grid,
  .form-grid.three {
    grid-template-columns: 1fr;
  }
}
</style>
