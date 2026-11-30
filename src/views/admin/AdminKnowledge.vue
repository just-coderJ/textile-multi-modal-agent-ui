<template>
  <div class="kb-page">
    <!-- 上传区 -->
    <section class="kb-card">
      <div class="kb-card-head">
        <AppIcon name="upload" :size="16" />
        <div>
          <strong>上传知识库文档</strong>
          <small>支持 .md / .doc / .docx / .txt / .pdf，单文件 ≤ 20MB；上传后自动切片并向量化，供综合问答检索</small>
        </div>
      </div>
      <div class="kb-upload-row">
        <label class="kb-select">
          <span>分类</span>
          <select v-model="kbType">
            <option value="business">业务知识</option>
            <option value="process">工艺知识</option>
            <option value="competitor">竞品资料</option>
          </select>
        </label>
        <label class="kb-file" :class="{ dragging }">
          <AppIcon name="file" :size="15" />
          <span>{{ file ? file.name : '选择文件（md / word / txt / pdf）' }}</span>
          <input
            type="file"
            :accept="ALLOWED_EXTS"
            @change="onFileChange"
          />
        </label>
        <button class="kb-btn primary" :disabled="!file || uploading" @click="doUpload">
          <AppIcon :name="uploading ? 'tasks' : 'plus'" :size="14" />
          <span>{{ uploading ? '上传并向量化中…' : '上传' }}</span>
        </button>
      </div>
      <p v-if="message" :class="['kb-msg', messageType]">{{ message }}</p>
    </section>

    <!-- 列表区 -->
    <section class="kb-card">
      <div class="kb-card-head">
        <AppIcon name="database" :size="16" />
        <div>
          <strong>文档列表</strong>
          <small>共 {{ docs.length }} 篇；停用后立即从检索向量库移除，启用会重新向量化</small>
        </div>
        <button class="kb-btn ghost refresh" :disabled="loading" @click="loadList">
          <AppIcon name="tasks" :size="14" />
          <span>{{ loading ? '加载中…' : '刷新' }}</span>
        </button>
      </div>

      <div class="kb-table-wrap">
        <table class="kb-table">
          <thead>
            <tr>
              <th>文档名称</th>
              <th>分类</th>
              <th>向量化</th>
              <th>启用</th>
              <th>更新时间</th>
              <th class="col-actions">操作</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loading && !docs.length">
              <td colspan="6" class="kb-empty">加载中…</td>
            </tr>
            <tr v-else-if="!docs.length">
              <td colspan="6" class="kb-empty">暂无知识库文档，请先上传</td>
            </tr>
            <tr v-for="doc in docs" v-else :key="doc.id">
              <td class="col-name" :title="doc.doc_name">{{ doc.doc_name }}</td>
              <td>{{ kbTypeLabel(doc.kb_type) }}</td>
              <td>
                <span :class="['tag', statusTag(doc.status).tag]">{{ statusTag(doc.status).text }}</span>
              </td>
              <td>
                <button
                  class="switch"
                  :class="{ on: doc.enabled === 1 }"
                  :disabled="busyId === doc.id"
                  :title="doc.enabled === 1 ? '点击停用' : '点击启用'"
                  @click="toggleEnabled(doc)"
                >
                  <span class="knob"></span>
                </button>
              </td>
              <td class="col-time">{{ formatTime(doc.update_time) }}</td>
              <td class="col-actions">
                <button class="kb-btn tiny" :disabled="busyId === doc.id" @click="doReindex(doc)">重索引</button>
                <button class="kb-btn tiny danger" :disabled="busyId === doc.id" @click="doDelete(doc)">删除</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<script>
import AppIcon from '../../components/AppIcon.vue'
import { knowledgeApi } from '../../api/adminApi.js'

const KB_TYPE_LABELS = {
  business: '业务知识',
  process: '工艺知识',
  competitor: '竞品资料'
}

const ALLOWED_EXTS = ['md', 'txt', 'pdf', 'doc', 'docx']
const MAX_FILE_SIZE = 20 * 1024 * 1024

export default {
  name: 'AdminKnowledge',
  components: { AppIcon },
  data() {
    return {
      docs: [],
      kbType: 'business',
      file: null,
      uploading: false,
      loading: false,
      busyId: null,
      dragging: false,
      message: '',
      messageType: 'ok'
    }
  },
  mounted() {
    this.loadList()
  },
  methods: {
    kbTypeLabel(type) {
      return KB_TYPE_LABELS[type] || type || '未分类'
    },
    statusTag(status) {
      if (status === 1) return { text: '解析完成', tag: 'ok' }
      if (status === 2) return { text: '解析失败', tag: 'err' }
      return { text: '待解析', tag: 'warn' }
    },
    formatTime(value) {
      if (!value) return '-'
      const date = new Date(value)
      if (Number.isNaN(date.getTime())) return String(value)
      const pad = n => String(n).padStart(2, '0')
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())} ${pad(date.getHours())}:${pad(date.getMinutes())}`
    },
    notify(text, type = 'ok') {
      this.message = text
      this.messageType = type
    },
    onFileChange(event) {
      const files = event.target.files
      const f = files && files.length ? files[0] : null
      if (f) {
        const ext = (f.name.split('.').pop() || '').toLowerCase()
        if (!ALLOWED_EXTS.includes(ext)) {
          this.notify(`不支持的文件类型 .${ext}，仅支持 ${ALLOWED_EXTS.join(' / ')}`, 'err')
          event.target.value = ''
          this.file = null
          return
        }
        if (f.size > MAX_FILE_SIZE) {
          this.notify('文件大小超过 20MB 限制', 'err')
          event.target.value = ''
          this.file = null
          return
        }
        this.file = f
        this.message = ''
      }
    },
    async loadList() {
      this.loading = true
      try {
        const data = await knowledgeApi.list()
        this.docs = Array.isArray(data) ? data : []
      } catch (e) {
        this.notify(e.message || '加载文档列表失败', 'err')
      } finally {
        this.loading = false
      }
    },
    async doUpload() {
      if (!this.file) return
      this.uploading = true
      this.message = ''
      try {
        await knowledgeApi.upload(this.file, this.kbType)
        this.notify(`「${this.file.name}」上传并向量化成功`, 'ok')
        this.file = null
        this.$el.querySelector('input[type=file]').value = ''
        await this.loadList()
      } catch (e) {
        this.notify(e.message || '上传失败', 'err')
      } finally {
        this.uploading = false
      }
    },
    async toggleEnabled(doc) {
      const next = doc.enabled !== 1
      this.busyId = doc.id
      try {
        await knowledgeApi.setEnabled(doc.id, next)
        doc.enabled = next ? 1 : 0
        this.notify(next ? `已启用「${doc.doc_name}」` : `已停用「${doc.doc_name}」，不再参与检索`, 'ok')
        await this.loadList()
      } catch (e) {
        this.notify(e.message || '操作失败', 'err')
      } finally {
        this.busyId = null
      }
    },
    async doReindex(doc) {
      this.busyId = doc.id
      try {
        await knowledgeApi.reindex(doc.id)
        this.notify(`「${doc.doc_name}」重索引完成`, 'ok')
        await this.loadList()
      } catch (e) {
        this.notify(e.message || '重索引失败', 'err')
      } finally {
        this.busyId = null
      }
    },
    async doDelete(doc) {
      if (!window.confirm(`确认删除「${doc.doc_name}」？将同时移除向量与 MinIO 文件。`)) return
      this.busyId = doc.id
      try {
        await knowledgeApi.remove(doc.id)
        this.notify(`已删除「${doc.doc_name}」`, 'ok')
        await this.loadList()
      } catch (e) {
        this.notify(e.message || '删除失败', 'err')
      } finally {
        this.busyId = null
      }
    }
  }
}
</script>

<style scoped>
.kb-page {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.kb-card {
  background: #fff;
  border: 1px solid #e4e7ee;
  border-radius: 14px;
  padding: 18px 20px;
}

.kb-card-head {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
  color: #5b5bd6;
}

.kb-card-head strong {
  display: block;
  font-size: 14.5px;
  color: #2a2f3e;
}

.kb-card-head small {
  display: block;
  font-size: 12px;
  color: #8b93a7;
  margin-top: 2px;
}

.kb-card-head .refresh {
  margin-left: auto;
}

/* ===== 上传区 ===== */
.kb-upload-row {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.kb-select {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #6b7285;
}

.kb-select select {
  padding: 8px 10px;
  border-radius: 9px;
  border: 1px solid #e1e4ec;
  background: #fff;
  font-size: 13px;
  color: #2a2f3e;
  outline: none;
}

.kb-file {
  position: relative;
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 260px;
  padding: 8px 12px;
  border-radius: 9px;
  border: 1px dashed #c9cede;
  background: #fafbfe;
  font-size: 13px;
  color: #6b7285;
  cursor: pointer;
  transition: border-color 0.15s ease;
}

.kb-file:hover,
.kb-file.dragging {
  border-color: #5b5bd6;
  color: #5b5bd6;
}

.kb-file input {
  position: absolute;
  inset: 0;
  opacity: 0;
  cursor: pointer;
}

.kb-msg {
  margin: 12px 0 0;
  font-size: 12.5px;
}

.kb-msg.ok {
  color: #2f9e6c;
}

.kb-msg.err {
  color: #d9534f;
}

/* ===== 按钮 ===== */
.kb-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border-radius: 9px;
  font-size: 13px;
  border: 1px solid #e1e4ec;
  background: #fff;
  color: #3a4152;
  cursor: pointer;
  transition: all 0.15s ease;
}

.kb-btn:hover:not(:disabled) {
  border-color: #b9b9ec;
  color: #5b5bd6;
}

.kb-btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.kb-btn.primary {
  background: linear-gradient(135deg, #5b5bd6, #7c4dc4);
  border-color: transparent;
  color: #fff;
}

.kb-btn.primary:hover:not(:disabled) {
  color: #fff;
  filter: brightness(1.05);
}

.kb-btn.ghost {
  background: #fff;
}

.kb-btn.tiny {
  padding: 5px 10px;
  font-size: 12px;
  border-radius: 8px;
}

.kb-btn.tiny.danger:hover:not(:disabled) {
  border-color: #f0b4b2;
  color: #d9534f;
}

/* ===== 表格 ===== */
.kb-table-wrap {
  overflow-x: auto;
}

.kb-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

.kb-table th {
  text-align: left;
  padding: 10px 12px;
  font-size: 12px;
  color: #8b93a7;
  font-weight: 600;
  border-bottom: 1px solid #edf0f5;
  white-space: nowrap;
}

.kb-table td {
  padding: 12px;
  border-bottom: 1px solid #f2f4f8;
  color: #3a4152;
  vertical-align: middle;
}

.kb-table tbody tr:hover {
  background: #fafbfe;
}

.col-name {
  max-width: 320px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-weight: 600;
  color: #2a2f3e;
}

.col-time {
  color: #8b93a7;
  white-space: nowrap;
}

.col-actions {
  text-align: right;
  white-space: nowrap;
}

.col-actions .kb-btn {
  margin-left: 6px;
}

.kb-empty {
  text-align: center;
  color: #a0a7b8;
  padding: 32px 0;
}

/* ===== 状态标签 ===== */
.tag {
  display: inline-block;
  padding: 2px 9px;
  border-radius: 999px;
  font-size: 11.5px;
  font-weight: 600;
}

.tag.ok {
  background: #e7f6ee;
  color: #2f9e6c;
}

.tag.warn {
  background: #fdf3e2;
  color: #c98a1b;
}

.tag.err {
  background: #fdeceb;
  color: #d9534f;
}

/* ===== 启用开关 ===== */
.switch {
  position: relative;
  width: 42px;
  height: 22px;
  border-radius: 999px;
  border: none;
  background: #d7dbe6;
  cursor: pointer;
  transition: background 0.18s ease;
  padding: 0;
}

.switch.on {
  background: #4caf7d;
}

.switch:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.switch .knob {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #fff;
  transition: transform 0.18s ease;
}

.switch.on .knob {
  transform: translateX(20px);
}
</style>
