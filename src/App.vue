<template>
  <div class="app-root">
    <template v-if="!isSupabaseConfigured">
      <section class="setup-screen">
        <div class="setup-card">
          <div class="brand-mark large"><AppIcon name="leaf" :size="30" /></div>
          <p class="eyebrow">LEAFNOTE · 初始配置</p>
          <h1>还差一步，连接你的 Supabase</h1>
          <p class="setup-lead">
            这是一个纯静态前端。复制环境变量文件，填入项目地址与 anon key，然后重新构建即可。
          </p>
          <ol class="setup-steps">
            <li>在 Supabase SQL Editor 中执行 <code>supabase/schema.sql</code></li>
            <li>创建 <code>.env</code>（可参考 <code>.env.example</code>）</li>
            <li>运行 <code>npm install &amp;&amp; npm run build</code></li>
          </ol>
          <pre class="setup-code"><code>VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key</code></pre>
          <p class="setup-note">
            只使用 anon / publishable key。永远不要把 service_role key 放进前端。
          </p>
        </div>
      </section>
    </template>

    <template v-else-if="!ready">
      <div class="boot-screen">
        <div class="brand-mark large"><AppIcon name="leaf" :size="30" /></div>
        <div class="boot-spinner" aria-label="正在加载"></div>
        <p>正在打开轻笺…</p>
      </div>
    </template>

    <AuthView
      v-else-if="!session"
      :initial-error="bootError"
      :backend-issue="backendIssue"
      @retry="retry"
    />

    <Workspace
      v-else
      :session="session"
      @signed-out="session = null"
    />

    <ToastHost />
  </div>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import AppIcon from './components/AppIcon.vue'
import AuthView from './components/AuthView.vue'
import Workspace from './components/Workspace.vue'
import ToastHost from './components/ToastHost.vue'
import { isSupabaseConfigured, supabase, supabaseUrl } from './lib/supabase'

const ready = ref(false)
const session = ref(null)
const bootError = ref('')
const backendIssue = ref('')
let unsubscribe = null

function withTimeout(promise, ms, message) {
  let timer
  const timeout = new Promise((_, reject) => {
    timer = window.setTimeout(() => reject(new Error(message)), ms)
  })
  return Promise.race([promise, timeout]).finally(() => window.clearTimeout(timer))
}

async function checkBackend() {
  const controller = new AbortController()
  const timer = window.setTimeout(() => controller.abort(), 6000)
  try {
    const response = await fetch(`${supabaseUrl}/auth/v1/health`, {
      cache: 'no-store',
      signal: controller.signal
    })
    if (!response.ok) throw new Error(`HTTP ${response.status}`)
    backendIssue.value = ''
    return true
  } catch {
    backendIssue.value = '无法连接 Supabase 后端'
    return false
  } finally {
    window.clearTimeout(timer)
  }
}

function retry() {
  window.location.reload()
}

function readUrlError() {
  const raw = `${window.location.search}&${window.location.hash.replace(/^#/, '')}`
  const params = new URLSearchParams(raw)
  const message = params.get('error_description') || params.get('error')
  if (!message) return ''
  window.history.replaceState({}, '', window.location.pathname)
  return message.replace(/\+/g, ' ')
}

onMounted(async () => {
  bootError.value = readUrlError()
  if (!isSupabaseConfigured) {
    ready.value = true
    return
  }

  try {
    // A paused Supabase project stops resolving its hostname. Do not let the
    // auth client's token-refresh request hold the boot screen forever.
    const healthCheck = checkBackend()
    try {
      const { data, error } = await withTimeout(
        supabase.auth.getSession(),
        8000,
        'Supabase session timeout'
      )
      if (error && !bootError.value) bootError.value = error.message
      const initialSession = data?.session ?? null
      if (initialSession && !initialSession.user.email_confirmed_at) {
        bootError.value = '邮箱尚未验证。请先打开验证邮件中的链接，再登录轻笺。'
        await supabase.auth.signOut({ scope: 'local' })
        session.value = null
      } else {
        session.value = initialSession
      }
    } catch (error) {
      if (!bootError.value) {
        bootError.value =
          '读取登录状态超时。如果后端横幅显示项目已暂停，请恢复 Supabase 项目后再重试。'
      }
      session.value = null
    }
    await healthCheck

    const listener = supabase.auth.onAuthStateChange((event, nextSession) => {
      if (nextSession && !nextSession.user.email_confirmed_at) {
        session.value = null
        bootError.value = '邮箱尚未验证。请先打开验证邮件中的链接，再登录轻笺。'
        window.setTimeout(() => {
          supabase.auth.signOut({ scope: 'local' }).catch(() => {})
        }, 0)
        return
      }
      session.value = nextSession
      if (nextSession) {
        backendIssue.value = ''
        if (event !== 'TOKEN_REFRESHED') bootError.value = ''
      }
    })
    unsubscribe = () => listener.data.subscription.unsubscribe()
  } catch (error) {
    if (!bootError.value) bootError.value = '加载登录状态失败，请刷新页面重试。'
  } finally {
    ready.value = true
  }
})

onBeforeUnmount(() => {
  unsubscribe?.()
})
</script>
