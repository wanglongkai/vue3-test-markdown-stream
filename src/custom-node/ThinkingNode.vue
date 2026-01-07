<script setup lang="ts">
import { MarkdownRender } from 'markstream-vue'

defineProps<{ node: {
  type: 'thinking'
  content: string
  loading?: boolean
} }>()
</script>

<template>
  <div class="thinking-node">
    <div class="icon-wrapper">
      <div class="icon-bg">
        <svg class="icon-svg" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <path d="M12 3C7.03 3 3 6.58 3 11c0 1.86.66 3.57 1.77 4.98L4 21l5.2-1.9C10.06 19.35 11 19.5 12 19.5c4.97 0 9-3.58 9-8.5S16.97 3 12 3z" stroke="currentColor" stroke-width="0.8" fill="currentColor" opacity="0.9" />
        </svg>
      </div>
    </div>
    <div class="content-wrapper">
      <div class="header">
        <strong class="title">Thinking</strong>
        <span class="subtitle">(assistant)</span>
        <span class="dots-container" aria-hidden="true">
          <span class="thinking-dots" :class="[node.loading ? 'visible' : 'hidden']" aria-hidden="true">
            <span class="dot dot-1" />
            <span class="dot dot-2" />
            <span class="dot dot-3" />
          </span>
        </span>
      </div>
      <div class="markdown-body">
        <span v-if="node.loading" class="sr-only" aria-live="polite">Thinking…</span>
        <transition name="fade" mode="out-in">
          <div key="{{ node.loading ? 'loading' : 'ready' }}" class="content-area">
            <MarkdownRender :content="node.content" />
          </div>
        </transition>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 根容器样式 */
.thinking-node {
  padding: 1rem;
  margin-top: 1rem;
  margin-bottom: 1rem;
  background-color: #eff6ff; /* bg-blue-50 */
  border-radius: 0.375rem; /* rounded-md */
  border-left: 4px solid #60a5fa; /* border-l-4 border-blue-400 */
  display: flex;
  align-items: flex-start;
  gap: 0.75rem; /* gap-3 */
  color: #0f172a;
}

.dark .thinking-node {
  background-color: rgba(30, 58, 138, 0.4); /* bg-blue-900/40 */
  color: #e6f0ff;
}

/* 图标区域 */
.icon-wrapper {
  flex-shrink: 0;
  margin-top: 0.25rem; /* mt-1 */
}

.icon-bg {
  width: 2.25rem; /* w-9 */
  height: 2.25rem; /* h-9 */
  border-radius: 9999px; /* rounded-full */
  background-color: #bfdbfe; /* bg-blue-200 */
  display: flex;
  align-items: center;
  justify-content: center;
  color: #1d4ed8; /* text-blue-700 */
}

.dark .icon-bg {
  background-color: #1d4ed8; /* dark:bg-blue-700 */
  color: #dbeafe; /* dark:text-blue-100 */
}

.icon-svg {
  width: 1.25rem; /* w-5 */
  height: 1.25rem; /* h-5 */
}

/* 内容区域 */
.content-wrapper {
  flex: 1 1 0%; /* flex-1 */
}

.header {
  display: flex;
  align-items: baseline;
  gap: 0.75rem; /* gap-3 */
}

.title {
  font-size: 0.875rem; /* text-sm */
  line-height: 1.25rem;
  font-weight: 600;
}

.subtitle {
  font-size: 0.75rem; /* text-xs */
  line-height: 1rem;
  color: #64748b; /* text-slate-500 */
}

.dark .subtitle {
  color: #cbd5e1; /* dark:text-slate-300 */
}

.dots-container {
  margin-left: 0.5rem; /* ml-2 */
}

.markdown-body {
  margin-top: 0.25rem; /* mt-1 */
  font-size: 0.875rem; /* text-sm */
  line-height: 1.625; /* leading-relaxed */
  color: #1e293b; /* text-slate-800 */
}

.dark .markdown-body {
  color: #f1f5f9; /* dark:text-slate-100 */
}

/* 辅助功能隐藏 */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* 思考动画圆点 (保留原有样式) */
.thinking-dots {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  width: 36px;
  justify-content: flex-start;
  height: 12px; /* reserve vertical space so toggling doesn't collapse layout */
  transition: opacity 160ms linear, transform 160ms linear;
  opacity: 0;
}
.thinking-dots .dot {
  width: 6px;
  height: 6px;
  border-radius: 9999px;
  background: #1e3a8a; /* blue-800 */
  opacity: 0.25;
  transform: translateY(0);
}
.thinking-dots.visible { opacity: 1; }
.thinking-dots.hidden { opacity: 0; transform: translateY(0); }
.thinking-dots.visible .dot-1 { animation: think-bounce 1s infinite ease-in-out; animation-delay: 0s }
.thinking-dots.visible .dot-2 { animation: think-bounce 1s infinite ease-in-out; animation-delay: 0.12s }
.thinking-dots.visible .dot-3 { animation: think-bounce 1s infinite ease-in-out; animation-delay: 0.24s }
.dark .thinking-dots .dot { background: #bfdbfe; opacity: 0.28 }

@keyframes think-bounce {
  0%, 80%, 100% { transform: translateY(0); opacity: 0.25 }
  40% { transform: translateY(-6px); opacity: 1 }
}

/* ensure content area doesn't shift when dots appear */
.content-area { min-height: 1.25rem; }
.partial-content, .full-content { transition: opacity 140ms ease; }
.partial-content { opacity: 0.9 }
.full-content { opacity: 1 }

/* Vue transition classes for fade */
.fade-enter-from, .fade-leave-to { opacity: 0 }
.fade-enter-active, .fade-leave-active { transition: opacity 160ms ease }
.fade-enter-to, .fade-leave-from { opacity: 1 }
</style>
